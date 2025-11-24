
# Data Preparation

### Using Sample Data
The repository comes with synthetic URLs for initial testing.


### Using Real URLs
Create a CSV file with real URLs in the following format:
```csv
url,label
https://example.com,0
http://phishingsite.ru/login,1
https://google.com,0
http://fakebank.com@realbank.com,1
```
Save as `data/sample_urls.csv`.

### Tips
* label = 0 means legitimate, 1 means phishing.
* Use reliable sources like PhishTank or OpenPhish for production datasets.


