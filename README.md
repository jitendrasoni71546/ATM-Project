# ATM Project
money = 1000
transaction = []
PIN = "1234"

# 🔐 PIN Authentication
def authenticate():
    attempts = 3
    while attempts > 0:
        user_pin = input("Enter PIN: ")
        if user_pin == PIN:
            print("Access Granted\n")
            return True
        else:
            attempts -= 1
            print(f"Wrong PIN! Attempts left: {attempts}")
    print("Card Blocked!")
    return False


def display_balance():
    print("Balance:", money)


def deposit():
    global money
    amount = int(input("Enter amount: "))
    money += amount
    transaction.append(f"Deposit: ₹{amount}")
    print("Deposited")


def withdraw():
    global money
    amount = int(input("Enter amount: "))
    if amount > money:
        print("Insufficient balance")
    else:
        money -= amount
        transaction.append(f"Withdraw: ₹{amount}")
        print("Withdrawn")


def show_statement():
    if not transaction:
        print("No transactions")
    else:
        print("Statement:")
        for i in transaction:
            print(i)


def menu():
    while True:
        print("\n1 Balance")
        print("2 Deposit")
        print("3 Withdraw")
        print("4 Statement")
        print("5 Exit")
        choice = input("Enter choice: ")

        if choice == "1":
            display_balance()
        elif choice == "2":
            deposit()
        elif choice == "3":
            withdraw()
        elif choice == "4":
            show_statement()
        elif choice == "5":
            print("Thank you!")
            break
        else:
            print("Invalid choice")



if authenticate():
    menu()
