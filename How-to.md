# which shortcuts are available 👍 
<PRE>
[:DBPROD]/> sp

            |-------------------------------------------------------- |
            |    SMENU SHORTCUTS SUMMARY (vsl <shct> for more info)   |
            |-------------------------------------------------------- |

Administrative and miscellanous     : wpe  sel  vdef  vpas  ti  sp  wp  vsh  sm  aud  lsbk  lsrv  dbrep  adm  admu  
Database, jobs                      : up  rac  sts  vsp  dblk  jb  shed  
SGA                                 : soc  buf  lc  par  pard  sga  lom  
Stats, Logminer, statspack, trace   : sstv  sx  aw  xpl  gc  lgm  tkp  
Tablespaces, datafiles, transport.  : mgm  frg  lstd  asm  ttbl  
Tables, index and objects sources   : dsk  src  dep  cpl  idx  tbl  obj  seg  mod  sta  
Sessions                            : cpt  mts  ks  ksd  sa  sl  lsqr  dpf  
Users and grants                    : drm  rol  usr  prf  
SQL and Undo                        : sq  sqn  slo  st  spx  tx  rlbs  
Latch and enqueue                   : lck  lat  
Redo, Dataguard, Streams, Mview     : rdl  apl  dg  parg  pars  app  cap  rul  aq  prop  mw  rep  
Waits, events and stats             : sys  ses  sls  sle  wss  srv  owi  spl  met  
How Smenu shortcut works
</PRE>
In order to use the shortcuts, you need to source smenu. You do this with ". ~/smennu/ad" or "source ./smenu/ad".
A Shortcut is an alias to a shell script. The shortcut and its parameter will determine the query to run. The script fetch the password and 
from a grep in the file $SBIN/scripts/.passwd. Smenu, perform a grep on the current oracle SID with the user defined in the default 
variable $S_USER. This variable may be changed in $SBIN/data/smenu_default_user.txt This file is in 600, thus only readable by the owner. 

Every shortcuts has its own help that you can see with '-h' ie : tbl -h
'sx' has 2 helps : sx -h & sx -h1


# How does the tnsnames works with smenu.
Smenu may maintains its own tnsnames.ora located in $SBIN/data. There is one for rac (target database) and one for instances. There is 2 shells scripts that regenerates them any time against OEMPRD1:

rac_tns_from_grid.ksh
instance_tns_from_grid.ksh
Run them when you have new DB or when you have moved a DB from server.

Servers that exists and are not in the Cloud control, are added in 'tnsnames.add'. This file is appended at the end of the active tnsnames.ora with an  ifile clause :

.
.
ifile=/home/oracle/smenu/data/tnsnames.add
You can switch from 2 tnsnames.ora : user 'torac' to have  a light version if you want data from back but 'toinst' is mandatory as soon as you are looking to SGA or tuning.



# How to change terminal color using smenu
This is useful small utility when you have many screens. use 'cb' to change background color and 'cf' to change font color:  use cf -l or cb -l to display the colors. Note than 'cb' and 'cf' are the same script source, being a hard link.



pick 1 for red  and change the color of the font using cf :

if you know the color code, by the time you will, you can directly type the number. ie : 

'cb 52' for brown background and 'cf 190' for yellow font
cb 124 for a red less aggressive than cb 1
cb 17 for a dark blue really dark while cb 16 is nearly black
cb 28 for green, cb 22 is a bit darker but I could not find a real dark green
Explore the colors using small range : ie)  for i in $(seq 20 29); do echo $i; cb $i; ls -l cb cf ; done "


The source script is here. You can just cut  & paste in a location of $PATH under the name 'cb', do a hard link cf 'ln cb cf' then  'chmod 755 cb cf'. 



.

# How to restrict selection with 'oa'
The list of DB choice is still too big and it takes time to find the one you want to select. Thus just add a partial string to retain only the DB that contains this string, case insensitive : 
<PRE>
[:]/home/oracle/smenu> oa wp
 

 Instances :
  
1) DWPRD1
2) IWPRD1
3) USERCAT1
4) USERINT1
5) USERPRD1
 Select SID ==> 
</PRE>
# How to view the metadata of MANAGE_PARTITION
Partitioning info is maintains at schema level. you can use 'sts -awlb' but you need the schema name.

First, get the name of all  schema with a partition name using a tbl -t without schema owner. smenu will list all the options:
<PRE>
[:USERCAT1]> tbl -t MANAGE_PARTS
</PRE>

There are many tables for MANAGE_PARTS:
<PRE>
OWNER                          TABLE_NAME                     'TABL
------------------------------ ------------------------------ -----
WLP_DEPLOY_MANAGER             MANAGE_PARTS                   table
USERIMP_TMP                     MANAGE_PARTS                   table
USER_DUMP                       MANAGE_PARTS                   table
USERCAT_M                       MANAGE_PARTS                   table
</PRE>
Next you can get the meta for one of them : 
<PRE>
[:USERCAT1]> sts -awlb -u USERCAT_M

                          par to            Est data Est idx                                                partition       clu part       exp key    ref val
TABLE_NAME                create interval    size(m) size(m) child table          EXPORT_DIR                   type         db  prefix      value     precreation                         idx tbs
------------------------- ------ ---------- -------- ------- -------------------- -------------------- -------------------- --- ---------- ---------- ----------------------------------- --------------------
TXN                       6      1               172     326                                           ADD                      TabName               sys_extract_utc(systimestamp)       MANAGE_PARTITIONS
PCI_TXN                   6      1               172     326                                           ADD                      TabName               sys_extract_utc(systimestamp)       MANAGE_PARTITIONS
TXN_KEEP                  2      7               172     326                                           ADD                      TabName               sys_extract_utc(systimestamp)       MANAGE_PARTITIONS
MSG_INSTANCE              6      1               332     339 MSG_INSTANCE_PARA                         ADD                  NO  TabName               sys_extract_utc(systimestamp)       MANAGE_PARTITIONS
SYNC_JOB                  3      1              1130                                                   ADD                      TabName               sys_extract_utc(systimestamp)       MANAGE_PARTITIONS
CRITICAL_AREA_LOCK        256    0                                                                     HASH-IOT-PCTFREE50   NO  TabName               sys_extract_utc(systimestamp)       MANAGE_PARTITIONS
CRITICAL_AREA_LOCK2       256    0                                                                     HASH-IOT-PCTFREE50   NO  TabName               sys_extract_utc(systimestamp)       MANAGE_PARTITIONS
POOL_HIST_ITEM            6      1                 3       3                                           ADD                      TabName               sys_extract_utc(systimestamp)       MANAGE_PARTITIONS
FOREIGN_TXP               5      1                 3       3                                           ADD                      TabName               sys_extract_uc(systimestamp)        MANAGE_PARTITIONS
</PRE>
Part to create is the number of partitions to create in advance while the interval is the number of day for each partition.

# How to change AWR retention period
We want to change the AWR retention and duration. 'aw 'shortcut will give the current retention and perform the change   :
<PRE>
[:USERPRD1]> aw -lret

MACHINE  - ORACLE_SID : USERPRD1                                                           

Date              -  Friday    22nd July      2022  11:09:13
Username          -  EUS_USER_MAIN


Snapshot Interval  Retention   Retention
    (minutes)     (in minutes) (in days)
----------------- ------------ ----------
               60        11520          8
</PRE>
Change this to 30 days and  10 minutes per snapshot:

30*24*60 = 43200  <← number of minutes for 30 days
<PRE>
[:USERPRD1> aw -set 43200 10 -x

--> exec DBMS_WORKLOAD_REPOSITORY.MODIFY_SNAPSHOT_SETTINGS(43200,10) ;
</PRE>
and now :
<PRE>
[:USERPRD1]/home/oracle> aw -lret

MACHINE  - ORACLE_SID : PBPRD1                                                          

Date              -  Friday    22nd July      2022  12:20:56
Username          -  EUS_USER_MAIN


Snapshot Interval  Retention   Retention
    (minutes)     (in minutes) (in days)
----------------- ------------ ----------
               10        43200         30
</PRE>
#How to list Oracle directories for impdp & expdp
Use Obj -dir' to list the oracle directory used by impdp & expdb:
<PRE>
[ hostdev01: DEVPOC1E11]> obj -dir

MACHINE  hostdev01  - ORACLE_SID :  DEVPOC1E11 Page:   1
Date              -  Thursday  20th October   2022  09:41:57
Username          -  BPOLARSKI     List extents occupancy for an object

OWNER                DIRECTORY_NAME                 DIRECTORY_PATH
-------------------- ------------------------------ ----------------------------------------------------------------------
SYS                  SCHEDULER$_LOG_DIR             /oraapp01/app/oracle/product/RDBMS/19/scheduler/log
SYS                  GGS_WLP_TOOLS                  /oragg02/wlp_tools
SYS                  GGS_LOG                        /oragg02/dirlog
SYS                  GGS_DAT                        /oragg02/dirdat
SYS                  GGS_INC                        /oragg02/dirinc
SYS                  GGS_RPT                        /oragg02/dirrpt
SYS                  GGS_DMP                        /oragg02/dirdmp
SYS                  GGS_SQL                        /oragg02/dirsql
SYS                  GGS_OBY                        /oragg02/diroby
SYS                  GGS_PRM                        /oragg02/dirprm
SYS                  GGS_HOME_DIR                   /oraapp01/app/oggpoc
SYS                  XMLDIR                         /oraapp01/app/oracle/product/RDBMS/19/rdbms/xml
SYS                  XSDDIR                         /oraapp01/app/oracle/product/RDBMS/19/rdbms/xml/schema
SYS                  OPATCH_INST_DIR                /oraapp01/app/oracle/product/RDBMS/19/OPatch
SYS                  ORACLE_OCM_CONFIG_DIR2         /oraapp01/app/oracle/product/RDBMS/19/ccr/state
SYS                  ORACLE_BASE                    /oraadm01/app/oracle
SYS                  ORACLE_HOME                    /oraapp01/app/oracle/product/RDBMS/19
SYS                  ORACLE_OCM_CONFIG_DIR          /oraapp01/app/oracle/product/RDBMS/19/ccr/state
SYS                  DATA_PUMP_DIR                  /oraapp01/app/oracle/product/RDBMS/19/rdbms/log/
SYS                  DBMS_OPTIM_LOGDIR              /oraapp01/app/oracle/product/RDBMS/19/cfgtoollogs
SYS                  DBMS_OPTIM_ADMINDIR            /oraapp01/app/oracle/product/RDBMS/19/rdbms/admin
SYS                  OPATCH_SCRIPT_DIR              /oraapp01/app/oracle/product/RDBMS/19/QOpatch
SYS                  OPATCH_LOG_DIR                 /oraapp01/app/oracle/product/RDBMS/19/rdbms/log
SYS                  JAVA$JOX$CUJS$DIRECTORY$       /oraapp01/app/oracle/product/RDBMS/19/javavm/admin/
</PRE>
# How to view the backups of database:
PRIMARY : if the backup is taken On primary, just use 'lsbk' which is a command over v$backup family :
<PRE>
[: DEVDB1]/home/oracle/smenu/data> lsbk -jbb
MACHINE devbo0032db.sys -  ORACLE_SID:  DEVDB1

Date                    -  Monday    11th July      2022  13:47:36
Username                -  DBA_USER  (help: lsbk -h) Last 10 datafiles and archive backup

         Sess     Sess
TYPE      Key    Recid INPUT_TYPE       IN_SIZE   OUT_SIZE START_AT                 END_AT                      Minutes STATUS
---- -------- -------- ------------- ---------- ---------- ------------------------ ------------------------ ---------- -------------------------
Val     43780    43780 DB FULL           371926     304518 10-JUL-22 17:00          10-JUL-22 17:13                  13 COMPLETED
---
arc     43794    43794 ARCHIVELOG          5292       5297 11-JUL-22 10:02          11-JUL-22 10:07                   6 COMPLETED
arc     43791    43791 ARCHIVELOG          6191       6195 11-JUL-22 06:00          11-JUL-22 06:05                   5 COMPLETED
arc     43788    43788 ARCHIVELOG          3258       3261 11-JUL-22 02:00          11-JUL-22 02:07                   7 COMPLETED
arc     43785    43785 ARCHIVELOG          2143       2145 10-JUL-22 22:00          10-JUL-22 22:05                   5 COMPLETED
.
.
</PRE>

# How to display all dataguard related parameters

 'parg' to display all dataguard related parameters.

<PRE>

[:DB1PRD2]> parg

Date              -  Monday    11th July      2022  14:11:45
Username          -  DBA_USERReport     -  Standby parameters
                                                                                                          Is Sys
Parameter                    Value                                                                       Modifiable
---------------------------- --------------------------------------------------------------------------- ----------
compatible                   19.0.0                                                                      FALSE
connection_brokers           ((TYPE=DEDICATED)(BROKERS=1)), ((TYPE=EMON)(BROKERS=1))                     IMMEDIATE
db_file_name_convert         DB1PRD6DA, DB1PRD6BR                                                        FALSE
.
.
instance_name                DB1PRD6BR2                                                                  FALSE
local_listener                (ADDRESS=(PROTOCOL=TCP)(HOST=10.82.252.58)(PORT=1531))                     IMMEDIATE
lock_name_space                                                                                          FALSE
log_archive_config           dg_config=(DB1PRD6BR,DB1PRD6DA)                                             IMMEDIATE
log_archive_dest_1           LOCATION=USE_DB_RECOVERY_FILE_DEST                                          IMMEDIATE
.
.
</PRE>
 
# How to view object count in the DB:
Use short cut 'cpt':
<PRE>
[:OEMPRD1]/home/oracle/smenu/data> cpt
MACHINE      - ORACLE_SID : OEMPRD1                                                                 Page:   1
Date                    -  Monday    11th July      2022  14:57:25
Username                -  DBA_USER           Schema Objects


SCHEMA                    CLSTR  TABLE  INDEX SEQNC TRIGR FUNCT  PROCD PACKG  VIEWS  SYNYM    OTHER
------------------------ ------ ------ ------ ----- ----- ----- ------ ----- ------ ------ --------
SYS                          10   1247   1423   138     7   113    143   693   5711     13    13048
SYSTEM                             179    260    22     2     5      1     1     15      8      153
APPQOSSYS                            4                                                   1        0
AUDSYS                               1      4                                                    19
CMDB_TO_OEM_M                        1                                                            0
DBA_MAIN                             7                               1            1               0
DBSNMP                              20     10     2                  1     4      7      1       12
DBA_USER                       1                                                            3
GSMADMIN_INTERNAL                   21     21     4     4                  7      4              47
MGMT_VIEW                            1                                     2      3   1604        2
ORACHKCM                             3      3                                                    76
ORACLE_OCM                                                                 3                      3
OUTLN                                3      5                        1                            1
SYSMAN                            3560   5533   452   200    29      6   822   5647    111    29192
SYSMAN122130_OPSS                  174    521     4                                               1
SYSMAN_BIPLATFORM                  302    960    22    15     2     35     1      2             175
SYSMAN_MDS                          15     39    10                        3                      8
SYSMAN_OPSS                        168    502     6                               3               1
SYSMAN_RO                                                                  4          5750        4
SYSMAN_STB                           2      6                                                     3
SYSMAN_TYPES                                                               6                    163
WMSYS                               42     69     6    45            1    23    142              61
XDB                                 52    365     5     8     6      3    45      7             475
XXAUDIT_MAIN                        10     19     2           2      1     2                     10

24 rows selected.
</PRE>
Use  'cpt -a' to  include users with no physical objects

# How to view transaction & undo time:
Use shortcut 'tx' : 
<PRE>
[:DBPROD]/home/oracle/smenu> tx    

Date              -  Monday    11th July      2022  15:01:40
Username          -  EUS_USER_MAINReport            -  Show transaction info

                                         Running        Session                                     Transact                                                    Undo    Undo
SEGMENT_NAME           Start time       time (s)    SID Status   XID              tx_id             Status       LOG_IO     PHY_IO     CR_GET  CR_CHANGE     Records  size (k)  MACHINE
---------------------- -------------- ---------- ------ -------- ---------------- ---------------- -------- ---------- ---------- ---------- ---------- ----------- ---------- ----------- 
_SYSSMU38_1615004796$  07-11 15:01:40          0     89 ACTIVE   26007900D20B4900 38.121.4787154     ACTIVE          234          0       5484          0          53         64 bpbod0003ap
_SYSSMU95_3059803660$  07-11 13:41:47      10896   1444 ACTIVE   5F006A00AA610300 95.106.221610      ACTIVE     95390988     516843   13875436          0    16916208    2428992 bpibo0003ap
_SYSSMU83_1375058846$  07-11 14:59:53       2113    332 ACTIVE   53006D00C4A00400 83.109.303300      ACTIVE         3753      22480     234900        878         502        128 spibo0003ap
</PRE>
If you have performed a CTRL-C in a big DML, you monitor the projected time by sampling 10s 'undo size(k)'. Use this :
<PRE>
tx;sleep 10;tx 
</PRE>
Now you get 2 values for 'undo size(k)', enough to calculate the undo time

# How do I see ASM free space for my DB
Use asm shortcut for everything related to asm:
<PRE>
[:DB2RD11]> asm -f

Machine           -   - ORACLE_SID : DB2RD11
Date              -  Monday    11th July      2022  16:30:08
Username          -  DBA_USER                 ASM - ASM disk stats


GROUP_NUMBER NAME                   TOTAL_MB    FREE_MB STATE       TYPE
------------ -------------------- ---------- ---------- ----------- ------
           4 DG_E01                  1024000     257251 MOUNTED     EXTERN
           7 DG_A02                 10485760    2596181 CONNECTED   EXTERN
           6 DG_MD01                   40960      25517 MOUNTED     EXTERN
           5 DG_V01                   512000     511892 MOUNTED     EXTERN
           1 GRID                      15360      14629 MOUNTED     NORMAL
           3 FRA1                    3096576     925594 CONNECTED   EXTERN
           2 DG_ACFS_GOLDENGATE      1048576     864139 MOUNTED     EXTERN
</PRE>
# How do I see an overview of the SGA & PGA:
Shortcut sga contains all about memory:
<PRE>
[:DB2RD11]> sga -s

MACHINE      - ORACLE_SID : DB2RD11              
Date              -  Monday    11th July      2022  16:36:03
Username          -  DBA_USERShow SGA free memory (in mb)

                                       Free
        Pool         Size(mb)   Free   Perc  CURRENT_SIZE   MIN_SIZE   MAX_SIZE
-------------------- -------- -------- ----- ------------ ---------- ----------
buffer_cache           21,440        0     0
shared pool             5,440      530    10         5440       5376       5440
streams pool            3,264    3,060    94         3264       3264       3264
java pool                 256      256   100          256        256        256
large pool                256      205    80          256        256        256
log_buffer                 59        0     0
fixed_sga                   5        0     0
</PRE>

Current PGA, max ever PGA :
<PRE>
[:DB2RD11]/> sga -p

MACHINE      - ORACLE_SID : DB2RD11 Page:   1
Date              -  Monday    11th July      2022  16:39:08
Username          -  DBA_USERReport pga stats (help : sga -h)

fixed pga memory = (aggregate PGA target parameter )-(aggregate PGA auto target)
aggregate PGA auto target : memory left over for sorts, hash joins, bitmap operations
total PGA in use: Amount of PGA currently in use
total PGA used for auto workareas: current amount of memory being used by tunable workareas (sorts/hashes)
over allocation count: number of times Oracle had to allocate more PGA memory than PGA_AGGREGATE_TARGET

NAME                                            Size(mb)
---------------------------------------- ---------------
aggregate PGA target parameter                   10240.0
aggregate PGA auto target                         7686.0
global memory bound                               1024.0
total PGA inuse                                   1734.8
total PGA allocated                               2518.3
maximum PGA allocated                             3932.0
total freeable PGA memory                          461.7
process count                                        0.0
max processes count                                  0.0
PGA memory freed back to OS                   59062580.4
total PGA used for auto workareas                   30.9
maximum PGA used for auto workareas               1269.2
total PGA used for manual workareas                  0.0
maximum PGA used for manual workareas                5.0
over allocation count                                0.0
bytes processed                               60580397.9
extra bytes read/written                          6724.0
cache hit percentage                                 0.0
recompute count (total)                              0.9

If either of the two PERC is > 100 then your PGA target is or was too small
PGA Currently  Defined (mb) PGA Currently Allocated (mb) Perc   PGA Max ever allocated (mb) Perc

--------------------------- ---------------------------- ------ --------------------------- ------
                    10240.0                       2518.3 24.6%                       3932.0 38.4%
</PRE>

# How do I see the daily redo activity
Use rdl -la 10 to see the last 10 days:
<PRE>
:WEPRD2DA1]> rdl -la 10

MACHINE      - ORACLE_SID : WEPRD2DA1                                   Page:   1Date              -  Monday    11th July      2022  16:21:10
Username          -  EUS_USER_MAIN
List              -  List Redo Logs switch count per hour (rdl -la <n> to see <n> last days

DAY            00   01   02   03   04   05   06   07   08   09   10   11   12   13   14   15   16   17   18   19   20   21   22   23    Total
------------ ---- ---- ---- ---- ---- ---- ---- ---- ---- ---- ---- ---- ---- ---- ---- ---- ---- ---- ---- ---- ---- ---- ---- ---- --------
2022/07/11      3    2    1    6    2    1    1    5    6    7   10   14   21   24   11   18    4    0    0    0    0    0    0    0      136
2022/07/10      6    6    2    4    2    1    2    4    6    6    8   15   10    4    5    6    6    4    4    6    3    8    2    4      124
2022/07/09      6    5    2    4    2    3    1    5    7   11   16   20   20   16   15   16   15   14   11   10    3    8    1    5      216
2022/07/08      3    7    1    4    4    3    1    5    6    9   14   16   19   23   11   23   15   16   20   12    6    8    1    4      231
2022/07/07      6    5    2    4    4    3    1    5    6    7   10   13   21   22    9   21   14   21   20   10    3    8    2    4      221
2022/07/06      3    3    1    4    3    2    1    5    7    7   10   13   23   14   10   16   13   14   24   10    7    8    1    6      205
2022/07/05      6    1    1    4    5    1    1    5    6    7    8   12   22   20    8   10   21   14   22   11    4    9    2    8      208
2022/07/04      6    1    1    2    4    3    1    5    4    7   12   12   20   20   11   11   23   15   21   11    3    9    2    6      210
2022/07/03      6    3    1    4    4   11    8    1    4    5    7    9    7    5    4    4    6    4    4    2    2   11    1    0      113
2022/07/02      6    2    2    4    4    3    1    4    7   11   13   19   17   13   12   15   13   12   10    9    3    9    2    4      195
2022/07/01      7    2    1    4    2    1    2    5    6    6    8   12   18   12    8   12   14   13   12   11   14    9   11    9      199
</PRE>

# How to display datafile properties and inner segments distribution:
use 'lstd' to display datafile properties: this is an interesting command that display the file id used in many others. also you get the current status between size & max size.
<PRE>
[:DSDVL1BR2]> lstd

MACHINE  - ORACLE_SID : DSDVL1BR2                           Page:   1
Date              -  Tuesday   12th July      2022  14:17:00
Username          -  DBA_USERList of all datafiles, size, autoextent, next, maxsize and tablespaces

                                                                          Size                  Auto    Max      Next
Datafile/redo/control                                                    (meg)     Type  id    Extend   Size    (meg) Tablespace
========================================================================================================================
+DG_DS1/dsdvl1br/redolog01.dbf                                               512.0 Redo             gr:1    current
+DG_DS1/dsdvl1br/redolog02.dbf                                               512.0 Redo             gr:2    inactive
+DG_DS1/dsdvl1br/stdby_redolog1_21.dbf                                      1000.0 stbyRedo         gr:21   unassigned
.
.
+DG_DS1/dsdvl1br/control01.ctl                                                 0.0 Control file
+DG_DS1/dsdvl1br/control02.ctl                                                 0.0 Control file
+DG_DS1/dsdvl1br/control03.ctl                                                 0.0 Control file
+DG_DS1/dsdvl1br/streams01.dbf                                               100.0 Dbf  id:43   y    5120.0   100 STREAMS
+DG_DS1/dsdvl1br/sysaux01.dbf                                               5580.0 Dbf  id:3    y   16000.0    10 SYSAUX
+DG_DS1/dsdvl1br/system01.dbf                                               4800.0 Dbf  id:1    y   16000.0    10 SYSTEM
+DG_DS1/dsdvl1br/ods_scenacc_data_01.dbf                                   11400.0 Dbf  id:28   y   20000.0   100 ODS_SCENACC_DATA
+DG_DS1/dsdvl1br/ods_scenacc_indx_01.dbf                                    5200.0 Dbf  id:29   y   20000.0   100 ODS_SCENACC_INDX
+DG_DS1/dsdvl1br/ods_scUSER_data_01.dbf                                   10100.0 Dbf  id:30   y   20000.0   100 ODS_SCUSER_DATA
+DG_DS1/dsdvl1br/ods_scUSER_indx_01.dbf                                     600.0 Dbf  id:31   y   20000.0   100 ODS_SCUSER_INDX
+DG_DS1/dsdvl1br/ods_sevoucher_data_01.dbf                                  9472.0 Dbf  id:32   y   20480.0   128 ODS_SEVOUCHER_DATA
+DG_DS1/dsdvl1br/ods_sevoucher_indx_01.dbf                                   128.0 Dbf  id:33   y   20480.0   128 ODS_SEVOUCHER_INDX
.
.
.
+DG_DS1/dsdvl1br/undotbs101.dbf                                            16000.0 Dbf  id:2    y   16000.0     5 UNDOTBS1
+DG_DS1/dsdvl1br/undotbs201.dbf                                            16000.0 Dbf  id:4    y   16000.0     5 UNDOTBS2
+DG_DS1/dsdvl1br/users01.dbf                                                8617.5 Dbf  id:45   y  131071.9     1 USERS
+DG_DS1/dsdvl1br/usersmig01.dbf                                             1375.1 Dbf  id:6    y   20000.1    63 USERS_MIG
+DG_DS1/dsdvl1br/webfocus_01.dbf                                             500.1 Dbf  id:60   y  100000.1   500 WEBFOCUS
+DG_DS1/dsdvl1br/wlpfo_01.dbf                                                500.0 Dbf  id:46   y   20000.0   500 WLPFO
+DG_DS1/dsdvl1br/temp01.dbf                                                32000.0 Tmp  id:1    y   32000.0    10 TEMP
</PRE>
Lstd has plenty goodies such this option to display shrinkable  datafile for a tablespace :
<PRE>
lstd -s -t ODS_SCUSER_DATA'
</PRE>
Found one datafile shrinkable and generates the statements
<PRE>
alter database datafile '+DG_DS1/dsdvl1br/ods_scUSER_data_01.dbf' resize 9621m;
</PRE>

If you need to recover space from datafiles, you can view the inner distribution of segments within the datafile. Let's explore this  ods_scUSER_data_01.dbf,

the data id of the datafile was given by lstd  and the value"id:30"" tells us that 30 is the datafile id: The command is 'lstd -gap <datafile id>:
<PRE>
[:DSDVL1BR2]> lstd -gap 30

                                                                             Ext                                                dist from
Name                                               Partition                  id    START_BLK    END_BLK     SIZE_M    Gap (m) bottom (m) SEGMENT_TYPEE
-------------------------------------------------- ------------------------ ------ ---------- ---------- ---------- ---------- ---------- -------------
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            198     303717     305765         64         64       9555 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            197     301669     303717         64          8       9491 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            196     303205     303461          8          8       9483 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            195     302949     303205          8          8       9475 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            194     302693     302949          8          8       9467 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            193     302437     302693          8          8       9459 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            192     302181     302437          8          8       9451 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            191     301925     302181          8          8       9443 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            190     301669     301925          8          8       9435 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            189     301413     301669          8          8       9427 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            188     301157     301413          8          8       9419 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            187     300901     301157          8          8       9411 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            186     300645     300901          8          8       9403 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            185     300389     300645          8          8       9395 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            184     300133     300389          8          8       9387 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            183     299877     300133          8          8       9379 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            182     299621     299877          8          8       9371 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            181     299365     299621          8          8       9363 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            180     299109     299365          8          8       9355 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            179     298853     299109          8          8       9347 INDEX
SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK                                            178     298597     298853          8          8       9339 INDEX

</PRE>
The column "dist. from bottom (m)" marks the position of the segment bottom relative to datafile bottom.

The gap(m) columns gives the space lost between two segments. We see here this datafile is very bad : for each segment of 8m, there is a segment of 8m empty

"lstd -sgap  30" will generate the statement to move objects. It will detect the type  : "alter table move" for tables, "rebuild online" for indexes., alter "table modify column" for lobs
<PRE>
alter index SCUSER_MAIN.CUSER_ACC_TXN_CNCY_PK rebuild online ;
</PRE>
# How to display tablespaces
Your can display the tablespace size with 'frg' : 
<PRE>
[:BSBUAT1]> frg

Machine bqslv0006 -  ORACLE_SID : BSBUAT1
Date              -  Tuesday   12th July      2022  14:41:40
Username          -  DBA_USERFREE - Free space summary by Tablespace

                            Free     Largest        Total       Available    %    % used
       Tablespace          Frags   Frag (Megs)     (Megs)        (Megs)     Used  Auto ext
------------------------- -------- ------------ ------------- ------------- ---- ---------
SYSAUX                       3,029        219.0       4,310.0         499.1   88        12
SYSTEM                           2          1.0         850.0           1.8  100         3
TEMP                             0          0.0         141.0         130.0   11         0
UNDOTBS1                         8        917.0         970.0         944.3    3         0
UNDOTBS2                        14        246.0         295.0         278.5    6         0
USERS                            1          3.6           5.0           3.6   28         0
                          --------              ------------- -------------
sum                          3,054                    6,571.0       1,857.3
</PRE>
Beside the usual stats, you get the "%used" is what has been allocated on existing datafile and "% used auto ext" which marks the available space if the datafile extends 100%, providing you have disk space.

Watch out over allocation ! "%used auto ext" show how much your datafiles can expand, but if there is not enough disk space, you will crash.

# How to find what is filling the tablespace
Sometime, a tablespace become full  (or is full) and you want to know who is taking all the place. user 'frg -os -t <tbs>
<PRE>
[:BSBUAT1]> frg -os -t SYSAUX

MACHINE      - ORACLE_SID : BSBUAT1          Page:   1
Date              -  Tuesday   12th July      2022  14:42:47
Username          -  EUS_USER_MAIN
List object size into tablespace SYSAUX (limited to first 50 rows)

OWNER          SEGMENT_NAME                                            SEGMENT_TYPE        Size(mb)
-------------- ------------------------------------------------------- ------------------ ---------
SYS            SYS_LOB0000008311C00038$$                               LOBSEGMENT             607.2
               SYS_LOB0000008303C00004$$                               LOBSEGMENT             526.1
               SYS_LOB0000007776C00040$$                               LOBSEGMENT             381.2
               SYS_LOB0000006420C00005$$                               LOBSEGMENT             240.2
               SYS_LOB0000008105C00008$$                               LOBSEGMENT             197.2
               I_WRI$_OPTSTAT_H_OBJ#_ICOL#_ST                          INDEX                  112.0
               SYS_LOB0000010987C00001$$                               LOBSEGMENT             105.2
MDSYS          SYS_LOB0000083719C00006$$                               LOBSEGMENT              72.2
SYS            WRI$_ADV_SQLT_PLANS                                     TABLE                   58.0
               WRH$_SYSMETRIC_HISTORY_INDEX                            INDEX                   57.0
               I_WRI$_OPTSTAT_H_ST                                     INDEX                   55.0
               WRH$_SYSMETRIC_HISTORY                                  TABLE                   51.0
               SCHEDULER$_EVENT_LOG                                    TABLE                   33.0
               SCHEDULER$_INSTANCE_PK                                  INDEX                   24.0
               WRI$_ADV_RATIONALE                                      TABLE                   24.0
               I_SCHEDULER_JOB_RUN_DETAILS                             INDEX                   22.0
               WRH$_SQL_PLAN                                           TABLE                   21.0
               WRI$_ADV_MESSAGE_GROUPS_PK                              INDEX                   19.0
APEX_040200    WWV_FLOW_PAGE_PLUGS                                     TABLE                   17.0
               SYS_LOB0000087387C00007$$                               LOBSEGMENT              15.2
SYS            WRH$_SQL_PLAN_PK                                        INDEX                   12.0
APEX_040200    WWV_FLOW_STEP_ITEMS                                     TABLE                   11.0
SYS            I_WRI$_OPTSTAT_HH_OBJ_ICOL_ST                           INDEX                   10.0
.
.

               WRH$_SYSSTAT_PK.WRH$_SYSSTA_1817685478_53979            INDEX PARTITION          5.0
               WRH$_EVENT_HISTOGRAM_PK.WRH$_EVENT__1817685478_54027    INDEX PARTITION          5.0
**************                                                                            ---------
sum                                                                                          2852.8

50 rows selected.
</PRE>
So here is the content of the sysaux. we see that the biggest segment is taken by a lob of table id 8311, column position 38 (see: dba_tab_columns.column_id)

Now we want to know who is this object id 8311, thus we use 'obj -n':
<PRE>
[:BSBUAT1]/> obj -n 8311

MACHINE      - ORACLE_SID : BSBUAT1 Page:   1

Date              -  Tuesday   12th July      2022  15:04:09
Username          -  DBA_USER    List extents occupancy for an object

                                                                                                                             Data
OWNER                OBJECT_NAME          OBJECT_TYPE      STATUS   LAST_DDL_TIME          SUBOBJECT_NAME                 object_id
-------------------- -------------------- ---------------- -------- ---------------------- ------------------------------ ----------
SYS                  WRH$_SQL_PLAN        TABLE            VALID    11-04-2016 08:49:28                                         83
</PRE>
For the DBA, the command 'frg -os -t <tbs>' is very usefull when a tablespace is full. You take out the list of segments and send them to business owner, requests shrink actions.

In practice, the delete rows and then dba shrink the table presumably with a 'alter table move' on itself.

# How to list running session in RAC
You can use 'sl' to list session.  'sl -a' wich gives the current running session on the target instance and 'sl -a -rac' will give it for the rac
<PRE>
[:USERPRD1DA1]/home/oracle> sl -rac -a
MACHINE  - ORACLE_SID : USERPRD1DA1 
Date              -  Saturday  30th July      2022  14:04:49
Username          -  DBA_USER List active sessions  : Use 'obj -n <nn>' to see name of 'obj id'

                                             Secs in   Run    Wait Secs in                                            Blk   Obj
 Inst    Sid USERNAME         SQL_ID          Active  secs    time  Wait   STATE               Event                  ses   Id     PROGRAM                             MACHINE
----- ------ ---------------- ------------- -------- ------- ----- ------- ------------------- ---------------------- ----- ------ ----------------------------------- ------------
    1      4 DBA_USER   5zkq1jmacd2rd        0            -1       0 WAITED SHORT TIME   PGA memory operation         -1     sqlplus@ (TNS V1-V3)     
    1   1249 SYS                             4678180             0       0 WAITING             OFS idle                     -1     oracle@sptps0001db.sys.meshcore.net sptps0001db.
    1   1364 DBA_USER   0v1va5fandk55        0       0    -1       0 WAITED SHORT TIME   PX Deq: Execution Msg        -1     oracle@sptps0001db.sys.meshcore.net 
    2    298 DBA_USER   0v1va5fandk55        0       0    -1       0 WAITED SHORT TIME   PX Deq: Execution Msg        -1     oracle@sptps0002db.sys.meshcore.net 
    2   1249 SYS                             4678180             0       0 WAITING             OFS idle                     -1     oracle@sptps0002db.sys.meshcore.net sptps0002db.
</PRE>
We can see here 3 session currently performing sql on first node, and 2 sessions running sql on node 2

# How to view which session is currently refreshing a Materialize view
Use 'mw -run' and you get who is currently running a refresh in the DB:

<PRE>

[:DBPRODBE1]/home/w125373> mw -run

MACHINE  - ORACLE_SID : DBPRODBE1 Page:   1
Date              -  Friday    19th August    2022  14:34:10
Username          -  DBA_USERList session running a refresh (help : mw -h)


Owner           MVIEW           USERNAME               SID
--------------- --------------- --------------- ----------
DB1GODS_M       MV_ITP_TRN      DB1GODS_M              320
</PRE>
# How to list materialized view log info
In this view we display the master table, associate Mlog and status of last refresh plus row purged after refresh was consumed. We can see than one refresh ended in error 604 which mean ... it is not 0 aka success. Good luck to find what 604 means. 
<PRE>
[:DB1PRD5BR1]/home/w125373> mw -mlog

MACHINE  - ORACLE_SID : DB1PRD5BR1 Page:   1
Date              -  Friday    19th August    2022  14:24:18
Username          -  DBA_USER List mlog (help : mw -h)

                                                                                                     Pur Pur                                      com sta
                                                                             Row     Obj Fil     New ged ged                             Purged   mit ged
MASTER                                        Mat. view log                  id  PK  id  col Seq val Asy Def     Last Purged     status    rows   Scn Log    Purged start       interval   LOG_TRIGGER
--------------------------------------------- ------------------------------ --- --- --- --- --- --- --- --- ------------------- ------ --------- --- --- --------------- ------------ ------------
DB1_CAS_PRD_M.AC_ACC                          MLOG$_AC_ACC                   YES YES NO  YES YES YES NO  NO  2022-08-16 12:39:06      0  21814130 NO  NO
DB1_CAS_PRD_M.AC_ACC_CPO                      MLOG$_AC_ACC_CPO               YES YES NO  YES YES YES NO  NO  2022-08-16 12:59:02      0  21601792 NO  NO
DB1_CAS_PRD_M.AC_ACC_HCY                      MLOG$_AC_ACC_HCY               YES YES NO  YES YES YES NO  NO  2022-08-16 13:00:28      0     97657 NO  NO
DB1_CAS_PRD_M.AC_ACC_STA                      MLOG$_AC_ACC_STA               YES YES NO  YES YES YES NO  NO  2022-07-31 06:42:30      0       142 NO  NO
DB1_CAS_PRD_M.AC_CRD_LMT_POS                  MLOG$_AC_CRD_LMT_POS           YES YES NO  YES YES YES NO  NO  2022-08-18 00:31:52    604         0 NO  NO
DB1_CAS_PRD_M.AC_CYC_ACC_CLS                  MLOG$_AC_CYC_ACC_CLS           YES YES NO  YES YES YES NO  NO  2022-08-16 13:51:43      0  19431821 NO  NO
DB1_CAS_PRD_M.AC_FEE_MDL                      MLOG$_AC_FEE_MDL               YES YES NO  YES YES YES NO  NO  2022-08-16 13:51:48      0         0 NO  NO
DB1_CAS_PRD_M.AC_ISS_CYC                      MLOG$_AC_ISS_CYC               YES YES NO  YES YES YES NO  NO  2022-08-16 13:51:49      0        12 NO  NO
DB1_CAS_PRD_M.AC_OPR                          MLOG$_AC_OPR                   YES YES NO  YES YES YES NO  NO  2022-08-16 18:18:40      0  20247100 NO  NO
DB1_CMS_PRD_M.CMS_ART_WRK                     MLOG$_CMS_ART_WRK              YES YES NO  YES YES YES NO  NO  2022-08-16 18:18:42      0         0 NO  NO
DB1_CMS_PRD_M.CMS_BLKG_RSN                    MLOG$_CMS_BLKG_RSN             YES YES NO  YES YES YES NO  NO  2022-08-16 18:18:42      0         0 NO  NO
DB1_CMS_PRD_M.CMS_CHIP_CNFG                   MLOG$_CMS_CHIP_CNFG            YES YES NO  YES YES YES NO  NO  2022-08-16 18:18:42      0         0 NO  NO
</PRE>
# How to list older and younger rows in Mlog
Use "mw -lr' to display the info. You get also the snap_idn which represent the latest serie of row consumed. 
<PRE>
[:DB1PRD5BR1]/home/w125373> mw -lr

MACHINE  - ORACLE_SID : DB1PRD5BR1 Page:   1
Date              -  Friday    19th August    2022  14:29:23
Username          -  EUS_USER_MAIN
List materialized view logs (by rowid) refresh time (help : mw -h)


Table Name                               LOGNAME                        YOUNGEST               SNAPID SNAPTIME  Oldest Rowid
---------------------------------------- ------------------------------ ------------------ ---------- --------- ------------------
DB1_CMS_PRD_M.PCC_COMMONCARD             MLOG$_PCC_COMMONCARD           16-08-22 18:30:53        3668 16-AUG-22 16-08-22 18:30:53
DB1_CMS_PRD_M.CMS_ORD                    MLOG$_CMS_ORD                  31-07-22 05:21:21        3695 31-JUL-22 31-07-22 05:21:21
DB1_CMS_PRD_M.CMS_CRT_CNT                MLOG$_CMS_CRT_CNT              16-08-22 18:18:43        3832 16-AUG-22 16-08-22 18:18:43
DB1_CMS_PRD_M.CMS_CRT_CNT_VER            MLOG$_CMS_CRT_CNT_VER          16-08-22 18:22:57        3705 16-AUG-22 16-08-22 18:22:57
DB1_CMS_PRD_M.CMS_INR_STA                MLOG$_CMS_INR_STA              16-08-22 18:29:26        3680 16-AUG-22 16-08-22 18:29:26
DB1_CMS_PRD_M.CMS_PRDCR_STA              MLOG$_CMS_PRDCR_STA            16-08-22 18:38:20        3681 16-AUG-22 16-08-22 18:38:20
DB1_CMS_PRD_M.CMS_PRDCR_STA_TYP          MLOG$_CMS_PRDCR_STA_TYP        16-08-22 18:38:45        3669 16-AUG-22 16-08-22 18:38:45
DB1_CMS_PRD_M.CMS_SYS_EVE                MLOG$_CMS_SYS_EVE              16-08-22 19:20:44        3702 16-AUG-22 16-08-22 19:20:44
DB1_CMS_PRD_M.CMS_RPLC_RSN               MLOG$_CMS_RPLC_RSN             16-08-22 18:38:46        3670 16-AUG-22 16-08-22 18:38:46
DB1_CMS_PRD_M.CMS_CRT_PRF                MLOG$_CMS_CRT_PRF              16-08-22 18:29:25        3716 16-AUG-22 16-08-22 18:29:25
DB1_CMS_PRD_M.CMS_CRT_PRF_VER            MLOG$_CMS_CRT_PRF_VER          16-08-22 18:29:26        3830 16-AUG-22 16-08-22 18:29:26
DB1_CMS_PRD_M.CMS_ART_WRK                MLOG$_CMS_ART_WRK              16-08-22 18:18:41        3667 16-AUG-22 16-08-22 18:18:41
DB1_CMS_PRD_M.CMS_BLKG_RSN               MLOG$_CMS_BLKG_RSN             16-08-22 18:18:42        3673 16-AUG-22 16-08-22 18:18:42
DB1_CUS_PRD_M.CUS_CUS                    MLOG$_CUS_CUS                  16-08-22 19:32:27        3849 16-AUG-22 16-08-22 19:32:27
DB1_CUS_PRD_M.ISS_CUS_PRSN_CUS           MLOG$_ISS_CUS_PRSN_CUS         16-08-22 19:41:00        3648 16-AUG-22 16-08-22 19:41:00
DB1_CUS_PRD_M.CUS_PRSN_CUS               MLOG$_CUS_PRSN_CUS             16-08-22 19:38:44        3647 16-AUG-22 16-08-22 19:38:44
DB1_CUS_PRD_M.CUS_ADR                    MLOG$_CUS_ADR                  16-08-22 19:22:54        3650 16-AUG-22 16-08-22 19:22:54
</PRE>
# How to set a session in trace
Use 'sstv <sess id>' to set the session in trace and 'sstv <sess id>n' to disable the trace. The default setting is 10046 level 12, the session SQL dump execution plan & IO with binds variables.

The procedure return the name & path of the tracefile generated on the host DB server.
<PRE>
[:USERCAT1DA1]> sstv 310 
doing : execute sys.dbms_system.set_ev(310,37812,10046,12,'')

PL/SQL procedure successfully completed.
</PRE>

tracefile:
<PRE>
/oraadm01/app/oracle/diag/rdbms/USERcat1da/USERCAT1DA1/trace/USERCAT1DA1_ora_2253437.trc
</PRE>

On server  dvb0001db  we get :
<PRE>
[oracle@dvb0001db ~]$ cat /oraadm01/app/oracle/diag/rdbms/USERcat1da/USERCAT1DA1/trace/USERCAT1DA1_ora_2253437.trc
Trace file /oraadm01/app/oracle/diag/rdbms/USERcat1da/USERCAT1DA1/trace/USERCAT1DA1_ora_2253437.trc
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.14.0.0.0
Build label:    RDBMS_19.14.0.0.0DBRU_LINUX.X64_211224.3
ORACLE_HOME:    /oraapp01/app/oracle/product/RDBMS/19
System name:    Linux
Node name:      dvb0001db.sys.meshcore.net
Release:        4.18.0-372.9.1.el8.x86_64
Version:        #1 SMP Fri Apr 15 22:12:19 EDT 2022
Machine:        x86_64
Instance name: USERCAT1DA1
Redo thread mounted by this instance: 1
Oracle process number: 195
Unix process pid: 2253437, image: oracle@sqtps0001db.sys.meshcore.net (TNS V1-V3)


*** 2022-08-26T11:25:12.432744+02:00
*** SESSION ID:(310.37812) 2022-08-26T11:25:12.432764+02:00
*** CLIENT ID:() 2022-08-26T11:25:12.432773+02:00
*** SERVICE NAME:(SYS$USERS) 2022-08-26T11:25:12.432779+02:00
*** MODULE NAME:(sqlplus@dvb0001db.sys.meshcore.net (TNS V1-V3)) 2022-08-26T11:25:12.432788+02:00
*** ACTION NAME:() 2022-08-26T11:25:12.432796+02:00
*** CLIENT DRIVER:(SQL*PLUS) 2022-08-26T11:25:12.432802+02:00
 
XCTEND rlbk=0, rd_only=1, tim=3184870956317    **<-- this is a commit**
CLOSE #140660160008136:c=10,e=9,dep=0,type=0,tim=3184870956879
CLOSE #140660159633168:c=6,e=6,dep=0,type=0,tim=3184870956907

.

.
[oracle@dvb0001db ~]$ 
</PRE>
To stop the trace:
<PRE>
[:USERCAT1DA1]/home/w125373> sstv 310n 

doing : execute sys.dbms_system.set_ev(310,37812,0,12,'')

PL/SQL procedure successfully completed.
</PRE>
Note : This will work only if the user has the grant execute on dbms_system (given by SYS) to DBA;

SQL> grant execute on sys.dbms_system to dba ;

Grant succeeded.

This grant was removed by default in 19c from DBA role. You have to add it.

# How to investigate too many open cursors :
Soc shortcuts is your friends

<PRE>
[:CBEPRD2BR1]/home/w125373> soc
 
    Report on miscelleanous elements in SGA
 
         soc -o <sid>                        # List open cursor for session <sid>
         soc -p                              # show cursor cache performance
         soc -a  -raw                        # List current active cursor
         soc -la [-u <usr>  [-ln <nn>]       # List last ctive cursor
         soc -sa -rn <nn>                    # list cursor not shared and the reason
         soc -srt                            # view sorting info
         soc -w                              # Show actual work area size plus tempseg when spilled on disk
         soc -ls                             # Show opened cursors distribution from orig machine
         soc -dml [-o <sid>]                 # List all DML cursors currently opened
         soc -cpt                            # count opened cursor per sessions, including inactive
         soc -curr -rn <nn>                  # count opened current cursor per sessions against 'open_cursor'
         soc -s <sid>                        # list open cursor for a gigen session and the sql text
         soc -prg <program>                  # list open cursor for session user <PROGRAM>%
 
 
    additional parameters:
 
             -raw       : add rawhex address
              -rn       : top <nn> cursors
              -ln <nn>  : text length of sql_text is nn. Default is 64
              -u  <usr> : restricts selection to <USR>
</PRE>
In order to investigate the cause, start to request a count per sessions :
<PRE>
[:CBEPRD2BR1]/home/w125373> soc -cpt

MACHINE      - ORACLE_SID : CBEPRD2BR1 rigthPage:   1

Date              -  Friday    23rd December  2022  11:50:47
Username          -  DBA_USERCount open cursor by sessions (help : soc -h)
                                                                                                                         Open
   SID USERNAME                       PROGRAM                                          MACHINE                         Cursors
------ ------------------------------ ------------------------------------------------ ------------------------------ ----------
  1271 DBSNMP                         JDBC Thin Client                                 devbo0033db.sys.meshcore.net          300
  1087 ACS_DAC_APS                    JDBC Thin Client                                 bpecc0001ap.unix.banksys.be           210
   591 ACS_DAC_APS                    JDBC Thin Client                                 bpecc0001ap.unix.banksys.be           186
  1086 ACS_DAC_APS                    JDBC Thin Client                                 bpecc0001ap.unix.banksys.be           186
   887 ACS_DAC_APS                    JDBC Thin Client                                 bpecc0001ap.unix.banksys.be           185
  1370 ACS_DAC_APS                    JDBC Thin Client                                 bpecc0001ap.unix.banksys.be           185
   972 ACS_DAC_APS                    JDBC Thin Client                                 bpecc0001ap.unix.banksys.be           177
   325 ACS_JAC_APS                    JDBC Thin Client                                 bpecc0001ap.unix.banksys.be           109
   983 ACS_JAC_APS                    JDBC Thin Client                                 bpecc0001ap.unix.banksys.be           108
   407 ACS_JAC_APS                    JDBC Thin Client                                 bpecc0001ap.unix.banksys.be           106
   780 ACS_CASPER_GW_APS              JDBC Thin Client                                 bpecc0001ap.unix.banksys.be           106
  1377 ACS_CAC_APS                    JDBC Thin Client                                 bpecc0001ap.unix.banksys.be           100
</PRE>
Next we look into session 1271 :

 <PRE>
[:CBEPRD2BR1]/home/w125373> soc -s 1271

MACHINE      - ORACLE_SID : CBEPRD2BR1 rigthPage:   1
Date              -  Friday    23rd December  2022  11:51:14
Username          -  DBA_USERsession open cursor (help : soc -h)

                                                                                      Number of
   SID SQL_ID        Sql Text                                                          cursors   CURSOR_TYPE               LAST_ACTIVE
------ ------------- ---------------------------------------------------------------- ---------- ------------------------- -------------------
  1271 a0qc12302fzfk begin dbms_application_info.set_module(:1  , :2  ); end;                300 SESSION CURSOR CACHED     2022-12-23 11:51:09
  1271 5zkq1jmacd2rd insert into sys.aud$( sessionid,entryid,statement,ntimestamp            300 OPEN-RECURSIVE            2022-11-15 22:01:04
  1271 89w8y2pgn25yd select ts# from ts$ where ts$.online$ != 3 and bitand(flags,            300 SESSION CURSOR CACHED     2022-11-12 20:35:35
  1271 89w8y2pgn25yd select ts# from ts$ where ts$.online$ != 3 and bitand(flags,            300 SESSION CURSOR CACHED     2022-11-12 20:05:35
  1271 5qdptu5gnkayq  SELECT m.tablespace_name, ROUND(m.used_percent, 2), ROUND((            300 OPEN                      2022-11-12 19:35:35
  1271 89w8y2pgn25yd select ts# from ts$ where ts$.online$ != 3 and bitand(flags,            300 SESSION CURSOR CACHED     2022-11-12 19:35:35
  1271 5qdptu5gnkayq  SELECT m.tablespace_name, ROUND(m.used_percent, 2), ROUND((            300 OPEN                      2022-11-12 19:05:35
  1271 89w8y2pgn25yd select ts# from ts$ where ts$.online$ != 3 and bitand(flags,            300 SESSION CURSOR CACHED     2022-11-12 19:05:35
  1271 5qdptu5gnkayq  SELECT m.tablespace_name, ROUND(m.used_percent, 2), ROUND((            300 OPEN                      2022-11-12 18:35:35
  1271 89w8y2pgn25yd select ts# from ts$ where ts$.online$ != 3 and bitand(flags,            300 SESSION CURSOR CACHED     2022-11-12 18:35:35
  1271 89w8y2pgn25yd select ts# from ts$ where ts$.online$ != 3 and bitand(flags,            300 SESSION CURSOR CACHED     2022-11-12 17:35:35
  1271 5qdptu5gnkayq  SELECT m.tablespace_name, ROUND(m.used_percent, 2), ROUND((            300 OPEN                      2022-11-12 17:35:35
  1271 5qdptu5gnkayq  SELECT m.tablespace_name, ROUND(m.used_percent, 2), ROUND((            300 OPEN                      2022-11-12 17:05:35
  1271 89w8y2pgn25yd select ts# from ts$ where ts$.online$ != 3 and bitand(flags,            300 SESSION CURSOR CACHED     2022-11-12 17:05:35
</PRE>
# How to unload data from table in CVS.
Use the tbl -unload with -csv. The default separator is '|'. The script generates this
<PRE>
[:DB1INT1BR1]> tbl -t ITP_QOC_ELEMENT -u COP_ITP_INT_M -unload -cvs 


set serveroutput on
set lines 32000 longchunksize 32000 head off pages 0
set verify off feed off trimspool on
declare
      ret    varchar2(32000);
      v_user varchar2(30);
function frlob( loc blob) return varchar2 is
      l_buffer    varchar2(32000);
      ret         varchar2(32000);
      l_amount    BINARY_INTEGER := 32767;
      l_pos       INTEGER := 1; 

            l_blob_len  INTEGER;

   begin
       l_blob_len := DBMS_LOB.getlength(loc);
       WHILE l_pos < l_blob_len LOOP
            DBMS_LOB.read(loc, l_amount, l_pos, l_buffer);
            l_pos:= l_pos + l_amount;
            ret:=ret||l_buffer;
       END LOOP;
       return ret;
   end ;
   begin
   for c in (select ITP_QOC_ELEMENT_ID,SCHEME,TRANSACTION_TYPE
                    ,TRANSACTION_CLASS,ELEMENT_NAME
                from COP_ITP_INT_M.ITP_QOC_ELEMENT )
    Loop
 dbms_output.put_line( '"'|| to_char(c.ITP_QOC_ELEMENT_ID)||'","'||c.SCHEME||'","'||c.TRANSACTION_TYPE
                    ||'","'||c.TRANSACTION_CLASS||'","'||c.ELEMENT_NAME||'"');
 end loop;
end;
/
</PRE>
Add a -x and you get the data :
<PRE>
"1","VIS","SALES","ONUS","OnUsSal"
"2","VIS","CASH","ONUS","OnUsAdv"
"3","VIS","CASH_WITHDRAWAL","ONUS","OnUsATM"
"4","VIS","SALES_CASHBACK","ONUS","txtOnUsCashback"
"5","VIS","CREDIT","ONUS","OnUsCFT"
"6","VIS","REFUND_PURCHASE","ONUS","OnUsCFT"
"7","VIS","FUND_TRANSFER","ONUS","OnUsCFT"
"11","VIS","SALES","NAT","NatSal"
"12","VIS","CASH","NAT","NatAdv"
"13","VIS","CASH_WITHDRAWAL","NAT","NatATM"
"14","VIS","SALES_CASHBACK","NAT","txtNatCashback"
"15","VIS","CREDIT","NAT","NatCFT"
"16","VIS","REFUND_PURCHASE","NAT","NatCFT"
"17","VIS","FUND_TRANSFER","NAT","NatCFT"
"21","VIS","SALES","EUR","IntraSal"
"22","VIS","CASH","EUR","IntraAdv"
"23","VIS","CASH_WITHDRAWAL","EUR","IntraATM"
"24","VIS","SALES_CASHBACK","EUR","txtIntraCashback"
"25","VIS","REFUND_PURCHASE","EUR","IntraCFT"
"25","VIS","CREDIT","EUR","IntraCFT"
"27","VIS","FUND_TRANSFER","EUR","IntraCFT"
"31","VIS","SALES","INTER","InterSal"
"32","VIS","CASH","INTER","InterAdv"
"33","VIS","CASH_WITHDRAWAL","INTER","InterATM"
"34","VIS","SALES_CASHBACK","INTER","txtInterCashback"
"35","VIS","REFUND_PURCHASE","INTER","InterCFT"
"35","VIS","CREDIT","INTER","InterCFT"
"37","VIS","FUND_TRANSFER","INTER","InterCFT"

.

.
</PRE>

# list user and their attribute

list all users in and their attributes. usefull to report who exists in the DB, locked or open, if locked, then when and why.
<PRE>
> usr -l
MACHINE dvdb01. - ORACLE_SID : DBTEST01
Date              -  Tuesday   31st January   2023  11:55:33
Username          -  SYS            List user -ALL



                                                              Default              Temp
Username                         Id   Status                  Tablespace           Tablespace           Profile                    Lock date             Expired date
------------------------------ ------ ----------------------- -------------------- -------------------- -------------------- ---------------------- ----------------------
ANONYMOUS                          67 EXPIRED & LOCKED        SYSAUX               TEMP                 DEFAULT              2022-08-28 09:27:03    2022-08-28 09:27:03
APPQOSSYS                          59 LOCKED                  SYSAUX               TEMP                 DEFAULT              2022-08-28 09:27:02
AUDSYS                              8 LOCKED                  USERS                TEMP                 DEFAULT              2022-08-28 09:27:03
BPA                                86 OPEN                    USERS                TEMP                 DEFAULT                                     2023-04-12 13:46:44
BPA2                               87 OPEN                    USERS                TEMP                 DEFAULT                                     2023-04-15 09:17:35
BPOLARSKI                          88 OPEN                    USERS                TEMP                 DEFAULT                                     2023-04-17 09:20:43
DBSFWUSER                          36 LOCKED                  SYSAUX               TEMP                 DEFAULT              2022-08-28 09:27:02
DBSNMP                             58 OPEN                    SYSAUX               TEMP                 DEFAULT                                     2023-02-24 09:44:31
DEPLOY_WAAPOC_M                    92 OPEN                    USERS                TEMP                 DEFAULT                                     2023-07-17 19:55:47
DIP                                24 LOCKED                  USERS                TEMP                 DEFAULT              2022-08-28 09:18:28
GGSADM                             83 OPEN                    GGTBS                TEMP                 DEFAULT                                     2023-03-04 14:54:13
GGSYS                              64 LOCKED                  SYSAUX               TEMP                 DEFAULT              2022-08-28 09:27:03
GSMADMIN_INTERNAL                  22 LOCKED                  SYSAUX               TEMP                 DEFAULT              2022-08-28 09:27:03
GSMCATUSER                         63 LOCKED                  USERS                TEMP                 DEFAULT              2022-08-28 09:27:02
GSMUSER                            23 LOCKED                  USERS                TEMP                 DEFAULT              2022-08-28 09:27:03
ORACLE_OCM                         40 LOCKED                  USERS                TEMP                 DEFAULT              2022-08-28 09:27:04
OUTLN                              13 LOCKED                  SYSTEM               TEMP                 DEFAULT              2022-08-28 09:27:04
REMOTE_SCHEDULER_AGENT             35 LOCKED                  USERS                TEMP                 DEFAULT              2022-08-28 09:27:02
ROBU_TEST1                         85 OPEN                    USERS                TEMP                 DEFAULT                                     2023-03-26 15:20:24
SYS                                 0 OPEN                    SYSTEM               TEMP                 DEFAULT                                     2023-02-24 09:17:27
SYSTEM                              9 OPEN                    SYSTEM               TEMP                 DEFAULT                                     2023-02-24 09:17:27
TEST                               89 OPEN                    USERS                TEMP                 DEFAULT                                     2023-05-03 19:44:03
WMSYS                              76 LOCKED                  SYSAUX               TEMP                 DEFAULT              2022-08-28 09:27:04
XDB                                66 LOCKED                  SYSAUX               TEMP                 DEFAULT              2022-08-28 09:27:04


34 rows selected.
</PRE>
# List profile in system

prf will simply list the existing profile and their attribute.

<PRE>
> prf 

MACHINE dvdb01. - ORACLE_SID : DBTEST01
Date              -  Tuesday   31st January   2023  11:57:12
Username          -  SYS  Display profiles attributes


RESOURCE_LIMIT must be set on for many LIMIT attribute to be active:
-------------------------------------------------------------------

resource_limit   : TRUE



PROFILE                        Attribute                 Value             RESOURCE
------------------------------ ------------------------- ----------------- --------
DEFAULT                        COMPOSITE_LIMIT           UNLIMITED         KERNEL
                               CONNECT_TIME              UNLIMITED         KERNEL
                               CPU_PER_CALL              UNLIMITED         KERNEL
                               CPU_PER_SESSION           UNLIMITED         KERNEL
                               FAILED_LOGIN_ATTEMPTS     10                PASSWORD
                               IDLE_TIME                 UNLIMITED         KERNEL
                               INACTIVE_ACCOUNT_TIME     UNLIMITED         PASSWORD
                               LOGICAL_READS_PER_CALL    UNLIMITED         KERNEL
                               LOGICAL_READS_PER_SESSION UNLIMITED         KERNEL
                               PASSWORD_GRACE_TIME       7                 PASSWORD
                               PASSWORD_LIFE_TIME        180               PASSWORD
                               PASSWORD_LOCK_TIME        1                 PASSWORD
                               PASSWORD_REUSE_MAX        UNLIMITED         PASSWORD
                               PASSWORD_REUSE_TIME       UNLIMITED         PASSWORD
                               PASSWORD_ROLLOVER_TIME    0                 PASSWORD
                               PASSWORD_VERIFY_FUNCTION  NULL              PASSWORD
                               PRIVATE_SGA               UNLIMITED         KERNEL
                               SESSIONS_PER_USER         UNLIMITED         KERNEL
ORA_STIG_PROFILE               COMPOSITE_LIMIT           DEFAULT           KERNEL
                               CONNECT_TIME              DEFAULT           KERNEL
                               CPU_PER_CALL              DEFAULT           KERNEL
                               CPU_PER_SESSION           DEFAULT           KERNEL
                               FAILED_LOGIN_ATTEMPTS     3                 PASSWORD
                               IDLE_TIME                 15                KERNEL
                               INACTIVE_ACCOUNT_TIME     35                PASSWORD
                               LOGICAL_READS_PER_CALL    DEFAULT           KERNEL
                               LOGICAL_READS_PER_SESSION DEFAULT           KERNEL
                               PASSWORD_GRACE_TIME       5                 PASSWORD
                               PASSWORD_LIFE_TIME        60                PASSWORD
                               PASSWORD_LOCK_TIME        UNLIMITED         PASSWORD
                               PASSWORD_REUSE_MAX        10                PASSWORD
                               PASSWORD_REUSE_TIME       365               PASSWORD
                               PASSWORD_ROLLOVER_TIME    DEFAULT           PASSWORD
                               PASSWORD_VERIFY_FUNCTION  ORA12C_STIG_VERIF PASSWORD
                                                         Y_FUNCTION
</PRE>
# View source code pgk,func,trig,views

use src shortcut for all text of objects containing SQL text. If the object name is unique, the code is displayed otherwise you get a selection of the options

<PRE>
> src ORA12C_STIG_VERIFY_FUNCTION


       --> SYS.ORA12C_STIG_VERIFY_FUNCTION : FUNCTION


CREATE OR REPLACE function ora12c_stig_verify_function
 ( username     varchar2,
   password     varchar2,
   old_password varchar2)
 return boolean IS
   differ  integer;
   lang    varchar2(512);
   message varchar2(512);
   ret     number;

begin
   -- Get the cur context lang and use utl_lms for messages- Bug 22730089
   lang := sys_context('userenv','lang');
   lang := substr(lang,1,instr(lang,'_')-1);

   if not ora_complexity_check(password, chars => 15, uppercase => 1, lowercase => 1,
                           digit => 1, special => 1) then
      return(false);
   end if;

   -- Check if the password differs from the previous password by at least
   -- 8 characters
   if old_password is not null then
      differ := ora_string_distance(old_password, password);
      if differ < 8 then
         ret := utl_lms.get_message(28211, 'RDBMS', 'ORA', lang, message);
         raise_application_error(-20000, utl_lms.format_message(message, 'eight'));
      end if;
   end if;

   return(true);
end;

32 rows selected.
</PRE>
