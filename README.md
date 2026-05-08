# C-Programming--assignment
### NAME :  PRADEEPA B
### REG NO : 212225040308

# C Programming Lab Programs

## 1) Maximum of Three Numbers Without Logical Operators

### Question
Write a C program to find the maximum of three numbers without using logical operators.

### Code
```c
#include <stdio.h>

int main() {
    int a, b, c, max;

    printf("Enter three numbers: ");
    scanf("%d %d %d", &a, &b, &c);

    max = a;

    if (b > max)
        max = b;

    if (c > max)
        max = c;

    printf("Maximum = %d", max);

    return 0;
}
```

### Output
```
Enter three numbers: 10 25 15
Maximum = 25
```

---

## 2) Check Leap Year (Century / Non-Century)

### Question
Write a C program to check whether the given year is leap year or not and specify whether it is century leap year or non-century leap year.

### Code
```c
#include <stdio.h>

int main() {
    int year;

    printf("Enter year: ");
    scanf("%d", &year);

    if (year % 400 == 0)
        printf("%d is a Century Leap Year", year);
    else if (year % 100 == 0)
        printf("%d is Not a Leap Year", year);
    else if (year % 4 == 0)
        printf("%d is a Non-Century Leap Year", year);
    else
        printf("%d is Not a Leap Year", year);

    return 0;
}
```

### Output
```
Enter year: 2024
2024 is a Non-Century Leap Year
```

---

## 3) Alphabet / Digit / Special Character

### Question
Write a C program to check whether the entered character is alphabet / digit / special character. If alphabet, identify vowel or consonant.

### Code
```c
#include <stdio.h>

int main() {
    char ch;

    printf("Enter a character: ");
    scanf("%c", &ch);

    if ((ch >= 'A' && ch <= 'Z') || (ch >= 'a' && ch <= 'z')) {
        if (ch=='A'||ch=='E'||ch=='I'||ch=='O'||ch=='U'||
            ch=='a'||ch=='e'||ch=='i'||ch=='o'||ch=='u')
            printf("Vowel");
        else
            printf("Consonant");
    }
    else if (ch >= '0' && ch <= '9')
        printf("Digit");
    else
        printf("Special Character");

    return 0;
}
```

### Output
```
Enter a character: e
Vowel
```

---

## 4) ATM Simulation Using Switch

### Question
Write a C program for simple ATM simulation using switch.

### Code
```c
#include <stdio.h>

int main() {
    int choice;
    float balance = 1000, amount;

    printf("1.Check Balance\n2.Deposit\n3.Withdraw\n4.Exit\n");
    printf("Enter choice: ");
    scanf("%d", &choice);

    switch(choice) {
        case 1:
            printf("Balance = %.2f", balance);
            break;

        case 2:
            printf("Enter deposit amount: ");
            scanf("%f", &amount);
            balance += amount;
            printf("Updated Balance = %.2f", balance);
            break;

        case 3:
            printf("Enter withdraw amount: ");
            scanf("%f", &amount);

            if(amount <= balance) {
                balance -= amount;
                printf("Updated Balance = %.2f", balance);
            } else {
                printf("Insufficient Balance");
            }
            break;

        case 4:
            printf("Thank You");
            break;

        default:
            printf("Invalid Choice");
    }

    return 0;
}
```

### Output
```
1.Check Balance
2.Deposit
3.Withdraw
4.Exit
Enter choice: 2
Enter deposit amount: 500
Updated Balance = 1500.00
```

---

## 5) Menu Driven Calculator

### Question
Write a C program for menu driven calculator using switch statement.

### Code
```c
#include <stdio.h>

int main() {
    int choice;
    float a, b;

    printf("1.Add\n2.Subtract\n3.Multiply\n4.Divide\n");
    printf("Enter choice: ");
    scanf("%d", &choice);

    printf("Enter two numbers: ");
    scanf("%f %f", &a, &b);

    switch(choice) {
        case 1:
            printf("Result = %.2f", a + b);
            break;

        case 2:
            printf("Result = %.2f", a - b);
            break;

        case 3:
            printf("Result = %.2f", a * b);
            break;

        case 4:
            if(b != 0)
                printf("Result = %.2f", a / b);
            else
                printf("Division by zero not possible");
            break;

        default:
            printf("Invalid Choice");
    }

    return 0;
}
```

### Output
```
1.Add
2.Subtract
3.Multiply
4.Divide
Enter choice: 1
Enter two numbers: 10 20
Result = 30.00
```
