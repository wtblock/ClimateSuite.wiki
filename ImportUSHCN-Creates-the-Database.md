# ImportUSHCN Creates the Database

In the earlier documentation, we discussed how to download the United States Historical Climate Network (USHCN) data which consists of 5,650 text files containing monthly minimum, maximum, and average data from the raw dataset of 1,218 climate stations spread over the continental United States. To take advantage of this large amount of data, converting it into a relational database is required. A relational database can be queried using the Structured Query Language (SQL) to rapidly find the information you seek.

### Data Sources (3,655 files total)
1. **ushcn-v2.5-stations.txt** — Metadata for all **1218 stations**  
2. **1218 × .tmax files** — Maximum monthly temperatures  
3. **1218 × .tmin files** — Minimum monthly temperatures  
4. **1218 × .tavg files** — Average monthly temperatures  

### Climate Suite Folder Contents

After downloading the Climate Suite and extracting the zip file, the folder structure looks like this:
```
Climate/
    bin/
    Books/
    cache/
    Images/
    Markdown/
    USHCN/
    ClimateUSHCN.db
    ushcn-v2.5-stations.txt
    ce.cmd
    ImportUSHCN.cmd
    QueryUSHCN.cmd
    lc.cmd
    OpenCE.cmd
    SynchClimate.cmd
    UpdateBIN.cmd
```
The data downloaded from USHCN is contained in the USHCN folder. The database is also present: ClimateUSHCN.db. As a result, installing Climate Suite bypasses the two major steps of this documentation:

1. Downloading the USHCN data.
2. Converting that data into a database (this step)

Those two steps come into play later if you want to update the database to the more recent versions of the data. USHCN updates the data monthly.

