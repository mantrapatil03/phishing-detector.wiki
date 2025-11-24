# Prediction


## CLI Prediction
```bash
python -m src.predict --url https://example.com
```
### Example Output:
```
Score: 0.12
Label: legit
Explanation: Contains HTTPS and no suspicious symbols

```
## API Prediction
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
### Tips
* Use API for bulk or automated scanning.
* JSON response provides explanation for model decisions.






