
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CRITICAL SYSTEM ALERT</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    background: #050000;
    color: #ff1717;
    font-family: monospace;
    overflow-x: hidden;
    min-height: 100vh;
    animation: flicker 4s infinite;
}

@keyframes flicker {
    0%, 95%, 97%, 100% { opacity: 1; }
    96% { opacity: .75; }
    98% { opacity: .9; }
}

.screen {
    min-height: 100vh;
    padding: 25px 16px;
    border: 3px solid #9b0000;
    box-shadow: inset 0 0 50px #450000;
    text-align: center;
}

h1 {
    font-size: clamp(27px, 7vw, 48px);
    text-shadow: 0 0 12px red;
    animation: blink 1s infinite;
}

@keyframes blink {
    50% { opacity: .25; }
}

.warning {
    color: #ff5555;
    font-size: 19px;
    margin: 25px 0;
}

.line {
    height: 3px;
    background: #790000;
    margin: 22px auto;
    max-width: 600px;
}

.console {
    max-width: 600px;
    margin: 25px auto;
    padding: 18px;
    border: 1px solid #a00000;
    background: #100000;
    text-align: left;
    min-height: 180px;
    line-height: 1.8;
    color: #ff5555;
    overflow-wrap: anywhere;
}

.progress {
    max-width: 600px;
    height: 18px;
    margin: 25px auto;
    border: 1px solid red;
    background: #200000;
    overflow: hidden;
}

.bar {
    height: 100%;
    width: 0%;
    background: red;
    box-shadow: 0 0 15px red;
    animation: loading 8s infinite;
}

@keyframes loading {
    0% { width: 0%; }
    70% { width: 94%; }
    85% { width: 99%; }
    100% { width: 0%; }
}

.big {
    font-size: clamp(30px, 8vw, 55px);
    font-weight: bold;
    text-shadow: 0 0 20px red;
    animation: blink .7s infinite;
}

.small {
    color: #888;
    font-size: 12px;
    margin-top: 45px;
}

button {
    background: #450000;
    color: white;
    border: 1px solid red;
    padding: 14px 24px;
    font-family: monospace;
    font-size: 17px;
    cursor: pointer;
}

button:active {
    background: red;
}
</style>
</head>

<body>
<div class="screen">

<h1>⚠ CRITICAL SYSTEM ALERT ⚠</h1>

<div class="line"></div>

<p class="warning">
ВНИМАНИЕ! ОБНАРУЖЕНА ПОДОЗРИТЕЛЬНАЯ АКТИВНОСТЬ
</p>

<p>ВЫПОЛНЯЕТСЯ ИМИТАЦИЯ СИСТЕМНОГО СКАНИРОВАНИЯ...</p>

<div class="progress">
    <div class="bar"></div>
</div>

<div class="console" id="console">
    > Инициализация системы...<br>
    > Подключение установлено...<br>
    > Проверка безопасности...<br>
</div>

<div class="big">ACCESS DENIED</div>

<p class="warning">ВАША СИСТЕМА ПОД УГРОЗОЙ</p>

<button onclick="startScan()">ПОВТОРИТЬ СКАНИРОВАНИЕ</button>

<div class="small">
    DEMO SIMULATION — ЭТО РОЗЫГРЫШ.<br>
    Сайт не получает IP-адреса, не отслеживает посетителей
    и не собирает личные данные.
</div>

</div>

<script>
const messages = [
    "> Анализ цифровой среды...",
    "> Проверка виртуальных соединений...",
    "> Обнаружена подозрительная активность...",
    "> Запуск протокола безопасности...",
    "> Проверка завершена...",
    "> СИМУЛЯЦИЯ ЗАВЕРШЕНА."
];

let index = 0;

function startScan() {
    const box = document.getElementById("console");
    index = 0;
    box.innerHTML = "> Повторное сканирование...<br>";

    const timer = setInterval(() => {
        if (index < messages.length) {
            box.innerHTML += messages[index] + "<br>";
            index++;
        } else {
            clearInterval(timer);
        }
    }, 1000);
}

startScan();
</script>
</body>
</html>

