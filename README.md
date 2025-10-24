# convert-string-into-upper-case-using-functions-with-pointers.c

// c program to convert string into upper case  using functions with pointers.
#include <stdio.h>

void mystrlwr(char[]);

int main() {
    char a[]="amit";
    mystrlwr(a);
    return 0;
}

void mystrlwr(char p[])
{
    int a;
    while(*p){
    a=*p-32;
    printf("%c",a);
    p++;
    }
}
