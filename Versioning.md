### High level steps
All of the following actions are executed from the staging server (i.e. Chompsky)
1. Create new MySQL database
2. Create new childes-db production instance
3. Send new MySQL database to childes-db production instance and import

### Detailed Steps
On staging, run the `deploy` management command. This script will:
1. drop all tables in the local MySQL childes-db database
2. create tables from the updated schema (i.e. changes to django models)
3. Run the XML parser on CHILDES XML data and populate the local childes-db database
4. create a new AWS instance using `boto`
5. create local childes-db sqldump using gzip
6. send sqldump to newly created production instance via scp
7. start MySQLd on this new instance
8. Import sqldump into production database in new instance
9. Upload local sqldump to S3

Currently, this script does not attempt to reassign the childes-db EIP to the new production instance, nor does it destroy the old one. This must be done manually for now. 

All users, passwords, AWS info, db specifications and other config are currently stored in a JSON file on the staging server. 