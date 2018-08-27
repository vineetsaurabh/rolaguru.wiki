npm install -g @angular/cli  

---

cd C:/projects/rolaguru  

rd /s /q client  

----

ng new client  
cd client  

npm install bootstrap --save  
npm install rxjs --save  
npm install rxjs-compat --save  
npm install ngx-toastr --save  
npm install font-awesome --save  
npm install material-design-icons --save  
npm install @angular/animations --save  
npm install @angular/material @angular/cdk --save    
npm install hammerjs --save   
npm install @angular/flex-layout --save  
npm install ngx-bootstrap --save  
npm install ngx-editor --save  
npm install angular2-moment --save  
npm install file-saver --save  
npm install xlsx --save  
npm install chart.js --save  
npm install chart.piecelabel.js --save   
npm install jspdf --save  
npm install stompjs --save   
npm i net -S   

----

Discard all changes in github desktop client  
Take git pull  
fix .gitignore  

----
Modify
angular.json (or angular-cli.json) to add below styles -

"styles": [  
        "./node_modules/ngx-toastr/toastr.css",  
        "./node_modules/font-awesome/scss/font-awesome.scss",  

and below scripts -  

"scripts": [
	"./node_modules/jspdf/dist/jspdf.min.js",  


Modify  
environment.ts to add below property  
export const environment = {  
  baseUrl: 'http://localhost:8080'

or the port number of your server.

----  