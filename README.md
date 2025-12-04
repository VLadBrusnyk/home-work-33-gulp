# Gulp Project

## Мета завдання

Створити веб-проєкт з використанням **Gulp**, демонструючи здобуті навички роботи з інструментом автоматизації.

## Функціонал

### 🔧 Основні можливості

1. **Компіляція SCSS → CSS**

   - Автоматична компіляція SCSS файлів у CSS
   - Підтримка вкладених стилів та змінних SCSS
   - Генерація source maps для зручної відладки

2. **PostCSS обробка**

   - **Autoprefixer** — автоматичне додавання вендорних префіксів для підтримки останніх 5 версій браузерів
   - **MQPacker** — об'єднання однакових медіа-запитів в один блок
   - **Sort CSS Media Queries** — сортування медіа-запитів для оптимізації

3. **Мінімізація CSS**

   - Створення мінімізованої версії CSS (`style.min.css`) за допомогою cssnano
   - Видалення коментарів, пробілів та оптимізація коду

4. **Форматування коду**

   - **CSSComb** — автоматичне сортування та форматування CSS властивостей за налаштованими правилами

5. **Live Reload**

   - **BrowserSync** — автоматичне оновлення браузера при зміні файлів
   - Миттєва синхронізація змін SCSS, HTML та JS файлів

6. **Build система**
   - Збірка проекту для продакшену в папку `dist/`
   - Копіювання HTML, CSS та JS файлів
   - Автоматичне очищення папки збірки перед новою збіркою

### 📋 Доступні команди

| Команда         | Опис                                              |
| --------------- | ------------------------------------------------- |
| `npm run watch` | Запуск режиму спостереження з live reload         |
| `npm run dev`   | Компіляція SCSS в режимі розробки (з source maps) |
| `npm run scss`  | Компіляція SCSS (звичайна + мінімізована версія)  |
| `npm run comb`  | Форматування SCSS файлів за допомогою CSSComb     |
| `npm run build` | Збірка проекту для продакшену                     |

### ⚙️ Gulp Tasks

- **`scssBase`** — базова компіляція SCSS з autoprefixer та об'єднанням медіа-запитів
- **`scssDev`** — компіляція для розробки з source maps (без autoprefixer)
- **`scssMin`** — компіляція з мінімізацією через cssnano
- **`scssComb`** — форматування SCSS файлів
- **`watchTask`** — спостереження за змінами файлів
- **`buildHTML/buildJS/buildCSS`** — копіювання файлів для продакшен збірки
- **`cleanFolder`** — очищення папки dist перед збіркою

---

## Структура проєкту

```bash
gulp_js_hm33/
├── src/
│   └── scss/
│       ├── style.scss        # Головний файл стилів
│       └── _variables.scss   # Змінні (кольори, шрифти, відступи)
├── assets/
│   ├── css/
│   │   ├── style.css         # Скомпільований CSS
│   │   └── style.min.css     # Мінімізований CSS
│   └── js/
│       └── main.js           # JavaScript
├── gulpfile.js               # Конфігурація Gulp
├── package.json              # Залежності проєкту
├── index.html                # Головна сторінка
├── .csscomb.json             # Налаштування CSSComb
├── .prettierrc               # Налаштування Prettier
└── .gitignore
```

---

## Використані технології та плагіни

| Плагін                                                                                            | Призначення                   |
| ------------------------------------------------------------------------------------------------- | ----------------------------- |
| [gulp](https://www.npmjs.com/package/gulp)                                                        | Таск-раннер для автоматизації |
| [gulp-sass](https://www.npmjs.com/package/gulp-sass) + [sass](https://www.npmjs.com/package/sass) | Компіляція SCSS → CSS         |
| [browser-sync](https://www.npmjs.com/package/browser-sync)                                        | Live reload сервер            |
| [autoprefixer](https://www.npmjs.com/package/autoprefixer)                                        | Вендорні префікси             |
| [cssnano](https://www.npmjs.com/package/cssnano)                                                  | Мінімізація CSS               |
| [gulp-csscomb](https://www.npmjs.com/package/gulp-csscomb)                                        | Форматування CSS коду         |
| [css-mqpacker](https://www.npmjs.com/package/css-mqpacker)                                        | Об'єднання медіа-запитів      |
| [sort-css-media-queries](https://www.npmjs.com/package/sort-css-media-queries)                    | Сортування медіа-запитів      |
| [gulp-postcss](https://www.npmjs.com/package/gulp-postcss)                                        | PostCSS обробка               |
| [gulp-rename](https://www.npmjs.com/package/gulp-rename)                                          | Перейменування файлів         |
| [del](https://www.npmjs.com/package/del)                                                          | Видалення файлів/папок        |

---

## Скрипти у package.json

```bash
"scripts": {
  "dev": "gulp dev",
  "watch": "gulp watch",
  "scss": "gulp scss",
  "comb": "gulp comb",
  "build": "gulp build"
}
```
