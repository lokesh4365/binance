# Setup Guide: Binance Trading Bot

## Prerequisites
- Python 3.7+
- pip package manager
- Binance Testnet account

## Complete Setup Instructions

### Step 1: Create Binance Testnet Account

1. Visit: https://testnet.binancefuture.com
2. Sign up (can use your regular Binance credentials)
3. Verify email and set up 2FA

### Step 2: Generate API Credentials

1. Log in to testnet account
2. Click on **Account** (top-right corner)
3. Select **API Management**
4. Click **Create API** button
5. Label it "Trading Bot" 
6. Set restrictions:
   - ✓ Futures Trading (REQUIRED)
   - ✓ Enable Reading (for order queries)
7. **Copy and save** both:
   - API Key
   - Secret Key (never share this!)

### Step 3: Fund Your Testnet Account

1. Go to **Wallet** → **Deposit Fiat** (or similar)
2. Add initial USDT balance (10-100 USDT recommended)
3. Wait for confirmation

### Step 4: Setup Project Environment

#### Option A: Using macOS/Linux Terminal

```bash
# Navigate to project directory
cd /Users/kalisettilokesh/py.project

# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Create .env file with credentials
cp .env.example .env

# Edit .env file with your credentials
nano .env  # or use your preferred editor
```

**Edit .env file with:**
```
BINANCE_API_KEY=your_api_key_here
BINANCE_API_SECRET=your_api_secret_here
USE_TESTNET=True
```

#### Option B: Using Windows PowerShell

```powershell
# Navigate to project directory
cd C:\Users\YourUsername\py.project

# Create virtual environment
python -m venv venv

# Activate virtual environment
.\venv\Scripts\Activate

# Install dependencies
pip install -r requirements.txt

# Create .env file
Copy-Item .env.example .env

# Edit .env file with your credentials
notepad .env
```

### Step 5: Verify Installation

```bash
# Test imports
python -c "from binance import UMFutures; print('✓ Binance library installed')"

# Test bot initialization
python quickstart.py
```

## Running the Bot

### Interactive CLI Mode (Recommended for beginners)

```bash
python cli.py
```

Then follow the menu:
1. Initialize Bot (enter API credentials or load from .env)
2. Choose order type
3. Enter parameters
4. Confirm execution

### Programmatic Mode (For developers)

```python
from bot import BasicBot
import os
from dotenv import load_dotenv

load_dotenv()

# Initialize
bot = BasicBot(
    api_key=os.getenv("BINANCE_API_KEY"),
    api_secret=os.getenv("BINANCE_API_SECRET"),
    testnet=True
)

# Place order
order = bot.place_market_order("BTCUSDT", "BUY", 0.01)
print(f"Order ID: {order['orderId']}")
```

## Troubleshooting

### Error: "No module named 'binance'"
**Solution:** Run `pip install -r requirements.txt`

### Error: "API connection failed"
**Solutions:**
- Check API key and secret are correct
- Ensure testnet account has funds
- Verify internet connection
- Check firewall/VPN settings
- Make sure API key has Futures Trading enabled

### Error: "Cannot find .env file"
**Solution:** Run `cp .env.example .env` and add credentials

### Error: "Invalid symbol BTCUSDT"
**Solution:** Use full uppercase symbol: `BTCUSDT` not `btcusdt`

### Error: "Insufficient balance"
**Solutions:**
- Add funds to testnet account via faucet
- Check for open positions using margin
- Wait for pending deposits

## File Structure

```
/Users/kalisettilokesh/py.project/
├── bot.py                  # Core trading bot class
├── cli.py                  # Interactive CLI interface
├── config.py               # Configuration management
├── utils.py                # Utility functions
├── quickstart.py           # Quick start example
├── requirements.txt        # Python dependencies
├── .env.example            # Example environment file
├── .gitignore             # Git ignore file
├── README.md              # Full documentation
├── SETUP.md               # This file
└── trading_bot.log        # Log file (created on first run)
```

## Key Modules

### bot.py - Core Bot Engine
- `BasicBot` class with all trading functionality
- Methods for market, limit, and OCO orders
- Order management and account info

### cli.py - User Interface
- Interactive menu system
- Input validation
- Order confirmation display
- Pretty formatting

### config.py - Configuration
- Environment variable management
- API endpoint configuration
- Trading constants and defaults

### utils.py - Utilities
- Formatting functions
- Validation functions
- Calculation functions (fees, P&L)

## Security Best Practices

### ⚠️ IMPORTANT FOR PRODUCTION

1. **Never commit .env to git**
   - Already in .gitignore
   - Keep API keys secret

2. **Use IP Whitelist**
   - In Binance API settings
   - Restrict to your IP address

3. **Minimize API Permissions**
   - Enable only "Futures Trading"
   - Disable unnecessary features

4. **Rotate Credentials Regularly**
   - Update API keys periodically
   - Delete old keys

5. **Monitor Account Activity**
   - Check login history
   - Review API access logs

## Common Trading Scenarios

### Scenario 1: Buy with Limit Order

```bash
python cli.py
# Menu: 3 (Place Limit Order)
# Symbol: BTCUSDT
# Side: BUY
# Quantity: 0.01
# Price: 45000
```

### Scenario 2: Set Up Stop Loss

```bash
python cli.py
# Menu: 4 (Place OCO Order)
# Symbol: BTCUSDT
# Side: BUY
# Quantity: 0.01
# Price: 45000 (buy limit)
# Stop Price: 40000 (trigger)
# Stop Limit Price: 39900 (sell at this price)
```

### Scenario 3: Quick Market Buy

```bash
python cli.py
# Menu: 2 (Place Market Order)
# Symbol: BTCUSDT
# Side: BUY
# Quantity: 0.01
```

## Tips & Tricks

### Testing with Small Amounts
Start with very small quantities (0.001-0.01) to test functionality without risk.

### Understanding Logs
Check `trading_bot.log` for detailed information:
- All API requests and responses
- Error messages with context
- Execution timestamps

### Using the Testnet Faucet
Testnet testnet periodically need to be replenished. Watch for faucet announcements.

### Monitoring Orders
Use menu option 5 to view all open orders
Use menu option 7 to check specific order status

## Next Steps After Setup

1. ✓ Create testnet account
2. ✓ Generate API credentials
3. ✓ Run setup.py (this guide)
4. ✓ Test bot with small orders
5. → Implement additional features
6. → Move to mainnet with extreme caution

## Learning Resources

- **Binance Futures Testnet**: https://testnet.binancefuture.com/
- **API Documentation**: https://binance-docs.github.io/apidocs/futures/en/
- **python-binance Library**: https://github.com/sammchardy/python-binance
- **Trading Concepts**: https://www.investopedia.com/terms/f/futures.asp

## Getting Help

### Common Issues
1. Check the Troubleshooting section above
2. Review `trading_bot.log` for error details
3. Verify all API credentials are correct

### Further Assistance
- Binance Support: support.binance.com
- API Issues: dev.binance.vision
- Python Issues: stackoverflow.com

---

**Setup Guide Version**: 1.0
**Last Updated**: November 21, 2025
**Status**: Ready to Use ✓
