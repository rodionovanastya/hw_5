FROM python:3.14-slim
WORKDIR /app

# Установка зависимостей из requirements.txt
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Файлы, нужные серверу во время работы, включая расписание
COPY server.py tools.py schedule.json ./

# Сервер слушает все интерфейсы внутри контейнера
EXPOSE 8000
CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]