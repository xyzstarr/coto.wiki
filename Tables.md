### Table 1: Date Formats


| Column Name | Data Type | Description                                           |
| ----------- | --------- | ----------------------------------------------------- |
| Year        | INT       | The year when the file was generated                  |
| Month       | INT       | The month when the file was generated                 |
| Day         | INT       | The day when the file was generated                   |
| Hour        | INT       | The hour (24-hour format) when the file was generated |
| Minutes     | INT       | The minutes when the file was generated               |
| Seconds     | INT       | The seconds when the file was generated               |

This table stores the date and time format strings for files generated from the sender's system. It includes columns for year, month, day, hour, minutes, and seconds.

### Table 2: File Extensions


| Column Name    | Data Type | Description                                    |
| -------------- | --------- | ---------------------------------------------- |
| Data Type      | VARCHAR   | The type of data submitted                     |
| File Extension | VARCHAR   | The dedicated file extension for the data type |

This table stores the file extensions for each type of data submitted. Each data type has a dedicated file extension, which is case sensitive.

```sql
CREATE TABLE DataFile (
  RoadId VARCHAR(50) NOT NULL,
  LaneCode VARCHAR(5),
  StartKM DECIMAL(6,3) NOT NULL,
  EndKM DECIMAL(6,3),
  DateOfSurvey DATETIME NOT NULL,
  FOREIGN KEY (RoadId) REFERENCES Network(RoadId)
);
```

### Description:

This table includes the base required fields for all data files. The fields include the RoadId, which is a character alphanumeric field with a maximum length of 50 characters and serves as a foreign key referencing the Network table. The LaneCode field is optional and can be left empty if the data does not represent a specific lane. The StartKM field is a numeric decimal field with format 999.999 and must refer to the kilometer position on the "network" record for the specified RoadId. The EndKM field is optional and follows the same format as StartKM. The DateOfSurvey field is a date time field with format YYYYMMDD HH24:MI and is required for all data entries.

```sql
CREATE TABLE TMH_18_Road_Asset_Data (
    id INT PRIMARY KEY,
    condition_index VARCHAR(50),
    test_setup_options VARCHAR(100),
    classification_data VARCHAR(50),
    file_format_details VARCHAR(100),
    pavement_conditions VARCHAR(50),
    naming_conventions VARCHAR(100),
    field_formats VARCHAR(50),
    delimiters VARCHAR(50),
    road_issues VARCHAR(50),
    record_delimiters VARCHAR(50)
);
```

### TMH_18_Road_Asset_Data Table Description

***This table stores various data related to TMH 18 Road Asset Data Electronic Exchange Formats. Here is a detailed description of each column in the table:

- `id` (INT): Unique identifier for each record in the table.
- `condition_index` (VARCHAR): Defines various condition indices like VCI, RCI, MNI, SCI, STCI, FCI, and CCI.
- `test_setup_options` (VARCHAR): Provides test setup options for LIN 5024.
- `classification_data` (VARCHAR): Includes classification data for road R04601.
- `file_format_details` (VARCHAR): Specifies file format details like UTF8, delimiters, and naming conventions.
- `pavement_conditions` (VARCHAR): Describes pavement conditions, roughness, skid resistance, and other road issues.
- `naming_conventions` (VARCHAR): Outlines the file naming convention for data files.
- `field_formats` (VARCHAR): Includes details on field formats, record delimiters, and null fields.
- `delimiters` (VARCHAR): Specifies the use of semicolons as field delimiters and carriage return followed by line feed as record delimiters.
- `road_issues` (VARCHAR): Additional details on road issues that are relevant to asset data management.


### Table 1: General Data File Format
```sql
CREATE TABLE general_data_file_format (
id INT PRIMARY KEY,
file_format TEXT,
utf_encoding TEXT,
record_delimiter TEXT,
field_delimiter TEXT,
null_field TEXT,
header_required TEXT
);
```
### Table Description: General Data File Format


| Column Name      | Data Type | Description                     |
| ---------------- | --------- | ------------------------------- |
| id               | INT       | Primary key                     |
| file_format      | TEXT      | File format                     |
| utf_encoding     | TEXT      | UTF-8 encoding                  |
| record_delimiter | TEXT      | Record delimiter                |
| field_delimiter  | TEXT      | Field delimiter                 |
| null_field       | TEXT      | Handling of null fields         |
| header_required  | TEXT      | Indicates if header is required |

### Table 2: File Naming Convention

```sql
CREATE TABLE file_naming_convention (
id INT PRIMARY KEY,
authority_id TEXT,
road_id TEXT,
date_time TEXT,
data_extension TEXT
);
```
### Table Description: File Naming Convention


| Column Name    | Data Type | Description    |
| -------------- | --------- | -------------- |
| id             | INT       | Primary key    |
| authority_id   | TEXT      | Authority ID   |
| road_id        | TEXT      | Road ID        |
| date_time      | TEXT      | Date and time  |
| data_extension | TEXT      | Data extension |

### Table 3: Road Geometry Data
```sql
CREATE TABLE road_geometry_data (
id INT PRIMARY KEY,
gml_data TEXT,
xsd_data TEXT
);
```
### Table Description: Road Geometry Data


| Column Name | Data Type | Description                          |
| ----------- | --------- | ------------------------------------ |
| id          | INT       | Primary key                          |
| gml_data    | TEXT      | Road geometry data in GML format     |
| xsd_data    | TEXT      | Schema definition file in XSD format |

### Table 4: Road Classification
```sql
CREATE TABLE road_classification (
id INT PRIMARY KEY,
classification TEXT
);
```
### Table Description: Road Classification


| Column Name    | Data Type | Description             |
| -------------- | --------- | ----------------------- |
| id             | INT       | Primary key             |
| classification | TEXT      | Classification of roads |

### Table 5: Lane Definition
```sql
CREATE TABLE lane_definition (
id INT PRIMARY KEY,
lane_description TEXT,
lane_width INT,
number_of_lanes INT
);
```
### Table Description: Lane Definition


| Column Name      | Data Type | Description                         |
| ---------------- | --------- | ----------------------------------- |
| id               | INT       | Primary key                         |
| lane_description | TEXT      | Description of lane                 |
| lane_width       | INT       | Width of lane (in units)            |
| number_of_lanes  | INT       | Number of lanes on the road segment |

### Table 6: Traffic Link Volume
```sql
CREATE TABLE traffic_link_volume (
id INT PRIMARY KEY,
volume INT,
direction TEXT
);
```
### Table Description: Traffic Link Volume


| Column Name | Data Type | Description               |
| ----------- | --------- | ------------------------- |
| id          | INT       | Primary key               |
| volume      | INT       | Traffic volume            |
| direction   | TEXT      | Direction of traffic flow |

### Table 7: Flexible Pavement Surfaced Visual Condition Summary
```sql
CREATE TABLE flexible_pavement_visual_condition (
id INT PRIMARY KEY,
condition_summary TEXT,
surface_condition TEXT
);
```
### Table Description: Flexible Pavement Surfaced Visual Condition Summary


| Column Name       | Data Type | Description                   |
| ----------------- | --------- | ----------------------------- |
| id                | INT       | Primary key                   |
| condition_summary | TEXT      | Visual condition summary      |
| surface_condition | TEXT      | Surface condition of pavement |




### Table 8: Concrete Visual Condition Summary
```sql
CREATE TABLE concrete_visual_condition (
id INT PRIMARY KEY,
condition_summary TEXT,
surface_condition TEXT
);
```
### Table Description: Concrete Visual Condition Summary


| Column Name       | Data Type | Description                   |
| ----------------- | --------- | ----------------------------- |
| id                | INT       | Primary key                   |
| condition_summary | TEXT      | Visual condition summary      |
| surface_condition | TEXT      | Surface condition of concrete |

### Table 9: Block Visual Condition Summary
```sql
CREATE TABLE block_visual_condition (
id INT PRIMARY KEY,
condition_summary TEXT,
surface_condition TEXT
);
```
### Table Description: Block Visual Condition Summary


| Column Name       | Data Type | Description                |
| ----------------- | --------- | -------------------------- |
| id                | INT       | Primary key                |
| condition_summary | TEXT      | Visual condition summary   |
| surface_condition | TEXT      | Surface condition of block |

### Table 10: Unsurfaced Visual Condition Summary
```sql
CREATE TABLE unsurfaced_visual_condition (
id INT PRIMARY KEY,
condition_summary TEXT,
surface_condition TEXT
);
```
### Table Description: Unsurfaced Visual Condition Summary


| Column Name       | Data Type | Description                     |
| ----------------- | --------- | ------------------------------- |
| id                | INT       | Primary key                     |
| condition_summary | TEXT      | Visual condition summary        |
| surface_condition | TEXT      | Surface condition of unsurfaced |

### Table 11: Combined Instrument Data
```sql
CREATE TABLE combined_instrument_data (
id INT PRIMARY KEY,
riding_quality INT,
rutting_data INT,
texture_depth INT
);
```
### Table Description: Combined Instrument Data


| Column Name    | Data Type | Description         |
| -------------- | --------- | ------------------- |
| id             | INT       | Primary key         |
| riding_quality | INT       | Riding quality data |
| rutting_data   | INT       | Rutting data        |
| texture_depth  | INT       | Texture depth data  |

### Table 12: Falling Weight Deflectometer F25
```sql
CREATE TABLE f25_falling_weight_deflectometer (
id INT PRIMARY KEY,
f25_data TEXT
);
```
### Table Description: Falling Weight Deflectometer F25


| Column Name | Data Type | Description                                |
| ----------- | --------- | ------------------------------------------ |
| id          | INT       | Primary key                                |
| f25_data    | TEXT      | Data from Falling Weight Deflectometer F25 |

### Table 13: DataFile
```sql
CREATE TABLE DataFile (
RoadId VARCHAR(50) NOT NULL,
LaneCode VARCHAR(5),
StartKM DECIMAL(6,3) NOT NULL,
EndKM DECIMAL(6,3),
DateOfSurvey DATETIME NOT NULL,
FOREIGN KEY (RoadId) REFERENCES Network(RoadId)
);
```
### Table Description: DataFile


| Column Name  | Data Type    | Description                                      |
| ------------ | ------------ | ------------------------------------------------ |
| RoadId       | VARCHAR(50)  | Unique identifier for the road                   |
| LaneCode     | VARCHAR(5)   | Code representing the lane (optional)            |
| StartKM      | DECIMAL(6,3) | Starting kilometer position on the road          |
| EndKM        | DECIMAL(6,3) | Ending kilometer position on the road (optional) |
| DateOfSurvey | DATETIME     | Date and time of survey                          |

### Table 14: TMH_18_Road_Asset_Data
```sql
CREATE TABLE TMH_18_Road_Asset_Data (
id INT PRIMARY KEY,
condition_index VARCHAR(50),
test_setup_options VARCHAR(100),
classification_data VARCHAR(50),
file_format_details VARCHAR(100),
pavement_conditions VARCHAR(50),
naming_conventions VARCHAR(100),
field_formats VARCHAR(50),
delimiters VARCHAR(50),
road_issues VARCHAR(50),
record_delimiters VARCHAR(50)
);
```
### Table Description: TMH_18_Road_Asset_Data


| Column Name         | Data Type    | Description                                            |
| ------------------- | ------------ | ------------------------------------------------------ |
| id                  | INT          | Primary key                                            |
| condition_index     | VARCHAR(50)  | Condition index (e.g., VCI, RCI)                       |
| test_setup_options  | VARCHAR(100) | Test setup options for LIN 5024                        |
| classification_data | VARCHAR(50)  | Classification data for road R04601                    |
| file_format_details | VARCHAR(100) | File format details (e.g., UTF8, delimiters)           |
| pavement_conditions | VARCHAR(50)  | Pavement conditions (e.g., roughness, skid resistance) |
| naming_conventions  | VARCHAR(100) | File naming conventions                                |
| field_formats       | VARCHAR(50)  | Field formats (e.g., record delimiters)                |
| delimiters          | VARCHAR(50)  | Delimiters used (e.g., semicolons, carriage return)    |
| road_issues         | VARCHAR(50)  | Road issues relevant to asset data management          |
| record_delimiters   | VARCHAR(50)  | Record delimiters (e.g., carriage return)              |


### Table 15: DateFormats
```sql
CREATE TABLE DateFormats (
Year INT NOT NULL,
Month INT NOT NULL,
Day INT NOT NULL,
Hour INT NOT NULL,
Minutes INT NOT NULL,
Seconds INT NOT NULL,
PRIMARY KEY (Year, Month, Day, Hour, Minutes, Seconds)
);
```
### Table Description: DateFormats


| Column Name | Data Type | Description                                           |
| ----------- | --------- | ----------------------------------------------------- |
| Year        | INT       | The year when the file was generated                  |
| Month       | INT       | The month when the file was generated                 |
| Day         | INT       | The day when the file was generated                   |
| Hour        | INT       | The hour (24-hour format) when the file was generated |
| Minutes     | INT       | The minutes when the file was generated               |
| Seconds     | INT       | The seconds when the file was generated               |

### Table 16: FileExtensions
```sql
CREATE TABLE FileExtensions (
DataType VARCHAR(50) NOT NULL,
FileExtension VARCHAR(10) NOT NULL,
PRIMARY KEY (DataType)
);
```
### Table Description: FileExtensions


| Column Name   | Data Type   | Description                                    |
| ------------- | ----------- | ---------------------------------------------- |
| DataType      | VARCHAR(50) | The type of data submitted                     |
| FileExtension | VARCHAR(10) | The dedicated file extension for the data type |

### Table 17: Network
```sql
CREATE TABLE Network (
RoadId VARCHAR(50) PRIMARY KEY,
AuthorityId VARCHAR(5),
Route VARCHAR(100),
RouteSequence INT,
StartKM DECIMAL(6,3),
EndKM DECIMAL(6,3),
StartDate DATE,
EndDate DATE
);
```
### Table Description: Network


| Column Name   | Data Type    | Description                             |
| ------------- | ------------ | --------------------------------------- |
| RoadId        | VARCHAR(50)  | Unique identifier for the road          |
| AuthorityId   | VARCHAR(5)   | Unique identifier for the authority     |
| Route         | VARCHAR(100) | Route identifier                        |
| RouteSequence | INT          | Sequence number for the route           |
| StartKM       | DECIMAL(6,3) | Starting kilometer position on the road |
| EndKM         | DECIMAL(6,3) | Ending kilometer position on the road   |
| StartDate     | DATE         | Start date of the road segment          |
| EndDate       | DATE         | End date of the road segment            |

-- Table 18: Authority
```sql
CREATE TABLE Authority (
AuthorityId VARCHAR(5) PRIMARY KEY,
Description TEXT
);
```
### Table Description: Authority


| Column Name | Data Type  | Description                         |
| ----------- | ---------- | ----------------------------------- |
| AuthorityId | VARCHAR(5) | Unique identifier for the authority |
| Description | TEXT       | Description of the authority        |



### Table 19: SurveyData
```sql
CREATE TABLE SurveyData (
SurveyId INT PRIMARY KEY,
SurveyName VARCHAR(100),
SubmissionDate DATETIME,
AuthorityId VARCHAR(5),
RoadId VARCHAR(50),
DataFileId INT,
FOREIGN KEY (AuthorityId) REFERENCES Authority(AuthorityId),
FOREIGN KEY (RoadId) REFERENCES Network(RoadId),
FOREIGN KEY (DataFileId) REFERENCES DataFile(Id)
);
```
### Table Description: SurveyData


| Column Name    | Data Type    | Description                            |
| -------------- | ------------ | -------------------------------------- |
| SurveyId       | INT          | Unique identifier for the survey       |
| SurveyName     | VARCHAR(100) | Name of the survey                     |
| SubmissionDate | DATETIME     | Date and time of survey submission     |
| AuthorityId    | VARCHAR(5)   | Unique identifier for the authority    |
| RoadId         | VARCHAR(50)  | Unique identifier for the road         |
| DataFileId     | INT          | Foreign key referencing DataFile table |

### Table 20: User
```sql
CREATE TABLE User (
UserId INT PRIMARY KEY,
Username VARCHAR(50) UNIQUE,
Password VARCHAR(100),
Role VARCHAR(20)
);
```
### Table Description: User


| Column Name | Data Type    | Description                                  |
| ----------- | ------------ | -------------------------------------------- |
| UserId      | INT          | Unique identifier for the user               |
| Username    | VARCHAR(50)  | Username for login                           |
| Password    | VARCHAR(100) | Encrypted password for login                 |
| Role        | VARCHAR(20)  | Role of the user (e.g., admin, regular user) |

### Table 21: Survey123Data
```sql
CREATE TABLE Survey123Data (
SurveyId INT PRIMARY KEY,
SurveyName VARCHAR(100),
SubmissionDate DATETIME,
AuthorityId VARCHAR(5),
RoadId VARCHAR(50),
DataFileId INT,
FOREIGN KEY (AuthorityId) REFERENCES Authority(AuthorityId),
FOREIGN KEY (RoadId) REFERENCES Network(RoadId),
FOREIGN KEY (DataFileId) REFERENCES DataFile(Id)
);
```
### Table Description: Survey123Data


| Column Name    | Data Type    | Description                            |
| -------------- | ------------ | -------------------------------------- |
| SurveyId       | INT          | Unique identifier for the survey       |
| SurveyName     | VARCHAR(100) | Name of the survey                     |
| SubmissionDate | DATETIME     | Date and time of survey submission     |
| AuthorityId    | VARCHAR(5)   | Unique identifier for the authority    |
| RoadId         | VARCHAR(50)  | Unique identifier for the road         |
| DataFileId     | INT          | Foreign key referencing DataFile table |


### Table 22: Survey123Form
```sql
CREATE TABLE Survey123Form (
FormId INT PRIMARY KEY,
FormName VARCHAR(100),
Description TEXT,
AuthorityId VARCHAR(5),
RoadId VARCHAR(50),
FOREIGN KEY (AuthorityId) REFERENCES Authority(AuthorityId),
FOREIGN KEY (RoadId) REFERENCES Network(RoadId)
);
```
### Table Description: Survey123Form


| Column Name | Data Type    | Description                              |
| ----------- | ------------ | ---------------------------------------- |
| FormId      | INT          | Unique identifier for the Survey123 form |
| FormName    | VARCHAR(100) | Name of the Survey123 form               |
| Description | TEXT         | Description of the Survey123 form        |
| AuthorityId | VARCHAR(5)   | Unique identifier for the authority      |
| RoadId      | VARCHAR(50)  | Unique identifier for the road           |

### Table 23: Report
```sql
CREATE TABLE Report (
ReportId INT PRIMARY KEY,
ReportName VARCHAR(100),
Description TEXT
);
```
### Table Description: Report


| Column Name | Data Type    | Description                      |
| ----------- | ------------ | -------------------------------- |
| ReportId    | INT          | Unique identifier for the report |
| ReportName  | VARCHAR(100) | Name of the report               |
| Description | TEXT         | Description of the report        |

### Table 24: ReportData
```sql
CREATE TABLE ReportData (
ReportDataId INT PRIMARY KEY,
ReportId INT,
SurveyId INT,
DataFileId INT,
SubmissionDate DATETIME,
FOREIGN KEY (ReportId) REFERENCES Report(ReportId),
FOREIGN KEY (SurveyId) REFERENCES SurveyData(SurveyId),
FOREIGN KEY (DataFileId) REFERENCES DataFile(Id)
);
```
### Table Description: ReportData


| Column Name    | Data Type | Description                              |
| -------------- | --------- | ---------------------------------------- |
| ReportDataId   | INT       | Unique identifier for the report data    |
| ReportId       | INT       | Foreign key referencing Report table     |
| SurveyId       | INT       | Foreign key referencing SurveyData table |
| DataFileId     | INT       | Foreign key referencing DataFile table   |
| SubmissionDate | DATETIME  | Date and time of report data submission  |


### Table 25: AuditTrail
```sql
CREATE TABLE AuditTrail (
AuditId INT PRIMARY KEY,
UserId INT,
Action VARCHAR(100),
Timestamp DATETIME,
FOREIGN KEY (UserId) REFERENCES User(UserId)
);
```
### Table Description: AuditTrail


| Column Name | Data Type    | Description                                 |
| ----------- | ------------ | ------------------------------------------- |
| AuditId     | INT          | Unique identifier for the audit trail entry |
| UserId      | INT          | Foreign key referencing User table          |
| Action      | VARCHAR(100) | Description of the action performed         |
| Timestamp   | DATETIME     | Date and time of the action                 |

### Table 26: UserRole
```sql
CREATE TABLE UserRole (
UserRoleId INT PRIMARY KEY,
UserId INT,
RoleId INT,
FOREIGN KEY (UserId) REFERENCES User(UserId),
FOREIGN KEY (RoleId) REFERENCES Role(RoleId)
);
```
### Table Description: UserRole


| Column Name | Data Type | Description                                    |
| ----------- | --------- | ---------------------------------------------- |
| UserRoleId  | INT       | Unique identifier for the user role assignment |
| UserId      | INT       | Foreign key referencing User table             |
| RoleId      | INT       | Foreign key referencing Role table             |

### Table 27: Role
```sql
CREATE TABLE Role (
RoleId INT PRIMARY KEY,
RoleName VARCHAR(50)
);
```
### Table Description: Role


| Column Name | Data Type   | Description                    |
| ----------- | ----------- | ------------------------------ |
| RoleId      | INT         | Unique identifier for the role |
| RoleName    | VARCHAR(50) | Name of the role               |

### Table 28: BackupLog
```sql
CREATE TABLE BackupLog (
BackupId INT PRIMARY KEY,
BackupDate DATETIME,
FilePath VARCHAR(255)
);
```
### Table Description: BackupLog


| Column Name | Data Type    | Description                                |
| ----------- | ------------ | ------------------------------------------ |
| BackupId    | INT          | Unique identifier for the backup log entry |
| BackupDate  | DATETIME     | Date and time of the backup                |
| FilePath    | VARCHAR(255) | Path to the backup file                    |


### Table 29: SurveyFileLink
```sql
CREATE TABLE SurveyFileLink (
SurveyId INT,
FileId INT,
FOREIGN KEY (SurveyId) REFERENCES SurveyData(SurveyId),
FOREIGN KEY (FileId) REFERENCES DataFile(Id),
PRIMARY KEY (SurveyId, FileId)
);
```sql
### Table Description: SurveyFileLink


| Column Name | Data Type | Description                              |
| ----------- | --------- | ---------------------------------------- |
| SurveyId    | INT       | Foreign key referencing SurveyData table |
| FileId      | INT       | Foreign key referencing DataFile table   |

### Table 30: RoadGeometryFile
```sql
CREATE TABLE RoadGeometryFile (
RoadId VARCHAR(50) PRIMARY KEY,
GMLData TEXT,
XSDData TEXT
);
```
### Table Description: RoadGeometryFile


| Column Name | Data Type   | Description                         |
| ----------- | ----------- | ----------------------------------- |
| RoadId      | VARCHAR(50) | Unique identifier for the road      |
| GMLData     | TEXT        | GML data representing road geometry |
| XSDData     | TEXT        | XSD schema definition for GML data  |

### Table 31: BlockVisualConditionFile
```sql
CREATE TABLE BlockVisualConditionFile (
FileId INT PRIMARY KEY,
ConditionSummary TEXT,
SurfaceCondition TEXT
);
```
### Table Description: BlockVisualConditionFile


| Column Name      | Data Type | Description                                           |
| ---------------- | --------- | ----------------------------------------------------- |
| FileId           | INT       | Unique identifier for the block visual condition file |
| ConditionSummary | TEXT      | Summary of visual condition for block surface         |
| SurfaceCondition | TEXT      | Condition of the block surface                        |

### Table 32: CombinedInstrumentDataFile
```sql
CREATE TABLE CombinedInstrumentDataFile (
FileId INT PRIMARY KEY,
RidingQuality INT,
RuttingData INT,
TextureDepth INT
);
```
### Table Description: CombinedInstrumentDataFile


| Column Name   | Data Type | Description                                             |
| ------------- | --------- | ------------------------------------------------------- |
| FileId        | INT       | Unique identifier for the combined instrument data file |
| RidingQuality | INT       | Riding quality data                                     |
| RuttingData   | INT       | Rutting data                                            |
| TextureDepth  | INT       | Texture depth data                                      |


### Table 33: FallingWeightDeflectometerFile
```sql
CREATE TABLE FallingWeightDeflectometerFile (
FileId INT PRIMARY KEY,
F25Data TEXT
);
```
### Table Description: FallingWeightDeflectometerFile


| Column Name | Data Type | Description                                                       |
| ----------- | --------- | ----------------------------------------------------------------- |
| FileId      | INT       | Unique identifier for the F25 file                                |
| F25Data     | TEXT      | Data collected from Falling Weight Deflectometer (F25) instrument |

### Table 34: FlexiblePavementVisualConditionFile
```sql
CREATE TABLE FlexiblePavementVisualConditionFile (
FileId INT PRIMARY KEY,
ConditionSummary TEXT,
SurfaceCondition TEXT
);
```
### Table Description: FlexiblePavementVisualConditionFile


| Column Name      | Data Type | Description                                                       |
| ---------------- | --------- | ----------------------------------------------------------------- |
| FileId           | INT       | Unique identifier for the flexible pavement visual condition file |
| ConditionSummary | TEXT      | Summary of visual condition for flexible pavement surface         |
| SurfaceCondition | TEXT      | Condition of the flexible pavement surface                        |

### Table 35: ConcreteVisualConditionFile
```sql
CREATE TABLE ConcreteVisualConditionFile (
FileId INT PRIMARY KEY,
ConditionSummary TEXT,
SurfaceCondition TEXT
);
```
### Table Description: ConcreteVisualConditionFile


| Column Name      | Data Type | Description                                              |
| ---------------- | --------- | -------------------------------------------------------- |
| FileId           | INT       | Unique identifier for the concrete visual condition file |
| ConditionSummary | TEXT      | Summary of visual condition for concrete surface         |
| SurfaceCondition | TEXT      | Condition of the concrete surface                        |

### Table 36: UnsurfacedVisualConditionFile
```sql
CREATE TABLE UnsurfacedVisualConditionFile (
FileId INT PRIMARY KEY,
ConditionSummary TEXT,
SurfaceCondition TEXT
);
```
### Table Description: UnsurfacedVisualConditionFile


| Column Name      | Data Type | Description                                                |
| ---------------- | --------- | ---------------------------------------------------------- |
| FileId           | INT       | Unique identifier for the unsurfaced visual condition file |
| ConditionSummary | TEXT      | Summary of visual condition for unsurfaced areas           |
| SurfaceCondition | TEXT      | Condition of the unsurfaced areas                          |


### Table 37: NetworkDefinitionFile
```sql
CREATE TABLE NetworkDefinitionFile (
FileId INT PRIMARY KEY,
AuthorityId VARCHAR(5),
RoadId VARCHAR(50),
Route VARCHAR(100),
RouteSequence INT,
StartKM DECIMAL(6,3),
EndKM DECIMAL(6,3),
StartDate DATETIME,
EndDate DATETIME,
FOREIGN KEY (AuthorityId) REFERENCES Authority(AuthorityId),
FOREIGN KEY (RoadId) REFERENCES Network(RoadId)
);
```
### Table Description: NetworkDefinitionFile


| Column Name   | Data Type    | Description                                       |
| ------------- | ------------ | ------------------------------------------------- |
| FileId        | INT          | Unique identifier for the network definition file |
| AuthorityId   | VARCHAR(5)   | Unique identifier for the authority               |
| RoadId        | VARCHAR(50)  | Unique identifier for the road                    |
| Route         | VARCHAR(100) | Route details                                     |
| RouteSequence | INT          | Sequence of the route                             |
| StartKM       | DECIMAL(6,3) | Start kilometer position on the route             |
| EndKM         | DECIMAL(6,3) | End kilometer position on the route               |
| StartDate     | DATETIME     | Start date of the route definition                |
| EndDate       | DATETIME     | End date of the route definition                  |

### Table 38: Authority
```sql
CREATE TABLE Authority (
AuthorityId VARCHAR(5) PRIMARY KEY,
AuthorityName VARCHAR(100),
UNIQUE(AuthorityName)
);
```
### Table Description: Authority


| Column Name   | Data Type    | Description                         |
| ------------- | ------------ | ----------------------------------- |
| AuthorityId   | VARCHAR(5)   | Unique identifier for the authority |
| AuthorityName | VARCHAR(100) | Name of the authority               |

### Table 39: Network
```sql
CREATE TABLE Network (
RoadId VARCHAR(50) PRIMARY KEY,
RoadName VARCHAR(100),
SegmentInfo VARCHAR(100),
Direction VARCHAR(10),
RISFSAClass VARCHAR(20),
SurfaceType VARCHAR(50)
);
```
### Table Description: Network


| Column Name | Data Type    | Description                                |
| ----------- | ------------ | ------------------------------------------ |
| RoadId      | VARCHAR(50)  | Unique identifier for the road             |
| RoadName    | VARCHAR(100) | Name of the road                           |
| SegmentInfo | VARCHAR(100) | Information about the road segment         |
| Direction   | VARCHAR(10)  | Direction of the road (e.g., north, south) |
| RISFSAClass | VARCHAR(20)  | RISFSA class of the road                   |
| SurfaceType | VARCHAR(50)  | Type of surface (e.g., asphalt, concrete)  |


### Table 43: UserPreferences
```sql
CREATE TABLE UserPreferences (
UserId INT,
PreferenceName VARCHAR(100),
PreferenceValue TEXT,
FOREIGN KEY (UserId) REFERENCES UserData(UserId),
PRIMARY KEY (UserId, PreferenceName)
);
```
### Table Description: UserPreferences


| Column Name     | Data Type    | Description                            |
| --------------- | ------------ | -------------------------------------- |
| UserId          | INT          | Foreign key referencing UserData table |
| PreferenceName  | VARCHAR(100) | Name of the user preference            |
| PreferenceValue | TEXT         | Value of the user preference           |

### Table 44: Report
```sql
CREATE TABLE Report (
ReportId INT PRIMARY KEY,
ReportName VARCHAR(100),
ReportDescription TEXT,
CreationDate DATE,
CreatorId INT,
FOREIGN KEY (CreatorId) REFERENCES UserData(UserId)
);
```
### Table Description: Report


| Column Name       | Data Type    | Description                            |
| ----------------- | ------------ | -------------------------------------- |
| ReportId          | INT          | Unique identifier for the report       |
| ReportName        | VARCHAR(100) | Name of the report                     |
| ReportDescription | TEXT         | Description of the report              |
| CreationDate      | DATE         | Date when the report was created       |
| CreatorId         | INT          | Foreign key referencing UserData table |

### Table 45: ReportAccess
```sql
CREATE TABLE ReportAccess (
ReportId INT,
UserId INT,
AccessLevel VARCHAR(50),
FOREIGN KEY (ReportId) REFERENCES Report(ReportId),
FOREIGN KEY (UserId) REFERENCES UserData(UserId),
PRIMARY KEY (ReportId, UserId)
);
```
### Table Description: ReportAccess


| Column Name | Data Type   | Description                                |
| ----------- | ----------- | ------------------------------------------ |
| ReportId    | INT         | Foreign key referencing Report table       |
| UserId      | INT         | Foreign key referencing UserData table     |
| AccessLevel | VARCHAR(50) | Level of access for the user to the report |
