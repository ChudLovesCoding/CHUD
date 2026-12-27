import random
# Stock Market App

cash = 100000
day = 1

stocks = {
    "Apple": 150.00,
    "Tesla": 250.00,
    "Nvida": 352.00,
    "MSFT": 452.00,
    "AMZN": 180.00,
    "GOOGL": 170.00,
    "META": 500.00
}

portfolio = {}

def show_stocks():
    print("\nAvailable Stocks:")
    for stock, price in stocks.items():
        print(f"- {stock}: ${price:.2f}")

def show_portfolio():
    print("\nYour Portfolio:")
    for stock, shares in portfolio.items():
        print(f"- {stock}: {shares} shares")

def buy_stock(stock, shares):
    global cash
    if stock in stocks:
        total_cost = stocks[stock] * shares
        if total_cost <= cash:
            cash -= total_cost
            portfolio[stock] = portfolio.get(stock, 0) + shares
            print(f"Bought {shares} shares of {stock} for ${total_cost:.2f}.")
        else:
            print("Insufficient funds to buy this stock.")
    else:
        print("Stock not found.")

def sell_stock(stock, shares):
    global cash
    if stock in portfolio and portfolio[stock] >= shares:
        total_revenue = stocks[stock] * shares
        cash += total_revenue
        portfolio[stock] -= shares
        if portfolio[stock] == 0:
            del portfolio[stock]
        print(f"Sold {shares} shares of {stock} for ${total_revenue:.2f}.")
    else:
        print("You do not own enough shares of this stock.")
def update_stock_prices():
    for stock in stocks:
        change_percent = random.uniform(-0.05, 0.05)  # Random change between -5% and +5%
        stocks[stock] *= (1 + change_percent)
        stocks[stock] = round(stocks[stock], 2)

def market_news():
    news_events = [
        "Tech stocks are on the rise due to new innovations.",
        "Market volatility increases as investors react to global events.",
        "Economic growth is expected to slow down in the coming months.",
        "New regulations may impact the tech industry.",
        "Investor confidence is high, leading to increased stock purchases."
    ]
    print("\nMarket News:")
    print(random.choice(news_events))
def main():
    global day
    while True:
        print(f"\nDay {day}:")
        print(f"Cash: ${cash:.2f}")
        show_stocks()
        show_portfolio()
        market_news()

        action = input("\nWhat would you like to do? (buy/sell/next/exit): ").strip().lower()

        if action == "buy":
            stock = input("Enter the stock name you want to buy: ").strip()
            shares = int(input("Enter the number of shares you want to buy: "))
            buy_stock(stock, shares)
        elif action == "sell":
            stock = input("Enter the stock name you want to sell: ").strip()
            shares = int(input("Enter the number of shares you want to sell: "))
            sell_stock(stock, shares)
        elif action == "next":
            update_stock_prices()
            day += 1
        elif action == "exit":
            print("Exiting the Stock Market App. Goodbye!")
            break
        else:
            print("Invalid action. Please try again.")
main()
