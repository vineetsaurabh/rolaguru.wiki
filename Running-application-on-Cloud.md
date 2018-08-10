### Server Instance  

cd /rolaguru/server
gradle bootRun

### Client Instance  

sudo vi rolaguru/client/src/environments/environment.ts

change baseUrl:  
http://<Public DNS (IPv4)>:port of server instance

./rolaguru/runClient
enter <Public DNS (IPv4)> of client instance

or simply  
./rolaguru/ClientRun