##SOEN Team 13 Conventions:

###File Organization###
**Indentation**
- 4 spaces or a tab with 4 spaces

**Braces**
- Allman style braces

**Blank Lines**
- Before return statement
- Within method functionality (if the method is long) to describe different parts of the functionality

**Folder structure**
- View related codes in src/views folder
- Any class that modifies the state of the application in the src/models folder
- All xml file will be present in Data folder.
- All image files will be present in img folder.

***
###Naming###
**Class/Interface Names**
- CamelCase Names 
    - e.g. `SomeClass`

**Folder Names**
- In small case and with consecutive words simply concatenated together
    - e.g. `somefoldername`

**Variable Names**
- Starting with small cased letter and camel cased
    - e.g. `someVariableName`

**Constant Names**
- Upper cased and separated by underscores
    - e.g. `SOME_CONSTANT`

**Method Names**
- Starting with small cased letter and camel cased
    - e.g. `someMethod`

***
###Comments###
**Class comments**
- Should contain: a small summary, `@author`, `@version`, '@since'

**Method Comment**
- Should contain: a small summary, `@param` and `@return` where applicable
    