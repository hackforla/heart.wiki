# Docker / Heart

## Download [Docker for Windows](https://docs.docker.com/docker-for-windows/)

You'll need Windows Professional. Windows Home only supports [Docker Toolbox for Windows](https://docs.docker.com/toolbox/toolbox_install_windows/), which isn't compatible with Heart.

## Use correct ports
To check your ports, try:
`netstat -a -b`

If it doesn't list any of the ports for Heart development, you may need to add the following ports into your firewall. See instructions [here](http://geekswithblogs.net/AskPaula/archive/2017/06/27/how-do-i-open-a-port-in-windows-10-refused.aspx)
```
3000 //client
4000 //API
8080 //pgadmin
5432 //postgres
```

For Windows computers, when opening any of the local environments for the docker containers, need to use `192.168.99.100` instead of  `localhost`. Read more [here](https://stackoverflow.com/questions/42866013/docker-toolbox-localhost-not-working).

For example:
`localhost:4000` becomes `192.168.99.100:4000`

## Workflow for client container
Changes made with vscode `npm start` wont be seen in the docker version unless you restart it. 
`docker restart heart_node_client`

## Common Docker Commands
`docker-compose build`
`docker-compose up`

Gracefully stops the containers
`docker-compose  stop`

Actually destroys the containers
`docker-compose down`

Checking status of containers
`docker ps`