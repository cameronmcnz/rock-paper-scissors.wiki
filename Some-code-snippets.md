Note: Sometimes the Wiki eliminates slashes and less than or greater than signs. Be on your toes!

## Github URL:

https://github.com/cameronmcnz/rock-paper-scissors.git

## Code for generating JavaDoc:

echo "Running JavaDoc on Git Jenkins integration job..."

dir /s /b *.java > file.lst

javadoc -d C:\\_javadoc @file.lst

echo "Done Git Jenkins integration job..."



## Code for working with parameters

### Two parameters:

generate_javadoc

javadoc_location

## Code that uses the parameters:

IF "**%generate_javadoc%**"=="true" (

echo "Running JavaDoc on Git Jenkins integration job..."

dir /s /b *.java >file.lst

javadoc -d **%javadoc_location%** @file.lst

echo "Done Git Jenkins integration job..."

)

