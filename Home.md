This Project to copy and move tables from DB2 luw to snowflake on a regular basis.. 
Steps involved are 
1) Storing a list of tables that need to copied on a daily basis; the list could included info, if it is full copy of the table or a incremental copy based of 1 or more columns -- ideally a date column 
2) Data from Db2 luw will be copied using db2 Export
3) script will Connect to snowsql and copy the data over to snowflake schema 
**Sample script that performs setp #2 and #3 will look like this:**
* mkfifo  location_to_fifo_file
* gzip -c <location_to_fifo_file> location_to_gzipfile & **run it the backgroup **
* db2 "export to location_to_fifo_file of del select {listoffields} from table"
***
snowsql -q '
* put file location_to_gzipfile 
* truncate the table if full load OR update the table if incremental 


 '


