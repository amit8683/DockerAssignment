# 1. Base image
FROM python:3.10-slim

# 2. Metadata
LABEL maintainer="amit008683@gmail.com"
LABEL version="1.0"
LABEL description="A simple Flask web server running inside Docker"

# 3. Set working directory
WORKDIR /app

# 4. Copy files
COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt

COPY . .

# 5. Expose port
EXPOSE 5000

# 6. Run the app
CMD ["python", "app.py"]
