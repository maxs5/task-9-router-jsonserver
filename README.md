# Task 9 Router + JSON Server

## Стек
- Create React App
- React Router
- JSON Server 0.17.4

## Маршруты
- `/` — главная со списком задач (добавление, поиск, сортировка)
- `/task/:id` — страница задачи (полный текст, редактирование, удаление, кнопка "Назад")
- `/404` — страница ошибки

## Запуск
```bash
npm install
npm run server
npm start
```

- JSON Server: `http://localhost:3001/todos`
- Frontend: `http://localhost:3000`
