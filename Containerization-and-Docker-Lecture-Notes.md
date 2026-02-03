### Containerization 

It's a solution, Containerization packages code and dependencies together into a single unit, solving software dependencies varying across environments 

Containers share host the OS kernel; VMs require a full OS stack for every instance

### Real world applications

* Micro-services: breaking monoliths into independent services (netflix, uber)
* Orchestration: managing thousands of containers automatically (k8s)

### Key Terms: image vs container

* Image: Cookie cutter, read only template
* Container: Cookie cut, runnable instance, able to run multiple instances, delete this and the image remains
* Dockerfile: The recipe for a docker image

### Networking
Port mapping:

User/Client -> Host System( host External port 8080 -> docker proxy -> container (internal port 80 -> app))

Inside app container process list the app process is 1, outside its random

Using those PIDs you can map to internal and external port to let clients in to access and apps out to supply