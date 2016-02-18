The goal is to set up a full new system (fedora, solr, alexandria-v2 app, etc) in parallel with the old system, then re-import all the existing records into the new system.  That way there will be no down-time because the old system will still be in place while the new system is being prepared.

## Questions / Issues

* Make sure UCSB has the list of changes to the CVS and MODS files.

* When should we port over the old minter state file?

## Migration Process

* Make sure everyone at UCSB knows that they shouldn't be importing or editing any records in the old fedora during this process.

* Use ansible scripts to provision the new system.

* Export local authorities from the old fedora (produces a CSV file).  See these [notes about how to run the export](https://github.com/curationexperts/alexandria-v2/wiki/Exporting-Local-Authorities-%28especially-from-remote-systems%29)

* While your environment is still connected to the old fedora, run the object counts task so that you can verify object counts later:  `rake fedora:count`

* Import local authorities into the new system (using the CSV file from the previous step).  See these [notes about how to run the import](https://github.com/curationexperts/alexandria-v2#local-authorities)

* Verification - perform checks to make sure old local authorities are correctly migrated:
  * Run `rake fedora:count` and compare object counts to the counts from the old fedora:  Agent, Person, Group, Organization, Topic.  (At this point, all the other models will have zero objects)

  * Spot check a few records of each type, make sure the new records have the same fedora ID as the old records.

  * We should consider writing a script that prints every record type along with their IDs, and sorts them in a known way so that the same script can be run on the new fedora and the output from old and new fedora can be directly compared.

* Export ARKs from the old fedora

* Create records in the new system with the correct ARKs

* Wait for all background jobs to finish before you verify the state of the new fedora.

* Verification
  * Compare object counts after all data is imported (old fedora vs new fedora):  ETD, Image, Collection, FileSet, Agent, Person, Group, Organization, Topic

  * Spot check some records to make sure ARKs are correct (new ARK matches the ARK in the old fedora)

* Make sure UCSB has updated their existing CSV and MODs records with the new changes

* Import ETDs, Images, and Collections using the CSV, ETD, and MODS ingest scripts

* Verification - perform checks to make sure old data is correctly migrated.  Do not proceed to import new records until you are confident that the old records are correct.
    * Compare object counts after all data is imported (old fedora vs new fedora):  ETD, Image, Collection, FileSet, Agent, Person, Group, Organization, Topic

  * Spot check some records to make sure ARKs are correct (new ARK matches the ARK in the old fedora)

  * Spot check some records to make sure they point to the correct local authorities (creator, photographer, subject, etc)

  * Spot check some records and make sure all the metadata is correct

* Import new records, such as wax cylinders.

* DNS changes and whatever else is necessary to cut over to the new system.

* Retire the old system.

