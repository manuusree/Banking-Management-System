# Banking-Management-System
import json
import os

FILE_NAME = "accounts.json"

class BankAccount:
    def __init__(self, name, balance=0):
        self.name = name
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount
        return f"Deposited ₹{amount}. New Balance: ₹{self.balance}"

    def withdraw(self, amount):
        if amount > self.balance:
            return "Insufficient funds"
        self.balance -= amount
        return f"Withdrawn ₹{amount}. New Balance: ₹{self.balance}"

def load_accounts():
    if os.path.exists(FILE_NAME):
        with open(FILE_NAME, "r") as f:
            return json.load(f)
    return {}

def save_accounts(accounts):
    with open(FILE_NAME, "w") as f:
        json.dump(accounts, f, indent=4)

def create_account(name):
    accounts = load_accounts()
    if name in accounts:
        print("Account already exists.")
        return
    accounts[name] = 0
    save_accounts(accounts)
    print("Account created successfully.")

def perform_action(name):
    accounts = load_accounts()
    if name not in accounts:
        print("Account not found.")
        return

    account = BankAccount(name, accounts[name])

    while True:
        print("\n1. Deposit\n2. Withdraw\n3. Check Balance\n4. Exit")
        choice = input("Choose: ")

        if choice == "1":
            amount = float(input("Enter amount: "))
            print(account.deposit(amount))
        elif choice == "2":
            amount = float(input("Enter amount: "))
            print(account.withdraw(amount))
        elif choice == "3":
            print(f"Balance: ₹{account.balance}")
        elif choice == "4":
            break

    accounts[name] = account.balance
    save_accounts(accounts)

if __name__ == "__main__":
    while True:
        print("\n1. Create Account\n2. Access Account\n3. Exit")
        option = input("Choose: ")

        if option == "1":
            create_account(input("Enter name: "))
        elif option == "2":
            perform_action(input("Enter name: "))
        elif option == "3":
            break
