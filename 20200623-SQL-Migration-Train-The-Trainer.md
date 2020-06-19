
## Workshop / Hands-on

Download the AdventureWorksLT2017 database and script files below.  The zip archive contains the database backup, and the script files are used to create an additional database along with a few stored procedures that will simulate common compatibility issues:

[https://github.com/bhitney/TalkNotes/blob/master/files/sqlttt.zip](https://github.com/bhitney/TalkNotes/blob/master/files/sqlttt.zip)

Extract the files to a convenient location, such as c:\sql.  To get the environment up and running in Docker, use the following script (step through in PowerShell ISE):

```powershell
$SqlPass = "p@ssw0rd"

docker pull mcr.microsoft.com/mssql/server:2017-latest

# create SQL VM, mapping port 1434 to 1433
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=$SqlPass" `
   -p 1434:1433 --name sql1 `
   -d mcr.microsoft.com/mssql/server:2017-latest

# verify running
docker ps -a

# create a directory to store backups
docker exec -it sql1 mkdir /var/opt/mssql/backup

# copy backups and scripts to container
docker cp C:\sql\AdventureWorksLT2017.bak sql1:/var/opt/mssql/backup
docker cp C:\sql\1-sqlmigrationttt-db.sql sql1:/var/opt/mssql/backup
docker cp C:\sql\2-sqlmigrationttt-mods.sql sql1:/var/opt/mssql/backup

# restore the databases
docker exec -it sql1 /opt/mssql-tools/bin/sqlcmd `
   -S localhost -U SA -P $SqlPass `
   -Q "RESTORE DATABASE AdventureWorksLT2017 FROM DISK = '/var/opt/mssql/backup/AdventureWorksLT2017.bak' WITH MOVE 'AdventureWorksLT2012_Data' TO '/var/opt/mssql/data/AdventureWorksLT2012_Data.mdf', MOVE 'AdventureWorksLT2012_Log' TO '/var/opt/mssql/data/AdventureWorksLT2012_Log.ldf'"

docker exec -it sql1 /opt/mssql-tools/bin/sqlcmd `
   -S localhost -U SA -P $SqlPass `
   -i "/var/opt/mssql/backup/1-sqlmigrationttt-db.sql"

docker exec -it sql1 /opt/mssql-tools/bin/sqlcmd `
   -S localhost -U SA -P $SqlPass `
   -i "/var/opt/mssql/backup/2-sqlmigrationttt-mods.sql"

# stop and cleanup resources
docker stop sql1
docker rm sql1
```