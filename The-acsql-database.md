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