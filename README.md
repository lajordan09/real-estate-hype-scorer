# Real Estate Listing "Hype vs. Honesty" Scorer

A Python sentiment analysis tool built with **VADER** and **pandas** that evaluates property listing descriptions to measure emotional tone, count sales urgency signals, and flag common real estate euphemisms.

## Author
**LaQuita Jordan**  
MS Data Analytics Graduate Student | Real Estate Professional  

Combining hands-on real estate experience with Python and data analytics to build practical tools for buyers, agents, and investors.

## Why I Built This
Property listings often use marketing language to soften drawbacks (for example, *"cozy"* for small or *"fixer-upper"* for major repairs). This notebook helps buyers, agents, and investors quickly spot hyped language versus straightforward, fact-based descriptions.

## Features
- **Sentiment Polarity Scoring:** Uses `vaderSentiment` to score the emotional tone of each listing from `-1.0` (negative) to `+1.0` (positive).
- **Euphemism & Red-Flag Dictionary:** Scans descriptions for common real estate buzzwords (e.g., *cozy*, *charming*, *TLC*, *potential*, *won't last*) and translates their typical meaning.
- **0–100 Hype Score:** Combines flagged buzzwords, exclamation mark counts, and extreme positive sentiment into a single score.
- **Interactive Tester:** Lets you paste any Zillow or MLS listing description to get an instant score and plain-English verdict.

## How to Run It
### Option 1: Browser (JupyterLite / Google Colab)
1. Download `property_sentiment_analysis.ipynb` from this repo and open it in [JupyterLite](https://jupyter.org/try-jupyter) or [Google Colab](https://colab.research.google.com/).
2. Run the first cell to install the packages:
   ```python
   %pip install pandas vaderSentiment

3. Run the remaining cells to score the sample listings or test your own in the interactive cell.

### Option 2: Local (Windows / Mac / Linux)
```
Bash

pip install pandas vaderSentiment
jupyter notebook property_sentiment_analysis.ipynb
```
## Interactive Tester Demo
![Interactive Listing Tester Demo](interactive_tester_demo.png)


