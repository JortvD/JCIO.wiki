# Errors
This pages contains all the possible errors and information about them. When your create an error you can use multiple methods to print information about the error. With Error#print() you can print all the basic information about the error. This is a unique method for every error type. With Error#event() all the ErrorThrownEvents will be executed. With Error#printHelp() the help String will be printed and with Error#printError(String, String) you can print the error and the cause of the error. At last there is Error#printStackTrace() to print the stack trace of the error.<br />
<br />
## ClassNotFoundError
The ClassNotFoundError is thrown when the main class, specified in the plugin description file, wasn't found. When it is thrown it will also display it's cause.<br />
<br />
## CommandUsedError
The CommandUsedError is thrown when a Command is created that is already used. Instead of adding it, it will throw this error. This error will also be thrown when there are already aliases used that are the same as the new command.<br />
<br />
## ConfigLoadingError
The ConfigLoadingError will be thrown when there was an error while loading a config. It will a first print the error. After that it will also print the file, the line and the colom.<br />
<br />
## ExistingSettingError
The ExistingSettingError is thrown when a setting is created that already exists. Instead of creating a new setting it will throw this error.<br />
<br />
## InvalidParameterError
The InvalidParameterError is thrown when a method is called with an invalid parameter.<br />
<br />
## MissingConfigObjectError
The MissingConfigObjectError is thrown when the object is called with a path that doesn't exist. It will print the path and the object that doesn't exist.<br />
<br />
## MissingFileError
The MissingFileError thrown when a file is missing from a plugin that was loaded. It will print the plugin and the file that where loading.<br />
<br />
## MissingObjectError
The MissingObjectError is thrown when a object is missing from a class. It will print the class and the missing object.<br />
<br />
## NonNullableParameterError
The NonNullableParameterError is thrown when a method is called with a parameter that is null while it wasn't allowed to. It will print the parameter and the method which parameter was null.<br />
<br />
## ParsingError
The ParsingError is thrown when there was an error while parsing an object into another object. It will print the object, it's value and the object it cannot be parsed to.<br />
<br />
## SyntaxError
The SyntaxError is thrown when there are unknown symbolds in a String. It will print the unknown symbols and the String where the symbolds were from.<br />
<br />
## UnknownError
The UnknownError is thrown when an error is thrown, but it isn;t casted to a specific error. This means it is thrown in a general catch clause. It will print the error and the message of that error.<br />
<br />
## UnknownSettingError
The UnknownSettingError is thrown when a setting is called that doesn't exist. It will only print the setting that was called.<br />
<br />
## UnspecifiedError
The UnspecifiedErroris thrown when a plugin file doesn't contain all needed information. This can happen if the plugin.jcio file is missing things like the main class or the name.<br />