# App21-02: Grades
## Description
This application is modelled on the real situation of completing a BSc (Hons) Degree at Bucks New University, if 
you are unfamiliar with that please read [The BSc Awards wiki page](https://github.com/BNU-CO452/BlueJ-Apps/wiki/BSc-Awards).

The applications is used to calculate the final mark and grade for a student who has completed four modules as part of their course.  To complete a module the students must be awarded a mark of 40% or more.

In this first version of the App you can assume that there will only ever be four modules in a course, and no final grade can calculated unless the student has completed four modules (passed with a mark of 40% or more).  

You can use an ArrayList to store 4 modules, or you can simply have four attributes in a Course, one for each of the modules.

## Basic Requirements
The application must have the following features
1. It can create a Student object.
2. It can create a Course object.
3. A student can be enrolled on a course.
4. It can create a Module with a title, a module code and credit.
5. Module details can be printed.
5. A course must consist of four modules.
7. Four modules can be added to a course.
8. The student's course and four modules can be printed

## Main Requirements

1. A percentage mark (0-100) can be awarded to a student for each module
2. The course and its four modules and the marks can be printed.
3. A grade can be calculated and printed for each mark
4. An average grade can be calculated for a student having completed 4 modules in a course.
5. Print a student transcript of the course grade and the marks/grades for the four modules.

Marks are always whole numbers and they can be converted into grades using the following conversion table:-

* Mark  0        = NS (Not submitted)
* Marks 1 - 39   = F
* Marks 40 - 49  = D
* Marks 50 - 59  = C
* Marks 60 - 69  = B
* Marks 70 - 100 = A

## Advanced Requirements
1. Add a list of students to the course class.
2. Print out an enrolment list for a course.

## Design
![Class Diagram](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app212-grades/Design.png)

## Testing Stage 1

The following tests should be carried out first without any coding:-

1. Create and print a student with your name
2. Create a course with your course details
3. Enrol the student on the course
4. Print the student's course
4. Create a module (co452 Programming Concepts)
5. Add the module to the course.
6. Create a ModuleMark
7. Set a value for the ModuleMark
8. Add a ModuleMark to a student
9. Print out the Transcript.

## Testing Stage 2
You will see that the Student class cannot print out grades, module details or marks.  

Code needs to be added to:-

1. Add four modules to a course.
2. Print out the course with four modules
3. Award test marks for all four modules in the Student class
4. Print out the Student Transcript with four module marks
5. Convert a mark into a grade (in the course class)
6. Print out the Student Transcript with four grades.
7. Calculate an average mark and grade for the Student's course.
8. Print out the average mark and grade in the Student transcript.

The tests can be completed using the BlueJ object-bench and some test code.  The results recorded in the terminal window and saved as a text file.
The text file should be stored in the repository, and a link to that file added here.

[Tests stage 1 Terminal Window](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app212-grades/Tests01.txt)
![Tests stage 1 screenshot](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app212-grades/Tests01.png)

[Tests stage 2 Terminal Window](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app212-grades/Tests02.txt)
![Tests stage 2 screenshot](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app212-grades/Tests02.png)

[Data validation tests Terminal Window](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app212-grades/Data%20Validation%20Tests.txt)
![Data validation tests screenshot](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app212-grades/Data%20Validation%20Tests.png)

[Advanced Requirements Terminal Window](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app212-grades/Advanced%20Requirements%20Tests.txt)
![Advanced Requirements screenshot](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app212-grades/Advanced%20Requirements%20Tests.png)

## Real Marking System
![BNU-CMS](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/bnu-cms.jpg)

## Evaluation
A list of 5 possible limitations of its functionality or improvements that could be made to this application to make it more useful

1. An improvement that can be made is to allow more than 4 modules to be added to a course in cases since a course may have more than 4 modules. 
2. A limitation is the storage of the application as data is stored in memory rather than the disk meaning the data will be lost when the program is closed. For example, due to a power outage making it not ideal for use in a real setting.
3. Removing unused classes such as unecessary getters and setters which could make the code easier to understand to an external programmer.
4. An enumerator could be used to store class codes instead of using a string making the program more robust as it will stop incorrect course codes from entering the system. 
5. Another improvement could be to store the marks of a module in the module class itself so that it can be accessed via a student instance rather than through a module mark, making the program easier to understand.