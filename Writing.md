#Writing
eINI provides lots of different methods to write keys to files efficiently.It stores all the new values in a buffer and writes them all at once instead of having to open a file every time to write something.

These are the functions that eINI provides for writing data to files.

Function | Description
-------- | -----------
WriteString | Writes a string to the file
WriteBool | Writes a boolean value
WriteInteger | Writes an integer value
WriteFloat | Writes a floating point number value
WriteHex | Writes an integer in hexadecimal notation
WriteBinary | Writes an integer in binary notation
WriteArray | Writes an array
WriteEnum | Writs an enum unit
WriteFormat | For lazy programmers who want to write multiple keys in one go

###WriteString
Writes a string

**Definition:**INI::WriteString(INI:filehandle,const data[],const key[],const section[],keyid=-1,sectionid=-1,data_size=sizeof(data),section_size=sizeof(secti on),key_size=sizeof(key))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* data is the string that is to be saved
* key is the name of the key
* section is the name of the section where the key resides.
* keyid is the relative key id if it is known
* sectionid is the relative section id if it is known
* data_size is the size of the result parameter
* section_size is the size of the section parameter
* key_size is the size of the key parameter

**Returns:**Returns keyid(relative) if the key is found or the keyid of the newly created key or an error code

**Remarks:**Use keyid parameter when ever possible or at least sectionid parameter if known to improve performance.

**Exceptions:**
INI_ERR_INVALID_HANDLE - The INI Handle passed is invalid
INI_KEY_NOT_FOUND - Key with the given keyid doesn't exist
INI_ERR_PARSING_FAILED - Parsing failed

```
INI::WriteString(handle,"this is not my password","pass","login_cred"); //Searches for pass in login_cred,if not found it will be created 
INI::WriteString(handle,"this is not my password","pass"); //Searches for pass in the global section if not found,it will be created
INI::WriteString(handle,"this is not my password","pass","",-1,sectionid); //Searches for pass in section with id sectionid, if not found it will be created
INI::WriteString(handle,"this is not my password","","",1); //Writes the data to the key with keyid 1
```

###WriteBool
Checks for falsity of the boolean variable passed and writes its equivalent to the key.

**Definition:**INI::WriteBool(INI:filehandle,bool:variable,const key[],const section[],keyid=-1,sectionid=-1,section_size=sizeof(section),key_size=sizeof(key ))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* variable is the boolean variable
* key is the name of the key
* section is the name of the section where the key resides
* keyid is the relative key id if it is known
* sectionid is the relative section id if it is known
* section_size is the size of the section parameter
* key_size is the size of the key parameter

**Returns:**Returns keyid(relative) if the key is found or the keyid of the newly created key or an error code

**Remarks:**Use keyid parameter when ever possible or at least sectionid parameter if known to improve performance.

**Exceptions:**
INI_ERR_INVALID_HANDLE - The INI Handle passed is invalid
INI_KEY_NOT_FOUND - Key with the given keyid doesn't exist
INI_ERR_PARSING_FAILED - Parsing failed

```
INI::WriteBool(handle,rcon_password_enabled,"ispass","login_cred"); //Searches for ispass in login_cred, will create the key if not found
INI::WriteBool(handle,rcon_password_enabled,"ispass"); //Searches for ispass in the global section,will create the key if not found
INI::WriteBool(handle,rcon_password_enabled,"ispass","",-1,sectionid); //Searches for ispass in section with id sectionid,will create the key if not found
INI::WriteBool(handle,rcon_password_enabled,"","",1); //Write the value to the key with id keyid
```

###WriteInteger
Writes an integer

Definition:INI::WriteInteger(INI:filehandle,variable,const key[],const section[],keyid=-1,sectionid=-1,section_size=sizeof(section),key_size=sizeof(key ))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* variable is the integer that has to be saved
* key is the name of the key
* section is the name of the section where the key resides
* keyid is the relative key id if it is known
* sectionid is the relative section id if it is known
* section_size is the size of the section parameter
* key_size is the size of the key parameter

**Returns:**Returns keyid(relative) if the key is found or the keyid of the newly created key or an error code

**Remarks:**Use keyid parameter when ever possible or at least sectionid parameter if known to improve performance.

**Exceptions:**
INI_ERR_INVALID_HANDLE - The INI Handle passed is invalid
INI_KEY_NOT_FOUND - Key with the given keyid doesn't exist
INI_ERR_PARSING_FAILED - Parsing failed

```
INI::WriteInteger(handle,var,"int","nums"); //Searches for int in nums, will create the key if it doesn't exist
INI::WriteInteger(handle,var,"int"); //Searches for int in the global section, will create the key if it doesn't exist
INI::WriteInteger(handle,var,"int","",-1,sectionid); //Searches for int in section with id sectionid, will create the key if it doesn't exist
INI::WriteInteger(handle,var,"","",1); //Writes the value to the key with keyid 1
```

###WriteFloat
Writs a float to the key

**Definition:**INI::WriteFloat(INI:filehandle,Float:variable,cons t key[],const section[],keyid=-1,sectionid=-1,section_size=sizeof(section),key_size=sizeof(key ))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* variable is the where the float to be saved is stored
* key is the name of the key
* section is the name of the section where the key resides
* keyid is the relative key id if it is known
* sectionid is the relative section id if it is known
* section_size is the size of the section parameter
* key_size is the size of the key parameter

**Returns:**Returns keyid(relative) if the key is found or the keyid of the newly created key or an error code

**Remarks:**Use keyid parameter when ever possible or at least sectionid parameter if known to improve performance.

**Exceptions:**
INI_ERR_INVALID_HANDLE - The INI Handle passed is invalid
INI_KEY_NOT_FOUND - Key with the given keyid doesn't exist
INI_ERR_PARSING_FAILED - Parsing failed

```
INI::WriteFloat(handle,var,"float","nums"); //Searches for float in nums, will create the key if it doesn't exist
INI::WriteFloat(handle,var,"float"); //Searches for float in the global section, will create the key if it doesn't exist
INI::WriteFloat(handle,var,"float","",-1,sectionid); //Searches for float in section with id sectionid, will create the key if it doesn't exist
INI::WriteFloat(handle,var,"","",1); //Writes the value to the key with keyid 1
```

### WriteHex
Writs an integer in hexadecimal notation

**Definition:**INI::WriteHex(INI:filehandle,variable,const key[],const section[],keyid=-1,sectionid=-1,section_size=sizeof(section),key_size=sizeof(key ));

**Parameters:**
* filehandle takes the INI Handle on which to operate
* variable is the integer that has to be saved in hexadecimal notation
* key is the name of the key
* section is the name of the section where the key resides
* keyid is the relative key id if it is known
* sectionid is the relative section id if it is known
* section_size is the size of the section parameter
* key_size is the size of the key parameter

**Returns:**Returns keyid(relative) if the key is found or the keyid of the newly created key or an error code

**Remarks:**Use keyid parameter when ever possible or at least sectionid parameter if known to improve performance.

**Exceptions:**
INI_ERR_INVALID_HANDLE - The INI Handle passed is invalid
INI_KEY_NOT_FOUND - Key with the given keyid doesn't exist
INI_ERR_PARSING_FAILED - Parsing failed

```
new var = 123213;
INI::WriteHex(handle,var,"inth","nums"); //Searches for inth in nums, will create the key if it doesn't exist
INI::WriteHex(handle,var,"int"); //Searches for inth in the global section, will create the key if it doesn't exist
INI::WriteHex(handle,var,"int","",-1,sectionid); //Searches for inth in section with id sectionid, will create the key if it doesn't exist
INI::WriteHex(handle,var,"","",1); //Writes the value to the key with keyid 1
```

### WriteBinary
Writes an integer value to a key in binary form

**Definition:**INI::WriteBinary(INI:filehandle,variable,const key[],const section[],keyid=-1,sectionid=-1,section_size=sizeof(section),key_size=sizeof(key ))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* variable is the integer that has to be saved in binary form
* key is the name of the key
* section is the name of the section where the key resides
* keyid is the relative key id if it is known
* sectionid is the relative section id if it is known
* section_size is the size of the section parameter
* key_size is the size of the key parameter

**Returns:**Returns keyid(relative) if the key is found or the keyid of the newly created key or an error code

**Remarks:**Use keyid parameter when ever possible or at least sectionid parameter if known to improve performance.

**Exceptions:**
INI_ERR_INVALID_HANDLE - The INI Handle passed is invalid
INI_KEY_NOT_FOUND - Key with the given keyid doesn't exist
INI_ERR_PARSING_FAILED - Parsing failed

```
new var = 123123;
INI::WriteBinary(handle,var,"intb","nums"); //Searches for intb in nums, will create the key if it doesn't exist
INI::WriteBinary(handle,var,"intb"); //Searches for intb in the global section, will create the key if it doesn't exist
INI::WriteBinary(handle,var,"intb","",-1,sectionid); //Searches for intb in section with id sectionid, will create the key if it doesn't exist
INI::WriteBinary(handle,var,"","",1); //Writes the value to the key with keyid 1
```

### WritesArray
Writes an array

**Definition:**INI::WriteArray(INI:filehandle,array[],const key[]="",const section[]="",keyid=-1,sectionid=-1,array_size=sizeof(array),section_size=sizeof(sec tion),key_size=sizeof(key))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* array is the array which will be saved
* key is the name of the key
* section is the name of the section where the key resides
* keyid is the relative key id if it is known
* sectionid is the relative section id if it is known
* array_size is the size of the section parameter
* section_size is the size of the section parameter
* key_size is the size of the key parameter

**Returns:**Returns keyid(relative) if the key is found or the keyid of the newly created key or an error code

**Remarks:**Use keyid parameter when ever possible or at least sectionid parameter if known to improve performance.

**Exceptions:**
INI_ERR_INVALID_HANDLE - The INI Handle passed is invalid
INI_KEY_NOT_FOUND - Key with the given keyid doesn't exist
INI_ERR_PARSING_FAILED - Parsing failed

```
new var[5] = {1,2,3,4,5};
INI::WriteArray(handle,var,"arr","nums"); //Searches for arr in nums, will create the key if it doesn't exist
INI::WriteArray(handle,var,"arr"); //Searches for arr in the global section, will create the key if it doesn't exist
INI::WriteArray(handle,var,"arr","",-1,sectionid); //Searches for arr in section with id sectionid, will create the key if it doesn't exist
INI::ReadArray(handle,var,"","",1); //Writes the value to the key with keyid 1
```

###WriteEnum
Writes an enum element to the file

**Definition:**INI::WriteEnum(INI:filehandle,enum_array[],enum_unit_size,const key[]="",const section[]="",keyid=-1,sectionid=-1,section_size=sizeof(section),key_size=sizeof(key ))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* enum_array whose data has to be saved
* enum_unit_size is the size of the enum
* key is the name of the key
* section is the name of the section where the key resides
* keyid is the relative key id if it is known
* sectionid is the relative section id if it is known
* section_size is the size of the section parameter
* key_size is the size of the key parameter

**Returns:**Returns keyid(relative) if the key is found or the keyid of the newly created key or an error code

**Remarks:**Use keyid parameter when ever possible or at least sectionid parameter if known to improve performance.

**Exceptions:**
INI_ERR_INVALID_HANDLE - The INI Handle passed is invalid
INI_KEY_NOT_FOUND - Key with the given keyid doesn't exist
INI_ERR_PARSING_FAILED - Parsing failed

```
//new var[MAX_PLAYERS][P_ENUM];
INI::WriteEnum(handle,var[0],sizeof(var[]),"arr","nums"); //Searches for arr in nums, will create the key if it doesn't exist
INI::WriteEnum(handle,var[1],sizeof(var[]),"arr"); //Searches for arr in the global section, will create the key if it doesn't exist
INI::WriteEnum(handle,var[2],sizeof(var[]),"arr","",-1,sectionid); //Searches for arr in section with id sectionid, will create the key if it doesn't exist
INI::WriteEnum(handle,var[3],sizeof(var[]),"","",1); //Gets the value of key with keyid 1
```

###WriteFormat
Write multiple keys in one line at the cost of efficiency.

**Definition:**INI::WriteFormat(INI:filehandle,sectionid,const format[],{Float,_}:...)

**Parameters:**
* filehandle takes the INI Handle on which to operate
* sectionid takes the relative section id
* format must give the type of data of the section in key order data1,key1,data2,key2,....

**Returns:** 0 always

**Remarks:**
This function is very slow, so try to avoid using this function

**List of valid specifiers:**

Specifier | Symbol | Data Type
--------- | ------ | ---------
Integer Data Type | d or i | Calls WriteInteger to save
String Data Type | s | Calls WriteString to save
Float Data Type	| f | Calls WriteFloat to save
Binary Data Type | b | Calls WriteBinary to save the key
Hexadecimal Data Type | X or x | Calls WriteHex to save the key
Boolean Data Type | T or F | Calls WriteBool to save the key

NOTE:Using an invalid specifier will stop the writing process.

```
;Example INI
[SECTION1]
a=5.4
b=str
c=0xFF
```

```
INI::WriteFormat(handle,1,"fsxi",2.5,"a","Awesome","b",15,"c",23123,"d");
```

```
;Resultant INI
[SECTION1]
a=2.5
b=Awesome
c=0xF
d=23123 ;created this just now
```
