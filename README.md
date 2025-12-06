# CodeAlpha_STOCK-PORTFOLIO-TRACKER
# Hardcoded stock prices
stock_prices = {
    "AAPL": 180,
    "TSLA": 250,
    "GOOGL": 130,
    "AMZN": 145,
    "MSFT": 310
}

portfolio = {}  # to store user-entered stocks and quantity

print("====== STOCK PORTFOLIO TRACKER ======\n")
print("Available Stocks & Prices:")
for stock, price in stock_prices.items():
    print(f"{stock}: ${price}")
print("\nEnter 'done' to finish.\n")

# Take user input
while True:
    stock_name = input("Enter stock name: ").upper().strip()

    if stock_name == "DONE":
        break

    if stock_name not in stock_prices:
        print("Invalid stock! Please choose from the available list.\n")
        continue

    try:
        qty = int(input("Enter quantity: "))
    except ValueError:
        print("Please enter a valid number!\n")
        continue

    portfolio[stock_name] = portfolio.get(stock_name, 0) + qty
    print(f"Added {qty} shares of {stock_name}.\n")

# Calculate total investment
total_value = 0
print("\n===== PORTFOLIO SUMMARY =====")
for stock, qty in portfolio.items():
    price = stock_prices[stock]
    value = qty * price
    total_value += value
    print(f"{stock} - {qty} shares × ${price} = ${value}")

print(f"\nTOTAL INVESTMENT VALUE = ${total_value}")

# Optional: Save to file
save = input("\nDo you want to save the results? (yes/no): ").lower()

if save == "yes":
    file_type = input("Choose file type (txt/csv): ").lower()

    if file_type == "txt":
        with open("portfolio_output.txt", "w") as f:
            f.write("Stock Portfolio Summary\n")
            for stock, qty in portfolio.items():
                f.write(f"{stock}: {qty} shares @ ${stock_prices[stock]}\n")
            f.write(f"\nTotal Investment: ${total_value}")
        print("Saved as portfolio_output.txt")

    elif file_type == "csv":
        with open("portfolio_output.csv", "w") as f:
            f.write("Stock,Quantity,Price,Value\n")
            for stock, qty in portfolio.items():
                value = qty * stock_prices[stock]
                f.write(f"{stock},{qty},{stock_prices[stock]},{value}\n")
            f.write(f"Total,,,{total_value}")
        print("Saved as portfolio_output.csv")

    else:
        print("Invalid file type. Not saved.")

print("\nThank you for using Stock Portfolio Tracker!")
