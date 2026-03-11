# silver-tribble
Demo Repo

Python that allows users to perform basic arithmetic operations. 

def calculator():
    print("Simple Calculator\nOptions: +, -, *, /")
    try:
        num1 = float(input("Enter first number: "))
        op = input("Enter operator: ")
        num2 = float(input("Enter second number: "))
        
        if op == '+': result = num1 + num2
        elif op == '-': result = num1 - num2
        elif op == '*': result = num1 * num2
        elif op == '/':
            result = num1 / num2 if num2 != 0 else "Error: Div by 0"
        else: result = "Invalid Operator"
        print("Result:", result)
    except ValueError:
        print("Invalid input")

calculator()
