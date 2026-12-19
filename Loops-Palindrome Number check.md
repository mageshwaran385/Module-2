## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
<img width="670" height="438" alt="image" src="https://github.com/user-attachments/assets/3f87441d-58db-459f-9b24-98e1532a4de2" />

## Output
<img width="368" height="147" alt="image" src="https://github.com/user-attachments/assets/fb7a6578-7aed-4e9e-bc9c-9f7bc6326fe0" />

## Result
Thus, the Python program to check whether a given number is a palindrome using a while loop was written and executed successfully.
