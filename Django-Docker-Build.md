1. The first step to building this was creating an empty directory to use for the dockerized application. Then I created a file called “Dockerfile” in that directory. Make the edits as seen in my file. Here is the Dockerfile I created [Docker File](https://github.com/gabequinto/SYS-265/blob/main/Dockerfile). 

2. Next create a new file in the same directory named “requirements.txt” and make the edits as seen in my file. Here is the requirements file that I created [requirements.txt](https://github.com/gabequinto/SYS-265/blob/main/requirments.txt).

3. Next create a file called “docker-compose.ym”l. Make the following edits to the compose file as I did. Here is the compose file I made with changes to the user and password [docker-compose.yml](https://github.com/gabequinto/SYS-265/blob/main/docker-compose.yml).

4. Next we will run the command:
“sudo docker-compose run web django-admin startproject composexample” .

5. After this navigate to the file “composeexample/settings.py”. Inside of the file make the following edits to the “DATABASES” [settings.py](https://github.com/gabequinto/SYS-265/blob/main/settings.py).

6. Next run the command “docker-compose up”


7. Finally navigate to http://localhost:8000 to see your Django page. 
