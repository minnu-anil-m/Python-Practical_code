# Python-Practical_code
Python_Diamond_Pattern


n = int(input("Enter input: "))

for i in range(1, n+1):
    
    print(" " * (n-i), end="")
    
    for j in range(i):
        print(chr(65 + j), end=" ")
        
    print()
    
for i in range(n-1, 0, -1):
    
    print(" " * (n-i), end="")
    
    for j in range(i):
        print(chr(65+j), end=" ")
        
    print()



online compiler link -https://www.programiz.com/online-compiler/8udmCIaWhH9WU
