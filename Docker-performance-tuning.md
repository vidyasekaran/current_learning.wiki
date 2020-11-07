Find using docker stats the  docker container is consuming huge memory and cpu and utilisation of a docker container and u can proceed with further analysis as to why it’s causing issues.

https://youtu.be/h1dum0193hA

Use top cmd and find total ram used and number of process running also
If no top install - apt-get update && apt-get install -y procps && apt-get install -y iputils-ping
Open 2 terminals in one run 

Run below commands in 2 different terminals

1st machine
docker stats - this cmd shows number of process, network io, blocked io,cpu and memory utilisation of all containers running in a server.


2nd machine
docker run -d -name nginx-container nginx
docker exec -it nginx-container /bin/bash




