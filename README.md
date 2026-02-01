# python-that-accepts-a-string-and-calculate-the-number-of-digits-and-letters.
s = input("Input a string")
d=l=0
for c in s:
  if c.isdigit():
      d=d+1
  elif c.isalpha():
     l=l+1
else:
    pass
print("Letters", l)
print("Digits", d)

Output:

Input a string 12345
Letters 0
Digits 5

Input a string krithisha
Letters 9
Digits 0
