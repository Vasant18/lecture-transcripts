# 28.1 | Kubernetes Part 3

## [00:00]
to be hard. Promoter will be part three. You know, they're all one after the other. So make sure if
you skip any one of these classes, which is last Saturday or Sunday, most probably you should just
drop off at some point. Feel free to try out for a while and see if you're able to understand things,
but you know, we're going very sequentially, which means if you don't know any one of these things,
these are things that we did already last week. That includes clusters, nodes, pods,
deployments of data sets, and services. I'm missing one thing here, services. If you don't
know any one of these, or you know, if some of these you've never heard of, then feel free to
drop off. If you don't know all of them, you were here last week, then you're good to go.
What we're doing today includes namespaces in Kubernetes, ingresses and ingress controllers,
## [00:30]
config maps and secrets. This is what we're doing today. What we're doing tomorrow is certificate
management. How can you add HTTPS to your Kubernetes deployed applications? Volumes and persistent
volumes. How can you create databases, which is something you shouldn't do ideally, but good thing
for us to know. How do you use volumes and more specifically persistent volumes to persist data in
Kubernetes? And lastly, resource management. How do you restrict certain pods to only be having,
you know, 8 GB of memory or one CPU that they can use at a time. This will be followed by a bunch of
offline videos or, you know, if you don't get the time, then of course, this will be live next week,
but I don't want to stretch Kubernetes for too long. So, horizontal pod autoscaling, node autoscaling
## [01:00]
and a few labs on real code bases. Most probably this lab is going to be on the lead code forces
project that has happened on YouTube. It's a decent project, has a bunch of microservices. So,
Kubernetes, writing the manifest files for it, is going to be a lab/assignment. Most of the
times when you develop things, they're called labs. This will also come next week and then,
we'll see if we have to do more in Kubernetes, but I think this would be a great, you know,
starting point or even ending point for Kubernetes. Again, to recap, if you don't know any one of these,
I will be recapping this today, but you know, not too much index.
## [01:30]
So, if you don't know any of these, it's going to be a little bit, you know,
that's going to be a little bit, it's going to be a little bit, it's going to be a little bit,
it's going to be a little bit, it's going to be a little bit, it's going to be a little bit,
it's going to be a little bit, it's going to be a little bit, it's going to be a little bit,
## [02:00]
it's going to be a little bit, it's going to be a little bit, it's going to be a little bit,
it's going to be a little bit, it's going to be a little bit, it's going to be a little bit,
it's going to be a little bit, it's going to be a little bit, it's going to be a little bit,
so, let's go.
## [02:30]
The reason we'll be recapping this is because from services is when we will move on to
ingresses, the first thing we have to learn for today, what is the first thing we're learning today?
We're learning ingresses and ingress controller. To understand ingress and ingress controller,
we first need to understand what are some downsides of using services, that is why we'll first be going
through everything from top to bottom, eventually reaching services and then move on to ingresses.
Let's get right into it, let's recap everything we've done until now, the slides are here for last
## [03:00]
week, feel free to go through them, feel free to go through the videos. The first jargon we learned
about last week was something called a cluster. Now when you're using Kubernetes, the first thing you
do, if you ever open any cloud provider like Amazon, GCP or you know if you're working locally on your
machine, the first thing you have to do is you have to create a Kubernetes cluster. What is a cluster?
It's just a bunch of machines that you start. If I go over to a cloud provider like Walter,
which is very similar to you know AWS, you will see a section over here called Kubernetes. AWS has a
## [03:30]
similar section called EKS, Google Cloud has a similar section, DigitalOcean has a similar section and
when you go here, the first thing it tells you to do is add a cluster. It doesn't say start a machine,
it says start a cluster of machines, start many machines and once you go through the steps over
here, you eventually get a full-blown cluster to deal with. I am going to create one today on the
internet, you don't have to, you can start it locally if need be or if you want you know go to
Walter with me, they have some hundred dollars of credit and feel free to create one with me really quickly.
I'm going to name this week 28, I'm going to select Mumbai as the location, I'm going to select
only two nodes just to save some money for me and I'm going to name this node pool as week 27 or 28.
## [04:00]
It tells me you'll be charged 90 dollars a month because I'm starting two 45 dollars per month
instances. If I click on deploy, it starts a Kubernetes cluster, it does not start one machine,
it starts two machines for me, if needed I can add more machines in the future. That's what a Kubernetes
cluster is, I just started one on the internet. Slowly we'll build up and you know try to deploy an
application here. Next jargon to run about is nodes, name is pretty self-explanatory, when I created this
Kubernetes cluster, I selected two amount of nodes, if I go to my compute section over here which means
the machines that I have, you will see two machines are now starting for me, each one of them is called
## [04:30]
a node, a cluster has multiple nodes and we just started two. Pods are the first slightly hard to
understand concept that we understood, every cluster has multiple nodes and the final application that
you deploy, let's say I deploy my express server over here, will be deployed in a pod, a pod is the
smallest execution unit inside Kubernetes, a cluster has various nodes, a node can have various pods and a
pod can have multiple containers inside it, I can start a back-end container, I can also start a
front-end container inside my Kubernetes pod that I am starting. This is the first uphill battle to
## [05:00]
understand what a pod is. In the next slide, we will also connect to our cluster and try to start some
pods in there. Next thing we understood was replica sets, as the name suggests, if you want to start
multiple pods of the same type, if I want to scale my application, if I want to start three pods running
my back-end code, I can create a replica set, replicas mean duplicates, a replica set means I want to
create a set of duplicate pods and if I set the replica number to be three, three pods start in my
Kubernetes cluster, they might start on different nodes, they might start on the same node but I see
## [05:30]
three pods running, if I change this number down to one, the replica set is able to delete two of
my pods and only a single pod works. If I increase this to four, it will take care of starting
four pods for me. So it makes our life easier as the developer. Okay, I just have to change the number
over here. The replica set controller takes care of changing the number of actual pods. And the last
thing we learned about, not the last, second last thing we learned about was deployments. Here rather
than directly creating a replica set, create a deployment. I am deploying my backend application.
## [06:00]
Here, mention I want three replicas and this deployment will create a replica set, which in turn will
create multiple pods. I repeat, just create a deployment and set replicas to be three here.
This will create a replica set. Once the replica set is created, this will create the pods. Akira,
then what is the difference between deployment and replicas set? The answer is that whenever you do
an update, whenever your backend application updates, someone pushes some code on GitHub,
the deployment will create a fresh replica set. It will say old one also stay there, it will create
a new one and the new one will now start one pod to begin with. The deployment will check,
is this pod healthy? If this pod is healthy, then it will downscale these replicas down to two,
## [06:30]
increase the number of replicas for the new deployment. If the second pod is healthy,
then it will slowly downscale this. It will let you do rolling updates. Why do you use deployments?
Because deployments let you do rolling updates. They make sure here, if you have deployed a new
version, they will first create a replica set with the new version. Only if the pods that are starting
are healthy, will it slowly downscale this replica set, upscale the new replica set. So replicas let
you orchestrate pods, deployments let you orchestrate replica sets. Lastly, the thing that we understood was
services, which is here until this point, until deployments, you can start a bunch of pods,
## [07:00]
you have many pods running your backend code, but you can't visit them. You can't send an HTTP
request on www.google.com that will reach this specific pod or whatever domain name you might have,
www.ankitizen.com. To make sure that request reaches here is where services come into the picture.
When you create a service, it exposes your pods over the internet. You can start to hit one of your
nodes IPs on a certain port and this request will route to one of your pods. This is how you can actually
access your pods. Services were of three types, if you remember, cluster IP service, which was used
## [07:30]
for internal communication. If there are these three pods that I want a fourth pod in a different node
to talk to them, I can create a service, I can create a service, the fourth pod can talk to this service,
which can load balance load amongst three pods. If I want to do only internal communication, which we
want for a while, we will do it when we bring in the database, but before that we don't have to worry about
internal communication. When I want to do internal communication like this, is when you create a cluster IP type of service,
I repeat, if I have two nodes, node number one, node number two in my Kubernetes cluster,
## [08:00]
and let's say I have three back-end pods running over here, two over here, one over here, okay.
Three back-end pods running, and I started a fourth pod called, you know, front-end let's say,
or back-end two. I can create a cluster IP service, I can create a service
of type cluster IP, the name itself says cluster IP, and IP that is accessible inside my Kubernetes
cluster. This back-end can send a request to this cluster IP, it can forward it to either this guy,
or this guy, or this guy, load balance the load. This back-end can also directly talk to one of the pods,
## [08:30]
but that's just a little hard for it to know, what is the IP of pod number one, what if pod number one dies,
and then you know, restarts, it gets a new IP, and hence it's just easier, you create a cluster IP service,
so that if an internal pod wants to talk to any one of these pods, it talks to this guy, which forwards the
request between one of these three. As long as you don't want this exposed over the internet,
a cluster IP service is good enough. But if you want to expose it over the internet, here I don't
have a back-end tool, I have real users who want to send a request to some IP let's say, 92.1.33.5,
## [09:00]
or some URL, .com let's say, then you need to create what's called a cluster IP service. I repeat,
what is the type of node port service, what is the type of service that you need to create now,
a node, a port, both of these nodes have various ports that they can expose, just like my machine
can, I can go to localhost:3000, this 3000 has something running on my machine let's say,
and similarly on this node you can expose a port, so that the person can go to you know,
some URL that looks like this, 92.1.33.2:3007, unfortunately this port range needs to be really
## [09:30]
big from 30000 to some very big number, if you want to use node port, this is also not the best way to
expose your applications, because you are exposing the IP of your node, you are literally saying here,
92.1.33, this IP, you are telling to your end user, so your cluster is no longer hidden,
even though node port is a decent service, a decent way to expose your application, you probably don't
want to expose it like this, then how do we expose it? Using the third type, the load balancer service,
the load balancer service creates a load balancer outside your Kubernetes cluster, it does
## [10:00]
something like this, this is your cluster which has multiple nodes, multiple pods, whatever,
I will create a load balancer outside, and you can send a request to this load balancer,
it will forward the request to the pods. The end user never knows the IP of my nodes,
they only know the IP of my load balancer, that is why the ideal way to build services,
the ideal way to expose your pods is load balancers, and load balancers are great.
If you want to expose your application without any complications, if you have a simple use case,
a single application, create a service, which is of type load balancer, expose your application,
good to go. There are some downsides to this, which is why ingress is coming to the picture,
## [10:30]
but before we get there, let's quickly bootstrap an application. You can do this locally as well,
we have done this locally last week, you can do this on Walter as well, for the sake of this video,
I am going to do it myself, just look at it, breathe it in, and after the class maybe try it yourself,
there are too many debugging back and forths that happen, but you know, we do it together. If you
want to, if you have a speed, feel free to do it along with me as well. This is how we run it locally,
this is how you run it on a cloud provider, I am going through slide number 4, which is how you run
it on a cloud provider, but if you want to run it locally, you can follow these as well. If you
## [11:00]
remember from last week though, if you want to create a load balancer service, you cannot run it locally,
you have to start it on a cloud provider. Only clouds have this concept of external load balancers
that we need to start. When you start it locally, you can still work around and create a load balancer,
but it won't happen out of the box for you. So ideally if you are starting this as well, try this on,
doesn't matter, Walter or Google Cloud or some other cloud provider. How to run it on a cloud
provider? Number 1, create a cluster, I have already done this. Number 2, download the credentials
file and replace your local Kubernetes configuration with it. Whenever you create a Kubernetes cluster,
## [11:30]
irrespective of where you create it, you can download a configuration for it. What is the configuration?
It just contains your endpoint of the Kubernetes API server, it contains the passwords that you can
use to connect to it. It's your admin credentials, I repeat, this is your admin credentials
to connect to this cluster right here. If I lose this file, if someone else gets this configuration,
they can start pods in my cluster, so you want to keep it very safe. And you want to replace your
local Kubernetes config with it. Where is the local Kubernetes config kept? Your root
folder slash dot cube slash config. So let me open my terminal and delete my old cube config
## [12:00]
and copy over my new cube config. Opening it and then I to enter insert mode and then pasting the
contents of it from Visual Studio Code. Copying this, pasting it,
and then exiting out. Now, if I run cube cuttle, which again is something we did last week,
it's a command line that lets you talk to Kubernetes. If I run cube cuttle, get nodes,
it shows me you have two nodes running here, they were started 10 minutes ago. These are my
Walter nodes that I just started 10 minutes ago. These two nodes that you saw in the compute section.
## [12:30]
Now I can, for sure I know, okay, okay, my thing is running, my cube cuttle is connected to my Walter
Kubernetes cluster. Let me start some pods really quickly, let me expose a simple application,
so we are able to recap everything from last week. What are the things that we learned about? We learned about
clusters, nodes, pods, etc. But what do you really need if you want to start a full stack application?
If you have a cluster, it will automatically create nodes. And if you have a deployment,
it will automatically create replica sets and pods. So I just need to create the cluster,
I've already done that. I need to create a deployment, that's step two. And then I need
to create a service, that's it. I don't need to create pods, I don't need to create replica sets.
## [13:00]
Deployments will create replica sets, replica sets will create pods. So the first thing that you'll find
here is the deployment manifest, a file that states, what do you want to start? I want to start,
this specific, this is wrong, this should be NGINX, it says NGINX 2 over here, it should be NGINX.
Let me create a new folder called week 28 Kubernetes and quickly start this deployment. I will also
quickly go through whatever is written over here. I will create a file called, let me open this
application studio code, so it's easier for people to understand. Open, there we go. I have an empty
## [13:30]
folder, I'm going to create a deployment.yamil file, where I'm pasting this. What does this say?
Kiar, you want to create a deployment, deployment exists in this specific version of Kubernetes API,
this is the name I want to give to my deployment, I want it to start three replicas, all of these
replicas should have these labels associated to it, this is how the deployment would know, this is
my replica, this is my pod, I own this pod because it will try to check what all apps have this label
associated to them, what all pods have app set to NGINX. If you look at the template, the first thing
## [14:00]
we do here is, Kiar, whatever pod you are starting, attach app as the label and set it to NGINX so that
the deployment knows, Kiar, you are my pod. I will repeat this part, we discussed this last week as
well, this is likely important to understand. Whenever you are starting a deployment, deployment isn't
something that really starts site, it's just an abstract concept. Kiar, I will start
replica sets eventually that will start once. So, you need to tell the deployment, Kiar, the pods that
you own, right, the pods that you are starting, they have this label, they have app set to NGINX so that
it knows, Kiar, are there three replicas of mine working or not, it can check, Kiar, does this one
## [14:30]
have app set to NGINX, does the second one have app set to NGINX, are there only two that have app set
to NGINX, I should scale them up and make them three. So that is what this section over here says, Kiar,
this is your selector, this is how you know you own this specific pod and this template is, Kiar, when the pod is starting,
whatever pods this guy starts, they have app set to NGINX, the deployment knows Kiar, I own them. If I delete this,
the deployment knows Kiar, now only two of them are left with app set to NGINX, it will start one of them again.
And lastly, the specification, Kiar, this is what my containers look like, I just need one container, what is this containers?
## [15:00]
It is an array, this dash over here means it's an array, feel free to convert this to JSON, to understand this a little bit better.
I want to start one container which is running, I will repeat, this should be NGINX and not NGINX2,
and that should be exposing port number 80, this is a popular image we saw last week that just starts
something on port 80. If you have this much, this is your great starting point to start your first
application, all you have to do is kubectl apply dash f and then deployment.yaml. If you run this,
## [15:30]
what does it say? It says deployment created, but what did we learn? If you create a deployment,
if I run kubectl get deployment, one deployment has started, the deployment starts a replica set,
so if I do kubectl get rs, it tells me a replica set has also started. What else did we learn?
A replica set starts pods, so if I run kubectl get pods, it tells me three pods are running.
I just created one file, I just created one service, it started a replica set which started multiple pods.
Great, my application has started, where have I reached in the, go back to the original slides,
## [16:00]
I have reached this point of pods starting, I have not yet exposed them, I still need to
expose them over the internet, but at least I have three pods running in my Kubernetes cluster.
How do you expose them? You have to create a service, let's go to slide number
five, and here on slide number five you'll find the manifest for starting a service.
Let's try to copy this over and understand what's happening here. Service.yaml,
this as you can see says, create something called a service, create an API, create a Kubernetes object of
## [16:30]
type service. Service was part of the v1 Kubernetes API, this is the name of the service, this is how
it selects who to forward the request to. When we were starting the pods, what did we say?
Yeah, the pods will have apps set to Nginx, all the pods that we have started have apps set to Nginx.
And in the service, we say, yeah, you will be, this will be your selector. Whenever you start,
whenever you start exposing things over the internet, this is how you know where to forward the
request. Find the pods that have apps set to Nginx. And lastly, it says, keep the protocol using which
## [17:00]
you will be forwarding requests that are coming to you. You will be listening on port 3007. As I said,
if you are using NodePort service, what is the type of the service? NodePort. Then you have to have
a very big number over here. There is a limited range of ports that you can use if you're using
NodePort. This is why you don't use NodePorts and you use load balancers. And it should forward the
request to port 80 of these specific pods. This is one way to create a NodePort service. What was a NodePort
NodePort service? This service right here. But we don't want this. We want a load balancer service.
## [17:30]
We don't want to expose our Node's IP to the world. We want to create a fresh load balancer where our
service starts. And hence we will be doing something else. We will be creating a service of type load
balancer. Can you still do this? Yes, you can still do this. When you do this, you will be able to visit
it. You will see the website running on locales:3007. If you're running it on Valter, you will be able to
go to your IP of the Node. If I go to my Node, I have two Nodes running. If I do deploy this,
I can go to 65.20.69.202:3007, press enter and this will reach my pod. I will see something like
## [18:00]
this. You can try it as well really quickly. If I apply this NodePort service.
Now it will start a NodePort service. I can start to go to the IP of my compute, the IP of my Nodes.
This one and this one. Either one of them I can go to with 3007 and it will forward my request to
my Nginx port. This is good. But what is better? If this, you know, looks slightly better. If I could
go to a load balancer IP. If I could create a load balancer. How do you create that? Very simple.
## [18:30]
Just replace NodePort service type with load balancer and reapply this. The good thing about
reapplying it is, now it understands. You are changing Nginx service. It will stop the NodePort service.
It will start the load balancer service. Based on this name, it knows you are trying to update
the old thing. And when you update it, it will delete the NodePort, it will start the load balancer.
I have applied this. As soon as I apply this, if I go here, in a while, I will not be able to visit
this specific port. And if you look at it here, in load balancers, a load balancer is starting for me.
I did not go to a GUI. I never clicked on the add load balancer button. It automatically started.
## [19:00]
Why? Because I told, yeah, start a new service of type load balancer. This load balancer runs
outside your Kubernetes cluster. We discussed this last week. The load balancer that you have just
started, your nodes are different that are running your Kubernetes cluster.
## [19:30]
the load balancer. The load balancer is a new service of type load balancer. The load balancer is a new service of type load.
The load balancer is a new service of type load balancer. The load balancer is a new service of type load.
The load balancer is a new service of type load. The load balancer is a new service of type load.
The load balancer is a new service of type load. The load balancer is a new service of type load.
The load balancer is a new service of type load. The load balancer is a new service of type load.
The load balancer is a new service of type load. The load balancer is a new service of type load.
The load balancer is a new service of type load. The load balancer is a new service of type load.
The load balancer is a new service of type load. The load balancer is a new service of type load.
The load balancer runs a new service of type load load. The load balancer runs a new service of type load load.
## [20:00]
The load balancer runs a new service of type load load. The load balancer runs a new service of type load load.
The load balancer runs a new service of type load load. The load balancer runs a new service of type load load.
The load balancer runs a new service of type load load. The load balancer runs a new service of type load load.
The load balancer runs a new service of type load load. The load balancer runs a new service of type load load.
this load balancer runs outside, what is the benefit? Okay, I can give the user just the
load balancer IP, I don't have to give the user my node IP, my node IP is hidden. In a while,
## [20:30]
whenever this starts, we can just go over here, get the load balancer IP and visit my application.
That is how we've done things until now, that is how you use services. Next slide,
we'll understand the downsides of services and why ingresses are better. But before we reach there,
do we understand, do we understand the, deploying a simple application on Walter, your own thing,
great. All right, if we understand this, then what is the downsides of using services?
We will wait for this to deploy whenever the load balancer deploys, I can show you it will work,
and you can visit the website. The downsides of services are, okay, number one, if you have
## [21:00]
multiple applications, if you have a backend application, a WebSocket server, a frontend
application, another application, what will you do? Will you create multiple load balancers?
Okay, api.100xf.com, you have a load balancer for yourself, which should forward request to the
backend pods. ws.100xf.com, you have your own load balancer, you should forward requests here,
so on and so forth. The main website, the frontend, the request should go to the frontend pod.
This isn't great, you will have hundreds of load balancers. If you have, you know, hundreds of
services, it is very possible. Kubernetes clusters are very big. The reason it's called a cluster,
the reason, you know, this is such a popular technology is because a very big company can
## [21:30]
have multiple teams and they can all be using the same Kubernetes cluster. It can have 7000
machines in the cluster. You can't really create, you can create, you know, it's not the best idea to
create 7000 load balancers for every service that exists. Can we do better? This is where,
this is the first place where ingress is helping. Second place, multiple certificates for every route
or every domain name, basically. Every load balancer that I have here has its own
URL that is pointing to it. I will have to create certificates for them independently. What are
certificates? This thing that lets you see http s over here. This is a tedious process. If you've gone
## [22:00]
through the videos on certbot in 0 to 1, you know, this is how they are created, how you have to renew them
every three months. And you know, it's very hard for you to remember. I have thousands of services
running. I need to keep renewing their certificates every three months. You can still do it. As soon as this load
balancer is created, why did I get logged out? Someone else trying to access my account?
Maybe not. Okay. If I go to the load balancers, there is a section over here.
## [22:30]
There is a section over here called certificates. You can go there. You will see it that you put your
custom certificate here. You can still do certificate management, you can still do https, all that jazz.
But you know, you have to do it multiple times for every round. And lastly, no centralized logic
to handle rate limiting. This is one of the biggest things here. If you have rate limiting
logic, okay, I only want to allow 10 requests a second per user. A single user should only be
allowed to send 10 requests. Then I can have them individually. Yeah, this load balancer will check
the first one. This load balancer will check the second one. This will check the third one. I can't
say, okay, all of my services combined can handle 10 requests a second. It will not take more than that from a user.
Because there is no combined load balancer. What we need is a combined load balancer. Here is a single load balancer that
## [23:00]
handles everything. If a request comes to here or here or here, it doesn't matter. Should go to the same
load balancer. Should get forwarded to the right service based on the URL or based on the path. I
repeat, I want to create an architecture. It doesn't matter how complex my Kubernetes cluster is. I want
a single load balancer where the request comes and based on either the domain name. Here, if it came to
api.100xtebs.com, then the request should go to pod number one. If it came to 100xtebs.com, then it should go to the
front-end pod that we have. Either based on this domain name, the load balancer should route the request.
## [23:30]
Or based on the path. If the request came to 100xtebs.com/api, then send it to the
backend pod. If the request came to 100xtebs.com/ or you know, 100xtebs.com/front-end or
/ws, then it goes to the second pod over here. We need a single load balancer to handle all of this.
These are the three downsides of using services. Does that mean you should never use services? No,
you don't have to worry about this. Unless you're creating a use case like Replay. If you go to the
Replit video that I have on YouTube, there we need, we cannot create infinite load balancers.
## [24:00]
We need a single load balancer to send requests to user pods. There, the architecture we took was
every user that comes on your Replit website gets a small pod created for them. So we cannot have
multiple load balancers. It's a bad idea to have thousands of load balancers. And hence over there,
it made sense for us to use something like path-based routing. If the request comes to
api.replet.com/container, some container ID, then you take this specific request and route it to this
specific container that is running for the user. Only in some advanced use cases. If you have a very big
company, your load balancers are getting very expensive or you're hitting the limits of a load
balancer on your cloud provider. A lot of times cloud providers won't let you create 70,000 load
## [24:30]
balancers, right? If you're reaching that stage is when ingress is coming to the picture.
Ingress is an extra concept that isn't ingrained in Kubernetes, I repeat.
What are the things that are ingrained in Kubernetes? Deployment is, replica set is, pods are.
Ingress is something else, something extra that you have to install in your cluster. Specifically,
this thing called ingress controller is something you need to bring to your cluster if you ever want
to use ingresses. The thing about Kubernetes is, if you remember a little bit from last week's
## [25:00]
architecture, I told you, okay, there is a master node and then a bunch of worker nodes. You can have
multiple master nodes, multiple worker nodes, but they do different things. Worker node is
responsible for actually running your pod. Master node does a bunch of orchestration. It had various
parts over here. It had the API server. It also had something called the controller manager. Remember
this. Controller is a very commonly used term in Kubernetes. Controller means an infinite process
that keeps on running. Whenever you do a deployment, there is something that is checking here. Have I
## [25:30]
created the right replica sets? After I've done a replica set, there is something that is checking here.
Are there three pods present or not? These are infinite loops that keep on running inside the
controller manager. The controller manager runs a bunch of controllers. It runs
a deployment controller. It runs a replica set controller. And what are they supposed to do?
What are these individual processes supposed to do? Just keep on checking here. Is there some
mismatch? If there were three pods supposed to be present on a replica set, are there three right
## [26:00]
now? Or are there two? Should I start a new one or not? These are called controllers. What does controller
mean in Kubernetes? An infinite process that's just running and checking state trying to reconcile things.
In this controller does not by default come over here. In this controller, you have to bring in, in case you want to use
the best guesses and there are many popularly available Ingress controllers. There isn't one. People have built
very big companies around just creating an Ingress controller.
Thanks.
## [26:30]
Ingress controller is the most famous one, then HAProxy has one, both of these are HAProxy
and Nginx were popular load bar and service reverse proxies for a while, you know, they
## [27:00]
only created the two popularly known Ingress controllers today, and then there is Traffic,
whose spelling I always mess up, T-R-A-E-F-I-K, I think, this I think is a for-profit company
that has created this and lets you do a bunch of things on top, these are three of many Ingress
controllers that exist.
What is an Ingress controller?
Here, whenever you are starting an Ingress, I will check, I will help orchestrate it, I
will help you route requests to the right places, and Ingress is an API object that manages
external access to a service in a cluster, typically HTTP, Ingress may provide load balancing,
## [27:30]
SSL termination and name-based virtual hosting.
What is an Ingress?
It is this thing right here, here, whenever your client sends a request to your Ingress managed
load balancer, you don't have to create a load balancer service anymore, Ingress manages
it, creates a single load balancer for you, and any request that comes, first reaches the
Ingress pod, there is a pod that is running, that is running, you know, Nginx or HAProxy,
or whatever you are using, that is able to look at the URL and tell, you want to go to
api.hundex.com, go to the backend service, you want to go to the hundex.com, which is
the frontend, go to the frontend service.
So, what is an Ingress?
## [28:00]
If eventually, let's say I have a simple application, which has just the frontend and the backend.
This is the cluster, this is node number one, this is node number two, this is my frontend
pod, this is my frontend pod number two, this is my backend pod, this is my backend pod number
two, this is my backend pod number three.
They don't have to exist on same machines, just for ease of looking at it.
Now, we want to say, here any request that's coming on a load balancer, will first go where?
It will go to a pod that is running Ingress, that is running Nginx, that is running HAProxy,
## [28:30]
whatever load balancing framework library you are using, the request will first go here.
This guy will check, here request, where did the request come from?
Is it coming from api.hundex.com?
And if it is, it will be like, okay, you need to go to one of these three pods.
But what did I say a while back?
It's very hard to find the right pod, what you do is, you create a cluster IP service.
You create a cluster IP service, which is only accessible inside your Kubernetes cluster.
We create a service, but not a load balancer service, not a node port service.
## [29:00]
We create a cluster IP service.
Yeah, these back end pods, this cluster IP service, whoever is sending a request there,
this request will get load balanced amongst all three of them.
And the Ingress controller is able to forward request to this cluster IP service, which forwards
it to one of these three pods.
And similarly, we will have a cluster IP service for the front end as well, so that any request
that's coming to 100xFs.com, it will get routed to the front end service.
So what all things do I need to create if I want an architecture like this?
Akirat, number one, you need to create a deployment for the front end.
## [29:30]
Number two, you need to create a deployment for the back end.
Number three, you need to create a cluster IP service for the front end.
Number four, we need to create a cluster IP service for the back end.
And then we need to create an Ingress.
We will write some configuration.
We will write, comes from this domain, go here.
Comes from this domain, go here.
So these five services, these five Kubernetes objects I need to create to create a system
like this.
Let me color code this separately.
## [30:00]
Akirat, there is also a service over here, the load balancer service.
Why did you not create this?
Because the Ingress automatically creates it.
Whenever you add an Ingress controller to your cluster, you get an Ingress managed load
balancer.
You don't have to manually create this.
Do we high level understand this final architecture of a good full stack application?
This application is only missing a database.
Other than that, we are able to deploy a full stack application.
If you're using something like this.
All right.
We understand this.
Maybe we will understand this better.
86% is great, so we proceed.
## [30:30]
We will understand this better when we write some code.
So let's see.
Let's write some code.
But you know, this is where, you know, one very important thing to keep in mind.
You cannot use Ingresses unless you bring in an Ingress controller.
Here is a popularly available list.
Let's see.
Here is a bunch of available Ingress controllers.
Bring whatever one you like.
A lot of times, you know, companies that are for profit are building a bunch of features
in there that are, you know, that will help you.
They'll make your life much easier.
So traffic is one of those companies where, you know, a lot of times you use something
## [31:00]
like traffic over the popularly free Nginx one because, you know, it gives you something
extra.
So feel free to choose which one of these Ingress controllers you want.
We will be dealing with two of them.
First try to do things with the most popular one, which is the Nginx controller.
And then eventually we will try to use traffic as well.
If you know these two, you can move on to any third one.
It's very easy.
Before we go there, one extra concept that we have to learn.
So, you know, forget everything we had learned until now.
Forget that we are learning about Ingresses.
Let's quickly understand namespaces because if we don't understand namespaces, the next
slide, where we add the Ingress controller will become a little bit harder.
## [31:30]
So let's quickly understand namespaces inside Kubernetes.
Namespace is a pretty common concept if you have done C++.
How many of you have written code that looks like this?
STD, colon, colon, CN.
And then you change the namespace to be STD.
Then you only have to write CN.
Namespaces let you, you know, structure your files, pods, in this case pods and services better.
Let's look at an example.
What happens when I run cubecuttle get pods?
It tells me that you are running three pods.
## [32:00]
And what if I do, cubecuttle get pods all dash namespaces.
It shows me so many pods.
I don't have only three pods running.
I have three pods running in the default namespace.
There is another namespace, which means, you know, when you're running cubecuttle get pods,
we won't disturb you with it.
There are a few things happening in the cube system namespace.
Let them run, you know, do their thing.
You only worry about the default namespace.
This is why namespaces are helpful.
You know, if I had to, if every time I ran cubecuttle get pods,
## [32:30]
it showed me all the Kubernetes pods that were running as well.
You know, these are the pods that Kubernetes runs for its own thing, whatever it needs.
If every time I ran this, it showed me these as well.
You know, my life would be very hard, which is why it says, yeah, we have a bunch of namespaces.
In fact, you can run cubecuttle get namespace.
Namespaces.
It will show you the four namespaces that you have.
These three are Kubernetes managed.
I did not create them.
Kubernetes does its own things over there.
The default one it gives us to us.
Can you run your pods here?
We will run our pods here.
Is there any logical separation?
Are they running on different nodes?
No.
It's just a, it is a logical separation.
## [33:00]
It's, there's no real segregation of where a namespace pod is running.
It can run anywhere.
But logically, if you do get namespaces, it just shows you, sorry,
kubectl get pods.
It just shows you the one in the default namespace.
The biggest use case of this is when you have multiple teams, right?
If let's say, as I said, people are all around the world have a very big Kubernetes cluster.
And you know, all their front end backend teams are deployed to the same cluster.
Now, when I run kubectl get pods, I don't want to see the front end team pods.
I want to see the backend team pods.
Let's say I'm part of the backend.
So namespaces help you.
Structure it better.
Here, let's create two namespaces.
kubectl create namespace backend.
## [33:30]
And then let's create a front end namespace.
Now, anytime you're starting a pod or let's say you're starting a deployment.
Let's look at the deployment that we had.
We can say that you are part of the backend namespace in the metadata.
Add a namespace tab, tag, and give it whatever namespace you want it to start.
By default, if you don't give it, it starts in the default namespace.
But if you give it the namespace backend.
And if I reapply kubectl apply dash app deployment.
Now, if I do kubectl get pods, still see them.
Namespace backend.
## [34:00]
Yeah.
So what happened is it did not delete my old pods.
Why?
Because as I said, if I change anything, if I change replicas here.
And every time I reapply, every time I reapply deployment.
If I change replicas here and reapply, it will not create a fresh deployment.
It updates my old one in the same namespace.
I repeat.
This was my original thing.
I had three replicas here.
If I do kubectl get pods in the default namespace, I see three pods.
If I replace this with one, it won't start a fresh deployment and start a fourth node for it.
## [34:30]
It will just update my old deployment.
If I reapply this.
And check the number of pods now.
They were scaled out to one.
But if I change the namespace itself to be backend, or if I change the name to be something.
Either one of these if I change.
Then you start a fresh deployment for me.
If you not update my old deployment.
These keys represent if you are reapplying the same file again and again.
Should I update an old deployment or should I create a fresh one?
And hence, when I added the namespace backend here.
It created a deployment for me.
In the backend namespace.
There you go.
## [35:00]
It started pods for me.
In the backend namespace.
One and so forth you get the idea.
If I want to see all the pods that are running.
I can run kubectl get pods dash dash all dash namespaces.
Namespaces.
To see you know.
The backend namespace now has one replica running.
The default namespace has one replica running.
And you know kubesystem has the rest of them.
So do we get an idea.
Let's look at the slides.
Create a deployment.
Get the deployments.
Get the pods in a deployment.
Start a pod in a specific namespace.
Then you can get the pods.
There is one extra thing that I will go through very quickly.
Which is.
If I am part of the backend team now.
And you know all of our deployments.
Have namespace backend.
Have namespace backend.
If I want to see all the pods that are running.
I can run kubectl.
Get pods.
All dash namespace.
Namespaces.
To see you know.
## [35:30]
The backend namespace now has one replica running.
The default namespace has one replica running.
And you know kubesystem has the rest of them.
So do we get an idea.
If I am part of the backend team now.
And you know all of our deployments.
Have namespace backend attached to them.
Then you know.
I will have to do this every time.
Kubectl get pods dash dash namespace.
Backend.
To get back my team the pods.
If I want to apply.
Or applying is fine.
Applying you don't need to specify.
This thing specifies.
Here the namespaces.
Even while applying.
You can have nothing over here.
And you can specify.
I want to start this in a specific namespace.
But.
Better idea is.
Deployment manifest me.
In your manifest file only tell.
The namespace you want to start something in.
## [36:00]
The problem is.
Now.
If I am the developer.
The Kubernetes developer.
These are my pods.
What are my services?
As I have no services.
What if.
I could change the context.
Of my kubectl.
I can be like.
My default namespace is backend.
Where did I run.
kubectl config set context.
Dash dash current.
Dash dash namespace equal to backend.
Now if I run kubectl get pods.
By default it shows me.
My backend namespace pods.
If I do a.
Dash wide.
Or if I do kubectl describe.
Pod.
Name of the pod.
## [36:30]
You will see this pod is part of.
Where is the namespace.
The backend namespace.
Even though I don't have to give it an extra.
You know.
Dash dash namespace.
Backend.
You get the idea.
I guess.
Straight forward.
Hopefully.
To recap.
What are namespaces.
They let you create.
Logical separations of pods and services.
By specifying something like this.
Can I want to start something in the.
Backend namespace.
Then whenever you run.
Whenever you apply this deployment.
Then your deployment.
As well as your pods.
Will start in a separate namespace.
They are still running together.
They are still running on various machines.
But you know.
They are logically separated.
The backend team can just set their context to be backend.
And then you go.
You know.
Whenever they are.
## [37:00]
You know.
They are still running together.
They are still running on various machines.
But you know.
They are logically separated.
The backend team can just set their context to be backend.
And then you go.
You know.
Whenever they are.
Getting pods.
They can be like.
This is my pods.
I don't have to worry about the other pods.
By default.
The context is set to default.
By default.
If you don't give a namespace.
Everything starts in the default namespace.
Do we understand this?
How are we good to go?
I think I completed this.
More than it needed to be.
It's actually a fairly straightforward.
Concept.
Look at the poll.
Alrighty.
85% is great.
Let's proceed.
## [37:30]
Alright.
With Nginx.
Let's take a four minute break.
It's been an hour.
I will open chat and answer questions.
Take a breather for four minutes.
And then happy to.
Continue.
The things that I left is.
Understanding the Nginx.
Ingress controller.
How to install it.
Maybe one thing you can do in the next four minutes is.
Please install Helm on your machines.
In case you were following along.
I'm sure a lot of you weren't.
In case you were.
Even after the classes will be helpful.
Just try to install Helm on your machine.
It will make installing the Nginx.
Ingress a little bit easier.
With that.
I'm going to look at chat.
I'll just check Q&A I guess.
Recap the.
Nginx Ingress.
I'll recap.
## [38:00]
Ingress completely.
Just one second.
The same node can have different namespaces.
Yes.
Pods in the same node can have different namespaces.
If I start 10.
Pods in one.
10 pods in another one.
They will share nodes eventually.
How to delete or stop a deployment.
KubeCuttle.
Get deployment.
We'll show you a deployment.
If you want to delete it.
KubeCuttle.
Delete.
Deployment.
With the ID of the deployment.
We'll delete it.
Recap namespaces.
There is no math label.
Match labels.
It happens in the sector of the service.
But there is.
In the.
Deployment sector.
## [38:30]
The service.
If you look at it.
How does it know.
How to find people.
It is based on.
This specific selector.
Over here.
You have to match label.
It's just the syntax.
And how it's different for.
Deployments and services.
Here.
You just have to tell.
What is the.
Labels that my app has.
Here you have to tell.
It with an extra tag over here.
Just the difference of syntax.
Alright.
Let me quickly recap the.
Two things.
That we're going to.
You know.
Use next.
The first thing is.
Ingresses.
And the second thing is.
Namespaces.
Ingresses.
## [39:00]
Help you do something like.
This is the best.
Diagram that you can look at.
If you want to know.
They create a load balancer for you.
You use this load balancer.
To send a request to an.
Ingress pod.
Which then routes the request to your.
Specific frontend or backend service.
We had a better.
Diagram somewhere here.
Okay.
If you have an architecture like this.
Where you want to start.
Various frontend pods.
And various backend pods.
You will number one.
Create the.
Deployment for frontend.
And deployment for backend.
So that these pods start.
Number two.
You will create.
Cluster IP for frontend.
Cluster IP for backend.
So these two services start.
And lastly.
You will create an ingress.
## [39:30]
What does the ingress do?
Number one.
The ingress has a load balancer.
That exists outside your cluster.
And any request that comes here.
Will reach the ingress pod.
And from here.
You can forward it.
To the frontend or the backend pods.
Based on some rules.
That we will be getting to.
I stand mistaken.
I repeat myself.
The request coming here.
Goes to.
The services.
That we have created.
Which forward them to the pods.
You can forward it.
Directly to a pod.
That is what an ingress is.
That is what we will be creating next.
The other thing I introduced.
Was namespaces.
Which basically means.
You have a very big cluster.
With a lot of teams.
Running a bunch of pods.
On various nodes.
IP.
## [40:00]
A bunch of teams.
Running various.
Many pods.
On a bunch of nodes.
And you want to give the developers.
Of these teams.
Some easy way to get.
Their pods.
What you can do is.
Whenever you are starting a pod.
You can attach a namespace to it.
These two.
Are part of the backend team.
Or they are part of the backend namespace.
And then another pod.
If you started.
You can say this is part of the.
Frontend namespace.
This way.
The backend team people.
Have to.
Simply run.
CubeCuttle.
Get pods.
Dash dash namespace.
Backend.
And they will get back.
## [40:30]
Just their two pods right here.
They will not get back.
This other pod.
That is actually running.
But they don't want that.
They don't need to see that.
They will not see that.
If they specify.
I want everything in my.
Backend namespace.
And similarly.
The frontend team.
They can be like.
I want everything in the.
Frontend namespace.
They will just get back this.
Blue pod.
As I showed you.
In the real world.
There are a lot of pods running.
If you.
Runcuber get pods dash dash.
All dash namespaces.
You will see.
Like 20 pods running.
But you don't see.
Any of these.
CubeSystem pods right.
Because they are running.
In a different namespace.
Now that doesn't mean.
## [41:00]
They are physically running.
Somewhere else.
It does help you.
To access control.
And things like these.
But knowing that.
It's not like you have.
Any restrictions on.
If you have two pods.
On different.
Namespaces.
They need to run.
Different machines.
Like they can intermingle.
Run together.
There is no.
There is a logical separation.
Okay.
Just to.
Keep things a little bit.
Cleaner.
Why am I saying this.
Why am I introducing this.
Right before ingresses.
Because.
Now we are going to add.
Ingress controller.
To our.
Kubernetes cluster.
Which will start.
Its own set of pods.
## [41:30]
It will come.
And it will be like.
I am running over here.
I will be the first entry point.
Into this Kubernetes cluster.
I don't want to see this.
Ingress controller.
This pod that is running.
It should run in a.
Separate namespace.
Whenever you will.
Now in the future.
Bring in more.
External.
External.
Ingress controller.
These will eventually.
Start some pods.
Some services.
Some deployments.
You don't want to see them though.
You are like.
You want extra library.
Stay hidden.
I don't want to see you.
So run in a separate namespace.
That is why we have to.
Learn namespaces.
Before we install our very first.
Inginx.
## [42:00]
Ingress controller.
For Kubernetes.
Again to repeat.
Ingress controller.
Are separate things.
You need at least.
One ingress controller.
That is running.
And only then.
Can you start.
An ingress.
Just like.
Deployment is a Kubernetes object.
Ingress is a Kubernetes object.
But.
Ingress controller.
By default.
We have to.
Bring in one first.
And then we can do.
Whatever we want.
How do you bring in one.
So here is where you know.
As I said.
These are just going to be.
Bunch of pods that start.
Which means.
In the end.
I just need.
Another file here.
Called.
## [42:30]
Nginx.
That starts.
Bunch of.
Deployment that it starts.
So on and so forth.
In fact.
If I am not mistaken.
We have this.
Very long.
Inginx controller file.
In the replet.
Code.
That exists on my github.
So there is a video.
On replet.
And.
Here somewhere.
Let's see.
If I can find.
The.
Very long.
YAML file.
Ingress controller.
So there is this very long file.
That exists.
You can just copy this.
And apply this.
What does it have.
It has the same thing.
It has a bunch of.
## [43:00]
Deployments.
Which starts something.
It's such a long file for a reason.
But.
When you are bringing in.
Ingress controller.
You are just bringing in.
Something like this.
To your.
Kubernetes cluster.
How can you bring it.
You can either copy this whole file.
Paste it over here.
And apply this file.
Or.
You can use something called.
Helm.
Helm.
Is a package manager.
For Kubernetes.
Basically.
Cluster.
These long files.
You can just use.
These things called.
Charts in Helms.
I just bring them for you.
What is it doing under the hood.
It is bringing a very long.
YAML like this.
## [43:30]
And applying it to my.
Kubernetes cluster.
So if I copy this over.
And run these three commands.
Helm.
Repo.
Add.
Ingress Nginx.
And this is the link.
To know.
Where my.
Helm chart exists.
And then you update.
That repository and install it.
If this feels over here.
I don't understand.
Feel free to just.
Copy this.
As you can see.
This will start a bunch of things.
In the.
Ingress Nginx.
As well.
Both are fine.
If I do apply this.
To my Kubernetes cluster.
If you look at the last one over here.
I do say.
Please start it in the.
Ingress Nginx namespace.
## [44:00]
And also.
Create this namespace.
Now we will just wait.
Seems like.
It is working.
It also gives you.
You can check the status.
By running this command.
Let's see.
If I run.
Cubecatl get pods.
I see nothing.
No pod is running.
Yuto said.
Okay.
This will be a.
Pod that.
Ingress controller starts.
Where is this pod?
It is of course.
In a different namespace.
If I do.
Cubecatl get namespaces.
Nginx namespace.
That has been created.
If I do.
Cubecatl get pods.
## [44:30]
Nginx.
Ingress.
I see a pod running over here.
This pod.
Is this thing right here.
I was able to create.
A load balancer also.
How do you get the load balancer?
I will check.
Cubecatl get services.
In this namespace.
And can you see.
There is a.
Load balancer.
That is created.
Okay.
Your Walter.
Now has a new load balancer.
Yes it does.
If I go to Walter.com now.
And go to the load balancer section.
You will see.
This one.
Has just started to be created.
This is my.
This.
Ingress managed load balancer.
That I just started.
And this pod.
That I just showed you.
## [45:00]
Is the.
Pod where the first request.
From this guy will come.
Now we have to actually.
Write the logic.
To route it to the right service.
What have we been able to create.
By using helm.
By running these three commands.
We have been able to create.
This part.
Of our architecture.
We still have to tell.
Ingress the rules.
Okay.
This is how you forward requests.
But at least we are able to create.
The infrastructure.
Required for it.
Why are we doing this.
Because of the downsides.
And load balancer.
That we discussed a while back.
And why ingresses came into the picture.
In the first place.
The next thing we have to do.
After all of this.
Deployment succeeds.
Is you know.
Something like this.
## [45:30]
Same thing that I showed you.
On Excel a while back.
You know.
Something like this.
This is a cleaner.
Com slash Apache.
Or if it comes to.
Kubernetes or 100x.com slash.
Nginx.
Notice the URL is the same.
I don't have to create.
Separate load balancers.
Same URL.
Different route.
If a request comes.
It should first go to the.
Nginx controller load balancer.
Then go to my.
Ingress pod.
The right service based on this route.
This is the logic that we are.
Adding next.
Is it too difficult to do.
No.
It's fairly straight forward.
You have to create.
This thing right here.
A new Kubernetes resource.
Called.
## [46:00]
Ingress.
We have created deployments until now.
What was the architecture.
What did I write.
Here.
We have to create two deployments.
We have to create two cluster IP services.
And then we have to create an.
Ingress.
Deployment if you look at it.
Fairly straight forward.
We are creating a deployment.
One image.
Container port.
Exposes it on its port 80.
And then I am starting.
Another deployment.
Which is going to run this.
HTTPD image.
Which also exposes.
A simple HTTP server on port 80.
I am starting these two.
Different deployments.
I am attaching.
A service to them as well.
Here you.
Are going to be attached to.
Anything that has.
App colon Nginx.
You are going to be.
## [46:30]
Exposed on port 80.
You will forward the request to.
Anything that's on port 80.
This is a cluster IP type.
This is.
A service that is only accessible.
Internally.
This is not node port.
This is not load balancer.
And the same thing I will do of course.
For the Apache app.
Here you are also exposed on port 80.
For anything that has.
App set to Apache.
When I am starting the port.
I am saying.
You are starting with.
App set to Apache.
The only extra thing.
The new thing we are learning.
Is this.
Okay.
We need to now start.
An ingress.
This is the metadata for ingress.
I want to start it.
In the default namespace.
This should be in the nginx namespace.
No.
## [47:00]
This is my deployment.
I want to see this.
This is my ingress.
I want to see this in my dashboard.
I want to run the commands.
So I want to start this in the default namespace.
I add an annotation over here.
This is sort of important.
After you are starting ingress.
Or you know.
We will see more services like this in the future.
You can change some data in there.
You can talk to them.
By using these annotations.
The annotation that we are using.
Is.
Inginx.ingress.kubernetes.io/re-write target.
Akhirath.
Where can I find this?
You can just go through the.
Ingress controller documentation for Inginx.
I will show you this.
Why are we writing this Akhirath?
Because.
We want.
Any request that is coming to slash.
Apache over here.
Should go to the slash path over here.
## [47:30]
I repeat.
Just because the request came on slash.
Inginx over here.
Doesn't mean it should go on slash.
Inginx over here.
The landing page.
Of this service.
Which is why.
I had to.
Add this.
Rewrite target.
What does it say?
Yeah request.
I just say that is fine.
It is going to go.
To the slash endpoint of the service.
It will not go to the slash.
Inginx or slash Apache endpoint.
If I don't do this.
It will send the request to the slash.
Inginx endpoint.
We don't want that.
There's nothing.
There's no page there.
To get the same thing out for traffic.
In traffic.
We will not do this.
We will not do this.
We will not do this.
Annotation.
## [48:00]
And we will see some problems.
And then you know.
We have to fix this.
By picking out the annotations there.
The specification says.
Here.
Ingress class name is Inginx.
As I said.
There are many types of Ingress controllers.
We are just using.
We have just installed one right now.
In the next slide.
We will install another one.
There is.
Inginx Ingress controller.
There is traffic.
There was a whole list.
So you tell.
You are going to start.
Or you are going to be handled by.
In the next slide.
The rules.
These are the rules.
That you have to follow.
If the request is coming on.
Your - domain.com.
Hakila title.
Own your domain.com.
Yes.
You will put your real domain there.
## [48:30]
For example.
100xf.com.
Or if you don't have a domain.
I will show you a way to.
You know.
Make this your domain.com work as well.
Even if you don't own this.
It is fine.
We will make it work.
If you do own a domain.
Ideally put that domain.
In the next slide I will put.
You know.
Kubernetes.100xf.com.
Something like that.
And these are the paths.
That we have to.
Route requests on.
If the request comes on.
The first service.
That is called Apache service.
What were the two services.
That I had created.
Apache - service is the name of the first one.
In the next - service is the.
Name of the second one.
Let's apply it.
Let's see if it works.
And then eventually.
You know.
## [49:00]
Have to take notes.
See if it.
You know.
If it's confusing or not.
I have to apply five things.
I have to apply two deployments.
Two services.
And one ingest.
I can either.
Apply them individually.
To manifest file.
This has.
Everything.
All the five.
Kubernetes objects.
That we have to create.
Deployment number one.
Service number one.
Deployment number two.
The thing that starts.
The Apache HTTP server.
That also serves something on port 80.
Service for that.
And then finally.
The ingress that we have just created.
What is the most interesting thing in this ingress?
These paths.
That we are exposing.
And this annotation.
Which if you don't understand now.
## [49:30]
It's fine.
Let me.
Go back to my default namespace.
Let me open this.
Easy to understand.
Kubernetes.
Context.
Let me go back to my.
Default namespace.
Let me come back.
Out of the.
Backend namespace.
If I go to the default namespace.
I have something running here.
Get deployment.
Let me delete this.
This will delete the pods and everything.
Now I have a clean slate.
Do I have any services?
Get services.
I have this.
Nginx service.
Which you know.
Is the.
Nginx.
## [50:00]
I need to delete.
This Nginx service.
Is not the Nginx managed service.
This is.
This service that I created from this file.
I can keep this as well.
It's fine.
I have an extra load balancer running.
Or I can get it over.
Let's just keep it.
Yeah.
Oh no.
We have to delete it.
Because we are starting something with the same name.
I am going to start something with the same name right now.
Let me just delete this as well.
Again I am not deleting the.
Nginx managed service.
That is a different one.
That is running on.
Dash dash namespace.
Ingress dash nginx.
This is a different one.
I am not deleting this load balancer.
I am deleting this load balancer.
In the beginning of the class.
Delete.
Deployment.
Sorry service.
## [50:30]
Alright.
This will delete it.
Now let me add the file.
Let's call it ingress dash full dot yaml.
And here I am going to put all the five of the things that I need to start.
I am going to put.
This very long combined manifest.
Let me paste it.
Again it has everything.
Let me apply it.
Ingress dash full dot yaml.
And what does it say.
Deployment has been created.
Service has been created.
Deployment has been created.
Service has been created.
Service has been created.
Ingress has been created.
Ingress has been created.
If I open the slides again.
What were the five things we were supposed to create.
We were supposed to create.
Two deployments.
Two services and one ingress.
That is exactly what we have been able to create.
Let's wait for it to start.
If I look at you.
But you will get pods.
I am sure you know.
## [51:00]
Okay.
Okay.
Okay.
They are taking their time.
Cool.
If I do Qpert will get services.
We have two cluster IP services.
That we have just created.
So I think we are good to go.
What is the one thing that is missing now.
Okay.
Our rules state.
Okay.
Only if a request comes here.
Should you forward the request.
Otherwise you shouldn't.
I cannot go to the IP.
I cannot go to some random domain name.
I need to point this.
To my server.
How can I do that.
Does anyone know this already.
We have discussed this once in the past.
You can actually spoof domain names locally.
What is a domain name eventually.
If I ping google.com.
It is just an IP under the hood.
Right.
We find this IP from a DNS server.
If I ping.
## [51:30]
Your-domain.com.
It is also an IP that exists somewhere.
Someone else owns this.
But I can tell my machine.
Okay.
You will point to this IP.
This is how people spoof google.com.
You can get your friends credentials.
Fake google.com.
Show it to them.
You can on your machine say.
Okay.
This domain will point to my IP.
Mere server IP.
So.
You can open this file called.
sudo v/etc/hosts.
Now on windows this might be something else.
On most Linux machines you will find it here.
sudo v/etc/hosts.
And then.
Add whatever entry you want.
For example.
I want your-domain.com.
To point to what.
To my.
Ingress controller load balancer.
If I go back to Valter.
I have two load balancers.
Now it is very hard for me to.
## [52:00]
I guess.
We just deleted the other service.
So.
We should now only have one.
If I open this.
And copy the IP.
This IP right here.
And paste it in my.
Localhosts file.
I am telling.
My machine.
My mac.
That for you.
To your domain.com points here.
Doesn't matter what the DNS server says.
For you.
This server points to this IP.
Why is this good?
Because I can test this locally.
Without actually buying a domain.
So if I copy this.
If I now ping.
Your-domain.com.
What does it say?
65.20.70.126.
Which is.
My load balancer's IP.
Even though I don't own that domain.
I was able to.
You know.
## [52:30]
You know.
If I have two load balancers.
I have two load balancers.
Now it is very hard for me to.
I guess.
Even though I don't own that domain.
I was able to.
You know.
On my machine.
At least.
Spoof it.
To point to my own server.
Now if I go to.
Your-domain.com.
Apache.
Seems like it goes to the right URL.
If I go to slash nginx.
Seems like it goes to the nginx port.
So.
Were we able to create.
An architecture.
That looks like this.
Any request that is coming to.
Your-domain.com.
Apache.
Getting forwarded.
To the nginx server.
By creating.
You know.
A very long manifest.
## [53:00]
Which starts.
These five things.
Deployment.
To deployments.
To understand.
If we understand ingresses.
If we understand ingresses.
Then we just try the same thing for traffic.
Which is another ingress controller.
We can skip this as well.
We can try this as my ingress controller.
We'll do the same thing in the end.
It doesn't really matter.
We don't understand.
76%.
70%.
Any questions I can help answer.
Let's open chat.
Annotations.
That's a great question.
What else.
How to spoof the domain.
Okay.
Let's say we don't spoof the domain.
Let me.
Do this even easier.
Let me.
Replace.
In my deployment.
With not your domain.
## [53:30]
But you know.
Class28.100xf.com
This though I own right.
This the domain name.
I can replace this.
Nginx rules.
With this.
I can tell it.
Reapply.
And now I can point.
Class28.100xf.com
To my load balancer.
I can go to Google Chrome.
Domains.google.com
Where I've bought this specific domain from.
I can go to.
100xf.com
Click on manage.
Go to this.
DNS section of 100xf.com
As you can see.
I have a bunch of them.
I have backend2.100xf.com
Pointing somewhere.
Backend1.100xf.com
Pointing somewhere.
I can add another entry here.
I can say.
Manage custom records.
## [54:00]
Add a new record.
Class28.100xf.com
Points to my.
Valter IP.
Which is this thing right here.
Save.
Type this in.
Now this might take some time to deploy.
Now everyone can test this.
You can test this on your site as well.
If you go to.
Week28.100xf.com
It did not work.
Because DNS takes time to propagate.
Let's ping.
Yeah.
As you can see it says.
Unresolved force.
It takes some 5 minutes.
10 minutes.
Whenever it does resolve.
Whenever this ping begins to work for me.
Is when we know.
## [54:30]
You can test this directly over here.
So you don't have to spoof domains.
You can do it.
But you know.
For this specific application.
You don't need to.
Annotations.
In the end.
We might have to specify.
10 different things.
For example.
If a request is coming to.
Nginx.
Slash.
API.
Slash.
V1.
Slash.
User.
I want the actual request.
To reach the pod.
On slash.
API.
Slash.
User.
I don't want.
Express server.
My express server.
Doesn't know.
I need to handle the request.
On slash.
In the next.
## [55:00]
It just needs to know.
Since we have written.
Such a complicated architecture.
You know.
Kubernetes.
100x.com.
Slash.
Anything.
Should reach this.
We might have to strip off.
This first.
Apache.
We might have to strip off.
Slash.
Before it reaches.
The actual thing.
To do.
Complicated things like this.
Are the downsides of services.
Okay.
You cannot.
Rate limit them.
Each service is independently.
Rate limit.
What if I want to add a rate limit.
Now.
To my.
Global load balancer.
I was able to create.
A global load balancer.
This guy.
Here.
## [55:30]
I want to give it.
Here.
Only.
10 requests per second.
These are things you can.
Describe in your annotations section.
Ingenx.
Slash.
Requests per second.
Things like this.
This annotation section.
Let's you describe a bunch of.
Annotations.
Which means you know.
A bunch of things you want to.
Tell.
To the final.
Ingenx controller.
These are the rules you have to follow.
One such rule that we added is.
Here.
If any request comes to.
Doesn't matter where the request comes.
Slash.
Apache.
Slash.
Apache.
Slash.
One.
You have to rewrite.
The final target to be slashed.
The final request should reach the.
Some problems.
## [56:00]
We'll see this in the next slide.
When we reach the traffic controller.
So that is what.
An annotation is.
Let's see.
If we have more questions.
In windows.
I have no idea how to change.
The annotations unfortunately.
Google it.
How to change.
How to prove domain name.
We'll find something.
If ingress load balancer.
Is outside of the cluster.
Then.
Where does the ingress load balancer run.
In a separate EC2 instance.
Completely out of the community cluster.
Yes.
It runs not an EC2 instance.
But yes.
If there is a separate machine.
That is running.
External load balancer.
That is right.
It is an external load balancer.
Create a fresh load balancer.
It will run outside.
Your Kubernetes cluster.
## [56:30]
What to put in public subnets.
What is private subnets.
What to put in public subnets.
What controllers.
What controls.
Which deployment to go.
Where in EKS.
Is your question.
What controls.
Which pod.
Goes on which node.
In EKS.
If it is that.
Then you know.
That is defined.
Decided by the.
Cube scheduler.
If you go back to.
Slide some last week.
In the master node.
If that is a question.
You will find the answer there.
Here in.
The architecture section.
There is a cube scheduler.
That runs on a master.
That decides.
Which pod should the node.
Get assigned to.
Which node should the pod.
Get assigned to.
## [57:00]
Get assigned to.
If that was a question.
Is it worth deploying.
My front end application.
Where Kubernetes.
No.
No.
Kubernetes is something.
You should definitely.
Not use a front end.
Generally not use for a long time.
If you have a very big company.
A bunch of microservices.
Only then it makes sense.
Generally no.
Avoid it.
I would speak.
If you are trying to use Kubernetes.
Cool.
Let's do another poll.
I haven't explained too much.
Since the last poll.
But let's see.
If we are feeling better.
With some conversations and time.
Let's do another poll.
If it is close to 85ish.
We will proceed.
Else I am happy to take more questions.
Yeah nothing changed.
## [57:30]
Alright.
We will take a pause.
It's at 80%.
Let me look at Q&A next.
Let me answer a few more questions.
To people who know everything like 80%.
If you are trying out.
You can try out.
Slash read about this traffic controller.
Quickly.
I will probably skip this for the slides now.
So as to move on to the things that come after.
But.
Yeah this is just another ingress controller.
For example.
As I said there are many types of ingress controllers.
Traffic is another popular one.
This just shares the steps of.
How can you install traffic.
This will start another load balancer.
You know.
How can you then create.
An ingress.
Which has type.
Sorry.
Class name 62 traffic.
The rules for that.
Pretty much just the same thing.
The only thing that's missing here.
## [58:00]
Is the annotation.
The annotation that nginx had.
We don't have in traffic.
What problems does it create.
Why do you see you know.
404 not found.
On slash nginx.
When you go to traffic.
That is the.
Assignment for this week.
Can you figure it out.
Answer these questions from Q&A.
Can you.
Explain the difference between.
Ingress and ingress controller again.
Let's see.
Where is that slide.
I want to do this.
Ingress is a concept.
You can create.
It's an API resource in.
Kubernetes.
Too many.
Ingress is something.
You can create over here.
Okay.
I have something of type.
Ingress.
You cannot create an ingress.
## [58:30]
Controller.
You can create an ingress.
You can create an ingress.
You can't create an ingress.
Controller over here.
Just how.
You can create a deployment.
You can't create a deployment controller.
Then I'll give you.
What is the deployment controller.
The deployment controller.
Is something that.
Runs on your.
This is your Kubernetes cluster.
This is your master node.
The deployment.
Controller.
The thing that.
Controls the deployment.
It understands.
Do I need to.
Update.
A replica set.
Is there a new deployment.
That has happened.
Is an infinite loop.
Is a process.
## [59:00]
That runs on this master node.
Similarly.
Ingress controller.
Is a similar process.
That will check.
Have you made updates.
Do you want to push a new.
Backend three.
Which does something.
There needs to be something.
That propagates these changes.
To the actual.
Pod that is on.
To the actual.
Handler.
Over here.
This handler.
Ingress controller.
Let's go to that.
Now there are various.
Implementation of it.
What does this have to do.
What does ingress.
It's a load balancer.
It's an internal load balancer.
It takes.
A request.
Based on some.
Path rules.
Header rules.
## [59:30]
It forwards it to some service.
There are many popularly.
Available load balancers.
We need to restrict ourselves.
If you want to make a load balancer.
Like this.
Let's let people do it.
Ingenix is a great team.
They will do one.
Haproxies is a great team.
They will create one.
And the developer can decide.
What ingress controller.
To use.
Look at.
The ingress definition over here.
It says.
To use.
The ingress controller.
This is.
Which you know.
Under the hood will run.
Ingenix over here.
Which is a popular.
Load balancer slash.
Reverse box.
But.
If you want.
You can switch over.
## [60:00]
You can be like.
Nay Nay.
I am going to go with.
Different ingress controller.
So you can find.
Different one over here.
You don't have to change.
Your final code.
Based on your controller.
You just have to change.
This one line over here.
Okay.
I am going to use.
Traffic now.
Or I am going to use.
That is why.
It is good to have this.
Segregation.
The developer.
Needs to create.
An ingress resource.
And just describe.
Which controller.
Do you want to use.
Based on whatever.
You have written over here.
The request would you know.
Go to the.
Ingenix ingress pod.
Or a different ingress pod.
If I open visual studio code.
## [60:30]
And show you.
CubeCat will get pods.
In the ingress.
Ingenix.
Namespace.
You will see a pod is running.
This pod is currently.
Handling my requests.
But.
If I change this class name.
To you know.
Something else.
Let's say.
Traffic.
Now we don't have.
We haven't.
That is exactly what we were.
Supposed to do over here.
From these commands.
It will start.
Another.
Ingress controller.
In the traffic namespace.
So.
That's a great question.
That's probably a very good.
Fundamental question.
Okay.
Ingress.
Is a resource that the user creates.
## [61:00]
And ingress controller.
Is.
One of many implementations.
That can handle your ingress.
Your ingress can be handled by.
Does it matter?
No it doesn't matter.
For simple use cases like this.
Doesn't matter at all.
If you want.
You know.
Basic routing.
If the request comes here.
Go someplace else.
If the request goes here.
Go to a different place.
Then it doesn't matter.
Ingress controller.
You forget about it.
You put your routing rules.
You forget about it.
So you can always assume.
Ingress controller.
There is nothing called as the.
Ingress controller.
Just like we never really worried about.
The deployment controller.
We just created a deployment.
Similarly.
We don't really have to worry about.
## [61:30]
The ingress controller.
We can simply create the ingress.
And something is managing it.
That thing is ingress controller.
Only you now have the power to decide.
Which one of them you want to use.
Do we now understand it.
Can we do a pull.
I am going to skip this slide.
But you know.
Try it out.
Anyways I am assuming.
All of you are not trying it out right now.
But after the class.
Try this out.
Try to install traffic as the ingress controller.
And once you do that.
You know.
You will see some problems.
What are those problems.
Still at 18%.
Alrighty.
I think either way.
We will have to proceed.
But I am normally reaching.
Some simpler concepts.
I will come back.
Here if you have any questions.
Give me 15 minutes to finish.
Some simpler concepts.
## [62:00]
And then we will.
Answer some questions.
Let's finish.
Secrets and ConfigMaps.
Which is a much simpler concept.
To just compare to.
An ingress controller.
If you are running Kubernetes.
You can use user problems.
Alright.
Secrets and ConfigMaps.
Forget about ingresses.
Hard concept.
Simple concept.
Kubernetes.
Suggest some standard.
Configuration practices.
If you are using Kubernetes.
If you are going in an interview.
They ask these questions.
These are the answers you have to give.
You should always create a deployment.
Rather than creating naked pods.
Don't create pods without deployment.
If they go down.
They never come back up.
You should have replicas.
You should have deployments.
That's the right way to create pods.
Write configuration files using YAML.
## [62:30]
Rather than JSON.
I think there is a way to.
Input JSON.
In the Kubernetes API as well.
But you know.
If it is hard to read.
That's what you should use.
And lastly.
Configuration files.
Should be stored in version control.
Before they are pushed to the cluster.
This is important.
This is what we will be doing in the lab.
Next week.
You know.
I have been running this.
On my machine.
Make it like this.
Basically.
This code should go to GitHub.
There should be a repository.
Another CI/CD pipeline that should run this.
Apply.
There should always be version control.
No developer should be running them.
On their machine like this.
So you know.
Yeah.
Don't do this.
There are also access control rules.
## [63:00]
You cannot do this.
You only have read access.
You don't have write access.
You can't really change the Kubernetes cluster.
But even if you do have access.
Check in your code.
Check in these manifest files.
Believe it or not.
That's what DevOps engineers.
Kubernetes engineers are doing.
They are constantly changing these files.
Basically from there.
The Kubernetes open APIs.
Also.
Exposes a way to.
Store config.
Of your application.
Outside the image or pod.
Generally there is.
There is this rule of thumb.
That you should keep in mind.
If you ever create a back end.
Docker image.
If you are ever pushing something.
On you know.
Docker.
Hub.
You are pushing your own image there.
Don't bake in your secrets.
In the image.
## [63:30]
I read.
If you are pushing any repository over here.
If there is a person who has pushed.
You know.
Mongo.
Image.
This should have all of your code.
This should not have any of your secrets.
Because.
Even if it's a private repository.
It's bad practice too.
Put your secrets directly in the Docker image.
Rule of thumb is.
Whatever are these secrets.
Whatever are these.
Configuration parameters.
What does configuration parameters mean?
It means that you configure your app.
If you have a Node.js application.
Where you know.
You have written some code.
The database URL there.
This is a secret.
You can't really put it in a Docker image.
Redis URL.
## [64:00]
You get the idea.
Your authentication password.
Your JWT secret.
These are things.
You don't want to hard code in an image.
Similarly.
There are a bunch of things.
Even if people know them.
It's fine.
But there are configuration parameters.
A good example might be.
How many database.
Instances.
Do you need to connect to.
How often.
Do you want to scrape metrics.
If you remember.
Prometheus and Garfana.
That we did.
We were scraping metrics every 15 seconds.
Now this is just a number.
This is not a secret.
Even if you bake this in a Docker image.
Doesn't really matter.
There's a number over here.
If you bake in a secret over here.
## [64:30]
Your JWT secret.
Then it's a problem.
Why is that a problem?
I have a private Docker repository.
Still.
It's just bad practice.
For your image to have any secrets.
Or any configuration parameters.
A new term I'm introducing here is.
Config parameters.
Basically means you know.
Something that lets you configure your app.
Whenever you will run this image.
Whenever you run the command.
Docker run image.
You should pass these as.
Environment variables.
Yeah.
Database URL is this.
And.
You know.
Whatever.
Redis URL.
Is this.
And even things that are not secrets.
Pole interval.
Is.
20.
Something like this.
Both.
## [65:00]
Secrets.
Which is you know.
All of these things you see right here.
As well as.
Non-secret configuration parameters.
Things that even if they are known to the world.
You should still.
Pass them in.
From outside the application.
What do I mean by outside the application?
I mean.
Whenever you are starting the image.
Is when you specify them.
If you might remember.
Any code base that you might try to pull locally.
You create a .env file first.
You put your environment variables there.
These variables can be of two types.
They can be secrets.
And they can be normal standard things.
If I go to.
Any code base.
If I go to cal.com code base.
And open you know.
## [65:30]
The main repository.
You see there is this top level.
Env.example file.
Which has a bunch of things.
Now some of these are secrets.
But a public API URL is fine.
Can be public.
Trying to find something that's you know.
Most of these are private things.
You don't want to expose.
There are some things that are public.
How do you.
Do this configuration management.
In Kubernetes.
Is what secrets and config maps.
Let's kick things off with.
Config maps.
Configuration maps.
They let you.
Configure your application.
They are not secrets.
The difference between.
Let's just first go through.
The difference between both of them.
There are two things we are learning.
Secrets and config maps.
There are some key differences between them.
## [66:00]
Secrets are designed.
To store sensitive data.
Passwords.
Database URLs.
Redis URLs.
Things like these.
Config maps.
Non secret data.
Configuration variables.
Environment variables.
Whenever you create.
A secret.
You have to encode it in base 64.
What does base 64 encoding mean.
It's just.
If you take some.
Spring like this.
You can encode this.
Into.
Base 64.
What does base 64 mean.
Very simple algorithm.
Just make sure all the.
Final output has.
Alphanimary characters.
Understand some characters.
Then.
Those characters.
Don't.
Base 64.
## [66:30]
Encoder.
Just go to this website.
Put some text here.
Hello world.
Click on encode.
This text that you see on the right.
This is base.
Oh.
Oopsie daisy.
Feel like there's a lag.
Much better.
Akash tell me about there's a lag.
This is the base 64 encoded version of this.
If I.
Decode this.
It will give me back.
Hello world.
Whenever you are creating a secret.
Eventually we just have yaml files like this.
Nothing to complicate here.
Just like we had simple.
Yaml file for deployment and services.
We have a yaml file that looks like this.
Okay.
This is a config map.
Your.
Pole interval is 15 seconds.
And this is your secret.
Your API key is this thing.
## [67:00]
Your password is this thing.
The only thing to know is.
This isn't plain text.
This is base 64 encoded.
It's very easy to take a string.
It's very easy to decode it as well.
It's encoding.
It's not.
Hashing.
So you can always convert it back to.
Volatility and updates.
Since these things.
Sort of non secrets.
You don't update them very often.
But a lot of times you update these secrets.
You.
What's called cycle.
Yeah.
The database secret is this.
And the same thing is stored over here.
And the future if you change it over there.
You change it over here as well.
You keep cycling these secrets.
Because you know.
If they ever get exposed.
You want to cycle to anyone.
Okay.
The database secret is this.
And the same thing is stored over here.
And the future if you change it over there.
## [67:30]
You keep cycling these secrets.
Because you know.
If they ever get exposed.
You want to cycle to anyone.
Kubernetes features.
This is the biggest difference.
You know.
You can all.
You can just use secrets for everything.
You can just use config maps for everything.
But secrets.
As the name suggests.
You can store them in some very.
Secure places.
If you go here.
On this URL that I responded to.
There are these.
Cloud provider specific vaults.
That you can use.
To you know.
Store your final secrets.
AWS for example has.
This provider.
That you know.
That you can basically.
Let you hook into.
More secure places.
We'll probably do this eventually.
Other than you know.
## [68:00]
Just storing it in your.
Kubernetes cluster.
Versus config maps.
You don't worry about this.
They just exist in your.
ETCD.
What is ETCD?
The database that.
Kubernetes has in the master node.
This also exists in the.
ETCD in plain text.
But.
You can secure this.
Encrypt this.
If you want to.
And probably should.
Because you know.
These are secrets.
You don't want them.
Even if they're in your.
Kubernetes cluster.
Realistically.
It's.
If a developer wants to grow.
They can reach your secret.
And hence.
It's a good idea.
To store them externally.
Cool.
Too much detail already.
## [68:30]
Let's go back to config maps.
How do you create a config map?
How do you use it?
Simple stuff.
Config map is easy.
Secrets are a little harder.
Config maps are straight forward.
This is how you create a config map.
You say.
You know.
Non secret things.
Cache size.
How much.
How long should I cache a specific key for.
That's a good thing to store.
It's not a secret.
Payment gateway URL.
URL doesn't need to be secret.
The API key probably needs to be.
But the URL is fine.
Things like these.
There are two types of.
Things you can store.
Things that are.
In a single line.
Or you can you know.
Store a whole file.
As config maps as well.
So you know.
If you want to store a whole file.
## [69:00]
Multi line.
Config basically.
Then you can use this sort of syntax.
The name of it.
Colon.
Put a.
Or over here.
And then you know.
Read.env file.
Like this.
In a file like key.
Or you can you know.
Have simple key value pairs.
Based on.
However you are using this.
In your final application.
I have created.
A simple express application.
That is going to you know.
Read all of these.
Config variables.
So.
Environment variables.
If you look at this simple express app.
Hopefully.
This is a little familiar now.
Going back to simple node.
Just code.
I initialize an express application.
And I say.
## [69:30]
Anytime a request comes to the.
Slash endpoint.
Initialize.
The.
These variables.
As process.env.
Database URL.
Process.env.
I thought.
You can inject these secrets.
As environment variables.
Yes.
You can inject these as environment variables.
You can also mount these as files.
If this is a.env file.
That you are storing here.
You can mount this.env file on your.
Final pod.
We will see that very soon.
If you look at the express code.
It is getting these.
It is getting these.
From environment variables.
It is getting these.
By reading through config files.
What does this read config file function do?
It just does a fs.read file sync.
It just synchronously reads the file.
And you know.
Gives you back the contents.
## [70:00]
Then we finally return.
Both the environment variables.
And all the files that have been written.
This is a simple express application.
I can run this independently.
I can pass it in.
Environment variables independently.
I can run this inside Docker.
I can pass it in.
Environment variables inside Docker.
Or.
I can run it in a Kubernetes cluster.
Where.
I use config maps.
To pass in the environment variables.
Let's see how you can do.
The third one.
And maybe the second one.
First thing you have to do is.
Containerize this application.
Thankfully I have containerized it for you.
I have also pushed it already.
In a public repository.
If you go to.
100xtevs.env-backend.
You will find this.
Docker.
Image that exists on the internet.
Which has this code.
But containerized.
How can you run it locally?
## [70:30]
You can do something like.
You don't have to use Kubernetes.
You can simply do.
Docker run.
If you want to.
Really see it's power.
What should you do?
I am going to kill the container.
I am going to run it.
With this port mapping.
My machine's 3003 port.
Points to the 3000 port of the machine.
Of the container.
And.
I am going to pass it an environment variable.
Database URL is equal to ASV.
Notice.
What we are doing in the application code.
We are getting.
This environment variable.
And eventually.
Sending it back to the user.
## [71:00]
So if I start this container.
With these environment variables.
And go to localhost:3003.
You will see it says.
Database URL is ASV.
So can you see.
How.
The docker hub image.
Has.
No secrets of mine.
No configuration parameters of mine.
Whoever is starting the docker image.
Whoever is using this container.
Is the person who needs to.
Inject the environment variables.
Question is.
How can you do that in.
Kubernetes.
Let me.
Kill this docker container.
Let me open.
Deployment.yaml.
And let me replace.
You know.
## [71:30]
This engine.x image.
With.
100x devs.
Slash.
Env backend.
Cooling latest.
The airport should probably.
3000.
If I go back here.
Probably have a better deployment here.
Let's read through the.
Complete deployment.
What do I have to do now?
Yeah.
I want to start a deployment.
That runs my image.
But.
Along with.
Look at the deployment.
It's really.
Let's look at it.
What does it say?
It says.
Create a deployment.
This is the name for it.
There is going to be one replica.
These are the labels.
This is the template.
## [72:00]
Spec becomes complicated now.
You are starting the image.
100x devs.env backend.
That is fine.
Container port.
The port.
Environment variables.
This section is complicated.
Can you give simple environment variables?
Yes.
You can simply do.
Key.
And values.
Whatever you want.
You can do this as well.
Or.
If you want to get them from your.
Config maps.
Then you can say.
Get the value from.
A config map.
This is the name of my config map.
Get it from.
If you remember.
What was present at the top of this slide.
Let me copy this.
And paste it above.
I created.
A config map.
I said.
## [72:30]
Create.
Something of type.
Config map.
And this is the database URL there.
This is the cache size there.
This is the name.
Of my config map.
If I just apply this much.
Let me remove everything else.
Below.
If I just apply this much.
Cubecutle.
Apply.
Dash F.
Deployment 2.yaml.
You will see it says.
Config map has been created.
If I do.
Cubecutle.
Get config map.
It tells me.
Has all of my.
Configuration parameters.
Now if I create a deployment.
Where I say.
Here the environment variable database URL.
Will come from this.
## [73:00]
Ecom backend config.
The key of my secret that I want is.
Database URL.
The key that I want here is cache size.
The key that I want here is.
Payment gateway URL.
So on and so forth.
Pass these environment variables.
Just how.
I was passing it here in.
Docker.
How was I passing it here in Docker.
Dash E.
Database URL equal to whatever I wanted.
How am I doing it here in my.
Kubernetes cluster.
I am saying here.
There is this config map.
There is a central place.
Where I have put all of my configurations.
Just pull it from there.
You will find a database key there.
That is what you have to pass in.
As a database URL.
You will find a cache size key there.
That is what you have to pass.
As this environment variable.
All of these are defined.
Here.
## [73:30]
At the top.
And I created a config map type.
This is how you pass.
Simple environment variables.
One extra thing that you can do.
After.
I pass all of these environment variables.
One extra thing that.
That is done at the end.
Is volume mounts.
They are.
Amongst these secrets.
This application.properties.
As I said.
Is a file.
Which means it is multi line configurations.
Same for this guy.
Same for this guy.
They are not.
Single string colon string.
You can mount these as.
Files.
On your file container.
What if I could write something like this.
Dot env.
Minus core size.
Equal to 10.
And session time out of 3000.
So on and so forth.
## [74:00]
What if I want this to reach a file.
In my final.
Pod.
You can do that.
For these config map parameters.
By using something called.
Volume mounts and volumes.
You can create.
A new volume.
Create a new volume.
Called config volume.
Which.
Picks.
All the configurations from.
Ecom back in config.
And then.
You create a volume amount.
On your.
Container.
This specific container.
Has amount to.
This specific.
Config volume.
I think I have a better visualization for this.
Let's see.
Do.
There you go.
What does it say.
It says.
## [74:30]
Create a volume mount.
Mount a volume to this container.
Do you remember.
Docker mounts.
Do you remember.
Docker run dash V.
Some path.
Can be mounted to you know.
Some path inside the container.
If you go to the video.
Titled bind mounts.
You will see this there.
Similarly.
The container that you are starting over here.
You say.
Create a volume mount.
Not over here.
That gets everything from this.
Ecommerce backend.
Config.
Config map.
What is this?
This is the config map that I created.
Here at the top.
Get all the keys from there.
You know.
Create files.
Let's see how this looks in action.
How it looks in action very soon.
Here we've created.
## [75:00]
A volume mount.
Which.
Depends on this volume.
Which.
Why did I create this.
Which.
Is you know.
Dependent on this specific.
Secret name.
Too fast.
Too fast.
Too fast.
Let's take a breather.
Let's apply this.
Let's see this in action.
Then we'll go through this file again.
Let's apply this.
Let's apply.
A deployment and a config map.
If you ignore everything.
What am I doing.
I'm creating a deployment.
And I'm creating a config map.
No third thing we have to worry about.
Okay.
Creating a config map.
Creating a deployment.
Of course there are extra details here.
This specific file.
Do we have a service for this.
## [75:30]
Oh God.
We'll need a service for this as well.
Deployment.
Yeah.
We'll need a service.
And we have created it.
We also need a service to.
Expose the deployment.
Let me just show this once and then you know.
Let's pick this up tomorrow.
If I'm being honest.
I'm already in.
I feel like.
Maybe we can explain this better.
Noteboard.
Let's just do this tomorrow.
So we have two more things to cover tomorrow.
One fig maps.
Secrets.
And maybe this traffic controller.
So we have two more things to cover tomorrow.
One fig maps.
Secrets.
And maybe this traffic controller.
One fig maps.
Secrets.
And maybe this traffic controller.
Maybe not.
But we'll start tomorrow from secrets.
## [76:00]
I'll go from there.
Yeah.
I still have to take you through it once.
Basically config maps.
As I said.
It's another type in Kubernetes.
That lets you define a bunch of these.
Configurations.
And then you can use these configurations.
In your final Kubernetes cluster.
Either as environment variables like this.
Or as volume amounts.
Let's look at environment variables first.
If you start this application finally.
You will see these environment variables populated in your application.
So that's the easy bit.
Okay.
You have these environment variables in a config map.
A central place.
Where you know.
Multiple applications can use this config map.
These five we were passing in.
The express app was able to get these five environment variables.
## [76:30]
The other type we have is.
A bunch of files that we want to mount on the container.
We want.
We look at the express code again.
What was the express code?
But the express code was reading a bunch of files.
And finally you know.
Logging the files over here.
And you can also mount these.
Files that you saw directly on the container.
What does mounting it mean?
They'll become.
They'll be part of the file system on the final container.
You can.
You are node.js file.
And use them.
And finally lock them.
Let's do a poll.
And then we will do questions.
We'll do this again.
We'll do this tomorrow.
Secrets and config maps tomorrow.
If you understood config maps secrets.
I'm fairly similar.
And then.
Let's do a poll.
And then we will do questions.
We'll do this again though.
We'll do this tomorrow.
## [77:00]
Secrets and config maps tomorrow.
If you understood config maps secrets.
I'm fairly similar.
And then.
Yeah.
That's actually all for today.
So take care of it.
Not too bad.
Alrighty.
Today's class was fast.
I was doing the last part.
If you remove the last part.
Which is secrets and config maps.
Which we will do again tomorrow.
Let's do.
Just one last poll.
Then I'll open it up for questions.
Ignoring the secrets part.
And the config maps part.
Everything else before.
It's basically just means the ingress part.
Do we understand ingresses?
Because ingresses are actually much harder than config maps.
This should be straightforward.
Do we understand at least ingresses by the end of today?
Okay.
Decent up to 88%.
Great.
85%.
## [77:30]
I'll open it up for Q and A.
Which includes.
If you want to ask questions around secrets and config maps.
That's fine as well.
If you want to stick to this.
This thing as well.
Alright.
Cool.
Controllers again.
What if.
Let the questions flow in the desktop.
Notes incoming.
Thank you.
If the environment variable is encoded.
And set in config maps.
Then I can still decode and get the original value.
Yes.
## [78:00]
How are you encoding it?
So it's not encoded in config maps.
It's encoded in secrets.
And yes.
You can always decode it.
And you know.
Get back the final value.
Can multiple namespaces be created in a single node?
Yes.
You can have multiple namespaces in a single cluster.
Namespaces are a cluster concept.
They're not a node concept.
Yes.
As you saw.
I had you know.
CubeCuttle.
Get namespace.
Yeah.
Like a bunch of namespaces over here.
Controllers again.
Let me get to that very soon.
I saw a message from a moderator that said.
Slow.
## [78:30]
Uh.
Last minute items.
What is that?
I have three people posted the same link.
Any last minute items before the meeting ends.
Otter.ai.
Huh.
Sorry.
People posted this.
I don't know what this is.
Okay.
Um.
Let me know something pretty cool.
Oh.
Hello.
Hello.
Mic testing.
Ah.
Pretty cool.
I'm not testing.
Okay.
Let's open it up for questions guys.
Uh.
Have you read coolify?
It's pretty cool.
It's a virtual open source alternative.
## [79:00]
I have heard of one.
I don't know if this is one.
But yeah.
Uh.
Okay.
Let's open it up for questions guys.
Coolify.
It's pretty cool.
It's a virtual open source alternative.
I don't know if this is one.
But yeah.
I haven't tried it.
Just saw one a few months ago.
Did not really proceed.
Um.
Traffics in this controller.
YAML file doesn't contain the annotations.
Like the target.
That's correct.
Attention this thing.
This thing.
When you route to Apache or pod.
That doesn't have the route like Apache.
That's correct.
That is the reason why.
Mohamed that is perfect.
That is exactly the reason why it doesn't work.
Uh.
PR review when.
Probably Monday.
## [79:30]
Hopefully.
No not Monday.
Probably Tuesday.
What if load balancer service and kubectl.
What if we use load balancer service.
And do kubectl port forwarding.
For local debugging.
You don't need ingresses.
Unless.
You have 20 services now.
You know.
You want to have a single domain name.
No web 3 alphas.
Let's see.
No.
Nothing.
Nothing I can think of.
Looking for referrals.
Main thing.
PR right.
Doesn't matter if it merged.
Doesn't matter if it merged.
No one's looking at it.
But it's a good PR.
You know.
It's nice enough.
This guy who's a lawyer.
I referred him.
In the convert to monaripo issue.
Can we use PNPM.
## [80:00]
Preferably just use yarn.
Um.
Not all people have PNPM.
What are we pursuing in Zelda project.
Simple order books.
There's actually a video that I already have on YouTube.
Pretty much the same thing.
Delimit of 6th of July.
If everything was fine.
Two of them are in Delhi.
Trying to make it happen.
But you know Delhi is very hard.
6th of July evening.
Is the current plan.
We will see.
For every DevOps thing I can't remember.
And need to google gpt command.
In the yaml file.
Yes.
Yes.
Same.
Why didn't we create the apache nginx.
## [80:30]
In separate namespaces.
Depends.
I mean you can create that.
There's no one.
Nothing's stopping you.
And your application will not change at all.
If you add a namespace in there.
Um.
Very simple.
Two application.
Two application cluster.
We have just two simple applications running.
A frontend and a backend for example.
So I did not.
Feel free to add.
Won't change anything.
How super minutes.
Pretty good.
Didn't feel a difference compared to copilot.
If I'm honest.
Um.
Should I focus on backend for stack.
My laptop hangs with yaml.
Okay.
I made an order book.
In memory.
In rust.
Okay.
How are they scaled.
As well as data being stored in memory.
It's a great question.
## [81:00]
You don't scale order books.
They run on a single core.
On a single machine.
You just hope.
That single core is able to handle it.
You shard them.
If you have 10 different order books.
You have them running on 10 different cores.
But you never scale order books.
Also a single core can handle it.
Or whatever.
50, 100 orders.
That might be coming in a second.
Or whatever.
The frequency is.
There is no way to horizontally scale order books.
You can't even do it.
Can you make videos.
On system design specifically.
For remote job interviews.
Sure.
But.
For remote job interviews.
Okay.
If there is no more questions around.
Kubernetes.
You can have a casual chat.
Remote jobs.
System design is usually.
## [81:30]
Ninety percent.
Maybe more of.
The times I've interviewed.
They ask you.
About the product.
They will be like.
How would you build a wallet.
Explain your way.
And you know.
They go from there.
There is no.
Playbook to follow.
They don't ask.
You know.
This is an application.
How you build it.
A basic version of it.
Then you ask a bunch of questions.
Not really close.
Ran into issues.
On Kubernetes.
Mac OS.
I do not.
But again.
We should just use.
Walter.
Walter is free.
If you put it in your card.
I think.
It's.
## [82:00]
If it doesn't run free locally.
Vishnu.
Okay.
I remember you Vishnu.
I did message one guy.
Wait.
Were you not connected to that guy?
Someone was connected to that guy.
I don't know his name.
I saved his name.
As the podcast guy.
Because he was part of.
Just remind me.
If that guy did not go in.
Then happy to.
Thank you.
If you bring.
You will sign a delimiter.
Certificate.
Oh yeah.
Depends on the number of people.
But you know.
There are many things.
To learn.
If you can.
Keep some advice on that.
There are standard things to learn.
For example.
How do you scale a backend.
## [82:30]
What is caching.
How do you write through cache.
How do you scale a database.
If your number of requests selects.
What will you do.
How will you build a monitoring system on top of it.
And things like that.
These are standard questions.
Then there are specific questions.
Of that specific.
Organization that you are joining.
If you are joining.
A trading company.
And you know.
The last question.
This happened with us.
Day before yesterday.
How do you solve this.
They spend a lot of time.
Solving that problem right.
So.
They have a lot of context of it.
They can.
Will you very well on it.
Which is why.
You know.
If you are preparing for a system design interview.
Prepare it.
With some nuance to that company.
## [83:00]
That company is.
You know is.
An e-commerce website.
Standard things that might happen.
Is available.
Back in applications.
And go from there.
No plan for any other meet up on.
In a second quarter at least.
I think Delhi.
Based on how Delhi goes.
You will see.
Full eyes on Delhi right now.
Where.
To learn about.
Standard system design.
You will find videos on YouTube.
One good thing to do is.
You build a lot of backing.
For example.
What are the challenges here.
Think of it from scratch.
A lot of time goes into building the system design.
Rather than writing the code.
That is one way.
Other than that.
There is one thing I saw.
So real time leaderboard.
I was reading about recently.
You know.
## [83:30]
I reached a person.
I don't know.
I'm not vouching for him.
Or I don't know if he's good or bad.
But you know.
At least that.
Blockpost was really good.
Let's see.
Systemdesign.1.
Was this it?
No.
Yeah.
This is it.
So you know.
Maybe this guy.
I don't know.
I don't know.
This specific blockpost was really good.
Oh shit.
I don't know.
He has a newsletter.
Probably has some.
I don't know.
You can choose if you want to do it.
No recommendation.
But you know.
At least for this use case.
Pretty comprehensive guide.
In fact I took some inspiration from him.
This seems like a better structure than what we have in daily code.
You know.
## [84:00]
You have all the sections and subsections.
So on and so forth.
Alrighty.
Briefly once.
If it's a small one I can.
How does one.
When does it end?
Well the hope was.
Next month.
We will see.
Hope was next month.
I was in fact planning.
The meetup to be like a farewell meetup.
I will see.
This is not a small PR store.
Oh making a movie.
I saw this.
And probably the first ones to get more.
Whenever I get time.
Yeah.
Not right now.
Unfortunately.
You have to review imports.
I have to test a lot.
I probably will not be able to review this.
Too big of a PR to review.
But you know.
I need to test this a little bit more.
Solana development.
Even EVM if I'm being honest.
## [84:30]
But you know these more lower language development.
You have to learn a lot of Rust.
To write good smart contracts.
Even if you don't become Solana developer.
You will be like 100 times better than.
You know modern stack engineers.
If you're doing Rust.
So.
So that's one big reason I recommend doing it.
Other than that of course.
You know.
You have to be really good if you want to be a smart contract engineer.
But yeah.
If you want to.
You know.
Join as a full stack engineer.
Then you don't really need smart contracts.
Early.
Even like.
Throughout my crypto journey.
I wrote just one smart contract that got deployed.
That also.
The contract got deployed.
We never wrote the front end for it.
It never reached production.
So you know.
## [85:00]
On a daily basis.
Not expected from an engineer.
So.
Yeah.
No.
Till.
Lifetimes.
Cool.
Cool.
All right.
Any more questions guys.
Should we call it.
Could you quickly discuss.
The system design.
Large scale.
Link management system application.
Including analytics.
Oof.
Okay.
This is quick.
First principles thinking.
Could of course be wrong.
I don't know.
Link management system.
This specific problem is very common.
You know.
URL shortening basically.
It's a pretty common problem.
And believe it or not.
You would not believe.
Which company asked me this.
## [85:30]
Five years ago.
You will not be able to.
Guess.
So this was asked to me.
By the founder of.
Believe it or not.
When this company was really small.
Like not even raised the first round.
I interviewed that.
Yes.
And there.
This was asked by.
You know.
One of the founders.
So then I knew.
There's a common question.
And.
The way this is solved.
The procedure told.
Which you know.
I don't know if I would take that approach.
But that approach was.
You know.
What is the biggest problem here.
The biggest problem is.
There will be too many requests.
Your URL shortening is to.
Track the.
How many times was.
Called.
## [86:00]
This is a million requests.
Could be a million requests.
What do you do when the request comes.
If the request comes to you know.
Go.cl.
Slash route.
You know.
Do you go.
Hit your database directly.
And do a route.
Count plus one.
That's probably a very bad idea.
You want to.
You don't want to.
Keep hitting the database.
First principles thing.
That comes to mind.
Okay.
So this is going to get very.
Hit very fast.
We want to redirect the user very quickly.
To you know.
Whatever their final website is.
Let's say facebook.com.
So you don't want to wait.
Okay.
Let me update the database first.
And then I will redirect the user.
So what can you do.
You know.
## [86:30]
We will probably.
Quickly throw it onto a queue.
And move on.
And you know.
This queue will eventually get processed.
Basically batch processing.
Okay.
Put it onto a queue.
A store.
A file.
I did not say file.
But you know.
Yeah.
Throw this.
AWS has this tool called.
Kinesis.
Let's do something similar.
You throw a bunch of data.
Eventually process it in batch.
Okay.
We create a very long file of.
One request happened to.
Slash route.
One request happened to.
This route.
So on and so forth.
You create this very big lesson.
50 MB file.
Slash route was hit.
500, 500 times.
## [87:00]
Slash ASKD was hit.
200 times.
On and so forth.
You make this bulk update to.
The SQL database.
So.
This is the first thing that came to mind.
What he says it was.
K.
Which you know.
Actually doesn't sound too bad.
And this might be the standard answer you find on the website.
Which was K.
If you have your server running.
Run it.
Run your specific server behind an Nginx container.
Behind an Nginx proxy.
So you get the idea.
You know.
Your first request.
Go.gl.
Slash some hash.
Reaches an Nginx container.
Which goes you know.
And hits the request.
To your actual backend.
Through a reverse proxy.
And this logs.
## [87:30]
All the requests.
Nginx log file.
And this is something that they've done very well.
They've already written you know.
Slash route pick request.
This thing is already very fast.
Nginx already does it.
So you can just keep processing this file from time to time.
This is the approach he gave me.
I don't know.
I will do this.
I will just do this.
Okay.
You know.
Take the specific.
Every request that comes.
Log it out somewhere.
You know.
It could also be.
You know.
Something like.
A log stash.
Or.
What do you call it.
Once you have that data somewhere.
Hitting the database should happen in batch.
Basically that's the only.
You know.
Tough part here.
Everything else.
## [88:00]
Okay.
If we sign up.
Sign in.
User comes.
User creates a URL.
Slash any route.
Is you know.
Well distributed.
You make sure.
It's available very heavily.
Because this will be hit a lot.
So you know.
The specific system needs to.
Scale very well.
And.
It doesn't do much.
It just takes a request.
And.
Probably sends back a.
Redirect status code.
With the right thing.
Yeah.
Another probably.
Thing that should happen.
If this is the database.
That has your final data.
You definitely cache.
This thing.
You know.
This specific route.
## [88:30]
Points to the specific.
Final URL.
Because.
Because.
Like.
Okay.
Sorry.
Opening chat again.
Why.
Do you.
Think learning rust.
Can make you.
Person in.
Alpha engineer.
Better engineer.
It's just.
You learn a lot about.
You know.
You learn these.
You understand.
How computers work.
The reason.
I am very.
Bullish on learning these.
It's not because.
Most companies.
You know.
Biggest companies.
You know.
You can.
Unfortunately.
The biggest systems.
## [89:00]
So.
Learning them.
Is not something.
Advice for.
Shifting domains.
To MLOps engineer.
So no idea about MLOps.
Or Golang dev.
Or Java back down.
Golang sounds like.
The best one over here.
By a margin.
Or maybe MLOps engineer.
I have no idea.
I would go with Golang.
Yeah.
That would be my recommendation.
That's what I would do.
You should decide.
To do now.
Maybe try to contribute.
To an open source project.
If you build them in TRPC.
Maybe try contributing to TRPC.
Or you know.
Some other projects.
That's the only thing.
That's after that.
If you build a lot of your projects.
You know.
Still not getting anywhere.
## [89:30]
The next time I say.
Oh.
Showing it to everyone else.
You can be positive.
You know.
I don't know man.
I don't know.
I think 10X engineer is a thing.
There are people who are.
10 times more productive.
In a company basically.
In a company.
There are like.
Two engineers who do.
90% of the work.
And 10 engineers who do.
10% of the work.
You know.
That's a thing.
I don't know.
First time I'm hearing it.
Can you review this.
Trade engineering.
Any scope of improvement.
What is trade engineering.
Matching engineering.
Oh.
Okay.
This is the one that you wrote.
Let's see.
## [90:00]
Let's see.
How different it is.
Does this have.
A recovery logic though.
You don't need them to be.
You know.
It's okay.
It's this is how.
Most.
Traders do it as well.
Or trading companies do it as well.
You get the order book.
Fill market order.
Let's see.
Asking price one.
Asking price three.
What is this?
Dummy list orders in order book.
Fill market order.
## [90:30]
And limit order.
And limit order.
And limit order.
Okay.
Marked order equal to order new.
Okay.
Anytime an order comes.
You put a bunch of things on the book.
And then fill it.
Let's see.
engine order book users.
And IDs.
Equal to set up engine and users.
I think.
I'm a little confused.
Why are you setting it up.
## [91:00]
Again.
Anytime the engine is made.
Is this like a dummy order book right now.
Or do the test.
My bad.
My bad.
My bad.
My bad.
My bad.
Okay.
That makes sense.
These are tests.
What did I want to learn.
Fill.
Fill.
Market order.
There you go.
Order book dot fill market order.
Where does order book come from.
Self dot get order book.
Auto books at exchange.
## [91:30]
Super order book limit.
Alright.
So.
I'm a little interested.
To see this.
There you go.
Fill.
There you go.
Fill.
Why is it not searching.
Fill.
Mark it.
There you go.
Sorted orders equal to.
Order.
Order.
Order.
Side.
Ask equal to.
Order book.
Nice.
There you go.
Sorry.
I'm a little interested.
To see this.
There you go.
Fill.
Why is it not searching.
Fill.
Mark it.
Here you go.
Sorted orders equal to.
Order.
Order.
Side.
## [92:00]
Ask equal to.
Order book.
Nice.
Sorted orders equal to.
Order.
Order.
Side.
Ask equal to.
Order book.
It looks like.
We are like.
Almost exactly.
Like a.
Similar.
Follow.
Let's see.
Huh.
This looks pretty good.
Like a similar follow. Let's see. Huh. This looks pretty good. Do you have a video here on Saturday? Do you have any recovery logic in here? What if the book was down? You mentioned this in memory book. I think it is as well.
## [92:30]
So what happens when the process dies? If you haven't handled that yet, here is, you know, go back to our Redis video where I explain the architectures, you know, a little bit of how do you add recovery to this. Basically what you have to do is, so this is how it happens in a few cases. Okay. You know, any request that comes to create an order is received by a receiver, then goes to, believe it or not, a Redis queue, then gets picked by a worker, like an order book worker, which is actually, you know, holding your order book and placing the order. So whenever a request comes to, you know, whatever, create a market order, it doesn't get processed here directly.
## [93:00]
It first goes to a queue and then gets processed here. The reason for this is, this queue lets you rebuild the order book in case, you know, this ever goes down.
So do you have that already? Maybe you do, maybe you don't, I don't know, but that might be one good thing to add. That's pretty good. Um, this is very close to how it's built in a few places. Um, all right. Decentralized fiber.
## [93:30]
Let me see if there's any important question, I'm missing.
What is your first freelancing platform where you started learning? Total.
I've known, yeah, I was a little privileged that I got into Total early. Um, but I started doing Upfuck very soon as well.
Uh, I'm a mobile developer with more than one year experience. Sorry. Um, last question. I'm 20 here. Uh, with a service company and want to change soon.
I know I was currently enjoying it. Uh, just open source repos. Do you think a contributor here? Okay.
Mobile repos. Oh God. Um, I don't know any mobile development repos. One thing I can tell you is we're building a mobile app internally, but we're not building it.
## [94:00]
It's probably not. Oh, you said you know, that makes sense. That's fine. I think it's easy to learn.
If you know, you know, native development, easy to move here. Other side is much harder. Um, I don't have any, I don't have any react native projects.
React native has a bunch of, you know, so expo is a very, maybe a little too much, but expo is a great company to, you know, be part of the founder's extremely rich from, you know, his past, whatever.
So, you know, if you can get him basically, um, if you can understand that, that's good. If you have native app development, probably need it a lot.
## [94:30]
So maybe try expo. It's very hard. I would assume. I've never tried. Um, but that is one company, you know, if you're able to contribute well to expo,
well to expo for three months, I think it's a very clear offer. Uh, yeah. All right. I'll call it here, guys. Thank you for joining. I will see you guys tomorrow.
Well, we'll understand hopefully possession volumes, uh, and, uh, secrets. Right. Let's call it here, guys. I will see you guys tomorrow. Bye-bye. I love that.
I'm just struggling on how to work with recovery. Yeah. Makes sense. I discussed this in that Redis class. I discussed the whole architecture.
There's something called snapshotting. I discussed that. That's pretty much it. You're pretty close to, you know, what's needed. Um, yeah. Just add that in a little bit tomorrow.
## [95:00]
All right, guys. I will call it here. Thank you guys for joining. I will see you guys tomorrow. Bye-bye.
Thank you.
