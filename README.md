i = 1
while i <= 100:
    print(i)
    i += 1
2️⃣ Fan Regulator Simulation (1 → 5 → 1)
python
# Increasing from 1 to 5
i = 1
while i <= 5:
    print(i)
    i += 1

# Decreasing from 4 back to 1
i = 4
while i >= 1:
    print(i)
    i -= 1
3️⃣ Print Even Numbers (1–100)
python
i = 2
while i <= 100:
    print(i)
    i += 2
4️⃣ Print Odd Numbers (1–100)
python
i = 1
while i <= 100:
    print(i)
    i += 2
5️⃣ Sum of Numbers (1 → n)
python
n = int(input("Enter a number: "))
i = 1
total = 0

while i <= n:
    total += i
    i += 1

print("Sum from 1 to", n, "=", total)
6️⃣ Factorial of a Number
python
n = int(input("Enter a number: "))
i = 1
fact = 1

while i <= n:
    fact *= i
    i += 1

print("Factorial of", n, "=", fact)
7️⃣ Reverse a Number
python
num = int(input("Enter a number: "))
rev = 0

while num > 0:
    digit = num % 10
    rev = rev * 10 + digit
    num //= 10

print("Reversed number:", rev)
8️⃣ Palindrome Check
python
num = int(input("Enter a number: "))
temp = num
rev = 0

while temp > 0:
    digit = temp % 10
    rev = rev * 10 + digit
    temp //= 10

if num == rev:
    print(num, "is a Palindrome")
else:
    print(num, "is not a Palindrome")
9️⃣ Count Digits in a Number
python
num = int(input("Enter a number: "))
count = 0

while num > 0:
    num //= 10
    count += 1

print("Number of digits:", count)
🔟 Sum of Digits
python
num = int(input("Enter a number: "))
total = 0

while num > 0:
    digit = num % 10
    total += digit
    num //= 10
