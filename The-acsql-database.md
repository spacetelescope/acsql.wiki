The `acsql` database (named `acsdb`) is a `MySQL` database that stores the header contents of every ACS filetype and extension.  The database is hosted on a remote internal server and is accessible via account credentials.  Please ask Matthew Bourque for the credentials in order to access the database.

# Table of Contents
1. [Database Contents](#contents)
    - [`master` table](#master)
    - [`datasets` table](#datasets)
    - [header tables](#headers)
2. [Accessing the Database](#access)
    - [`MySQL` command line](#mysql)
    - [`Python`](#python)
    - [Web form](#web)

# Database Contents <a name='contents'></a>

The `acsdb` database contains 111 tables: one `master` table, one `datasets` table, and 109 "header" tables (named with the convention `<detector>_<filetype>_<extention>`, e.g. `wfc_raw_0`).  Each table is described below.

## `master` table <a name='master'></a>

The `master` table contains file information that is helpful for maintaining and populating the `acsdb` database, such as rootname information, file location, ingestion dates, and proposal types:

```
FIELD                    DESCRIPTION
rootname                 The IPPPSSOO portion of the standard IPPPSSOOT file naming convention
path                     The location of the files for the particular rootname in the MAST public cache
first_ingest_date        The date of which the file was first ingested
last_ingest_date         The date of which the file was most recently ingested
detector                 The detector (i.e. WFC, SBC, or HRC)
proposal_type            The proposal type (e.g. CAL, GO, SNAP, etc.)
```

Note that the `rootname` field only stores the first 8 characters of the nominal 9-character rootname.  This is because the last character of the 9-character rootname is not unique amongst observations.  For example, there may exist a file named `j6d508ngq` as well as `j6d508ngj`, though both rootnames refer to the same observation. 

## `datasets` table <a name='datasets'></a>

The `datasets` table stores information of which filetypes are available for a given rootname.  Depending on the ACS observing mode, not all some filetypes may exist while others do not.  This table contains a column for each possible filetype.  If a filetype exists for the given rootname, it is populated with the full `<rootname>_<filetype>.fits` filename in the particular filetype column.  If the filetype does not exist, it is populated with `NULL`. 

```
FIELD                    DESCRIPTION
rootname                 The IPPPSSOO portion of the standard IPPPSSOOT file naming convention
raw                      The filename for the raw file, or NULL if it does not exist
flt                      The filename for the flt file, or NULL if it does not exist
flc                      The filename for the flc file, or NULL if it does not exist
spt                      The filename for the spt file, or NULL if it does not exist
drz                      The filename for the drz file, or NULL if it does not exist
drc                      The filename for the drc file, or NULL if it does not exist
crj                      The filename for the crj file, or NULL if it does not exist
crc                      The filename for the crc file, or NULL if it does not exist
jif                      The filename for the jif file, or NULL if it does not exist
jit                      The filename for the jit file, or NULL if it does not exist
asn                      The filename for the asn file, or NULL if it does not exist
```

## header tables <a name='headers'></a>

There exists a header table for each `detector`/`filetype`/`extension` combination for ACS.  The tables are named with the convention `<detector>_<filetype>_<extension>`, for example `wfc_raw_0`, `sbc_drz_1`, `hrc_spt_0`, etc.  Each header table has a column for the 8-character `rootname` as well as a column for each header keyword that exists for the particular `detector`/`filetype`/`extension` combination.  The column names are an exact match of the header keywords, except those keywords that contain a hyphen (`-`) -- the hyphens have been replaced with underscores (`_`).


# Accessing the Database <a name='access'></a>

The `acsdb` database can be accessed through three means: (1) The `MySQL` command line, (2) python via the `acsql.database.database_interface` module, or (3) the `acsql` web application (https://acsql.stsci.edu/database/).  The web application is useful for very simple queries that only involve some of the more common header keywords.  Complex queries must be done through methods (1) or (2).  The following sections describe how to access the database and perform queries through each of these methods.

## `MySQL` command line <a name='mysql'></a>

Users who have `mysql` installed on their machine can access the database by entering the following on the command line:

```
mysql -h <hostname> -D acsdb -P <port_number> -u <username> -p
<enter password>
```

Users can obtain the `hostname`, `port_number`, `username`, and `password` credentials from Matthew Bourque.

Once successfully entering this command, the user will have full read-only access to the database and can query for data using the `mysql` language.  [Here](https://en.wikibooks.org/wiki/MySQL/CheatSheet) is a decent reference for basic `mysql` commands, but below are a few examples of some basic queries.  Note the the `LIMIT <N>` condition simply limits the results to `N` rows; this can be left off the query to get the full results.

```mysql
mysql> show tables;
+-----------------+
| Tables_in_acsdb |
+-----------------+
| datasets        |
| hrc_asn_0       |
| hrc_asn_1       |
| hrc_crj_0       |
| hrc_crj_1       |
| hrc_crj_2       |
| hrc_crj_3       |
| hrc_drz_0       |
| hrc_drz_1       |
| hrc_drz_2       |
| hrc_drz_3       |
| hrc_flt_0       |
| hrc_flt_1       |
| hrc_flt_2       |
| hrc_flt_3       |
| hrc_jif_0       |
| hrc_jif_1       |
| hrc_jif_2       |
| hrc_jit_0       |
| hrc_jit_1       |
| hrc_jit_2       |
| hrc_raw_0       |
| hrc_raw_1       |
| hrc_raw_2       |
| hrc_raw_3       |
| hrc_spt_0       |
| hrc_spt_1       |
| master          |
| sbc_asn_0       |
| sbc_asn_1       |
| sbc_drz_0       |
| sbc_drz_1       |
| sbc_drz_2       |
| sbc_drz_3       |
| sbc_flt_0       |
| sbc_flt_1       |
| sbc_flt_2       |
| sbc_flt_3       |
| sbc_jif_0       |
| sbc_jif_1       |
| sbc_jif_2       |
| sbc_jit_0       |
| sbc_jit_1       |
| sbc_jit_2       |
| sbc_raw_0       |
| sbc_raw_1       |
| sbc_raw_2       |
| sbc_raw_3       |
| sbc_spt_0       |
| sbc_spt_1       |
| wfc_asn_0       |
| wfc_asn_1       |
| wfc_crc_0       |
| wfc_crc_1       |
| wfc_crc_2       |
| wfc_crc_3       |
| wfc_crc_4       |
| wfc_crc_5       |
| wfc_crc_6       |
| wfc_crj_0       |
| wfc_crj_1       |
| wfc_crj_2       |
| wfc_crj_3       |
| wfc_crj_4       |
| wfc_crj_5       |
| wfc_crj_6       |
| wfc_drc_0       |
| wfc_drc_1       |
| wfc_drc_2       |
| wfc_drc_3       |
| wfc_drz_0       |
| wfc_drz_1       |
| wfc_drz_2       |
| wfc_drz_3       |
| wfc_flc_0       |
| wfc_flc_1       |
| wfc_flc_2       |
| wfc_flc_3       |
| wfc_flc_4       |
| wfc_flc_5       |
| wfc_flc_6       |
| wfc_flt_0       |
| wfc_flt_1       |
| wfc_flt_2       |
| wfc_flt_3       |
| wfc_flt_4       |
| wfc_flt_5       |
| wfc_flt_6       |
| wfc_jif_0       |
| wfc_jif_1       |
| wfc_jif_2       |
| wfc_jif_3       |
| wfc_jif_4       |
| wfc_jif_5       |
| wfc_jif_6       |
| wfc_jit_0       |
| wfc_jit_1       |
| wfc_jit_2       |
| wfc_jit_3       |
| wfc_jit_4       |
| wfc_jit_5       |
| wfc_jit_6       |
| wfc_raw_0       |
| wfc_raw_1       |
| wfc_raw_2       |
| wfc_raw_3       |
| wfc_raw_4       |
| wfc_raw_5       |
| wfc_raw_6       |
| wfc_spt_0       |
| wfc_spt_1       |
+-----------------+
111 rows in set (0.00 sec)
```

```mysql
mysql> SELECT rootname, path, detector FROM master LIMIT 10;
+----------+-----------------+----------+
| rootname | path            | detector |
+----------+-----------------+----------+
| j59l5401 | /j59l/j59l54010 | WFC      |
| j59l54ge | /j59l/j59l54geq | WFC      |
| j59l54gh | /j59l/j59l54ghq | WFC      |
| j59l54gj | /j59l/j59l54gjq | WFC      |
| j59l54gr | /j59l/j59l54grq | WFC      |
| j59l54gw | /j59l/j59l54gwq | WFC      |
| j59l54hp | /j59l/j59l54hpq | WFC      |
| j6d50801 | /j6d5/j6d508010 | WFC      |
| j6d50802 | /j6d5/j6d508020 | WFC      |
| j6d508ng | /j6d5/j6d508ngq | WFC      |
+----------+-----------------+----------+
10 rows in set (0.00 sec)
```

```mysql
mysql> SELECT rootname, date_obs, time_obs FROM wfc_flt_0 LIMIT 10;
+----------+------------+----------+
| rootname | date_obs   | time_obs |
+----------+------------+----------+
| j59l54ge | 2002-07-18 | 18:09:15 |
| j59l54gh | 2002-07-18 | 19:23:25 |
| j59l54gj | 2002-07-18 | 19:43:58 |
| j59l54gr | 2002-07-18 | 20:59:35 |
| j59l54gw | 2002-07-18 | 21:20:05 |
| j59l54hp | 2002-07-18 | 22:35:45 |
| j6d508ng | 2002-06-29 | 10:33:45 |
| j6d508nh | 2002-06-29 | 10:42:41 |
| j6d508nu | 2002-06-29 | 11:59:43 |
| j6d508nw | 2002-06-29 | 12:08:39 |
+----------+------------+----------+
10 rows in set (0.00 sec)
```

```mysql
mysql> SELECT rootname, filter1, postarg1, postarg2, ra_targ, dec_targ FROM sbc_flt_0 WHERE postarg1 = 12 OR postarg1 = 6 LIMIT 10;
+----------+---------+----------+----------+----------------+-----------------+
| rootname | filter1 | postarg1 | postarg2 | ra_targ        | dec_targ        |
+----------+---------+----------+----------+----------------+-----------------+
| j8bu01k7 | F125LP  |        6 |        6 | 280.8027916667 | -32.29063055556 |
| j8bu01ka | F125LP  |       12 |       12 | 280.8027916667 | -32.29063055556 |
| j8bu01kl | F125LP  |        6 |       -6 | 280.8027916667 | -32.29063055556 |
| j8bu01ko | F125LP  |       12 |      -12 | 280.8027916667 | -32.29063055556 |
| j8bu02pr | F150LP  |        6 |        6 | 280.8027916667 | -32.29063055556 |
| j8bu02ps | F150LP  |       12 |       12 | 280.8027916667 | -32.29063055556 |
| j8bu02pw | F150LP  |        6 |       -6 | 280.8027916667 | -32.29063055556 |
| j8bu02px | F150LP  |       12 |      -12 | 280.8027916667 | -32.29063055556 |
| j8bu52t1 | F150LP  |        6 |        6 | 280.8027916667 | -32.29063055556 |
| j8bu52t2 | F150LP  |       12 |       12 | 280.8027916667 | -32.29063055556 |
+----------+---------+----------+----------+----------------+-----------------+
10 rows in set (0.00 sec)
```

```mysql
mysql> SELECT master.rootname, master.path, sbc_flt_0.date_obs, sbc_flt_0.time_obs, sbc_flt_0.exptime FROM sbc_flt_0 JOIN master ON master.rootname = sbc_flt_0.rootname LIMIT 10;
+----------+-----------------+------------+----------+---------+
| rootname | path            | date_obs   | time_obs | exptime |
+----------+-----------------+------------+----------+---------+
| j8bj01yh | /j8bj/j8bj01yhq | 2002-05-31 | 07:36:31 |    1200 |
| j8bj01yi | /j8bj/j8bj01yiq | 2002-05-31 | 07:56:42 |    1200 |
| j8bj01yj | /j8bj/j8bj01yjq | 2002-05-31 | 08:16:53 |    1200 |
| j8bj01yk | /j8bj/j8bj01ykq | 2002-05-31 | 08:37:04 |    1200 |
| j8bj01yl | /j8bj/j8bj01ylq | 2002-05-31 | 08:57:15 |    1200 |
| j8bj01ym | /j8bj/j8bj01ymq | 2002-05-31 | 09:17:26 |    1200 |
| j8bj01yn | /j8bj/j8bj01ynq | 2002-05-31 | 09:37:37 |    1200 |
| j8bj01yo | /j8bj/j8bj01yoq | 2002-05-31 | 09:57:48 |    1200 |
| j8bj01yp | /j8bj/j8bj01ypq | 2002-05-31 | 10:17:59 |    1200 |
| j8bj01yq | /j8bj/j8bj01yqq | 2002-05-31 | 10:38:10 |    1200 |
+----------+-----------------+------------+----------+---------+
10 rows in set (0.00 sec)
```

```mysql
mysql> SELECT master.rootname, master.path, sbc_flt_0.date_obs, sbc_flt_0.time_obs, sbc_flt_0.exptime FROM sbc_flt_0 JOIN master ON master.rootname = sbc_flt_0.rootname WHERE sbc_flt_0.date_obs > '2014-01-01' AND sbc_flt_0.date_obs < '2014-01-31' AND sbc_flt_0.exptime > 500.0 AND master.rootname LIKE 'jcdb16%';
+----------+-----------------+------------+----------+---------+
| rootname | path            | date_obs   | time_obs | exptime |
+----------+-----------------+------------+----------+---------+
| jcdb16bg | /jcdb/jcdb16bgq | 2014-01-18 | 15:53:52 |     600 |
| jcdb16bh | /jcdb/jcdb16bhq | 2014-01-18 | 16:04:56 |     600 |
| jcdb16bi | /jcdb/jcdb16biq | 2014-01-18 | 16:16:03 |     600 |
| jcdb16bj | /jcdb/jcdb16bjq | 2014-01-18 | 16:27:05 |     525 |
| jcdb16bm | /jcdb/jcdb16bmq | 2014-01-18 | 16:52:13 |     525 |
| jcdb16bn | /jcdb/jcdb16bnq | 2014-01-18 | 17:02:02 |     525 |
+----------+-----------------+------------+----------+---------+
6 rows in set (0.01 sec)
```

## Python <a name='python'></a>

To access the `acsdb` database using python, users must have the following packages installed:

```
sqlalchemy
pymysql
acsql
```

The `sqlalchemy` and `pymysql` packages should be installable via `conda` or `pip` as such:

```
conda install sqlalchemy
conda install pymysql
```

or

```
pip install sqlalchemy
pip install pymysql
```

The `acsql` package is available [here](https://github.com/spacetelescope/acsql) and can be installed by cloning the repository and running the `setup.py` script as such:

```
git clone https://github.com/spacetelescope/acsql.git
cd acsql
python setup.py develop
```

Users must also set up a configuration file (named `config.yaml`, located in the `acsql/utils/` subpackage).  Ask Matthew Bourque for a copy of this configuration file.

Once everything has been installed and set up, users can import a `session` object that acts as an interface to the database:

```
from acsql.database.database_interface import session
```

Users will also have to import the table that they wish to query, for example:

```
from acsql.database.database_interface import Master
from acsql.database.database_interface import WFC_raw_0
from acsql.database.database_interface import WFC_raw_1
from acsql.database.database_interface import WFC_flt_0
from acsql.database.database_interface import WFC_spt_0
from acsql.database.database_interface import SBC_raw_0
from acsql.database.database_interface import HRC_raw_0
```

To perform a query, users can use the `session.query()` method.  Below are a few examples of how one might use the `session.query()` method to perform the same queries as those shown in the previous section.  The `session.query()` method has several methods to add conditions to the query.  For example, the `session.query.filter()` method acts as a `WHERE` statement, and the `session.query.join()` acts as a `JOIN`.

```python
results = session.query(Master.rootname, Master.path, Master.detector).all()
rootnames, paths, detectors = zip(*results)
```

```python
results = session.query(WFC_flt_0.rootname, WFC_flt_0.date_obs, WFC_flt_0.time_obs).all()
rootnames, date_obs, time_obs = zip(*results)
```

```python
from sqlalchemy import or_
results = session.query(SBC_flt_0.rootname, SBC_flt_0.filter1, SBC_flt_0.postarg1, SBC_flt_0.postarg2, SBC_flt_0.ra_targ, SBC_flt_0.dec_targ).filter(or_(SBC_flt_0.postarg1 == 12, SBC_flt_0.postarg1 == 6))
rootnames, filter1s, postarg1s, postarg2s, ra_targs, dec_targs = zip(*results)
```

```python
results = session.query(Master.rootname, Master.path, SBC_flt_0.date_obs, SBC_flt_0.time_obs, SBC_flt_0.exptime).join(SBC_flt_0).all()
rootnames, paths, date_obs, time_obs, exptimes = zip(*results)
```

```python
results = session.query(Master.rootname, Master.path, SBC_flt_0.date_obs, SBC_flt_0.time_obs, SBC_flt_0.exptime).join(SBC_flt_0).filter(SBC_flt_0.date_obs > '2014-01-01').filter(SBC_flt_0.date_obs < '2014-01-31').filter(SBC_flt_0.exptime > 500.0).filter(Master.rootname.like('jcdb16%')).all()
rootnames, paths, date_obs, time_obs, exptimes = zip(*results)
```

## Web Form <a name='web'></a>

The `acsql` web application ([https://acsql.stsci.edu/](https://acsql.stsci.edu/)) contains an online `acsdb` interface.  Users can eacces this by selecting the `Query form` button or the `Database` option (shown in red):

![acsql-website](https://i.imgur.com/fuOffGI.png)

This will bring up a query form (shown below) in which users can build a database query from selecting various options and/or filling out various form fields.  This is pretty self-explanatory and an exercise for the user to build their own query!  Users can select from various output formats, including an online HTML table, thumbnails of images from the result of the query, or a CSV file.

![query-form](https://i.imgur.com/QwWM5va.png)

Note that the query form only contains a subset of the header keywords, and thus should only be used for relatively simple queries.