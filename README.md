<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Дашборд: Рейтинг поставщиков | PetroEarth Accessibility</title>
    <style>
        :root {
            --bg-body: #f4f7f6;
            --bg-card: #ffffff;
            --text-main: #2c3e50;
            --accent: #27ae60;
            --danger: #e74c3c;
            --focus-ring: 3px solid #3498db;
        }

        /* 1. БАЗОВАЯ ДЕСТКОП-ВЕРСИЯ */
        body {
            font-family: 'Segoe UI', Tahoma, sans-serif;
            background-color: var(--bg-body);
            color: var(--text-main);
            margin: 0;
            padding: 20px;
            transition: all 0.3s ease;
        }

        .dashboard-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 30px;
            flex-wrap: wrap;
            gap: 15px;
        }

        .controls-panel {
            background: #ddd;
            padding: 10px;
            border-radius: 8px;
            display: flex;
            gap: 10px;
        }

        button {
            padding: 10px 15px;
            cursor: pointer;
            border: 1px solid #ccc;
            border-radius: 5px;
            font-weight: bold;
        }

        button:focus { outline: var(--focus-ring); }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
        }

        .card {
            background: var(--bg-card);
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        /* Визуализация рейтинга (Прогресс-бары) */
        .stat-row { margin-bottom: 15px; }
        .bar-container {
            background: #eee;
            height: 20px;
            border-radius: 10px;
            overflow: hidden;
            margin-top: 5px;
        }
        .bar { height: 100%; background: var(--accent); transition: width 1s; }

        /* 2. ВЕРСИЯ ДЛЯ СЛАБОВИДЯЩИХ (High Contrast) */
        body.mode-low-vision {
            --bg-body: #000000;
            --bg-card: #000000;
            --text-main: #ffff00; /* Желтый на черном */
            --accent: #ffff00;
            --danger: #ff0000;
            font-size: 1.2rem;
        }
        body.mode-low-vision .card { border: 2px solid #ffff00; }
        body.mode-low-vision .bar-container { border: 1px solid #ffff00; background: #333; }

        /* 3. ВЕРСИЯ ДЛЯ СЛАБОСЛЫШАЩИХ */
        .visual-alert {
            position: fixed;
            top: 20px;
            right: 20px;
            background: var(--danger);
            color: white;
            padding: 15px;
            border-radius: 8px;
            display: none;
            z-index: 1000;
        }

        /* Анимация вспышки для слабослышащих */
        @keyframes flash-border {
            0% { box-shadow: 0 0 0px var(--danger); }
            50% { box-shadow: 0 0 30px var(--danger); }
            100% { box-shadow: 0 0 0px var(--danger); }
        }
        .critical-event { animation: flash-border 1s infinite; }

        .log-panel {
            margin-top: 30px;
            background: #fff;
            padding: 15px;
            border: 1px solid #ccc;
            max-height: 150px;
            overflow-y: auto;
        }

        /* Скрытие/показ таблиц для скринридеров */
        .data-table { width: 100%; border-collapse: collapse; margin-top: 10px; }
        .data-table th, .data-table td { border: 1px solid var(--text-main); padding: 8px; text-align: left; }
        .sr-only { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0,0,0,0); border: 0; }

    </style>
</head>
<body>

    <div id="toast" class="visual-alert" role="alert">КРИТИЧЕСКОЕ СОБЫТИЕ: Высокий процент брака!</div>

    <header class="dashboard-header">
        <h1>Рейтинг поставщиков <span id="mode-label" class="sr-only">Стандартная версия</span></h1>
        
        <div class="controls-panel" role="group" aria-label="Переключение режимов доступности">
            <button onclick="setMode('default')" aria-label="Обычная версия">Обычная</button>
            <button onclick="setMode('low-vision')" aria-label="Версия для слабовидящих">Слабовидящие</button>
            <button onclick="setMode('deaf')" aria-label="Версия для слабослышащих">Слабослышащие</button>
            <span id="sound-status" style="display:none;" aria-hidden="true">🔇 Звук выкл</span>
        </div>
    </header>

    <main class="grid">
        <section class="card" id="supplier-1" aria-labelledby="h-supp-1">
            <h2 id="h-supp-1">ТОО "Петро-Снаб"</h2>
            
            <div class="stat-row">
                <label>Цена (Эффективность): 90%</label>
                <div class="bar-container" aria-hidden="true"><div class="bar" style="width: 90%;"></div></div>
            </div>

            <div class="stat-row">
                <label>Сроки поставки: 95%</label>
                <div class="bar-container" aria-hidden="true"><div class="bar" style="width: 95%;"></div></div>
            </div>

            <div class="stat-row">
                <label>Брак: 2% (Отлично)</label>
                <div class="bar-container" aria-hidden="true"><div class="bar" style="width: 2%; background: var(--danger);"></div></div>
            </div>

            <table class="data-table sr-only" id="table-1">
                <caption>Числовые показатели ТОО "Петро-Снаб"</caption>
                <tr><th>Параметр</th><th>Значение</th></tr>
                <tr><td>Цена</td><td>90%</td></tr>
                <tr><td>Сроки</td><td>95%</td></tr>
                <tr><td>Брак</td><td>2%</td></tr>
            </table>
        </section>

        <section class="card" id="supplier-2" aria-labelledby="h-supp-2">
            <h2 id="h-supp-2">Завод "Северный"</h2>
            <div class="stat-row">
                <label>Цена: 40% (Дорого)</label>
                <div class="bar-container" aria-hidden="true"><div class="bar" style="width: 40%;"></div></div>
            </div>
            <div class="stat-row">
                <label>Брак: 25% (КРИТИЧНО)</label>
                <div class="bar-container" aria-hidden="true"><div class="bar" style="width: 25%; background: var(--danger);"></div></div>
            </div>
            <button class="btn-alert" onclick="triggerAlert()">Проверить алерты</button>
        </section>
    </main>

    <section class="log-panel">
        <h3>Журнал событий</h3>
        <ul id="event-log">
            <li>Система запущена в штатном режиме.</li>
        </ul>
    </section>

    <script>
        let currentMode = 'default';

        function setMode(mode) {
            currentMode = mode;
            document.body.className = ''; // Сброс классов
            const tables = document.querySelectorAll('.data-table');
            const soundIcon = document.getElementById('sound-status');

            if (mode === 'low-vision') {
                document.body.classList.add('mode-low-vision');
                tables.forEach(t => t.classList.remove('sr-only'));
                soundIcon.style.display = 'none';
            } else if (mode === 'deaf') {
                soundIcon.style.display = 'inline';
                tables.forEach(t => t.classList.add('sr-only'));
            } else {
                tables.forEach(t => t.classList.add('sr-only'));
                soundIcon.style.display = 'none';
            }
            
            logEvent(`Переключено в режим: ${mode}`);
        }

        function triggerAlert() {
            const supplierCard = document.getElementById('supplier-2');
            const toast = document.getElementById('toast');

            if (currentMode === 'deaf') {
                // Визуальный алерт для слабослышащих
                toast.style.display = 'block';
                supplierCard.classList.add('critical-event');
                setTimeout(() => {
                    toast.style.display = 'none';
                    supplierCard.classList.remove('critical-event');
                }, 4000);
            } else if (currentMode === 'low-vision') {
                // Вибрация и тактильный отклик
                if ("vibrate" in navigator) navigator.vibrate(500);
                alert("ВНИМАНИЕ: Высокий брак у Завода 'Северный'!");
            } else {
                // Обычный звуковой сигнал (имитация)
                console.log("Звуковой сигнал: ПИИИИП!");
                alert("Событие: Проверьте уровень брака.");
            }

            logEvent("ПРЕДУПРЕЖДЕНИЕ: Обнаружен высокий процент брака!");
        }

        function logEvent(msg) {
            const log = document.getElementById('event-log');
            const entry = document.createElement('li');
            entry.textContent = `[${new Date().toLocaleTimeString()}] ${msg}`;
            log.prepend(entry);
        }
        
        // Поддержка масштабирования клавиатурой
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') toast.style.display = 'none';
        });
    </script>
</body>
</html>
