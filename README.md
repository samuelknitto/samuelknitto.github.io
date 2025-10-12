<!doctype html>
<html lang="nl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Supabase chat-schema — RLS & policies</title>
  <style>
    :root{
      --bg:#0f172a; /* slate-900 */
      --panel:#111827; /* gray-900 */
      --text:#e5e7eb; /* gray-200 */
      --muted:#94a3b8; /* slate-400 */
      --accent:#22d3ee; /* cyan-400 */
      --codebg:#0b1220; /* darker */
      --border:#1f2937;
    }
    html,body{height:100%}
    body{margin:0;background:linear-gradient(180deg,var(--bg),#0b1020);color:var(--text);font:16px/1.6 system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,Cantarell,Noto Sans,sans-serif}
    .wrap{max-width:1000px;margin:0 auto;padding:48px 20px}
    header{margin-bottom:24px}
    h1{font-size:clamp(24px,3vw,36px);letter-spacing:0.2px;margin:0 0 8px}
    .lead{color:var(--muted);max-width:70ch}
    a{color:var(--accent);text-decoration:none}
    a:hover{text-decoration:underline}
    .panel{background:rgba(17,24,39,.6);backdrop-filter: blur(4px);border:1px solid var(--border);border-radius:16px;padding:24px;margin:18px 0}
    h2{font-size:clamp(20px,2.5vw,28px);margin:28px 0 8px}
    h3{font-size:clamp(18px,2vw,22px);margin:22px 0 6px}
    ol, ul{margin:0 0 0 1.25rem}
    code, pre{font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace}
    pre{background:var(--codebg);border:1px solid var(--border);border-radius:12px;padding:14px 16px;overflow:auto}
    .kbd{display:inline-block;border:1px solid var(--border);border-bottom-width:2px;border-radius:6px;padding:.1rem .35rem;background:rgba(255,255,255,.03);font-weight:600}
    .toc{columns:2;gap:28px}
    .tag{display:inline-block;background:rgba(34,211,238,.12);color:var(--accent);border:1px solid rgba(34,211,238,.3);padding:.2rem .5rem;border-radius:999px;font-size:.85rem;margin-right:.4rem}
    footer{margin-top:48px;color:var(--muted);font-size:.9rem}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <h1>Supabase chat‑schema — RLS & policies</h1>
      <p class="lead">Productie‑klare schema‑aanvullingen en policies voor je chat‑app: veiligheid, performance en developer‑experience. Kopieer de SQL‑blokjes als migraties.</p>
      <div class="panel toc">
        <strong>Inhoud</strong>
        <ol>
          <li><a href="#correctness">Correctheid & veiligheid</a></li>
          <li><a href="#storage">Storage policies</a></li>
          <li><a href="#performance">Indexen & performance</a></li>
          <li><a href="#realtime">Realtime & presence</a></li>
          <li><a href="#edges">Scherpe randjes</a></li>
          <li><a href="#views">Handige views</a></li>
        </ol>
      </div>
    </header>

    <section id="correctness" class="panel">
      <h2>1) Correctheid & veiligheid</h2>
      <h3>1.1 Gesprekken aanmaken + lidmaatschap (atomisch via RPC)</h3>
      <p>Sluit losse <span class="kbd">INSERT</span> op <code>conversations</code> en maak een <em>security definer</em> functie die gesprek + membership in één transactie aanmaakt.</p>
      <pre><code class="language-sql">-- Sluit losse INSERTs op conversations
DROP POLICY IF EXISTS "Users can create conversations" ON public.conversations;

CREATE POLICY "Only RPC can insert conversations"
ON public.conversations FOR INSERT
TO authenticated
WITH CHECK (false);

-- RPC: maak gesprek + voeg caller toe als member (en optioneel extra members)
CREATE OR REPLACE FUNCTION public.create_conversation(
  p_is_group boolean,
  p_name text,
  p_avatar_url text,
  p_member_ids uuid[] DEFAULT '{}'
) RETURNS uuid
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
DECLARE
  v_conversation_id uuid;
  v_uid uuid := auth.uid();
  m uuid;
BEGIN
  IF v_uid IS NULL THEN
    RAISE EXCEPTION 'not authenticated';
  END IF;

  INSERT INTO public.conversations(is_group, name, avatar_url)
  VALUES (COALESCE(p_is_group,false), p_name, p_avatar_url)
  RETURNING id INTO v_conversation_id;

  -- creator wordt owner
  INSERT INTO public.conversation_members(conversation_id, user_id, role)
  VALUES (v_conversation_id, v_uid, 'owner');

  -- optionele extra leden
  FOREACH m IN ARRAY p_member_ids LOOP
    IF m &lt;&gt; v_uid THEN
      INSERT INTO public.conversation_members(conversation_id, user_id, role)
      VALUES (v_conversation_id, m, 'member')
      ON CONFLICT DO NOTHING;
    END IF;
  END LOOP;

  RETURN v_conversation_id;
END;
$$;

GRANT EXECUTE ON FUNCTION public.create_conversation(boolean, text, text, uuid[]) TO authenticated;</code></pre>

      <h3>1.2 Berichten updaten/verwijderen (alleen afzender)</h3>
      <pre><code class="language-sql">CREATE POLICY "Sender can update own message"
ON public.messages FOR UPDATE
USING (sender_id = auth.uid());

CREATE POLICY "Sender can delete own message"
ON public.messages FOR DELETE
USING (sender_id = auth.uid());
-- Optioneel: AND now() - created_at &lt; interval '15 minutes'</code></pre>

      <h3>1.3 Read receipts opruimen</h3>
      <pre><code class="language-sql">CREATE POLICY "Users can delete own read receipts"
ON public.message_reads FOR DELETE
USING (user_id = auth.uid());</code></pre>

      <h3>1.4 Profiles: insert policy en trigger</h3>
      <pre><code class="language-sql">DROP POLICY IF EXISTS "Users can insert own profile" ON public.profiles;
CREATE POLICY "Users can insert own profile if not exists"
ON public.profiles FOR INSERT
WITH CHECK (auth.uid() = id);</code></pre>

      <h3>1.5 Consistente <code>updated_at</code></h3>
      <pre><code class="language-sql">CREATE OR REPLACE FUNCTION public.touch_updated_at()
RETURNS TRIGGER LANGUAGE plpgsql AS $$
BEGIN
  NEW.updated_at := now();
  RETURN NEW;
END$$;

DROP TRIGGER IF EXISTS touch_conversations ON public.conversations;
CREATE TRIGGER touch_conversations
BEFORE UPDATE ON public.conversations
FOR EACH ROW
EXECUTE FUNCTION public.touch_updated_at();</code></pre>

      <h3>1.6 Validatie via CHECK‑constraints</h3>
      <pre><code class="language-sql">ALTER TABLE public.messages
  ADD CONSTRAINT messages_has_payload CHECK (
    (content IS NOT NULL AND btrim(content) &lt;&gt; '')
    OR media_url IS NOT NULL
  ),
  ADD CONSTRAINT messages_type_check CHECK (type IN ('text','image','audio','video','file'));

ALTER TABLE public.conversation_members
  ADD CONSTRAINT conversation_members_role_check CHECK (role IN ('owner','admin','member'));</code></pre>

      <h3>1.7 Usernames: case‑insensitive uniek + format</h3>
      <pre><code class="language-sql">CREATE EXTENSION IF NOT EXISTS citext;
ALTER TABLE public.profiles
  ALTER COLUMN username TYPE citext,
  ADD CONSTRAINT username_format CHECK (username ~ '^[a-z0-9_\.]{3,32}$');</code></pre>
    </section>

    <section id="storage" class="panel">
      <h2>2) Storage policies (privacy‑vriendelijk)</h2>
      <p><span class="tag">Aanrader</span> Maak <code>media</code> privé en gebruik gespreks‑prefixen: <code>media/&lt;conversation_id&gt;/&lt;filename&gt;</code>.</p>
      <pre><code class="language-sql">UPDATE storage.buckets SET public = false WHERE id = 'media';

-- Helper om lidmaatschap te checken
CREATE OR REPLACE FUNCTION public.is_member_of(conversation uuid)
RETURNS boolean LANGUAGE sql STABLE AS $$
  SELECT EXISTS (
    SELECT 1 FROM public.conversation_members
    WHERE conversation_id = conversation AND user_id = auth.uid()
  );
$$;

-- SELECT: alleen leden kunnen downloaden
CREATE POLICY "Members can read media of their conversations"
ON storage.objects FOR SELECT
USING (
  bucket_id = 'media'
  AND is_member_of((regexp_split_to_array(name, '/'))[1]::uuid)
);

-- INSERT: alleen leden en met juiste prefix
CREATE POLICY "Members can upload media into their conversation prefix"
ON storage.objects FOR INSERT
WITH CHECK (
  bucket_id = 'media'
  AND is_member_of((regexp_split_to_array(name, '/'))[1]::uuid)
);

-- DELETE: leden (eventueel uitbreiden met rol)
CREATE POLICY "Members can delete media"
ON storage.objects FOR DELETE
USING (
  bucket_id = 'media'
  AND is_member_of((regexp_split_to_array(name, '/'))[1]::uuid)
);</code></pre>
    </section>

    <section id="performance" class="panel">
      <h2>3) Indexen & performance</h2>
      <pre><code class="language-sql">CREATE INDEX IF NOT EXISTS idx_conversation_members_user ON public.conversation_members(user_id);
CREATE INDEX IF NOT EXISTS idx_conversation_members_convo ON public.conversation_members(conversation_id);

CREATE INDEX IF NOT EXISTS idx_messages_convo_created_desc
  ON public.messages(conversation_id, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_messages_sender ON public.messages(sender_id);

CREATE INDEX IF NOT EXISTS idx_message_reads_message ON public.message_reads(message_id);
CREATE INDEX IF NOT EXISTS idx_message_reads_user ON public.message_reads(user_id);

CREATE INDEX IF NOT EXISTS idx_conversations_updated_at ON public.conversations(updated_at DESC);

CREATE EXTENSION IF NOT EXISTS pgcrypto; -- voor gen_random_uuid()</code></pre>
    </section>

    <section id="realtime" class="panel">
      <h2>4) Realtime & presence</h2>
      <p>Update <code>last_seen</code> en <code>status</code> bij socket connect (via RPC); laat een heartbeat/cleanup offline zetten.</p>
      <pre><code class="language-sql">CREATE OR REPLACE FUNCTION public.bump_presence()
RETURNS void LANGUAGE sql SECURITY DEFINER AS $$
  UPDATE public.profiles
  SET last_seen = now(), status = 'online'
  WHERE id = auth.uid();
$$;
GRANT EXECUTE ON FUNCTION public.bump_presence() TO authenticated;</code></pre>
    </section>

    <section id="edges" class="panel">
      <h2>5) Scherpe randjes (limieten & abuse‑preventie)</h2>
      <ul>
        <li>Beperk lengte van <code>messages.content</code> (bijv. 4kB) met <code>CHECK</code> of valideer in app.</li>
        <li>Rate limiting via edge function/worker; monitor met <code>pg_stat_statements</code>.</li>
        <li>Zorg dat functies met <em>SECURITY DEFINER</em> eigendom bij <code>postgres</code> hebben en juiste <code>GRANT</code>s.</li>
      </ul>
    </section>

    <section id="views" class="panel">
      <h2>6) Bonus: view voor gespreksoverzicht</h2>
      <pre><code class="language-sql">CREATE OR REPLACE VIEW public.v_conversation_overview AS
SELECT
  c.id,
  c.name,
  c.avatar_url,
  c.is_group,
  c.updated_at,
  (
    SELECT m.content
    FROM public.messages m
    WHERE m.conversation_id = c.id
    ORDER BY m.created_at DESC
    LIMIT 1
  ) AS last_message,
  (
    SELECT count(*)
    FROM public.messages m
    WHERE m.conversation_id = c.id
      AND m.created_at &gt;
        COALESCE((
          SELECT max(r.read_at)
          FROM public.message_reads r
          WHERE r.user_id = auth.uid()
            AND r.message_id IN (
              SELECT id FROM public.messages WHERE conversation_id = c.id
            )
        ), 'epoch'::timestamptz)
  ) AS unread_count
FROM public.conversations c
WHERE EXISTS (
  SELECT 1 FROM public.conversation_members cm
  WHERE cm.conversation_id = c.id AND cm.user_id = auth.uid()
);
</code></pre>
    </section>

    <footer>
      Gemaakt voor jouw chat‑app met Supabase. Vragen of wil je dit splitten in migratiebestanden (<span class="kbd">BEGIN; ... COMMIT;</span>)? Laat het weten.
    </footer>
  </div>
</body>
</html>
