# M2-D4
AIM:
Write a C program to check the input entered by the user is palindrome or not using for loop.
PROGRAM:
```
#include <stdio.h>
int main()
{
    int n,temp,r,rev=0;
    scanf("%d",&n);
    temp=n;
    for(;n>0;n=n/10)
    {
        r=n%10;
        rev=rev*10 + r;
    }
    if(temp==rev)
    {
        printf("Palindrome Number");
    }
    else
    {
        printf("Not a Palindrome Number");
    }
    
}
```
OUTPUT:
<img width="765" height="291" alt="image" src="https://github.com/user-attachments/assets/e3ce1c62-3b26-406a-814a-1dcfc2f5cba4" />
RESULT:
Thus the code run successfully!
