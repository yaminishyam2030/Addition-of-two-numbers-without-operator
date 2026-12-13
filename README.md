# Addition-of-two-numbers-without-operator
We can add two numbers by using Half Adder 


C PROGRAM:
```c
#include<stdio.h>
int main()
{
int sum,carry,a,b;
printf("Enter two numbers:");
scanf("%d %d",&a,&b);
while(b!=0)
{
sum=a^b;
carry=(a&b)<<1;
a=sum;
b=carry;
}
printf("sum of two numbers:%d",sum);
return 0;
}
```