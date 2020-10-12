What is Gitea? (from the site)

Gitea is a painless self-hosted Git service. It is similar to GitHub, Bitbucket, and GitLab. Gitea is a fork of Gogs. See the Gitea Announcement blog post to read about the justification for a fork.
Purpose

The goal of this project is to provide the easiest, fastest, and most painless way of setting up a self-hosted Git service. With Go, this can be done with an independent binary distribution across all platforms and architectures that Go supports. This support includes Linux, macOS, and Windows, on architectures like amd64, i386, ARM, PowerPC, and others.

For this project I picked Gitea and it was everything it promised to be. 

Done with docker on ubuntu 
prerequisites are a running docker and docker-compose.

Step 1.
create a gitea directory using mkdir 

Step 2. 
cd into the directory you created

Step 3. use vi to create and configure the setup file 
command bellow to create and edit file
vi docker-compose.yaml 
and use the link bellow for code to fill the file
[docker-compose.yaml](https://github.com/ConnorMerchant/SYS-265/blob/master/Gitea%20config%20file)
use wq to save and exit when finished

Step 4. Run gitea
run the command bellow
sudo docker-compose up -d

Step 5. Webgui configuration
using a browser 
go to the web address of you docker in my case it is https://docker01-connor:3000/

Step 6. Configure GiTea how ever you like it is up and running now

Helpful resources

https://docs.gitea.io/en-us/install-with-docker/
https://www.youtube.com/watch?v=y9zDbMkuXdE

