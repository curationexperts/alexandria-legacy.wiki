OVERVIEW
=============
The authoritative ***content*** for ETD records comes from Proquest in the form of zip files containing:
* the primary ETD in PDF form, 
* optional and arbitrary supplemental content files associated with the ETD, 
* optional keyword metadata, 
* embargo and access rights information.  

The authoritative ***metadata*** for ETD records comes from Pegasus in the form of MARCxml records which can be loaded via the Pegasus SRU API.  Alexandria-v2 provides an importer which reads the MARC data, creates or updates the corresponding ETD records, and attaches the matching content from Proquest when available.

Initially, we've elected to manually download MARCxml records from Pegasus and ingest them from the command line to give better visibility and control of the process since neither DCE nor UCSB has extensive experience using the Pegasus SRU API.  Similarly, Proquest zip files must be copied or linked to the import directory configured in the Alexandria application.yml config file.  Once we have the kinks worked out and are confident that the individual steps are robust, we'll link them together and automate them.

Importing
---------------
1. Download the MARCxml records for the ETDs you want to ingest. These can be saved anywhere, but for convention we've been using **[download_root](https://github.com/curationexperts/alexandria-v2/blob/master/config/application.yml)/marc**.    
    a. to manually download records:
    ```bash
curl "http://pegasus-test.library.ucsb.edu:5661/sba01pub?version=1.1&operation=searchRetrieve&maximumRecords=150&startRecord=1&query=(marc.947.a=pqd)" > etds1-150.xml
    ```
    b. to automate the download, we've created a rake task that download the marc records groups of 250
    ```bash
bundle exec rake marc:download
    ```
    See the [MARC Records](#marc-records) section below for more information about downloading the MARC records.

2. Move or Copy the corresponding Proquest files (admin_upload_xxxxxx.zip) to the **[download_root](https://github.com/curationexperts/alexandria-v2/blob/master/config/application.yml)/proquest** directory you have previously configured.  The zip files must be located in the directory named `proquest` under the `download_root` directory.
3. Because the ingest can potentially take quite a long time, we've found it useful to run the actual import in a `screen` session.
4. Run the MARC ingest as described on the main README under [MARC Records (ETDs)](https://github.com/curationexperts/alexandria-v2#marc-records-etds) i.e.
```
RAILS_ENV=production bundle exec traject -c traject_config.rb /opt/download_root/marc/etds1-150.xml | tee -a etd-import.log
```
*NOTE:* for the final path, substitute the file location & name you used in step 1.


MARC Records
----------------
MARCxml records can be downloaded from Pegasus using the SRU API:
http://pegasus-test.library.ucsb.edu:5661/sba01pub?version=1.1&operation=searchRetrieve&maximumRecords=10&startRecord=1&query=(marc.947.a=pqd%20and%20marc.005=201506*)

*params*
maximumRecords: number of records to retrieve per request
startRecord: index of first record to return from superset of matching records
query=(marc.947.a=pqd and marc.005=201506*)
 - 947.a = document type = Proquest Dissertations
 - 005: change date (prefix match) - generally just omit this if you want all records

So, to get the first 150 records you could use the command:
```bash
curl "http://pegasus-test.library.ucsb.edu:5661/sba01pub?version=1.1&operation=searchRetrieve&maximumRecords=150&startRecord=1&query=(marc.947.a=pqd)" > etds1-150.xml
```

There is also currently a prototype downloader in the `downloader` branch.  Use it by running the following command
```
bundle exec rake marc:download
```
This will download MARCxml in batches of [BATCH_SIZE](https://github.com/curationexperts/alexandria-v2/blob/downloader/lib/tasks/marc.rake#L7) from the host defined as [PEGASUS](https://github.com/curationexperts/alexandria-v2/blob/downloader/lib/tasks/marc.rake#L5).  *Be sure to point PEGASUS at the production catalog server if you're running this task for realz.*  This will produce a series of files named *etdsxxx_yyy.xml* in the `download_root/marc` directory that can each be imported.  It also writes a file called *all_etds.xml* which contains all the ETD records if you want to run a single large import.  

**NOTE:** we've noticed a limit on the maximum number of records that the Pegasus SRU will return at a time.  It seems to limit somewhere at or around 234 records.  In practice, we've found it safest to set BATCH_SIZE between 100 to 150 records per batch.

Proquest Content, Rights, and Metadata
----------------
Authoritative ETD content files are provided by Proquest along with other content, metadata, and rights in a zip file for each ETD.  The names of these zip files have no correlation to the system_ID for each MARC record.  Instead, the zip file needs to be inspected for the name of the PDF file stored at the root level (which is the authoritative ETD file) and find the matching MARC record by inspecting data stored in MARC field 956-f.  

Each zip file will contain:
* a primary PDF which is the main thesis/dissertation
* a *DATA.xml file which contains embargo, access, and keyword metadata
* an optional subdirectory containing 1 or more supplemental files

The ETD importer expects to find these files at download_root/proquest.  As it imports MARC records, it reads the ETD filename from field 956-f and attempts to find a matching filename in the root of any of the zip files.