# divisibilty-check
#include <stdio.h>

int main() {
    int num;

  printf("Enter a number: ");
    scanf("%d", &num);

   if (num % 7 == 0 && num % 11 == 0)
        printf("%d is divisible by both 7 and 11.\n", num);
    else if (num % 7 == 0)
        printf("%d is divisible by 7.\n", num);
    else if (num % 11 == 0)
        printf("%d is divisible by 11.\n", num);
    else
        printf("%d is not divisible by 7 or 11.\n", num);

  return 0;
}
