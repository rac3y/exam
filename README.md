# exam-project — «Библиотека»

Двухстраничное веб-приложение: регистрация/вход и панель администратора для управления книгами
(название, автор, год издания, жанр). Стек: Node.js (Express), HTML, Tailwind CSS 4, Vite, Firebase
(Authentication + Cloud Firestore).

## Установка
```bash
npm install
cp .env.example .env   # вписать ключи Firebase (Project settings -> Web app)
```

## Firebase
1. Создать проект, включить Authentication (Email/Password) и Cloud Firestore.
2. Вставить правила из `firestore.rules` (Firestore -> Rules).
3. Зарегистрировать пользователя на `/register.html`, затем в Firestore в `users/{uid}`
   изменить поле `role` с `user` на `admin`.

## Сборка и запуск
```bash
npm run build
npm start        # http://localhost:3000
```
Режим разработки: `npm run dev`.

## Docker
```bash
docker build -t exam-library .
docker run --rm -p 3000:3000 --env-file .env exam-library
```

## Проверка
- Обычный пользователь после входа видит «Нет доступа».
- Администратор попадает на `admin.html`: добавление, изменение (✓), удаление, выход.


## Автор
Девяткин Никита Максимович, группа ПР25.106

Проект: приложение «Библиотека» (Express, Tailwind CSS, Firebase, Docker).