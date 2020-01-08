# Introduction
The "SEARCH" component is a plug-in built into the "PIDESCO" project. Its main purpose is to search for user-entered references by returning a result tree according to the defined conditions.

# User Information

![Search View](https://imagizer.imageshack.com/img923/7055/cmZVNS.png)

### STEP 1
First, the user must enter in the search bar the word they want to search in the directory. If the user leaves the search bar empty, the plugin will search for all references within the package.

### STEP 2
In the second step, the user must define the conditions he wants to define with the possible combinations:
- Equals and Case Sensitive, or only Equals, or only Contains, or only Starts With, or only Ends With.
- Only All File, or only Type and Method and Field (optional).

### STEP 3
In this step, you have the ability to limit your search to a single pakcage. If the package bar is empty, the program will search the word in all directories.

### STEP 4
In the fourth step, the user just needs to click the "Search" button to start their search and wait for the results to be obtained.

### STEP 5
In the fifth step, the user can view, in the window at the bottom right, the tree with all the results obtained according to his search conditions.
Navigating through the tree, the user will find as the last element the lines where the references were found, also allowing the user to double click on the desired reference.

### STEP 6
Finally and after double clicking on the reference, it will open, in "JAVAEDITOR", the file where that reference was found with the highlighted line.

# Programmer Information
The mechanism used is based on the implementation of a "Visitor" to precede packages and files and when found a class, the program instantiates an "ATSVisitor" to precede the nodes of that same class.

Based on user-defined conditions, when running "ATSVisitor", references are added or not added to "Strings" lists.

Later these "Strings" within lists are worked out to be displayed in the result trees in the plugin's GUI.

To get the search package, we used the "getRootPackage ()" service from pulgin "PROJECTBROWSER."

For opening the file and highlighting the user-selected reference in the result tree, the services used were "openFile (File file)" and "selectText (File file, int offset, int length)" from the "JAVAEDITOR" plugin.

Sequence of developments:
- SearchView -> Search -> SearchVisitor -> SearchAtsVisitor
