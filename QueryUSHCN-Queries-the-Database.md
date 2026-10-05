# QueryUSHCN Queries the Database

In the previous pages, a command‑line program called **ImportUSHCN** was used to create a relational database from the United States Historical Climate Network (USHCN). The resulting database, *ClimateUSHCN.db*, resides in the climate workspace. This database is essential because the raw NOAA data is extremely difficult to work with: it is spread across **3,655 text files**, each containing maximum, minimum, and average monthly temperatures. Converting these thousands of files into a single relational database allows the information to be accessed using standard tools—most notably **Structured Query Language (SQL)**.

However, not everyone is familiar with SQL. To make the data accessible to a wider audience, **QueryUSHCN** is designed to interpret **natural‑language queries**. Whether or not the user knows SQL, understanding how the data is structured is still important. A relational database is composed of tables, and those tables collectively define the database **schema**.

### Database Schema (ClimateUSHCN.db)

#### **Table: Stations**
| Column        | Description |
|---------------|-------------|
| StationID     | USHCN station identifier |
| GUID          | Internal unique identifier |
| Latitude      | GPS latitude |
| Longitude     | GPS longitude |
| Elevation     | Elevation in meters |
| State         | Two-letter state code |
| Location      | City or locality |
| Component1    | Metadata component |
| Component2    | Metadata component |
| Component3    | Metadata component |
| UTCOffset     | Time zone offset |

#### **Table: Months**
| Column          | Description |
|-----------------|-------------|
| StationID       | Station identifier |
| Year            | Year of reading |
| Month           | Month of reading |
| MeasurementType | tmax / tmin / tavg |
| CentigradeRaw   | Raw temperature (100ths °C) |
| DMFlag          | Data measurement flag |
| QCFlag          | Quality control flag |
| DSFlag          | Data source flag |

#### **Table: Years**
| Column          | Description |
|-----------------|-------------|
| StationID       | Station identifier |
| Year            | Year of reading |
| MeasurementType | tmax / tmin / tavg |
| MaxValue        | Annual maximum |
| MinValue        | Annual minimum |
| AvgValue        | Annual average |
| ValidReadings   | Count of valid monthly readings |

#### **Table: GreaterCounts**
| Column          | Description |
|-----------------|-------------|
| StationID       | Station identifier |
| Year            | Year of reading |
| MeasurementType | tmax / tmin / tavg |
| ThresholdF      | Threshold in °F |
| Count           | Number of months exceeding threshold |

#### **Table: Metadata**
| Column | Description |
|--------|-------------|
| Key    | Metadata key |
| Value  | Metadata value |

---



