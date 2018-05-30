Note: Sometimes the Wiki eliminates slashes and less than or greater than signs. Be on your toes!

## Github URL:

https://github.com/cameronmcnz/rock-paper-scissors.git

## Code for generating JavaDoc:


dir /s /b *.java > file.lst

javadoc -d C:\\_javadoc @file.lst





## Code for working with parameters

### Two parameters:

generate_javadoc

javadoc_location

## Code that uses the parameters:

IF "**%generate_javadoc%**"=="true" (


dir /s /b *.java >file.lst

javadoc -d **%javadoc_location%** @file.lst


)

