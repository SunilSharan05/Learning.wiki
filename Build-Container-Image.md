It is significant to understand that Container image pull form hub are vanilla and does not contain your services. Therefore, it is necessary to create your own image once all services and its dependencies gets packaged in the vanilla image. 

`docker commit` command there to create image from container, so once you have running and stable container, at that point you should create your new image from container using this command. 

Let’s follow steps to create a SQL Server docker images having pre-created database schema.

Steps1: Create SQL Server image from docker hub in your local, use below command 
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=Hcl@123!" -p 1433:1433 -d mcr.microsoft.com/mssql/server:2019-latest

-e to accept 
