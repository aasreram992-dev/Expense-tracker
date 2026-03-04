# Python Expense Tracker

This is a simple Python program that helps users track their monthly expenses.  
The program asks for income and different expense categories, calculates the total expenses, and shows the remaining balance.

## Features
- Takes monthly income as input
- Records expenses for different categories
- Calculates total expenses
- Displays remaining balance


# Python expense tracker 

# Step 1 : Get income 
income = int(input("Enter your monthly income: "))

# Step 2 : Get expenses
catogory1 = ["Rent", "Groceries", "utilities", "Transportation", "Entertainment", "other"]
expenses = [] # to store expenses for each category

# step 3: Get expenses from the user 

for catagory in catogory1:
    expense = int(input(f"Enter your monthly {catagory} expenses: "))
    expenses.append(expense)

# step 4: calculate total expenses 
total_expenses = sum(expenses)

# remaining balance
remaining_balance = income - total_expenses

#  step 5 : display the results
print("\n---Budget summary---")
print(f"Monthly income: {income}")
print(f"Total expenses: {total_expenses}")
print(f"Remaining balance: {remaining_balance}")

# Step 6 : budget analysis
if remaining_balance > 0:
    print("You are within your budget. Good job!")
elif balance < 0:
    print("You are over your budget. consider reducing your expenses.")
else:
    print("You have exactly balanced your budget. be careful to avoid overspending. ")
