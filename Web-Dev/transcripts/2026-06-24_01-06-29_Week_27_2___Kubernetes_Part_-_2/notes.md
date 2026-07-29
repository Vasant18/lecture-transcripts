# Week 27.2 | Kubernetes Part - 2

## [00:00]
today's class would be fine. We'll take it slow. We'll first revise all the concepts here. We'll
try to understand them with some examples, and then we will move on to deployments, replica sets,
and services. And we'll, by the end, try to deploy an application on the internet if we get the
time. If not, that is fine. The goal is to take it slow yesterday's class was a little fast,
primarily because this is a new concept I'm assuming for most people. So we'll try to revise
everything, specifically these five things, and then we'll go over here. All the slides are present
on projects.net steps.com. If you sort this by newest first, you will find Kubernetes part one
over here. You can also search for Kubernetes part one. The things that we discussed yesterday,
was slide one to slide 10. What we're covering today is slide 11 onwards. But before we get here,
## [00:30]
I will quickly recap everything from slide one to slide 10. It is 704, so I think we can get right
into it. Let's recap everything we did yesterday. Let's understand about clusters, nodes, images,
containers, and pods. Let's kick things off with the simplest things we already know over here.
We know what images are. See, the whole thing got colored. We know what images...
We know what images are. If you go to hub.docker.com/underscore/mongo, this page
that you reach here shows you a bunch of mongodb images that were pushed. For example,
## [01:00]
there is this version of a mongodb image that was pushed. If you want to pull this to your machine,
you can run this command, docker pull mongo colon, the version that you're trying to pull. If you want
to run it locally, you can run docker run mongo colon something. Images and containers have nothing to
do with Kubernetes. Even Docker has the concept of images and containers. The same thing we're talking
about here. Now, Docker isn't the only container runtime. You can have... There are other runtimes that let you create
containers. Containers is a more generic concept, but primarily us throughout the cohort and most
people out in the world as well use Docker as their container runtime. If you do use Docker as your
## [01:30]
container runtime, you will be pushing your images here. Now you could create images of your own.
If you remember back from the Docker classes, if I was able to, if I was signed in here, I would show you.
Okay, during our Docker classes, we pushed our own images to Docker Hub as well. As you can see,
100x devs slash week 18 class is an image that we had pushed. So, a lot of smart people have created
images on Docker Hub. You can push your own images as well. And usually what happens in companies is,
okay, if this is the GitHub of the company, then any time a commit happens on the master branch,
## [02:00]
a new image is created and that new image is pushed onto Docker Hub. And eventually this image is pulled by
wherever you are running your application. You could be running it in a simple EC2 machine. You could be running it
in an auto-scaling group inside AWS, or you could be running it in a Kubernetes cluster.
So, the first part of what we learned yesterday, which was, any time a commit happens, an image
is what is pushed to Docker Hub. That image is eventually pulled down to an EC2 machine,
auto-scaling group wherever. And that image in execution, whenever on this EC2 machine,
## [02:30]
docker run, harkirath_backend happens. Or what was our image name? 100x devs slash week 18 class.
Whenever on this machine, docker run 100x devs slash week 18
class happens. Then this thing that is finally running is a container. So what are the two things
we wanted to learn? Images and containers. These are things we have learned about in the past as
well. Nothing related to Kubernetes. If I quickly want to show you, if I run docker 3s, it shows me
a bunch of containers that I am already running. These things that are running are containers.
If I run docker run 100x devs slash week 18 class, which is this image right here that I had pushed to
## [03:00]
Docker Hub a few weeks ago. Then I can, as you can see, it says unable to find image. This thing locally,
it starts to pull it from Docker Hub and once it is able to pull it, it will run it here as well.
That image running locally on my machine is what's called a container.
Let's wait for it to run unless it takes a really long time.
It is taking a really long time. Whenever this runs, I will have a container running on my machine.
If I run docker ps, I will see a fourth container running on my machine. That is what are
## [03:30]
images and containers, non Kubernetes concepts. Now you are like, I have in the past deployed my
images to Docker Hub and pulled them to EC2. I've pulled them to an auto scaling group, let's say,
but I have never pulled them to a Kubernetes cluster. So now you want to get fancy. Your backend team has
a requirement, you know, we will deploy on Kubernetes. We will not be deploying on
simple constructs like these. Then what all do you need to learn? What are the very basic
terminologies slash jargon? You need to know if you want to push your images over to a Kubernetes
cluster and start containers over here. The three jargon that you need to know before you proceed
## [04:00]
at all is clusters, nodes, and pods. These are the three things we discussed yesterday. The other
jargon you need to know is services. Deployments and replica sets are something extra. You can have
a fully functioning running application on the internet with just clusters, nodes, pods, and services.
These two things are slightly extra. Let's kick things off by understanding the first
three things that we discussed yesterday. Clusters, containers, sorry, clusters, nodes, and pods.
Whenever you go to a cloud provider, let's say I go to walter.com over here.
## [04:30]
Today, in most cloud providers, you will see Kubernetes as a separate section.
For example, as you can see, there is compute over here. What does compute mean?
It means I want to start a simple EC2 machine or simple whatever machine you might want to call here.
If I click on deploy, it will take me to a page where I can select the specifications of my machine.
What kind of machine do you want? Which data center do you want to start it in? Let's say Mumbai.
What operating system you want over there?
How big of a machine do you want? Do you want a 1v CPU 4GB RAM machine which has this much storage?
## [05:00]
At $30 a month? Or you want a bigger one? You can select your machine. Click on deploy now.
It will start a machine for you. Very similar to how we start EC2 machines.
But when you go to the Kubernetes section, you will notice it says add a cluster. It does not say add a node.
Whenever you are creating a Kubernetes deployment or a Kubernetes machine, let's say this thing that you saw over here, this is a Kubernetes cluster that you start on a cloud provider, which means the very first jargon that we have to learn about.
Cluster basically means a bunch of small machines or big machines doesn't matter, but a bunch of machines that are all part of your Kubernetes cluster.
## [05:30]
If I go to Walter.com again, and if I try to add a new cluster, if I go to the Kubernetes section and click on add cluster, it asks me what version of Kubernetes do you want to run because Kubernetes keeps on getting upgraded as time goes by.
What region do you want to run it in? Let's say Mumbai.
And then it asks how many nodes do you need to start? Do you need one node? Do you need 10 nodes?
What is the size of every node that you need? And hence Kubernetes always runs in clusters.
Kubernetes is never really a single machine. You can still say we have a cluster with a single machine, but usually you want more than one machine running in a cluster.
## [06:00]
This can be called as node one, node two, node three, and node four.
So what are the two jargons we've learned now? A Kubernetes cluster that you create, which has multiple nodes inside this.
What is a node? It's just a machine. It is just a EC2 machine, or in this case, a Walter machine.
In fact, if I click on deploy now right now, it will create a Kubernetes cluster for me. I just did that before the class.
As you can see, it says over here, I have a VKE, which probably stands for Walter Kubernetes Engine cluster, which has two machines running.
## [06:30]
If I go to compute, the two machines that you see over here, this one and this one,
are actually two nodes of my Kubernetes cluster. I never created these two by clicking on the deploy button.
No, I went to Kubernetes and I created a Kubernetes cluster. Under the hood, these two machines got created for me.
Any questions related to nodes and clusters in Q and A before we proceed over to pods?
Can't we start pods in a master node? You can start in the master node. You shouldn't do it because your
master node is doing 10 different things. You don't want to overwhelm it with user related pods.
So usually you should have separate master and worker nodes.
## [07:00]
Alright, no questions. So we will proceed. A bunch of nodes, create a cluster, and when you want to deploy
an application there, I repeat, whenever you want to deploy your node.js application, for example,
you create what's called a pod. So a Kubernetes cluster has a bunch of nodes, and whenever you want to
deploy your application there, you create what are called pods. Think of pods as containers only.
When we had an EC2 machine, how did we deploy an application there? If we were deploying it via
Docker, I would do a Docker run 100x devs/week18 class, right? Something like this. This is how I
## [07:30]
would deploy something on an EC2 machine. Similarly, if I have a Kubernetes cluster, rather than starting
a container, I run something like Kubernetes start 100x devs/week18 class, which starts not a
container, but a pod. What does it start? It starts a pod. Now, what is a pod? It's just a
logical abstraction on top of containers. When you're in Kubernetes, you don't start a container,
you start a pod. Now, inside the pod, there is a container only running. Inside the pod,
you have a container running, but the jargon to use / the thing that you have started is a pod.
## [08:00]
The only special thing about a pod is that you can start multiple containers inside it. So whenever
you're doing a Kubernetes start this thing, you can give it two containers to start. Inside this pod,
I will start 100x devs/week18 class. I will also start, let's say, the Mongo container. That way, a single pod that is
running on my machine has my container as well as the Mongo container. This is what we discussed
yesterday. Okay. How do you start not containers, but pods in a Kubernetes cluster? Now, this is very
## [08:30]
abstract. In the real world, these pods run on one of these four machines. So whenever I run the command,
Kubernetes start 100x devs/week18 class image. This command goes to what's called a master node.
Whenever you create a Kubernetes cluster, it has two types of nodes. One of them is called the master node. The
other kind is called the worker node. You could have multiple master nodes and multiple worker nodes.
But usually, at least initially, you would want to have just one master node and a bunch of other
worker nodes. What is the goal of the master node? Here, whenever Harkirat sends this command, right,
## [09:00]
it reaches the master node over here. And then through a bunch of processes, there are a bunch of
processes running on this master node. There are a bunch of processes running on this worker node.
Eventually, a pod gets created in one of these four worker nodes. If worker node ever crashes,
this pod gets moved to a different worker node over here. If this one clashes, Kubernetes will itself
move it around to a different node. That's the power of Kubernetes. The end developer only has to say,
here, start one pod, or let's say, start three pods of this specific container, this specific image,
and Kubernetes will automatically deploy three containers on three machines. They will keep
## [09:30]
on running. If a node ever goes down, then Kubernetes will move this pod to a different worker node.
Do we have a brief idea about pods, containers, images, nodes, and clusters?
Okay, good enough, great, actually. Seems like most people are here from yesterday,
93% is beautiful. So, this was our checkpoint from yesterday. Now, let's get into slightly more
complicated things. Yeah, pod is great. If you remember, how did we start a pod yesterday?
Let's quickly revert our configuration from yesterday. We had a Kubernetes cluster running locally.
## [10:00]
Again, if you did not attend yesterday's class, you will not understand this, or, you know,
this will be a little hard for you to do because we installed something called kind yesterday.
Kind stands for Kubernetes inside Docker. And here, we started a Kubernetes cluster by running the
following command. Go to the creating a Kubernetes cluster section, or we can do it locally as well.
We created a kind.yaml file. This one's a little more complicated. Wait, let's go to creating a
Kubernetes cluster and let's quickly create one for ourselves. You can create one on Walter if you want,
## [10:30]
on the internet, or you can create one locally. How did we create one locally? We used this library
called kind, which stands for Kubernetes inside Docker. How do you create a cluster over here?
You run this command. Kubernetes create cluster and give it a name. This is the easy way to do it.
This will start a single node. If you want to start multiple nodes, then you create a file like this,
call it whatever clusters.yaml, where we clearly say, okay, I want one master node. That's what control
playing stands for and two worker nodes. This will give me a Kubernetes cluster of three machines. Copy.
Let me create a new file clusters2.yaml. Paste it over here and then run the command. Kind create cluster
## [11:00]
dash dash config clusters2.yaml dash dash name Sunday because today's the Sunday class. If I run this command,
what does it do? It starts a Kubernetes cluster locally for me. It starts a three node Kubernetes cluster.
What are the three nodes? One of them is the master node. Two of them are the worker nodes. We are just doing locally.
What I could have done on the cloud, if I went to Walter and then click on Kubernetes and then created
a new cluster and selected three nodes. I can do this on the internet by going to Walter and you know,
selecting a region and then selecting three numbers of nodes and clicking on deploy. This would create
## [11:30]
three machines for me on the internet. But since we're testing it locally, I'm running this command,
kind create cluster dash config, giving it a yaml file, giving it a name to start the same thing locally.
Now, if I do docker ps, you will see I have six containers running. Let me, because I have two containers,
one that I started before the class and one that I started after the class, sorry, two clusters.
If I do kind plus delete cluster dash dash name local, which I think is my original one.
And then I do docker ps, kind clusters get, kind get clusters. I have two clusters running Sunday
## [12:00]
that I just started and another cluster that I started before the class. Let me get rid of this
local to cluster kind delete cluster dash dash name local. Now I have a single cluster running. Hopefully
you do as well. If you've run the same commands as me. And if I do a docker ps, I see three containers
that are running that are simulating a Kubernetes cluster that are simulating a setup that looks
like this one master node and two worker nodes. How can I check what all nodes are running? If you
remember, the other thing that we learned about yesterday was kubectl or kubectl. Using this,
## [12:30]
you can run a bunch of commands. For example, kubectl get nodes will give me the three nodes that I'm
running or like the three nodes that are running my Kubernetes cluster, a master node and two worker nodes.
This is how you start a Kubernetes cluster locally. You can start it on the internet as well if you go to
Walter. Yesterday's class covers the same. A lot of detail. Now the question is, how do you start a pod over
here? And the answer is you do kubectl. Create, give your pod a name, let's say nginx. Give your pod an
image. Let's say I'm trying to run the nginx image. If you go over to docker hub or hub.docker.com/
## [13:00]
underscore slash nginx, you will see a popularly available image, which starts a small HTTP server
on port 18. We can use this. We can use our own image as well. It doesn't matter. I can totally
replace this with, you know, 100x devs, sorry, dash dash image equal to 100x devs slash week 18
class. Or I can start, you know, this nginx image, or I can start the mongo image. Doesn't matter,
whatever image you want to start. And then lastly, the port that you want open on this specific
pod. This is how you start a pod on the, on a Kubernetes cluster. This is me sending this
## [13:30]
command. A Kubernetes start this specific image. I haven't given it a number three yet. You should
start three pods. I'm just telling it, yeah, please start one pod. This is the command that I'm
running. What would this command do? This command would hit the API server on the master node, which
would eventually through a bunch of processes, deploy the final pod on a worker node. How does this
happen under the hood? It's covered on slide number two, if you want to go through it, but maybe don't
go through it just yet, if this is a little too overwhelming already. Let's try to create a pod.
The command is incorrect because image spelling looks light.
## [14:00]
It's kubectl run and not kubectl create. So the command to run is kubectl run, give it a name,
give it an image to pull and the port that needs to be exposed. If you run this command,
we have started our very first pod on our Kubernetes cluster. Our three worker or like three
node cluster now has a single pod running, which is running this nginx image right here. Do we
understand this much? This specific command started a pod in our Kubernetes cluster. If we
## [14:30]
understand this, then we will proceed to doing the other things, you know, playing with this a little
bit. Okay, do you understand this? Great. Okay, easy enough. Cool. How can we confirm that we have
a pod running? You can run kubectl get pods and it will give you, here you have one nginx pod running.
Now, the problem is, if you have one pod running and it crashes for whatever reason, let's say there was
some cache that caused it to go down. How can you restart it? What if I want to start three nginx pods and not one?
What if I want my application to be highly resilient and I want the other worker node one goes down,
then there's another worker node two that is taking care while this specific node is being repaired.
## [15:00]
Or let's say I ever deploy a new version of my application. I ever do Kubernetes start the same
image, but with a new latest tag, let's say. How can I first start new set of containers?
Here, first I'll start this new container. If it is running, will I stop the older version of my
application? If you've heard of red green deployments, blue red deployments, basically starting your first set of
containers with your new code. And if it is working, only then stopping your old containers and then,
you know, creating more copies of it. What if you want to do this? What if you want something else to
## [15:30]
manage pods? I repeat, what if you want here? I want three pods of the nginx image to be created,
but I don't want to manage them. If they ever go down, please bring them back up. If they ever get
deleted, please bring them back up. If I ever tell you, here is a new version, nginx two that you have to
deploy. Then please first deploy nginx two. Make sure it is working and only then get rid of nginx one.
So this is where a deployment comes into the picture. So what is the new thing that we're
learning today? After all the jargon we learned yesterday, the very first thing we're learning
about is deployments. Let's go to slide number 11. A deployment in Kubernetes is a higher level
## [16:00]
abstraction. You will see this word a lot. A pod is a higher level abstraction that lets you create
containers. And similarly, a deployment is a higher level abstraction that manages a set of pods and
provides a declarative updates to them. It offers features like scaling, rolling updates,
rollback capabilities. We'll understand all three of these very soon, but to quickly understand what
it gives you, number one, scaling. You just have to create a deployment and tell it,
kr increase the number of servers to 10. It will automatically create 10 pods. How would I create
10 pods right now? I would have to run this command 10 times. krqcatl run, okay, run another pod nginx two,
## [16:30]
and then run another pod nginx three, then run another pod nginx four. I would have to run four
commands. I would have to figure out what name should I give them. I cannot repeat names. So you know,
it is a tedious process for me to start multiple pods. I now have four pods that are running,
but it was very hard for me to run these commands four times. What if I could create a single thing?
Yeah, Kubernetes create deployment dash dash image equal to nginx and dash dash replicas equal to four.
What if I could write something like this and it would automatically create four pods for me.
## [17:00]
Right now, if I delete one of these pods, let's say for whatever reason, one of these pods get deleted,
Kubernetes delete pod. It does not restart. However, if I create a deployment and give it here,
you need to have four replicas. If a pod gets deleted, the deployment will recreate a fresh
replica. That is why a deployment is very powerful and something you always use whenever you're
deploying an application. The name itself says deployment. It takes care of starting pods.
It takes care of rolling them back in case there is an issue in an update. It takes care of
## [17:30]
updating pods. It takes care of, if they go down, bringing them back up. What did it say here?
It offers features like scaling. I can simply say replicas equal to four, replicas equal to 10,
and it will start six more containers for me. When I say replicas equal to three, it will stop seven
containers for me. Rolling updates. Whenever I tell it, KR, sorry, the image that you need to run is
not nginx, but nginx 2. It will first start nginx 2 containers. If they're working correctly,
then it will stop the old pods that are running nginx. That is what rolling update means. And rollback
capabilities. If this was the first command that I ran, let's say,
## [18:00]
KR start a deployment on nginx with four replicas. If I ran this command, let's say it started four pods for me.
Somehow I did that. Then I said, KR no, sorry, start the same deployment, but with a different
image nginx 2. And let's say nginx 2 doesn't exist. Then our pods will begin to fail. Our deployment
lets us roll back to our existing deployment in a single command. So those are the benefits of a
deployment. Let's see it in action to understand it a little bit better. Let's see how you create a
deployment and how that deployment under the hood creates various pods. If you want to get into the
depths of this, your master node, your control plane has this thing called the deployment controller,
## [18:30]
which is handled by the cube controller manager, which is something we discussed in slide number two,
that, you know, takes care of constantly checking. Is there a new deployment? And do I need to create
new pods or more specifically new replica sets, but we'll get there very soon. We'll get there when we get there.
There's a difference between a pod and a deployment. This will always confuse you. This is a popular interview
question as well. What is a pod and how is it different from a deployment? A pod is the smallest unit in the
Kubernetes object. It is something that you start that is running your containers inside it. A deployment
manages pods. A deployment lets you create various pods and delete various pods.
## [19:00]
Harkirath, why can I not create and delete pods myself? Why can I not do this? Why can't I keep
creating more and more pods? It's just tedious for you to keep creating them. You can simply create
a deployment. Tell it here, please start four pods. It will start four pods for you. Let's see this
in action. A bunch of things here, but you know, let's go through them later on. We need to understand
the replica set before we understand deployments, but let's first create a deployment and then we can get
to replica sets later on. Let's go directly to slide number 15. There is another concept we need to learn called
replica sets, but we will get there after we finish the deployments. A deployment
## [19:30]
technically creates a replica set. A replica set is what manages your pods, but let's ignore this for now.
Let's purely focus on deployments. This is the manifest for creating a deployment. You can run a single command as well.
I'm sure it's here somewhere. If not, you can run a single command as well that will start a deployment, but usually it's a good idea to create a manifest file.
Very similar to the manifest we created for the pod. Let's see what this manifest file says.
Let me create a new file here called deployment class.yaml inside which I will paste
## [20:00]
the blueprint of my deployment. What does it say?
Kr from apps/v1 api version. Deployments were released a little later on in apps/v1 version. This
version basically lets you separate. Kr pods are part of the kubernetes v1 api and deployments are
part of the apps/v1 api. In the future, there might be apps/v2 api, v3 api based on what kind of thing that
you're trying to deploy. What are we deploying right now? A deployment. Where does the deployment belong?
In the apps/v1 api. Kind is deployment. Let's compare this to our pod manifest. If you remember,
yesterday we went through the pod manifest as well. Kr. This is what the manifest file for a pod looks like.
## [20:30]
API version is v1. For us, API version for a deployment is apps/v1. Kind was pod. The kind
here is deployment. The name that we gave to this pod was nginx. The name that we're giving to this
specific deployment is nginx deployment. The spec here contained the details of your container. The
specification was what all containers do you want to start. The specification here, of course, is a little
different. What all do you need when you're starting a deployment? You need here how many pods should I
start? How many replicas do I need for a specific pod? This part is important and directly related to
## [21:00]
this part right here. I repeat the selector match labels app nginx is directly related to template
metadata labels app nginx. Whenever you are creating a deployment, you are saying start three pods.
You need to tell it the pods that you're creating. Make sure they have some label attached to them.
For example, app equal to nginx. This could be anything. The label could be anything. Team equal to
## [21:30]
backend. This specific thing is probably not the best label. App equal to backend.100x.com
This is the specific thing.
You can see that the code is not the best label. You can see that the code is not the best label.
You can see that the code is not the best label. You can see that the code is not the best label.
You can see that the code is not the best label. You can see that the code is not the best label.
You can see that the code is not the best label. You can see that the code is not the best label.
You can see that the code is not the best label. You can see that the code is not the best label.
## [22:00]
You can see that the code is not the best label. You can see that the code is not the best label.
You can see that the code is not the best label. You can see that the code is not the best label.
You can see that the code is not the best label. You can see that the code is not the best label.
You can see that the code is not the best label. You can see that the code is not the best label.
## [22:30]
You can see that the code is not the best label. You can see that the code is not the best label.
You can see that the code is not the best label. You can see that the code is not the best label.
You can see that the code is not the best label. You can see that the code is not the best label.
The label that you see over here, the match labels that you see over here, is how the deployment knows.
That my pods belong to me. Whenever this guy starts three pods eventually,
it needs to know that these three pods belong to my deployment.
## [23:00]
If one of them crashes, it needs to restart a pod with a similar label attached.
This label that you see over here. Ignore this selector for now. You are creating three replicas.
And this is the template for each and every replica. Every replica that is starting, every pod that is starting, needs to have
one Nginx container. And every pod that is starting, has app set to Nginx as a label.
Every pod that is starting, this spec that you see over here is the same as this spec that we saw in the pod.
Exactly the same. We are telling the deployment, here you need to start this specific type of pod.
## [23:30]
But one extra thing we are telling it is, these pods will have a label called app set to Nginx.
And why are we doing this? Because we are also telling the deployment, whenever you find the containers, whenever you want to know, are three containers up or not, you will find three containers that have this specific label attached to them.
So this is us telling it, when you will start the pod, attach these labels to it. This is us telling the deployment, when you are trying to find the pods, the three pods that belong to you,
this is the labels that you should be looking at. If I manually start a fourth container and give it this label, you are also App Nginx, the deployment will delete it.
## [24:00]
The deployment will be like, I only need three. This is my selector. This is how I know, some pod that is running belongs to me. This is how I know.
I need to make sure, instead of only three pods exist. So even if I manually create a pod with these labels, App:nginx, the deployment will either stop this or it will stop a different one.
It will make sure that only three pods exist. That is where this part and this part comes into the picture.
Everything else is fairly simple. You are starting a deployment. You are giving it a name. You are starting three replicas of it or three copies of it.
## [24:30]
And this is the spec of your pod. This is how your pod should eventually look like. These are the containers that should be running.
This part is number one, telling what labels to attach to the pods. And this one is telling what, how to find the pods that you are supposed to manage.
If the number of pods that have App:nginx go down to two, it is the responsibility, not of the deployment, it's actually the responsibility of the replica site.
But for now, let's assume it is the responsibility of the deployment to bring them back up. Do we understand a little bit this file, this deployment file? Do we understand?
We will apply this very soon and see how three containers start or three pods start.
## [25:00]
What do we understand in the deployment? Sort of. We don't. 70%. That is fine. We will take a breather.
Let me maybe start it really quickly. And then I will ask again. Okay. I wrote this really, really long file.
Let me keep this open over here on the left. This is the deployment that I'm trying to create.
Let me also clean up my pods. Kubernetes get pods, delete pod nginx, delete pod nginx-1.
## [25:30]
Let me get rid of all of the pods that I'm running.
I have no pods running now. Now, let me apply this deployment. Notice, I'm not applying a pod manifest. I'm not
applying this pod manifest. I'm just applying a deployment manifest. I'm creating a deployment.
How do you apply a specific? YAML file, qpetl, apply -f and the name of the file, which in my case was,
I haven't saved this. Deployment -glass.yml. I run this single command, kr start a deployment. I do not
## [26:00]
say start pods. I say start a deployment. And it says deployment has been created. What did I start?
I started a deployment. Did I start a pod? No, I did not. If I go to kubectl, get deployment.
It tells me, you have one deployment running. Three on three. What does this three on three mean?
Let me try to get all the pods. And notice, there are three pods running automatically, even though
I only created a deployment. The deployment clearly knows, yeah, I need to create pods like these.
And it created three pods for me. The deployment, again, technically did not create three pods.
## [26:30]
Deployment created a replica set. Replica set created three pods, but we'll be getting to
replica set very soon. If I delete one of these pods, I deleted the third pod. If I try to get pods again,
again, I have three pods. The deployment is making sure. Three should always be there. Even if you
delete a pod, the deployment will make sure it restarts it. So what is the deployment again?
You create a deployment. Deployment under the hood creates a bunch of pods. And even if you delete a pod,
the deployment will bring it back up. It knows, yeah, I need to keep three replicas up all the time.
## [27:00]
If you describe this specific.
## [27:30]
So what's going on in the middle of these pods is going to be in the middle of these pods,
it's going to be, in the middle of these pods. So what's going on in the middle of these pods?
It's going to be in the middle of these pods. It's going to be in the middle of these pods.
It's going to be in the middle of these pods. So what's going on in the middle of these pods?
It's going to be in the middle of these pods. It's going to be in the middle of these pods.
It's going to be in the middle of these pods. It's going to be in the middle of these pods.
It's going to be in the middle of these pods. It's going to be in the middle of these pods.
It's going to be in the middle of these pods.
It's going to be in the middle of these pods.
It's going to be in the middle of these pods.
It's going to be in the middle of these pods.
It's going to be in the middle of these pods.
It's going to be in the middle of these pods.
## [28:00]
It's going to be in the middle of these pods.
It's going to be in the middle of these pods.
It's going to be in the middle of these pods.
Pod, you will see it has labels attached to it, which is app equal to nginx.
## [28:30]
This is how the deployment knows these three pods belong to me.
And that is exactly why if you delete one of them, it brings it back up.
Do we understand deployment a little bit now?
How creating a file like this ends up creating not just a deployment,
but also three pods under the hood.
Okay, we understand it now. Great.
So one technical thing that is incorrect here that we should fix ourselves on is
deployment doesn't actually create three pods.
A deployment creates a replica set.
## [29:00]
And a replica set is what creates three pods.
I hit this thing in the middle from you.
Akirat, if a deployment creates a replica set and a replica set creates three pods,
why do you need a deployment?
Why can't I simply create a replica set?
Great question.
We will get to that very soon.
But first, do we have a deployment running right now?
Yes, Akirat, we do.
Do we have a replica set running right now?
CubeCuttle, get replica set.
Yes, we do.
One replica set was automatically created.
What is a replica set?
We will come to very soon.
But a deployment creates a replica set.
This replica set, as you can see, desired three, current three.
## [29:30]
This is the thing that makes sure your number of pods are finally three.
Deployment creates a replica set.
Replica set creates pods.
Good question to ask is why can't I simply create a replica set?
It will create three pods for me.
Why do I need this deployment?
We will come to that very soon.
First, let's only create a replica set and see if it does create three pods.
Let's delete the deployment.
Another amazing thing you will see here is if I delete the deployment,
the deployment will delete the replica set it created.
When the replica set is deleted, it will delete all the pods that are created.
So it makes your life much easier if you use these higher level constructs.
## [30:00]
You don't have to create 10 pods.
You don't have to delete 10 pods.
You simply delete the deployment and then everything will get deleted.
If I now try to get pods, it says no pods exist.
So in a single command, you can start three pods.
In a single command, you can get rid of three pods.
Let's understand replica sets really quickly.
And then we'll understand the difference between deployments and replica sets.
And then, you know, that's a good checkpoint for us to take a breather at.
Creating a replica set.
Now, as I said, until now, we had created a deployment,
which created a replica set, which created three pods.
What is a replica set?
As the name suggests.
## [30:30]
A replica set in Kubernetes, it is again a controller.
It again exists over here in the kube control manager.
That ensures a specific number of pod replicas are running at any given time.
This is exactly what we wanted.
If we want, please make sure three replicas are running at all times.
We use a deployment for it, but it seems like replica set gives us the same thing.
It is used to maintain a stable set of replica pods running in the cluster,
even if some pods are deleted of it.
You get the idea.
Even if a pod is deleted, it will restart it.
How do you create a replica set?
Let's look at the configuration.
It will look very similar to the configuration we created for the deployment.
## [31:00]
Let me create a replica set class.yaml file and paste this over here.
What does it say?
Here, I'm trying to create a replica set.
This is the name of the replica set.
I need three replicas created finally.
This is my selector.
This is my template.
This is how you identify the pods.
Exactly the same as a deployment.
Nothing new here.
So I'm assuming this is fairly straightforward to understand.
Exactly the same.
Only we change the kind to be replica set from being a deployment.
Let me apply this.
cube cuttle apply
replica set class.yaml with a dash F.
## [31:30]
It says replica set has been created.
If I do a cube cuttle, get RS.
It gives me the likelihood you have created.
And nginx replica set, this name comes from here.
And if I do a cube cut, it'll get pods.
Again, three pods have been started.
If I delete one of them.
Again, it gets restarted.
Even if I delete a pod, it gets restarted because
the replica set makes sure the number of pods at any time is equal to three.
Do we understand replica set?
Seems like exactly the same thing as a deployment.
No real difference here.
There is a difference.
We'll be coming to that difference very soon.
But our replica set is straightforward.
## [32:00]
I'm assuming if deployment is straightforward,
then replica set is straightforward.
Exactly the same thing.
Great.
Now the question is, why do you even need a deployment?
What extra does a deployment provide you?
If all that deployment does is creates a replica set,
then why can't we just use a replica set?
Let's do an experiment.
Let's update the image to be nginx2 in a deployment.
So number one, let me get rid of the
replica set that I had created.
Which will in turn get rid of all the pods that are running.
## [32:30]
I have a clean slate now.
I have no pods running.
I have no replica sets running.
I have no deployments running.
Let me apply the first deployment again.
kubectl apply -f deployment -class.yaml.
It created a deployment.
kubectl get deployment.
I have one deployment running.
kubectl get rs.
I have one replica set.
kubectl get pods.
I have three pods running.
Life is good.
Now I want to upgrade my application.
kubectl get pods running.
## [33:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [33:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [34:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [34:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [35:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [35:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [36:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [36:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [37:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [37:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [38:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [38:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [39:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [39:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [40:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [40:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [41:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [41:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [42:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [42:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [43:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [43:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [44:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [44:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [45:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [45:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [46:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [46:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [47:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [47:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [48:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [48:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [49:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [49:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [50:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [50:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [51:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [51:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [52:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [52:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [53:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [53:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [54:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [54:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [55:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [55:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [56:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [56:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [57:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [57:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [58:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [58:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [59:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [59:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [60:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [60:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [61:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [61:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [62:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [62:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [63:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [63:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [64:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [64:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [65:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [65:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [66:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [66:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [67:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [67:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [68:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [68:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [69:00]
kubectl get pods running running.
kubectl get pods running running.
kubectl get pods running running.
kubectl get pods running running.
kubectl get pods running running.
kubectl get pods running running.
kubectl get pods running running.
kubectl get pods running running.
kubectl get pods running running.
kubectl get pods running running.
kubectl get pods running running.
kubectl get pods running running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [69:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [70:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [70:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [71:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [71:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running running.
kubectl get pods running running.
kubectl get pods running running.
kubectl get pods running running.
## [72:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [72:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [73:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [73:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [74:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [74:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [75:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [75:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [76:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [76:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [77:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [77:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [78:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [78:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [79:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods.
kubectl get pods.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [79:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [80:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [80:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [81:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [81:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [82:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [82:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [83:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [83:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [84:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [84:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [85:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [85:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [86:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [86:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [87:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [87:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [88:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [88:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [89:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [89:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [90:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [90:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [91:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [91:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [92:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [92:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [93:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [93:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [94:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [94:30]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [95:00]
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
kubectl get pods running.
## [95:30]
kubectl get pods running.
Thank you.
