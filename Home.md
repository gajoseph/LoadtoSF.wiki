This Project to to copy and move tables from DB2 luw to snowflake on a regular basis.. 
This steps involved are 
1) Storing a list of tables that need to copied on a daily basis; the list could be infor where it is full copy of the table or a incremental copy based of a columns-- ideally a date colums 
2) Data from Db2 luw will be copied using db2 Export 
3) script will Connect to snowsql and copy the data over to snowfalke schema 
**Sample script will look like this:**
* mkfifo  location_to_fifo_file
* gzip -c <location_to_fifo_file> location_to_gzipfile & **run it the backgroup **
* db2 "export to location_to_fifo_file of del select {listoffields} from table"
***
snowsql -q '
* put file location_to_gzipfile 
* truncate the table if full load OR update the table if incremental 


 '


