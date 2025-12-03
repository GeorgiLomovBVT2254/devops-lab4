# Используем базовый образ Python
FROM python:3.11-slim

# Устанавливаем рабочую директорию
WORKDIR /app

# Копируем файл зависимостей
COPY requirements.txt .

# Устанавливаем зависимости
RUN pip install -r requirements.txt

# Копируем исходный код приложения
COPY src/ .

# Определяем переменные окружения (будут подставлены из .env)
ENV SERVER_ADDR=${SERVER_ADDR}
ENV SERVER_PORT=${SERVER_PORT}
ENV DB_ADDR=${DB_ADDR}
ENV DB_USER=${DB_USER}
ENV DB_PASSWORD=${DB_PASSWORD}
ENV DB_PORT=${DB_PORT}
ENV DB_NAME=${DB_NAME}

# Открываем порт приложения
EXPOSE ${SERVER_PORT}

# Запускаем приложение
CMD ["python", "main.py"]

