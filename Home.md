# Welcome to Smenu wiki!

Smenu is just another way to access to Oracle data dictionary.

## Install Smenu:
Smenu can be install using :

=git clone  https://github.com/bpolarsk/smenu.git=

This will create a directory smenu


## How it works:

Activate smenu, after Smenu installation or connection, you need to source the environment file:

<TABLE><TR><TD>
cd ~/smenu<br>
. ./ad
</TD></TR>
</TABLE>

** Use Smenu
Smenu is a collection of shortcuts. Each one target a specific domain and has its help page. For instance 'tbl' is the shortcut for everything related to Oracle tables.

<table ><tr><td>
<PRE style="color: red">tbl -h     Will display its help with all the possibilities. <br>

To see all shortcuts in Smenu, type 'sp': <br>

/home/oracle/smenu/data> sp <br>

            |-------------------------------------------------------- | 
            |    SMENU SHORTCUTS SUMMARY (vsl <shct> for more info)   | 
            |-------------------------------------------------------- |
 Administrative and miscellanous     : wpe  sel  vdef  vpas  ti  sp  wp  vsh  sm  aud  lsbk  dbrep  adm  admu  
 Database, jobs                      : up  rac  sts  vsp  dblk  jb  shed  
 SGA                                 : soc  buf  lc  par  pard  sga  lom  
 Stats, Logminer, statspack, trace   : sstv  sx  aw  xpl  gc  lgm  tkp  
 Tablespaces, datafiles, transport.  : mgm  frg  lstd  asm  ttbl  
 Tables, index and objects sources   : dsk  src  dep  cpl  idx  tbl  obj  seg  mod  sta  
 Sessions                            : cpt  mts  ks  ksd  sa  sl  lsqr  dpf  
 Users and grants                    : drm  rol  usr  prf  
 SQL and Undo                        : sq  sqn  slo  st  spx  tx  rlbs  
 Latch and enqueue                   : lck  lat  
 Redo, Dataguard, Streams, Mview     : rdl  apl  dg  parg  pars  app  cap  rul  aq  prop  mw  rep  
 Waits, events and stats             : sys  ses  sls  sle  wss  srv  owi  spl  met 
</PRE>
</td></tr></table>
Smenu requires an access to Oracle client.  The implementation of Smenu at Worldline has been customize for DAS account. 

Smenu works from the Unix command line. It is an exterior tool to the DB but connect. By essence Smenu is non-destructive. 

It launch only SQL, no DML or DDL. Some commands like 'sta' requires the addition of '-x' to implement an gather stats. Without the '-x' Smenu display the command but does not execute it.

So Smenu connect into the DB to execute the command and display the result. You cannot damage the DB.
