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