# conversions
/*****convert binary to decimal******/
#include<stdio.h>
int main()
{
  int num,rem,weight=1,decimal=0;
  while(num!=0)
  {
    rem=binary%10;
    decimal=decimal+rem*weight;
    binary=binary/10;
    weight=weight*2;
  }
  printf("%d",decimal);
  return 0;
}
