Setting up docker had some complications. The first issue I ran into was a problem with getting a 404 error when trying to install ca-certificates I had to use a different set of commands but waht it boiled down to was having it update and install in one go. Im not sure why this issue came up.
The second issue i had was with the wordpress. when i load up my word page it says error establishing a database connection. The issue with this seems to be a password somewhere in a config file or the yaml file to create the wordpress in the first place. when I figure that out I will update this further.

see docker lab for the command solution for the error

docker-compose down -v this should solve it. 