# Reading
eINI supports reading by calling reading functions individually as well as dynamic reading/loading(which is similar to y_ini).We will look into both of them separately.

## Static Loading
eINI provides functions to read strings,integers,floats,hexadecimal numbers,binary numbers,arrays,enumerators.It also provides lazy programmers with a function which can be used to read multiple keys simultaneously at the cost efficiency.

These are the functions that can be used to obtain values of the keys.

Function | Description
-------- | -----------
ReadString | Gets the value of a key as a string
ReadBool | Used to read keys with Boolean values
ReadInteger | Gets the value of a key as an integer
ReadFloat | Gets the value of a key has a floating point number
ReadHex | Reads a value in hexadecimal format and gets an integer equivalent for it
ReadBinary | Reads a value in binary format and gets an integer equivalent for it
ReadArray | Reads an array
ReadEnum | Reads an enum(fills the whole enum with data)
ReadFormat | For lazy programmers who want to read multiple keys in one go

###ReadString
Gets the value of a key as a string.

**Definition:**INI::ReadString(INI:filehandle,result[],const key[],const section[]="",keyid=-1,sectionid=-1,result_size=sizeof(result),section_size=sizeof(s ection),key_size=sizeof(key))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* result is the array where the read string has to be stored
* key is the name of the key
* section is the name of the section where the key has to be searched
* keyid is the relative key id if it is known
* sectionid is the relative section id if it is known
* result_size is the size of the result parameter
* section_size is the size of the section parameter
* key_size is the size of the key parameter

**Returns:**Returns keyid(relative) if the key is found or an error code

**Remarks:**Use keyid parameter when ever possible or at least sectionid parameter if known to improve performance.

**Exceptions:**

INI_KEY_NOT_FOUND - The key whose value was requested was not found in the file

INI_ERR_INVALID_HANDLE - The INI Handle passed is invalid

INI_ERR_PARSING_FAILED - The parsing of the file failed

```
new password[64];
INI::ReadString(handle,password,"pass","login_cred"); //Searches for pass in login_cred
INI::ReadString(handle,password,"pass"); //Searches for pass in the global section
INI::ReadString(handle,password,"pass","",-1,sectionid); //Searches for pass in section with id sectionid
INI::ReadString(handle,password,"","",1); //Gets the value of key with keyid 1
```

####ReadBool
This function interprets the value of the given key and tells the Boolean value associated with it.If the value is equal to '1' or 'true' then the variable parameter will be set to true.If the value is equal to '0' or 'false' then the variable parameter is set to false.

**Definition**:INI::ReadBool(INI:filehandle,&bool:variable,const key[]="",const section[]="",keyid=-1,sectionid=-1,section_size=sizeof(section),key_size=sizeof(key ))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* variable is the boolean variable where the result has to be stored
* key is the name of the key
* section is the name of the section where the key has to be searched
* keyid is the relative key id if it is known
* sectionid is the relative section id if it is known
* section_size is the size of the section parameter
* key_size is the size of the key parameter

**Returns:**Returns keyid(relative) if the key is found or an error code

**Remarks:**Use keyid parameter when ever possible or at least sectionid parameter if known to improve performance.

**Exceptions:**

INI_KEY_NOT_FOUND - The key whose value was requested was not found in the file

INI_ERR_INVALID_HANDLE - The INI Handle passed is invalid

INI_ERR_PARSING_FAILED - The parsing of the file failed

INI_ERR_INVALID_BOOL - The value cannot be interpreted (value is not acceptable)


```
new bool:rcon_password_enabled;
INI::ReadBool(handle,rcon_password_enabled,"ispass","login_cred"); //Searches for ispass in login_cred
INI::ReadBool(handle,rcon_password_enabled,"ispass"); //Searches for ispass in the global section
INI::ReadBool(handle,rcon_password_enabled,"ispass","",-1,sectionid); //Searches for ispass in section with id sectionid
INI::ReadBool(handle,rcon_password_enabled,"","",1); //Gets the value of key with keyid 1
```

**Example:**
Assume that we are working on this file

```
[SECTION1]
key1=true
key2=false
key3=1
key4=0
key5=not a bool
```

If we use ReadBool on all the keys, these will be the results:
ReadBool will set variable to true when key1 is read
ReadBool will set variable to false when key2 is read
ReadBool will set variable to true when key3 is read
ReadBool will set variable to false when key4 is read
ReadBool will not touch the variable and will return that it is an invalid bool

#### ReadInteger
Gets the integral value of a key

**Definition:**INI::ReadInteger(INI:filehandle,&variable,const key[]="",const section[]="",keyid=-1,sectionid=-1,section_size=sizeof(section),key_size=sizeof(key ))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* variable is the variable where the result has to be stored
* key is the name of the key
* section is the name of the section where the key has to be searched
* keyid is the relative key id if it is known
* sectionid is the relative section id if it is known
* section_size is the size of the section parameter
* key_size is the size of the key parameter

**Returns:**Returns keyid(relative) if the key is found or an error code

**Remarks:**
Use keyid parameter when ever possible or at least sectionid parameter if known to improve performance. Variable will be set to zero if the value associated with the key is not numeric

**Exceptions:**

INI_KEY_NOT_FOUND - The key whose value was requested was not found in the file

INI_ERR_INVALID_HANDLE - The INI Handle passed is invalid

INI_ERR_PARSING_FAILED - The parsing of the file failed


```
new var;
INI::ReadInteger(handle,var,"int","nums"); //Searches for int in nums
INI::ReadInteger(handle,var,"int"); //Searches for int in the global section
INI::ReadInteger(handle,var,"int","",-1,sectionid); //Searches for int in section with id sectionid
INI::ReadInteger(handle,var,"","",1); //Gets the value of key with keyid 1
```

#### ReadFloat
Gets a floating point number from the key

**Definition:**INI::ReadFloat(INI:filehandle,&Float:variable,cons t key[]="",const section[]="",keyid=-1,sectionid=-1,section_size=sizeof(section),key_size=sizeof(key ))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* variable is the variable where the result has to be stored
* key is the name of the key
* section is the name of the section where the key has to be searched
* keyid is the relative key id if it is known
* sectionid is the relative section id if it is known
* section_size is the size of the section parameter
* key_size is the size of the key parameter

**Returns:**Returns keyid(relative) if the key is found or an error code

**Remarks:**
Use keyid parameter when ever possible or at least sectionid parameter if known to improve performance.
Some precision will be lost while the key value which is read as string is converted to a float

**Exceptions:**

INI_KEY_NOT_FOUND - The key whose value was requested was not found in the file

INI_ERR_INVALID_HANDLE - The INI Handle passed is invalid

INI_ERR_PARSING_FAILED - The parsing of the file failed


```
new var;
INI::ReadFloat(handle,var,"float","nums"); //Searches for float in nums
INI::ReadFloat(handle,var,"float"); //Searches for float in the global section
INI::ReadFloat(handle,var,"float","",-1,sectionid); //Searches for float in section with id sectionid
INI::ReadFloat(handle,var,"","",1); //Gets the value of key with keyid 1
```

#### ReadHex
Gets the integral value of a key where the value is expressed in hexadecimal notation

**Definition:**INI::ReadHex(INI:filehandle,&variable,const key[]="",const section[]="",keyid=-1,sectionid=-1,section_size=sizeof(section),key_size=sizeof(key ))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* variable is the variable where the result has to be stored
* key is the name of the key
* section is the name of the section where the key has to be searched
* keyid is the relative key id if it is known
* sectionid is the relative section id if it is known
* section_size is the size of the section parameter
* key_size is the size of the key parameter

**Returns:**Returns keyid(relative) if the key is found or an error code

**Remarks:**
Use keyid parameter when ever possible or at least sectionid parameter if known to improve performance.
variable will be set to the integral value of the hex value until an unknown hex digit is encountered or end of the value

**Exceptions:**

INI_KEY_NOT_FOUND - The key whose value was requested was not found in the file

INI_ERR_INVALID_HANDLE - The INI Handle passed is invalid

INI_ERR_PARSING_FAILED - The parsing of the file failed


```
new var;
INI::ReadHex(handle,var,"inth","nums"); //Searches for inth in nums
INI::ReadHex(handle,var,"int"); //Searches for inth in the global section
INI::ReadHex(handle,var,"int","",-1,sectionid); //Searches for inth in section with id sectionid
INI::ReadHex(handle,var,"","",1); //Gets the value of key with keyid 1
```

####ReadBinary
Gets the integral value of a key where the value is expressed in binary notation

**Definition:**INI::ReadBinary(INI:filehandle,&variable,const key[]="",const section[]="",keyid=-1,sectionid=-1,section_size=sizeof(section),key_size=sizeof(key ))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* variable is the variable where the result has to be stored
* key is the name of the key
* section is the name of the section where the key has to be searched
* keyid is the relative key id if it is known
* sectionid is the relative section id if it is known
* section_size is the size of the section parameter
* key_size is the size of the key parameter

**Returns:**Returns keyid(relative) if the key is found or an error code

**Remarks:**
Use keyid parameter when ever possible or at least sectionid parameter if known to improve performance.
variable will be set to the integral value of the hex value until an unknown binary digit is encountered or end of the value

**Exceptions:**

INI_KEY_NOT_FOUND - The key whose value was requested was not found in the file

INI_ERR_INVALID_HANDLE - The INI Handle passed is invalid

INI_ERR_PARSING_FAILED - The parsing of the file failed


```
new var;
INI::ReadBinary(handle,var,"intb","nums"); //Searches for intb in nums
INI::ReadBinary(handle,var,"intb"); //Searches for intb in the global section
INI::ReadBinary(handle,var,"intb","",-1,sectionid); //Searches for intb in section with id sectionid
INI::ReadBinary(handle,var,"","",1); //Gets the value of key with keyid 1
```

### ReadArray
Parses an array key and fills the given array with the correct values.

**Definition:**INI::ReadArray(INI:filehandle,array[],const key[]="",const section[]="",keyid=-1,sectionid=-1,array_size=sizeof(array),section_size=sizeof(sec tion),key_size=sizeof(key))

**Parameters:**    
* filehandle takes the INI Handle on which to operate
* array where the value has to be stored
* key is the name of the key
* section is the name of the section where the key has to be searched
* keyid is the relative key id if it is known
* sectionid is the relative section id if it is known
* array_size is the size of the section parameter
* section_size is the size of the section parameter
* key_size is the size of the key parameter

**Returns:**Returns keyid(relative) if the key is found or an error code

**Remarks:**
* Use keyid parameter when ever possible or at least sectionid parameter if known to improve performance.
* Filling of the array will stop if an exception occurs

**Exceptions:**

INI_KEY_NOT_FOUND - The key whose value was requested was not found in the file

INI_ERR_INVALID_HANDLE - The INI Handle passed is invalid

INI_ERR_PARSING_FAILED - The parsing of the file failed


```
new var[5];
INI::ReadArray(handle,var,"arr","nums"); //Searches for arr in nums
INI::ReadArray(handle,var,"arr"); //Searches for arr in the global section
INI::ReadArray(handle,var,"arr","",-1,sectionid); //Searches for arr in section with id sectionid
INI::ReadArray(handle,var,"","",1); //Gets the value of key with keyid 1
```

#### ReadEnum
Parses an enum key and loads an enum array.

**Definition:**
INI::ReadEnum(INI:filehandle,enum_array[],enum_unit_size,const key[]="",const section[]="",keyid=-1,sectionid=-1,section_size=sizeof(section),key_size=sizeof(key ))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* array where the value has to be stored
* enum_unit_size is the size of the enum
* key is the name of the key
* section is the name of the section where the key has to be searched
* keyid is the relative key id if it is known
* sectionid is the relative section id if it is known
* section_size is the size of the section parameter
* key_size is the size of the key parameter

**Returns:**Returns keyid(relative) if the key is found or an error code

**Remarks:**
Use keyid parameter when ever possible or at least sectionid parameter if known to improve performance.
Filling of the array will stop if an exception occurs

**Exceptions:**

INI_KEY_NOT_FOUND - The key whose value was requested was not found in the file

INI_ERR_INVALID_HANDLE - The INI Handle passed is invalid

INI_ERR_PARSING_FAILED - The parsing of the file failed


```
new var[5][ENUM];
INI::ReadEnum(handle,var[0],sizeof(var[]),"arr","nums"); //Searches for arr in nums
INI::ReadEnum(handle,var[1],sizeof(var[]),"arr"); //Searches for arr in the global section
INI::ReadEnum(handle,var[2],sizeof(var[]),"arr","",-1,sectionid); //Searches for arr in section with id sectionid
INI::ReadEnum(handle,var[3],sizeof(var[]),"","",1); //Gets the value of key with keyid 1
```

#### ReadFormat
Read multiple keys in one line at the cost of efficiency.

**Definition:**INI::ReadFormat(INI:filehandle,sectionid,const format[],{Float,_}:...)

**Parameters:**
filehandle takes the INI Handle on which to operate
sectionid takes the relative section id
format must give the type of data of the section in key order
key1,result1,key2,result2....

**Returns:** 0 always

**Remarks:**
This function is very slow, so try to avoid using this function

**List of valid specifiers:**

Specifier | Symbol | Data Type
--------- | ------ | ---------
Integer Data Type | d or i | Calls ReadInteger to get the integral value
String Data Type | s | Calls ReadString directly
Float Data Type	| f | Calls ReadFloat to get the value of the key
Binary Data Type | b | Calls ReadBinary to parse the key
Hexadecimal Data Type | X or x | Calls ReadHex to parse the key
Boolean Data Type | T or F | Calls ReadBool to parse the key

NOTE:Using an invalid specifier will stop the reading process.

```
;Example INI
[SECTION1]
a=5.4
b=str
c=0xFF
d=234234
```

```
new var1[10],Float:var2,var3,var4;
INI::ReadFormat(handle,1,"fsxi","a",var2,"b",var1,"c",var3,"d",var4);
```

##Dynamic Loading using ParseINI

Dynamic Loading is the other method to read keys.This system is similar to y_ini.The parser calls a function each time a key is parsed.The main advantage of this feature is the ability to broadcast all the data across all running scripts.To summarize everything the parser uses CallRemoteFunction to call the LoadFunction.

####ParseINI
Parses the INI File and caches keys and sections

**Definition:**INI::ParseINI(INI:filehandle,const LoadFunction[] = "",bool:dynamic=false,extra=0,bool:pass_extra=fals e,bool:func_with_key=false)

**Parameters:**
* filehandle is the INI Handle which should be parsed
* LoadFunction is the function name which should be called for dynamic loading
* dynamic should be set to true for Dynamic Loading else false for just parsing
* extra is the extra information that has to be passed to the Load Function
* pass_extra tells if the extra parameter is used
* func_with_key If false,first occurrence of %s in LoadFunction will be replaced with section name only
* If true,the first two occurrences of %s in LoadFunction will be replaced with section
    name followed by key name respectively

**Returns:**
Returns 0 for normal execution
It also returns 0 if file was not meant to be parsed(in case of a new file)
Or an error code

**Exceptions:**

INI_ERR_INVALID_HANDLE - Invalid File Handle

INI_ERR_SYNTAX - The INI file does not meet the required format

```
INI::ParseINI(myhandle); //Normal Parsing
INI::ParseINI(myhandle,"Load_%s",true); //Parsing with dynamic loading.The %s will be replaced with the section name
INI::ParseINI(myhandle,"Load_%s",true,playerid,true); //Parsing with dynamic loading with extra parameter
INI::ParseINI(myhandle,"Load_%s_%s",true,random_number,false,true); //Parsing with dynamic loading.The %s will be replaced with section and key name
INI::ParseINI(myhandle,"Load_%s_%s",playerid,true,true); //Parsing with dynamic loading with extra paramter
```

Load Function must be passed with a '%s' specifier where you want the parser to add the Section Name before calling, i.e: if Load Function is "Load_func_%s" will be changed to "Load_func_SECTION_NAME" during parsing.The keys in the global section will call the callback with ""(i.e:Nothing will be substituted) as section name.

To understand better, lets take an example.Let the text given below be our example INI File.

```
key=234567
[SECTION1]
asd=23
eqwe=123
eqwaxe=88
[SECTION2]
asd=2
iii=66
```

Lets assume that the "MyFunc_%s" is passed to ParseINI as LoadFunction parameter.
The Load Function will be called 6 times as there are 6 keys.

To read all the keys, we would need a total of 3 functions.

```
//If you are not using the extra parameter
public MyFunc_(const key[],const value[]) //For global keys
{
       if(!strcmp(key,"key"))
             MyVar=strval(value);
}
public MyFunc_SECTION1(const key[],const value[]) //Called three times 
{
      if(!strcmp(key,"asd"))
             MyVar=strval(value);
}
public MyFunc_SECTION2(const key[],const value[]) //Called two times
{
     //Do whatever you want with the key
} 

//If you are using the extra parameter
public MyFunc_(const key[],const value[],extra); //For global keys
public MyFunc_SECTION1(const key[],const value[],extra); //Called for asd,eqwe,eqwaxe
public MyFunc_SECTION2(const key[],const value[],extra); //Called for asd,iii
```

The returns from the Load Function are not handled by the parser.The key and value will have the name of the key and its value respectively.

If you are using func_with_key then the second occurrence of '%s' will be replaced with the key name.For example, if "MyFunc_%s_%s" was passed to ParseINI as Argument then "MyFunc_SECTION_KEY" will be called for each key. 