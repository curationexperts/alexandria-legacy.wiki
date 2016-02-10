###Simplest Case
If you want to export the local authorities from the default rails environment on the local system:
```
bundle exec script bin/export-authorities
```

If you want to export local authorities from another rails environment or a remote system, you need to adjust your config files accordingly.  

#### More complex: Local development system, export from production environment
```
RAILS_ENV=production bundle exec script bin/export-authorities
```
This assumes you have all of the configuration correctly setup for a production environment - i.e. you can successfully load the console like this `RAILS_ENV=production bundle exec rails c`.  If the console fails to load, so will the export script.


#### Even more complex: Local development system, export from remote production environment
If your system is set up so you can run a console for your local development environment, i.e. you can successfully run `bundle exec rails c`, you can modify your development configuration to point at the remote system.

1. Make a backup of your local `config/solr.yml` & `config/fedora.yml` files (or comment out the `development:` section in each file)
2. Inspect the solr and fedora files on the remote system: `config/solr.yml` & `config/fedora.yml`
3. Copy the settings from the `production:` section of those files on the remote system into the `development:` settings in your local files
4. You have now broken your local development environment (see step 1), but you should still be able to run the export script  
    ```
    bundle exec script bin/export-authorities
    ```
    This should create a local csv file with the names & ids for the local authorities on the remote system. (the name and location of the file are displayed on the console at the end of the exporter run).  
5. Check that the CSV has the entries you'd expect  
6. Restore your `config/solr.yml` & `config/fedora.yml` files to their normal state
