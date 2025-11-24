# Deployment


## Docker
```bash
docker build -t phishing-detection .
docker run -p 5000:5000 phishing-detection
```
Includes ChromeDriver and model training.

## Docker Compose
````
docker-compose up
````

Mounts `./data` and `./models` for persistence.

## Production Recommendations
* Use Gunicorn or Waitress for Flask
* Cache HTML responses to avoid rate limits
* Implement Celery for batch scanning
* Add Prometheus for monitoring
* Implement authentication & rate limiting































