## Background

The goal is to set up a full new system (fedora, solr, alexandria-v2 app, etc) in parallel with the old system, then re-import all the existing records into the new system.  That way there will be no down-time because the old system will still be in place while the new system is being prepared.

Some data will need to be exported from from the old system and imported into the new system since that data might not exist in the CSV and MODS files that are used for importing records (e.g. ARKs and URIs that were minted by the old system).


## Migration Process

* Make sure everyone at UCSB knows that they shouldn't be importing or editing any records in the old fedora during the migration.

* Use ansible scripts to provision the new system.

* Configure such that the minter state file goes to a persistent (and backed up) directory.

## Change config to point to old system for export

* Connect to the old fedora to export data.  See these [notes about how to connect your dev workspace to the old fedora](https://github.com/curationexperts/alexandria-v2/wiki/Exporting-Local-Authorities-%28especially-from-remote-systems%29)

  * Export local authorities from the old fedora (produces a CSV file).  Run: `bin/export-authorities`

  * Export ARKs and IDs from the old fedora (produces another CSV file).  Run: `bin/export-identifiers`

  * While your environment is still connected to the old fedora, run the object counts task so that you can verify object counts later.  Run: `rake fedora:count`, and save the output for later.

## Change config back to point to new system for import

* Import local authorities into the new system (using the CSV file from the previous steps).  See these [notes about how to run the import](https://github.com/curationexperts/alexandria-v2#local-authorities)

* Verification - make sure local authorities are correctly migrated:

  * Run `rake fedora:count` and compare object counts to the counts from the old fedora:  Agent, Person, Group, Organization, Topic.  (At this point, all the other models will have zero objects)

  * Spot check a few records of each type, make sure the new records have the same fedora ID as the old records and that the name/label is correct.

  * We should consider writing a script that prints every record type along with their IDs, and sorts them in a known way so that the same script can be run on the new fedora and the output from old and new fedora can be directly compared.

* Import ARKs and IDs into the new system (using the CSV file from the previous steps). Run: `bin/ingest-csv <path to csv file>`.  You will see a warning message that the image files won't be attached.  That is expected since we aren't attaching any files at this point.

* Verification - perform checks to make sure ARKs and IDs are correctly migrated:

  * Run `rake fedora:count` and compare object counts to the counts from the old fedora:  ETD, Image, Collection, Agent, Person, Group, Organization, Topic.  (At this point, FileSet will still have 0 records, but other types should match the counts from the old fedora)

  * Spot check a few records of each type, make sure the new records have the same fedora ID, ARK, and accession number as the old fedora records (none of the other metadata will be filled in at this point).

* Make sure UCSB has updated their existing CSV and MODs records with the new changes.  (See the list of changes below)

* Import ETDs, Images, and Collections using the CSV, ETD, and MODS ingest scripts.  (See the README for specific instructions on how to run each type of ingest.)

* Wait for all background jobs to finish before you verify the state of the new fedora.

* Verification

  * Compare object counts after all data is imported:  At this point, the counts between the old and new fedora should match exactly for all types of records.

  * Spot check some records and make sure all the metadata is correct, especially ARKs and references that point to local authorities (creator, photographer, subject, etc)

* Do not proceed to import any new records until you are confident that the old records are correct.

* Import new records, such as wax cylinders.

* DNS changes and whatever else is necessary to cut over to the new system.

* Retire the old system.


## Changes to existing MODS and CSV files


### Changes to MODS files

#### ATTRIBUTE: work_type / typeOfResource

For an image file:

Instead of this:
```
<mods:typeOfResource>still image</mods:typeOfResource>
```

Change it to this:
```
<mods:typeOfResource authority="lcrt" authorityURI="http://id.loc.gov/vocabulary/resourceTypes" valueURI="http://id.loc.gov/vocabulary/resourceTypes/img">still image</mods:typeOfResource>
```

For a collection file:

Instead of this:
```
<mods:typeOfResource collection="yes">still image</mods:typeOfResource>
```

Change it to this:
```
<mods:typeOfResource collection="yes" authority="lcrt" authorityURI="http://id.loc.gov/vocabulary/resourceTypes" valueURI="http://id.loc.gov/vocabulary/resourceTypes/img">still image</mods:typeOfResource>
```


### Changes to CSV files

#### ATTRIBUTE: notes

Change the column name for the note value, and make sure the `note_type` header comes before the `note` header

Old name: "note_value"  
New name: "note"

#### ATTRIBUTE: work_type / typeOfResource

In the work_type column, change Strings to URIs.
e.g.  Change `notated music` to `http://id.loc.gov/vocabulary/resourceTypes/not`

#### ATTRIBUTES: Local authorities, such as lc_subject, composer, contributor

For values that are Strings (not URIs), add a `*_type` column ahead of the normal column.  [See this page for more details](https://github.com/curationexperts/alexandria-v2/blob/master/README.md#how-to-specify-the-type-of-a-local-authority-for-csv-ingest).

For values that are URIs, you need to use the public URI instead of the fedora URI

For any URI like this:
```
http://127.0.0.1:8983/fedora/rest/dev/21/94/57/49/21945749-2fcd-4748-9dc1-60d02df1e1d0
```

Would need to change to something like this:
```
http://alexandria.ucsb.edu/authorities/people/21945749-2fcd-4748-9dc1-60d02df1e1d0
```

#### ATTRIBUTES:  Date ranges

Change the name of the column in the CSV file.  The end of a date range has a slightly different name (`*_finish_*` instead of `*_end_*`)  
For example:  
  Old name: "created_end_qualifier"  
  New name: "created_finish_qualifier"  

#### ATTRIBUTE:  restrictions

Change the name of the column in the CSV file.

  Old name: "use_restrictions"  
  New name: "restrictions"  

#### ATTRIBUTE: type

A new header called "type" can have the value "Image" or "Collection".


