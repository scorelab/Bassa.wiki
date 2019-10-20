## Setting up Bassa using Docker and docker-compose [Recommended]
In order to setup Bassa using docker, install the latest version of [docker](https://docs.docker.com/install/) with [docker-compose tool](https://docs.docker.com/compose/install/) on your machine.
Clone the [Bassa GitHub repository](https://github.com/scorelab/Bassa).
Run the below command to move into the root folder. 
```
cd Bassa
```
We will be using docker-compose tool to build images and finally spin up all our containers and then we can start using Bassa. *docker-compose configuration file* has configuration for each container and you are free to modify it. You can run the below command. <br>

For development:
```bash
docker-compose -f docker-compose.dev.yml up --build
```
You can access the Bassa Web Client at port **3000** served by Gulp. <br>
For production:
```bash
docker-compose up --build
```
You can access the Bassa Web Client at port **80** served by Nginx. <br>
You can run a specific container using docker-compose tool. You can do that using the service names. 

| Service   |      Service Name      |
|----------|:-------------:|
| API server |  api |
| Web client |  web   |
| Database server | db |
| Aria2c | aria2c |

**Usage**
```bash
docker-compose build [SERVICE NAME]
docker-compose run [SERVICE NAME]
```