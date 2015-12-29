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
lid,seq,plid,eid,      peid,    content,Note,       gid,eid,      peid,     seq,indent,prefix,      sub,suffix,newline
100,200,  10,for,      method,  -,      # for,      10, for,      method,   1,  ,      for
101,220, 100,subrange, for,     -,      # subrange, 10, subrange, for,      1,  ,      (
102,240, 101,low,      subrange,1,      # low,      10, low,      subrange, 1,  ,      byte i_01 = ,Y,  ; ,
103,260, 101,high,     subrange,10,     # high,     10, high,     subrange, 2,  ,      i_01 <= ,    Y,  ; ,
104,280, 101,/subrange,subrange,-,      # /subrange,10, /subrange,subrange, 3,  ,      i_01++),     ,   ,     Y
105,300, 100,body,     for,     -,      # body,     10, body,     for,      2,  ,      {,           ,   ,     Y
106,320, 105,write,    body,    -,      # write,    10, write,    body,     1,
107,340, 106,device,   write,   _stdout,# device,   10, device,   write,    1,  +,     System.out.println
   ,   ,    ,          ,        ,       ,          ,10, device,   write,    -1, ,      import jiva.io.*
108,360, 107,/device,  device,  -,      # /device,  10, /device,  device,   1,
109,380, 106,list,     write,   -,      # list,     10, list,     write,    2,  ,      (
110,400, 109,value,    list,    Now is, # value,    10, value,    list,     1,  ,      ",           Y,  ",
111,420, 109,value,    list,    $_,     # value,    10, value,    list,     2,  ,       + ,         Y
112,440, 109,/list,    list,    -,      # /list,    10, /list,    list,     3,
113,460, 106,/write,   write,   -,      # /write,   10, /write,   write,    3,  ,      );,          ,   ,     Y
114,480, 105,/body,    body,    -,      # /body,    10, /body,    body,     2,  -,     }
115,500, 100,/for,     for,     -,      # /for,     10, /for,     for,      3,
```

**Description:**

1. Column lid to Note is in database table "logic". This is the format of logic after loading into the system.

2. Column gid to newline is in table "rules". The table contains the rules for generating source code in target language.

