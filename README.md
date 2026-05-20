 📁 Структура репозитория

```
minesweeper-game/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── README.md
├── docs/
│   └── technical-documentation.md
└── .gitignore
```

---

 1. Файл `index.html` 

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Сапёр | Классическая логическая игра</title>
    <link rel="stylesheet" href="css/style.css">
    <link rel="icon" type="image/png" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>💣</text></svg>">
</head>
<body>

    <div class="controls">
        <h1>💣 САПЁР</h1>
        
        <div class="difficulty-btns">
            <button data-difficulty="easy" class="difficulty-btn active">Новичок (10×10, 10 мин)</button>
            <button data-difficulty="medium" class="difficulty-btn">Любитель (16×16, 40 мин)</button>
            <button data-difficulty="hard" class="difficulty-btn">Профи (16×30, 99 мин)</button>
        </div>

        <div class="stats">
            <div>⏱ <span id="timer">0</span> сек</div>
            <div>🚩 <span id="flags-count">10</span> / <span id="total-mines">10</span></div>
        </div>
        
        <button class="main-btn" id="restart-btn">🔄 Новая игра</button>
        <div id="status"></div>
    </div>

    <div id="grid"></div>

    <footer>
        <p>Левая кнопка — открыть | Правая кнопка — флажок</p>
    </footer>

    <script src="js/script.js"></script>
</body>
</html>
```

---

 2. Файл `css/style.css`

```css
/* Сапёр — стили игры */
/* Автор: Дебердеев Р.Д. (дизайн) */

* {
    user-select: none;
    -webkit-tap-highlight-color: transparent;
}

body {
    background: linear-gradient(135deg, #1a2a3a 0%, #0f1a24 100%);
    display: flex;
    flex-direction: column;
    align-items: center;
    font-family: 'Segoe UI', 'Consolas', monospace;
    color: white;
    margin: 0;
    padding: 20px;
    min-height: 100vh;
}

/* Панель управления */
.controls {
    text-align: center;
    background: rgba(52, 73, 94, 0.95);
    backdrop-filter: blur(4px);
    padding: 20px 30px;
    border-radius: 20px;
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
    margin-bottom: 20px;
    width: fit-content;
    border: 1px solid rgba(255, 255, 255, 0.1);
}

h1 {
    margin: 0 0 15px 0;
    font-size: 28px;
    letter-spacing: 2px;
    text-shadow: 0 2px 5px rgba(0, 0, 0, 0.3);
}

/* Кнопки сложности */
.difficulty-btns {
    margin-bottom: 15px;
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
    justify-content: center;
}

.difficulty-btn {
    background: #95a5a6;
    color: white;
    border: none;
    padding: 8px 16px;
    border-radius: 30px;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.2s ease;
}

.difficulty-btn.active {
    background: #2ecc71;
    box-shadow: 0 0 8px #2ecc71;
}

/* Статистика */
.stats {
    display: flex;
    gap: 50px;
    justify-content: center;
    font-size: 26px;
    font-weight: bold;
    margin-bottom: 20px;
    font-family: monospace;
    background: #1e2f3a;
    padding: 8px 25px;
    border-radius: 40px;
}

/* Игровое поле */
#grid {
    display: grid;
    gap: 2px;
    background-color: #2c3e50;
    border: 6px solid #3d566e;
    border-radius: 8px;
    padding: 4px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
}

/* Клетка */
.cell {
    width: 32px;
    height: 32px;
    background-color: #7f8c8d;
    display: flex;
    justify-content: center;
    align-items: center;
    font-weight: 900;
    cursor: pointer;
    border: 2px solid;
    border-color: #ecf0f1 #95a5a6 #95a5a6 #ecf0f1;
    box-sizing: border-box;
    font-size: 16px;
    transition: 0.05s linear;
}

.cell.open {
    background-color: #ecf0f1;
    border: 1px solid #bdc3c7;
    cursor: default;
}

.cell.flag {
    background-color: #f39c12;
    border-color: #e67e22;
}

/* Цвета цифр */
.n1 { color: #3498db; }
.n2 { color: #27ae60; }
.n3 { color: #e74c3c; }
.n4
SVG namespace
www.w3.org


{ color: #8e44ad; }
.n5 { color: #c0392b; }
.n6 { color: #16a085; }
.n7 { color: #2c3e50; }
.n8 { color: #7f8c8d; }

/* Кнопка рестарта */
.main-btn {
    padding: 10px 30px;
    font-size: 18px;
    background: #e67e22;
    color: white;
    border: none;
    border-radius: 40px;
    cursor: pointer;
    font-weight: bold;
    transition: 0.2s;
}

.main-btn:hover {
    background: #d35400;
    transform: scale(1.02);
}

/* Статус игры */
#status {
    margin-top: 15px;
    font-weight: bold;
    font-size: 18px;
    min-height: 28px;
}

footer {
    margin-top: 25px;
    font-size: 13px;
    opacity: 0.7;
}

/* Адаптив для маленьких экранов */
max-width: 700px {
    .cell { width: 28px; height: 28px; font-size: 12px; }
    .stats { gap: 20px; font-size: 20px; }
    .difficulty-btn { font-size: 12px; }
}
```

---

 3. Файл `js/script.js` (с полными комментариями)

```javascript
/**
 * Игра «Сапёр»
 * Разработчик: Горшунов И.Д.
 * 
 * Механика:
 * - Первый клик всегда безопасный (мины генерируются после клика)
 * - Левая кнопка — открыть клетку
 * - Правая кнопка — поставить/снять флажок
 * - Рекурсивное открытие пустых областей
 * - Таймер, счётчик флажков, три уровня сложности
 */

// --------------------------- КОНФИГУРАЦИЯ ---------------------------
let currentConfig = { rows: 10, cols: 10, mines: 10 };
let board = [];              // игровое поле
let gameOver = false;        // флаг окончания игры
let timerInterval = null;    // интервал таймера
let seconds = 0;             // прошедшие секунды
let firstClick = true;       // первый клик в игре
let flagsLeft = 0;           // оставшиеся флажки

// DOM элементы
const gridDisplay = document.getElementById('grid');
const statusText = document.getElementById('status');
const timerDisplay = document.getElementById('timer');
const flagsDisplay = document.getElementById('flags-count');
const totalMinesSpan = document.getElementById('total-mines');
const restartBtn = document.getElementById('restart-btn');

// --------------------------- ИНИЦИАЛИЗАЦИЯ ---------------------------
function initGame() {
    // Сброс таймера
    if (timerInterval) clearInterval(timerInterval);
    seconds = 0;
    firstClick = true;
    gameOver = false;
    flagsLeft = currentConfig.mines;
    
    timerDisplay.innerText = seconds;
    flagsDisplay.innerText = flagsLeft;
    totalMinesSpan.innerText = currentConfig.mines;
    statusText.innerText = "💡 Сделайте первый ход";
    statusText.style.color = "#aaa";
    
    // Установка сетки CSS Grid
    gridDisplay.style.gridTemplateColumns = `repeat(${currentConfig.cols}, 32px)`;
    
    // Создание пустого поля (без мин)
    createEmptyBoard();
    render();
}

// Создание пустой матрицы поля
function createEmptyBoard() {
    board = [];
    for (let y = 0; y < currentConfig.rows; y++) {
        board[y] = [];
        for (let x = 0; x < currentConfig.cols; x++) {
            board[y][x] = {
                x, y,
                mine: false,
                open: false,
                flag: false,
                count: 0
            };
        }
    }
}

/**
 * Генерация мин после первого клика
 * @param {number} startX - координата X первого клика
 * @param {number} startY - координата Y первого клика
 * Принцип: мины не могут появиться на месте клика и его соседях
 */
function generateMines(startX, startY) {
    let placedMines = 0;
    const maxAttempts = 1000;
    let attempts = 0;
    
    while (placedMines < currentConfig.mines && attempts < maxAttempts) {
        const rx = Math.floor(Math.random() * currentConfig.cols);
        const ry = Math.floor(Math.random() * currentConfig.rows);
        
        // Запрещаем ставить мину на место клика
        const isStartCell = (rx === startX && ry === startY);
        
        // Запрещаем ставить мину на соседей клика (для комфортной игры)
        const isNeighbor = Math.abs(rx - startX) <= 1 && Math.abs(ry - startY) <= 1;
        
        if (!board[ry][rx].mine && !isStartCell && !isNeighbor) {
            board[ry][rx].mine = true;
            placedMines++;
        }


attempts++;
    }
    
    // Пересчёт чисел вокруг мин
    for (let y = 0; y < currentConfig.rows; y++) {
        for (let x = 0; x < currentConfig.cols; x++) {
            if (board[y][x].mine) continue;
            let minesNearby = 0;
            for (let dy = -1; dy <= 1; dy++) {
                for (let dx = -1; dx <= 1; dx++) {
                    const ny = y + dy, nx = x + dx;
                    if (ny >= 0 && ny < currentConfig.rows && nx >= 0 && nx < currentConfig.cols) {
                        if (board[ny][nx].mine) minesNearby++;
                    }
                }
            }
            board[y][x].count = minesNearby;
        }
    }
}

// Отрисовка игрового поля
function render() {
    gridDisplay.innerHTML = '';
    for (let y = 0; y < currentConfig.rows; y++) {
        for (let x = 0; x < currentConfig.cols; x++) {
            const cell = board[y][x];
            const el = document.createElement('div');
            el.classList.add('cell');
            
            if (cell.open) {
                el.classList.add('open');
                if (cell.mine) {
                    el.innerText = '💣';
                } else if (cell.count > 0) {
                    el.innerText = cell.count;
                    el.classList.add('n' + cell.count);
                }
            } else if (cell.flag) {
                el.classList.add('flag');
                el.innerText = '🚩';
            }
            
            // Обработчики событий
            el.onclick = () => openCell(x, y);
            el.oncontextmenu = (e) => {
                e.preventDefault();
                toggleFlag(x, y);
            };
            gridDisplay.appendChild(el);
        }
    }
}

// Открытие клетки
function openCell(x, y) {
    if (gameOver) return;
    const cell = board[y][x];
    if (cell.open || cell.flag) return;
    
    // ПЕРВЫЙ КЛИК — генерируем мины и запускаем таймер
    if (firstClick) {
        timerInterval = setInterval(() => {
            if (!gameOver) {
                seconds++;
                timerDisplay.innerText = seconds;
            }
        }, 1000);
        
        generateMines(x, y);
        firstClick = false;
        statusText.innerText = "🎮 Игра началась!";
        statusText.style.color = "#2ecc71";
    }
    
    cell.open = true;
    
    // Попали на мину?
    if (cell.mine) {
        gameOver = true;
        clearInterval(timerInterval);
        revealAllMines();
        statusText.innerHTML = "💀 ВЫ ПРОИГРАЛИ! 💀";
        statusText.style.color = "#e74c3c";
        render();
        return;
    }
    
    // Рекурсивное открытие пустых областей (алгоритм заливки)
    if (cell.count === 0) {
        for (let dy = -1; dy <= 1; dy++) {
            for (let dx = -1; dx <= 1; dx++) {
                const ny = y + dy, nx = x + dx;
                if (ny >= 0 && ny < currentConfig.rows && nx >= 0 && nx < currentConfig.cols) {
                    if (!board[ny][nx].open && !board[ny][nx].flag) {
                        openCell(nx, ny);
                    }
                }
            }
        }
    }
    
    render();
    checkWin();
}

// Установка/снятие флажка (правая кнопка)
function toggleFlag(x, y) {
    if (gameOver) return;
    const cell = board[y][x];
    if (cell.open) return;
    
    if (!cell.flag && flagsLeft > 0) {
        cell.flag = true;
        flagsLeft--;
    } else if (cell.flag) {
        cell.flag = false;
        flagsLeft++;
    }
    
    flagsDisplay.innerText = flagsLeft;
    render();
}

// Открытие всех мин при проигрыше
function revealAllMines() {
    for (let y = 0; y < currentConfig.rows; y++) {
        for (let x = 0; x < currentConfig.cols; x++) {
            if (board[y][x].mine) {
                board[y][x].open = true;
            }
        }
    }
}

// Проверка победы: открыты все клетки, кроме мин
function checkWin() {
    let unopenedSafe = 0;
    for (let y = 0; y < currentConfig.rows; y++) {
        for (let x = 0; x < currentConfig.cols; x++) {
            const cell = board[y][x];
            if (!cell.open &&


!cell.mine) unopenedSafe++;
        }
    }
    
    if (unopenedSafe === 0 && !gameOver) {
        gameOver = true;
        clearInterval(timerInterval);
        statusText.innerHTML = `🏆 ПОБЕДА! Время: ${seconds} сек 🏆`;
        statusText.style.color = "#f1c40f";
    }
}

// Смена сложности
function changeDifficulty(level) {
    const btns = document.querySelectorAll('.difficulty-btn');
    btns.forEach(btn => btn.classList.remove('active'));
    
    switch(level) {
        case 'easy':
            currentConfig = { rows: 10, cols: 10, mines: 10 };
            document.querySelector('[data-difficulty="easy"]').classList.add('active');
            break;
        case 'medium':
            currentConfig = { rows: 16, cols: 16, mines: 40 };
            document.querySelector('[data-difficulty="medium"]').classList.add('active');
            break;
        case 'hard':
            currentConfig = { rows: 16, cols: 30, mines: 99 };
            document.querySelector('[data-difficulty="hard"]').classList.add('active');
            break;
    }
    initGame();
}

// --------------------------- НАВЕШИВАНИЕ СОБЫТИЙ ---------------------------
restartBtn.addEventListener('click', () => initGame());

document.querySelectorAll('.difficulty-btn').forEach(btn => {
    btn.addEventListener('click', () => {
        changeDifficulty(btn.dataset.difficulty);
    });
});

// Запуск игры
initGame();
```

---

 4. Файл `README.md` (основная документация)

```markdown
 💣 Сапёр (Minesweeper)

> Классическая логическая игра «Сапёр» на чистом JavaScript, HTML и CSS.  
> Без фреймворков, без зависимостей — только Vanilla JS.

![Версия](https://img.shields.io/badge/version-1.0.0-green)
![JS](https://img.shields.io/badge/JavaScript-ES6-yellow)
![Лицензия](https://img.shields.io/badge/license-MIT-blue)

 🎮 Играть онлайн

👉 **[Открыть демо-версию](https://minesweepergameq.netlify.app/)** 👈

---

 📖 О проекте

«Сапёр» — это логическая головоломка, в которой игроку нужно открыть все клетки игрового поля, не наступив на мины.  
Проект выполнен в рамках учебной задачи. Основной упор сделан на:

- Чистый JavaScript без сторонних библиотек
- Безопасный первый ход (мины генерируются после клика)
- Рекурсивное открытие пустых областей
- Адаптивный тёмный дизайн

---

 🕹️ Правила игры

| Действие | Описание |
|----------|----------|
| **Левая кнопка мыши** | Открыть клетку |
| **Правая кнопка мыши** | Поставить/снять флажок (пометка мины) |
| **Кнопка «Новая игра»** | Полный перезапуск |

**Цель:** Открыть все безопасные клетки, не задев мину.  
**Число на клетке** показывает, сколько мин находится в соседних 8 клетках.

---

 🧩 Уровни сложности

| Уровень | Размер поля | Количество мин |
|---------|-------------|----------------|
| 🟢 Новичок | 10×10 | 10 |
| 🟡 Любитель | 16×16 | 40 |
| 🔴 Профи | 16×30 | 99 |

---

 ⚙️ Технологии

- **HTML5** — семантическая разметка
- **CSS3** — Flexbox, Grid, анимации, адаптив
- **JavaScript (ES6+)** — вся логика игры

---

 🚀 Установка и запуск

 Локальный запуск

1. Склонируйте репозиторий:
   ```bash
   git clone https://github.com/ваш-username/minesweeper-game.git
   ```

2. Перейдите в папку проекта:
   ```bash
   cd minesweeper-game
   ```

3. Откройте файл `index.html` в любом браузере (двойной клик или через Live Server).

 Запуск с Live Server (рекомендуется для разработки)

```bash
npx live-server
```

---

 📁 Структура проекта

```
minesweeper-game/
├── index.html          # Главная страница
├── css/
│   └── style.css       # Все стили
├── js/
│   └── script.js       # Игровая логика
├── docs/
│   └── technical-documentation.md  # Техническая документация
└── README.md           # Описание проекта
```

---

 👥 Команда проекта

| Роль | Имя | Вклад |
|------|-----|-------|
| Разработчик кода | Горшунов И.Д. | Вся логика игры, алгоритмы |
| Разработчик презентации | Терин Д.А. | Подготовка материалов защиты |
| Разработчик отчёта | Кукольников И.А. | Документация, README |
| Разработчик дизайна | Дебердеев Р.Д. | CSS, визуальное оформление |

 5. Файл
Игра "Сапёр"
minesweepergameq.netlify.app


`docs/technical-documentation.md`

```markdown
Техническая документация проекта «Сапёр»

 1. Архитектура приложения

Приложение построено по принципу **одностраничного приложения (SPA)** на чистом JavaScript.  
Вся логика находится в одном файле `script.js`, стили — в `style.css`.

 1.1. Основные компоненты

- **Модель данных** — двумерный массив `board`, хранящий состояние каждой клетки.
- **Представление** — функция `render()`, генерирующая DOM-элементы.
- **Контроллер** — обработчики событий `openCell()`, `toggleFlag()`, `initGame()`.

 1.2. Структура объекта клетки

```javascript
{
    x: number,          // координата X
    y: number,          // координата Y
    mine: boolean,      // есть ли мина
    open: boolean,      // открыта ли клетка
    flag: boolean,      // установлен ли флажок
    count: number       // количество мин рядом (0..8)
}
```

---

 2. Ключевые алгоритмы

 2.1. Генерация мин с безопасным первым ходом

```javascript
function generateMines(startX, startY) {
    // Мины не ставятся на клетку первого клика И её соседей
    const isStartCell = (rx === startX && ry === startY);
    const isNeighbor = Math.abs(rx - startX) <= 1 && Math.abs(ry - startY) <= 1;
    if (!board[ry][rx].mine && !isStartCell && !isNeighbor) {
        // установить мину
    }
}
```

 2.2. Рекурсивное открытие пустых областей

При открытии клетки с `count === 0` рекурсивно вызывается `openCell()` для всех 8 соседей.  
Это создаёт эффект «лавинного» открытия, как в классическом Сапёре.

 2.3. Проверка победы

Победа наступает, когда количество **неоткрытых безопасных клеток** равно нулю:

```javascript
let unopenedSafe = 0;
// подсчёт клеток, где !open && !mine
if (unopenedSafe === 0) → победа
```

---

 3. Обработка событий

| Событие | Обработчик | Действие |
|---------|------------|----------|
| `click` на клетке | `openCell(x, y)` | Открытие клетки |
| `contextmenu` на клетке | `toggleFlag(x, y)` | Установка/снятие флага |
| `click` на кнопке сложности | `changeDifficulty(level)` | Смена конфигурации |
| `click` на кнопке «Новая игра» | `initGame()` | Полный сброс |

 4. Возможные улучшения (Roadmap)

- [ ] Сохранение рекордов (LocalStorage)
- [ ] Звуковые эффекты
- [ ] Режим «Тёмная/Светлая тема»
- [ ] Анимация взрыва
- [ ] Подсветка неправильных флажков при проигрыше
