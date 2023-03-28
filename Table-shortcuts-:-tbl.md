# tbl  
tbl is the shortcut for everything related to oracle table. It is useful for space management, but also for tuning, transformation, statistics. Here is the help
<PRE>
> tbl -h
   tbl -u owner  [-ord n]
   tbl -u owner -t table_name [-al]                     tbl -ext
   tbl -u owner -t table_name -ldl                      tbl -u owner -ext table_name -drop
   tbl -u owner -t table_name  -p  -d                   tbl -u owner -t table_name -ddl      # get the ddl
   tbl -u owner -t table_name  -c  -d                   tbl -u owner -t table_name  -pred    # list table predicate usage
   tbl -u owner -t table_name  -a  -d -i                tbl -u owner -cd CONSTRAINT TYPE : ie 'P' -x
   tbl -u owner -t table_name  -s                       tbl -u owner -log|-logc | -logu
   tbl -u owner -t table_name  -l                       tbl -t table_name  -lbs lob column_name
   tbl -u owner -cl CONSTRAINT TYPE : ie 'P'            tbl -u owner -t table_name -noidxfk
   tbl -u owner -ce CONSTRAINT TYPE : ie 'P' -x         tbl -like table_name (Add a % before, after or at both end) to the part name
   tbl -txn -t table_name -u  OWNER [ -rn nn ]          tbl -t table_name  -spc|-uspc  -part PARTITION_NAME  [-u OWNER]
   tbl -g -u OWNER -t table_name                        tbl [-u owner] -t table_name -col COLUMN_NAME
   tbl -dep -t table_name -u  OWNER                     tbl -ntbs tbs -t table -u owner [-nitbs tbs]
   tbl -fk_tree  -u OWNER -t table_name  -depth n       tbl -mkctl -t table [-u OWNER]
   tbl -luse -u owner    
   tbl -rdef -u OWNER -t table_name -t2  table_name   -pm nbr_par -col COL_NAME -seg n -rowid
   tbl -wst -u OWNER [-t table  [-part partname] -lp ]
   tbl -swst -u OWNER [-ttable] [-cascade]
   tbl -tsiz -u OWNER [-ttable]  -pct n [-tl TBL TBL TBL ...]
   tbl -hist [nn] [-u owner] -t table_name [-rn nn]
   tbl -tis  -u OWNER -ttable
   

add to -t :
==============

 -u  limit to owner                              -a  Chained rows                -d  Table description
 -c  Constraints                                 -fk_tree  List cascading FK on table with table as root [with n depth recursive]
 -i  additional info on  table                   -lob  show lobs info              -slob generate statement to shrink lob
 -p  (sub)partitions                             -s  List stats info gathered on columns
       -ldl  display last ddl applied on the table       -ddl  extract ddl of table
      -drop  drop external table                         -lbs  List lob size distrubtion
       -spc  List space map using dbms_space.space_usage -uspc List unused space using dbms_space.unused_space
       -dep  List all dependent segments                 -txn  List transaction available in flash.
      -pred  show predicate usage;                       -ord n # values are 1 to 7 and represent columns
-g   List table columns with histogram on them   -col COLUMN_NAME List histograms on COLUMN_NAME
-cl  List schema Constraints. Constraint type is the letter representing the type of the constraint.  type 'ALL' to see all constraintstype
-cd  Generate script to Disable schema|table Constraints. Constraint type is the letter representing the type of the constraint.
     type 'ALL' affect all constraintstype. If you omit table and leave only schema, then all constraints are taken in account
-ce  Generate script to Enable schema|table Constraints. Constraint type is the letter representing
     the type of the constraint.  type 'ALL' affect all constraintstype. If you omit table and leave
     only schema, then all constraint are taken in account
  -truncate  Generate script to truncate all tables in a given schema. '-x' option will not execute this.
       -ext  List all  externamal tables; drop it if -t table -drop is added
   -noidxfk  List Foreign key without index and the Parent table name and columns
      -ntbs  Move table to new tbs tablespace_name. with -mi move also the indexes
     -nitbs  In conjunction with '-ntbs', move also the indexes to new tablespace
      -like  List all tables whose name is like %xxx%. You need to provide the % yourself : ie: tlb -u soe -like MV_%
-ph  List all partitions keys
     -mkctl  Create Sqlloader control file for given table  -unload   : Unload table to ascii file, separator is '|'
      -luse  List usage occupancy (ratio (nbr rows*avg size)*blocks size  and compare to current size, sort by worst first
      -rdef  Generated the script for the table redefinition to partition
  -col       : partition on this column
  -pm        : number of months back to generate
  -seg       : create n partiton per month. if 31 then it is one partition per day
      -wst   List table wasted occupancy. Add '-lp' to check partititons status
      -swst  Generate script to shrink table. Add '-cascade to shrink cascade'
      -tsiz  List all object size related to the table : table segment, index, lob
      -al    List allocated extents
      -pct   List only tables whose % is over pct
      -hist  List tables grow history sort by day, using dbms_space.object_growth_trend. Add '-hh' sort by hour, add '-mm' sort by 15 minutes.
      -tsiz -tl TBL01 TBL02 ...   :  All words after -tl must be table name. 
      -tis   Show data for table, index, columns. this is the combination of tbl -t, idx -t, tbl -s

      -log  Supplemental log groups    -logc  spplemental column       -logu  supplemental column in table that without FK, PK or BITMAP`
</PRE>

# Basic table info 
Just add -t <table_name>
<pre>
tbl -t MDS_ATTRIBUTES

MACHINE bpoem0021ap     - ORACLE_SID : OEMPRD1                                                                             Page:   1
Date              -  Wednesday 13th July      2022  10:21:12
Username          -  EUS_USER_MAIN  Show partition table

.          tbl -h for extended help
.          use : idx -t <table_name> to list associated indexes of this table
                                                                                                                               Chain  Avg row Glob Row Deg
Table name                            Owner         NUM_ROWS     BLOCKS Size (m)        Tablespace        LAST_ANALYSED          Cnt      Len stat Mov ree
-------------------------------- ---------------- ---------- ---------- -------- ------------------------ ------------------- ------ -------- ---- --- --
MDS_ATTRIBUTES                   SYSMAN_MDS          2661804      20549      161 MGMT_TABLESPACE          2022-01-20 22:07:45      0       50 YES  DIS 1
                                                                        --------
sum                                                                          161
</pre>

# > tbl -t DICTIONARY
 If there are many tables for DICTIONARY, instead of the table info, you get this list:
<pre>

OWNER                          TABLE_NAME                     'TABL
------------------------------ ------------------------------ -----
CUSTOMER01_MREF                DICTIONARY                     table
CUSTOMER01_M                   DICTIONARY                     table
</PRE>

then Use :   tbl -t DICTIONARY -u <user> 
## tbl -t DICTIONARY -u CUSTOMER01_MREF
<PRE>
MACHINE bpap     - ORACLE_SID :  DBTEST                                                                             Page:   1
Date              -  Wednesday 13th July      2022  10:18:20
Username          -  SYSTEM  Show partition table
                                                                                                                              Chain  Avg row Glob Row Deg
Table name                            Owner         NUM_ROWS     BLOCKS Size (m)        Tablespace        LAST_ANALYSED          Cnt      Len stat Mov ree
-------------------------------- ---------------- ---------- ---------- -------- ------------------------ ------------------- ------ -------- ---- --- ---
DICTIONARY                       CUSTOMER01_MREF       33586        318        2 CONFIG_TAC               2013-07-04 22:02:48      0       59 YES  DIS 1
                                                                        --------
sum                                                                            2
</PRE>

<PRE>



List table partitions

[bpoem0021ap:WPBCAT1]> tbl -u WPBCAT_M -t txn -p

MACHINE bpoem0021ap     - ORACLE_SID : WPBCAT1
Date              -  Friday    15th July      2022  16:52:41
Username          -  EUS_USER_MAIN  Show partitions for table: TXN

Part col -->  END_TIME  ( '+' signal aggregate stats - stats derived from others stats)

 Part                                Partition                                                                         Partition
  Pos Partition name                 Num rows          Tablespace name      Last Analyzed     AVG_ROW_LEN  AVG_SPACE lob size(m)
----- ------------------------------ ------------ ------------------------- ----------------- ----------- ---------- -----------
    1 TXN20220705_00                 297          TXNLOG01                  06-07-22 00:15:36        2707          0
    2 TXN20220706_00                 8            TXNLOG01                  07-07-22 00:15:41        1616          0
    3 TXN20220707_00                 8            TXNLOG01                  08-07-22 00:16:03        1619          0
    4 TXN20220708_00                 15316        TXNLOG01                  10-07-22 00:15:37        1830          0
    5 TXN20220709_00                 35916        TXNLOG01                  11-07-22 00:15:35        1767          0
    6 TXN20220710_00                 1175         TXNLOG01                  12-07-22 00:16:57        2667          0
    7 TXN20220711_00                 1175         TXNLOG01                  13-07-22 00:15:53        2667          0
    8 TXN20220712_00                 40436        TXNLOG01                  14-07-22 00:15:54        1855          0
    9 TXN20220713_00                 1618         TXNLOG01                  15-07-22 00:17:00        2785          0
   10 TXN20220714_00                 50000        TXNLOG01                  14-07-22 00:15:59        1855          0
   11 TXN20220715_00                 50000        TXNLOG01                  15-07-22 00:17:02        1855          0
   12 TXN20220716_00                 20000        TXNLOG01                  10-07-22 21:30:07        1830          0
   13 TXN20220717_00                 40000        TXNLOG01                  11-07-22 21:30:11        1767          0
   14 TXN20220718_00                 40000        TXNLOG01                  12-07-22 21:30:07        1767          0
   15 TXN20220719_00                 40000        TXNLOG01                  13-07-22 21:30:10        1767          0
   16 TXN20220720_00                 50000        TXNLOG01                  14-07-22 21:30:08        1855          0
   17 TXN20220721_00                 50000        TXNLOG01                  15-07-22 15:40:07        1855          0
***** ****************************** ************                                                                    -----------
 

List partition boundaries:





## tbl -u WPBCAT_M -t txn -ph

<pre>

MACHINE linuxtest- ORACLE_SID : DBCUST                          Page:   1

Date              -  Friday    15th July      2022  16:53:14
Username          -  SYSTEM Show partitions high values for table: TXN

Part col -->  END_TIME

Partion_name                  High_value
----------------------------- ---------------------------------------------
TXN20220705_00                TIMESTAMP' 2022-07-05 00:00:00'
TXN20220706_00                TIMESTAMP' 2022-07-06 00:00:00'
TXN20220707_00                TIMESTAMP' 2022-07-07 00:00:00'
TXN20220708_00                TIMESTAMP' 2022-07-08 00:00:00'
TXN20220709_00                TIMESTAMP' 2022-07-09 00:00:00'
TXN20220710_00                TIMESTAMP' 2022-07-10 00:00:00'
TXN20220711_00                TIMESTAMP' 2022-07-11 00:00:00'
TXN20220712_00                TIMESTAMP' 2022-07-12 00:00:00'
TXN20220713_00                TIMESTAMP' 2022-07-13 00:00:00'
TXN20220714_00                TIMESTAMP' 2022-07-14 00:00:00'
TXN20220715_00                TIMESTAMP' 2022-07-15 00:00:00'
TXN20220716_00                TIMESTAMP' 2022-07-16 00:00:00'
TXN20220717_00                TIMESTAMP' 2022-07-17 00:00:00'
TXN20220718_00                TIMESTAMP' 2022-07-18 00:00:00'
TXN20220719_00                TIMESTAMP' 2022-07-19 00:00:00'
TXN20220720_00                TIMESTAMP' 2022-07-20 00:00:00'
TXN20220721_00                TIMESTAMP' 2022-07-21 00:00:00'

</pre>

## List table partitions

<pre>

[testlinux01:DBCUST1]> tbl -u WPBCAT_M -t txn -p

MACHINE testlinux01     - ORACLE_SID : DBCUST1
Date              -  Friday    15th July      2022  16:52:41
Username          -  SYSTEM  Show partitions for table: TXN

Part col -->  END_TIME  ( '+' signal aggregate stats - stats derived from others stats)

 Part                                Partition                                                                         Partition
  Pos Partition name                 Num rows          Tablespace name      Last Analyzed     AVG_ROW_LEN  AVG_SPACE lob size(m)
----- ------------------------------ ------------ ------------------------- ----------------- ----------- ---------- -----------
    1 TXN20220705_00                 297          TXNLOG01                  06-07-22 00:15:36        2707          0
    2 TXN20220706_00                 8            TXNLOG01                  07-07-22 00:15:41        1616          0
    3 TXN20220707_00                 8            TXNLOG01                  08-07-22 00:16:03        1619          0
    4 TXN20220708_00                 15316        TXNLOG01                  10-07-22 00:15:37        1830          0
    5 TXN20220709_00                 35916        TXNLOG01                  11-07-22 00:15:35        1767          0
    6 TXN20220710_00                 1175         TXNLOG01                  12-07-22 00:16:57        2667          0
    7 TXN20220711_00                 1175         TXNLOG01                  13-07-22 00:15:53        2667          0
    8 TXN20220712_00                 40436        TXNLOG01                  14-07-22 00:15:54        1855          0
    9 TXN20220713_00                 1618         TXNLOG01                  15-07-22 00:17:00        2785          0
   10 TXN20220714_00                 50000        TXNLOG01                  14-07-22 00:15:59        1855          0
   11 TXN20220715_00                 50000        TXNLOG01                  15-07-22 00:17:02        1855          0
   12 TXN20220716_00                 20000        TXNLOG01                  10-07-22 21:30:07        1830          0
   13 TXN20220717_00                 40000        TXNLOG01                  11-07-22 21:30:11        1767          0
   14 TXN20220718_00                 40000        TXNLOG01                  12-07-22 21:30:07        1767          0
   15 TXN20220719_00                 40000        TXNLOG01                  13-07-22 21:30:10        1767          0
   16 TXN20220720_00                 50000        TXNLOG01                  14-07-22 21:30:08        1855          0
   17 TXN20220721_00                 50000        TXNLOG01                  15-07-22 15:40:07        1855          0
***** ****************************** ************                                                                    -----------
 

List partition boundaries:

[testlinux01:DBCUST1]> tbl -u WPBCAT_M -t txn -ph

MACHINE testlinux01     - ORACLE_SID : DBCUST1                          Page:   1
Date              -  Friday    15th July      2022  16:53:14
Username          -  SYSTEM  Show partitions high values for table: TXN

Part col -->  END_TIME

Partion_name                  High_value
----------------------------- ---------------------------------------------
TXN20220705_00                TIMESTAMP' 2022-07-05 00:00:00'
TXN20220706_00                TIMESTAMP' 2022-07-06 00:00:00'
TXN20220707_00                TIMESTAMP' 2022-07-07 00:00:00'
TXN20220708_00                TIMESTAMP' 2022-07-08 00:00:00'
TXN20220709_00                TIMESTAMP' 2022-07-09 00:00:00'
TXN20220710_00                TIMESTAMP' 2022-07-10 00:00:00'
TXN20220711_00                TIMESTAMP' 2022-07-11 00:00:00'
TXN20220712_00                TIMESTAMP' 2022-07-12 00:00:00'
TXN20220713_00                TIMESTAMP' 2022-07-13 00:00:00'
TXN20220714_00                TIMESTAMP' 2022-07-14 00:00:00'
TXN20220715_00                TIMESTAMP' 2022-07-15 00:00:00'
TXN20220716_00                TIMESTAMP' 2022-07-16 00:00:00'
TXN20220717_00                TIMESTAMP' 2022-07-17 00:00:00'
TXN20220718_00                TIMESTAMP' 2022-07-18 00:00:00'
TXN20220719_00                TIMESTAMP' 2022-07-19 00:00:00'
TXN20220720_00                TIMESTAMP' 2022-07-20 00:00:00'
TXN20220721_00                TIMESTAMP' 2022-07-21 00:00:00'
</PRE>