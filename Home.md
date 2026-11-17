# Global XML file:
This describes the global xml file that is used to define global types for the API files and settings that can be used by the python generators.  

## Hierarchy and attributes:
```
<global>
	<target name="">
		<types>
			<type name="" use=""/>
		<settings>
			<set name="" value=""/>
	</target>
```

## Tag documentation:

---
### &lt;global&gt;
#### Description:
Root.
#### Parent:
none

---
### &lt;target&gt;
#### Description:
Contains the global settings for how to handle the API XML files for a named compiler or toolchain.
#### Parent:
* &lt;global&gt;
#### Attributes:
* name: Name of compiler or toolchain this tag should be used for.
#### Mandatory children:
* &lt;types&gt;
#### Optional children:
* &lt;settings&gt;

---
### &lt;types&gt;
#### Description:
Container of &lt;type&gt; 
#### Parent:
* &lt;target&gt;
#### Attributes:
none
#### Mandatory children:
* &lt;type&gt;

---
### &lt;settings&gt;
#### Description:
Container of &lt;set&gt; 
#### Parent:
* &lt;target&gt;
#### Attributes:
none
#### Optional children:
* &lt;set&gt;

---
### &lt;type&gt;
#### Description:
Defines a types to be used in the API XML files. 
#### Parent:
* &lt;types&gt;
#### Attributes:
* name: Name of a type to be defined. Example: "void", "uint32_t" etc.
* use: The type that the compiler will use for the named type. Example: "unsigned int" etc.
#### Optional children:
none

---
### &lt;set&gt;
#### Description:
Defines a setting that can be used by the python generators. 
#### Parent:
* &lt;settings&gt;
#### Attributes:
* name: Name for a setting.
* value: Value for a setting.
#### Optional children:
none

# API XML files:
This describes how the xml files for each API is constructed.

## Hierarchy and attributes:
```
<tos>
<aes>
<vdi>
	<include name="">
	<structs>
		<typedef typename="" type="">
		<struct name="" extern="">
			<member name="" type="">
		<union name="" extern="">
			<member name="" type="">
		<callback name="">
			<arg name="" type="">
			<return type="">
	<defines category="">
		<define name="" value="">
	<functions grpid="" category="">
		<function id="" subid="" name="" onlyheader="" threaded="">
			<arg name="" type="" src="" dst="" idx="" longs="" words="" value="" nullchk="" estimate="">
				<sequence src="" dst="" idx="" longs="" words="">
			<return type="" src="" idx="" value="" code="" longs="">
			<reserve src="" dst="" longs="" words="" count="">
	<targets>
		<target name="">
			<renames>
				<rename name="" newname="">
			<overrides>
				<override name="">
			<structs> Same as <root><structs>
			<defines category="">
			<functions grpid="" category="">
```

## Function tag differences between roots:

### When root is &lt;tos&gt;:
```
	<function id="" name="">
		<arg name="" type="">
		<return type="">
```

### When root is &lt;aes&gt;:
```
	<function id="" name="">
		<arg name="" type="" src="" dst="" value="" nullchk="">
		<return type="" src="" value="">
		<reserve dst="" count="">
```

### When root is &lt;vdi&gt;:
```
	<function id="" name="">
		<arg name="" type="" src="" dst="" idx="" longs="" words="" nullchk="" estimate="">
			<sequence src="" dst="" idx="" longs="" words="">
		<return type="" src="" idx="" code="" longs="">
		<reserve src="" dst="" longs="" words="">
```

## Tag documentation:

---
### &lt;tos&gt;
#### Description:
Root.
#### Parent:
none

---
### &lt;aes&gt;
#### Description:
Root.
#### Parent:
none

---
### &lt;vdi&gt;
#### Description:
Root.
#### Parent:
none
#### Attributes:
none

---
### &lt;include&gt;
#### Description:
Adds "#include [name]" to generated header file.
#### Parent:
* &lt;tos&gt;
* &lt;aes&gt;
* &lt;vdi&gt;
#### Attributes:
* name: Name of include file. ex.: &lt;stdio.h&gt; or &quot;miffo.h&quot;
#### Optional children:
none

---
### &lt;structs&gt;
#### Description:
Container of &lt;struct&gt;, &lt;union&gt;, &lt;callback&gt;
#### Parent:
* &lt;tos&gt;
* &lt;aes&gt;
* &lt;vdi&gt;
* &lt;target&gt;
#### Attributes:
none
#### Optional children:
* &lt;struct&gt;
* &lt;union&gt;
* &lt;callback&gt;

---
### &lt;defines&gt;
#### Description:
Container of &lt;define&gt;
#### Parent:
* &lt;tos&gt;
* &lt;aes&gt;
* &lt;vdi&gt;
* &lt;target&gt;
#### Attributes:
* category: Name of category to group together with functions.
#### Optional children:
* &lt;define&gt;

---
### &lt;functions&gt;
#### Description:
Container of &lt;function&gt;  
#### Parent:
* &lt;tos&gt;
* &lt;aes&gt;
* &lt;vdi&gt;
* &lt;target&gt;
#### Attributes:
* category: Name of category to group together with defines.
* grpid: Value for group, primarily used for defining trap# for function call.
#### Optional children:
* &lt;function&gt;

---
### &lt;targets&gt;
#### Description:
Container of &lt;target&gt;
#### Parent:
* &lt;tos&gt;
* &lt;aes&gt;
* &lt;vdi&gt;
#### Attributes:
none
#### Optional children:
* &lt;target&gt;

---
### &lt;target&gt;
#### Description:
Describes build specific settings and alterations for a target.
#### Parent:
* &lt;targets&gt;
#### Attributes:
* name: Name of target. ex.: "int_is_32bit"
#### Optional children:
* &lt;renames&gt;
* &lt;overrides&gt;
* &lt;structs&gt;
* &lt;defines&gt;
* &lt;functions&gt;

---
### &lt;renames&gt;
#### Description:
Container of &lt;rename&gt;
#### Parent:
* &lt;target&gt;
#### Attributes:
none
#### Optional children:
* &lt;rename&gt;

---
### &lt;overrides&gt;
#### Description:
Container of &lt;override&gt;
#### Parent:
* &lt;target&gt;
#### Attributes:
none
#### Optional children:
* &lt;override&gt;

---
### &lt;typedef&gt;
#### Description:
Will define a typedef in beginning of header file.  
ex:  
`<typedef typename="fix31" type="int32_t" />`
Becomes:  
`"typedef int32_t fix31;"`
#### Parent:
* &lt;structs&gt;
#### Attributes:
* typename: Name of typedef type
* type: type to use
#### Optional children:
none

---
### &lt;struct&gt;
#### Description:
Will define a struct in header file.  
All structs will also ge a forward declared typedef in the beginning of header file.
#### Parent:
* &lt;structs&gt;
#### Attributes:
* name: Name of struct
* extern: name of extern to declare for the struct.
#### Optional children:
* &lt;member&gt;

---
### &lt;union&gt;
#### Description:
Will define a union in header file.  
All unions will also ge a forward declared typedef in the beginning of header file.
#### Parent:
* &lt;structs&gt;
#### Attributes:
* name: Name of union
* extern: name of extern to declare for the union.
#### Optional children:
* &lt;member&gt;

---
### &lt;callback&gt;
#### Description:
Will define a callback in header file, placed after the struct and union forward declarations.
#### Parent:
* &lt;structs&gt;
#### Attributes:
* name: Name of callback
#### Optional children:
* &lt;arg&gt;
* &lt;return&gt;

---
### &lt;define&gt;
#### Description:
Will make a #define in header file.
#### Parent:
* &lt;defines&gt;
#### Attributes:
* name: Name of define
* value: string to define
#### Optional children:
None

---
### &lt;function&gt;
#### Description:
Will define a function in header file.  
Will also create a c source code file for making the system call.
#### Parent:
* &lt;functions&gt;
#### Attributes:
* name: Name of function
* id: Function call id
* subid: Optional subfunction call id. Only used for a few VDI functions.
* onlyheader: If existing and not empty, then only header declaration will be generated, no code.
* threaded: If existing and not empty, then a thread safe version will also be created.
#### Optional children:
When root is &lt;tos&gt; or &lt;aes&gt; or &lt;vdi&gt;:  
* &lt;arg&gt;
* &lt;return&gt;

When root is &lt;aes&gt; or &lt;vdi&gt;:  
* &lt;reserve&gt;

---
### &lt;override&gt;
#### Description:
Will replace a function in header file.  
Will also replace the creation a c source code file for making the system call.  
Note that id and subid attributes cannot be used when replacing a function.
#### Parent:
* &lt;overrides&gt;
#### Attributes:
* name: Name of function to replace
#### Optional children:
When root is &lt;tos&gt; or &lt;aes&gt; or &lt;vdi&gt;:  
* &lt;arg&gt;
* &lt;return&gt;

When root is &lt;aes&gt; or &lt;vdi&gt;:  
* &lt;reserve&gt;

---
### &lt;rename&gt;
#### Description:
Renames a global type, struct, union, function or callback.
#### Parent:
* &lt;renames&gt;
#### Attributes:
* name: Name to replace
* newname: name to become
#### Optional children:
None

---
### &lt;member&gt;
#### Description:
Adds a member of a specific type to struct or union.
#### Parent:
* &lt;struct&gt;
* &lt;union&gt;
#### Attributes:
* name: Name of member
* type: Type for member
#### Optional children:
None

---
### &lt;arg&gt;
#### Description:
Adds an argument to function, override or callback.  
Only name and type attributes are used for defining function in header.  
When root is &lt;tos&gt;:  
Valid attributes: name, value and type.  
Arguments is pushed to the stack in the reverse order of listed arguments.  
Some functions pushes fixed values to stack that are not part of function arguments.  
In that case, the value attribute can be used.  
ex:  
```
<arg name="mupp" type="int16_t"/>
<arg value="0" type="int16_t"/>
<arg name="drutt" type="int16_t"/>
```
Example above will push "drutt", "0", "mupp" to stack in that order.  
  
When root is &lt;aes&gt;:  
Valid attributes: name, type, src, dst, value and nullchk.  
Attribute src and dst can be used at the same time, and in that case type must be a pointer.  
Attribute dst must be "intin" or "addrin". "addrin" must be pointer or callback.  
Attribute src must be "intout" or "addrout". "addrout" must be pointer.  
Note: idx is automatically calculated to the order of the arguments and src/dst usage.  
  
When root is &lt;vdi&gt;:  
Valid attributes: name, type, src, dst, idx, words, longs and estimate.  
If no idx attribute is set, then it is automatically set and increased depending on src/dst.  
If no words or longs is set, then default value is words="1"  
For ptsin, reserved memory is automatically set to even depending on idx.  
Attribute dst must be "contrl", "intin" or "ptsin".  
Attribute src must be "contrl", "intout" or "ptsout".  
If no src or dst is specified, then the argument is not stored, but can be used in "words" or "longs".  
Attributes words and longs can use arg names and/or formulas.  
ex:  
```
<arg name="count" type="int16_t"/>
<arg name="mupp" dst="intin" words="count" type="int16_t*"/>
```
ex:  
```
<arg name="xcount" dst="intin" idx="0" type="int16_t"/>
<arg name="ycount" dst="intin" idx="1" type="int16_t"/>
<arg name="mupp" dst="ptsin" longs="xcount*ycount*3" type="int32_t*"/>
```
Attribute words can be set to "strlen" if dst type is "int8_t*". There are never data added after strings in the same array. The length is stored locally in C code as "_str_len" and can be used in following args words or longs attributes.  
Attributes words and longs can be set to "all" if src, to copy all.  
If longs is 0 and dst, then the argument istelf is stored, useful for storing pointers.  
ex:  
```
<arg name="src" dst="contrl" idx="7" longs="0" type="MFDB*"/>
```
Example above stores the pointer "src" in words 7,8 in contrl.  
#### Parent:
* &lt;function&gt;
* &lt;override&gt;
* &lt;callback&gt;
#### Attributes:
When root is &lt;tos&gt; or &lt;aes&gt; or &lt;vdi&gt;:  
* name: Name of argument
* type: Type for argument
  
When root is &lt;tos&gt;:  
* value: Insert specific value. (cannot be combined with name)
  
When root is &lt;aes&gt; or &lt;vdi&gt;:  
* src: Array name for source (only valid if type is pointer)
* dst: Array name for destination.
* value: A value that will be set for the destination. Usually used for sub-id.
* nullchk: A value of one here will force a null check on a pointer before it is used.

When root is &lt;vdi&gt;:  
* idx: Word index for array start.
* words: Array to copy is words long.
* longs: Array to copy is long words long.
* estimate: When the words or longs attributes are unknown until runtime, estimate will be used for compile time reserve of memory.
#### Optional children:
When root is &lt;vdi&gt; and parent is not &lt;callback&gt;:    
* &lt;sequence&gt;

---
### &lt;sequence&gt;
#### Description:
Only usedfor &lt;vdi&gt;.  
Adds a sequence(s) of data to a named arg.  
Parent arg cannot have src, dst, idx, words, longs attributes.  
A pointer argument in a function may need to split the data between several src or dst arrays.  
This can be solved using the &lt;sequence&gt; tag.  
ex:  
```
<arg name="mupp" type="int16_t*">
	<sequence dst="intin" words="10"/>
	<sequence dst="ptsin" longs="5"/>
</arg>
```
Example above will store 10 words in intin, and then continue and store 5 long words in ptsin.  
So "mupp" should point to 10 words + 5 long words.  
#### Parent:
* &lt;arg&gt;
#### Attributes:
* src: Array name for source (only valid if type is pointer)
* dst: Array name for destination
* idx: Word index for array start.
* words: Array to copy is words long.
* longs: Array to copy is long words long.
#### Optional children:
None

---
### &lt;return&gt;
#### Description:
Adds a return type to function, override or callback.  
Only type attributes are used for defining function in header.  
If &lt;return&gt; is missing from &lt;function&gt; or &lt;override&gt;, then the default return type is "void".  
When root is &lt;tos&gt;:  
Only attribute type is used.  
Return value is taken from register D0.  
If attribute type "noreturn", the function is not expected to return.  
  
When root is &lt;aes&gt;:  
Return value is taken from intout[0] unless attribute src says otherwise.  
  
When root is &lt;vdi&gt;:  
If attribute code is used, then src and idx is discarded.  
#### Parent:
* &lt;function&gt;
* &lt;override&gt;
* &lt;callback&gt;
#### Attributes:
When root is &lt;tos&gt; or &lt;aes&gt; or &lt;vdi&gt;:
* type: Type for return
  
When root is &lt;vdi&gt; and parent tag is not &lt;callback&gt;:
* src: array name
* idx: position in array.
* code: C code to insert in return statement.
* longs: Set to 1 to return a 32bit type, or 0 to return a pointer and not the value the pointer pints at.

When root is &lt;aes&gt; and parent tag is not &lt;callback&gt;:
* src: array name
* value: constant return value
#### Optional children:
None

---
### &lt;reserve&gt;
#### Description:
Only used when root is &lt;aes&gt; or &lt;vdi&gt;.  
Reserves memory in a specified array.  
The parts of the reserved memory that isn't set by arguments, is cleared to 0.  
This is for example used when the function args set some random positions in an array, and leave some unset.
#### Parent:
* &lt;function&gt;
* &lt;override&gt;
#### Attributes:

When root is &lt;aes&gt;:
* dst: Name of array. Must be intout.
* count: Length in words to reserve

When root is &lt;vdi&gt;:
* dst: Name of array
* src: Name of array. This is rarely used, and is used to cover undocumented use of arrays.
* words: Length in words to reserve
* longs: Length in long words to reserve
#### Optional children:
None

---
### Type attributes:
Valid types:  
* int8_t
* int16_t
* int32_t
* uint8_t
* uint16_t
* uint32_t
* [STRUCTNAME]
* [UNIONNAME]
* [CALLBACKNAME]
* void
Any type can be suffixed by one or multiple "*".  
In special cases, types can be prefixed by "*".  
Any type beginning with "c" (lower case), will be prefixed with "const".  
&lt;member&gt; types can be suffixed by "[num]" to define an array.  
&lt;member&gt; types can be suffixed by ":num" to define a bitfield.  
Types can also be defined in other xml and header files and included.  
Standard types like "int8_t" should be defined in "global.xml".  

	
