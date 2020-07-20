Notes and resources for Partner Tech Talks SQL Migration 

[Visit the Partner Tech Talks Page Here](http://aka.ms/azurepartnertechtalks)

# Agenda
* Planning and Considerations
* Understanding the SQL Server options in Azure
* Demos & Tools
* DR Planning
* Next Steps, Q&A

# What we aren't covering
* ETL/ELT tools like [Azure Data Factory](https://azure.microsoft.com/en-us/services/data-factory/)
* [Azure SQL DW (Synapse)](https://azure.microsoft.com/en-us/services/synapse-analytics/)
    * [Deciding Between Azure SQL Database and Synapse](https://www.jamesserra.com/archive/2016/08/azure-sql-database-vs-sql-data-warehouse/)
    * [Blue Granite Blog: Is Azure SQL DW a Good fit?](https://www.blue-granite.com/blog/is-azure-sql-data-warehouse-a-good-fit-updated)

# Main SQL Options
* [What SQL option should I choose?](https://docs.microsoft.com/en-us/azure/sql-database/sql-database-paas-vs-sql-server-iaas)
     * Comparison of the different options: Azure SQL Database, Azure SQL Managed Instance, Azure SQL VMs

# CAF Guidance
* [SQL CAF Solution Factory](https://github.com/faridabharmal/SQL_CAF_SolutionFactory)

# Case Studies
* [Azure VMs - TeamSystem](https://customers.microsoft.com/en-us/story/809018-teamsystem-partner-professional-services-sql-server-azure-virtual-machines)
* [Azure SQL DB Elastic Pools - Paychex](https://customers.microsoft.com/en-us/story/paychex-azure-sql-database-us)
* [Azure SQL Managed Instance - H&R Block](https://customers.microsoft.com/en-us/story/724156-hr-block-professional-services-azure-sql-server)

# Additional Resources
* [OCP Learning Plan for SQL Migration](https://github.com/bhitney/Learning-Plans/wiki/Database-Migration)
* [CAF - Cloud Adoption Framework](http://aka.ms/adopt)
* SQL Versions:

|SQL Version|Compat Level|Software Version|Notable Changes|
|-----------|------------|----------------|-------|
|SQL Server 2019|150|15||
|SQL Server 2017|140|14||
|SQL Server 2016|130|13|New Query Plan and Execution features, Query Store|
|SQL Server 2014|120|12|New Cardinality Estimator|
|SQL Server 2012|110|11||
|SQL Server 2008|100|10||

     * Used to maintain functional compatibility (reserved words, query execution)
     * Not a guarantee of query performance

* [Azure SQL Blogs](https://techcommunity.microsoft.com/t5/azure-sql-database/bg-p/Azure-SQL-Database)
* [SQL Migration Tutorial using DMS](https://docs.microsoft.com/en-us/azure/dms/tutorial-sql-server-to-managed-instance)

For more information on Hyperscale:
* [Hyperscale Service Tier](https://docs.microsoft.com/en-us/azure/sql-database/sql-database-service-tier-hyperscale)
* [Hyperscale Ignite Session](https://myignite.techcommunity.microsoft.com/sessions/81048)

# Common Migration Tools
* [SSMA - SQL Server Migration Assistant](https://docs.microsoft.com/en-us/sql/ssma/sql-server-migration-assistant?view=sql-server-ver15)
* [DMA - Database Migration Assistant](https://docs.microsoft.com/en-us/sql/dma/dma-overview?view=sql-server-ver15)
* [DMS - Database Migration Service](https://azure.microsoft.com/en-us/services/database-migration/)
* [DEA - Database Experimentation Assistant](https://docs.microsoft.com/en-us/sql/dea/database-experimentation-assistant-overview?view=sql-server-ver15)
* [Data Access Migration Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-databasemigration.data-access-migration-toolkit)

# Charts and graphs

* As of May 26, 2020. Please reference current Azure documentation for up-to-date information:
![BCDR options](https://github.com/bhitney/TalkNotes/blob/master/images/BCDR%20SQL%20Options.png)

# Demo Notes/snippets

* DMA SKU recommendation

Run Script:
```powershell
 .\SkuRecommendationDataCollectionScript.ps1 
-ComputerName localhost
-OutputFilePath C:\dma\counters.csv 
-CollectionTimeInSeconds 600 
-DbConnectionString "Server=localhost;Initial Catalog=AdventureWorksLT2017;Integrated Security=SSPI;"
```
```powershell
Analyze results:
.\DmaCmd.exe /Action=SkuRecommendation /SkuRecommendationInputDataFilePath="c:\dma\counters.csv" /SkuRecommendationTsvOutputResultsFilePath="c:\dma\prices.tsv" /SkuRecommendationJsonOutputResultsFilePath="C:\dma\prices.json” /SkuRecommendationOutputResultsFilePath="C:\dma\prices.html" /SkuRecommendationPreventPriceRefresh=true
```

* Docker on Windows
    * [Install Docker](https://docs.docker.com/install/)
    * [Install PowerShell (likely already installed)](https://docs.microsoft.com/en-us/powershell/scripting/setup/installing-windows-powershell?view=powershell-6)
    * [Optional: can use bash.  See this guide for more information](https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker?view=sql-server-linux-2017)

```powershell
# Download latest image, run a new container, verify running
docker pull mcr.microsoft.com/mssql/server:2019-CU3-ubuntu-18.04

# Start a new container, verify running
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=p@ssw0rd" `
   -p 1433:1433 --name sql1 `
   -d mcr.microsoft.com/mssql/server:2019-CU3-ubuntu-18.04
   
docker ps -a

# Create a new folder to copy backups to
docker exec -it sql1 mkdir /var/opt/mssql/backup

# Copy file from local machine to container
docker cp C:\backups\AdventureWorksLT2017.bak sql1:/var/opt/mssql/backup

# Restore the container; use restore with FILELISTONLY if you need to inspect the files in backup
# Ex: RESTORE FILELISTONLY FROM DISK = 'C:\backups\AdventureWorksLT2017.bak' WITH FILE = 1
docker exec -it sql1 /opt/mssql-tools/bin/sqlcmd `
   -S localhost -U SA -P "[YourPassword]" `
   -Q "RESTORE DATABASE AdventureWorksLT FROM DISK = '/var/opt/mssql/backup/AdventureWorksLT2017.bak' WITH MOVE 'AdventureWorksLT2012_Data' TO '/var/opt/mssql/data/AdventureWorksLT2012_Data.mdf', MOVE 'AdventureWorksLT2012_Log' TO '/var/opt/mssql/data/AdventureWorksLT2012_Log.ldf'"

# Stop all containers:
docker stop $(docker ps -aq)

# Remove all containers:
docker rm $(docker ps -aq)
```

