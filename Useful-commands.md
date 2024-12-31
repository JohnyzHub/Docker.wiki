#### List IP Address

TO list the ip address of all the running docker containers:

on linux machine:

```
sudo docker ps -q | xargs -n 1 sudo docker inspect --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}} {{ .Name }}' | sed 's/ \// /'
```

on windows machine:

```
docker ps -q | ForEach-Object {
>>     $containerId = $_
>>     $containerDetails = docker inspect -f '{{.Name}} {{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' $containerId
>>     $containerDetails -replace '^/', '' # Removing the leading slash from the container name
>> }
```

![image](https://github.com/user-attachments/assets/4cffa48d-235e-455b-bb34-df033aec1411)

This command displayed the currently running `minikube` container along with it's ip address.

#### Container shell mode

To enter into the container shell mode, and execute the command:

```
docker exec -it <container id> sh
```
we can execute the commands like `hostname` or `ps` from the shell command window.

### Remove images

Delete dangling images

```
docker image prune
```

Delete all images

```
docker rmi $(docker images -q)
```

#### Remove all containers

stop all containers
```
docker stop $(docker ps -aq)
```

remove all containers
```
docker rm -f $(docker ps -aq)
```

#### Create cron job on linux machine

On Linux based systems, 
* Add a shell script file `cleanup-script.sh` with the command `docker image prune`
* Open the crontab editor by running `crontab -e`
* Add a line to schedule the cleanup job to run daily at midnight (adjust as needed):
     ```0 0 * * * /path/to/your/cleanup-script.sh```
