# tl;dr, linux version

    $ sudo docker run --name postgresdb -p 5432:5432 -e POSTGRES_PASSWORD=mysecretpassword -d postgres
    $ export DATABASE_URL="postgres://postgres:mysecretpassword@localhost:5432/postgres"
    $ grails run-app

# tl;dr, osx version

    $ $(docker-machine env dev)
    $ docker run --name postgresdb -p 5432:5432 -e POSTGRES_PASSWORD=mysecretpassword -d postgres
    $ export DATABASE_URL="postgres://postgres:mysecretpassword@`docker-machine ip dev`:5432/postgres"
    $ grails run-app

# The long version

On linux, it's really as simple as making sure you've got docker installed and running (instructions here), and following the tl;dr above.  If you're on windows or osx, you'll need docker-machine installed, and you'll have a little more work to do.

## docker-machine

docker-machine is the replacement for boot2docker, and it's currently in beta.  It lets you start and manage small docker-running vms locally (typically via virtualbox) or remote (eg. on aws).  It adds some pain in working with docker, unfortunately, since you have to reference the machine's ip, rather than just using localhost.

Start by following their [install instructions](https://docs.docker.com/machine/#installation), and continue by following their [getting started](https://docs.docker.com/machine/#getting-started-with-docker-machine-using-a-local-vm).  You should now have a working dev vm, and running `docker-machine ip dev` should print out the ip of the vm.

If you want to play with docker, all you need to do is source the environment variables for the vm.

    $ docker-machine env dev
    export DOCKER_TLS_VERIFY=yes
    export DOCKER_CERT_PATH=/Users/dab178/.docker/machine/machines/dev
    export DOCKER_HOST=tcp://192.168.99.100:2376
    $ $(docker-machine env dev)
    $ docker ps
    CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS              PORTS                    NAMES
    04a0e37ec3e5        postgres:latest     "/docker-entrypoint.   About an hour ago   Up About an hour    0.0.0.0:5432->5432/tcp   postgresdb

Last, if you want to get a command line shell for postgres.

    $ psql -h $(docker-machine ip dev) -U postgres -W postgres
    Password for user postgres:
    psql (9.4.1)
    Type "help" for help.
    postgres=#

## Bonus points: running the app in a tomcat container (assumes you're in your capstone checkout directory)

    $ grails war
        <SNIP>
    $ docker build -t surnorte/capstone .
    Sending build context to Docker daemon 128.4 MB
    Sending build context to Docker daemon
    Step 0 : FROM tomcat
     ---> 245143e4a281
    Step 1 : COPY ./target/capstone-0.1.war /usr/local/tomcat/webapps/capstone.war
     ---> Using cache
     ---> 5a18fcd48afd
    Successfully built 5a18fcd48afd
    $ docker run -e "DATABASE_URL=postgres://postgres:mysecretpassword@db/postgres" -p 8888:8080 --link postgresdb:db --rm --name tomcat-capstone tomcat
    $ curl -I http://$(docker-machine ip dev):8888/capstone
    HTTP/1.1 302 Found
    Server: Apache-Coyote/1.1
    Location: http://192.168.99.100:8888/capstone/
    Transfer-Encoding: chunked
    Date: Tue, 24 Mar 2015 03:26:37 GMT