# da1fas.io
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Мой сайт</title>
    <style>
        body {
            text-align: center;
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
        }
        button {
            margin-top: 50px;
            padding: 15px 30px;
            font-size: 16px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <h1>Мой сайт</h1>
    <button onclick="makeSound()">Толя крут</button>

    <script>
        function makeSound() {
            var audio = new Audio('https://media/sounds/ston-250.mp3'); // Замените на вашу ссылку на файл аудио
            audio.play();
        }
    </script>
</body>
</html>
```
