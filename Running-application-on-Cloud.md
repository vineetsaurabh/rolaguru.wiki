### Server Instance  

cd /rolaguru/server
gradle bootRun

### Client Instance  

cd /rolaguru/client/src/environments/
sudo vi environment.ts

change baseUrl: 

http://<Public DNS (IPv4)>:port of server instance

./runClient
enter <Public DNS (IPv4)> of client instance