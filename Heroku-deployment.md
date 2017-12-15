# Deployment in Heroku as docker containers
The application is prepared to be deployed into two different containers: one for the client and the other for the server.

To deploy the server (backend heroku's application should be created first):
- cd /src/server
- heroku login (+fill credentials)
- heroku container:login 
- heroku container:push web -- app (+ your backend heroku's app name)


To deploy the client (frontend heroku's application should be created first):
- cd /src/client
- heroku login (+fill credentials)
- heroku container:login 
- heroku container:push web -- app (+ your frontend heroku's app name) 