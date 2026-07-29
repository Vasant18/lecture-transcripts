# 27.1 | Kubernetes Part 1

## [00:00]
same time we don't have to dive into the internals of Kubernetes too much we will from time to time
but the goal is to understand how we can use Kubernetes to deploy applications as an application
developer and also understand all the systems that exist inside Kubernetes if you've already
dived deeper into Kubernetes if you've already worked as a DevOps engineer then a lot of this
might be straightforward at least today's class may be super straightforward let me give a brief
of what we'll be doing today we'll first be understanding what is Kubernetes how we used
to deploy things before Kubernetes how do we deploy things after Kubernetes we'll understand
some standard jargon to know maybe I'll do a poll to understand how many of you already know a bunch
of this how many of you don't then we'll be spending a bunch of time to create a Kubernetes
cluster we'll be creating it locally today but tomorrow or next week we'll try to create it on
## [00:30]
some cloud provider like AWS GCP then we'll understand about the Kubernetes API a bunch of
things from here to here basically is going to be what are pods what are deployments what are replica
sets and what are services services we might do tomorrow as well we'll probably just focus on
from here till slide number 17 so that's a brief of what we're doing now whatever words I've said
how many of you already know this a little bit have done this in the past let me create a quick
poll to understand you know do you know this slash have heard of this some of these things you know
if you do you know cube cuttle do you know what are pods have you heard of them at the very least
## [01:00]
you know what's your level currently let's see save the poll
and launch it this will also give you an idea of you know where the class is generally and you know
all right so 80% no 20% have decent issue of idea or some idea great that means we'll take it slow
we'll do a lot of polls and you know we'll understand in a very beginner friendly fashion
all right without any further ado the recording has started let's get right into it guys let me also
connect my ipad today because slightly visual class we're going to understand about kubernetes this
technology was introduced at google a few years ago eventually they open sourced it and it is
## [01:30]
primarily used to deploy applications okay that we have deployed applications in the past without
kubernetes as well we deployed it directly on ec2 what exactly does kubernetes give us and here i will
introduce our very first jargon called container orchestration
there are two words here to learn containers and orchestration containers hopefully we understand by
now here we used docker to create these small machines mini machines self-dependent containers
inside which we used to run our front-end applications sometimes back-end applications sometimes
## [02:00]
even mongodb we used to run inside containers containers so containers became a more generic concept
primarily made famous by docker a lot of companies started to use containerization
care if we have a code base on github let's say this is github.com slash facebook slash back-end let's say
then whenever we deploy this whenever we deploy this on let's say an ec2 machine
we run docker over here and we deploy this in a small docker container
we do not directly take this let's say node.js code and put it on an ec2 machine
## [02:30]
we don't run it natively over here we run it on a docker container what is the benefit of doing this
your application is isolated it's very easy for you to start it on a fresh ec2 machine if i bring up
a fresh ec2 machine and i want to start let's say my facebook.com slash back-end over here
then i will first have to install node then have to install maybe pm2 then install a bunch of
dependencies then i will have to run node index node.js there are a lot of steps i have to do and i have
to repeat them on every machine if i move over from aws to let's say gcp then again i have to do the
## [03:00]
same thing i have to install node.js there i have to understand what is what are the steps to install
node.js on that machine and hence came the concept of containers kr doesn't matter what operating
system you're running it on it could be an ec2 machine it could be a google cloud provider machine
it could be a mac machine doesn't matter you install docker there that is the first thing you have to
do and once you have installed a docker all you have to do is docker run and then image name
if you run this command there will be a mini container that will be started this will be a
self-sufficient container it will have node.js it will have all the dependencies that are needed
to start your application a single command can run it everywhere that is the benefit of containers
## [03:30]
that is what a bunch of runtimes give you docker is just one container runtime now there is podman
if you've heard of it a bunch of other popular container runtimes exist docker is the most popular
one sort of has built a good business around containers but then came a new technology container
orchestration what does orchestration mean who is an orchestrator if you've seen operas at
all there's a person who's orchestrating you know violin guy guitar guy so on and so forth that is what
an orchestrator is and hence what would container orchestration mean it would mean
if you have a bunch of machines if i have let's say an ec2 machine and even maybe a gcp machine
## [04:00]
and maybe my own machine in a data center that i sort of rented what if there could be a process
that could be like a back-end server go here start a small container of back-end over here front-end
container go here start a small container of front-end over here and if this back-end container
let's say goes down for whatever reason it would restart the back-end container what if something
could orchestrate yeah you run here you run here you run here rather than the developer
first starting a machine
then installing docker on that machine then run doing a docker run if it ever goes down the server
## [04:30]
the developer again going into the machine again running docker run there is so much effort that
even though it's containerized there is some benefit on it being containerized but until you have
container orchestration unless you have someone who's constantly looking at your cluster
another jargon i'm introducing here cluster what is a cluster a bunch of machines you might have an ec2
machine a gcp machine another ec2 machine let's say and then your own machine in a data center
if there is someone who's looking at this cluster constantly and you could just tell that someone
okay bro please run two containers of my back-end one container of my front-end and then you know two
## [05:00]
containers of maybe kafka and then that thing orchestrates itself yeah i have to run two back-end
containers let me run one over here and one over here for resiliency in case the server goes down
there is a backup container running over here then this does go down this orchestrator only starts
the back-end container on another server it is constantly keeping track of what services have
gone down and restarting them based on this spec that you give him another jargon i introduced here
spec or specification you give it a specification you give it a file where you say here please run two
## [05:30]
containers of this image one container of this image two containers of this image on my cluster
here are a bunch of machines that i own and then something which in this case is kubernetes
orchestrates those things running over there that is what kubernetes or more specifically container
orchestration means let's read through the first slide what does it say docker is a prerequisite
before you start you can do kubernetes without docker as well there are various container runtimes
as i said but at least for today the way to start kubernetes locally we'll use docker and the
containers that we'll be running are also going to be docker containers so you should have knowledge
of docker you should also have docker installed locally today kubernetes popularly known as k8s so
## [06:00]
this is some jargon that we'll use throughout the slides whenever i say k8s it means i'm saying
kubernetes why is kubernetes called k8s because after k there are eight characters before you reach
yes kubernetes is a container orchestration engine which as the name suggests lets you create delete
and update containers this is useful when you have docker images in the docker registry let's say
and you want to deploy them in a cloud native fashion what does cloud native fashion mean means
you don't want to worry about ec2 i want to deploy or gcp i want to deploy i want my application to be
deployed anywhere if you want kubernetes is a cloud native technology it works with aws it works with gcp
## [06:30]
it works with your own data center as well as long as you can install the kubernetes software there
it will just work you have to do the same things slash follow the same steps to deploy your application
on gcp or aws as long as you have a kubernetes cluster over there you want to not worry about
patching crashes if your container ever goes down you want kubernetes to take care of it and bring
it back up you want the system to auto heal you want to auto scale using some simple constructs
hakira vito can auto scale without kubernetes as well yes you can there are many ways to auto scale
create more servers create less servers kubernetes lets you do it in very simple
specification files or specs you can write down here the cpu usage if it goes above a certain level
## [07:00]
start more servers bring down more servers you can do it outside of kubernetes as well this isn't the
biggest selling point of kubernetes the bigger selling points are okay if you want to ever make
sure it's very easy for you to move from aws to gcp then kubernetes is a great choice if you want to
not worry about patching if you want someone else to always keep on looking at your resources and
restarting them then it is a great choice you want to observe your complete system in a simple
dashboard you want to see care what all machines am i running what all containers am i running inside
them for example here i showed okay we had four machines and this machine was running a backend
container this machine was running a backend container what if you could see all of this in a nice dashboard
## [07:30]
discover your system here we have four nodes up currently and amongst these four nodes we have
x containers running if your node goes down you can see that in a dashboard you don't have to worry
about restarting machines and you know installing a software there everything else is done for you
that is a brief of why you want to use why you would want to use kubernetes as we go through the
slides you'll see this in a little more detail what does a final kubernetes cluster look like how would
your application look like deployed on the internet if you're using kubernetes you will have
multiple machines like this for example aws machine 1 2 and 3 and you'll be running your containers
over here what are containers think of them as docker containers for now okay you created an image for your
## [08:00]
backend what was an image if i go to docker hub and let's say open an image this is the nginx image
you can create your own images if you remember back to the docker class we would containerize our
application we would convert our node.js application into an image and push it over to docker hub
given you have this image let's say your own image for your own node.js process you can start it like
this in various machines and then your end user can hit an endpoint that looks like backend.100xjfs.com
and the request will eventually reach either this container or this container or this container
## [08:30]
there will be load balancing to you know make sure that the load is distributed correctly across all
of your containers you run a single command okay i want five replicas of my backend i want five
containers of my backend and something else takes care of adding a new backend here adding a new
backend container here you want to downscale you change just a number somewhere you change a number
from three to one it destroys this container and this container you have a single container that is
that is what kubernetes or more specifically container orchestration stands for kubernetes is also known
as k8s why because this all right cool too much detail to dive into too early so let's take a step
back and understand how did we deploy applications before kubernetes now we have deployed applications
## [09:00]
many times we deployed it on aws we deployed it on an ec2 machine we also deployed it using cdns
if you remember specifically frontends so how have we deployed applications until now if you remember
the auto scaling group class we created an auto scaling group of multiple machines there is
backend machine one backend machine two you can increase these number of machines decrease these
number of machines where your node.js application is running and you would have a load balancer in
front of them anytime a request comes to let's say api.hundredx.com it hits the load balancer
which sends the request to one of these backend servers to handle that is how we have done
backend deployment until now now you could run the application directly over here you could run
## [09:30]
node.js slash index.js or you could have a docker container running that has a port mapping so that
the request that's coming is going to a docker container doesn't matter what you deploy here or how you
deploy here this is how we've been deploying for a while now even in more easier terms we've also
deployed like this here you don't need a load balancer we have a single
ec2 machine any request that comes to app.hundredx.com let's say or your website.com it directly hits
your server and your server is what handles it this is how currently app.hundredx.com works if
you go to this website this request goes directly to an ec2 machine if you ping app.hundredx.com
## [10:00]
what do you see you see an ip of a server this is not a load balancer unless you have a very big
application you don't need a load balancer you don't need a lot of servers handling your requests
you can have a single server we have a single server right now if i go into the server
if i go ssh my key ubuntu add the rate of the ip of the server then i can actually go into this
single machine that exists where all of the requests go when someone goes to app.hundredx.com
## [10:30]
if you look at it i was able to ssh into this machine the ip is the same as the ip that comes
when you go to app.hundredx.com and if i go here you will see there is a folder called cms which is
hosting our code and we are running it directly on the machine very simple naive way to run
applications we have many classes in which we have discussed this how do you deploy a next
jess application node jess application on the internet you can do this for a front end as well
for example if you have a next jess application you can have it hosted on a single machine where the
user is sending requests or if you remember we had a class where we discussed how to deploy
front ends on aws where we said here if you have a react application in the end a react
## [11:00]
application is just a bunch of html css and javascript files you write a lot of code but that gets
converted down to html css and javascript files so rather than hosting these files on an ec2 machine
and whenever a user comes returning them back index.html rather than doing this we said you can take all
of these files and deploy them on an object store like s3 and whenever a user tries to request
your website for example on mywebsite.com you take this request the request goes to a cdn a content
## [11:30]
delivery network which forwards it to s3 gets back the response caches the response and returns it to
the end user you don't even need an ec2 machine over here you can simply expose the files over an
object store just like you would a video if you html css and javascript are just files this is just a
file on a server that's that looks like this index.html index.css file or script.js it's just files that
you can store on something like s3 and whenever a user comes to yourwebsite.com you can return them
that file that's exactly what happens when I visit a website right if I go to excel.com what happens
when I press enter over here if you go to the network tab it gets back a bunch of files it gets back
## [12:00]
an index.html file a font file a css file so why not store them directly over here and return them
to the user these are the three ways we have deployed contents until now number one a very
complex backend that you want to auto scale we created an auto scaling group where we had multiple
backend machines we put a load balancer in front whenever user sends a request request comes to the
load balancer and it goes to one of these two machines what is the class for this the class on
auto scaling groups is where we discussed this architecture then we did if you have a simple
application you don't want it to auto scale you want it to be stored on a simple machine
you can simply start your application here npm run dev and then whenever a user comes they are
## [12:30]
directly hitting your server you don't need a load balancer to be in the picture because there is a
single machine that's handling all the requests and lastly a slightly more I wouldn't call it complex
but the right way to host react frontends is to host them on an object store like s3 and expose them
over a cdn like cloudflare again we have a class on this in which we divide the class is called
deploying frontends on aws this is how you would deploy applications before kubernetes now let's
understand how does this architecture change if you bring kubernetes into the picture how do you
deploy applications on a kubernetes cluster what even is a kubernetes cluster and how do you create
## [13:00]
one after kubernetes your frontend backend whatever you have deployed are all pods in your kubernetes
cluster now we have just introduced two new terms a pod and a kubernetes cluster let's try to deep dive
into just these two terms for now and eventually there is a bunch of jargon we need to discuss
but before that let's understand how do you deploy applications if you want to deploy them using
kubernetes number one you create a bunch of machines on amazon you go to amazon you start five ec2
machines or let's say you start four ec2 machines you say this will be my kubernetes cluster what does
## [13:30]
cluster mean it means you're clustering a bunch of machines together you start four machines and you
start kubernetes on all four of them before you deploy any backend code any frontend code anything at
all you install and start kubernetes on all four of these machines whenever you're starting
kubernetes you can start it in two modes let me quickly take you through this this is
important before you proceed at all
sorry about that there you go whenever you have whenever you want to deploy using kubernetes you
## [14:00]
first start a bunch of machines and you call these machines a cluster okay i have started my kubernetes
cluster i have four machines four machines are enough to handle all of my load sometimes i might
have a lot of back end load sometimes i might have a lot of front end node but i know four machines
are enough when you start these four machines some of them you start as workers i repeat some of
them you start as workers let's say worker one worker two and worker three and some of them you start
## [14:30]
as masters whenever you're starting kubernetes you have to create this distinction here this is my
master node you could have multiple master nodes you don't need one but one is good enough for a cluster of
this size if you have four machines you probably need three workers and one master what is the goal of the
master the goal of the master is here i am listening to you the developer this is the
developer the developer talks to the master the developer tells the master here please find this
back end image on docker hub and please start two versions of this please start two containers of
## [15:00]
my back end image on docker hub and then the master under the hood there are a bunch of things that
happen here we'll be discussing them very soon there are a bunch of components that the master has
but what is the goal of the master eventually it is to make sure that these two containers deploy
on some workers it can decide here i have three workers to choose from i think this and this are
the least loaded right now so i will start the back end container here and the second back end
container here that is the goal of the master it takes requests from the user the user can tell
now scale this up i need three machines now and then it will start back in here as well then the
user can be like no sorry scale this down i only need one machine now and then the master will be
## [15:30]
like i'm going to delete this i'm going to delete this this will be the only container that stays
alive so what does the master do it takes instructions from the developer and based on these
instructions somehow in the system those containers get deployed and what does the worker do as the
name suggests this is the worker this is where the actual container runs what is happening when you
want to deploy your application in the end there is some node dist slash index.js running right
there is some process that you're trying to run on some machine but now you don't have to ssh into
a machine and start it you just have to tell a master node kr please start this image on and start
## [16:00]
five versions of it the master node will figure out what are the best machines to deploy them
and start all five of them this thing that the master node starts is what's called a pod so what
have we learned what are the two jargons that we have learned a kubernetes cluster as well as a pod
what is a kubernetes cluster a bunch of machines where you have started kubernetes you have taken the
source code of kubernetes you have started it you have when you are starting it you have told you are
the master you will do all the master related things you are the workers you will be the master
will tell you somehow you will pull from the master yeah i need to start the backend process here
then you need to actually run the backend version that's what a cluster is all four of these machines
## [16:30]
are what are called nodes so there are two jargons we have learned a kubernetes cluster which is made
up of four nodes for four pods right now what is a pod it is not exactly a container a single pod can
run multiple containers but it is the smallest unit that you can run here the developer will tell
please run a backend container so you will run that container inside a pod it is a small unit inside
which you can run multiple containers or if you want a single container do we high level understand
## [17:00]
pods cluster and nodes these three jargons let's do a quick poll
oh wow we don't 64 percent so we will take a reader and we will open q a
are pods and containers different yes a single pod can run multiple containers if this is a node
it can have a pod which is running both a front-end container and a backend container so a single
## [17:30]
pod can run multiple containers a pod and a container are different things let me reshare
screen looking at q a if if this is jarring which it is 64 percent is probably the worst i've seen ever
poll if the intro itself is jarring things from here is going to be a little more difficult so let's
go back to the pre-cubernative space if this is an ec2 machine and let's say you want to deploy an
application there what would you do you would first install docker if you want to do it in a containerized
## [18:00]
fashion you would first install docker and then what would you run docker run some image underscore name
this is the command that you would run when you would run this command what would start a container
would start right a container would start if i would run docker ps after this it will show me yeah there
is one container running just how a container is the execution unit in docker when you want to start
something you start a container in the kubernetes world when you want to start something you don't
start a container you start a pod inside which you can start multiple containers now you might be like
my every pod will run a single container then you can say a pod and the container are the same thing
## [18:30]
in kubernetes if you are running just like you run docker run image name over here here you will
see we will run kubernetes start image underscore name this would start a pod now that pod is going
to run a single container so you could totally say okay the pod over here is the same as a container
over here technically this isn't a true statement a pod over here can have multiple containers but if
you want to just a one-on-one comparison then how do you start a docker container you do docker run
image name how do you start a kubernetes container you do kubernetes start image name this will start
## [19:00]
a kubernetes pod which as you can see you know very similar to a container here but not technically
true because a pod can run multiple containers let's look at a little more kubernetes if pod is
there what is the use of container pod is just an abstraction kr i am a pod i am running two
containers the container is the actual thing that starts this is a docker container this is a docker
container the pod is just yeah i own both of these containers i have started both of them but the
container is the thing that's actually executing this is the docker container running this is the
docker container running they are just abstracted in a pod yeah this pod is running both of these things
think of a pod as a small machine inside your node which can run multiple containers maybe that's a
## [19:30]
better way to put it a pod can be thought of as a small machine inside your big node which can run
multiple containers pod is a subset of a node pod is not a subset of a node a pod is something that
runs inside a node pods are inside nodes that is correct in fact if you really want a better
control picture this is a cluster which has a bunch of nodes which run a bunch of pods inside which there
## [20:00]
are multiple containers
Thank you.
## [20:30]
And what is a container running?
## [21:00]
A container is running an image that it pulled from, let's say, Docker Hub.
So there are these layers of things that are happening.
There is a cluster which has multiple nodes.
A node can have multiple pods.
A pod can have multiple containers.
And a container runs a specific image, very similar to how you've been running until now.
## [21:30]
What is a worker?
Worker is an EC2 instance.
Yeah.
There are two types of machines that you can start.
Whenever you start an EC2 machine, you start Kubernetes over there.
You run something like dot slash Kubernetes type worker, something like this.
You tell the machine, you are a Kubernetes node now, and you are a worker.
Or you tell it, you are the master.
A node is just an EC2 machine that's running Kubernetes right now.
Pod versus cluster.
Okay.
So let me write down all the jargon at one place.
I think this is right.
Cluster, node, pod, container, image.
## [22:00]
Do we understand it now based on this image?
Let me repeat this.
Let me make this a little more cleaner.
If you have a very big company, you will have a very big Kubernetes cluster.
You will be like, there is an EC2 machine here.
There is an EC2 machine here.
So on and so forth.
All of these are what?
These are nodes.
But whenever you start a cluster, you have two types of nodes.
You are either a master node.
Let's say I create another one.
This one is a master node.
And everything else is a worker node.
EC2 node.
Master.
A cluster has multiple nodes.
A node, specifically a worker node, one of these three, can start a pod.
## [22:30]
It can start multiple pods as well.
And inside each pod, you can run multiple Docker containers.
We will be doing this very soon.
We will create a cluster.
We will create various nodes, a master node and a bunch of worker nodes.
Once we create both of them, we will deploy an application there, a pod over there to start
a container.
That might make this a little easier to understand.
But let me recap once very quickly.
What all do you need?
What all do you need when you don't use Kubernetes?
When you don't use Kubernetes, you just start an EC2 machine.
You go into this machine, you run docker run, my underscore, backend.
## [23:00]
And this starts a container.
Life is simple.
No fancy constructs.
No cluster.
A simple machine.
A node and a container.
Thank you.
## [23:30]
Thank you.
## [24:00]
...running inside the node.
But Kubernetes is a container orchestrator.
## [24:30]
It will run containers in various machines.
It needs access to a pool of machines, especially if you have a very big company.
So you will first start a bunch of nodes, even before you start a pod.
Just cluster and node.
You start a Kubernetes cluster, which is nothing but a bunch of EC2 machines that are running, for example.
And then whenever you want to deploy something, you tell the master node, hey, I want to deploy this backend image.
I want three copies of this running.
And this master node starts three containers, or three pods more specifically, which are running the backend container that you gave it.
## [25:00]
Do we now understand this specific architecture?
Our cluster and node pods contain an image.
Let me do a quick poll one more time.
Okay, 88%, 85%, good enough.
Not great, but we will be very soon starting these locally.
We will start a bunch of nodes, deploy some pods there.
So just keep these in mind.
Thankfully, this is good enough for today.
We won't be needing more jargon today.
So try to digest just these five statements.
## [25:30]
Let me quickly recap these jargon here as well.
Nodes.
In a Kubernetes cluster, you can create and connect various machines together, all of which are running Kubernetes.
Every machine is known as a node.
There are two types of nodes.
The master node, which is nowadays called as a control pane, and the worker node.
You don't use the master term anywhere because of Black Lives Matter.
This is more popularly known as the control pane rather than the master node.
It used to be called the master node.
Inside the master node, there are a bunch of small things that run.
I will quickly take you through them.
You don't have to worry about them.
If you don't understand them, it's fine.
Even if you understand just this much for now, there is a master node where the developer interacts and tells,
## [26:00]
please start two nodes of mine or two pods of mine.
That is a master node.
And where the pods run is the worker node.
Even if you understand this much, it's great.
But under the hood, how does this happen?
For that, it is good to know.
And you should definitely know this if you want to be a Kubernetes engineer.
If you want to, there are some certification programs that happen in Kubernetes.
If you want to succeed in them, you should definitely know the internal architecture of a master node
and the internal architecture of worker nodes.
Let me take you through them from, really quickly from the top.
If you don't understand, that's fine.
If you do, even better.
That's why I've created them in toggles so you don't get overwhelmed with everything that's inside here.
## [26:30]
But if you open the master node toggle, you will see inside the master node, there are a bunch
of processes that run.
What are these processes?
Number one, the API server.
This is the most important thing to know here.
Everything else, if you ignore for now, it is fine.
You should eventually understand, okay, what is the scheduler?
You don't need to, if I'm being honest, for a long time or at all, if you're just using it to deploy applications.
But if you want to understand the internals of Kubernetes, or if you want to be a core, you know,
Kubernetes engineer in a company like VMware, for example, then you need to understand each one of these.
API server is the most important one.
## [27:00]
This is where you send requests.
The developer tells, right, please start a pod, please start a back-end pod, please start a front-end pod.
The developer is just sending an HTTP request to this API server that is running on the master node.
This API server's job is to, number one, expose an HTTP server that developers can hit.
For example, this HTTP server is hit by multiple things.
It's hit by some of these processes as well.
But you, if you don't worry about the internal talk between these processes, as a developer, you use this API server to tell it,
please start a container.
So what does the API server need to do?
Number one, it needs to check, do you have access to this node?
## [27:30]
Are you trying to access the things that you have access to?
Are you sending in a password along?
Who are you that is trying to create a container, for example?
And if those tests pass, it does authorization checks, basically, to make sure you are the right person to send a request.
And then when it does receive something like, a pod needs to be created, it puts it in something called the ETCD.
This is very similar to Redis.
It's a key value store, a place where you can, it's like a database.
But the thing about this is it's a distributed database compared to Redis.
Redis runs on a single thread.
How have we discussed Redis in the past?
Okay, it runs on a single thread on a single machine.
## [28:00]
You can put data in there.
Okay, you know, put username Hakirath, and then you can fetch data from here, for example, get username.
And this would return you Hakirath.
It's a key value store.
ETCD is very similar, but it's a distributed key value store.
What does distributed mean?
It means, if you have multiple masternodes, they can share data amongst each other.
If one masternode puts something here, another masternode can pull from it.
Why do you need a distributed data store?
Because when you tell the API server, here, start a pod, it will put this data here, a pod needs to be started.
Then someone else, someone else from here, maybe this cube control manager, will understand, a pod needs to be created.
## [28:30]
So it will try to put some more data in there, a pod needs to be started.
So let me schedule this on a specific mode.
This is done by the cube scheduler.
The cube scheduler will keep on infinitely running and checking.
Here, is there a pod that needs to be started on a machine?
Yes, there is.
Let me find a node where I can start this pod and it will store that data here.
Here, this specific pod that the user wanted, let's start it on node number two.
And then eventually the node picks it up.
We will understand that when we reach the node architecture.
But to recap, what are the four things here, API server, the most important thing you need to worry about.
If this is your Kubernetes cluster, which has four machines, worker one, worker two, worker three, and then one master, let's say.
## [29:00]
This master will have an API server where you, the developer, will send a command like, please start backend of my container.
Docker hub.com slash 100x dev slash image underscore backend.
Please create two copies of this.
## [29:30]
Please run both of them on one of these worker nodes.
You will send this request.
API server will check.
Is this fine?
If it is, it will store this desired state.
What is the desired state now?
Okay.
Two of these need to run on some of these workers.
We need two containers to start.
It will store this desired state in etcd, which is a key value pair.
It will store something like this.
Okay.
Pod one has this image, image underscore backend that needs to start.
And then pod two has this image that needs to start.
## [30:00]
Then there is a third process here called the scheduler, which will keep checking etcd.
It will keep hitting the API server to check.
Is there a pod that is not yet assigned a node?
It will run an infinite loop to check.
Is there a pod that's currently pending?
Is there a pod that's currently pending?
And it will find, there are two pods that have not yet been assigned a worker.
So it will assign a worker to them.
Here you go to worker one and you go to worker two.
That is what the scheduler is supposed to do.
These are the three components that are good enough.
## [30:30]
There is one more component, which is what's it called?
Controller Manager.
Again, if you don't understand this the first time, it's fine.
We'll be writing some code very soon.
And you know that might, where all of this will be abstracted.
You won't have to worry about any of them.
But these are good to know.
There is more detail here.
If you want to read through them yourself, what each one of them does.
The Controller Manager, before we dive into this, we need to understand what a controller is.
A controller is basically an infinite loop.
That's right.
That's what a controller is.
The scheduler is also a controller.
It's infinitely checking here.
Is there something, is there a pod I need to assign?
And similarly, Controller Manager runs a bunch of smaller controllers.
## [31:00]
Yeah, don't even worry about this, if I'm being honest.
It'll just be too hard to explain until we understand pods and deployments.
Let me give you a brief of what this does.
Controller, Job, Controller, ReplicaSetController.
It just starts a bunch of, it runs an infinite loop and checks, does the deployment controller
need to do something?
What is the deployment controller?
Don't worry.
We'll get to it eventually.
Does the Job Controller need to do anything?
Does the ReplicaSetController need to do anything?
And if it does, then you know, it basically runs a bunch of controllers.
That's why it's called a Controller Manager.
It manages a bunch of other controllers.
Now, what are these controllers and what do they need to do?
## [31:30]
Don't worry about it.
Once we reach deployment, once we reach ReplicaSets, we'll understand what are these
controllers and what they do.
That's a brief of the master architecture.
That is just, that's actually good enough to know if you understood everything.
I'm sure you did not, and that is fine.
I never understood this, never wanted to even dive into this.
I dived into a bunch of this just for the class.
The API server is the most important thing to know.
The master has the API server.
You talk to the API server.
And then all the other things that you see here is how your pod eventually reaches a worker
node.
You just told the API server if something needs to run.
That thing, going to a worker node 1, worker 2, worker 2, worker 2, worker 3, is done by
all the other things that you see over here.
## [32:00]
The scheduler is what finds a node for it.
ETCD is a database that Kubernetes uses to, you know, store the desired state, currently
how many pods need to run.
And the Controller Manager runs a bunch of things.
This one's just ignored for now.
Controller Manager and Cloud Controller Manager are two things that are good to know, but
like not right now.
Maybe in a few weeks, if need be, we'll dive into this.
Don't even worry about this for now.
Maybe at the end of the class, we can discuss that.
That is the architecture of a master node.
Worker node also has a bunch of these, you know, components that run.
I'm going to quickly take you through them.
The most important one is the container runtime.
When you start a worker node, what is its job eventually?
To run a bunch of containers, right?
Container 1, container 2, container 3.
## [32:30]
This specific container runtime is where those things, those specific containers run.
That is what, that's the most important thing to know on a worker node.
But to be able to put containers here, you use something called a kubelet.
A kubelet is a process that keeps on running on a worker node.
That pretty much checks.
There is a process that runs over here on a worker node, on every worker node called
a kubelet.
That checks, KR, is there something I need to, is there a pod I need to deploy?
This is also a controller.
And finally, we keep checking.
Is there a pod I need to deploy?
Is there a pod I need to deploy?
And if there is, it will deploy it where?
On the container runtime.
## [33:00]
These are all very low level details that you don't understand.
Now, forever, it's fine.
But you know, something that we have to discuss.
Kubelet is a process that hits the API server on the master to check, do I need to run something?
Who schedules a pod over here?
The scheduler does.
The scheduler puts in ETCD, here, this pod will run on this node.
And then the kubelet that's running on this machine checks the API server, here, is there
something I need to run?
Is there a new pod I need to run?
And if there is, it starts the pod over here.
Lastly, there's something called the kubeproxy, which handles how you can eventually send
an HTTP request to this process.
Whatever process is running over here, it is running inside so many abstractions.
## [33:30]
There is a node which has a pod, which has a container.
How do you eventually reach that container?
Is where the kubeproxy comes into the picture.
Again, there's more details here, but let's take a pause, you know, take a breather, and
let's start a little bit of coding.
Let's start some containers.
Let's start some pods.
Let's try to discover them.
And, you know, then maybe come back to this slide to understand these things a little
better.
To recap, what have we discussed?
What is the jargon we have discussed?
Nodes.
All the machines that you see over here, each one of them is a node.
Nodes are of two types.
A master node and a worker node.
Cluster.
A bunch of these worker nodes and master nodes together are what are called a cluster.
## [34:00]
Images.
This is just a Docker image, for example, that you've deployed on Docker Hub.
Containers, very similar to the container that we've been running in the past using Docker
Run.
And lastly, pod.
A pod is the smallest and the simplest unit in Kubernetes that you can create or deploy.
You can deploy a pod, which could be running multiple containers inside.
That is a brief.
Enough architecture.
Let's dive a little bit deeper into how you can start a container, deploy an application
there, and eventually come back to it.
Come back to a bunch of these, you know, lower level details.
Let me do a poll.
If you don't understand, it's fine.
## [34:30]
I'm sure not a lot of people do it right now.
Let's do a quick poll.
How are you doing?
Good, bad.
Good, bad.
71%.
70%.
70% are doing okay.
32% are doing bad.
We can come back to the architecture and internals.
Let's not go there.
Where should we focus?
Starting a bunch of these nodes and starting an application there.
Because there are a few things to understand before you start, you know, a Kubernetes cluster
deploy an application there.
So before we can actually start deploying, you need a Kubernetes cluster.
You need a bunch of machines deployed that are running Kubernetes.
## [35:00]
You can do that on cloud, using Google Cloud, Amazon, Walter, or you can start it locally.
The reason I mentioned Walter here is because they give $200 of credits.
So if you want to have one handy by tomorrow, just get those credits and, you know, try to
deploy a Kubernetes cluster here.
You can also deploy it locally, which means, you know, start a bunch of mini machines locally.
Start a cluster that looks like this.
It has, you know, three workers and one master locally, just to test things out and, you
know, emulate a Kubernetes cluster.
For that, there are two popular tools.
There are many activities.
The third one is why I forgot the name.
Minikube is the most important one.
## [35:30]
Sorry, the most old one, not important one.
The one that I used to use up until recently.
This is named incorrectly.
It's Minikube, M-I-N-I-K-U-B-E.
Or there is KIND.
KIND stands for Kubernetes Inside Docker.
I would go with KIND because it lets you create worker nodes and master nodes.
Minikube only creates a single master node that acts as both the worker and the master.
KIND lets you specify, yeah, I need three worker nodes, one master node.
So step one for everyone here.
If you want to try this out, is to install KIND on your machine.
What does KIND stand for?
Kubernetes Inside Docker.
What does that mean?
It will let you create a cluster like this.
It will let you emulate a cluster like this, which has four machines.
## [36:00]
One of them is a master, three of them are workers, on your own machine by creating four
Docker containers, basically.
Although four Docker containers would act as four, KIND is the easiest way to do it.
Minikube is actually easier, but KIND is the right way to do it because you have
worker nodes as well as master nodes.
Installation steps.
Take, anyways, should take a break.
That's 75, wow, already an hour has gone by.
Let's take a five minute break.
Until then, try to install two things.
Try to install KIND and try to install kubectl, which I think is in the next slide.
Next to next slide.
So there are installation steps for kubectl over here.
## [36:30]
Try to install that as well as try to install KIND over the next five, ten minutes.
Let's take a small break and let me answer some questions from chat.
Going to open chat.
Jarring.
So it's Kubernetes, my friend.
It's the most difficult thing we're doing in the code.
We can go slower slash more beginner friendly.
You know, I'm open to it.
All right, let's see.
Kubernetes does not deploy, instead the containers, don't we need a load balancer?
## [37:00]
Once you have Kubernetes managing pods, machine load.
You do need a load balancer.
If you have a Kubernetes cluster, this is a slightly advanced concept that will come eventually.
If this is your cluster, right, where you have multiple working, worker machines, you do need a load balancer if your application is really big.
But that load balancer, a lot of time, exists outside the container.
You have an AWS load balancer.
This is where the, what were the two types of control managers that I said exist on a worker node.
I'm sorry, on a master node.
If you go back to the architecture, the master node I said, there is a kube control manager.
## [37:30]
There is also a cloud kube control manager.
The thing about Kubernetes is, these guys said, some things can be cloud agnostic.
It doesn't matter.
You make it on EC2 machine, you make it on GCP, it doesn't matter.
But some things are cloud specific.
Like a load balancer, AWS will have its own implementation of a load balancer.
If you go to the AWS dashboard, you can go to load balancers and see one.
Similarly, GCP will have its own.
So it also lets you create things like load balancers outside your cluster.
You can use Kubernetes to provision things like load balancers outside the container, outside the cluster.
And yes, it's a popularly used use case.
## [38:00]
If you have multiple nodes and multiple pods, you might have a load balancer here.
Does container runtime contains pods in which the image is executed?
It contains the container.
What is it called?
A container runtime.
So what does it run?
It runs all the containers that are being executed.
Couldn't install kind.
If you can't, then try Minikube.
If you do install Minikube, then just run Minikube start.
And that should start.
A Kubernetes, not a cluster, it'll just start a single node for you.
But you have a few more minutes to try to install kind.
Understood pod.
But what is the need of a pod?
Why can't you just run containers directly on a machine?
Are containers not isolated enough?
They are isolated enough.
But a lot of times, you might want, yeah, this is my full stack application.
## [38:30]
My full stack application has a frontend and a backend.
And maybe a backend 2 as well.
Which are all connected via an internal Redis.
If you have a system like this, yeah, there is backend 1 and backend 2.
That communicate via not a global Redis.
An internal Redis that you want them to communicate.
Only these two use this Redis.
No other processes use it.
Then a pod would let you run all of these together.
Let them talk to each other.
They can discover each other very quickly.
Everything inside a pod shares the file system.
## [39:00]
Can, you know, talk to each other easily.
Compared to, if you have, you know, two separate pods.
So if there was no concept of a pod, then, you know, you would have had to set up a bunch of things.
That's the second pod.
If you, the whole point of a pod is you can run multiple containers inside it.
If you take that away, that means every pod has a single container.
That means, you know, you cannot run multiple processes on the same pod.
So that's sort of the benefit.
I get that container is a good enough abstraction when you need something on top of it.
The answer is, if you want to run multiple things and let them share the file system, talk to each other, is when, you know, a pod makes sense.
## [39:30]
Of course, and most of the times you don't do this.
Most of the times, a pod is running a single container only.
So that is why, you know, it's not the most used use case of a pod.
You're running multiple containers inside.
But that is what it provides you.
It is not for someone asked, why do you need pod abstraction over containers.
It's not for the fact that it makes it easier for the API server.
It's just for the fact that if you want to run multiple containers, I can talk to each other, share the file system, things like this.
Then, you know, a pod lets you do it.
Versus, then, why can't, why don't you make all the containers share the file system?
## [40:00]
I mean, I guess the question is, why do you need a pod when a container is good enough?
And the answer is, when these containers runs, sometimes container one runs on one machine.
Container two, or like, yeah, I found a good reason.
Like a good explanation for, you know, why do you need a pod?
You have three worker nodes.
And let's say, pod does not exist as a concept.
They are only containers.
Then let's say you want to deploy an application, which has, you know, backend one and backend two.
That need to share the file system, let's say, or that need to talk to each other.
If they were separate, then, you know, Kubernetes might schedule one over here, might schedule the other one over here.
## [40:30]
They cannot share file system.
They can still share a file system by using a network file system, but you get the idea.
They can't share the file system of this machine.
Versus, if pod exists as a concept, then you can be like, yeah, this is a pod that runs two containers.
Then they would never go on different machines.
This pod would either come here, or there might be another replica of it that might come here.
But the point is, they can, whenever these two containers are running, they can talk to each other much easily compared to if pod wasn't a concept.
If pod wasn't a concept, then backend one would run here, and then backend two would run here.
Or could run here.
It could run the same machine as well, but could run different machine as well.
Let's take three more minutes of a question, then we'll go.
## [41:00]
How does Terraform come into the pick?
It does not come into the pick here.
Terraform is something else.
It's infrastructure as code.
It can let you create a Kubernetes cluster in the form of code.
You can write a file that looks like this.
I need a Kubernetes cluster on AWS with two masters and five workers.
And then you can run a command like this, Terraform apply, that would create these nodes for you on AWS.
That is what Terraform does.
You don't need Terraform for Kubernetes, just like you don't need Terraform for creating EC2 machines.
## [41:30]
You can use Terraform to create AWS instances.
You can use Terraform to create Kubernetes clusters, but you don't need it.
You need to.
Okay, someone asked, when you submit a question on lead code, can you explain this a bit in the context of Kubernetes, pods and containers?
You won't learn much about pods and containers if you want to understand the lead code architecture.
But anytime someone comes and sends you a request to, you know, slash submit, you will most probably start a pod over here that will run their code.
Now, this pod will run a single container.
## [42:00]
If there is a C++ process, the user started, then this pod will run some CPP container.
The code will get evaluated.
The code will get returned to the user.
The reason you might want to run this in a pod is because they're very isolated, right?
If this pod dies, if this pod crashes, you're fine.
Your cluster is still fine.
But the benefit remains the same if it is a container.
There is no benefit.
You don't need Kubernetes plus a pod for lead code.
Docker plus a container just works.
There's nothing extra that Kubernetes gives you other than maybe some auto-scaling constructs.
You won't get any extra security if you run it on a pod compared to you run it on a Docker, run it as a Docker container.
## [42:30]
Cool.
804, let's take a breather here before we start.
One more minute.
Let me do a quick poll.
Are we doing good, guys?
You should understand some high-level pods, nodes, cluster by now.
If you understand that much, you should be fine.
Okay, pretty good.
Okay, 85%.
All right.
Hopefully, some of you have installed Kind.
If you haven't, that's fine.
You can just look at the screen and eventually install it.
What does Kind let you do?
It lets you create a Kubernetes cluster locally.
Let's see how can you do that.
Let's write the command.
Kind create cluster dash dash name local.
What is the command that we're running?
You can run it anywhere.
Kind.
Create a Kubernetes cluster and give it a name called local.
## [43:00]
Before you do this, you need to make sure you have Docker running on your machine.
If you don't have Docker, it won't work.
The name itself is, you know.
Kubernetes is inside Docker.
So you need to have Docker running.
Install as well as running.
All right.
It happened quickly for me.
It might not happen as quickly for you.
It might be pulling the images it needs for you.
If this is the first time you're running this command.
So I'll wait for a bit.
But after it is done, you can run this command, for example.
kubectl.
Okay, don't run kubectl yet.
You don't have kubectl.
Just run this command.
Kind create cluster.
Give it a name.
Local.
Wait for it to succeed.
It might take a long time for you if it's downloading the image.
But once it does, run Docker PS.
## [43:30]
And notice, ignore all of these containers that I have.
Let me just kill them.
These are from last week.
They're just still running.
All right.
After you've run, kind create cluster and given it a name, you should see a Docker container
that has started.
What is the name of the Docker container?
It's called local control plane.
What was control plane?
The master node.
It means you were able to start a master node on that machine.
## [44:00]
But, Hakirath, you said Kubernetes cluster contains one master node or multiple master nodes
as well as multiple worker nodes.
Where are the worker nodes?
That's a great point.
As I said, you can actually suffice with just a master node.
The master can act as a worker.
But, you know, that's not ideal.
That is what Minikube gives you.
What are the two tools you use to start a container?
Kind or Minikube.
The whole benefit of Kind is, okay, it lets you start a multi-node cluster.
Let's see how you can do that.
How can you start not just a single, but a multi-node cluster?
You can create a file.
Now, here is where I'm going to introduce YAML.
I hope we know YAML by now.
We have done this many times.
## [44:30]
When we were deploying a CICD pipeline, we saw a .yaml file.
What is a .yaml file?
It has a bunch of key value pairs.
Kind, the value of Kind is Cluster.
API version, the value of API version is this thing right here.
Nodes is an array which has three values.
If you copy this, if this feels a little jari,
here YAML file I cannot understand,
you can go to a YAML to JSON converter.
Put the YAML on the left.
And it will give you the same thing in JSON on the right.
If you understand JSON better,
then you can, you know, convert this into this and understand,
this is just a key value pair.
Kind is Cluster.
API version is this thing.
## [45:00]
And Nodes is an array of three values.
RoleControlPane, RoleWorker, and RoleWorker.
Can you understand where we might be going with this?
I've created a config file that is going to tell Kind,
here please start one master and two worker nodes.
So if I create this file locally,
let me call it clusters.yaml.
And if I paste this configuration over here,
and now if I run,
what's the command?
Kind cluster create,
and give it the configuration file as a flag.
## [45:30]
You'll probably tell me,
I probably need to delete the cluster first.
So let's first do kind delete,
or kind cluster delete.
Kind delete cluster.
That should delete the cluster that we have just created.
And now try to recreate it by running the command,
kind create cluster,
bash dash config.
Give it the path to your yaml file,
and then give it a name.
Let me give it a different name.
I wasn't able to delete my local cluster,
so I just give it a different name called local two for now.
## [46:00]
While this runs,
let me ask,
how many of you are actually trying this out locally as well?
What is the command that I ran?
Kind create cluster,
but this time I gave it a configuration file.
What does the configuration file look like?
It basically tells it,
here you need to start three things.
You need to start a control pane,
you need to start a worker,
and another worker.
You need to start a master node,
and you need to start two worker nodes.
Now if I run docker ps,
you will see,
ignore the old one that was running,
## [46:30]
I now have a new cluster,
which has one master node running,
and two worker nodes running.
It also tells me,
you can go over here,
to hit the Kubernetes API.
If you remember,
what did the master node expose?
The master node exposed,
amongst the many things it had running on the machine,
it had the API server.
And how can I hit this API server now?
How can I start to tell it,
please start a pod?
I can use this URL right here.
The only thing is,
you have to go to HTTPS,
and not HTTP.
But if you go here,
you can see I can start to hit the API.
## [47:00]
Now I don't have any access to it.
I'm not sending it any password along with it,
which is why it tells me,
if you're a bitten user,
I cannot hit this specific slash path.
But if I send it the right credentials,
it will give me back some details,
I can now interact with the Kubernetes API.
To recap,
what have I done?
I first ran the command,
kind create cluster.
That started,
one node cluster for me.
I don't want a one node cluster,
I want a three node cluster.
And hence,
I first created the clusters.yaml file.
I put three sets of nodes that I need there.
I need a control plane,
the master node,
## [47:30]
and I need two worker nodes.
Then I restarted kind,
I started a new cluster called local2.
And here,
I gave the cluster.yaml file as an input.
By the end,
I was able to see three containers that are running.
This is my master node,
these are my worker nodes.
And now,
I can also hit the API on the master node.
It's not returning me anything right now,
because I don't have any access,
I'm not giving it any credentials along.
But at least the API server is running.
There is something running on this master node
that I can interact with.
Let me also delete the other cluster.
There you go.
Deleting cluster local.
## [48:00]
Now,
if I run Docker PS,
you can see I only have three containers running,
master node and two worker nodes.
Question is,
how can I tell this master node to start a pod?
How can I interact with it?
When I started to interact with it,
it told me,
bro,
sorry,
you are forbidden.
Even if I try to send it a request,
like create pod,
hot keyword underscore image,
it'll just keep telling me,
forbidden user,
you don't have access.
So how can,
where are these credentials of mine stored?
I just started a container,
but where are these credentials?
How can I connect to them?
Even if I went to AWS right now,
and you know,
started to create a new Kubernetes cluster,
the way to do the same in AWS,
## [48:30]
is you can go to Elastic Kubernetes Service,
and you can create a new cluster.
When you create this new cluster,
it will give you some sort of a password,
as long as you have this password,
you can connect to the API server.
You can talk to the API server.
Where is that password stored?
And even if I go here on AWS and create it,
where will on my machine,
I store that password,
so that I can connect to it?
And the answer is,
this file called,
dot cube slash config.
If you try to look at the contents of,
root folder slash dot cube slash config,
this is where you store all of your,
Kubernetes config,
which means,
what cluster are you trying to connect to,
## [49:00]
and what is your password to that cluster?
Whenever I go to AWS and create this cluster,
I will put,
this will give me something that I will put here in,
dot cube slash config,
so that now when I try to interact with it,
using a certain command line interface,
using something called,
cube cuttle,
this command line interface will first go here,
find my credentials,
send a request to the API server,
with these credentials.
I will repeat all of this.
Let me go back to the slides.
We have been able to create a cube in this cluster,
but when we were creating it right,
there was some credentials that kind stored for us,
that kind,
this thing that we used to start the container,
## [49:30]
stored for us here.
If I do a cat dot cube slash config,
you will see,
here there was this container that I had in Walter,
that I was trying to connect to.
I had a bunch of clusters that I have created in the past,
and the config for them is over here.
There is another cluster that I'm running locally.
This is kind dash local to,
and here,
you know,
these are the credentials for me to be able to connect to it.
You don't have to understand all of this.
The point is this,
these credentials,
these secrets are enough for me to connect to this cluster.
Whenever I'm sending a request here,
I need to send some extra password authentication details,
## [50:00]
and only then can I hit this server.
Where is this authentication detail stored?
It's stored in dot cube slash config.
If in the future,
I create a Kubernetes cluster on DigitalOcean,
DigitalOcean will give me a config file.
Yeah,
please replace your config file with this config file.
It has all the secrets that you need
to be able to connect to this Kubernetes cluster.
So step one is filling this config file.
Thankfully,
kind already did it for us.
If you can see,
there is the context of this server,
kind-local.
There is already that information here,
kind-local2.
This is the one that we created, right?
What was our container called?
It was called local2.
The credentials of that are already here.
## [50:30]
Question is,
how can I interact with this API server
and send the config along
and send my password along with it?
And the answer is by using
this command line interface called kubectl.
So you need to first install kubectl on your machine.
Where can you find the,
do you really need it?
Harkirat cannot simply go here and send requests.
Yes, you can go to Postman
and, you know,
have this as a base URL.
Figure out the end point that you need to have
slash create slash pod slash pod underscore name.
Figure out what headers you need to send along
based on the config file
and then send a request from here.
You can do that.
Or you can use this command line interface
## [51:00]
called kubectl
that automatically picks your configurations from here
and sends a request to the container.
Why is this cool?
Because now you can simply run commands like this.
Kubernetes or kubectl create pod
and you give it the image
that you want to start, for example.
So what do you want to do?
You want to first install kubectl on your machine.
To quickly recap,
what all have been installed on our machine until now?
We have installed kind
using which we started a cluster locally.
This cluster has two workers.
And one master node.
And now we want to interact with this one master node
for which we need to install kubectl.
Why do we need to install kubectl?
Because it's a command line interface
## [51:30]
that automatically picks up your credentials
from dot kubes slash config
before you send the request over to your
whatever API server
that this master node is on.
The next step is installing kubectl.
I'll give you guys two minutes.
The instructions are here
in the kubectl section.
If you go to...
It looks wrong actually.
kubectl.
There you go.
Let me paste this in chat.
Select your operating system.
Oh no, there's something else actually.
Install kubectl.
## [52:00]
There you go.
This is probably a better place to look at.
Install kubectl on Linux, macOS, Windows, whatever.
If you're on Mac, I think it's as simple as...
Oh, you have to do this.
I thought it would be as simple as brew install kubectl,
but it seems like it isn't.
Yeah, you can use brew install kubectl if you're on a Mac
or, you know, go through the whole thing.
It's fine.
One more minute.
What do you have to have in the end?
You have to have kubectl as a CLI available to you by the end.
Most probably tomorrow we will recap this.
You know, restart by creating a container and connecting to it.
Glass was slower than I was hoping for,
## [52:30]
but this is an advanced concept, so it's fine.
kubectl.
Let me just show you a few commands
and you will eventually see them on your site if I'm installing.
Run kubectl get nodes.
And it's giving me...
Here you have three nodes.
One of them is a master node.
Two of them are worker nodes.
All of them are ready.
And all of them started around 10 minutes ago.
If you want to see what HTTP request is going out to the API server,
you can add dash dash V equal to 8.
Or the verbosity level.
How verbose?
What does verbose mean?
How talkative the response of this thing needs to be?
If you set it to 8,
it will give you a bunch of things along with...
This is the end point that they hit.
## [53:00]
Your API server endpoint,
slash API,
slash V1,
slash nodes.
This endpoint returned them a very big JSON,
which it was able to parse and figure out.
These are the three nodes that exist.
So kubectl isn't something special.
This under the hood is still sending an API request.
Only,
number one,
it is sending your credentials along with it.
Number two,
it is parsing the very big JSON response
and giving you,
you know,
if I remove the verbosity,
giving you very clean outputs.
Here you have three nodes.
You can still hit the local host colon,
whatever that endpoint is,
slash API,
## [53:30]
slash V1,
slash nodes.
Of course,
you won't be able to access it right now.
But if you add the right headers,
which you can totally,
you know,
find the right credentials from here
and send them along,
probably not here,
but in postman,
you can get back a very nice big JSON blob as well
and, you know,
get the current lists of nodes.
But if you use kubectl,
it just makes it a lot easier.
You don't have to know the actual endpoint.
You just run kubectl get nodes.
What is this command returning me?
It is telling me
that I have three nodes currently running.
This is my Kubernetes cluster
and it has one master node
and two worker nodes.
## [54:00]
Now the question is,
how do I start a pod on these worker nodes?
How do I send a request to the master node
or to the API server that says,
create a pod with the specific image underscore name?
That's the next question.
But before we get there,
let me do a quick poll and understand.
Are we good to go guys?
Shall I proceed?
Or do we have any more questions around
kind or kubectl?
This is more of a local issue.
If you have questions,
probably just you're not able to run this locally.
Are we good to go?
Shall we proceed?
Okay,
we'll have to take a pause now.
70%.
So let's take a pause
for eight minutes.
## [54:30]
Today's class,
we'll just,
I'll ask a few questions for eight minutes.
Then I will show how to create a pod.
Basically,
we'll try to reach
slide number
seven,
eight,
nine,
ten.
We'll stop there.
So today we'll just create a pod
and we'll understand
about the manifest file
that lets you create a pod
in a slightly cleaner fashion
and we'll do a quick checkpoint.
That's it.
Today's class,
we'll just do this much.
So if you feel this is a simple,
already know this is going to want to
waste 44 minutes,
feel free to drop off.
By the end of today's class,
our goal is to understand
all of these
and actually run all of these
on our machines.
But before I proceed,
I'm going to have to take a break
and, you know,
look at maybe chat.
So let me
open chat.
## [55:00]
A bunch of recaps
and a bunch of questions
and let them flow.
All right.
Let's just finish the slides.
People can drop off.
Okay, let's just finish the slides.
Okay, that works.
I guess that's better.
Let me just finish the slides
until slide number 10
so you guys can drop off
and, you know,
then I can take questions
and I think that's better.
So where were we?
We were on slide number
cube cuttle.
You can eventually install
cube cuttle on your machine.
Let me finish the slides
until slide number 10
and then I will just open it
for questions
so people who understand
everything can drop off.
This is how you get
all the nodes
and by the same logic.
## [55:30]
Can you guess
how can you get
all the pods
cube cuttle
get pods
and what does it say?
It says no resources
found in the default namespace.
What is a namespace?
We will come to eventually
but currently
there are no pods running.
We have nodes.
We have machines
but we don't have any pods.
What does our current architecture
look like?
It looks like this.
Now I need to tell the API server
start a pod
with this specific image name.
How can I do that?
There are various ways to do it.
The easiest way is
to run this command.
cube cuttle run
the name
that you want to give
to this pod
the image that you want it to run
and the port
## [56:00]
that this image has exposed.
Even before you run cube cuttle
even before you start a pod
let's try to run the same image.
This is the image
that we are trying to run.
It's a very popular
Nginx image
that you use for testing
and also in production sometimes.
It starts Nginx
whenever you
what is Nginx
I have to discuss a little bit with you.
It starts a simple HTTP server.
If you ever run
docker run Nginx
it will start an HTTP server
on port 80 of that container.
If I ever run
docker run Nginx
and this is my machine
it will start a container
on which
the container is
listening on something
on port 80.
So if I run
docker run dash p
3000 colon 80 Nginx
## [56:30]
then my machine
will start to listen
on port 3000
and any request
that comes here
will start to go
to this container.
So let's start
a docker container
locally first.
How do I run it?
docker run dash p
3000 colon 80 Nginx.
If I run just this much
it happened for me
very quickly
might take some time
for you
because I already
had the Nginx image.
If I now go to
localhost colon 3000
you will see
I see this
welcome to Nginx page.
I am not using
Kubernetes at all.
I am just using
docker
to start
a container.
I am not starting a pod
I am starting a container.
The image for that container
is Nginx.
## [57:00]
What does this do?
It starts an Nginx server
on port 80 of the container.
Since I added a port mapping
KR Herkirat's
Mac Machines 3000
should point to the
80 port of the container.
I am able to visit this
on localhost colon 3000.
Notice all the logs
that appear.
Some docker entry point
SSH
a bunch of started
working process
a bunch of logs come.
Let me stop this.
If I stop this
container goes down.
No Kubernetes logic
simple docker logic.
Even if I did not have
Kubernetes running on my machine
even if I did not have
kind on my machine
I can still run this
and I can run
an external image
on my machine
as a docker container.
Now
how can I start this
inside the Kubernetes cluster?
## [57:30]
How can I start
this Nginx container
over here?
The answer is
again you can use
kubectl.
What do you want to create?
You want to create
a pod
kubectl create pod
like let's see
what the set command is.
kubectl
run Nginx
give it a name
sorry
give it an image
let me just
have the docker command here.
This was the docker command.
What is the corresponding
kubectl run
give your pod a name
what image am I running?
I am running the
Nginx image
this thing right here
and what port do I want
## [58:00]
exposed on this container?
It is port
we will come to
what this is later on.
This much is not enough
to expose your pod
over the internet
but you do need this
so that this port
there is something
listening on that port
on that
pod that starts.
If I run this
it says
pod slash Nginx created.
What has happened?
A bunch of things
have happened under the hood
a bunch of things
have happened on the master
a bunch of things
have happened on the worker
the worker had the
kubelet if you remember
the kubelet has pulled
an image
understood
that I need to start a pod
and eventually
a pod has started here.
You as the developer
only have to write this much
but under the hood
you know
you sent an API
request to the API server
## [58:30]
which did a bunch of things
stored something in etcd
then the scheduler
came into the picture
assigned it a node
and then eventually
the thing started on a node.
How do I know
that a pod is running now?
I can run
docker
sorry kubectl
get pod
and it tells me
here there is
a pod with name
Nginx
1 slash 1
which means
it is ready
it is currently
in the running state
hasn't restarted
and has an age
of 44 seconds.
How do I know
this is running correctly?
Can I go to a URL
Hakeerath?
No, you cannot go to a URL.
You cannot go to a URL
and actually reach
this container
that is a whole
different beast
## [59:00]
how can you actually
discover a service?
Then Hakeerath
how do I know
if this is working?
Well what were the logs
that came here?
If I ran docker
run Nginx
I saw a bunch of logs
right?
I can run
docker
logs
Nginx
docker
let's see
sorry what am I doing?
kubectl logs Nginx
and I see the
same set of
logs over here.
What does that tell me?
Okay, somewhere
though this is running
I don't know where it is running
I don't know what worker
it is running on
but somewhere
the logs
that came here
are the same
## [59:30]
as the logs
that come when you start
Nginx
using docker
which means the pod
has started.
I cannot discover it
right now
I cannot go to my
browser and hit a URL
and reach it
but it is running
somewhere.
If I run kubectl
get pods
you can actually run
kubectl describe
pod Nginx
and that will give you
a bunch of details
specifically the detail
that I am looking for
is what worker
is it running on
and it is running on
the second worker
over here.
What command did I run?
kubectl describe
pod Nginx
describe the pod
with the name Nginx
and what is it telling me?
It is running on
worker
local2 worker
## [60:00]
local2 slash worker
which means the
second worker.
What does that mean?
That means
we have been able to
start
start a container
or start a pod
more specifically
over here.
I gave a single
command to the
masternode
that started a pod
can I start
another pod?
Yes.
You can totally run
kubectl
the command that we run
kubectl run Nginx
maybe give it a new name
call it Nginx-2
which runs the same
image on port 80
it says another pod
has been created
maybe try to create
another pod for
postgres
just how you run
## [60:30]
docker commands
to start docker
containers
you are running
kubectl commands
which under the hood
are sending a request
to your API server
running on your
kubernetes master
and starting a bunch
of these
if I do kubectl
get pods
it shows me
three of them
have been created
two of them
are currently running
the third one
is in the
container creating
stage
the container
is yet
it is being created
it is not yet running
most probably this will fail
if I do
kubectl get pods
dash w
it starts to watch
which basically means
you know
I don't have to keep
running it again and again
if I wait for a few minutes
yeah
postgres will most probably
error out
the reason for that
is whenever you are
starting a postgres
## [61:00]
container
you need to give it
an environment variable
so if this isn't enough
you have to send in
a environment variable
which is the
postgres underscore password
and only then does it work
you can also you know
look at the logs
of postgres
kubectl logs
postgres
and it tells you
your database is
uninitialized
super user
you must specify
this postgres password
and only then
it will keep on crashing
now
but notice
even if this is crashing
there is something
called restarts here
it will keep trying
to restart this
you told me
I have to start a pod
I will keep trying
again and again
to start this pod
I will not destroy
## [61:30]
this pod
just because it crashed
that is just one benefit
that kubectl has provided
alright
let's look at the slides
we have been able
to start pods
and deleting pods
is as simple as
kubectl delete pod
and the name of the pod
for example
the name of this pod
is postgres
kubectl delete pod
postgres
and you know
you can delete
the rest of them as well
a great question
to ask at this point
is because you are
starting these pods
some of these pods
are starting at
this machine
some of them
are starting at
this machine
but you know
you never showed me
how can I reach
this specific pod
how can I go to
some local host
## [62:00]
some port
and reach this specific pod
we will get to that
in a while
when we reach services
the jargon that we have
learned until now
is cluster
node
pod
container
image
and that's it
the jargon that we are yet to learn
there is a lot of jargon
things to learn next
but deployment
replica set
and then eventually
we will reach services
ingress
config maps
and maybe a bunch of other
if you get the time
basically a bunch of other things
we are basically just here right now
and when we reach services
is when we will understand
## [62:30]
how can you visit a specific pod
how can you send an HTTP request to it
that is all I had for today
let's see
yeah one more thing
before we go maybe
this is one way to start
an nginx container
you know you write the whole thing
in a single command
you write kubectl run nginx
the image that it needs to pull
from docker hub
and the port
at which it needs to start
or you can create a manifest file
what does a manifest file mean
a yaml file
where you can describe all of this
here I want
a pod named nginx
this is the metadata for it
this is the name for it
and this is the specification for it
it needs to run
multiple containers
containers is what
it is an array
## [63:00]
we are just giving it
one container right now
but I could give it another
container right below it
and the single pod
could then start
multiple containers
you can create a manifest file
like this
if you want to break down
this manifest file
this is actually pretty interesting
eventually as I said
we will be creating
deployments
replica site services
a bunch of other things
there are like thousands
of these things you can create
you can create your own
whatever you want to call them
services as well
and whenever you do
you have to specify
care when was this
specific kind of service
introduced
when was a pod introduced
pod was introduced
in the very first version
of kubernetes
it's one of those
base concepts that kubernetes
had right from the beginning
and hence
the first thing that you see here
## [63:30]
API version
is care this thing
where is it specified in kubernetes
is it in the first version
or eventually
when you know
some different version came
that it was something more complex
is this kind of present over here
so what does API version mean
care whatever you are trying to create
which in this case
I am trying to create a pod
what version of kubernetes
can you find it at
v1 is the answer here
the name that you want to give
to this specific container
or like pod that you are starting
in our case
it's going to be Nginx
and the spec for it
the specification
what all containers
do you want to start
and the answer is you know
we just want to start
one container with this name
this is the image
that you can find on docker hub
and these are the ports
that are currently
open on this pod
if I copy this
and create a manifest file
## [64:00]
where I paste this
now rather than
let me just delete all the pods
rather than doing
qcutle create Nginx
I can simply do
qcutle apply
dash f
and the name of the file
what is the command that I'm running
qcutle apply
dash f
and the name of the file
what does this file contain
it contains this specification
for now
here I want to start
a single pod
with these containers
running inside
just the Nginx container
it says pod created
if I try to create
## [64:30]
the same thing again
it says pod unchanged
if I change this image name
to something else
it will change the thing
on the image
that is being created
slash run
on the final pod as well
if I do qcutle get pods
you see a single pod
is running
that is a brief
of how you can create pods
you can either create them directly
something like this
or you can create a manifest file
where you describe all of this
and then you simply do
qcutle apply
what is the benefit of doing this
the benefit of doing this
as your application goes
you push more images
to docker hub
then you can simply change
## [65:00]
this file in your CICD pipeline
we will do this eventually
when we add Kubernetes
to our CICD pipeline
so when we do that
we will see here
this image tag
is what we keep changing
100x backend
or whatever
facebook backend
add the rate of
a specific docker tag
this image name
keeps on changing
and we just keep on
applying the same manifest
again and again
it says the image name
has been changed
the new image goes
to the new pod
the new pod starts
all that jazz
alright
is there anything else
in pods
no
this is the checkpoint
after this
this is where we are at
right now
we have a single
control plane
we have two workers
one of those workers
is running a pod
which is running
the Nginx container
this container is running
for sure
## [65:30]
there is no way
for us to reach
this container right now
how can we reach
this container
is something we'll get to
eventually
tomorrow
we will recap
at least all of this
actionable path
to start a pod locally
and then we start
with deployments
and go from there
alright
take a pause here
at 8.40
going to open it
for questions
and you know
anything else
alright
heavy class
if nodes are machine
how are you running
machines local
they're running inside
a docker
can you not run
ubuntu on your machine
if you run a docker
and run ubuntu
what happens
the container starts
running ubuntu
right
so
it doesn't have to
## [66:00]
it has to be a machine
but you can run
ubuntu on a different
machine inside docker
docker
as you run
containers which can be
you know
they're operating systems
in themselves
so
not operating systems
they're containers
where you can
for example run
if you do a docker
ps
what are these three running
they're running
this kind test
slash node image
and this image is good
enough to simulate
you know
a kubernetes cluster
for a worker node
and for a master node
and a bunch of work nodes
why are you using kubernetes
after all
we have auto scaling
in aws
yes
there are few reasons
why you want to use kubernetes
number one
it becomes cloud agnostic
the biggest benefit
of using kubernetes
is you can very easily
move from one cloud provider
## [66:30]
to another
to your own data center
because you just have
to create a kubernetes cluster
and you know
you might have initially
one on aws
yeah this is my aws cluster
aws is doing great
this is where I'm applying
all of my changes
you know
kubekutl
apply manifest.yaml
but then aws
increase their prices a lot
so all that you have to do
all that you have to do now
is create another kubernetes cluster
and let's say gcp
and then you can
all you have to do
is run a single command
all of your code
will start to run here
you can also have
a multi-cloud setup
you have some nodes here
some nodes here
this is your kubernetes cluster
if aws is ever down
## [67:00]
digital gcp is up
if gcp is ever down
aws is up
so if you want to eventually
move to your own data center
you can do that as well
you are running
kubernetes on
your own set of machines
so that is the benefit
the biggest benefit of kubernetes
other than that is things like
auto healing
you just have to run
a few commands
and tell
kr five pods need to run
and if one goes down
it automatically figures out
when to start another one
aws auto scaling group
isn't as flexible right
the thing that we've discussed
is you can start three machines
you can start a node app over here
you can start a node app over here
whatever
it did not give you things like
kr
if this machine is getting heavily loaded
so i'll start this container
another place
the thing about kubernetes
## [67:30]
is you have a swarm of compute
you have a lot of compute
what does compute mean
cpu ram at your disposal
in a bunch of small machines
a bunch of worker machines
then you can tell kubernetes
i need to run 10 things
kubernetes will figure out
these 10 servers
are the best place for me
to put these mini containers
it's a container orchestration tool
aws auto scaling group
they are not really
container orchestration tools
there are other
container orchestration tools
like ecs
ecs is sort of the answer
that amazon had to kubernetes
but you know
if you use ecs
you are restricted to amazon only
if you use kubernetes
you can use any provider
you can move from one provider
to another
## [68:00]
or you have multiple providers
yet you know
run a single command
you can have multiple providers
otherwise as well
you can be like
this is my load balancer in aws
which points to a bunch of machines
in digital ocean
and a bunch of machines
in aws
you can do you know
ad hoc
multi-cloud setups
like this as well
but you know
here your load balancer
at the very least is in aws
right
that problem will remain
in kubernetes as well
but
it isn't very easy
for you to run a single command
you kubectl apply
new underscore backend
underscore image
let's say
and it gets deployed
automatically here and here
you'll have to figure out
some you know
## [68:30]
digital ocean deploy
image one
and then run aws deploy
image one so on and so forth
you know
that's why you might want
to use kubernetes
over you know
other container
optimization tools
or non-continuer
optimization tools
simple autoscaling groups
if nodes are okay
so that understood
almost every concept
individually
but I'm not able
to connect the dots
maybe explain this
in some real
example here
okay tomorrow we'll do that
the example
let's say
I've triggered a deployment
on a huge system
how would the step-by-step work
and what are the pros
and cons of every step
yeah if you want to
know the real step-by-step
there is a slide here
after deployment
that covers this
let's see
after we do deployment
## [69:00]
and replica sets
there is this step-by-step
breakdown of what happens
when you create a deployment
but deployment is very similar
to just like
pod as a service
deployment is also
something that you can create
and once you create a deployment
it iteratively creates pods
and you know
once you reach here
there is a step-by-step breakdown
of everything that happens
including you know
the internal architecture
of the kubelet does something
the scheduler does something
or you know
the database may use
or something
but let me think
of a real world example
for tomorrow
why I get this message
when I create the manifest.yaml
also it was not really why
one or more containers
have resource limits
this could starve
the other processes
most of you are not
running on a very small machine
## [69:30]
or something
maybe try just one
or maybe just try a single
node setup
because there are some
kind
there are some
machine requirements
when you are running kind
so most probably
you don't have
those requirements
let's see
require
at least that is the case
for minikube
that would be my case basically
try to create a single
container
let me also google your
really quickly
if you move completely
to
if you want
it will need to have
set up for start
here it's like
## [70:00]
motion doc
link to slides
on projects.handexefs.com
recap the
node cluster process
oh create the node cluster process
okay
number one
create a
cluster.yaml file
that looks like this
you can find this in the slides
if you go to projects.handexefs.com
sort this by newest first
go to the slides
go to slide number
creating a kubernetes cluster
install kind
and then
copy over this config
this config is basically
going to tell kind
you need to start
three containers
a control pane
a worker and a worker
## [70:30]
basically a three node setup
and then you run this command
kind create cluster
give it a link
to your cluster.yaml file
give it a name
can we port forward pod
to my local host
to discover it
you can do that
you won't do that in production
you can do that
you can do port forwarding
just to test this out
and see if
your nginx container is running
but how do you do it in production
you create services
load balancers
and this is
bounty
I have added the official links
let's see
nice
let's go
oh yeah
there you go
yeah it should be fine
alright
setup with ks
## [71:00]
what do you mean ks
can we change the image registry
you can change the image registry
I mean if you want
if you want just another
docker image registry
then that should be
fairly straightforward
you can you know
cat
manifest.yaml
you can change this from
nginx to be you know
the complete url
from your registry
or maybe there's a way
to pass in the registry url
most probably
if you change image
to be the complete registry url
it should work fine
let me see
let me tell it out
manifest.yaml
hub.docker.com
let's see if this works
if it doesn't
there's a way
## [71:30]
to change the registry
to be whatever you want
let's see
apply
kubectl get pods
this is not the right way
but
q uvernetist manifest
registry
ecr
yeah basically
find it here somewhere
image aws
yeah you can get the url
like this
image dot
yeah basically replace
this with your url
and you probably have to
pass in some credentials
as well
if you want to pull it
from you know
a private registry
let's see
yeah if you do
drop off guys
## [72:00]
run for the class
just answering questions
looking at chat
nothing new
like nothing else
not going to teach
anything else
can we change the
image registry
I can answer that
why I get this
message when I
answer that
does kubernetist
help in zero
downtime deployments
yes
specifically the thing
that we'll be learning
tomorrow
deployments
when you create a
deployment
when you create a
deployment
this thing specifically
makes sure
if you're trying to
upgrade from one
version to another
it will first start
a few pods
for the new
## [72:30]
containers
for the new image
only if they are
working with a starter
let's stop the old ones
if you go to the
slides you'll find
something like
exactly what you want
if you want to
ever move over
from one image
tag to another
image tag
it'll first start
if you're using
deployment
if you use pods
then you'll probably
stop the first pod
start the second pod
that'll be a problem
but if you use
deployments
then it'll first
start your pods
for you
only if they are
healthy
will it stop
the old pods
all right
let's do one more
round
there's a motion
## [73:00]
doc as well
who will decide
how many containers
will run inside
one pod
the developer
when I am writing
this manifest file
I am telling it
yeah I just want
one container
if I update
this manifest file
to add you know
name
postgres
image
postgres
enginex
and you know
whatever
ports
container port
5432
## [73:30]
then I am telling it
here when you start
the pod
you have two
containers to start
inside it
this is a manifest
for a pod
and I am telling it
you need to start
two containers
container number one
and container number two
it is a developer's
job to tell it
the number of
containers that
run inside a pod
what is the second
question
does whatever is
running inside one
pod differ by
port
does whatever is
running inside one
pod differ by
port
is your question
can you run
different containers
on different
ports on the
same pod
then the answer
is yes
question something
else please
elaborate a little
bit more
I'll refresh
do containers
within a pod
share the same
IP address
yes
if I have
multiple pods
## [74:00]
running
docker
kubectl get
pods
provide
if I have
multiple containers
running on this
nginx
pod
now you know
both of them
will be referenced
by the same
IP
of course
the ports
are different
so they'll be
referenced by
different ports
but the IP
will be the same
how can we move
from one cloud
provider to another
could you show
an example as well
sure
sure
we can do this
as an assignment
but basically
the reason it's
so cloud agnostic
is that you know
what did I have to do
did I have to
SSH into any machine
no
did I have to
run node index
JS anywhere
no
## [74:30]
I just had to run
kubectl
apply
dash f
and then you know
the name of the
manifest file
I just had to run
this specific command
now if I change
the cluster
that I'm connected
to
I run this command
my application is deployed
that is the benefit
you know
that is why it is
so easily cloud agnostic
okay you know
you just create
every cloud
lets you create
a kubernetes cluster
gcp
lets you create
kubernetes cluster
using something called
gke
aws lets you create
kubernetes cluster
using something called
ekis
visualization
lets you create it
every cloud provider
sort of supports it
so thankfully
you just have to
go to their dashboard
create a kubernetes cluster
put their credentials
here in .kube
slash config
and then simply run
## [75:00]
one command
and that will deploy
everything for you
on their kubernetes cluster
so like
that's why it's so easily
movable
of course you have to
change domain entries
somewhere
DNS entries
rather than that
you know
one click
move from one
this thing to another
cloud to it
how can we move from
okay answer that
how many clusters
can we create and run
as many do you want
is there
is there an environment
we have in a company
such as
oh yeah
so you will have
multiple clusters
that's a good question
if you have a company
then you'll have a staging
cluster
which probably just has
you know
one master node
and then maybe
three worker nodes
## [75:30]
just for testing
and then you might have
a testing cluster
and then finally
your prod cluster
might be very big
might have
you know
five worker nodes
five master nodes
and thousands of
worker nodes
based on you know
how big your company is
and
yeah whenever
someone pushes
something to github
on you know
the staging branch
then you would update
your staging cluster
whenever this
goes into the test branch
then you would update
the test branch
whenever this
gets merged finally
to the production
of the master branch
is when you update
everything in the
production cluster
all right
## [76:00]
time to open
chat
one more time
any more questions
guys
this is actually
important for people
in college
well it depends
are you looking for
an internship
so it depends
if you want to target
cloud companies
then yes
for example
Civo
a few people
third year college
I met this time
I was in Bangalore
going to Civo
Civo primarily
the primary office
is kubernetes
I think
so you know
there are devopsy
companies
if you're targeting
them for interns
or otherwise
good skill to have
most companies
## [76:30]
don't use kubernetes
unfortunately
this is you know
very twisted
very big companies
will use it
startups will avoid
it for good reasons
you should avoid
using kubernetes
besides extra
complexity to your
system
so you don't
really need it
unless you're
thinking of going
to like a devops
company
VMware
Civo
what is other
good company
in this nation
Nutanix
what is that
what's the name
there's another one
in India
bunch of these
cloud companies
that you know
provide kubernetes
clusters to companies
if you're thinking
of going to them
then you know
bare minimum
you need to know
it's going to be
this
if you want to go
to full stack
what is load
balancer
and why do we
## [77:00]
use AWS
load balancer
load balancer
as the name
suggests
you should go
to the auto
scaling
ASG class
auto scaling
groups class
where we discuss
this a little bit
more
but a load balancer
basically
in the end
if you go to
swiggy
there are a million
people who are
hitting the swiggy
servers
a single back end
server isn't
enough for swiggy
swiggy needs a
bunch of back end
servers
but at the same
time in their
browser or like
whatever in their
mobile app
they don't want
to have you know
multiple urls
you go to
backend1.swiggy.com
they just have
api.swiggy.com
the mobile app
simply hits
api.swiggy.com
which usually
is a load balancer
which will
## [77:30]
route the request
to you know
one of these
servers based
on some
round robin
fashion
which server
has the least
load right now
some algorithm
that the
load balancer
of that cloud
provider might have
written
AWS lets you
create load
balancers
GCP lets you
do it as well
this is how
slash why you
would use load
balancers
irrespective of
if you're using
Kubernetes or not
when you're using
Kubernetes
then you have
a cluster
where you have
multiple
worker nodes
or otherwise
Kubernetes
also lets you
do some
cloud specific
thing
as I said
it's very easy
for you to move
from one cloud
to another
but there are
some things
that are cloud
specific
whenever you
start a
Kubernetes
## [78:00]
cluster on
GCP
AWS
doesn't matter
all the nodes
are running
very similar
code
all of the
nodes are running
Kubernetes
some of them
being run
as a worker
some of them
being run
as a master
but the load
balancer
is something
that exists
outside the
cluster
you can use
cloud specific
load balancers
on top of your
Kubernetes
cluster
we'll discuss
this when we
reach ingress
and services
specifically
there's a
service type
called load
balancer
that becomes
cloud specific
if you run
it on
DigitalOcean
you'll get
a DigitalOcean
load balancer
if you run
it on AWS
you'll get
an AWS
load balancer
I thought
## [78:30]
we'd be having
a session
on advanced
Docker
and Docker
swarm
and Kubernetes
levels
Docker swarm
we can
Docker swarm
is actually
a good
foundation
to understand
before
Kubernetes
advanced
Docker
let's see
if there's
something
we've missed
in 0 to 1
let me go
through 0 to 1
pretty sure
we've covered
everything
in 0 to 1
but if not
then we can
yeah
we can
do Docker
swarm
but I don't
think there's
any need
for a Docker
advanced
class
Docker swarm
we probably
should
understand
probably should
have done
that before
Kubernetes
would have
been a good
foundation
for Kubernetes
how Kubernetes
is charging
money to use
these services
it isn't
Kubernetes
is an open
source
it doesn't
charge any
money
it was
meant
## [79:00]
how does
express charge
money
it doesn't
right
the developer
doesn't
make any
money
to create
an HTTP
server
similarly
Kubernetes
is owned
by some
foundation
that doesn't
really care
about money
Google also
how does
Flutter
make money
it doesn't
it's just
how does
React
make money
it doesn't
you know
a software
like other
people can
use
you can
build
business
on top
of it
whoever
is part
of the
core
Kubernetes
team
can
do
consulting
help
people
deploy
Kubernetes
cluster
yada
yada
but you know
there's
no
in the
algorithm
itself
slash
you know
Kubernetes
code
itself
there's
no
or
you can
extract
some
money
out
I'm
preparing
for CK
certified
Kubernetes
analysts
and learning
these
technologies
that's
the name
of the
certification
that you
can do
## [79:30]
if you
want
and learning
and learning
do they
hire
for DevOps
role
do I need
more Kubernetes
commands
in the
Notion doc
I created
let's see
if you are
preparing
for
CK
companies do
hire
at least
interns
CVO
had a lot
of
interns
this time
so that's
one
company
I know
in cloud
that
hires
I'm sure
there are
a bunch
of similar
startups
but you know
I'm not
sure
I mean
I can't
really
haven't
ever
applied
as an
intern
for a
DevOps
company
but I
know
a few
people
who
recently
have
so
yeah
it's
a good
certification
to have
generally
though
the thing
about
Kubernetes
## [80:00]
is not
a lot of
people are
doing it
right now
so there's
less competition
are there
enough
job
opportunities
will this be
enough
to follow
along
you
replicate
clone
video
not
this
not
today
ingress
is
after
we
do
then
yeah
should
be
checked
out
for
that
also
do
I need
tomorrow
class
no
you don't
need
AWS
account
create
a
world
account
yeah
you might
get an
AWS
account
we probably
won't be
reaching it
tomorrow
but yeah
have one
before next
week
basically
how can
we run
## [80:30]
their
applications
in
EC2
using
Docker
what do
mean
their
applications
like
where
is the
production
database
stored
in this
case
won't
the
database
go away
with
machine
crashes
is there
any
lecture
I could
look
at
clear
the
concept
great
question
question
would
you run
database
in
this
cluster
that
either
way
yes
the
database
if it
clashes
your
database
go away
so
you have
high level
of
replication
when it
comes to
creating
a database
whenever
you're
creating
a database
you don't
have a
single
EC2
machine
you're
running
it
you have
a bunch
of
machines
that
are
replicating
data
so
if
you
do
a lot
of
times
across
various
regions
so
if
the
data
center
in
Mumbai
goes
down
your
data
is
replicated
over
here
## [81:00]
thankfully
if
you
use
AWS
to
create
what
you
call
RDS
AWS
RDS
to
create
a database
it
just
gives
you
an
option
how
many
masters
do
you
want
how
many
slaves
do
you
want
so
you
can
increase
the
number
of
machines
that
you
want
for
resiliency
and
specifically
in
kubernetes
you
just
avoid
as
much
as
possible
to
start
a
database
or a post
container
for
multiple
reasons
one
is
yeah
we can
get to
this
later
on
as
well
but
biggest
thing
is
pods
are
ephemeral
which
basically
means
if a pod
starts
there's
a good
chance
it dies
data
will die
with it
so
you
have
to
create
something
called
a
persistent
volume
if you
want
to
really
hold
## [81:30]
like
host
your
own
database
in
kubernetes
you
have
to
use
something
called
persistent
volumes
which
let you
persist
data
even
if
a
container
dies
dies
it's
non
ephemeral
but
avoid
this
totally
you
usually
avoid
this
totally
as
well
you
use
a
service
like
RDS
Cockroach
DB
Neon
whatever
that
handle
a lot
of this
for you
they have
handled
all the
resiliency
in case
one of the
data center
goes down
they have
your data
replicated
in another
place
there's
no
video
that
covers
this
that
we
have
we
should
probably
have
a
video
on
master
slave
architecture
and
how can
you have
multiple
servers
multiple
DB
instances
let's
## [82:00]
put this
in the
stack
of
offline
videos
but
in the
worst
case
if
every
data
center
today
goes
down
you
back up
data
from
time
to
time
what
you
do
is
this
is
your
database
that's
running
on
EC2
even if it's
running on
a single
machine
once
every 20
minutes
you
back
it
up
in
some
local
storage
of
yours
you
have
a
NASS
at
your
house
or
S3
somewhere
every
20
minutes
every
hour
you
can
take
a
whole
snap
of
a
database
and
post
it
somewhere
so that
even
if
this
goes
down
you
can
at least
recover
it
from
some
time
step
all right
difference
between
metadata
name
Nginx
versus
containers
## [82:30]
name
oh
great
question
question
is
difference
between
metadata
name
Nginx
and
container
name
Nginx
this
name
is
the
name
that
you
see
when
you
do
this
name
right
here
versus
the
other
name
is
just
an
identifier
for
the
container
if
this
Nginx
container
is
called
whatever
you
can
call
it
better
name
here
might
be
Nginx
container
and
you
know
here
might
be
Nginx
pod
so
these
are
the
names
of
your
containers
that
are
running
this
top
level
name
is
the
name
of
your
pod
that
is
running
if
## [83:00]
I do
a
cube
cuttle
apply
manifest
I've
messed up
this
manifest
apply
then
running
inside
is
called
whatever
Nginx
container
or
whatever
you've
put
inside
here
this
name
right
here
so
this
is
the
name
of
the
pod
this
is
the
name
of
individual
containers
if you have
20
containers
you would
give each
one of
them
a name
all right
so
images
have
volumes
where is
the
volume
stored
you mean
containers
you mean
pods
## [83:30]
pods
have
volumes
repeat
the
question
basically
yes
whatever
pods
you start
over here
they do
have access
to some
volumes
file
systems
you can
if this
is your
you know
cluster
whatever pods
you start
I'm assuming
you meant pods
have access
to the
file system
over here
but they're
fml
which means
if the pod
dies
all that
data is
gone
if you
do a
docker
run
whatever
I've done
this
docker
run
something
something
and then
if I
try to
go into
this
container
if I
go into
this
container
and then
do
you know
## [84:00]
mkdir
test
go to
the test
repository
create a
directory
over here
and exit
if the
container
dies
file system
dies
with it
whenever I
recreate the
container
the new
container
won't have
the test
folder
that I
created
so there
are
ephemeral
volumes
slash
file systems
that you
have access
to
but they
die
when the
pod dies
that is
exactly
where
persistent
volumes
come into
the picture
can you
mount a
persistent
volume
to a
pod
so that
whenever
the pod
starts
the data
that's
being
stored
here
is
persisted
somewhere
else
even
if
this
pod dies
this data
doesn't
die
with it
if that
was the
question
so we
can have
I'm preparing
## [84:30]
for CK as
well
I can answer
that
answer that
kubectl is
running as
a wrapper
class of
docker
no
docker
when you
run
whatever
docker run
it sends
a command
to the
docker
demon
to a
docker
http
server
you send
a request
there
and when
you run
kubectl
get pods
it sends
a request
to you
for example
this
specific
url
127.0.0.0.1
slash 583
so they're
different
this
cli
docker
command line
interface
is to
talk to
the
docker
demon
that's
running
this
cli
the
## [85:00]
kubectl
command line
interface
is to
talk to
the
kubernetes
api
server
alright
more
questions
it's
like
might
take a
long time
kubernetes
from what
I can
understand
right
now
great
question
suppose
we want
to run
10 pods
how do
we configure
their
names
do we
need 10
yaml
files
for
that
good
question
so you
don't need
10
yaml
files
you can
number
one
the easiest
thing you
can do
is this
you know
in the
same
yeah
let me
open this
individual
studio code
the easiest
## [85:30]
thing that you
can do
is have
you know
multiple
pod
specifications
in the
same
yaml
file
you know
I'm creating
a pod
over here
whose name
is nginx pod
and the other
one whose
name is nginx pod
2
and you can
have multiple
of these
in the same
file
and then
whenever
it says
the first
pod is
unchanged
and created
the second
pod
so you
can
either
have
multiple
you know
definitions
## [86:00]
in the same
file
or what
you can
do is
you can
use a
deployment
the same
thing that
we'll be
doing
tomorrow
you can
create a
deployment
and you
can mention
I need
100 replicas
over there
basically
when you
create a
deployment
you can
give it
something
like this
I want
100 replicas
it will
under the
hood
create 100
pods
and name
them
you know
with some
random name
we'll see
this
tomorrow
how do
people
relate
hardware
is there
any
limitations
like
one pod
can only
run on
one
you can
put
limitations
you can
## [86:30]
say
one pod
will require
at least
0.5
or one
vcp
let's say
or 0.5
gb of ram
things like
these
that becomes
useful
when you
want to
auto scale
if you
want
basically
this will
come in handy
if you're
ever doing
the replate
clone on
youtube
okay
you know
on replate
whenever a user
comes to a
website
you want to
give them
a container
that has
at least
0.5
you know
gb ram
and one
cpu
of 4
so if
your
kubernetes
cluster
if your
kubernetes
cluster
only has
10 machines
let's say
1,2,3
or 3 machines
let's say
and each
one of them
is let's say
32 gb
of ram
## [87:00]
then you can
at max
run you know
32 into
3 into
2
these many
containers
because you
put a minimum
requirement
here every
user of
mine
needs at least
0.5 gb
which means
you know
amongst these
32, 32, 32
I only have
this much
gb of ram
available
I can only run
whatever the sum
of these
3s
into 2
number of
containers
at max
if I have
more users
I will have
to auto
scale
and you know
increase
the number
of machines
that come up
sorry long story
short is yes
you can put
limits like
the minimum
amount of
cpu that this
pod should have
or the max
amount of
cpu that this
pod can take
can't utilize
## [87:30]
how pods relate
as node.js
single thread
can't utilize
all cores
I may have
4 pods
running on
the node.js
process
utilizing the
available cores
without the
cluster module
and will be
taken care of
yes
you can
totally do
that
you can
have
without having
the cluster
module
if your
kubernetes
cluster
has a
you know
10 core
machine
you can
run
10 pods
over here
you can
also run
20 pods
over here
because
not every
node.js
process
will have
the thread
active
all the time
all the time
all the time
the thread
is idle
so you
can run
10 node.js
process
here
and you
can sort
of
yes
do what
the cluster
module
does
without
using
the cluster
module
you can
have
10
containers
## [88:00]
over here
and whenever
a request
comes
you can
use all
the power
of your
machine
without
having
even
when you're
using
a language
like node.js
which is a single thread
we also have
topics of robust
design
how pods
I'm new to
kubernetes
will you show
shifting of
architecture
from one host
to another
without loss
of data
can you check
the deployment
architecture
I would
strongly urge
that you
contribute
somewhere
and what
is the
question
check the
architecture
explanation
so loss
## [88:30]
of data
specifically
will happen
if you are
moving a
database
if you are
number one
if you ever
store your
data in the
kubernetes
cluster
which as I
said
most companies
don't
probably 95%
of the
companies
never use
kubernetes
for their
database
they will
use it
for their
API servers
they might
use it
for their
frontends
they will
never use
it for
your database
so as long
as you
don't have
your database
in kubernetes
it doesn't
matter
your data
is somewhere
else
only
either
in RDS
or you
have your
own
cluster of
machines
where your
database
exists
your API
is the only
thing that's
on kubernetes
even if you
move from
one page
to another
your data
is still
intact
and you
have zero
## [89:00]
data loss
basically
container orchestration
what are
containers
an isolated
environment
that contain
everything
an application
needs to
run
that is
great
they are
portable
efficient
and easy
to use
example
docus
container
that is
correct
container
orchestration
managing the
lifecycle
of containers
especially in
large
environments
it involves
deploying
scaling
and managing
containers
right
why do
we need
container
orchestration
starting up
a single
container
requires a lot
of manual
work
imagine managing
a cluster
of VMs
and containing
multiple
containers
starting
container
actually does
not require
manual work
yes it does
require a lot
of manual
work
correct
if we want
to manage
these clusters
for us
if we want
to manage
these clusters
for us
let's simply
provide a script
that's somewhere
else
and then clear
up
exactly
correct
if we
## [89:30]
want to
move our
cluster
containers
from one
host
to another
we need
to make
sure
the containers
are running
and the data
is not
lost
sort of
you need
to
yeah it's
very hard
to move
things from
one machine
to another
and you
make sure
the total
count of
container
is always
two things
like these
along with
the other
points
what if
we can
monitor
the health
of our
containers
we can
restart
them
automatically
exactly
that's
where
before
Kubernetes
this is
how
you would
deploy
that is
correct
deploying
with
Kubernetes
in
Kubernetes
we
want
to
start
a
pod
a
single
pod
can
contain
a
node
is
simply
an EC2
machine
where
we can
run
our
containers
Kubernetes
are
responsible
## [90:00]
for managing
the pods
and it's
the master
node's
responsibility
to deploy
a bunch
of containers
as per
the requirement
and manage
them
that is
correct
sort of
it's
its
responsibility
to put
some
things
in the
database
and you know
it's
the
responsibility
of a
kubelet
to pull
it
so
master
node
doesn't
do
everything
there's
something
running on
the worker
node
that also
you know
takes
part
in
understanding
that you
need to
start
a
container
so
not
100%
but
pretty
close
master
does
most
of
the
work
worker
nodes
are the
ones
that
run
the
containers
kubelet
cluster
is
a
collection
of
master
and worker
nodes
that is
correct
this is
how you
create a
## [90:30]
cluster
docker
ps
to see
the
files
delete
the
cluster
check
the
number
of
nodes
running
that
is
correct
check
the
cluster
info
that
is
correct
find
the
credentials
over
this
is
how
you
run
nginx
using
kubectl
or
kubelet
cluster
delete
the
pod
create
a
manifest
bro
this
is
easier
to
understand
github
versus
compared
to our
slides
for some reason
this is
much more
smoother
than
the
slides
that
we
write
and
go to
the
next
one
apply
get
pods
delete
## [91:00]
and then
checkpoint
very
cool
you should
do
this
for
all
never
mind
let's
see
oh
very
cool
very
very
cool
every
week
not
every
week
all
right
let's
go back
to
chat
pretty
cool
yeah
most
of
this
thing
is
right
perfectly
summarized
all right
let's
suppose
you want
to answer
that
last
call
for
questions
anything
else
before
we
call
it
for
today
tomorrow
will
also
be
pretty
simple
yeah
very
hard
it
will
be
very
long
kubelet
is
what
I
think
## [91:30]
all
right
I
have
20
bare
metal
servers
with
4
GPU
cards
and
have
150
users
for
AIML
competition
tasks
should I
use
slurm
or
kubernetes
but everyone
gets a fair
share of
resources
now slurm
is something
I've learned
for the
first time
slurm
workload
manager
you have
no idea
what this
is
man
so
would
basically
not
answer
this
because
you
know
what
this
is
resource
management
you can
do
fairly well
with kubernetes
you know
whenever
they're
creating a
pod
put
some
resource
limits
to make
sure
people
are
not
I
don't
know
if
you
can
do
that
for
gpus
probably
can
but
there's
an easy
way
to do
it
for
gpus
maybe
there is
I don't
know
that's
the only
tricky bit
in kubernetes
basically kubernetes gives you
## [92:00]
everything you need
so I don't know
if you need slurm
but if slurm
or whatever that
tool is good
for resource
management
for user
then probably
good way
to go
basically
you can't
answer
this
question
at all
you know
you will
still have
to decide
yourself
but
kubernetes
will give
you all
the
at least
on the cp
level
pretty sure
on the gpu
level
as well
let's see
kubernetes
resource limits
on gpu
you can specify
gpu limits
without specifying
requests
because kubernetes
will use a
pretty much
you can
pretty sure
do it
alright
if you want
to move
completely
we have to
add sign up
we have to
add like
email password
## [92:30]
thingy
and
that means
we have to
add like
some email
provider first
yeah
I'll have to
get like
some smtp
credentials
and then
we can
go from there
or we can
do login
with google
but there's
a problem
with login
with google
a lot
of times
when people
buy
they don't
have this
basically
an email
password
if you need
an email
provider
that we can
send emails
from
so yeah
first need
to forget
that's always
tricky to get
smtp
credentials
you get banned
from time
by time
you know
you shouldn't
depend
completely
on it
so yeah
we should
have
login
with google
login
with github
and then
email
password
login
as well
recently I
came across
a few
companies
that cannot
use cloud
providers
due to
security
reasons
## [93:00]
instead
they have
their own
data center
not necessarily
I mean
just because
you have
your own
cloud
doesn't
mean
necessarily
you're
using
kubernetes
most companies
do
if you
move to
your own
set of
servers
in a
data center
most companies
I don't know
most companies
if I would do it
I would probably
use kubernetes
someone mentioned
something about
Dukan
moving away
from kubernetes
let's see
since Dukan
moved off
cloud
where is it
running its
database
maybe their
server that's
in their
office
or maybe
their database
is still on
cloud
I would assume
their database
is still on
cloud
maybe it's
not
I mean
## [93:30]
maybe they
just hosted
the database
in house
as well
I would assume
though
a lot of
their API
servers
are in
house
but their
database
is still
on cloud
could be
long
in that
case
probably
in a
server
in their
office
is where
they have
a lot
of their
database
maybe
I don't
know
if I would
do that
maybe
they do
though
they do
a lot of
complicated
things
github promotes
and resembles
open source
but ironically
the code
isn't running
github
is open
sourced
what I thought
on this
yeah
it's fine
github
many big
companies
like
open AI
that tells
you
open source
necessarily
doesn't always
win
even though
in such a
controversial
open source
world
the biggest
company is
closed source
what does that
tell you
open source
## [94:00]
isn't a
remote
really
just because
GitLab
is open
doesn't mean
the one
big companies
like
open AI
Netflix
we are using
Datadog
for logging
monitoring
why can't
they sell
phones
because Datadog
becomes expensive
at scale
they probably
have a lot
of discounts
and they don't
want to have
that challenge
in house
why don't
companies
move
to data
centers
currently
internet
something
as a
selenium
automation
engineer
my internship
ends in
July
I was supposed
to get a
PPO
but I was
revoked
due to
budget
issues
should I
## [94:30]
look forward
to
freelancing
for the
next few
months
would it
be
considered
as an
experience
once I
start
applying
try to
go for
longer
term
gigs
that's
the
only
thing
you can
alrighty
guys
we will
call it
here
thank you
everyone
for joining
tomorrow
let's do
a quick recap
some real
world examples
and then
let's dive
into pods
deployments
services
let's see
how far
we can
go
and we'll
follow up
with some
offline
videos
I will
see you
guys
next week
bye bye
neat update is
finalized
6th of
July
bye guys
goodnight
