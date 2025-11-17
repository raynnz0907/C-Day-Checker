# C-Day-Checker
A simple C program that takes a number (1–7) as input and displays the corresponding day of the week using a switch statement. Includes basic input handling and demonstrates foundational control flow in C. Perfect for beginners learning C programming, conditional logic, and switch-case structures.

C Day Checker

A simple C program that takes a number from 1 to 7 as input and prints the corresponding day of the week using a switch statement.
This project is perfect for beginners learning C programming, conditional statements, and switch-case control flow.

🚀 Features

Input a number between 1–7

Displays the correct weekday

Handles invalid input with a default message

Beginner-friendly and easy to understand

📌 Code Example
#include <stdio.h>

int main(){
    int day;
    printf("Enter a day (1-7): ");
    scanf("%d",&day);

    switch (day){
        case 1 : printf("Sunday");
                break;
        case 2 : printf("Monday");
                break;
        case 3 : printf("Tuesday");
                break;
        case 4 : printf("Wednesday");
                break;
        case 5 : printf("Thrusday");
                break;
        case 6 : printf("Friday");
                break;
        case 7 : printf("Saturday");
                break;
        default: printf("Not a valid day, Enter between 1-7.");
    }
    return 0;
}

📂 How to Run

Make sure you have a C compiler installed (GCC recommended).

Compile the program:

gcc day_checker.c -o day_checker


Run it:

./day_checker

🧠 Concepts Covered

Basic I/O in C (printf, scanf)

switch-case control structure

Use of break statements

Default handling for invalid input

🤝 Contributions

Feel free to fork the repository and submit pull requests to improve or extend the program!
