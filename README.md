# Retail Billing System

## About the Project
The Retail Billing System is a simple Python program used to calculate the total bill of customers in a retail store. It accepts product prices and quantities, calculates the total amount, applies discounts based on purchase value, and displays the final payable amount.

## Objectives
- Calculate the total price of purchased products.
- Apply discounts based on purchase amount.
- Calculate the final bill after discount.
- Understand Python loops, conditional statements, and arithmetic operations.

## Technologies Used
- Python
- Input and Output Statements
- Loops
- Conditional Statements (if-elif-else)
- Arithmetic Operators

## Assumptions
- Customers can purchase multiple products.
- Discount is calculated based on the total purchase amount.
- A 10% discount is applied for bills of ₹5000 or above.
- A 5% discount is applied for bills of ₹2000 or above.
- No discount is applied for bills below ₹2000.

## Discount Rules

| Purchase Amount | Discount |
|---|---|
| ₹5000 and above | 10% |
| ₹2000 – ₹4999 | 5% |
| Below ₹2000 | 0% |

## Algorithm
1. Start the program.
2. Enter the number of products.
3. Input the price and quantity of each product.
4. Calculate the total bill.
5. Check the discount eligibility.
6. Calculate the discount amount.
7. Calculate the final bill.
8. Display total, discount, and final amount.
9. Stop.

## Sample Output

### Sample 1
Total Amount: ₹6000  
Discount: ₹600  
Final Bill: ₹5400

### Sample 2
Total Amount: ₹3000  
Discount: ₹150  
Final Bill: ₹2850

### Sample 3
Total Amount: ₹1500  
Discount: ₹0  
Final Bill: ₹1500

## Conclusion
The Retail Billing System successfully calculates the purchase amount and applies discounts based on billing conditions. This project helps understand the practical application of Python loops, conditional statements, and arithmetic operations in real-world billing systems.
