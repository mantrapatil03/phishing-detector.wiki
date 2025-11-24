# Prediction


## CLI
```bash
python -m src.predict --url https://example.com
```
### Example Output:
```
Score: 0.12
Label: legit
Explanation: Contains HTTPS and no suspicious symbols

```
## API
```
python -m src.api
```
## Test with curl:
```
curl -X POST http://localhost:5000/scan -H "Content-Type: application/json" -d '{"url": "https://example.com"}'
```
## Health check:
```
curl http://localhost:5000/
```







