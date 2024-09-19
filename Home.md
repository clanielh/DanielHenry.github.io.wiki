# Welcome to the DanielHenry.github.io wiki!


##  Alright so to start I began with using linode the cloud hosting service to using a docker (PaaS) to host a ticketing service for friends and family for any IT services. 


### to begin I started a very low cost linode cloud hosting service with a shared cpu single core 25gs of storage for a very basic platform. 

![image](https://github.com/user-attachments/assets/b06d1412-9692-4403-a6f1-52908d7380e2)

clicking Create and selecting Ubuntu as our operating system started the hosting platform. I wanted to use a linux distribution because its open source and lets be honest linux runs the world. 

Under market place I selected a free to use platform Known as peppermint. A ticketing system that is through linode and created by Jack Andrews.
[url here](https://peppermint.sh/) and the github with more directions here as well https://github.com/Peppermint-Lab/peppermint

Now clicking Launch LISH console to open up the console terminal

![image](https://github.com/user-attachments/assets/0354bfce-faea-4724-aacb-eef6ca68617a)

Now you're want to log in with the command **root** and the password you set up 
![image](https://github.com/user-attachments/assets/6fba80ab-01fa-4ff8-ae31-c214891be36d)
then type the command **docker ps** to see that everything is working properly now you can go to linode and under the networking tab you'll want to copy the reverse DNS and post it as the url with the port that comes up under docker ps

![image](https://github.com/user-attachments/assets/67257a4b-7f08-4060-b540-a8bba72608ae)

however we're going to be following the github directions to ensure everything goes smoothly. Now in our ubuntu machine we'll use the command 
**sudo apt install docker.io docker-compose -y**
wait for install then we'll want to make a directory and get into it. Commands **mkdir peppermint** then **cd peppermint/**

then type **nano docker-compose.yml** and past the config from the github page into the .yml 

`version: "3.1"

services:
  peppermint_postgres:
    container_name: peppermint_postgres
    image: postgres:latest
    restart: always
    ports:
      - 5432:5432
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_USER: peppermint
      POSTGRES_PASSWORD: 1234
      POSTGRES_DB: peppermint

  peppermint:
    container_name: peppermint
    image: pepperlabs/peppermint:latest
    ports:
      - 3000:3000
      - 5003:5003
    restart: always
    depends_on:
      - peppermint_postgres
    healthcheck:
      test: ["CMD", "sh", "-c", "wget --spider $$API_URL"]
      interval: 30s
      timeout: 10s
      retries: 3
    environment:
      DB_USERNAME: "peppermint"
      DB_PASSWORD: "1234"
      DB_HOST: "peppermint_postgres"
      SECRET: 'peppermint4life'

volumes:
 pgdata:`

once thats complete we can go to the ip:3000 which is added into the compose file and log in! default login credentials located on the github page above. 
then finalize with 
**docker-compose up -d**

allow the docker to do its thing. and presto! 

![image](https://github.com/user-attachments/assets/80113ea7-8e82-4a4c-8a4f-2b89cc8427dc)




