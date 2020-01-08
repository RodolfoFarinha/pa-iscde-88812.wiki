# Introduction
The plug-in provides a number of services that can search for references based on some criteria and then display the results in a tree located in the lower right corner of the plugin's graphical interface.

# Services Information

### searchAllFileEquals(PackageElement packageElement, String word, String packageItem)
This service provides the ability to insert a "string word" search reference to all lines of all files within a given package (PackageElement packageElement) with the possibility of restricting it to a sub package of that, with the attribute "String packageItem", returning all references that are equals at the word.

```java
/**
* Search if equals the word in all lines from all classes.
* @param packageElement (non-null) packageElement to search
* @param word (non-null) word to search
* @param packageItem (non-null) package to search the word select 
* if packageItem is empty, app searchs in all classes
*/
void searchAllFileEquals(PackageElement packageElement, String word, String packageItem);
```

### searchAllFileEqualsCaseSensitive(PackageElement packageElement, String word, String packageItem)
This service provides the ability to insert a "string word" search reference to all lines of all files within a given package (PackageElement packageElement) with the possibility of restricting it to a sub package of that, with the attribute "String packageItem", returning all references that are equals and case sensitive at the word.

```java
/**
* Search if equals and case sensitive the word in all lines from all classes.
* @param packageElement (non-null) packageElement to search
* @param word (non-null) word to search
* @param packageItem (non-null) package to search the word select 
* if packageItem is empty, app searchs in all classes
*/
void searchAllFileEqualsCaseSensitive(PackageElement packageElement, String word, String packageItem);
```

### searchAllFileContains(PackageElement packageElement, String word, String packageItem)
This service provides the ability to insert a "string word" search reference to all lines of all files within a given package (PackageElement packageElement) with the possibility of restricting it to a sub package of that, with the attribute "String packageItem", returning all references that contains the word.

```java
/**
* Search if contains the word in all lines from all classes.
* @param packageElement (non-null) packageElement to search
* @param word (non-null) word to search
* @param packageItem (non-null) package to search the word select 
* if packageItem is empty, app searchs in all classes
*/
void searchAllFileContains(PackageElement packageElement, String word, String packageItem);	
```

### searchAllFileStartsWith(PackageElement packageElement, String word, String packageItem)
This service provides the ability to insert a "string word" search reference to all lines of all files within a given package (PackageElement packageElement) with the possibility of restricting it to a sub package of that, with the attribute "String packageItem", returning all references that starts with the word.

```java
/**
* Search if starts with the word in all lines from all classes.
* @param packageElement (non-null) packageElement to search
* @param word (non-null) word to search
* @param packageItem (non-null) package to search the word select 
* if packageItem is empty, app searchs in all classes
*/
void searchAllFileStartsWith(PackageElement packageElement, String word, String packageItem);
```

### searchAllFileEndsWith(PackageElement packageElement, String word, String packageItem)
 This service provides the ability to insert a "string word" search reference to all lines of all files within a given package (PackageElement packageElement) with the possibility of restricting it to a sub package of that, with the attribute "String packageItem", returning all references that ends with the word.

```java
/**
* Search if ends with the word in all lines from all classes.
* @param packageElement (non-null) packageElement to search
* @param word (non-null) word to search
* @param packageItem (non-null) package to search the word select 
* if packageItem is empty, app searchs in all classes
*/
void searchAllFileEndsWith(PackageElement packageElement, String word, String packageItem);
```

### searchEquals(PackageElement packageElement, String word, String packageItem, boolean types, boolean methods, boolean fields)
This service provides the ability to insert a "string word" search reference to all lines of all files within a given package (PackageElement packageElement) with the possibility of restricting it to a sub package of that, with the attribute "String packageItem" and with a series of conditions (types, methods and fields), returning all references that are equals with the word.

```java
/**
* Search if equals the word in all lines from all classes.
* @param packageElement (non-null) packageElement to search
* @param word (non-null) word to search
* @param packageItem (non-null) package to search the word select (if packageItem is empty, app searchs in all classes)
* @param types if true just search the word in types declarations
* @param methods if true just search the word in methods declarations
* @param fields if true just search the word in fields declarations
*/
void searchEquals(PackageElement packageElement, String word, String packageItem, boolean types, boolean methods, boolean fields);
```

### searchEqualsCaseSensitive(PackageElement packageElement, String word, String packageItem, boolean types, boolean methods, boolean fields)
This service provides the ability to insert a "string word" search reference to all lines of all files within a given package (PackageElement packageElement) with the possibility of restricting it to a sub package of that, with the attribute "String packageItem" and with a series of conditions (types, methods and fields), returning all references that are equals and case sensitive with the word.

```java
/**
* Search if equals and case sensitive the word in all lines from all classes.
* @param packageElement (non-null) packageElement to search
* @param word (non-null) word to search
* @param packageItem (non-null) package to search the word select (if packageItem is empty, app searchs in all classes)
* @param types if true just search the word in types declarations
* @param methods if true just search the word in methods declarations
* @param fields if true just search the word in fields declarations
*/
void searchEqualsCaseSensitive(PackageElement packageElement, String word, String packageItem, boolean types, boolean methods, boolean fields);
```

### searchContains(PackageElement packageElement, String word, String packageItem, boolean types, boolean methods, boolean fields)
This service provides the ability to insert a "string word" search reference to all lines of all files within a given package (PackageElement packageElement) with the possibility of restricting it to a sub package of that, with the attribute "String packageItem" and with a series of conditions (types, methods and fields), returning all references that contains the word.

```java
/**
* Search if contains the word in all lines from all classes.
* @param packageElement (non-null) packageElement to search
* @param word (non-null) word to search
* @param packageItem (non-null) package to search the word select (if packageItem is empty, app searchs in all classes)
* @param types if true just search the word in types declarations
* @param methods if true just search the word in methods declarations
* @param fields if true just search the word in fields declarations
*/
void searchContains(PackageElement packageElement, String word, String packageItem, boolean types, boolean methods, boolean fields);
```

### searchStartsWith(PackageElement packageElement, String word, String packageItem, boolean types, boolean methods, boolean fields)
This service provides the ability to insert a "string word" search reference to all lines of all files within a given package (PackageElement packageElement) with the possibility of restricting it to a sub package of that, with the attribute "String packageItem" and with a series of conditions (types, methods and fields), returning all references that starts with the word.

```java
/**
* Search if starts with the word in all lines from all classes.
* @param packageElement (non-null) packageElement to search
* @param word (non-null) word to search
* @param packageItem (non-null) package to search the word select (if packageItem is empty, app searchs in all classes)
* @param types if true just search the word in types declarations
* @param methods if true just search the word in methods declarations
* @param fields if true just search the word in fields declarations
*/
void searchStartsWith(PackageElement packageElement, String word, String packageItem, boolean types, boolean methods, boolean fields);
```

### searchEndsWith(PackageElement packageElement, String word, String packageItem, boolean types, boolean methods, boolean fields)
This service provides the ability to insert a "string word" search reference to all lines of all files within a given package (PackageElement packageElement) with the possibility of restricting it to a sub package of that, with the attribute "String packageItem" and with a series of conditions (types, methods and fields), returning all references that ends with the word.

```java
/**
* Search if ends with the word in all lines from all classes.
* @param packageElement (non-null) packageElement to search
* @param word (non-null) word to search
* @param packageItem (non-null) package to search the word select (if packageItem is empty, app searchs in all classes)
* @param types if true just search the word in types declarations
* @param methods if true just search the word in methods declarations
* @param fields if true just search the word in fields declarations
*/
void searchEndsWith(PackageElement packageElement, String word, String packageItem, boolean types, boolean methods, boolean fields);
```

### HashMap<String, String> getClassLines (ClassElement classElement)
This service provides the ability to capture a "HashMap" with all methods and fields of a "ClassElement" class where the first "String" corresponds to the line number "Line: XX" and the second "String" is the method or field


```java
/**
* Search to get lines number of methods and fields from class.
* @param classElement (non-null) classElement to get lines
* @return HashMap of all methods and fields from class where first string is lineNumber "Line: XX" and second string is method/field name
*/
HashMap<String, String> getClassLines (ClassElement classElement);
```

### List<String> getMethodLines()
This service provides the ability to pick a "List" of "Strings" with all methods of a class "ClassElement" with the format "class :: Line XX - methoddName" where '::' and '-' are delimiters

```java
/**
* Search to get lines number of all methods.
* @return List of strings with all fields in format "class::Line XX - methoddName" where '::' and ' - ' use as delimiter
*/
List<String> getMethodLines();
```

### List<String> getFieldsLines()
This service provides the ability to pick a "List" of "Strings" with all fields of a class "ClassElement" with the format "class :: Line XX - fieldName" where '::' and '-' are delimiters

```java
/**
* Search to get lines number of all fields.
* @return List of strings with all fields in format "class::Line XX - fieldName" where '::' and ' - ' use as delimiter
*/
List<String> getFieldsLines();
```
