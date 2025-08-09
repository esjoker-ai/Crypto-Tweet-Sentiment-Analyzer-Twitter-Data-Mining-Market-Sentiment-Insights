# Crypto-Tweet-Sentiment-Analyzer-Twitter-Data-Mining-Market-Sentiment-Insights
A robust Python tool that automates the process of mining cryptocurrency-related tweets from Twitter (X) using Selenium, extracting detailed engagement metrics, and performing sentiment analysis with VADER. Ideal for traders, researchers, and data analysts seeking actionable market sentiment insights.

# Crypto Tweet Sentiment Analyzer – Twitter Data Mining & Market Sentiment Insights

## 📌 Overview
**Crypto Tweet Sentiment Analyzer** is a Python-based automation tool that:
- Logs into **Twitter (X)** via Selenium WebDriver.
- Searches for tweets related to a given cryptocurrency keyword.
- Collects tweet details including author, username, timestamp, text, and engagement metrics (replies, reposts, likes, views).
- Performs **sentiment analysis** using the VADER model to classify tweets as Positive, Negative, or Neutral.
- Exports the processed dataset to CSV for further research and analysis.

This tool is designed for **cryptocurrency traders, market researchers, and data analysts** who want to gauge social media sentiment and engagement trends.

---

## 🚀 Features
- **Automated login** to Twitter (X).
- **Dynamic date range** search for fresh, relevant tweets.
- **Randomized delays** to reduce detection risk.
- **Advanced scraping** of engagement metrics (replies, reposts, likes, views).
- **VADER sentiment analysis** for text polarity classification.
- **CSV export** for downstream analytics.

---

## 🛠 Installation & Setup

### 1️⃣ Clone the repository
```bash
git clone https://github.com/yourusername/CryptoTweetSentimentAnalyzer.git
cd CryptoTweetSentimentAnalyzer
2️⃣ Install dependencies
bash
Copy
Edit
pip install selenium pandas nltk
Ensure that you have Microsoft Edge WebDriver installed, matching your browser version.

3️⃣ Download NLTK VADER Lexicon
python
Copy
Edit
import nltk
nltk.download('vader_lexicon')
📖 Usage
Run the script:

bash
Copy
Edit
python crypto.ipynb
Provide:

Twitter email/username

Twitter password (hidden input)

Search keyword (e.g., bitcoin)

The program will:

Log in and search for tweets

Scrape tweets with full details

Save results to tweets_full_data_<keyword>.csv

Perform sentiment analysis

📊 Sentiment Score Interpretation
Compound Score	Sentiment
> 0.05	Positive 😊
-0.05 to 0.05	Neutral 😐
< -0.05	Negative 😡

⚠️ Disclaimer
This tool is intended for educational and research purposes only.

Automated scraping may violate Twitter’s terms of service — use responsibly and at your own risk.

