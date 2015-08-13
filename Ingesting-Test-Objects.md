## Metadata and objects available for ingest on the DCE (java 8) sandbox:

### Sample commands (run from /opt/alex2/current):
* CSV imports:  

```
RAILS_ENV=production script/import_csv /opt/adrl-dm/ingest-ready/pamss045\(Couper\)/pamss045\(Couper\)-objects.csv /opt/csv_imports/images/couper/
```
```
RAILS_ENV=production script/import_csv /opt/adrl-dm/ingest-ready/pamss045\(Couper\)/pamss045\(Couper\)-collection.csv Collection
```
 * MODS import:  

```
RAILS_ENV=production script/import_mods_records /opt/forked-mods-for-adrl/mods_demo_set/demo_sbhcmss36_SantaBarbaraPicturePostcards /opt/ucsb_images/dpsstore1/special_collections/mss36-sb-postcards/tiff-a16/
```

* ETD import:  

```
RAILS_ENV=production bundle exec traject -c traject_config.rb /opt/download_root/marc/004092416.xml
```
**NOTE: The object-level ingest process holds the related collection object in memory - if you ingest collection-level metadata and object-level metadata concurrently, your collection-level metadata will likely be overwritten by the object-level ingest. Either ingest the collection-level metadata first, or wait until all members have been ingested before ingesting collection-level metadata.**

### Locations

Santa Barbara Postcards (MODS importer uses directories):  
MODS metadata: `/opt/forked-mods-for-adrl/mods_demo_set/demo_sbhcmss36_SantaBarbaraPicturePostcards/`  
files: `/opt/ucsb_images/dpsstore1/special_collections/mss36-sb-postcards/tiff-a16/`  
collection: `/opt/forked-mods-for-adrl/mods_demo_set/collection_records/`  

Flying A Studios Photographs (MODS importer uses directories):  
MODS metadata: `/opt/forked-mods-for-adrl/mods_demo_set/demo_sbhcmss78_FlyingAStudios`  
files: `/opt/ucsb_images/dpsstore1/special_collections/spc-flying-a/conway-2010/16bit/`  
collection: `/opt/forked-mods-for-adrl/mods_demo_set/collection_records/`  

Couper musical scores (CSV importer uses files):  
CSV metadata: `/opt/adrl-dm/ingest-ready/pamss045(Couper)/pamss045(Couper)-objects.csv`  
files: `/opt/csv_imports/images/couper/`  
collection: `/opt/adrl-dm/ingest-ready/pamss045(Couper)/pamss045(Couper)-collection.csv`  

Rogers Photographs (MODS importer uses directories):  
MODS metadata: `/opt/adrl-dm/ingest-ready/hpamss32(Rogers)/objects/`  
files: `/opt/csv_imports/images/rogers/`  
collection: `/opt/adrl-dm/ingest-ready/hpamss32(Rogers)/collection/`  

McPeak Photographs:  
* (this collection won't ingest until the CSV importer can convert lc_subject strings to local subjects)  

CSV metadata: `/opt/adrl-dm/ingest-ready/mss292(McPeak)/mss292(McPeak)-objects.csv`  
files: `/opt/csv_imports/images/mcpeak/`  
collection: `/opt/adrl-dm/ingest-ready/mss292(McPeak)/mss292(McPeak)-collection.csv`  

ETDs:  
object metadata: `/opt/download_root/marc/`  
* to be replaced by an API call to Aleph for current & complete ETD metadata  

files: `/opt/download_root/proquest/`  
collection: `/opt/home/centos/etd/`  

* ETD collection metadata is MODS, so the importer accepts a directory, not a file  
