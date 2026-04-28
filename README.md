<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Универсальный Дашборд Поставщиков</title>
    <style>
        :root {
            --green: #2ecc71; --dark: #27ae60; --danger: #e74c3c;
            --bg: #f8f9fa; --card-bg: #ffffff; --text: #2c3e50;
        }

        /* БАЗОВЫЕ СТИЛИ */
        body { font-family: 'Segoe UI', sans-serif; background: var(--bg); color: var(--text); padding: 20px; transition: 0.3s; }
        .container { max-width: 1200px; margin: 0 auto; }
        
        header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 30px; background: #fff; padding: 20px; border-radius: 15px; box-shadow: 0 4px 10px rgba(0,0,0,0.05); }
        .mode-btn { padding: 10px 15px; cursor: pointer; border: 1px solid #ddd; border-radius: 8px; font-weight: bold; margin-left: 5px; }

        /* ФОРМА ДОБАВЛЕНИЯ */
        .add-form { background: #fff; padding: 25px; border-radius: 15px; margin-bottom: 30px; display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 15px; border: 2px solid var(--green); }
        .add-form input { padding: 10px; border: 1px solid #ddd; border-radius: 8px; }
        .add-form button { background: var(--green); color: white; border: none; font-weight: bold; border-radius: 8px; cursor: pointer; }

        /* СЕТКА КАРТОЧЕК */
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(350px, 1fr)); gap: 20px; }
        .card { background: var(--card-bg); padding: 20px; border-radius: 15px; box-shadow: 0 5px 15px rgba(0,0,0,0.05); position: relative; }
        
        /* ФАКТОРЫ */
        .factor { margin-bottom: 12px; }
        .factor label { font-size: 14px; font-weight: 600; }
        .bar-bg { background: #eee; height: 12px; border-radius: 6px; overflow: hidden; margin-top: 5px; }
        .bar-fill { height: 100%; background: var(--green); transition: 1s; }

        /* РЕЖИМ СЛАБОВИДЯЩИХ */
        body.mode-low-vision { background: #000; color: #ff0; }
        body.mode-low-vision .card, body.mode-low-vision header, body.mode-low-vision .add-form { background: #000; border: 2px solid #ff0; color: #ff0; }
        body.mode-low-vision .bar-fill { background: #ff0; }
        body.mode-low-vision input { background: #222; color: #ff0; border: 1px solid #ff0; }

        /* РЕЖИМ СЛАБОСЛЫШАЩИХ */
        .alert-flash { animation: flash 1s infinite; }
        @keyframes flash { 50% { box-shadow: 0 0 30px var(--danger); border-color: var(--danger); } }

        .sr-only { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0,0,0,0); border: 0; }
        .data-table { width: 100%; border-collapse: collapse; margin-top: 10px; color: inherit; }
        .data-table td, .data-table th { border: 1px solid #ddd; padding: 5px; }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h2>Дашборд Поставщиков</h2>
        <div>
            <button class="mode-btn" onclick="setMode('default')">Стандарт</button>
            <button class="mode-btn" onclick="setMode('low-vision')">Слабовидящие</button>
            <button class="mode-btn" onclick="setMode('deaf')">Слабослышащие</button>
        </div>
    </header>

    <section class="add-form" role="region" aria-label="Добавление нового поставщика">
        <input type="text" id="compName" placeholder="Название компании" required>
        <input type="number" id="fPrice" placeholder="Цена % (0-100)" max="100">
        <input type="number" id="fTime" placeholder="Сроки %" max="100">
        <input type="number" id="fDefect" placeholder="Брак %" max="100">
        <input type="number" id="fEco" placeholder="Эко-рейтинг %" max="100">
        <button onclick="addCompany()">+ Добавить</button>
    </section>

    <div class="grid" id="companyGrid">
        </div>
</div>

<script>
    let mode = 'default';

    function setMode(newMode) {
        mode = newMode;
        document.body.className = (mode === 'low-vision') ? 'mode-low-vision' : '';
        const tables = document.querySelectorAll('.data-table');
        tables.forEach(t => {
            if(mode === 'low-vision') t.classList.remove('sr-only');
            else t.classList.add('sr-only');
        });
    }

    function addCompany() {
        const name = document.getElementById('compName').value || "Новый поставщик";
        const price = document.getElementById('fPrice').value || 50;
        const time = document.getElementById('fTime').value || 50;
        const defect = document.getElementById('fDefect').value || 0;
        const eco = document.getElementById('fEco').value || 50;

        const grid = document.getElementById('companyGrid');
        
        // Создаем карточку
        const card = document.createElement('div');
        card.className = 'card';
        if (defect > 20) card.classList.add('alert-flash'); // Визуальный алерт для слабослышащих

        card.innerHTML = `
            <h3>${name}</h3>
            <div class="factor">
                <label>Цена: ${price}%</label>
                <div class="bar-bg" aria-hidden="true"><div class="bar-fill" style="width: ${price}%"></div></div>
            </div>
            <div class="factor">
                <label>Сроки: ${time}%</label>
                <div class="bar-bg" aria-hidden="true"><div class="bar-fill" style="width: ${time}%"></div></div>
            </div>
            <div class="factor">
                <label>Брак: ${defect}%</label>
                <div class="bar-bg" aria-hidden="true"><div class="bar-fill" style="width: ${defect}%; background: ${defect > 15 ? 'var(--danger)' : 'var(--green)'}"></div></div>
            </div>
            <div class="factor">
                <label>Экологичность: ${eco}%</label>
                <div class="bar-bg" aria-hidden="true"><div class="bar-fill" style="width: ${eco}%"></div></div>
            </div>

            <table class="data-table ${mode === 'low-vision' ? '' : 'sr-only'}">
                <tr><td>Цена</td><td>${price}%</td></tr>
                <tr><td>Сроки</td><td>${time}%</td></tr>
                <tr><td>Брак</td><td>${defect}%</td></tr>
                <tr><td>Эко</td><td>${eco}%</td></tr>
            </table>
        `;

        grid.prepend(card);

        // Тактильный отклик (для слабовидящих)
        if (mode === 'low-vision' && "vibrate" in navigator) navigator.vibrate(200);

        // Очистка формы
        document.getElementById('compName').value = '';
    }

    // Добавим одну компанию для примера сразу
    window.onload = addCompany;
</script>

</body>
</html>
