# Demo Storing urls app 
## Why this app exist 

this is a Simple CRD app that manages urls in a table, this is the base for the final objective better put hands and learn python backend developing and refresh angular newer version

in this repo has not been used any kind of Coding Agent or Assisted coding to code the app for itself but only as a read only review in order to give some tips for learning a new language for the scope, it has not been used more for project itself, this is about to learn not to do the best code in all Githab

# Prerequisites 
##  Fronented : 
- Node JS >= 22.22.3
- Angular cli (we use anguar 22)

## Backend
- Python 3.13 
- uv 

# DB
- Postgress 18 

# How to install 
## DB: 
Create your DB instance and create a database with his own user and role, after run the DDL seed file placed in /db/, create your urland keep it for the backend 

## Backend
go to the backend folder and install all uv deps and evariorment with the command "uv sync " and create your own .env file copying the exemple.env present in backend folder and place it in the same path 

## Frontend 

go to the Frontend folder and install all the deps with "npm install"


# How to run 

## BE 
go to the foler BE with your prefered command line and use the following command "uv run fastapi dev" if you want to run it in dev mode

Please note that if the databse is not reachable or there are not the corrent permissions or user the app  will not start 

## FE 

once installed all deps you can go to frotnend folder and run the fronend with "ng serve", please verify if the backend is lissening to the same addres as he proxy-conf.file


# Standard ports and healtz api 

health endpoint : /api/healthz
FE standard port : 4200 
BE standard port : 8000

## ADRS 

i choosed postgress for practice with an open-sourced alternative and practiced roles and permissions wit one of the most used databases. 
A similar motivation we used the library psycopg for manually use sql quarys and managing pool connections

The errors are vary basic for the scope of this app for the reason he looking the app itself we dosen't need and kind complex error managing 

To simplyfy the cors for dev we used the option to admit proxy-conf.json in the frontend instead managing the cors in the backend