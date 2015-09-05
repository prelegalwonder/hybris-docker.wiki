#Docker in a Nutshell - 

Docker is essentially a suite of tools for building, running and sharing clearly defined (server) processes and managing the data generated therin. It is important to understand that Docker facilitates the abstraction of a process or set of processes much in the same way that a recipe abstracts the final result of a meal. These processes are not special or any different then your typical computing processes. 
<br><br>

Common Examples:
 - Webserver
 - Build process for an application
 - Database
<br><br>

**The advantages and appeal of Docker over traditional computing and server methods are:**
 - _**Configuration Portability**_: You can define a process once, and share that process with anyone who is running docker and they will be able to easily be able to reproduce what you have shared. 
<br><br>
 - _**Runtime Consistency**_: Processes and their data are consistently represented regardless of the configuration of the host system. The "runtime" will be the same set of binaries and configuration regardless of where it is being run, providing optimal consistency and reproducibility.
<br><br>
 - _**Administration Consistency**_: Docker provides a consistent [CLI](https://docs.docker.com/reference/commandline/cli/) and [API](https://docs.docker.com/reference/api/docker_remote_api_v1.20/) for running processes, defining resource constraints and managing data. Regardless of the distribution or version of linux you may be running, the commands will be the same across a single version of docker (and for the most part, remain consistent and compatible across multiple versions of docker).
<br><br>

##At a Low level (Building and Running)

###Docker Image-
[[images/docker-layers-1.png|width=350px]]  [[images/docker-layers-2.png|width=350px]]
###Docker Build-

###Docker Container-

##At a Higher level (Provisioning, Clustering, Orchestrating and Sharing)

###Docker Registry-

###Docker Machine-

###Docker Compose-

###Docker Swarm-

##How is Docker different then existing virtualization?
