# Simple-Note-App-Using-C
Simple Note App is a menu-driven C program that allows users to write, save, and read notes using file handling. The notes are stored in a text file (notes.txt), so they remain available even after the program is closed. 
#include <stdio.h>
#include <stdlib.h>

int main() {
    FILE *fp;
    int choice;
    char note[500];

    while (1) {
        printf("\n===== Simple Note App =====\n");
        printf("1. Write Note\n");
        printf("2. Read Notes\n");
        printf("3. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);
        getchar();

        switch (choice) {
            case 1:
                fp = fopen("notes.txt", "a");
                if (fp == NULL) {
                    printf("Error opening file!\n");
                    return 1;
                }

                printf("Enter your note:\n");
                fgets(note, sizeof(note), stdin);

                fprintf(fp, "%s", note);
                fclose(fp);

                printf("Note saved successfully.\n");
                break;

            case 2:
                fp = fopen("notes.txt", "r");
                if (fp == NULL) {
                    printf("No notes found.\n");
                    break;
                }

                printf("\n----- Saved Notes -----\n");
                while (fgets(note, sizeof(note), fp) != NULL) {
                    printf("%s", note);
                }
                fclose(fp);
                break;

            case 3:
                printf("Thank you for using Note App!\n");
                exit(0);

            default:
                printf("Invalid choice!\n");
        }
    }

    return 0;
}
Sample input :-

Enter your choice: 1
Enter your note:
Complete ECE assignment.
Sample output:-
===== Simple Note App =====
1. Write Note
2. Read Notes
3. Exit
Enter your choice: 1

Enter your note:
Complete ECE assignment.

Note saved successfully.

Concepts Used:-
File Handling
switch statement
Loops
Arrays
Standard Input/Output
