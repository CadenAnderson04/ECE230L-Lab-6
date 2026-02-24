# Number Theory: Addition

In this lab you've learned the basics of number theory as it relates to addition.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Team 1: Caden Anderson, Brolen Gumb

## Lab Summary
In this lab we learned how to implement an XOR representation
of a light switch. We implemented a single bit adder as well as
a full bit adder and learned how to combine two full adders to
represent a two bit adder on a Basys3 board.

## Lab Questions

### 1 - How might you add more than two bits together?
  *By using a half adder, you can add two bits together to equal a sum & carry output. In order to add more than two bits you must implement a full-adder by including an additional half-adder & OR gate. The second half-adder will accept the third input along with the sum output of the first half-adder. The OR gate will accept the carry-output from both half-adders to output a new carry-output. This will allow 3 inputs, for each additional input another half-adder & OR gate must be included.
    
### 2 - What is the importance of the XOR gate in an adder?
* This acts as the carry operator, if both inputs are equal to 1 the XOR will output a 0.
    
### 3 - What is the largest number a two bit adder can handle? What happens when you go over?
The largest number that can be represented by a two bit sum is the decimal value of 6. 
Anything over the value of 6 is an incorrect sum via overflow. When an overflow occurs, it does
not always mean the resulting 3 bit sum is incorrect. The sum is correct if and only if both 
carries from each column performing addition are equal. This can be represented by C1 ⊕ C2. 
If the carries are different the resulting sum is incorrect.
