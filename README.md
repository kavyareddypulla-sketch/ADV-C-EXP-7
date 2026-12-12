# EXP-1 TO 5 -ARRAY-OF-STRUCTURE-TO-CHECK-ELIGIBILITY-FOR-THE-VACCINE.
# EXP NO:1 C PROGRAM FOR ARRAY OF STRUCTURE TO CHECK ELIGIBILITY FOR THE VACCINE.

## Aim:

To write a C program for array of structure to check eligibility for the vaccine person age above 6 years of age.

## Algorithm:

Declare structure eligible with age (integer) and n (character array)

Declare variable e of type eligible

Input age and name using scanf, store in e

If e.age <= 6

Print "Vaccine Eligibility: No" Else

Print "Vaccine Eligibility: Yes"

Print details (e.age, e.n)

Return 0

## Program:

```
#include<stdio.h>
struct person{
    int x;
    char y[20];
};
int main()
{
   struct person p;
   printf("Enter age: ");
   scanf("%d",&p.x);
   printf("Enter Name: ");
   scanf("%s",p.y);
   printf("Age:%d\n",p.x);
   printf("Name:%s\n",p.y);
   
   if(p.x>6)
   {
       printf("eligibility:yes");
   }
   else
   {
       printf("eligibility:no");
   }
}
```

## Output:

<img width="918" height="227" alt="image" src="https://github.com/user-attachments/assets/e0503eb2-453b-4df9-8645-5b92174a4dc7" />

## Result:

Thus, the program is verified successfully.

# EXP NO:2 C PROGRAM FOR PASSING STRUCTURES AS FUNCTION ARGUMENTS AND RETURNING A STRUCTURE FROM A FUNCTION 

## Aim: 

To write a C program for passing structure as function and returning a structure from a function

## Algorithm:

Define structure numbers with members a and b.

Declare variable n of type numbers.

Prompt the user to enter values for a and b.

Input values for a and b into n using scanf.

Call the add function with n as an argument.

Print the result returned by the add function.

Return 0

## Program:
```
#include<stdio.h>

struct numbers {
    int a;
    int b;
};

int add(struct numbers n) {
    return n.a + n.b;
}

int main() {
    struct numbers num;
    int sum;
    scanf("%d %d", &num.a, &num.b);
    sum = add(num);
    printf("%d", sum);
    return 0;
}
```

## Output:

<img width="775" height="342" alt="image" src="https://github.com/user-attachments/assets/a34c1442-a604-4236-abe8-72a80efe9d25" />

## Result:

Thus, the program is verified successfully

# EXP.NO:3 C PROGRAM TO READ A FILE NAME FROM USER AND WRITE THAT FILE USING FOPEN()

Aim: To write a C program to read a file name from user

## Algorithm:

Include the necessary header file stdio.h.

Begin the main function.

Declare a file pointer p. Declare a character array name to store the file name.

Prompt the user to enter a file name. Use scanf to input the file name into the name array.

Print a message indicating that the file with the specified name has been created successfully.

Use fopen to open a file with the name provided by the user in write mode ("w").

If successful, continue to the next step.

If unsuccessful, print an error message and exit the program with a non-zero status.

Print a message indicating that the file has been opened successfully.

Use fclose to close the file.

Print a message indicating that the file has been closed.

End the main function.

Return 0 to indicate successful program execution.

## Program:
```
#include <stdio.h>
int main()
{
    char fn[100];
    scanf("%s",fn);
    FILE *file=fopen(fn,"w");
    printf("%s File Created Successfully\n",fn);
    printf("%s File Opened\n",fn);
    fclose(file);
    printf("%s File Closed\n",fn);
}
```
## Output:

<img width="1057" height="417" alt="image" src="https://github.com/user-attachments/assets/f040b0cb-4ea6-413a-9577-31d0b8960dff" />


## Result:

Thus, the program is verified successfully

# EXP NO:4 PROGRAM TO READ A FILE NAME FROM USER, WRITE THAT FILE AND INSERT TEXT IN TO THAT FILE 

Aim: To write a C program to read, a file and insert text in that file Algorithm:

Include the necessary header file stdio.h.

Begin the main function.

Declare a file pointer p. Declare character arrays name and text. Declare an integer variable num.

Prompt the user to enter a file name and the number of strings. Use scanf to input the file name into the name array and the number of strings into the num variable.

Use fopen to open a file with the name provided by the user in write mode ("w").

If successful, continue to the next step.

If unsuccessful, print an error message and exit the program with a non-zero status.

Print a message indicating that the file has been opened successfully.

Use a loop to input strings from the user and write them to the file using fputs.

Use fclose to close the file.

Print a message indicating that data has been added successfully.

End the main function.

Return 0 to indicate successful program execution.

## Program:
```
#include <stdio.h>
int main()
{
    char fn[100];
    scanf("%s",fn);
    
    FILE *file=fopen(fn,"w");
    printf("%s Opened\n",fn);
    
    int n;
    char wd[100];
    scanf("%d",&n);
    for(int i=0;i<n;i++)
    {
        scanf("%s",wd);
        fputs(wd,file);
    }
    printf("Data added Successfully");
}
```

## Output:

<img width="1057" height="402" alt="image" src="https://github.com/user-attachments/assets/c472a5a2-94d2-4923-8188-6d6d3df32c99" />


## Result: 

Thus, the program is verified successfully


# Ex No 5 : C PROGRAM TO DISPLAY STUDENT DETAILS USING STRUCTURE

## Aim:

The aim of this program is to dynamically allocate memory to store information about multiple subjects (name and marks), input the details for each subject, and then display the stored information. Finally, it frees the allocated memory to prevent memory leaks.

## Algorithm: 

1.Input the number of subjects.

2.Read the integer value n from the user, which represents the number of subjects.

3.Dynamically allocate memory:

4.Use malloc to allocate memory for n subjects. Each subject has a name (array of characters) and marks (integer).

5.If memory allocation fails (i.e., the pointer s is NULL), display an error message and exit the program.

6.Input the details of each subject

7.Use a for loop to read the name and marks of each subject using scanf. For each subject, store the name as a string and marks as an integer in the dynamically allocated memory.

8.Display the details of each subject

9.Use another for loop to print the name and marks of each subject.

10.Free the allocated memory

11.After all operations are done, call free(s) to release the dynamically allocated memory.

12.Return from the main function

13.End the program by returning 0.

## Program:

```
#include <stdio.h>
#include <stdlib.h>
struct Subject
{
    char name[20];
    int marks;
};
int main()
{
    int i,n;
    scanf("%d",&n);
    struct Subject *s = (struct Subject *)malloc(n*sizeof(struct Subject));
    if(s==NULL)
    {
        printf("Memory Alocation Failed\n");
        return 1;
    }
    for(i=0;i<n;i++)
    {
        scanf("%s %d",s[i].name,&s[i].marks);
    }
    for(i=0;i<n;i++)
    {
        printf("%s  %d\n",s[i].name,s[i].marks);
    }
    
    free (s);
    
    return 0;
}
```

## Output:

<img width="792" height="214" alt="image" src="https://github.com/user-attachments/assets/b71920cc-0e0f-4495-9143-60a9cec2f3ed" />


## Result: 

Thus, the program is verified successfully
