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
      num = int(input("Enter a number: "))
      temp = num
      rev = 0
      while temp > 0:
         rev = (10 * rev) + (temp % 10)
         temp = temp // 10
         if rev == num:
            print("The number is a palindrome.")
         else:
            print("The number is not a palindrome.")
## Output
<img width="540" height="360" alt="image" src="https://github.com/user-attachments/assets/bfe5c4b5-0076-42e8-846c-229c4ac41488" />
<img width="540" height="352" alt="image" src="https://github.com/user-attachments/assets/30f39621-1a57-43a0-90d3-a3257ae378ef" />

## Result
Successfully wrote a Python program that checks whether a given number is a palindrome using loops.
