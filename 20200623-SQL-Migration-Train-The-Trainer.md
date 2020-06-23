
# SQL TTT Workshop / Hands-on

For the hands-on component of the SQL TTT workshop, we'll be using the following tutorial:

[Migrate SQL Server to Azure SQL Database using DMS](https://docs.microsoft.com/en-us/azure/dms/tutorial-sql-server-to-azure-sql)

There are several options for configuring a source database:
* If you have SQL Server installed, you can install the source database using the files below
* If you would like to use Docker, see the section below on configuring docker
* For this workshop, we've got a SQL Server instance you may use

If you use docker or your own SQL Server, bear in mind that DMS will require connectivity to your server instance. For home/lab use, this is usually done by opening a port on your router/firewall and you'd need to know your public IP address. In a more traditional enterprise environment, this is usually done through a VPN/VNET.

## Source Files

Download the AdventureWorksLT2017 database and script files below and extract to a convenient location such as c:\sql. The zip archive contains the database backup, and the script files are used to create an additional database along with a few stored procedures that will simulate common compatibility issues:

[https://github.com/bhitney/TalkNotes/blob/master/files/sqlttt.zip](https://github.com/bhitney/TalkNotes/blob/master/files/sqlttt.zip)

## Tools

* [Azure Data Studio](https://docs.microsoft.com/en-us/sql/azure-data-studio/download-azure-data-studio?view=sql-server-ver15)
* [Data Migration Assistant](https://www.microsoft.com/en-us/download/details.aspx?id=53595)

## Use our SQL Server VM

If you'd like to connect to our public SQL Server for this workshop, please use:

* Server: 40.84.211.44
* Username: sqlttt
* Password: p@ssw0rd

## Use Docker locally with SQL Server

Extract the files to a convenient location, such as c:\sql. To get the environment up and running in Docker, use the following script (step through in PowerShell ISE -- only run the last two commands, the stop and remove, when done). Note that this script configures the host port 1434 (NOT the standard 1433) for SQL Server, mapping it to 1433 on the container. This way, your container will not interfere with local 1433 if you have SQL already installed, and a common approach to hosting multiple SQL containers on a host machine is to use incrementing port numbers for each instance. To connect, your server connection string would look like "localhost,1434" to specify the port.

Modify the password, port, and extracted download location (assumes c:\sql) for your environment:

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