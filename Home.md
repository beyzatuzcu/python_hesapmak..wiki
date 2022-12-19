Welcome to the python_hesapmak. wiki!
print("Welcome to the calculator!")

# Get the user's choice of operation
print("Please choose an operation:")
print("1. Addition")
print("2. Subtraction")
print("3. Multiplication")
print("4. Division")

choice = input("Enter your choice (1/2/3/4): ")

# Get the two numbers to perform the operation on
num1 = float(input("Enter the first number: "))
num2 = float(input("Enter the second number: "))

# Perform the operation
if choice == '1':
    result = num1 + num2
    print("The result is", result)
elif choice == '2':
    result = num1 - num2
    print("The result is", result)
elif choice == '3':
    result = num1 * num2
    print("The result is", result)
elif choice == '4':
    result = num1 / num2
    print("The result is", result)
else:
    print("Invalid choice")