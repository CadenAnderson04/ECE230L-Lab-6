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

### 2 - What is the importance of the XOR gate in an adder?

### 3 - What is the largest number a two bit adder can handle? What happens when you go over?
The largest number that can be represented by a two bit sum is the decimal value of 6. 
Anything over the value of 6 is an incorrect sum via overflow. When an overflow occurs, it does
not always mean the resulting 3 bit sum is incorrect. The sum is correct if and only if both 
carries from each column performing addition are equal. This can be represented by C1 ⊕ C2. 
If the carries are different the resulting sum is incorrect.
