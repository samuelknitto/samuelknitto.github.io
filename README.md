# samuelknitto.github.io
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Workout Tracker</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; background: #f4f4f4; }
        h1 { color: #333; }
        form, table { background: #fff; padding: 20px; border-radius: 8px; }
        table { width: 100%; margin-top: 20px; border-collapse: collapse; }
        th, td { padding: 10px; border-bottom: 1px solid #ddd; }
        th { background: #eee; }
        input[type="text"], input[type="number"], input[type="date"] {
            padding: 6px; margin-right: 10px; border-radius: 4px; border: 1px solid #ccc;
        }
        button { padding: 8px 16px; border: none; border-radius: 4px; background: #007bff; color: #fff; cursor: pointer; }
        button:hover { background: #0056b3; }
    </style>
</head>
<body>
    <h1>Workout Tracker</h1>
    <form id="workoutForm">
        <input type="date" id="date" required>
        <input type="text" id="exercise" placeholder="Exercise" required>
        <input type="number" id="sets" placeholder="Sets" min="1" required>
        <input type="number" id="reps" placeholder="Reps" min="1" required>
        <input type="number" id="weight" placeholder="Weight (kg)" min="0" required>
        <button type="submit">Add Workout</button>
    </form>
    <table id="workoutTable">
        <thead>
            <tr>
                <th>Date</th>
                <th>Exercise</th>
                <th>Sets</th>
                <th>Reps</th>
                <th>Weight (kg)</th>
            </tr>
        </thead>
        <tbody>
            <!-- Workout entries will appear here -->
        </tbody>
    </table>
    <script>
        const form = document.getElementById('workoutForm');
        const tableBody = document.querySelector('#workoutTable tbody');

        form.addEventListener('submit', function(e) {
            e.preventDefault();
            const date = document.getElementById('date').value;
            const exercise = document.getElementById('exercise').value;
            const sets = document.getElementById('sets').value;
            const reps = document.getElementById('reps').value;
            const weight = document.getElementById('weight').value;

            const row = document.createElement('tr');
            row.innerHTML = `
                <td>${date}</td>
                <td>${exercise}</td>
                <td>${sets}</td>
                <td>${reps}</td>
                <td>${weight}</td>
            `;
            tableBody.appendChild(row);

            form.reset();
        });
    </script>
</body>
</html>
