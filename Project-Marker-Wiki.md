***
**### Introduction:**

Group Members: 
* Abdullah Ali - 816031079
* Dimitri Gopaul - 816020479
* Nicholas Ramroop - 816029783
* Vinik Ramoutar - 816030997
* Jonathan Elcock - 816018870
* Varun Ramchune - 826026884


Project Scope:

This project aims to create an automated method for assessing Java assignments submitted by
students. A student can submit a zip file with one or more Java application files for grading,
and the system will accept it. After that, test cases will be run against the software to assess
its accuracy and functionality in relation to the assignment's requirements.
The system will be built using Java and follow SOLID principles of object-oriented design. It
will utilize at least three design patterns, excluding the Singleton pattern. The system will be
structured as a Maven project for dependency and build management. Entirely the system
will operate as a fully published Java project based on these specifications.
The system will run suitable tests that compare the program's output to the anticipated
outcomes for every test case in order to assess assignments. A PDF report outlining which test
cases passed or failed, along with any pertinent input to assist the student in finding defects or
problems in their code, will be generated from the test suite results. Based on the percentage
of test cases that pass, an overall numerical score will also be generated.
In summary, this project encompasses building an automated grading system using Java and
software engineering best practices. The deliverables will include the functioning grading
system, thorough testing, documentation, and a demonstration of the system grading a sample
assignment and producing a PDF report. This will demonstrate mastery of Java, unit testing,
object-oriented analysis and design, and software patterns



***
**### Analysis:**

Major Requirements:
1. Take a zip folder containing student assignment Zip folders as input.
2. Extract the Zip Folder and iterate through the student assignment Zip folders.
3. Grade each assignment based on a set of parameters.
4. Output the grade to a formatted PDF of student grades. 


Use Cases: 
Target Students: OOP I students


***
**### Design:**


Design patterns used:
-Template for Testing student submissions
- Observer to trigger the PDFGenerator to update the PDF
- 

![Main](https://github.com/OOPsy-Daisy-II/Project-Marker/assets/99511343/efbd3fba-1813-4533-a69b-a5d01e46157f)

Adherence to SOLID: 
We tried to adhere to SOLID principles as far as possible. Some refactoring could definitely lead to improvement. 

Class Diagram: (attached) 
![Main](https://github.com/OOPsy-Daisy-II/Project-Marker/assets/99511343/c02130e5-087e-4b99-941c-5bd2efcea765)

Observer design pattern:
In our application's architecture, we employed the Observer design pattern to synchronize the generation of PDFs effectively with the event of assignment grading. The Assignment Grader, who is assuming the position of the subject, and the PDF Generator, who is carrying out the responsibilities as an observer, are the main players in this performance.

Student assignments are evaluated and graded by the Assignment Grader stand. But since we saw that its duties go beyond simple grading and include events that are brought about by this process, it implements the subject interface. The Assignment Grader becomes the primary focus of emphasis when a new assignment is graded, implying that actions by downstream processes are required.
The observer interface is implemented by the PDFGenerator. This part is intended to be alert of the activities occurring within the Assignment Grader. Its main responsibility as an observer is to notice and respond to an assignment grading event. When notified, the PDFGenerator class is called on , dynamically generating a PDF document that encapsulates the graded assignment's essence.
The Observer design pattern is well suited to this scenario. It establishes a one-to-many relationship between objects, ensuring that when one object (the subject) undergoes a change, all its dependents (observers) are notified and updated automatically. This decoupling of the Assignment Grader and the PDF Generator guarantees an adaptive and expandable architecture.
We are able to create a responsive and modular system by using the Observer pattern. The complexity of creating PDFs doesn't interfere with the Assignment Grader's capacity to do its assigned task of grading assignments. In addition, the PDF Generator is still flexible enough to adjust to modifications in the grading procedure without requiring any direct dependencies.
In summary, the Observer design pattern improves maintainability, encourages a clear separation of concerns, and permits our system to grow gracefully. Our dedication to a stable and expandable design is seen in the graceful interaction between the Assignment Grader and PDF Generator, which is facilitated by the Observer pattern.

Template Design Pattern:
Furthermore, we utilized the Template Design Pattern in our testing framework to synchronize assignment evaluations throughout different classes. This component is the BaseTest class, or template, which controls how four different JUnit test classes in the AssignmentSpec folder are evaluated.
The BaseTest class, embodies the main template that encapsulates shared attributes and methods vital for the evaluation process. This template acts as a guide to guarantee consistency and uniformity in the way assignments are evaluated. Its design represents a strategic abstraction, allowing for the encapsulation of core functionalities while permitting customization through extension.
The four JUnit test classes build upon the BaseTest template, taking on its methods and properties while adding their own unique features to satisfy the demands of different assignment assessments. Through applying this extension, they become a unified team and use the structure of the template to streamline the evaluation process.
The use of return variables in the JUnit test classes is a notable aspect of this setup. These variables have two functions: they facilitate the overall aggregation of assignment results and, concurrently, provide detailed feedback unique to the class. 
The approaches of the template are utilized to capture the assessment logic, guaranteeing a uniform methodology for every class.
In conclusion, the Template Design Pattern, is at the core of this composition. The BaseTest class defines the general structure of an algorithm, assigning specific steps to the subclasses. This pattern offers a straightforward framework for adding functionality without changing the overall structure, in addition to encouraging code reuse and consistency.


***
**### Implementation:**


How to run: 
-Open the java project
-In App.java replace the inputpath with the path to the master Zip file containing the zipped student assignments.
-Replace the test classes in The AssignmentSpec folder with the test classes you created to test the student assignments.
-Click Run in in the java project.
-The application should use the input files and generate a PDF titled AssignmentGrade.pdf containing a breakdown of the student assignments.

Setup Requirements: 
- A .zip folder containing .zip folders of student assignments
- a folder containing Junit tests written to assess each assignment.


***
**### Testing and Evaluation:**


Demo Video Link: https://youtu.be/v6FETrPVE1I


Annotated Descriptions of Code Snippets:

![unz](https://github.com/OOPsy-Daisy-II/Project-Marker/assets/98187420/2fcf8cc8-8740-48da-9d96-26239c2540a1)

This Java code defines a class named ConcreteUnZipper that implements the UnZipperInterface. It provides methods for unzipping zip files, obtaining a list of files in a directory, unzipping a list of zip files within a directory, and extracting a list of Java files from a specified folder. The class follows exception handling practices to deal with potential errors during the file operations. Additionally, there are commented-out sections and error-handling code that might be intended for future use or debugging. The class seems to be designed for unzipping and processing files, especially in the context of student assignments.

![junut](https://github.com/OOPsy-Daisy-II/Project-Marker/assets/98187420/7871dd10-9df8-4ab1-94d0-9b1fb56aeec6)

This abstract Java class, named BaseTest, serves as a template for JUnit test classes related to assignments. It contains an integer variable totalScore and a static integer variable finalScore. The class provides a getter method getTotalScore() to retrieve the total score.

The class is designed based on the template design pattern, where it serves as the main template class. The purpose is to facilitate the creation of JUnit test classes for assignments. In this context, there are four JUnit test classes, each corresponding to an assignment class from the "AssignmentSpec" folder. These JUnit test classes adhere to the specifications outlined in Assignment 1. They use appropriate markings and return variables to hold the assignment class scores.

The template design pattern is implemented by having the common attributes and methods in the BaseTest class, which is then extended by the four JUnit test classes. Each JUnit test class overrides the abstract method test() to provide specific functionality for testing the respective assignment class.

The returned scores from the test() method serve both to contribute to the totalScore and to generate feedback in the PDF generator. The finalScore is a static variable, suggesting it might be used to store a cumulative score across all instances of BaseTest or its subclasses.


![observer pattern](https://github.com/OOPsy-Daisy-II/Project-Marker/assets/98187420/78d9120e-1659-45c2-b53d-3f2a27c7a837)

This Java code defines a class called AssignmentGrader that implements the Subject interface. It uses the Observer design pattern to notify a list of observers (monitors) when assignments are graded. The class has methods to add, remove, and notify observers. The gradeAssignments method triggers the notification process. The class also includes a method for getting the list of monitors, likely for testing purposes. Additionally, there is a reference to a GradeTemplate object named Grader.