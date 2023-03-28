# tbl  
tbl is the shortcut for everything related to oracle table. It is useful for space management, but also for tuning, transformation, statistics. Here is the help
<PRE>
> tbl -h
           tbl -u <owner>  [-ord <n>]
           tbl -u <owner> -t <table_name> [-al]                     tbl -ext
           tbl -u <owner> -t <table_name> -ldl                      tbl -u <owner> -ext <table_name> -drop
           tbl -u <owner> -t <table_name>  -p  -d                   tbl -u <owner> -t <table_name> -ddl      # get the ddl
           tbl -u <owner> -t <table_name>  -c  -d                   tbl -u <owner> -t <table_name>  -pred    # list table predicate usage
           tbl -u <owner> -t <table_name>  -a  -d -i                tbl -u <owner> -cd <CONSTRAINT TYPE : ie 'P'> -x
           tbl -u <owner> -t <table_name>  -s                       tbl -u <owner> -log|-logc | -logu
           tbl -u <owner> -t <table_name>  -l                       tbl -t <table_name>  -lbs <lob column_name>
           tbl -u <owner> -cl <CONSTRAINT TYPE : ie 'P'>            tbl -u <owner> -t <table_name> -noidxfk
           tbl -u <owner> -ce <CONSTRAINT TYPE : ie 'P'> -x         tbl -like <table_name> (Add a % before, after or at both end) to the part name
           tbl -txn -t <table_name> -u < OWNER> [ -rn <nn> ]        tbl -t <table_name>  -spc|-uspc  -part <PARTITION_NAME>  [-u <OWNER>]
           tbl -g -u <OWNER> -t <table_name>                        tbl [-u <owner>] -t <table_name> -col <COLUMN_NAME>
           tbl -dep -t <table_name> -u < OWNER>                     tbl -ntbs <tbs> -t <table> -u <owner> [-nitbs <tbs>]
           tbl -fk_tree  -u <OWNER> -t <table_name>  -depth <n>     tbl -mkctl -t <table> [-u <OWNER>]
           tbl -luse -u <owner>    
           tbl -rdef -u <OWNER> -t <table_name> -t2  <table_name>   -pm <nbr_par> -col <COL_NAME> -seg <n> -rowid
           tbl -wst -u <OWNER> [-t <table>  [-part <partname>] -lp ]
           tbl -swst -u <OWNER> [-t<table>] [-cascade]
           tbl -tsiz -u <OWNER> [-t<table>]  -pct <n> [-tl <TBL TBL TBL ...>]
           tbl -hist [<nn>] [-u <owner>] -t <table_name> [-rn <nn>]
           tbl -tis  -u <OWNER> -t<table>
           

           add to -t :
           ==============
                 -u  limit to owner                                -a  Chained rows                -d  Table description
                 -c  Constraints                               -fk_tree  List cascading FK on <table> with <table> as root [with <n> depth recursive]
                 -i  additional info on  table                   -lob  show lobs info              -slob generate statement to shrink lob
                 -p  (sub)partitions                               -s  List stats info gathered on columns
               -ldl  display last ddl applied on the table       -ddl  extract ddl of table
              -drop  drop external table                         -lbs  List lob size distrubtion
               -spc  List space map using dbms_space.space_usage -uspc List unused space using dbms_space.unused_space
               -dep  List all dependent segments                 -txn  List transaction available in flash.
              -pred  show predicate usage;                       -ord <n> # values are 1 to 7 and represent columns
                -g   List table columns with histogram on them   -col <COLUMN_NAME> List histograms on COLUMN_NAME
                -cl  List schema Constraints. Constraint type is the letter representing the type of the constraint.  type 'ALL' to see all constraintstype
                -cd  Generate script to Disable schema|table Constraints. Constraint type is the letter representing the type of the constraint.
                     type 'ALL' affect all constraintstype. If you omit table and leave only schema, then all constraints are taken in account
                -ce  Generate script to Enable schema|table Constraints. Constraint type is the letter representing
                     the type of the constraint.  type 'ALL' affect all constraintstype. If you omit table and leave
                     only schema, then all constraint are taken in account
          -truncate  Generate script to truncate all tables in a given schema. '-x' option will not execute this.
               -ext  List all  externamal tables; drop it if -t <table> -drop is added
           -noidxfk  List Foreign key without index and the Parent table name and columns
              -ntbs  Move table to new tbs <tablespace_name>. with -mi move also the indexes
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
              -pct   List only tables whose % is over <pct>
              -hist  List tables grow history sort by day, using dbms_space.object_growth_trend. Add '-hh' sort by hour, add '-mm' sort by 15 minutes.
              -tsiz -tl TBL01 TBL02 ...   :  All words after -tl must be table name. 
              -tis   Show data for table, index, columns. this is the combination of tbl -t, idx -t, tbl -s

               -log  Supplemental log groups    -logc  supplemental column       -logu  supplemental column in table that without FK, PK or BITMAP`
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