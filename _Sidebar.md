## Calculator

#include<stdio.h>
#include<stdlib.h>
int main()
{
    float a,b;
    float c;
    char x;
    printf("Enter char");
    scanf("%c",&x);
    printf("Enter a and b");
    scanf("%f %f",&a,&b);
    if(x=='+')
       {
            c=a+b;
            printf("sum=%f",c);
       }
    else if(x=='-')
        {
            c=a-b;
            printf("difference=%f",c);
        }
    else if (x=='*')
        {
            c=a*b;
            printf("product=%f",c);
        }
    else if (x=='/')
    {
        c=a/b;
        printf("Qutient=%f",c);
    }
    else
        exit(0);
}
