```html
<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cyber Login</title>

    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: #050510;
            font-family: Arial, sans-serif;
            color: white;
        }

        .login {
            width: 350px;
            padding: 35px;
            background: rgba(15, 15, 35, 0.95);
            border: 1px solid #00ffff;
            border-radius: 15px;
            box-shadow: 0 0 30px #00ffff55;
        }

        h1 {
            text-align: center;
            margin-bottom: 25px;
            color: #00ffff;
            text-shadow: 0 0 15px #00ffff;
        }

        input {
            width: 100%;
            padding: 13px;
            margin: 8px 0;
            border: 1px solid #333;
            border-radius: 8px;
            background: #09091a;
            color: white;
            outline: none;
        }

        input:focus {
            border-color: #00ffff;
            box-shadow: 0 0 10px #00ffff55;
        }

        button {
            width: 100%;
            padding: 13px;
            margin-top: 15px;
            border: none;
            border-radius: 8px;
            background: #00ffff;
            color: #000;
            font-weight: bold;
            cursor: pointer;
            transition: 0.2s;
        }

        button:hover {
            background: #ff00ff;
            color: white;
            box-shadow: 0 0 20px #ff00ff;
        }

        #message {
            text-align: center;
            margin-top: 18px;
            min-height: 20px;
        }
    </style>
</head>

<body>

    <div class="login">
        <h1>CYBER LOGIN</h1>

        <input id="username" type="text" placeholder="Benutzername">
        <input id="password" type="password" placeholder="Passwort">

        <button onclick="login()">EINLOGGEN</button>

        <p id="message"></p>
    </div>

    <script>
        function login() {
            const username = document.getElementById("username").value;
            const password = document.getElementById("password").value;
            const message = document.getElementById("message");

            if (username === "admin" && password === "1234") {
                message.textContent = "✅ Zugriff gewährt!";
                message.style.color = "#00ff88";
            } else {
                message.textContent = "❌ Zugriff verweigert!";
                message.style.color = "#ff3355";
            }
        }
    </script>

</body>
</html>
```
