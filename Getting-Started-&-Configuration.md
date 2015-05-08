# Getting Started & Configuration
To use eINI, you simply need to include header after defining all the configurable options.All the options or settings must be defined before including.Stating the options after including the header has no effect and the option will assume default value.

```
#define INI_ENABLE_WHITESPACE

#include <eINI>

#define INI_DISABLE_CASE_SENSITIVITY //Case Sensitivity won't be disabled since this line comes after the include
```

##### Here is a list of options or settings which eINI provides
Setting	| Default | Description
------- | ------- | -----------
INI_ENABLE_WHITESPACE |	By default white-spaces are not allowed	| Defining will enable white-spaces in key and section names
INI_DISABLE_CASE_SENSITIVITY | By default names are case sensitive | Defining will disable case sensitivity
INI_DISABLE_WARNINGS | All warnings are printed in the server window by default | Defining will disable all warning messages
INI_DISABLE_ERRORS | All errors are printed in the server window by default | Defining will disable all error messages
INI_DISABLE_NOTICES | All notice messages are printed in the server window by default | Defining will disable all notice messages
INI_LIBERAL_MODE | Disabled by default | Defining will enable LIBERAL mode
INI_ASSUME_FORMATTED_INI | Assumes the worst case(poorly formatted) by default	Defining will tell the parser to assume the ini to be formatted
INI_CAREFUL_MODE | By default the mistakes that are made by the programmer are taken care such as passing an invalid handle | Defining will tell eINI that the programmer is perfect and won't make mistakes
INI_MAX_MULTI_FILES | By default it is set to 2	| Number of files that can be operated simultaneously
INI_MAX_LINES | By default it will be set to 128 | The maximum number of lines that an INI file can have
INI_MAX_SECTIONS | By default it will be set to 32 | Maximum number of sections that are allowed in an INI File
INI_MAX_KEYS | By default it will be set to the value of INI_MAX_LINES | Maximum number of keys allowed in an INI File
INI_NAME_VALUE_DELIMITER | '=' to by default | Key Name-Value Delimiter(must be '=' or ':')
INI_ESCAPE_CHARACTER  | By default '\' will be the escape character starter | You don't get any option here, it has to be '\'
INI_MAX_LINE_LENGTH | By default it will be 256	| Maximum number of characters allowed per line
INI_MAX_FILE_NAME_LENGTH | 32 by default | Maximum length of a file location
INI_MAX_SECTION_NAME_LENGTH | 32 by default | Maximum number of characters allowed in a section name
INI_MAX_SECTION_NAME_LENGTH | 32 by default | Maximum number of characters allowed in a section name
INI_MAX_KEY_NAME_LENGTH	| 64 by default	| Maximum number of characters allowed in a key name
INI_MAX_KEY_VALUE_LENGTH | INI_MAX_LINE_LENGTH by default | Maximum number of characters allowed in a key value
INI_MAX_REPLACEMENT_TAG	| 24 by default	| Maximum number of characters allowed in a replacement tag
INI_FLOATING_POINT_PRECISION | 16 by default | Maximum number of characters required to store the largest and most precise float + 1
INI_INTEGER_DIGITS | 10 by default | Maximum number of characters required to store the largest integer + 1
INI_HEX_DIGITS | 8 by default | Maximum number of characters required to store the largest hexadecimal number + 1
INI_BIN_DIGITS | 33 by default | Maximum number of characters required to store the longest binary number + 1
INI_MAX_FUNCTION_NAME_LENGTH | 32 by default | Length of PAWN function identifiers(can be lesser than the maximum limit)
INI_WRITE_FALSE_VALUE | "flase" by default | String to be used in WriteBool as well as ReadBool for false
INI_WRITE_FALSE_VALUE_SIZE | 6 by default | Size of INI_WRITE_FALSE_VALUE string
INI_WRITE_TRUE_VALUE | 32 by default | String to be used in WriteBool as well as ReadBool for true
INI_WRITE_TRUE_VALUE_SIZE | "true" by default | Size of INI_WRITE_TRUE_VALUE string

To change a default setting just define it with value of your choice before including eINI.

####Liberal Mode:
This mode liberalizes the INI standard allowing bad INI files to be parsed without issuing any errors.Enabling this mode only affects the parser.It will slightly improve the performance of the parser.

List of changes from default mode:
If white-spaces are not enabled then any section or key name containing space will be ignored instead of giving an error and halting the parser.You can enable whitespace along with LIBERAL Mode.
  
```
    [SECTION ONE] ;This section declaration will be ignored and treated as if it wasn't there
    key one = 123123 ; This line will be ignored

    Empty sections, invalid sections, invalid keys, invalid lines will be ignored
    [code][] ;This line will be ignored
    $$$ ;This line will be ignored
```

Section or key names can now contain symbols such as $,%,&,etc.They can be made up of anything even non graphical characters.
    The following lines are valid:

```
    [$ection]
    k$ey=123123
    a!b@c#d$e%f^g&h*i(j)k-l+=123123 ;The '=' will mean end of the key name
```
#### Assume Formatted Mode:
Tells the parser that the file is neatly formatted and it needn't do format checks.This will improve the efficiency of the parser by 30%-40% but decreases the versatility of the INI files.

In this mode the parser makes the following assumptions:

* The INI File follows the INI Standard mentioned in INI Specificiations
* No leading spaces before a section name
* No whitespace are found in section or key names until its enabled
* No terminal spaces in section or key names
* Terminated Section Tags
* Section and key names are valid
* No random lines(i.e: a line which is not a key or a section or a comment or a blank line)
* No warning will be given for empty keys


#####Example of a formatted INI:
```
key1=123123 ;No leading spaces
[SECTION] ;no leading spaces here too
key34=45356
key345=2342634
;Comment lines are still allowed

;Blank lines are also allowed
```
If INI files are not in the expected format when this mode is enabled then the parser will show some kind of undefined behavior.

#### Careful Mode:
This mode assumes that programmer is very careful.Tells the script to assume that no invalid handles or any such careless mistake will not happen.This will make negligible difference in performance of the script in this version.Just a useless feature right now in this version.

I strongly recommend this mode to be turned off since it is has negligible impact on the performance in the current release and humans are stupid and can never be perfect.

## Opening/Closing Files & INI Handles
Just like a File Handle(File:file), eINI uses INI Handles(INI:ini).This is similar to the INI: tag used in y_ini.This is basically used to identify an INI File and also to distinguish between INI Handles,File Handles and normal variables.

Creating an INI Handle is as simple as declaring a variable:

```
new INI:handle;
```
Every function that belongs to eINI needs to be prefixed with INI:: before calling.This work just like C++ Namespaces.

##### These are the basic functions:
Function | Description
-------- | -----------
CreateINI | Creates an INI file for writing
OpenINI  | Opens an INI File for reading or writing or both depending on the mode argument passed
CloseINI  | Saves the INI file and invalidates the INI Handle
IsValidHandle  | Returns true if the handle is valid else false

###CreateINI
**Definition:**INI::CreateINI(const fname)
**Parameters:**fname takes the location along with the filename that is to be created
**Returns:**INI Handle (with INI:) for the newly created file or an error code
**Remarks:**The file is not physically created until CloseINI is called

**Exceptions:**
INI_ERR_FILE_ALREADY_EXISTS - The file already exists
INI_ERR_MAX_FILE_LIMIT - Maximum simultaneously operable files limit has been reached

```
new INI:handle = INI::CreateINI("config \\mysql.ini");
```

###OpenINI
**Definition:**INI::OpenINI(const fname,mode=INI_READ_WRITE)
**Parameters:**

    fname takes the location along with the filename that is to be opened
    mode can take INI_READ_WRITE/INI_READ/INI_WRITE

**Returns:**INI Handle (with INI:) for the opened file or an error code
**Remarks:**Use the mode parameter to enhance performance

**Exceptions:**
INI_ERR_FILE_DOES_NOT_EXIST - The file doesn't exist
INI_ERR_MAX_FILE_LIMIT - Maximum simultaneously operable files limit has been reached

```
new INI:handle = INI::OpenINI("config \\mysql.ini");
```

**Why use mode parameter?**
Suppose you are only writing to the file then do you think the parser needs to store the value of every key?
The answer is no because we won't need the values.So by setting the mode to INI_WRITE we tell the parser that we are only writing so parse only key and section names.Will improve performance to a great extent for large files.

Suppose you are only reading the file then do you think it is necessary to save the file?
The answer is no because you won't be making any changes to the file.

###CloseINI
**Definition:**INI::CloseINI(INI:filehandle,bool:savebuffer=true)
**Parameters:**

    filehandle takes the INI handle which is to be closed
    savebuffer should be set to false if you do not want CloseINI to save the buffer to the file

**Returns:**0 for normal execution or an error code
**Remarks:**The file won't be saved and you will lose an INI Handle if CloseINI is not called

**Exceptions:**
INI_ERR_INVALID_HANDLE - An invalid handle was passed to CloseINI
INI_ERR_PARSING_FAILED - The file couldn't be parsed.This would only happen if the file was opened, not used and there is a syntax error in the file.

```
INI::CloseINI(handle); 
INI::CloseINI(handle,false);
```

###IsValidHandle
**Definition:**INI::IsValidHandle(INI:handle)
**Parameters:**INI Handle that has to be checked for validity
**Returns:**True if the given INI Handle is valid else false
**Remarks:**Primarily used to check if OpenINI or CreateINI was successful

```
new INI:handle = INI::OpenINI("sql.ini");
if(INI::IsValidHandle(handle))
{
      //Safe to use the handle
}
else print("Couldn't load sql configuration");
```

## How the parser works(Advanced & Optional)
The parser checks each and every line and stores the information regarding the line in an user-defined enumerator array.It uses linked lists to the store the lines.Once the parser identifies the type of the line, it creates a key or a section element in an user-defined enumerator array of keys or sections respectively.The keys are also stored in linked lists.Each section and key is given an id based on the segment-offset method.

#### Segment-Offset Method:
A segment is an index or an address which indicates the start of a region of memory and offset is also an index or an address which tells how far the variable from the segment is situated in the memory.

If you have had a glimpse through the include, you would have probably noticed these

```
static stock INI_Line[INI_MAX_MULTI_FILES*INI_MAX_LINES][E_INI_LINE];
static stock INI_Section[INI_MAX_MULTI_FILES*INI_MAX_SECTIONS][E_INI_SECTION];
static stock INI_Key[INI_MAX_MULTI_FILES*INI_MAX_KEYS][E_INI_KEY];
```

Let's investigate INI_Key.The number of elements with INI_Key is INI_MAX_MULTI_FILES\*INI_MAX_KEYS.This variable 'INI_Key' stores the Keys for all the keys of different files.Each file gets its segment and each key gets an offset.The indexes that belong to the first file would be from 0 to INI_MAX_KEYS and of the second file would be INI_MAX_KEYS to INI_MAX_KEYS\*2 and so on...

For nth file, INI_MAX_KEYS\*(n-1) to INI_MAX_KEYS*n belongs to the nth INI Handle.

Now to access a key of the file, we would need an offset.The offset indicates how far away from the segment the key is.

**Lets take an example:**
```
[SECTION1]
key1=123
key2=4534
[SECTION2]
key3=23423
.
.
.
```

Lets assume that this was the second file that was opened and has been assigned the INI Handle 2.So this handle would own the keys with index starting from INI_MAX_KEYS to INI_MAX_KEYS\*2.So its starting index of the segment would be INI_MAX_LINES.The key one(i.e:"key1") gets its absolute index as INI_MAX_KEYS and offset as 0, the second key(i.e:"key2") gets an absolute index as INI_MAX_KEYSS+1, an offset of 1, third key(i.e:"key3") gets an absolute index as INI_MAX_KEYS+2 and offset as 2 and so on.All of these keys have the segment index as INI_MAX_KEYS.

This is how eINI assigns key ids.

Now to get the name of the key of key 'n' of this file, we use the following formula

```
INI_Key[segment + offset][E_INI_KEY_name];
INI_Key[INI_MAX_KEYS + n][E_INI_KEY_name]

INI_Key[INI_MAX_KEYS + 2][E_INI_KEY_name] //Gets the name of key3
```

I hope that now you have a fair idea about how indexing(giving ids) in eINI works.

So we would come across two terms while using eINI namely relative keyid/sectionid and absolute keyid/sectionid.
This is exactly same as segment and offset.

The parser assigns IDs linearly.The first key of the file gets offset 0,second gets offset 1 and so on.Similarly the first section gets an offset of 1, second gets an offset of 2 and so on.Where did the offset 0 go?Its reserved for global section irrespective if there is any global key or not(global keys could be added later).

#####Why do we need to know this?**
You can exploit the way the parser assigns IDs linearly to improve the performance of the script.Instead of asking eINI to search and find the section or the key, you could directly tell the Read or Write functions the keyids and sectionids knowing the file already which would improve the performance to a large extent(we would avoid so many strcmps for finding sections and keys). We'll see more examples later in the Reading and Writing Sections.

**Example:**

```
key1=asd
[SEC1]
key1=asdasd
key2=34234
[SEC2]
a=123
b=234 ;some gibberish..asdasd.sd.ad.as.da.sd.sad
c=345
[SEC3]
[SEC4]
note=the previous section was empty ;random comment
```

**Relative Key ID Assignments:**
* key1 = 0 (Global Key, therefore has a sectionid 0)
* key1 = 1(key1 of SEC1)
* key2 = 2
* a = 3
* b= 4
* c = 5

**Relative Section ID Assignments:**
* Global Section = 0 (irrespective of if there is any element or not)
* SEC1 = 1
* SEC2 = 2
* SEC3 = 3
* SEC4 = 4
