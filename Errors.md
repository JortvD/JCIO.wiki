# Errors
This pages contains all the possible errors and information about them.<br />

## ClassNotFoundError
The ClassNotFoundError is thrown when the main class, specified in the plugin description file, wasn't found. When it is thrown it will also display it's cause.<br />

## CommandUsedError
The CommandUsedError is thrown when a Command is created that is already used. Instead of adding it, it will throw this error. This error will also be thrown when there are already aliases used that are the same as the new command.<br />

## ConfigLoadingError
The ConfigLoadingError will be thrown when there was an error while loading a config. It will a first print the error. After that it will also print the file, the line and the colom.<br />

## ExistingSettingError
The ExistingSettingError is thrown when a setting is created that already exists. Instead of creating a new setting it will throw this error.<br />

## InvalidParameterError
The InvalidParameterError is thrown when a method is called with an invalid parameter.<br />