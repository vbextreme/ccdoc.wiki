# Comment Command
ccdoc add some special command to write in C comment, in this mode you can control output.<br />

only comment start with /*- is readed<br />



## file
when start write documentation you need to create a file, each file.c, file.h, file.* can contains more file command with different filename.<br />

if you not write file command, other command are associated to last file selected.<br />

command file need an argument, _file name_, in quote, separated or no with space.<br />

text after filename is a file description.<br />

examples:

```C

/*-file 'Test' description
* descript ....
*/

```



## sel
if you want change current file associations you can use sel, for examples, you can create file on .h and other comment in other file.<br />

examples:<br />

_file.h_

```C

/*-file 'test' simple test */

```

_file.c_

```C
 
/*-sel 'test' */ 

```



## visual
each file need a visual, where display a page.<br />

visual accept 3 type:<br />

**index** the begin page, this file is used for create README and  used as prefix name of other man page<br />

**side**  this page is display in sidebar on WIKI or HTML<br />

**top**   this page is display in topbar on HTML and sidebar on WIKI<br />

examples:<br />


```C

/*-file 'test' simple test*/
/*-visual index*/

```



## alias
create alias name for each reference, accept two arguments.<br />

_name of reference_, _name of alias_<br />
 
examples:<br />


```C

/*-file 'test' simple test*/
/*-visual index*/
/*-alias 'test' 'simple test'*/

```

now you can refer to test file with 'simple test'


## str
create a string, if you need to rewrite many time a string you can use this<br />

examples:<br />


```C

/*-file 'test' simple test*/
/*-visual index*/
/*-str 'hw' 'Hello, world!'*/

```



## Auto Doc
the auto doc command is /*- without other command, in this mode ccdoc reading descript and parse C code for generate documentation.<br />

this mode is usefull when write documentation for macro, structure, function, etc.<br />

examples:<br />


```C

/*- simple void function*/
void foo(void);

```



## Descript Command
In addition on the basic command ccdoc export description command, description command is special command for writing best description.<br />

all descript command start with @, only new line you can write with \n.


### Command Arguments
if you writing cli command probably you want generate usage documentation, is very simple with _command arguments_
the format begin with @| and next usage can add with |<br />

@| _short_ _long_ _required_ _descript_<br />

| _short_ _long_ _required_ _descript_<br />

**short** is char for short format option<br />

**long** is long format option<br />

**required** 1,0 display yes/no on required arguments<br />

**descript** a description of command.<br />

examples:

```C

/*-file 'test'
* simple software
* @| h 'help' 0 'display this'
* | f 'file' 1 'select filename'
*/

```



### Return
@<


### Argument
@>N


### Reference
@*


### Title
@^


### Code
@{ @}


### Link
@?


### Text Attribute
@b @i @s


### Escape
@C @c \
