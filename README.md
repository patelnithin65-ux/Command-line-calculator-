# Command-line-calculator-
import operator

class Calculator:
    def __init__(self):
        self.operations = {
            'add': operator.add,
            'subtract': operator.sub,
            'multiply': operator.mul,
            'divide': operator.truediv
        }

    def get_input(self):
        while True:
            try:
                num1 = float(input('Enter first number: '))
                num2 = float(input('Enter second number: '))
                operation = input('Enter operation (add, subtract, multiply, divide): ').strip().lower()
                if operation in self.operations:
                    return num1, num2, operation
                else:
                    print('Invalid operation. Please try again.')
            except ValueError:
                print('Invalid input. Please enter numeric values.')

    def calculate(self):
        while True:
            num1, num2, operation = self.get_input()
            result = self.operations[operation](num1, num2)
            print(f'The result of {operation} between {num1} and {num2} is: {result}')
            if input('Do you want to perform another calculation? (yes/no): ').strip().lower() != 'yes':
                break

if __name__ == '__main__':
    calc = Calculator()
    calc.calculate()
