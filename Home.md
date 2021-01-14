<p align="center">
<img src="https://i.ibb.co/dgfdK1p/OOP-Main-Project.jpg">
</p>

<h2 align="center">John Shields - G00348436</h2>

# Design Rationale
Beginning the Application's design, the Class 'App Window' was first created for the Graphical User Interface (GUI), based on the Composite Pattern.
The Runner Class was then created to work along with App Window to Launch the GUI. 
To create a scene for the GUI, the Strategy Pattern was implemented. 
App Window was designed to process the Jar files and print them to the GUI. 
For this to work, the Class 'Jar Filer' was created to handle the files. 
The 'Jar File Factory' Class was designed as a Singleton that creates a model for the files. 
App Window then gets the Singleton instance to create the classes. Once this was working, 'Jar File Processor' was created to abstract the file processing and implement it here. 
Now App Window handles only the GUI, and Jar File Processor works as a backend for it. 
Therefore, App Window imports Jar File Processor to process the files and make the classes.

In conclusion, the Application's design has App Window working as a front-end, which works together with the Jar File Processor. 
Jar File Processor processes the files which are handled by Jar File Factory and Jar Filer.

The following UML diagram shows a suite of classes in the redesign of the application:

<p align="center">
<img src="https://i.ibb.co/C8pNjZL/OOP-Metrics-App-UML.png">
</p>

<h3 align="center">END OF DESIGN RATIONAL</h3>