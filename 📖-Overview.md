🔗 [🏡Home](https://github.com/nicpenning/Power-Nessie/wiki/%F0%9F%8F%A1-Home) | 📖Overview

---

# 💫 This is an overview of what you can do with this project along with more details and use cases for using Power-Nessie.

## 🛠️ Requirements
1. Get Nessus API Keys [Nessus Documentation](https://docs.tenable.com/nessus/Content/GenerateAnAPIKey.htm).
2. Download the latest release from [here](https://github.com/nicpenning/Power-Nessie/releases/latest) and extract to a directory of your choosing.
- Alternatively, to use the latest branch, clone this project to the directory of your choosing: 
```PowerShell
git clone https://github.com/nicpenning/Power-Nessie.git
```
3. Setup Elasticsearch : Step by step instruction 👉🏻 [Option 0](https://github.com/nicpenning/Power-Nessie/wiki/%F0%9F%93%96-Overview#0%EF%B8%8F%E2%83%A3-setup-elasticsearch-and-kibana)
4. Run the Invoke-Power-Nessie.ps1 script supplying required variables for your use case and using the guided options.
5. Watch the Nessus files get downloaded and then ingested into Elasticsearch - Resolve any issues along the way / Ask questions [here](https://github.com/nicpenning/Power-Nessie/discussions).

To fully automate the ingestion on a daily, weekly, or monthly schedule you could create a scheduled task to have the Invoke-Power-Nessie.ps1 script kick off as needed.

## 📃 Options
Invoking this script provides an assortment of menu options you can use for your use case!

```
.\Invoke-Power-Nessie.ps1

PowerShell version 7 detected, great!
No configuration file supplied, using provided command line arguments.
Welcome to the PowerShell script that can export and ingest Nessus scan files into an Elastic stack!
What would you like to do?
0. Setup Elasticsearch and Kibana.
1. Export Nessus files.
2. Ingest a single Nessus file into Elasticsearch (Optional - Patch summarization upon completion).
3. Ingest all Nessus files from a specified directory into Elasticsearch (Optional - Patch summarization upon completion).
4. Export and Ingest Nessus files into Elasticsearch (Optional - Patch summarization upon completion).
5. Purge processed hashes list (Remove list of what files have already been processed).
6. Compare scan data between scans and export results into Elasticsearch (Patch summarization).
7. Export PDF or CSV Report from Kibana dashboard and optionally send via Email (Advanced Options - Copy POST URL).
8. Remove processed scans from local Nessus file download directory (May be used optionally with -Remove_Processed_Scans_By_Days).

Q. Quit

Version 1.5.0
Enter your choice:
```

⚙️This script uses inline variables or a config file. See [Configuration-Priority](https://github.com/nicpenning/Power-Nessie/blob/main/documentation/Configuration-Priority.md) for more details.

### 0️⃣ **Setup Elasticsearch and Kibana.**

Configures your Elastic stack (Elasticsearch & Kibana) to properly ingest and visualize Nessus scan data prior to importing scans. This is a critical first step to ensure your vulnerability data is ready for analysis and reporting.

#### What This Option Does

- **Checks for Elasticsearch and Kibana endpoints and credentials**
- **Imports ingest pipelines** required for parsing Nessus scan data into Elasticsearch
- **Imports index templates** to structure vulnerability data for efficient storage and retrieval
- **Imports saved objects:** dashboards, data views, and other visualizations into Kibana
- **Creates an Elasticsearch API key** for secure Nessus data ingestion

#### Variables Available for Option 0

| Variable Name        | Default Value                    | Description                                                         |
|----------------------|----------------------------------|---------------------------------------------------------------------|
| **Elasticsearch_URL**| `"https://127.0.0.1:9200"`       | URL for your Elasticsearch instance                                 |
| **Kibana_URL**       | `"https://127.0.0.1:5601"`       | URL for your Kibana instance                                        |

#### Default Values Example

```powershell
.\Invoke-PowerNessie.ps1 -Elasticsearch_URL "https://127.0.0.1:9200" -Kibana_URL "https://127.0.0.1:5601"
```

#### 📝 Use Case

**Configure Elastic stack for a cluster hosted at `my-elastic-instance.local`:**

```powershell
.\Invoke-PowerNessie.ps1 -Elasticsearch_URL "https://my-elastic-instance.local:9200" -Kibana_URL "https://my-elastic-instance.local:5601"
```

#### Using a Configuration File
You can also use a JSON configuration file to set all the variables at once:

**configuration.json**

```json
{
    "Elasticsearch_URL" : "https://my-elastic-instance.local:9200",
    "Kibana_URL" : "https://my-elastic-instance.local:5601"
}
```

Then run:

```powershell
.\Invoke-PowerNessie.ps1 -Configuration_File_Path "configuration.json"
```

- You must have a running Elastic stack (Elasticsearch & Kibana). If you don’t have one, [download Elastic here](https://www.elastic.co/downloads/).
- This step imports all necessary ingest pipelines, index templates, and saved Kibana objects so that Nessus scan files can be visualized and analyzed.
- The Elasticsearch API key generated here is used for secure data ingestion in subsequent steps.
- Supports both direct argument passing and configuration via JSON file.

Use Option 0 to prepare your Elastic environment for Nessus vulnerability data ingestion and visualization. This step is required before importing any scans!

---

### 1️⃣ **Export Nessus Files.**

Automates the extraction of Nessus scan files from your Nessus scanner and moves them to a local directory for further processing or archival. Optionally, the exported scans can be moved to an archive folder within Nessus.

#### What This Option Does

- Connects to your Nessus scanner via API using provided credentials.
- Locates scans in the specified Nessus folder (default: "My Scans").
- Downloads scan files (in `.nessus` format) to your chosen local directory.
- Optionally moves scans to an archive folder within Nessus after export.
- Supports exporting scans from today, a specific date, or all scan history.
- Customizes scan file names for uniqueness (helpful for multi-scanner environments).

Note: The archive feature only works when the Nessus_Archive_Folder_Name (destination folder) variable or config file option is configured, otherwise, scans won't move in the Nessus Web UI. Not configuring the Nessus_Archive_Folder_Name is ideal for those that run re-occurring scans and are not constantly creating new scans.

#### Variables Available for Option 1

| Variable Name                                   | Default Value                        | Description                                                                                                                  |
|-------------------------------------------------|--------------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| **Nessus_URL**                                  | `"https://127.0.0.1:8834"`           | Nessus scanner API endpoint URL.                                                                                             |
| **Nessus_File_Download_Location**               | `"Nessus_Exports"`                   | Local directory for saving exported Nessus files.                                                                            |
| **Nessus_Access_Key**                           | `$null`                              | Nessus API access key.                                                                                                       |
| **Nessus_Secret_Key**                           | `$null`                              | Nessus API secret key.                                                                                                       |
| **Nessus_Source_Folder_Name**                   | `"My Scans"`                         | Nessus folder containing scans to export.                                                                                    |
| **Nessus_Archive_Folder_Name**                  | `$null`                              | Nessus folder to move scans for archival after export. If not set, scans are not moved.                                      |
| **Nessus_Export_Scans_From_Today**              | `$null`                              | Set to `"true"` to export only scans from today.                                                                             |
| **Nessus_Export_Day**                           | `$null`                              | Specify a date (`MM/DD/YYYY`) to export scans from that day.                                                                 |
| **Nessus_Export_Custom_Extended_File_Name_Attribute** | `$null`                        | String appended to exported filenames for uniqueness (e.g., `"_scanner1"`).                                                  |
| **Nessus_Export_All_Scan_History**              | `$null`                              | Set to `"true"` to export all scan history, not just the latest scan.                                                        |
| **Configuration_File_Path**                     | `$null`                              | Optional path to a JSON configuration file to load all variables.                                                            |

#### Default Values Example

```powershell
.\Invoke-PowerNessie.ps1 `
  -Nessus_URL "https://127.0.0.1:8834" `
  -Nessus_File_Download_Location "Nessus_Exports" `
  -Nessus_Access_Key "<YourAccessKey>" `
  -Nessus_Secret_Key "<YourSecretKey>" `
  -Nessus_Source_Folder_Name "My Scans"
```

#### 📝 Use Cases

**Export all scans from the "My Scans" folder to a custom directory and append a scanner ID to each filename for a multi-scanner environment:**

```powershell
.\Invoke-PowerNessie.ps1 `
  -Nessus_URL "https://scanner1.local:8834" `
  -Nessus_File_Download_Location "D:\NessusExports" `
  -Nessus_Access_Key "<YourAccessKey>" `
  -Nessus_Secret_Key "<YourSecretKey>" `
  -Nessus_Source_Folder_Name "My Scans" `
  -Nessus_Export_Custom_Extended_File_Name_Attribute "_scanner1"
```

**Export only today's scans and move them to an archive folder in Nessus after export:**

```powershell
.\Invoke-PowerNessie.ps1 `
  -Nessus_URL "https://scanner2.company.com:8834" `
  -Nessus_File_Download_Location "C:\NessusToday" `
  -Nessus_Access_Key "<YourAccessKey>" `
  -Nessus_Secret_Key "<YourSecretKey>" `
  -Nessus_Source_Folder_Name "My Scans" `
  -Nessus_Archive_Folder_Name "Archive-Ingested" `
  -Nessus_Export_Scans_From_Today "true"
```

**Export scans for a specific date:**

```powershell
.\Invoke-PowerNessie.ps1 `
  -Nessus_Export_Day "11/07/2023" `
  -Nessus_Access_Key "<YourAccessKey>" `
  -Nessus_Secret_Key "<YourSecretKey>"
```

#### Using a Configuration File
You can also use a JSON configuration file to set all the variables at once:

**configuration.json**
```json
{
    "Nessus_URL": "https://scanner1.local:8834",
    "Nessus_File_Download_Location": "D:\\NessusExports",
    "Nessus_Access_Key": "<YourAccessKey>",
    "Nessus_Secret_Key": "<YourSecretKey>",
    "Nessus_Source_Folder_Name": "My Scans",
    "Nessus_Archive_Folder_Name": "Archive-Ingested",
    "Nessus_Export_Custom_Extended_File_Name_Attribute": "_scanner1"
}
```

Run the script:

```powershell
.\Invoke-PowerNessie.ps1 -Configuration_File_Path "configuration.json"
```

- You must provide valid Nessus API keys for authentication.
- Exported files use a timestamp and scan name for easy identification.
- If an archive folder is specified, exported scans are moved in the Nessus UI for better organization.
- Supports batch export of all scan history or targeted exports by date.
- Designed for integration with later ingest and automation steps in the Elastic stack workflow.

Use Option 1 to streamline Nessus scan exports for compliance, vulnerability management, or integration with automated ingest pipelines.

---

### 2️⃣ **Ingest a Single Nessus File into Elasticsearch (Optional - Patch Summarization upon Completion)**

Imports a single Nessus `.nessus` XML file into your Elasticsearch cluster, making vulnerability data immediately searchable and visualizable in Kibana. Optionally, you can enable Patch Summarization to compare scan results and highlight remediated vulnerabilities.

#### What This Option Does

- **Parses a specified Nessus XML file**
- **Bulk imports parsed vulnerability data into Elasticsearch**
- **Uses your configured Elasticsearch index and API key for secure ingest**
- **(Optional) Performs Patch Summarization** to compare scan data against historical scans and summarize changes

#### Variables Available for Option 2

| Variable Name                         | Default Value                          | Description                                                                                         |
|---------------------------------------|----------------------------------------|-----------------------------------------------------------------------------------------------------|
| **Nessus_XML_File**                   | (none)                                 | Path to the Nessus XML file to ingest.                                                              |
| **Elasticsearch_URL**                 | `"https://127.0.0.1:9200"`             | URL for your Elasticsearch instance.                                                                |
| **Elasticsearch_Index_Name**          | `"logs-nessus.vulnerability"`          | Elasticsearch index to store Nessus scan results.                                                   |
| **Elasticsearch_Api_Key**             | `$null`                                | Elasticsearch API key for authentication.                                                           |
| **Elasticsearch_Custom_Authentication_Header** | `"ApiKey"`                    | Custom text for the Elasticsearch authentication header (e.g., `"Bearer"` for SearchGuard).         |
| **Execute_Patch_Summarization**       | `"false"`                              | Set to `"true"` to enable Patch Summarization after ingest.                                         |
| **Nessus_Base_Comparison_Scan_Date**  | `$null`                                | Date(s) for historical scans to compare against, e.g., `@("3/5/2024","3/6/2024")`.                 |
| **Look_Back_Time_In_Days**            | `7`                                    | Number of days to look back for comparison.                                                         |
| **Look_Back_Iterations**              | `3`                                    | Number of iterations to look back for hosts not found in first lookback.                            |
| **Elasticsearch_Scan_Filter**         | `$null`                                | Array of scan names to include/exclude in Patch Summarization.                                      |
| **Elasticsearch_Scan_Filter_Type**    | `"include"`                            | Set to `"include"` or `"exclude"` for scan filtering.                                               |
| **Remote_Elasticsearch_URL**          | `$null`                                | Optional: URL for remote Elasticsearch cluster for summary results.                                 |
| **Remote_Elasticsearch_Index_Name**   | `$null`                                | Optional: Index name for remote cluster summary results.                                            |
| **Remote_Elasticsearch_Api_Key**      | `$null`                                | Optional: API key for remote cluster summary ingest.                                                |
| **Remote_Elasticsearch_Custom_Authentication_Header** | `"ApiKey"`                  | Custom text for remote Elasticsearch authentication header.                                         |
| **Configuration_File_Path**           | `$null`                                | Optional path to a JSON configuration file.                                                         |

#### Default Values Example

```powershell
.\Invoke-PowerNessie.ps1 `
  -Nessus_XML_File "C:\NessusExports\scan1.nessus" `
  -Elasticsearch_URL "https://127.0.0.1:9200" `
  -Elasticsearch_Index_Name "logs-nessus.vulnerability" `
  -Elasticsearch_Api_Key "<YourApiKey>"
```

#### 📝 Use Cases

**Ingest a scan file with default settings:**

```powershell
.\Invoke-PowerNessie.ps1 `
  -Nessus_XML_File "C:\NessusExports\scan1.nessus" `
  -Elasticsearch_Api_Key "<YourApiKey>"
```

**Ingest a scan file and run Patch Summarization comparing to a specific week in the past:**

```powershell
.\Invoke-PowerNessie.ps1 `
  -Nessus_XML_File "C:\NessusExports\scan1.nessus" `
  -Elasticsearch_Api_Key "<YourApiKey>" `
  -Execute_Patch_Summarization "true" `
  -Nessus_Base_Comparison_Scan_Date "03/15/2024" `
  -Look_Back_Time_In_Days 7
```

**Filter Patch Summarization to only include selected scan names:**

```powershell
.\Invoke-PowerNessie.ps1 `
  -Nessus_XML_File "C:\NessusExports\scan1.nessus" `
  -Elasticsearch_Api_Key "<YourApiKey>" `
  -Execute_Patch_Summarization "true" `
  -Elasticsearch_Scan_Filter @("scan1","scan2") `
  -Elasticsearch_Scan_Filter_Type "include"
```

#### Using a Configuration File
You can also use a JSON configuration file to set all the variables at once:

**configuration.json**
```json
{
    "Nessus_XML_File": "C:\\NessusExports\\scan1.nessus",
    "Elasticsearch_URL": "https://my-elastic-instance.local:9200",
    "Elasticsearch_Index_Name": "logs-nessus.vulnerability",
    "Elasticsearch_Api_Key": "<YourApiKey>",
    "Execute_Patch_Summarization": "true",
    "Nessus_Base_Comparison_Scan_Date": ["03/15/2024"],
    "Look_Back_Time_In_Days": 7,
    "Elasticsearch_Scan_Filter": ["scan1", "scan2"],
    "Elasticsearch_Scan_Filter_Type": "include"
}
```

Run the script:

```powershell
.\Invoke-PowerNessie.ps1 -Configuration_File_Path "configuration.json"
```

- You must provide a valid Nessus XML file and Elasticsearch API key.
- Patch Summarization is optional but powerful for tracking remediated vulnerabilities and scan changes.
- Supports both direct argument passing and configuration via JSON file.
- Remote cluster options make it easy to send summary results to a different Elasticsearch instance.

Use Option 2 to quickly ingest a single Nessus scan into Elasticsearch, with optional Patch Summarization to highlight vulnerability remediation and scan changes over time.

---

### 3️⃣ **Ingest All Nessus Files from a Specified Directory into Elasticsearch (Optional - Patch Summarization upon Completion)**

Automates the bulk ingestion of all unprocessed Nessus `.nessus` files from a specified directory into your Elasticsearch cluster. This enables efficient, repeatable import of vulnerability data for analysis in Kibana. Optionally, you can enable Patch Summarization to compare scan results and highlight remediated vulnerabilities.

#### What This Option Does

- **Looks in a specified local directory** for all Nessus files (`*.nessus`) not yet ingested
- **Checks a hash list** to avoid reprocessing files already imported
- **Bulk imports parsed vulnerability data into Elasticsearch**
- **Renames processed files** to indicate successful ingestion (adds `.processed` extension)
- **Records ingestion durations** for performance tracking
- **(Optional) Performs Patch Summarization** after ingest to compare with previous scans and summarize changes

#### Variables Available for Option 3

| Variable Name                         | Default Value                          | Description                                                                                         |
|---------------------------------------|----------------------------------------|-----------------------------------------------------------------------------------------------------|
| **Nessus_File_Download_Location**     | `"Nessus_Exports"`                     | Directory containing Nessus files to ingest.                                                        |
| **Elasticsearch_URL**                 | `"https://127.0.0.1:9200"`             | URL for your Elasticsearch instance.                                                                |
| **Elasticsearch_Index_Name**          | `"logs-nessus.vulnerability"`          | Elasticsearch index to store Nessus scan results.                                                   |
| **Elasticsearch_Api_Key**             | `$null`                                | Elasticsearch API key for authentication.                                                           |
| **Elasticsearch_Custom_Authentication_Header** | `"ApiKey"`                    | Custom text for the Elasticsearch authentication header (e.g., `"Bearer"` for SearchGuard).         |
| **Execute_Patch_Summarization**       | `"false"`                              | Set to `"true"` to enable Patch Summarization after ingest.                                         |
| **Nessus_Base_Comparison_Scan_Date**  | `$null`                                | Date(s) for historical scans to compare against, e.g., `@("3/5/2024","3/6/2024")`.                 |
| **Look_Back_Time_In_Days**            | `7`                                    | Number of days to look back for comparison.                                                         |
| **Look_Back_Iterations**              | `3`                                    | Number of iterations to look back for hosts not found in first lookback.                            |
| **Elasticsearch_Scan_Filter**         | `$null`                                | Array of scan names to include/exclude in Patch Summarization.                                      |
| **Elasticsearch_Scan_Filter_Type**    | `"include"`                            | Set to `"include"` or `"exclude"` for scan filtering.                                               |
| **Remote_Elasticsearch_URL**          | `$null`                                | Optional: URL for remote Elasticsearch cluster for summary results.                                 |
| **Remote_Elasticsearch_Index_Name**   | `$null`                                | Optional: Index name for remote cluster summary results.                                            |
| **Remote_Elasticsearch_Api_Key**      | `$null`                                | Optional: API key for remote cluster summary ingest.                                                |
| **Remote_Elasticsearch_Custom_Authentication_Header** | `"ApiKey"`                  | Custom text for remote Elasticsearch authentication header.                                         |
| **Configuration_File_Path**           | `$null`                                | Optional path to a JSON configuration file.                                                         |
| **Remove_Processed_Scans_By_Days**    | `$null`                                | Optionally remove `.processed` scans by file write time. Set to `0` removes all, `1` keeps last day.|

#### Default Values Example

```powershell
.\Invoke-PowerNessie.ps1 `
  -Nessus_File_Download_Location "Nessus_Exports" `
  -Elasticsearch_URL "https://127.0.0.1:9200" `
  -Elasticsearch_Index_Name "logs-nessus.vulnerability" `
  -Elasticsearch_Api_Key "<YourApiKey>"
```

#### 📝 Use Cases

**Bulk ingest all Nessus files from a custom directory:**

```powershell
.\Invoke-PowerNessie.ps1 `
  -Nessus_File_Download_Location "D:\NessusExports" `
  -Elasticsearch_URL "https://my-elastic-instance.local:9200" `
  -Elasticsearch_Index_Name "logs-nessus.vulnerability" `
  -Elasticsearch_Api_Key "<YourApiKey>"
```

**Bulk ingest and run Patch Summarization comparing to a specific week in the past:**

```powershell
.\Invoke-PowerNessie.ps1 `
  -Nessus_File_Download_Location "D:\NessusExports" `
  -Elasticsearch_Api_Key "<YourApiKey>" `
  -Execute_Patch_Summarization "true" `
  -Nessus_Base_Comparison_Scan_Date "03/15/2024" `
  -Look_Back_Time_In_Days 7
```

**Remove all `.processed` scans after ingest:**

```powershell
.\Invoke-PowerNessie.ps1 `
  -Nessus_File_Download_Location "D:\NessusExports" `
  -Elasticsearch_Api_Key "<YourApiKey>" `
  -Remove_Processed_Scans_By_Days 0
```

#### Using a Configuration File

You can also use a JSON configuration file to set all the variables at once:

**configuration.json**
```json
{
    "Nessus_File_Download_Location": "D:\\NessusExports",
    "Elasticsearch_URL": "https://my-elastic-instance.local:9200",
    "Elasticsearch_Index_Name": "logs-nessus.vulnerability",
    "Elasticsearch_Api_Key": "<YourApiKey>",
    "Execute_Patch_Summarization": "true",
    "Nessus_Base_Comparison_Scan_Date": ["03/15/2024"],
    "Look_Back_Time_In_Days": 7,
    "Remove_Processed_Scans_By_Days": 0
}
```

Run the script:

```powershell
.\Invoke-PowerNessie.ps1 -Configuration_File_Path "configuration.json"
```

- Only unprocessed files (`*.nessus` not listed in the hash file) are ingested.
- Ingestion is tracked and `.nessus` files are renamed to `.processed` upon completion.
- Patch Summarization is optional and powerful for tracking remediated vulnerabilities and scan changes.
- Supports cleanup of processed files based on age for disk management.
- Remote cluster options make it easy to send summary results to a different Elasticsearch instance.
- Supports both direct CLI argument passing and configuration via JSON file.

**Differences from Options 0, 1, and 2:**

- **Processes multiple files** in a directory, not just one (Option 2) or export from Nessus (Option 1).
- **Uses a hash list and file renaming** to prevent duplicate ingest and track processed files.
- **Remove_Processed_Scans_By_Days** allows for automated cleanup of old scan files.

Use Option 3 to efficiently ingest batches of Nessus files into Elasticsearch, perform Patch Summarization, and automate cleanup for continuous vulnerability management.

---

### 4️⃣ **Export and Ingest Nessus Files into Elasticsearch (Optional - Patch Summarization upon Completion)**

Performs a full end-to-end workflow by **exporting Nessus scan files from your Nessus scanner**, saving them locally, and then **ingesting them into Elasticsearch** for analysis and visualization. Optionally, Patch Summarization can be enabled to compare scan results and highlight remediated vulnerabilities in the ingested data.

#### What This Option Does

- **Connects to your Nessus scanner via API using provided credentials**
- **Exports scan files** from the specified Nessus folder (default: "My Scans") to a local directory
- **Optionally moves scans to an archive folder** within Nessus after export
- **Ingests all exported Nessus files** into Elasticsearch (bulk import)
- **Renames processed files** with `.processed` extension to track completed ingestion
- **Records ingestion durations** for performance tracking
- **(Optional) Performs Patch Summarization** after ingest to compare with previous scans and summarize changes

#### Variables Available for Option 4

| Variable Name                                   | Default Value                        | Description                                                                                                                  |
|-------------------------------------------------|--------------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| **Nessus_URL**                                  | `"https://127.0.0.1:8834"`           | Nessus scanner API endpoint URL.                                                                                             |
| **Nessus_File_Download_Location**               | `"Nessus_Exports"`                   | Local directory for saving exported Nessus files and ingest source.                                                          |
| **Nessus_Access_Key**                           | `$null`                              | Nessus API access key.                                                                                                       |
| **Nessus_Secret_Key**                           | `$null`                              | Nessus API secret key.                                                                                                       |
| **Nessus_Source_Folder_Name**                   | `"My Scans"`                         | Nessus folder containing scans to export.                                                                                    |
| **Nessus_Archive_Folder_Name**                  | `$null`                              | Nessus folder to move scans for archival after export. If not set, scans are not moved.                                      |
| **Nessus_Export_Scans_From_Today**              | `$null`                              | Set to `"true"` to export only scans from today.                                                                             |
| **Nessus_Export_Day**                           | `$null`                              | Specify a date (`MM/DD/YYYY`) to export scans from that day.                                                                 |
| **Nessus_Export_Custom_Extended_File_Name_Attribute** | `$null`                        | String appended to exported filenames for uniqueness (e.g., `"_scanner1"`).                                                  |
| **Nessus_Export_All_Scan_History**              | `$null`                              | Set to `"true"` to export all scan history, not just the latest scan.                                                        |
| **Elasticsearch_URL**                           | `"https://127.0.0.1:9200"`           | URL for your Elasticsearch instance.                                                                                        |
| **Elasticsearch_Index_Name**                    | `"logs-nessus.vulnerability"`        | Elasticsearch index to store Nessus scan results.                                                                            |
| **Elasticsearch_Api_Key**                       | `$null`                              | Elasticsearch API key for authentication.                                                                                    |
| **Elasticsearch_Custom_Authentication_Header**   | `"ApiKey"`                           | Custom text for the Elasticsearch authentication header (e.g., `"Bearer"` for SearchGuard).                                  |
| **Execute_Patch_Summarization**                 | `"false"`                            | Set to `"true"` to enable Patch Summarization after ingest.                                                                 |
| **Nessus_Base_Comparison_Scan_Date**            | `$null`                              | Date(s) for historical scans to compare against, e.g., `@("3/5/2024","3/6/2024")`.                                          |
| **Look_Back_Time_In_Days**                      | `7`                                  | Number of days to look back for comparison.                                                                                  |
| **Look_Back_Iterations**                        | `3`                                  | Number of iterations to look back for hosts not found in first lookback.                                                     |
| **Elasticsearch_Scan_Filter**                   | `$null`                              | Array of scan names to include/exclude in Patch Summarization.                                                              |
| **Elasticsearch_Scan_Filter_Type**              | `"include"`                          | Set to `"include"` or `"exclude"` for scan filtering.                                                                       |
| **Remote_Elasticsearch_URL**                    | `$null`                              | Optional: URL for remote Elasticsearch cluster for summary results.                                                          |
| **Remote_Elasticsearch_Index_Name**             | `$null`                              | Optional: Index name for remote cluster summary results.                                                                     |
| **Remote_Elasticsearch_Api_Key**                | `$null`                              | Optional: API key for remote cluster summary ingest.                                                                         |
| **Remote_Elasticsearch_Custom_Authentication_Header** | `"ApiKey"`                    | Custom text for remote Elasticsearch authentication header.                                                                  |
| **Configuration_File_Path**                     | `$null`                              | Optional path to a JSON configuration file to load all variables.                                                            |
| **Remove_Processed_Scans_By_Days**              | `$null`                              | Optionally remove `.processed` scans by file write time. Set to `0` removes all, `1` keeps last day.                        |

#### Default Values Example

```powershell
.\Invoke-PowerNessie.ps1 `
  -Nessus_URL "https://127.0.0.1:8834" `
  -Nessus_File_Download_Location "Nessus_Exports" `
  -Nessus_Access_Key "<YourAccessKey>" `
  -Nessus_Secret_Key "<YourSecretKey>" `
  -Nessus_Source_Folder_Name "My Scans" `
  -Elasticsearch_URL "https://127.0.0.1:9200" `
  -Elasticsearch_Index_Name "logs-nessus.vulnerability" `
  -Elasticsearch_Api_Key "<YourApiKey>"
```

#### 📝 Use Cases

**Export all scans from Nessus and ingest them into Elasticsearch, appending a scanner ID to each filename:**

```powershell
.\Invoke-PowerNessie.ps1 `
  -Nessus_URL "https://scanner1.local:8834" `
  -Nessus_File_Download_Location "D:\NessusExports" `
  -Nessus_Access_Key "<YourAccessKey>" `
  -Nessus_Secret_Key "<YourSecretKey>" `
  -Nessus_Source_Folder_Name "My Scans" `
  -Nessus_Export_Custom_Extended_File_Name_Attribute "_scanner1" `
  -Elasticsearch_URL "https://my-elastic-instance.local:9200" `
  -Elasticsearch_Index_Name "logs-nessus.vulnerability" `
  -Elasticsearch_Api_Key "<YourApiKey>"
```

**Export only today's scans and ingest, moving them to an archive folder in Nessus after export:**

```powershell
.\Invoke-PowerNessie.ps1 `
  -Nessus_URL "https://scanner2.company.com:8834" `
  -Nessus_File_Download_Location "C:\NessusToday" `
  -Nessus_Access_Key "<YourAccessKey>" `
  -Nessus_Secret_Key "<YourSecretKey>" `
  -Nessus_Source_Folder_Name "My Scans" `
  -Nessus_Archive_Folder_Name "Archive-Ingested" `
  -Nessus_Export_Scans_From_Today "true" `
  -Elasticsearch_URL "https://my-elastic-instance.local:9200" `
  -Elasticsearch_Index_Name "logs-nessus.vulnerability" `
  -Elasticsearch_Api_Key "<YourApiKey>"
```

**Run Patch Summarization after export and ingest:**

```powershell
.\Invoke-PowerNessie.ps1 `
  -Nessus_URL "https://127.0.0.1:8834" `
  -Nessus_File_Download_Location "Nessus_Exports" `
  -Nessus_Access_Key "<YourAccessKey>" `
  -Nessus_Secret_Key "<YourSecretKey>" `
  -Elasticsearch_Api_Key "<YourApiKey>" `
  -Execute_Patch_Summarization "true" `
  -Nessus_Base_Comparison_Scan_Date "03/15/2024" `
  -Look_Back_Time_In_Days 7
```

#### Using a Configuration File

You can also use a JSON configuration file to set all the variables at once:

**configuration.json**
```json
{
    "Nessus_URL": "https://scanner1.local:8834",
    "Nessus_File_Download_Location": "D:\\NessusExports",
    "Nessus_Access_Key": "<YourAccessKey>",
    "Nessus_Secret_Key": "<YourSecretKey>",
    "Nessus_Source_Folder_Name": "My Scans",
    "Nessus_Archive_Folder_Name": "Archive-Ingested",
    "Nessus_Export_Custom_Extended_File_Name_Attribute": "_scanner1",
    "Elasticsearch_URL": "https://my-elastic-instance.local:9200",
    "Elasticsearch_Index_Name": "logs-nessus.vulnerability",
    "Elasticsearch_Api_Key": "<YourApiKey>",
    "Execute_Patch_Summarization": "true",
    "Nessus_Base_Comparison_Scan_Date": ["03/15/2024"],
    "Look_Back_Time_In_Days": 7,
    "Remove_Processed_Scans_By_Days": 0
}
```

Run the script:

```powershell
.\Invoke-PowerNessie.ps1 -Configuration_File_Path "configuration.json"
```

- Provides full-cycle Nessus scan export and ingest automation.
- Ensures only new scans are ingested by renaming processed files and tracking with hash lists.
- Patch Summarization is optional and powerful for tracking remediated vulnerabilities and scan changes.
- Supports cleanup of processed files based on age for disk management.
- Remote cluster options make it easy to send summary results to a different Elasticsearch instance.
- Supports both direct CLI argument passing and configuration via JSON file.

**Differences from Options 0, 1, 2, and 3:**

- **Combines both export and ingest** steps for a complete automation workflow.
- **Handles full batch operations:** export, ingest, track, rename, and summarize.
- **Ideal for scheduled or repeated Nessus scan workflows** where both export and ingest are required.

Use Option 4 for a seamless, automated workflow to export Nessus scans and import them into Elasticsearch, with optional Patch Summarization for vulnerability management and compliance tracking.

---

### 5️⃣ **Purge Processed Hashes List**

Removes the list of hashes that track which Nessus files have already been ingested by Power-Nessie. This "reset" option enables reprocessing and re-ingesting of previously imported `.nessus` files during future runs, making it useful for troubleshooting, testing, or intentionally reloading scan data.

#### What This Option Does

- **Deletes the `ProcessedHashes.txt` file** in your configured Nessus file download directory.
- The next ingestion run will treat all existing `.nessus` files as "new" and process them again.
- Useful for scenarios where you need to re-ingest all scans, such as index resets, ingestion troubleshooting, or changing index mapping in Elasticsearch.

#### Variables Available for Option 5

| Variable Name                         | Default Value           | Description                                                  |
|---------------------------------------|-------------------------|--------------------------------------------------------------|
| **Nessus_File_Download_Location**     | `"Nessus_Exports"`      | Directory containing Nessus files and the `ProcessedHashes.txt` file. |
| **Configuration_File_Path**           | `$null`                 | Optional path to a JSON configuration file.                  |

*Note: Most users will not need to specify variables unless using a custom directory or config file.*

#### Default Values Example

```powershell
.\Invoke-PowerNessie.ps1 -Option_Selected 5
```

Or, specifying a custom location:

```powershell
.\Invoke-PowerNessie.ps1 -Option_Selected 5 -Nessus_File_Download_Location "D:\NessusExports"
```

#### 📝 Use Case

**Reset processed hashes to allow re-ingestion of all scans:**

```powershell
.\Invoke-PowerNessie.ps1 -Option_Selected 5
```

**Using a configuration file:**

You can also use a JSON configuration file to set all the variables at once:

**configuration.json**
```json
{
    "Nessus_File_Download_Location": "D:\\NessusExports"
}
```

Run the script:

```powershell
.\Invoke-PowerNessie.ps1 -Option_Selected 5 -Configuration_File_Path "configuration.json"
```

- After running Option 5, all `.nessus` files in the download location will be eligible for re-ingestion.
- Use with caution: re-ingesting scans may result in duplicated data in Elasticsearch if not handled appropriately.
- No effect on archived scans, index templates, or Elasticsearch — only the tracking file is removed.

**Differences from Other Options:**

- **Does not export or ingest scan files.**
- **Does not interact with Elasticsearch or Nessus directly.**
- **Simply removes tracking of processed files to enable reprocessing.**

Use Option 5 to reset your Power-Nessie ingestion state, allowing you to reprocess all scan files in your download directory.

---

### 6️⃣ **Compare Scan Data Between Scans and Export Results into Elasticsearch (Patch Summarization)**

Compares vulnerability data between two or more Nessus scans and exports the results into Elasticsearch. This option is designed for **Patch Summarization** — providing a clear summary of what vulnerabilities have been remediated, newly discovered, or changed between scan periods.

#### What This Option Does

- **Compares Nessus scan data** using selected historical scan dates and look-back parameters.
- **Summarizes changes in vulnerabilities** (new, remediated, persistent) between scans.
- **Exports summarized results** into a dedicated summary index in Elasticsearch (e.g., `logs-nessus.vulnerability-summary`).
- **Supports custom filtering** for scan names and types (include/exclude).
- **Supports remote Elasticsearch ingest** for summary results.

#### Variables Available for Option 6

| Variable Name                                 | Default Value                                | Description                                                                                               |
|-----------------------------------------------|----------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| **Elasticsearch_URL**                         | `"https://127.0.0.1:9200"`                   | URL for your Elasticsearch instance.                                                                      |
| **Elasticsearch_Index_Name**                  | `"logs-nessus.vulnerability"`                | Primary index for Nessus vulnerability data.                                                              |
| **Elasticsearch_Api_Key**                     | `$null`                                      | Elasticsearch API key for authentication.                                                                 |
| **Elasticsearch_Custom_Authentication_Header**| `"ApiKey"`                                   | Custom text for the Elasticsearch authentication header (e.g., `"Bearer"` for SearchGuard).               |
| **Remote_Elasticsearch_URL**                  | `$null`                                      | Optional: URL for remote Elasticsearch cluster to send summary results.                                   |
| **Remote_Elasticsearch_Index_Name**           | `"logs-nessus.vulnerability-summary"`         | Optional: Index name for remote cluster summary results.                                                  |
| **Remote_Elasticsearch_Api_Key**              | `$null`                                      | Optional: API key for remote cluster summary ingest.                                                      |
| **Remote_Elasticsearch_Custom_Authentication_Header** | `"ApiKey"`                          | Custom text for remote Elasticsearch authentication header.                                               |
| **Nessus_Base_Comparison_Scan_Date**          | (none)                                       | Date(s) for base scan(s) to compare against, e.g., `@("3/5/2024","3/6/2024")`.                           |
| **Look_Back_Time_In_Days**                    | `7`                                          | Number of days to look back for comparison.                                                               |
| **Look_Back_Iterations**                      | `3`                                          | Number of iterations to look back for hosts not found in first lookback.                                  |
| **Elasticsearch_Scan_Filter**                 | `$null`                                      | Array of scan names to include/exclude in Patch Summarization.                                            |
| **Elasticsearch_Scan_Filter_Type**            | `"include"`                                  | Set to `"include"` or `"exclude"` for scan filtering.                                                     |
| **Configuration_File_Path**                   | `$null`                                      | Optional path to a JSON configuration file.                                                               |

#### Default Values Example

```powershell
.\Invoke-PowerNessie.ps1 `
  -Elasticsearch_URL "https://127.0.0.1:9200" `
  -Elasticsearch_Index_Name "logs-nessus.vulnerability" `
  -Elasticsearch_Api_Key "<YourApiKey>" `
  -Nessus_Base_Comparison_Scan_Date "03/15/2024" `
  -Look_Back_Time_In_Days 7
```

#### 📝 Use Cases

**Compare two scans 7 days apart, summarizing patch activity:**

```powershell
.\Invoke-PowerNessie.ps1 `
  -Elasticsearch_URL "https://my-elastic-instance.local:9200" `
  -Elasticsearch_Index_Name "logs-nessus.vulnerability" `
  -Elasticsearch_Api_Key "<YourApiKey>" `
  -Nessus_Base_Comparison_Scan_Date "03/15/2024" `
  -Look_Back_Time_In_Days 7
```

**Compare multiple scans and filter to specific scan names:**

```powershell
.\Invoke-PowerNessie.ps1 `
  -Nessus_Base_Comparison_Scan_Date @("03/01/2024","03/15/2024") `
  -Elasticsearch_Scan_Filter @("scan1", "scan2") `
  -Elasticsearch_Scan_Filter_Type "include"
```

**Export summary results to a remote Elasticsearch cluster and index:**

```powershell
.\Invoke-PowerNessie.ps1 `
  -Nessus_Base_Comparison_Scan_Date "03/15/2024" `
  -Remote_Elasticsearch_URL "https://remote-es.company.com:9200" `
  -Remote_Elasticsearch_Index_Name "logs-nessus.vulnerability-summary" `
  -Remote_Elasticsearch_Api_Key "<RemoteApiKey>"
```

---

#### Using a Configuration File

You can also use a JSON configuration file to set all the variables at once:

**configuration.json**
```json
{
    "Elasticsearch_URL": "https://my-elastic-instance.local:9200",
    "Elasticsearch_Index_Name": "logs-nessus.vulnerability",
    "Elasticsearch_Api_Key": "<YourApiKey>",
    "Nessus_Base_Comparison_Scan_Date": ["03/15/2024"],
    "Look_Back_Time_In_Days": 7,
    "Elasticsearch_Scan_Filter": ["scan1", "scan2"],
    "Elasticsearch_Scan_Filter_Type": "include",
    "Remote_Elasticsearch_URL": "https://remote-es.company.com:9200",
    "Remote_Elasticsearch_Index_Name": "logs-nessus.vulnerability-summary",
    "Remote_Elasticsearch_Api_Key": "<RemoteApiKey>"
}
```

Run the script:

```powershell
.\Invoke-PowerNessie.ps1 -Configuration_File_Path "configuration.json"
```

- Patch Summarization provides actionable reporting on vulnerability status changes between scans.
- Exported summary results are stored in a separate index for easy tracking and lifecycle management.
- Supports both local and remote Elasticsearch clusters for summary ingest.
- Filtering and look-back controls help tailor comparison for your environment.

**Differences from Other Options:**

- **Does not export or ingest Nessus files directly.**
- **Operates on existing scan data already in Elasticsearch.**
- **Designed specifically for summarizing and reporting scan data changes.**

Use Option 6 to generate and export patch summary reports—tracking vulnerability remediation and changes between Nessus scan cycles.

---

### 7️⃣ **Export PDF or CSV Report from Kibana Dashboard and Optionally Send via Email (Advanced Options - Copy POST URL)**

Automates the export of PDF or CSV reports from your Kibana dashboards, allowing you to generate and distribute visualizations of vulnerability data. Optionally, you can send these reports as email attachments using SMTP via PowerShell.

#### What This Option Does

- **Exports a PDF or CSV report** from a specified Kibana dashboard using a POST URL (obtained from Kibana's "Share" > "PDF/CSV Reports" > "Advanced options").
- **Downloads the report** to a local directory.
- **Optionally sends the exported report via email** using provided SMTP settings and email addresses.
- **Supports custom authentication headers** for Kibana API integration.

#### Variables Available for Option 7

| Variable Name                        | Default Value                        | Description                                                                                  |
|--------------------------------------|--------------------------------------|----------------------------------------------------------------------------------------------|
| **Kibana_URL**                       | `"https://127.0.0.1:5601"`           | URL for your Kibana instance.                                                                |
| **Kibana_Export_PDF_URL**            | `$null`                              | POST URL to export PDF report from Kibana dashboard (Copy from Kibana Advanced options).     |
| **Kibana_Export_CSV_URL**            | `$null`                              | POST URL to export CSV report from Kibana dashboard.                                         |
| **Kibana_Custom_Authentication_Header** | `"ApiKey"`                        | Custom text for Kibana authentication header (e.g., `"Bearer"` for SearchGuard).             |
| **Email_From**                       | `$null`                              | Sender email address.                                                                        |
| **Email_To**                         | `$null`                              | Recipient email addresses (comma-separated or array).                                        |
| **Email_CC**                         | `$null`                              | CC email addresses (optional).                                                               |
| **Email_SMTP_Server**                | `$null`                              | SMTP server address for sending emails.                                                      |
| **Email_Subject**                    | `"Vulnerability Report for <date>"`  | Subject line for the email (default includes current date).                                  |
| **Email_Body**                       | `"Attached is the vulnerability report for <date>."` | Email body text.                                   |
| **Configuration_File_Path**          | `$null`                              | Optional path to a JSON configuration file.                                                  |

#### Default Values Example

```powershell
.\Invoke-PowerNessie.ps1 `
  -Kibana_URL "https://127.0.0.1:5601" `
  -Kibana_Export_PDF_URL "<Kibana POST PDF URL>" `
  -Email_From "soc@company.com" `
  -Email_To "security@company.com" `
  -Email_SMTP_Server "smtp.company.com"
```

#### 📝 Use Cases

**Export a PDF report from a Kibana dashboard and email it to the SOC team:**

```powershell
.\Invoke-PowerNessie.ps1 `
  -Kibana_URL "https://my-elastic-instance.local:5601" `
  -Kibana_Export_PDF_URL "https://my-elastic-instance.local:5601/api/reporting/generate/printablePdf?..." `
  -Email_From "soc@company.com" `
  -Email_To "security@company.com" `
  -Email_Subject "Monthly Vulnerability Report" `
  -Email_Body "Please find the attached report for this month's vulnerabilities." `
  -Email_SMTP_Server "smtp.company.com"
```

**Export a CSV report and send to multiple recipients with CC:**

```powershell
.\Invoke-PowerNessie.ps1 `
  -Kibana_Export_CSV_URL "https://my-elastic-instance.local:5601/api/reporting/generate/csv?..." `
  -Email_From "soc@company.com" `
  -Email_To "security@company.com,admin@company.com" `
  -Email_CC "teamlead@company.com" `
  -Email_SMTP_Server "smtp.company.com"
```

#### Using a Configuration File

You can also use a JSON configuration file to set all the variables at once:

**configuration.json**
```json
{
    "Kibana_URL": "https://my-elastic-instance.local:5601",
    "Kibana_Export_PDF_URL": "https://my-elastic-instance.local:5601/api/reporting/generate/printablePdf?...",
    "Email_From": "soc@company.com",
    "Email_To": ["security@company.com", "admin@company.com"],
    "Email_CC": ["teamlead@company.com"],
    "Email_Subject": "Monthly Vulnerability Report",
    "Email_Body": "Please find the attached report.",
    "Email_SMTP_Server": "smtp.company.com"
}
```

Run the script:

```powershell
.\Invoke-PowerNessie.ps1 -Configuration_File_Path "configuration.json"
```

- The POST URL for PDF or CSV export is obtained from Kibana ("Share" > "PDF/CSV Reports" > "Advanced options" > Copy POST URL).
- Supports custom authentication headers for enhanced security.
- Email distribution is optional but ideal for automated reporting to security teams or management.
- Multiple recipients and CC supported via comma-separated values or arrays.
- Supports both direct CLI argument passing and configuration via JSON file.

**Differences from Other Options:**

- **Does not export or ingest Nessus scan files.**
- **Operates on data already visualized in Kibana.**
- **Focuses on report generation and automated email distribution.**

Use Option 7 to automate

---

### 8️⃣ **Remove Processed Scans from Local Nessus File Download Directory (May Be Used Optionally with -Remove_Processed_Scans_By_Days)**

Automates the cleanup of processed Nessus scan files from your local download directory by removing files that have been marked as ingested (with a `.processed` extension). This helps manage disk space and maintain an organized file structure, especially in environments with frequent scan imports.

#### What This Option Does

- **Scans the specified local Nessus file download directory** for files with the `.processed` extension.
- **Removes processed scan files** according to your criteria:
  - If `-Remove_Processed_Scans_By_Days` is set to `0`, removes all `.processed` files.
  - If set to `1`, keeps only the last day’s `.processed` files and removes older ones.
  - If set to a higher number, retains `.processed` files from the last N days and removes older files.
- **Helps automate disk cleanup** for continuous Nessus scan ingestion workflows.

#### Variables Available for Option 8

| Variable Name                         | Default Value           | Description                                                  |
|---------------------------------------|-------------------------|--------------------------------------------------------------|
| **Nessus_File_Download_Location**     | `"Nessus_Exports"`      | Directory containing Nessus files and processed scans.        |
| **Remove_Processed_Scans_By_Days**    | `$null`                 | Controls age-based deletion: `0` = remove all, `1` = keep last day, `N` = last N days. |
| **Configuration_File_Path**           | `$null`                 | Optional path to a JSON configuration file.                  |

#### Default Values Example

**Remove all processed scans:**
```powershell
.\Invoke-PowerNessie.ps1 -Option_Selected 8 -Remove_Processed_Scans_By_Days 0
```

**Keep only the last day’s processed scans:**
```powershell
.\Invoke-PowerNessie.ps1 -Option_Selected 8 -Remove_Processed_Scans_By_Days 1
```

**Keep the last 7 days of processed scans:**
```powershell
.\Invoke-PowerNessie.ps1 -Option_Selected 8 -Remove_Processed_Scans_By_Days 7
```

#### 📝 Use Case

**Clean up all processed scans after a batch ingest:**
```powershell
.\Invoke-PowerNessie.ps1 -Option_Selected 8 -Nessus_File_Download_Location "D:\NessusExports" -Remove_Processed_Scans_By_Days 0
```

**Using a configuration file:**

You can also use a JSON configuration file to set all the variables at once:

**configuration.json**
```json
{
    "Nessus_File_Download_Location": "D:\\NessusExports",
    "Remove_Processed_Scans_By_Days": 1
}
```

Run the script:

```powershell
.\Invoke-PowerNessie.ps1 -Option_Selected 8 -Configuration_File_Path "configuration.json"
```

- Ensures your Nessus file directory doesn’t get cluttered with old processed scans.
- Especially useful for long-running systems or automated scheduled Nessus scan imports.
- Supports both direct CLI argument passing and configuration via JSON file.

**Differences from Other Options:**

- **Does not export, ingest, or summarize scan data.**
- **Operates only on local file system to manage processed scan files.**
- **Focuses on disk management and cleanup.**

Use Option 8 to keep your Nessus scan directory organized and prevent excessive disk usage by removing old processed scans according to your retention requirements.

---

### 🔟 **Delete Oldest Scan from Scan History (Hidden / Only Works with Nessus Manager License)**

Removes the oldest scan from the scan history for a specified scan name in your Nessus Manager environment. This option is intended for environments where scan retention or storage limits require periodic cleanup of historical scan data from the Nessus scanner directly.

#### What This Option Does

- **Identifies the oldest scan history entry** for the specified `Nessus_Scan_Name_To_Delete_Oldest_Scan`.
- **Deletes the oldest scan** from scan history via the Nessus API (requires Nessus Manager license).
- **Useful for environments with scan storage limits**, compliance retention policies, or routine scan rotation.

#### Variables Available for Option 10

| Variable Name                           | Default Value           | Description                                                                          |
|-----------------------------------------|-------------------------|--------------------------------------------------------------------------------------|
| **Nessus_URL**                          | `"https://127.0.0.1:8834"` | Nessus scanner API endpoint URL.                                                     |
| **Nessus_Access_Key**                   | `$null`                 | Nessus API access key.                                                               |
| **Nessus_Secret_Key**                   | `$null`                 | Nessus API secret key.                                                               |
| **Nessus_Source_Folder_Name**           | `"My Scans"`            | Nessus folder containing the scan.                                                   |
| **Nessus_Archive_Folder_Name**          | `$null`                 | Optional Nessus folder for archiving scans.                                          |
| **Nessus_Scan_Name_To_Delete_Oldest_Scan** | `$null`              | Scan name from which to delete the oldest history entry (required for this option).   |
| **Configuration_File_Path**             | `$null`                 | Optional path to a JSON configuration file.                                          |

#### Default Values Example

```powershell
.\Invoke-PowerNessie.ps1 `
  -Option_Selected 10 `
  -Nessus_URL "https://127.0.0.1:8834" `
  -Nessus_Access_Key "<YourAccessKey>" `
  -Nessus_Secret_Key "<YourSecretKey>" `
  -Nessus_Source_Folder_Name "My Scans" `
  -Nessus_Scan_Name_To_Delete_Oldest_Scan "Weekly Vulnerability Scan"
```

#### 📝 Use Case

**Delete the oldest scan history entry for a recurring scan:**

```powershell
.\Invoke-PowerNessie.ps1 `
  -Option_Selected 10 `
  -Nessus_Scan_Name_To_Delete_Oldest_Scan "Weekly Vulnerability Scan" `
  -Nessus_Access_Key "<YourAccessKey>" `
  -Nessus_Secret_Key "<YourSecretKey>"
```

**Using a configuration file:**

You can also use a JSON configuration file to set all the variables at once:

**configuration.json**
```json
{
    "Nessus_URL": "https://scanner1.local:8834",
    "Nessus_Access_Key": "<YourAccessKey>",
    "Nessus_Secret_Key": "<YourSecretKey>",
    "Nessus_Source_Folder_Name": "My Scans",
    "Nessus_Scan_Name_To_Delete_Oldest_Scan": "Weekly Vulnerability Scan"
}
```

Run the script:

```powershell
.\Invoke-PowerNessie.ps1 -Option_Selected 10 -Configuration_File_Path "configuration.json"
```

- Requires a valid Nessus Manager license (not available in Nessus Professional).
- Useful for maintaining scan retention policies or freeing up scan storage.
- Only deletes the oldest scan entry for the specified scan name, leaving newer scans intact.
- Supports both direct CLI argument passing and configuration via JSON file.

**Differences from Other Options:**

- **Works only with Nessus Manager license.**
- **Deletes scan history data, does not export, ingest, or summarize scan results.**
- **Intended for scan management and retention—not vulnerability analysis.**

Use Option 10 for automated scan retention management—keeping your Nessus environment clean and compliant by deleting the oldest scan history entries for recurring scans.

---

### 🚫 **Quit**

Exits the Power-Nessie script interface.

#### What This Option Does

- **Ends the current session** and exits the PowerShell script.
- No changes are made to scan data, files, or Elasticsearch.
- Use when you are finished with your Power-Nessie workflow or wish to abort the current operation.

---

## 🎉 Conclusion & Workflow Guidance

Power-Nessie provides a robust, modular toolkit for integrating Nessus vulnerability scans with the Elastic Stack using PowerShell. Each menu option is designed to support a specific part of your vulnerability management or compliance workflow — from initial environment setup, to scan export and ingest, to reporting and cleanup.

### **Quick Reference: Workflow Steps**

1. **Setup Elasticsearch & Kibana**  
   Prepare your analysis environment (Option 0).

2. **Export Nessus Files**  
   Download scans from your Nessus scanner (Option 1).

3. **Ingest Nessus Files**  
   Import scan data into Elasticsearch, either individually (Option 2) or in bulk (Option 3).

4. **Export & Ingest Combined**  
   Automate full-cycle workflows (Option 4).

5. **Manage Ingestion State**  
   Purge processed hashes to reset ingestion (Option 5).

6. **Patch Summarization**  
   Compare scan cycles and summarize vulnerability changes (Option 6).

7. **Report Generation & Delivery**  
   Export PDF/CSV reports from Kibana and distribute via email (Option 7).

8. **Cleanup Processed Scans**  
   Remove old processed files to keep your environment tidy (Option 8).

10. **Manage Scan Retention**  
    Delete oldest scan history entries (Nessus Manager only, Option 10).

Q. **Quit**  
   End your session.

---

### **Best Practices**

- **Start with Option 0** to ensure your Elastic Stack is ready.
- **Export and ingest** scans regularly for up-to-date vulnerability analysis.
- **Use configuration files** for repeatable, automated workflows.
- **Leverage Patch Summarization and Reporting** for compliance tracking and management visibility.
- **Clean up old files** and manage scan retention to keep your environment efficient.

---

Thank you for using **Power-Nessie** to bridge Nessus and the Elastic Stack for powerful, flexible vulnerability management and reporting.  
If you have questions, suggestions, or encounter issues, please visit the [Power-Nessie GitHub repository](https://github.com/nicpenning/Power-Nessie) and join the community!

Happy scanning! 🚀