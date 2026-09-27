# Downloading USHCN Data
The United States Historical Climate Network (USHCN) is available online here:

https://www.ncei.noaa.gov/pub/data/ushcn/v2.5/

![USHCN Web Site](images/USHCN.png)

## Required USHCN Temperature Archives

USHCN publishes three different versions of each temperature dataset (tmax, tmin, tavg).  
Climate Suite is capable of importing **any one** of these versions:

- **raw** — Original unmodified station data  
- **FLs.52j** — Homogenized and bias‑corrected data  
- **tob** — Data adjusted for “time of observation bias”

Each version contains the **same stations** and the **same monthly records**; only the temperature values differ due to USHCN processing.

### Recommended Downloads

Although Climate Suite can ingest any of the three versions, all documentation, examples, and validation procedures are based on the **raw** datasets:

- `ushcn.tmax.latest.raw.tar.gz`
- `ushcn.tmin.latest.raw.tar.gz`
- `ushcn.tavg.latest.raw.tar.gz`

These archives contain the original temperature values exactly as reported by the stations, without homogenization or bias adjustments. This ensures that Climate Suite’s analysis, graphs, and verification queries reflect the true underlying data.

### Important Note: Only One Dataset Version at a Time

Climate Suite’s database (`ClimateUSHCN.db`) is designed to store **one unified set of temperature values** for each station, month, and measurement type.  
Because the raw, FLs.52j, and tob archives all contain the **same file names and record structure**, only **one version** can be imported into the database at a time.

If you wish to examine a different dataset version:

1. Delete or rename the existing `ClimateUSHCN.db`  
2. Import the alternate dataset (FLs.52j or tob)  
3. Query or visualize that version using Climate Suite

This ensures the database remains internally consistent and avoids mixing corrected and uncorrected values.

### Precipitation Data

USHCN precipitation archives:

- `ushcn.prcp.latest.raw.tar.gz`
- `ushcn.prcp.latest.FLs.52j.tar.gz`

are **not used** by Climate Suite.

![Temperature Files](<images/Temperature Files.png>)


