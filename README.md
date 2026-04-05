# LADA Rental Website

Этот репозиторий содержит статический сайт аренды автомобилей ЛАДА и простой сервер на Node.js.

## 📁 Структура репозитория

```
./
├── code/            # Основные файлы сайта
│   ├── index.html
│   ├── admin.html
│   ├── styles.css
│   ├── script.js
│   └── admin.js
├── IMAGES/          # Изображения сайта
├── package.json     # Конфигурация Node.js проекта
├── server.js        # Простой Express сервер для раздачи сайта
├── .gitignore
└── README.md
```

## 🚀 Запуск локально

1. Установите [Node.js](https://nodejs.org/) (версия 16+).
2. Откройте терминал в папке проекта:
   ```bash
   cd "c:\\Users\\user\\Desktop\\аренда машин"
   ```
3. Установите зависимости:
   ```bash
   npm install
   ```
4. Запустите сервер:
   ```bash
   npm start
   ```
5. Откройте в браузере:
   ```
   http://localhost:3000
   ```

## 🌐 Админ-панель

- Откройте: `http://localhost:3000/admin.html`
- Пароль администратора: `admin_lada`

## 📌 Как выложить репозиторий на GitHub

Если у вас установлен `git`, выполните:

```bash
cd "c:\\Users\\user\\Desktop\\аренда машин"
git init
git add .
git commit -m "Initial commit with static site and server"
```

Затем создайте репозиторий на GitHub вручную и добавьте удалённый адрес:

```bash
git remote add origin https://github.com/<your-user>/<your-repo>.git
git branch -M main
git push -u origin main
```

## 🧩 Что добавлено

- `server.js` — простой Express-сервер, который раздаёт папку `code/`.
- `package.json` — описание проекта и зависимость от Express.
- `.gitignore` — чтобы исключить `node_modules` и временные файлы.

## 💡 Примечание

В текущем окружении терминал не видит `git` и `node`, поэтому загрузку на GitHub и запуск сервера нужно сделать на вашей машине после установки Node.js и Git.
