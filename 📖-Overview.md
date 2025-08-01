🔗 [🏡Home](https://github.com/nicpenning/Power-Nessie/wiki/%F0%9F%8F%A1-Home) | 📖Overview

***

💫 This is a high-level overview of what you can do with this project.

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

**0. Setup Elasticsearch and Kibana.**

Configures an Elastic stack to properly ingest and visualize the Nessus scan data before ingestion.
1. Check for Elasticsearch URL, Kibana URL, and Elastic credentials
2. Import Ingest Pipelines
3. Import Index Template
4. Import Saved Objects (Dashboards, Data Views, etc.)
5. Create Elasticsearch API Key for Nessus data ingest

<details>
  <summary>Expand for More Details</summary>

Currently, this project requires that you have an Elastic Stack (Elasticsearch & Kibana) setup to analyze Nessus scan data. If you don't have an Elastic Stack setup, you can start here: [Download Elastic](https://www.elastic.co/downloads/elasticsearch).

This option allows these variables:

```
-Elasticsearch_URL
-Kibana_URL
```

These are the defaults:
```
Elasticsearch_URL = "https://127.0.0.1:9200"
Kibana_URL = "https://127.0.0.1:9200"
```

📝 Use Case: To configure the Elasticsearch API key, ingest pipelines, index templates, and saved objects (such as Dashboards and Data Views) for a cluster hosted at my-elastic-instance.local, you may need to provide the following parameters:

```PowerShell
.\Invoke-PowerNessie -Elasticsearch_URL "https://my-elastic-instance.local:9200" -Kibana_URL "https://my-elastic-instance.local:5601"`
```

Alternatively, you can use a configuration file with the following contents to achieve the same result without specifying the variables inline:

```JSON
{
    "Elasticsearch_URL" : "https://my-elastic-instance.local:9200",
    "Kibana_URL" : "https://my-elastic-instance.local:5601",
}
```



</details>


**1. Export Nessus Files.**

Downloads scans from the Nessus `My Scans` folder (or custom folder if configured via the script) and move them to a different folder of your choosing for archival purposes.
1. Downloads Nessus File(s)
2. Moves scan(s) in the Nessus Web UI from the source folder (configurable) to the destination folder (configurable)

Note: The archive feature only works when the Nessus_Archive_Folder_Name (destination folder) variable or config file option is configured, otherwise, scans won't move in the Nessus Web UI. Not configuring the Nessus_Archive_Folder_Name is ideal for those that run re-occurring scans and are not constantly creating new scans.

**2. Ingest a single Nessus file into Elasticsearch (Optional - Patch summarization upon completion).**

Parses a single Nessus XML report and imports it into Elasticsearch using the _bulk API.

**3. Ingest all Nessus files from a specified directory into Elasticsearch (Optional - Patch summarization upon completion).**

Parses multiple Nessus files from a provided directory and imports all of them into Elasticsearch using the _bulk API. 

**4. Export and Ingest Nessus files into Elasticsearch (Optional - Patch summarization upon completion).**

Automatically checks for any unprocessed `*.nessus` files and ingest them into Elasticsearch.
1. Downloads `*.nessus` files
2. Moves Nessus scans from the source folder to the destination folder in the Nessus Web UI (Only when Nessus_Archive_Folder_Name is configured)
3. Ingests `*.nessus` files
4. Adds hash of .nessus file to ensure the scan hasn't been processed
5. Renames `*.nessus` to `*.nessus.processed`

**5. Purge processed hashes list (Remove list of what files have already been processed).**

Purges the ProcessedHashes.txt file and renames any `*.processed` file to their respective original file name so that the files may be processed again. 

**6. Compare scan data between scans and export results into Elasticsearch (Patch summarization).**

Compare scan data between scans and export results into Elasticsearch as a new patch summary data stream.

**7. Export PDF or CSV Report from Kibana dashboard and optionally send via Email (Advanced Options - Copy POST URL).**

Export a PDF (Dashboard) or CSV (Discover Search) with data from Kibana using the POST URLs.

**8. Remove processed scans from local Nessus file download directory (May be used optionally with -Remove_Processed_Scans_By_Days).**

Deletes all scan files that end in `.processed`.

10. (Hidden) Deletes the oldest scan found in the scan history. However, this is only supported with those that have Nessus Manager which is no longer available to purchase. This has not been tested but lives here for those that do have the APIs available and also for the hope that this API endpoint will be made available again to all Nessus users.

**Q. Quit**

Exits the script.