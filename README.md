# c-module-1c
# EX NO-1)c)-Finding whether a given character is alphabet or not.

# AIM: 
Write a C program to find whether the given character is alphabet or not.

# ALGORITHM: 
1)Get input from the user. 
2)Find whether the input is alphabet or not using isalpha() function. 
3)Use if else statement to print the result.

# PROGRAM:
```
#include <stdio.h>
#include <ctype.h>
int main()
{
    char ch;
    scanf("%c",&ch);
    if(isalpha(ch))
    printf("It is ALPHABET");
    else
    printf("It is NOT ALPHABET");
}
```

# OUTPUT: 
<img width="529" height="317" alt="image" src="https://github.com/user-attachments/assets/037d8d00-51bb-4125-b6cb-29b43b166150" />

# RESULT: 
Thus the program to find whether the given character is alphabet or not is executed successfully. 
