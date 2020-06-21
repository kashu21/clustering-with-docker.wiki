**Deploying a Docker Swarm cluster**


*  Docker Swarm is a native clustering system for Docker. It manages multiple Docker hosts participating in the cluster behave as a single virtual host. It consists of multiple Docker hosts that run in swarm mode, acting as either manager or workers or performing both roles. In Docker 1.12 and higher, Swarm mode is integrated with Docker Engine.  For swarm cluster creation, the following ports must be available.

   *  TCP port 2377 for cluster management communications 
   *  TCP and UDP port 7946 for communication among nodes
   *  UDP port 4789 for overlay network traffic

 **How to initialize a Docker Swarm**

   ``Open a terminal and run below command in the machine which is required to run as manager i.e. Manager node initializes a swarm cluster.``

   >  $ docker swarm init --advertise-addr 192.xxx.xxx.xxx:2377
      
Swarm initialized: current node (ljzebxs4pqufumo7i417t4fg3) is now a manager.


`To add a worker to this swarm, run the following command:`

 > $docker swarm join --token SWMTKN-1-0h7mj6yt0jhxxhd35vldz28uceixca0o0m54dcd9pnzz3y6vtl- 
    377krhkekcxvwccgyv18x7x3a 192.xxx.xxx.xxx:2377    


The “--advertise-addr” flag configures the manager node to publish its address as 192.xxx.xxx.xxx. The other nodes in the swarm must be able to access the manager at the IP address. 



`Follow the below instructions and run the command on a Docker host to create a worker node.`

> $ docker swarm join --token SWMTKN-1-0h7mj6yt0jhxxhd35vldz28uceixca0o0m54dcd9pnzz3y6vtl-377krhkekcxvwccgyv18x7x3a 192.xxx.xxx.xxx:2377    



`Use the below command to view information about swarm nodes:`
> $ docker node ls

`A node can leave the swarm or can be removed only by a manager node.`

> $ docker swarm leave      (worker node leaving swarm; for manager node, use '-f' option)

> $ docker node rm node-id  (manager removing a worker node)








      

