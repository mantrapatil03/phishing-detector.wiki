# Deployment


## Docker
```bash
docker build -t phishing-detection .
docker run -p 5000:5000 phishing-detection
```
## Docker Compose
````
docker-compose up
````

Mounts ./data and ./models for persistence.

## Production Tips
* > Use Gunicorn or Waitress for Flask
* > Cache HTML to avoid rate limits
* > Use Celery for batch scanning
* > Add Prometheus for monitoring
* > Implement authentication and rate limiting
































