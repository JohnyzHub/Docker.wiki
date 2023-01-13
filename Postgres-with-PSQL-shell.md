The below are the docker commands to start the postgres database in interactive shell using psql.


      > docker run -itd --name <container-name> -e POSTGRES_USER=<name> -e POSTGRES_PASSWORD=<password> -d postgres:latest
      eg: docker run -itd --name panoramic-trekking-pg -e POSTGRES_USER=panoramic -e POSTGRES_PASSWORD=mysecretpassword -d postgres:latest

The above command pulls the latest image of postgres database.
<br>Creates a container for postgres db and names the container panoramic.
  
 ![image](https://user-images.githubusercontent.com/17306379/212243898-fe920d88-ba41-40d1-87d7-eee95e1c88a0.png)

      
     > docker ps
The above command should display the status of the container panoramic as up and running.
![image](https://user-images.githubusercontent.com/17306379/212243773-3d6630ea-c522-43d6-b625-5ee4d7110e84.png)


      > docker exec -it 9ca431a9b8c9 psql --username panoramic --password
      eg: docker exec -it 9ca431a9b8c9 psql --username panoramic --password

The above command should move the current window to the interactive shell of psql.<br>Enter the password for successful login

![image](https://user-images.githubusercontent.com/17306379/212244380-c5a28f53-a4a8-430f-9a8c-8135e3e4c621.png)

if everything works fine without errors, the \l command should list down the databases.

![image](https://user-images.githubusercontent.com/17306379/212244205-98dc7301-90af-4a0e-be62-60de45fc2ecb.png)
