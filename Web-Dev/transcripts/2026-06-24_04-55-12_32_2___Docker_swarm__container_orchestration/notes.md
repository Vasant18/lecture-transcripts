# 32.2 | Docker swarm, container orchestration

## [00:00]
Kubernetes or if you did not understand Kubernetes then this is a good introduction to container
orchestration. This is Docker's container orchestration engine but before we get into
these heavy terms let's understand first what is a container orchestration engine, what is Docker
swarm, what is Kubernetes, how are they different. In fact there are four things we need to
understand. We need to understand what is Docker then we need to understand what are container
orchestration engines then we need to understand Docker swarm then we look at Kubernetes. Okay these
## [00:30]
are the four high level jargon you need to know of before you are thinking of diving into you
know Kubernetes or Docker swarm. Let's kick things off with Docker. What is Docker? Docker lets
you containerize your apps. This is something we have done many times now we have containerized
our Node.js applications, Next.js applications. We have published them if you remember we published
our images over to Docker hub and then from Docker hub we have pulled our images onto EC2 machines
and we have run these images rather than running Node.js processes on our EC2 machine. Docker lets
## [01:00]
you simply containerize your applications, publish them over to Docker hub and pull them on your
let's say EC2 machines or other places. What are container orchestration engines? Here once
you have created a container once you have containerized your application you are using a very raw way
to deploy to EC2 machines. What if there was something else? Kubernetes, Docker swarm. That would let you deploy your applications.
If you have three EC2 machines, what if you could have a container orchestration engine? Key word here is orchestration. What does orchestrating
mean? Putting containers on various machines. Orchestrating containers. Once you have containerized your application, how can you put those containers on various machines?
## [01:30]
That is what container orchestration means. And that is what container orchestration engines let you do. Given a container, how can you deploy that container to various machines?
Now you might ask Akirat, that's what I was doing here as well. But you are doing that here manually. Here you are running the command Docker run, you know, next dash
app let's say -p 3000:3000. This is the command that you are running, manually. You are manually
running Docker run commands. If this container ever went down, you are screwed, your website is down, you have to reassess into the machine, rerun the application. But container orchestration engines are self-healing. If a container ever goes down, then the container orchestration engine understands.
## [02:00]
So the container is down, I need to bring it back up. That is why it is a good idea to use these rather than yourself manually running Docker containers.
Docker, Swarm and Kubernetes are two container orchestration engines. This one is slightly harder to understand. This one is slightly easier to understand. But this gives you a lot of flexibility, a lot of constructs to do things like, you know, load balancing.
If a request is coming, how can it get load balanced across various containers that you might have? It gives you auto scaling. If you have too many users on your website, you can auto scale the number of containers up. It gives you resource limitations.
## [02:30]
A single container should not be able to take more than let's say, 2 GB memory. Things like these. That is what Kubernetes lets you do. Docker Swarm, think of as a simpler version of Kubernetes.
It doesn't give you so many things, but it gives you a good introduction to why container orchestration engines are good. But should you use Docker Swarm? Almost never. You should stick to Kubernetes has a lot of, you know, a lot more community tools that, you know, you will make your life easier as time goes by, compared to if you're sticking to Docker Swarm.
So what is Docker Swarm? It is a container orchestration engine. Very similar to Kubernetes. The reason it's called Swarm is because of a swarm of bees. Just like a swarm of bees creates, you know, a cluster or a house.
## [03:00]
A swarm of containers is what Docker Swarm lets you create. It is not used as often. Kubernetes has picked up most of the heat. Core concepts that you need to know of, the jargon that you need to know of.
If you remember Kubernetes, what was the jargon we learned about? Pods, master nodes, worker nodes, clusters, deployments, replica sets, services, ingress, the list goes on.
This is just some of the jargon, new things that we had learned during Kubernetes. Similarly, we're going to learn some new things. Here, much simpler than Kubernetes.
## [03:30]
We have to understand services, tasks and containers. Hopefully containers we already understand. We just have to understand services and tasks.
This much is good enough for you to be able to start any full stack application inside a Kubernetes cluster. Sorry, a Docker Swarm cluster.
What are the differences between Docker Swarm and Kubernetes? Kubernetes is very hard to understand. There is a very high learning curve. Much easier to understand Docker Swarm. Much easier to bootstrap your Docker Swarm cluster as well.
Much more prod ready, adopted and used this is. Prod ready basically means, you know, as the number of use cases that you have grow, you have a bunch of community tools that will help you out versus not as many community tools, you know, very restrictive set of things that you can do here.
## [04:00]
Supports auto scaling. You have to scale this manually. Need to install kubectl to understand it. A bunch of CLIs. This directly works with Docker. So the only big benefit here is you don't have to understand a bunch of new things. You don't have to install a new CLI on your machine like kubectl. If you have the Docker CLI, you are sorted. You are good to go. Cool. That is a brief introduction of Docker Swarm.
Let's get into the architecture. We can understand this from the high level. You don't have to dive as deep as the Kubernetes architecture here. But at a high level, when you are starting a Docker Swarm, you will have a bunch of nodes. There will be a bunch of managers that you will have running. Think of this very similar to the control pane in Kubernetes, the master node in Kubernetes, whose job is to orchestrate containers.
## [04:30]
on a worker nodes. So what are the two types of processes you start? You start managers, whose job is to take requests from users, understand. We have to start three containers of this, let's say, next application and worker nodes are where you are actually executing your workload. Manager nodes handle cluster management tasks, things like maintaining the cluster state.
At a high level, when you are starting a Docker Swarm, when you are starting a Docker Swarm, you will have a bunch of nodes. There will be a bunch of managers that you will have running. Think of this very similar to the control pane in Kubernetes, the master node in Kubernetes, whose job is to orchestrate containers on worker nodes.
So what are the two types of processes you start? You start managers whose job is to take requests from users, understand. We have to start three containers of this, let's say, next application and worker nodes are where you are actually executing your workload. Manager nodes. Handle cluster management tasks, things like maintaining the cluster state.
## [05:00]
And scheduling services, what are services? We will get to in the next slide, but basically a bunch of containers that you have to start. Worker nodes, these things right here, are the nodes, are the instances. Worker nodes are also instances of Docker Engine, whose sole purpose is to execute containers. Very similar to worker nodes in a Kubernetes cluster.
Let's understand three services, tasks and containers. Containers, I am hoping you already understand by now. It's a Docker container that you have a name. What are services and tasks? To deploy an application image when a Docker Engine, when Docker Engine is in Swarm mode, you can create a service.
## [05:30]
Frequently a service is the image for a microservice within the context of some larger application. Too much jarkan here. Let's understand this figuratively.
You create a service that looks something like this. Okay, I want to start three Nginx replicas. What does replica stand for if you remember from Kubernetes days?
The number of copies that you want of this specific service running. This service creates tasks. Okay, we have three tasks now that we have to run. Each one of them will start a Nginx container.
So what is a service? The service is the most high-level thing. It's very similar to a deployment in Kubernetes, right? Where you specify, or a replica set in Kubernetes.
You specify, I want three replicas of Nginx running. And then three tasks get created on the set of available nodes. Each one of them is running your final container that your service has described.
## [06:00]
A service is the definition of how you want to run your application in this form. It specifies the desired state. I want three Nginx replicas. That's my desired state, including the number of replicas, the image that you want to run, the command that you want to run, other configuration things.
Tasks. A task is a single instance of a service running on a node. A single instance of a service. How many instances do we need here? Three.
A task is a single instance of, you know, these services that you have to run. Each task represents a container and its associated metadata.
## [06:30]
When you create a service with multiple replicas, Docker Swarm creates a task for each one of them. A service creates various tasks and these tasks are for containers.
Container is the running instance of the Docker image. Each task maps to one container. This task is running this container. This task is running this container.
The Swarm orchestrator ensures the tasks and thus the containers are distributed across the nodes in the Swarm according to the
defined specification. That's a brief of one of the three jargon that you have to know.
Orkirat, very, very high level. Yes.
You don't have to understand this as well as you had to understand deployments, replicas, pods, nodes and clusters in Kubernetes.
Here, the thing that you have to understand is you create a service. Service creates a task. Task creates containers.
## [07:00]
What happens in Kubernetes? In Kubernetes, you create a deployment which creates a replica set, which creates a bunch of pods.
What happens in Docker Swarm? You create a service which creates a bunch of tasks which start your containers.
Cool. So what do you have to create in Kubernetes to start your application or deployment, which eventually starts pods?
What do you have to create in Docker Swarm? A service which eventually starts containers.
Let's see. How can you create a Docker Swarm? How can you create? Very similar to how do you provision a Kubernetes cluster in the past?
How can you provision a Docker Swarm which has, let's say, two nodes? I can start this locally on my machine as well.
## [07:30]
Or I can start this on an AWS, you know, a bunch of virtual machines.
I'm going to start it here. Feel free to run the same steps locally.
You know, as long as you have two laptops or two machines, you can create a multi-node setup, a two-node Swarm.
If you want to just try it locally, you can also have, you know, a single node Swarm as well.
Step one is create two EC2 machines and install Docker in both of them.
Thankfully, I've already done it. I have Docker Swarm 1, Docker Swarm 2.
How did I create these? I click on launch instance. I give it a name, Docker-form-1.
Selected Ubuntu over here. Selected a size, let's say, you know, small. Selected a key pair.
Even if you don't have a key pair, it is fine. You can connect without a key pair as well.
## [08:00]
These key pairs let you connect to your virtual machine that you're starting.
I created a slightly complex security group. We will get to this eventually because we need, you know, some ports of our machines open.
And lastly, you know, ATB is fine. I clicked on launch instance.
That is how I started two instances of mine. These are the two instances that are currently running.
And once these were installed, I SSHed into them. How can you SSH into them?
If you use a key pair, use your key pair to SSH into them. If not, just click on connect over here.
Then click on, you know, connect using EC2 instance connect. That also works.
That will also give you shell access to your virtual machine. So you can do this or just connect to it locally.
## [08:30]
Either way, I'm connected to it locally, but even if you run this, you can run the same commands over here.
Locally, I have two terminals open. One connected to machine number one, one connected to machine number two.
The next step was I installed Docker in both of these very easily.
You know, I used snap to install it. So the command that I ran was sudo snap install Docker.
For you, there are various ways to install Docker. It doesn't matter.
Just make sure both the machines have Docker. This is the first benefit of using Docker form.
You don't have to install cube metal separately or separate CLI. As long as you have Docker, you're good to go.
What is step two? Step two is actually starting or initializing your swarm.
On one of these machines, the machine that you want to make the master, run Docker swarm in it.
## [09:00]
Now I don't have Docker in, you know, admin mode here. So I will have to do sudo docker swarm in it.
Ideally, you should just fix the permissions for Docker or, you know, just run it using sudo.
Which means super user do docker swarm in it. What does it say? It says current node is now a manager.
To add a worker to this swarm, run this command. So what do I have to do on my second machine?
This has started my first node, but I want a cluster of machines and hence I can copy this command over to my other machine and run it over here.
The only difference is two things you have to worry about here. This is the master node.
I'm about to start this as a worker node. This node is about to join this node in my Docker swarm.
## [09:30]
I'm trying to, what am I trying to do? I've started one machine in my Docker swarm.
I'm trying to connect my other machine to the Docker swarm so that I have two worker nodes, one master node and two worker nodes.
If you remember from the architecture, what did the architecture look like?
We had a bunch of master nodes or manager nodes, a bunch of worker nodes.
We already have a manager and a worker right now. I am trying to add another worker node to my two node swarm.
How can I do that? The command is this. But before you do that, you have to do two things.
Number one, replace this private IP with the public IP of the machine. This is my machine right here.
And by default Docker gave you the private IP. How can I find the public IP here? Just go to the AWS dashboard.
## [10:00]
Go to your machine. Now one of these two machines is my master node.
Most probably, you know, what was the private IP that it gave me? It gave me 172.31.38.24.
What is the private IP of this guy? 31.38.24. So this is the right machine.
It gave me the private address. I need to replace it with the public address of this machine.
So replace this private address, this address right here with the public address.
Oh, it's easy. Copy this. Paste.
And second thing you have to do, which I have already done, but you need to make sure this master node that you have, this has 2377 port open.
## [10:30]
If you look at it, where am I trying to connect to it? 2377 port.
Which means this machine needs to have 2377 port open. In fact, it also needs to have HTTP and HTTPS ports open.
So HTTP port 80, HTTPS, 4443 and port 2377. All three of these should be open on my master node.
On my worker node, if you look at the security over here, just let's say 80 and 443 are good enough.
Here also, if you want to start 2377 as well. Cool.
How do you change these? Just click on the instance, go to security, open the security group.
## [11:00]
Click on edit inbound rules and just add, excuse me, add more inbound rules over here. Cool.
After you've done these two things, number one, replace this with a public IP. Number two, open the port this thing on your machine.
Click enter. Make sure you add sudo in front of it. And now it says, this node joined the swarm as a worker.
If I do sudo docker node ls, it shows me, okay, we have two ready machines.
We have two nodes in our cluster. This and this are now part of this form.
## [11:30]
Why is this beneficial? Because you can scale horizontally.
You can increase the number of nodes in your docker swarm as your workload keeps on increasing.
Very similar to Kubernetes, right? In Kubernetes, we saw node auto scaling.
We saw how you can increase the number of nodes. Similarly here, you can manually provision more and more nodes.
I can add a third node over here, around the same command over here.
That third node will also become part of my docker swarm.
Now let's deploy an application. We've been able to join. We've been able to see that we have two nodes.
Let's deploy an application. What is the command?
Docker service create. We are creating a service.
Service will automatically create tasks, tasks will automatically create containers.
Three replicas I want to create. This is the name of my deployment or whatever service in this case.
## [12:00]
And this is the port mapping. Let's say we replace this with 80:80.
And then Nginx is the final container image that we're running.
There are too many things here. Let's discuss them one by one.
Docker service create. Now this service is not similar to Kubernetes services.
Kubernetes services are for networking.
Docker swarm services are for creating tasks.
So we are creating a service. We want three replicas of it.
Very similar to what was done over here we wanted.
Three replicas. What is the final image that we are creating?
We are creating the Nginx image. What is the name that we are giving to our service?
Hello world. And this is the port mapping.
Anything that comes to localhost:3000 on the machine should go to port 80 on the Nginx container.
## [12:30]
Let's copy this. Let's run it.
The one thing I'm going to do is replace port 3000 over here with port 80.
So that any request that's coming directly to the machine on port 80 goes to the Nginx container.
Again, of course, I need to replace this with sudo.
I'll prefix this with sudo.
And as you can see, it's slowly starting our tasks or creating tasks which are starting the containers.
It says services converged. Let's do a sudo docker ps over here.
Can you see one Nginx container is running here?
What about my other machine? sudo docker ps.
There are two Nginx containers running over here.
What does that tell you?
## [13:00]
These two machines are indeed connected.
They are part of the same docker swarm.
I created a service over here.
It started one container over here.
It started two containers over here.
If I go to any of these machines on port 80 now, I repeat.
If I go to either this machine or this machine on port 80.
Let's do that. Let me copy the URL, the domain name.
If I go here, it says welcome to Nginx.
If I go to the other one, it says welcome to Nginx.
So what does that tell you?
That tells you, you know, you do not have to create any separate services like you have to do in Kubernetes.
You do not have to expose your application.
It is exposed by default.
And it is running out, you know, in this case Nginx container.
## [13:30]
In the future, you might have your own containers.
You might create your own custom application.
And that might be something that you'll be running.
Let's try some experiments.
Let's, you know, try to delete this container.
sudo docker kill container.
sudo docker kill container.
Now I deleted two containers.
Let's say the container crashed by default.
What do you think happens?
It is a container orchestration engine.
It will restart the containers.
As you can see, one of them came back up.
If I try it in some more time, the other one shifted over here.
So it automatically restarts the containers if they ever go down.
You know, that is what a container orchestration engine is supposed to.
It is supposed to orchestrate containers.
One of them goes down, it brings them back up.
## [14:00]
If I go back to my, you know, any, each one of, any one of these URLs, the application is still up.
Of course, if I kill all three of them together, then for some five seconds, 10 seconds, you will see the website being down.
But it will still bring it back up automatically.
How do you delete a service?
How do you get rid of a service?
Docker service rm hello world.
If I run sudo docker service rm hello world, it will delete all of the containers.
There is nothing running our application anymore.
That is how you get rid of your service and everything.
All your application gets downscale back to zero.
This is how Docker swarm works.
Is it very similar to Kubernetes?
Yes.
## [14:30]
Does it give you everything that Kubernetes does?
Probably not.
You know, spend some more time learning Kubernetes and just deploy that.
Or if you want some leaner, you know, container orchestration engines, use something like ECS.
ECS will restrict you to Amazon, but, you know, it's still easier or, you know, more maintained, I would say, than something like Docker swarm.
This is just a good introduction to container orchestration engines.
But I'd rather spend my time, you know, on learning something like Kubernetes, spending some time there and then going.
Cool.
That's all I had here.
One thing make sure you do is terminate all of your instances.
Else, you know, of course, you will have to incur the cost here.
So make sure you terminate all the instances that you might have brought up during this experiment.
## [15:00]
With that, let's end it.
I will see you guys in the next one.
Bye-bye.
Bye-bye.
