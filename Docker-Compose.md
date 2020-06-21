* [Docker Compose Installation](https://docs.docker.com/compose/install/) 


Docker compose is a tool for defining and running multi-container docker applications using '.yml' file on a single docker host.

**Steps to be followed:**

``Run this command to download the current stable release of Docker Compose:``

> $ sudo curl -L "https://github.com/docker/compose/releases/download/1.25.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose


``Allow executable permissions to the binary:``

> $ sudo chmod +x /usr/local/bin/docker-compose


``Test the installation.``

> $ docker-compose --version
