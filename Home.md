## uSync 3

uSync3 is a re-engineering of the popular uSync package for umbraco. uSync lets you take the elements stored inside the umbraco DB and write them to disk, it also takes config information from disk and writes them to the database.

uSync has been developed to keep bits of umbraco in sync since umbraco v4.7 and a lot has changed between that version and v7.3 of umbraco. 

For quite a while uSync has being doing things with both the latest Umbraco.Core API and legacy API calls from older versions. For Umbraco 7.3 A lot of effort has gone into the the Back Office API for Umbraco, and we have decided to use this opportunity to clean up uSync and move everything onto the new API. For uSync3 this means everything calls the new APIs and everything works. it has allowed us to clean up a lot of things.

### Configuration
there are quite a few ways you can configure uSync, 

* Standard Configuration
* Deployment Config
* Source Control