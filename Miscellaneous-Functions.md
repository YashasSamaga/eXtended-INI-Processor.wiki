#Miscellaneous Functions
eINI has some more functions which will be discussed here.

**List of Miscellaneous Functions:**

Function | Description 
-------- | -----------
DeleteSection | Delete an entire section
DeleteKey | Delete a key
GetSectionID | Get relative section ID from section name
GetKeyID | Get relative key ID from key name
GetSectionName | Get Section Name from relative section id
GetKeyName | Get Key Name from relative key id
DumpINI | Dumps the contents of a file in the Server Window


###DeleteSection 
Delete an entire section

**Definition:**INI::DeleteSection(INI:filehandle,const section[]="",sectionid=-1,section_size=sizeof(section))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* section is the name of the section that should be deleted
* sectionid is the relative section id if it is known
* section_size is the size of the section parameter

**Returns:**Returns 0 on success or an error code

**Exceptions:**
INI_ERR_INVALID_HANDLE - Invalid INI Handle was passed to the function
INI_SECTION_NOT_FOUND - Section does not exist
INI_ERR_INVALID_ID - Invalid Section ID

```
new var = 123123;
INI::DeleteSection(handle,"DELETEME"); //Delete DELETEME
INI::DeleteSection(INI:filehandle,"",2); //Delete Section with section id 2
```

###DeleteKey
Deletes a key

**Definition:**INI::DeleteKey(INI:filehandle,const key[],const section[]="",keyid=-1,sectionid=-1,key_size=sizeof(key),section_size=sizeof(section ));

**Parameters:**
* filehandle takes the INI Handle on which to operate
* key is the name of the key that has to be deleted
* section is the name of the section where the key resides
* keyid is the relative key id if it is know
* sectionid is the relative section id if it is known
* key_size is the size of the key parameter
* section_size is the size of the section parameter

**Returns:**Returns 0 on success or an error code

**Exceptions:**
INI_ERR_INVALID_HANDLE - Invalid INI Handle was passed to the function
INI_KEY_NOT_FOUND - Key does not exist
INI_ERR_INVALID_ID - Invalid Section ID

```
INI::DeleteKey(handle,"DELKEY","SEC");
INI::DeleteKey(handle,"DELKEY","",-1,2);
INI::DeleteKey(handle,"","",2);
INI::DeleteKey(handle,"DELKEY","");
```

###GetSectionID
Get relative section id from section name

**Definition:**INI::GetSectionID(INI:filehandle,const section[],section_size=sizeof(section))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* section is the name of the section
* section_size is the size of the section parameter

**Returns:**Returns the relative section id or an error code

**Exceptions:**
INI_ERR_INVALID_HANDLE - Invalid INI Handle was passed to the function
INI_SECTION_NOT_FOUND - Section does not exist

```
INI::GetSectionID(handle,"SECTION");
```

### GetKeyID
Get relative key id from key name

**Definition:**INI::GetKeyID(INI:filehandle,const key[],const section[]="",sectionid=-1,section_size=sizeof(section),key_size=sizeof(key ))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* key is the name of the key
* section is the name of the section
* sectionid is the relative section id if known
* section_size is the size of the section parameter
* key_size is the size of the key parameter

**Returns:**Returns the relative key id or an error code

**Exceptions:**
INI_ERR_INVALID_HANDLE - Invalid INI Handle was passed to the function
INI_KEY_NOT_FOUND - Key does not exist

```
INI::GetKeyID(handle,"KEY","SECTION");
INI::GetKeyID(handle,"KEY","",1);
INI::GetKeyID(handle,"KEY","");
```

###GetSectionName
Get section name from section id

**Definition:**INI::GetSectionName(INI:filehandle,result[],sectionid,result_size=sizeof(result))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* result is the array where the section name has to be stored
* sectionid is the relative section id
* result_size is the size of result

**Returns:**Returns 0 on success or an error code

**Exceptions:**
INI_ERR_INVALID_HANDLE - Invalid INI Handle was passed to the function
INI_ERR_INVALID_ID - Invalid Section ID

```
new res[32];
INI::GetSectionName(handle,res,1);
```

###GetKeyName
Get key name from key id

**Definition:**INI::GetKeyName(INI:filehandle,result[],keyid,result_size=sizeof(result))

**Parameters:**
* filehandle takes the INI Handle on which to operate
* result is the array where the section name has to be stored
* keyid is the relative section id
* result_size is the size of result

**Returns:**Returns 0 on success or an error code

**Exceptions:**
INI_ERR_INVALID_HANDLE - Invalid INI Handle was passed to the function
INI_ERR_INVALID_ID - Invalid Key ID

```
new res[32];
INI::GetKeyName(handle,res,1);
```

###WriteBuffer
Writes the buffer to the file

**Definition:**INI::WriteBuffer(INI:filehandle)
**Parameters:**
* filehandle takes the INI Handle which has to be saved

**Returns:**Returns 0 on success or an error code

**Exceptions:**
INI_ERR_INVALID_HANDLE - Invalid INI Handle was passed to the function
INI_ERR_FILE_CREATION_FAILED - Could not create a new file
INI_ERR_PARSING_FAILED - Parsing of the file failed
INI_ERR_FAILED_TO_OPEN - Could not open the file

```
INI::WriteBuffer(handle);
```

###DumpINI
Dumps the contents of an INI File on to the Server Window

**Definition:**INI::DumpINI(INI:filehandle)

**Parameters:**
filehandle takes the INI Handle on which to operate

**Returns:**Returns 0 on success or an error code

**Exceptions:**
INI_ERR_INVALID_HANDLE - Invalid INI Handle was passed to the function

```
new res[32];
INI::DumpINI(handle);
```
