**Welcome to the xgen wiki!**

**Sample XML Source Code by This Language:**
```
<for>
  <subrange>
    <low>1</low>
    <high>10</high>
  </subrange>
  <body>
    <write>
      <device>_stdout</device>
      <list>
        <value>"Now is "</value>
        <value>$_</value>
      </list>
    </write>
  </body>
</for>
```

**Data in Database Tables:**
```
lid,seq,plid,eid,      peid,    content,gid,eid,peid,seq,idt,prefix,           sub,suffix,newline
100,200,  10,for,      method,  -,      10, 200,100, 1,  ,   for
101,220, 100,subrange, for,     -,      10, 300,200, 1,  ,   (
102,240, 101,low,      subrange,1,      10, 301,300, 1,  ,   byte i_01 = ,     Y,  ; ,
103,260, 101,high,     subrange,10,     10, 302,300, 2,  ,   i_01 <= ,         Y,  ; ,
104,280, 101,/subrange,subrange,-,      10, 303,300, 3,  ,   i_01++),          ,   ,      Y
105,300, 100,body,     for,     -,      10, 110,200, 2,  ,   {,                ,   ,      Y
106,320, 105,write,    body,    -,      10, 400,110, 1,
107,340, 106,device,   write,   _stdout,10, 500,400, 1,  +,  System.out.println
   ,   ,    ,          ,        ,       10, 500,400, -1, ,   import java.io.*;
108,360, 107,/device,  device,  -,      10, 501,500, 1,
109,380, 106,list,     write,   -,      10, 310,400, 2,  ,   (
110,400, 109,value,    list,    Now is, 10, 350,310, 1,  ,   ",                Y,  ",
111,420, 109,value,    list,    $_,     10, 350,310, 2,  ,    + ,              Y
112,440, 109,/list,    list,    -,      10, 311,310, 3,
113,460, 106,/write,   write,   -,      10, 401,400, 3,  ,   );,               ,   ,      Y
114,480, 105,/body,    body,    -,      10, 111,110, 2,  -,  },                ,   ,      Y
115,500, 100,/for,     for,     -,      10, 201,200, 3,
```
**Description:**

1. Column lid to content is in database table "logic". This is the format of logic after loading into the system. Column description:<br>
lid: logic id. Each loaded logic record has unique lid<br>
seq: sequence number. Reflect XML element sequence in source code<br>
plid: parent logic record id<br>
eid: element id of the XML language. Each element in teh language has unique eid<br>
peid: parent element id, describe which element the current element belongs to<br>
content: store programmer values, such as variables, constants, etc.<br>
Note that eid and peid data for "logic" table is for reading purpose, They are integer id in real table, just as in right part "rule" table.
2. Column gid to newline is in table "rules". The table contains the rules for generating source code in target language. Column description:<br>
gid: language id, assume 10 for Java<br>
eid, peid: same as above, but in integer form<br>
seq: rule sequence number. "-1": put the output to top of the code file.<br>
idt: indent for source code format control. "+": increase indent level by 1; "-": decrease indent level by 1<br>
prefix: target language keywords, separator, etc.<br>
sub: substitute flag. Control whether or not take the "content" value to output<br>
suffix: similar to "prefix"<br>
newline: whether or not change to new line.<br>
3. Rough Logic<br>
```
Initialize an empty node tree.
Get top element of a logic, add it as root node of the tree.
Call a recursive "makeTree" function by passing the root logic node into it.
Travel the tree （depth-first), for each node, output indent, prefix, substituted content
  value, suffix, and change line, if appropriate.
```
The recursive method "makeTree" logic:
```
Get all child records of current parameter node from "logic" table. Return if nothing is found.
For each child logic record:
  Left outer join the child logic record to "rule" table by using eid and peid.
  For each rule record of the logic record:
    make a node for current logic and rule record, add it into the tree as next child node of the parent node. 
    Call "makeTree" itself by passing current child node into it.
```
The generated Java code looks like:
```
for (byte i_01 = 1; i_01 <= 10; i_01++)
{
  System.out.println("Now is " + i_01);
}

```




