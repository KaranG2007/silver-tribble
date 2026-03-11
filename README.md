# silver-tribble
Demo Repo
# Simple Python Program - Hello World with Functions

def greet(name):
    """A function that greets a person by name."""
    return f"Hello, {name}! Welcome to Python."

def add_numbers(a, b):
    """A function that adds two numbers."""
    return a + b

def main():
    """Main function to demonstrate the above functions."""
    # Greet the user
    greeting = greet("KaranG2007")
    print(greeting)
    
    # Add two numbers
    result = add_numbers(10, 20)
    print(f"10 + 20 = {result}")
    
    # Simple loop
    print("\nCounting from 1 to 5:")
    for i in range(1, 6):
        print(f"  {i}")

if __name__ == "__main__":
    main()
