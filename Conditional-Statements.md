Often, business scenario requires to execute different set of action based on condition. It can be achieved using the conditional statements in Python. 


Simple if Statement

Syntax:  

if condition or expression:
	True condition statement(s) to execute
	
The keyword "if" denotes the start for condition check.  It check the condition followed by it and executes the statement(s) if the condition returns boolean True. Otherwise it will not execute the statements below it.
Colon(:) specifies the start of if block. Indentation is required for the statements to be executed as it represent the set of statement inside the if block.

if..else Statement

This statement allows to specify the statements or action to be taken whenever the if condition fails.

Syntax:

If Condition or expression: 
	True Condition Statement(s) to execute
else:
	False Condition Statement(s) to execute

if..elif..else Statement

Multiple conditions can be tested using this statement.  If statement fails then, elif condition is checked to determine whether to execute elif statements or not. If elif condition is failed, else block is executed.  This is also called as conditional branching.

if Condition or expression1:
	True Condition1 Statement(s) to execute
Elif Condition or expression2:
	True Condition2 Statement(s) to execute
else:
	False Condition Statement(s) to execute


Note: 

	1. Make sure the colon(:) and Identation is correct as per the syntax above. 
	2.  if, elif, else are keywords in Python and are case sensitive.


Let us see simple examples on each of the if statements. 

Simple if Statement.

Perform subtraction only if the first number is larger than second number.

A = int(input("Enter a number A:"))
B = int(input("Enter a number B:"))

if A>B:
	print("Difference between the number is:",A-B)
print("End of the program")
	
Note: Input Statements always accept strings. To convert it to integer, int keyword is used infront of the input statement.


if..else Statement:

Find biggest of two numbers

a = int(input("Enter a number A:"))
b = int(input("Enter a number B:"))

if a>b:
	print("Biggest number is:",a)
else:
	print("Biggest number is:",b)
print("End of Program")

if..Elif Statement:

Calculate the total current bill charged to the customer based on the unit consumed.

unit = int(input("Enter the unit consumed:"))

if unit<100:
	print("EB Charged to the Customer is ",unit*2," (unit*2)")
elif unit>=100 and unit<=200:
	print("EB Charged to the Customer is ", unit*10," (unit*10)")
else :
	print("EB Charged to the Customer is ",unit*15," (unit*15)")
	
print("End of Program")

Note:  Python 3 disallows mixing the use of tab and spaces for indentation. Recommended is used to spaces for indentation. Any code in python2 with a mixture of  tab and space indentation needs to be converted to using space indentation.
