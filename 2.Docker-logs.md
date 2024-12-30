To see the log of a container, docker desktop client is one of the preferred ways. 
<br>The logs can also be viewed using the command shell.
<br>Lets say the container id is  0d8564609df6
        
       > docker logs  0d8564609df6

However, the other option is to navigate to the log file exists inside the container, in the docker host system.
<br>By default the container information exist in the default root directory in the docker system.

![image](https://github.com/JohnyzHub/Docker/assets/17306379/cb347923-cbe7-4ea7-8377-420e51e39049)

![image](https://github.com/JohnyzHub/Docker/assets/17306379/9dd83c80-d5ed-4fec-bb09-70edcaf40a9d)

Mount the var/lib to a container. In this case, we are using alpine container

`
sudo docker run -it -v /var/lib/docker:/var/lib/docker alpine sh
`

![image](https://github.com/JohnyzHub/Docker/assets/17306379/0a541812-f141-4c8b-9368-123cfbca90e9)

List the contents inside the docker system. This is the place docker keeps all its internal details

`
ls /var/lib/docker/containers
`

![image](https://github.com/JohnyzHub/Docker/assets/17306379/a233d396-055d-4262-8e95-53bddaf6dc7a)

List the containers

![image](https://github.com/JohnyzHub/Docker/assets/17306379/2c6c5016-009b-4bef-9a71-66436409b65e)

Step into a specific container, in our case we are interested in container with id 0d8564609df6

![image](https://github.com/JohnyzHub/Docker/assets/17306379/eb7f1163-5fb6-4e5e-9a5d-50beb8e90ff0)

The file with extension .log contains all the logs belong to that container. We can open the log file using the cat command as shown below

![image](https://github.com/JohnyzHub/Docker/assets/17306379/e6bdd58b-c6d4-46cb-b83b-3bceb3990df0)

Finally, we can exit this interactive shell using the 'exit' command.


