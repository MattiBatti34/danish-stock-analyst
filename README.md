# Danish Stock Analyst AI

En professionel AI-drevet aktieanalytiker der giver direkte, faktabaseret analyse af aktier. Ingen unødvendig snak - kun solid finansiel analyse på dansk.

## Features

- **Professionel aktieanalyse**: Tekniske og fundamentale analyser
- **Direkte kommunikation**: Klare buy/hold/sell anbefalinger
- **Dansk sprog**: Alle svar på dansk
- **Real-time data**: Aktuelle aktiekurser og markedsdata
- **TikTok integration**: Kort, præcis analyse til social media

## Tech Stack

- Python 3.10+
- Claude API (Anthropic)
- yfinance (aktiedata)
- pandas (dataanalyse)

## Installation

```bash
pip install -r requirements.txt
```

## Usage

```python
from analyst import StockAnalyst

analyst = StockAnalyst()
analysis = analyst.analyze("AAPL")
print(analysis)
```

## Environment Variables

```
ANTHROPIC_API_KEY=your_key_here
```
