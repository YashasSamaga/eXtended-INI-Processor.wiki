#Escape Characters & Replacements
The escape characters present in a string in an ini file are not replaced when it is read by the server.So you'll have to do it manually.But eINI makes your work easier by providing ready-made functions which will do the replacement of escape characters for you.

Lets look at an example to understand what I mean:

```
[SAMP]
samp=This is SA-MP\\0.3.7\nDownload at sa-mp.com
```

If you read this string and then print it in your server console, you'll see this
"This is SA-MP\\0.3.7\nDownload at sa-mp.com"

You won't get the expected output, i.e:
"This is SA-MP\0.3.7
Download at sa-mp.com"

You won't get that output because '\n' or any other escape sequences are not replaced with their appropriate ASCII Value.

This can be easily fixed with the help of Replace Function provided by eINI.

### Replace
Replaces escape characters with their real ASCII Value.

**Definition:**INI::Replace(const src[],dest[],const ReplacementFunction[]="",extra=0,bool:pass_extra=false,sz=sizeof(src),s z_dest=sizeof(dest),sz_rf=sizeof(ReplacementFuncti on))

**Parameters:**
* src takes the source string
* dest is the array where the result has to be stored
* ReplacementFunction is the function name
* extra is the extra information that has to be passed to the replacement function
* pass_extra tells if the extra parameter is used
* sz is the size of the source string
* sz_dest is the size of the destination string
* sz_rf is the size of the replacement function string

**Returns:**Returns 0 always

You cannot directly use ';' or '#' or characters that are sensitive to the parser directly.Instead you must use the appropriate escape character.
**List of valid escape characters:**

Name | Escape Character	| Data Type
---- | ---------------- | ---------
Backward Slash | \\ | Replaces '\\' with a single slash
Null | \0 | Adds a null character when '\0' is encountered
Tab | \t | Adds a tab space
Carriage Return | \r | Adds a carriage reuturn
New Line | \n | Adds a new line character
Semi-colon | \; | Replaces '\;' with ';'
Hash | \\# | Replaces '\\#' with '#'
Square Brackets	| \[ or \] | Replaces '\[' or '\]' with '[' and ']' respectively

```
new res[128];
INI::Replace("This a \n TEST LINE slash \\ SEMI \;",res);
```

## Custom Replacements:
Replace has another amazing feature that allows to have your own escape strings.All custom escape sequences must be enclosed within [THE ESCAPE SEQUENCE NAME]. The function will parse the line and call your Replacement Function where you'll decide what to substitute(the string set using SetReplacementText) in place of that escape sequence.

Lets take an example to understand better:

```
str = "Password must have [MAX] to [MIN] characters"
Replace(str,dest,"MyFunc");

public MyFunc(const text[])
{
    if(!strcmp(text,"MAX"))
    { 
         new str[] = "32";
         INI::SetReplacementText(str); 
         return 1;
    }
    if(!strcmp(text,"MIN"))
    { 
         new str[] = "5";
         INI::SetReplacementText(str);
         return 1;
    }
    return 0;
}
```
Now the array dest will have
"Password must have 20 to 5 characters"

What you return in the ReplacementFunction matters.The replacement will be carried out only if your Replacement Function returns a non-zero integer.Returning 0 means that eINI won't carry out the replacement and will replace it with "[]".

#### SetReplacementText
Will set the replacement text

**Definition**:INI::SetReplacementText(const str[])

**Parameters:**
* str takes the string

Returns: true on success,false on failure

```
new str[] = "replace text";
INI::SetReplacementText(str);
INI::SetReplacementText("text"); //This is not allowed
```

**Extra Parameter:**
The extra parameter is passed to the replacement function and it optional.
Code:
```
public MyFunc(extra,text[])
```
To use this extra parameter you must enable the extra parameter and pass the extra value to the Replace Function which will in turn pass it to the Replacement Function.
```
Replace(str,dest,"MyFunc",playerid,true);
```
