1. Install Docker Desktop: https://www.docker.com/products/docker-desktop

2. Install Git: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

3. Install Git LFS: https://git-lfs.github.com/

4. Download the git repo to the local machine:

         git clone https://github.com/Finrod-Amandil/PokeOneWeb.git

5. open powershell/cmd/shell and change into the "PokeOneWeb" directory
![image](https://user-images.githubusercontent.com/21998757/156917485-9770fc71-ad78-4a31-ba57-7bd11d70e830.png)

6. you can now run the initial build for the docker containers (db and backend). This step can take quite a long time on first run, as the database data import is quite slow (10-30 min). This is only done once.

         docker-compose up

7. You should now see the containers in your Docker Desktop window:
![image](https://user-images.githubusercontent.com/21998757/156917645-d63bcee0-ffc5-4040-ae21-50bdbd796474.png)

8. If the docker containers work, you should get an answer in your browser on https://localhost:5001/api/move/getallnames
![image](https://user-images.githubusercontent.com/21998757/156919269-c9f813a8-6fa6-4462-a00a-1bed5080d73f.png)
