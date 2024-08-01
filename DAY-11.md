# DAY11

## creating a wedsite

STEP 1:

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login Form with Glassy Effect</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            height: 100vh;
            background-image: url('C:/Users/wwwai/Downloads/andrea-de-santis-xI-X8mqNvno-unsplash.jpg');
            background-size: cover;
            background-position: center;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        .login-container {
            background: rgba(255, 255, 255, 0.2); /* Semi-transparent white background */
            border-radius: 12px;
            padding: 20px;
            width: 300px;
            text-align: center;
            backdrop-filter: blur(10px); /* Frosted glass effect */
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
            transform: scale(1);
            transition: transform 0.3s ease;
        }
        .login-container:hover {
            transform: scale(1.03); /* Slightly scale up the container on hover */
        }
        h2 {
            margin-bottom: 20px;
            color: #fff; /* Adjust text color to ensure readability */
        }
        table {
            width: 100%;
            border-collapse: separate;
            border-spacing: 0 10px; /* Add space between rows */
        }
        td {
            padding: 10px;
        }
        label {
            display: block;
            color: #fff; /* Adjust label color to ensure readability */
        }
        input {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 6px;
            background: rgba(255, 255, 255, 0.8); /* Slightly transparent input fields */
            box-sizing: border-box;
        }
        button {
            width: 100%;
            padding: 10px;
            border: none;
            border-radius: 6px;
            background-color: #333;
            color: white;
            font-size: 16px;
            cursor: pointer;
        }
        button:hover {
            background-color: #555;
        }
        .error {
            color: red;
            margin-top: 10px;
        }
    </style>
</head>
<body>
    <div class="login-container">
        <h2>Login</h2>
        <form id="loginForm" action="/submit-login" method="post" enctype="multipart/form-data" onsubmit="return validateForm()">
            <table>
                <tr>
                    <td><label for="username">Username</label></td>
                    <td><input type="text" id="username" name="username" required></td>
                </tr>
                <tr>
                    <td><label for="email">Email</label></td>
                    <td><input type="email" id="email" name="email" required></td>
                </tr>
                <tr>
                    <td><label for="date">Date</label></td>
                    <td><input type="date" id="date" name="date" required></td>
                </tr>
                <tr>
                    <td><label for="password">Password</label></td>
                    <td><input type="password" id="password" name="password" maxlength="16" required></td>
                </tr>
                <tr>
                    <td><label for="file">Upload File</label></td>
                    <td><input type="file" id="file" name="file" accept=".png, .jpg, .jpeg" required></td>
                </tr>
                <tr>
                    <td colspan="2"><button type="submit">Login</button></td>
                </tr>
                <tr>
                    <td colspan="2"><div id="error-message" class="error"></div></td>
                </tr>
            </table>
        </form>
    </div>

    <script>
        function validateForm() {
            const password = document.getElementById('password').value;
            const errorMessage = document.getElementById('error-message');
            errorMessage.textContent = '';

            if (password.length > 16) {
                errorMessage.textContent = 'Password must be 16 characters or less.';
                return false; // Prevent form submission
            }

            return true; // Allow form submission
        }
    </script>
</body>
</html>


output:
![Screenshot 2024-08-01 122723](https://github.com/user-attachments/assets/ad7fe9ee-adcd-4e1e-8892-3e669728d53f)




