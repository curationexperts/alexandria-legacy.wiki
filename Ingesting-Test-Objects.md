## Metadata and objects available for ingest on the DCE (java 8) sandbox:

### Sample commands (run from /opt/alexandria-2/current):
#### CSV imports:  

```
RAILS_ENV=production bin/ingest -f csv -m /data/adrl-dm/ingest-ready/pamss045\(Couper\)/pamss045\(Couper\)-objects.csv /data/objects-couper/
```
```
RAILS_ENV=production bin/ingest -f csv -m /data/adrl-dm/ingest-ready/pamss045\(Couper\)/pamss045\(Couper\)-collection.csv Collect
```
#### MODS import:  

```
RAILS_ENV=production nohup bin/ingest -f mods -m /data/adrl-dm/ingest-ready/sbhcmss036/collection/ 2>&1 >postcards-collection.log
```
```
RAILS_ENV=production nohup bin/ingest -f mods -m /data/adrl-dm/ingest-ready/sbhcmss036/objects/ -d /data/objects-postcards 2>&1 >postcards.log
```

#### ETD import:  

```
RAILS_ENV=production bundle exec bin/ingest-etd /data/ETDs/proquest/*.zip
```
**NOTE: The object-level ingest process holds the related collection object in memory - if you ingest collection-level metadata and object-level metadata concurrently, your collection-level metadata will likely be overwritten by the object-level ingest. Either ingest the collection-level metadata first, or wait until all members have been ingested before ingesting collection-level metadata.**

#### Cylinders
```
$ RAILS_ENV=production bin/ingest-csv /data/metadata-cylinders/cylinders-collection.csv
$ RAILS_ENV=production bin/ingest-cylinders /data/metadata-cylinders/cylinders_samples_only_marc.xml /data/objects-cylinders/
```

### Locations

Santa Barbara Postcards (MODS importer uses directories):  
MODS metadata: `/data/forked-mods-for-adrl/mods_demo_set/demo_sbhcmss36_SantaBarbaraPicturePostcards/`  
files: `/data/objects-postcards/`  
collection: `/data/forked-mods-for-adrl/mods_demo_set/collection_records/`  

Flying A Studios Photographs (MODS importer uses directories):  
MODS metadata: `/data/forked-mods-for-adrl/mods_demo_set/demo_sbhcmss78_FlyingAStudios`  
files: `/data/objects-flyingA/`  
collection: `/data/forked-mods-for-adrl/mods_demo_set/collection_records/`  

Couper musical scores (CSV importer uses files):  
CSV metadata: `/data/adrl-dm/ingest-ready/pamss045(Couper)/pamss045(Couper)-objects.csv`  
files: `/data/objects-couper/`  
collection: `/data/adrl-dm/ingest-ready/pamss045(Couper)/pamss045(Couper)-collection.csv`  

Rogers Photographs (MODS importer uses directories):  
MODS metadata: `/data/adrl-dm/ingest-ready/hpamss32(Rogers)/objects/`  
files: `/data/objects-rogers/`  
collection: `/data/adrl-dm/ingest-ready/hpamss32(Rogers)/collection/`  

McPeak Photographs:  
* (this collection won't ingest until the CSV importer can convert lc_subject strings to local subjects)  

CSV metadata: `/data/adrl-dm/ingest-ready/mss292(McPeak)/mss292(McPeak)-objects.csv`  
files: `/data/objects-mcpeak/`  
collection: `/data/adrl-dm/ingest-ready/mss292(McPeak)/mss292(McPeak)-collection.csv`  

ETDs:  
object metadata: API call to Aleph for current & complete ETD metadata  

files: `/data/ETDs/proquest/`  
collection: `/opt/home/centos/etd/`  

* ETD collection metadata is MODS, so the importer accepts a directory, not a file  
