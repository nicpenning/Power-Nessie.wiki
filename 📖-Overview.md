🔗 [🏡Home](https://github.com/nicpenning/Power-Nessie/wiki/%F0%9F%8F%A1-Home) | 📖Overview

***

# 💫 This is a high-level overview of what you can do with this project.

## 🛠️ Requirements
1. Get Nessus API Keys [Nessus Documentation](https://docs.tenable.com/nessus/Content/GenerateAnAPIKey.htm).
2. Download the latest release from [here](https://github.com/nicpenning/Power-Nessie/releases/latest) and extract to a directory of your choosing.
- Alternatively, to use the latest branch, clone this project to the directory of your choosing: 
```PowerShell
git clone https://github.com/nicpenning/Power-Nessie.git
```
3. Setup Elasticsearch : Step by step instruction 👉🏻 Option 0 above!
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

**6. Compare scan data between scans and export results into Elasticsearch (Patch summarization).**

Compare scan data between scans and export results into Elasticsearch as a new patch summary data stream.

**7. Export PDF or CSV Report from Kibana dashboard and optionally send via Email (Advanced Options - Copy POST URL).**

Export a PDF (Dashboard) or CSV (Discover Search) with data from Kibana using the POST URLs.

**8. Remove processed scans from local Nessus file download directory (May be used optionally with -Remove_Processed_Scans_By_Days).**

Deletes all scan files that end in `.processed`.

10. (Hidden) Deletes the oldest scan found in the scan history. However, this is only supported with those that have Nessus Manager which is no longer available to purchase. This has not been tested but lives here for those that do have the APIs available and also for the hope that this API endpoint will be made available again to all Nessus users.

**Q. Quit**

Exits the script.