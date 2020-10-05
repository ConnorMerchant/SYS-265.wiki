This lab was done in ubuntu version 18.04 there is a lot of documentation for docker online and it is not hard to find a guide. 
https://docs.docker.com/get-started/ this is dockers site
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04 this is the walk through I used for the setup.

Setting up docker had some complications. The first issue I ran into was a problem with getting a 404 error when trying to install ca-certificates I had to use a different set of commands but waht it boiled down to was having it update and install in one go. Im not sure why this issue came up.
The second issue i had was with the wordpress. when i load up my word page it says error establishing a database connection. The issue with this seems to be a password somewhere in a config file or the yaml file to create the wordpress in the first place. when I figure that out I will update this further.

see docker lab for the command solution for the error

docker-compose down -v this should solve it. 

ubuntu page was created for this week as well in my wiki 