# INI Specifications
INI files are simple text files usually with .ini extension which are composed of sections,keys and their values.There have been different standards for ini files over many years.eINI supports many INI Standards with a variety of options which can be toggled as per ones needs.One must follow these rules while manually creating or editing INI files so that the file makes sense to the eINI Parser.

### Keys(properties)
The basic element contained in an INI File is a key(also known as property). Each key consists of a name and a value which is delimited by a '=' or an ':' sign depending on your settings('=' by default).

```name=value

myinteger=123
myfloat=12.3
mystring=this is a string
```

By default, eINI treats all of the keys that are given below as equivalent.The leading spaces and the ending spaces of a key name are insignificant.The leading spaces are insignificant for a key value but terminal spaces are significant.These examples must make this clear.

```example=123
example    =123
     example                =                    123
example = 123;
example = 123#Comments can be indicated by either using a '#' or a ';'
example = 123;Anything after a ';' or a '#' will be considered as a comment line
example = 123;Comments will not contribute to the value of the key

example = 123 ;
example = 123; These two keys are not equivalent since the previous key has a terminal space and this one doesn't
```
The name must be made up of alphanumeric characters.An underscore may be used.Spaces in the name aren't allowed by default but they can be enabled by defining INI_ENABLE_WHITESPACE before including this script.You can use almost any character(characters which cause ambiguity are not allowed such as '=') in the key name if you are running the processor in LIBERAL mode.

The following are invalid key definitions.

```
e$x%ample = 123 ;The key name has $ and % which are invalid characters until you are in LIBERAL mode
example key = 123 ;This key name has a space in it which isn't allowed by default
```

### Sections
Keys can(but not compulsory) be grouped into arbitrarily named sections.The beginning of each section is indicated by enclosing the section name within square brackets.The keys that do not belong to any section(the keys that are defined before any section is defined) are termed as Global Keys.Global Keys belong to the global section.There is no explicit delimiter that indicates end of a section;the sections end at the declaration of the next section.

```
key1 = 123124 ;This is a global key
[SECTION_NAME]
key1= 123
key2 = 145 ;Section ends here
[ANOTHER_SECTION]
key1 = 234
key2 = 134
key3= 454
```

Here too, the leading and ending spaces in the section name are not significant.The following section declarations are identical

```
[SECTION]
[  SECTION  ]
[ SECTION] ;You can also have comments here too
```
Every section name must be made up of alphanumeric characters.An underscore can be used.Spaces aren't allowed by default but they can be enabled by defining INI_ENABLE_WHITESPACE before including this script.Any character(characters which cause ambiguity are not allowed such as ']') can be used in the section names if you are running the processor in LIBERAL mode.The following section declarations are invalid.

```
[SECT ION] ;The space isn't supposed to be there
[$ection] ; $ is not an alphanumeric character nor an underscore - allowed if you are in LIBERAL mode
[Section ;This is invalid because ']' character is missing;this can be disabled
[] ; Empty or Null Sections are not allowed
```

### Comments
Comments can take their own line or can be used in key/section declarations as depicted in the above examples.Comment lines are indicated by beginning the line with a ';' or a '#'. Comment lines are ignored by the parser.

```
; this is a comment line - can write any gibberish crap here like asdasdas bdku asgdbasdb
#Hey! I am a comment line to!!
          ;The leading spaces don't matter
```

### Blank Lines
You can have blank lines in the file.These lines will be ignored by the parser.These lines can be used to format the file and make it more readable to the human eye.

```
[Section1]
key1=23

[Section2] ;The previous line was a blank line and will be ignored
thekey=12324
```

### Random Lines
Random Lines are the lines which make no sense to the parser.Such lines are not allowed until you are in LIBERAL mode where random lines are treated as comment lines.

```
$512341Dasd ;Parser says "WTF is this"
1238912y 39p8
1230 hihd asld.
```

### Duplicate Names
Only one key with a particular name can exist within a section.Duplicate keys which are found later will give rise to a warning and will be ignored while reading(the first key with that name will be considered). This implies for section names also.

### Case Sensitivity
Both case sensitive and non-case-sensitive parsing are supported.They can be toggled by defining INI_DISABLE_CASE_SENSITIVITY before including this script.

Escape Characters & Replacements
Escape Characters can be used in the key values.These are necessary because using a ; or # or any other special character in the value would cause problems.For example using ';' would indicate a comment and the rest of the value will be ignored.So to add a ';' in the value of a key, you must use '\;' which the parser will count as a character that is a part of the value.

There is a topic dedicated to Escape Characters & Replacements and everything will be discussed in detail in that section.