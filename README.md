# Demo Storeing urls app 


# Prerequisites 
##  Fronented : 
- Node JS
- Angular cli (we use anguar 22)

## Backend
- Python 3.13 
- uv 

# DB
- Postgress 18 

# How to install 
## DB: 
Create yout DB instance and create a database with his own user and role, after run the DDL seed file placed in /db/, create your urland keep it for the backend 

## Backend
go to the backend folder and install all uv deps and evariorment with the command "uv sync " and create your own .env file copying the exemple.env present in backend folder and place it in the same path 

## Frontend 

go to the Frontend folder and install all the deps with "npm install"


# How to run 

## BE 
got oto the foler BE with your prefered command line and use the following command "uv run fastapi dev" if you want to run it in dev mode, otherwise remove "dev" from he command . 
Please note that if the databse is not reachable or there are not the corrent permissions or user the app  will not start 

## FE 

once installed all deps you can go to frotnend folder and run the fronend with "ng serve", please verify if the backend is lissening to the same addres as he proxy-conf.file