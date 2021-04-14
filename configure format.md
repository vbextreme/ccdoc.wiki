# configure format
technical specifications<br />

lvalue  format ([a-zA-Z_][a-zA-Z_0-9]*)<br />

rvalue  format ([*a-zA-Z_][a-zA-Z_0-9]*)<br />

long    format (number(base 8(01) | base 10(1234) | base 16(0xff)))<br />

double  format ([0-9].[0-9])<br />

string  format ([^ \t\n] | ['"][^'"]['"])<br />

vector  format (\[ rvalue (, rvalue)* \])<br />

comment format (//.*)<br />

op      format (= | +=)<br />

lvalue op rvalue<br />


## Examples

### assign

##### number

```C
 
name  = 1234  //long base 10
name2 = 12.34 //double
name3 = 0xf   //long base 16
name4 = 0666  //long base 8

```


##### reference
copy name in bar<br />


```C
 bar = *name 

```


##### assign string

```C
 
str0 = /usr 
str1 = 'hello world'
str2 = 'abc "cde" efg'
str3 = "abc \"cde\" efg"

```


##### vector

```C

v   = [] //empty vector
vec = [ 1, 'a', b, *name ]

```


### add
required same type for add value<br />


```C

name += 123    //name(1234) + 123 = 1347
name += *name3 //name(1347) + name3(0xf) = 1363
str0 += /share //str0(/usr) + /share = /usr/share
v += [ 1 , 2]  //v(empty) = v[1,2]
v += [ 3, 4]   //v(1,2) + (3,4) = v(1,2,3,4)

```

