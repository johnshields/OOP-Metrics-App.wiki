<p align="center">
<img src="PAGE HEADER">
</p>

<h2 align="center">John Shields - G00348436</h2>

# Design Rational

* A Class called 'App Window' was created for the GUI. Here the Jar Files were being processed and printed to the GUI.
* Once this was working, the Classes called 'Jar Class Loader' was created to abstract the Jar File processing and have it here instead.
* Now App Window handles only the GUI, and Jar Class Loader works as a backend for it.
* App Window imports Jar Class Loader to processes the Jar Files, make new classes, and have them printed out to the GUI.

# Patterns Used
## App Window Class
* Composite Pattern
* Strategy Pattern
## Jar File Factory
* Singleton






The following UML diagram shows a suite of classes in the redesign of the application:

<p align="center">
<img src="UML DIAGRAM">
</p>

<h3 align="center">END OF DESIGN RATIONAL</h3>