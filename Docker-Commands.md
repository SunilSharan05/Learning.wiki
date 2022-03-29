To build docker image

This command can be use to build docker image based on docker file of .NET project 

`docker build -t <<imagetagname>> -f <<Dockerfile complete path>> <<Solution Folder path>>`

`docker build -t <<tagname>> ` Tag name should be in small letter

`docker run -it --rm -p 5000:80 --name aspnetcore_sample aspnetapp`


`docker run -it --rm -p 5000:80 --name CrudAPI aspnetapp`  



-p which is used to map image port with host machine port. 

-p HostPort:ImagePort
