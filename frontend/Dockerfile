
# Базовый образ Node.js
FROM node:18

# Рабочая директория
WORKDIR /app

# Копируем файлы зависимостей
COPY package.json package.json
COPY package-lock.json package-lock.json

# Устанавливаем зависимости
RUN npm install

# Копируем файлы проекта
COPY . .

# Собираем React-приложение
RUN npm run build

# Запускаем сервер для раздачи собранного фронтенда
CMD ["npx", "-y", "http-server", "-p", "8000", "/app/build"]
