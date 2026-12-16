my-first-c-programms

#include <stdio.h>
int main () {
int age;

printf ("Enter numbers: ");
scanf ("%d", &age);

if (age >= 18) {
printf ("Adult\n");
} else {
printf ("Child\n");
}
return 0;
}