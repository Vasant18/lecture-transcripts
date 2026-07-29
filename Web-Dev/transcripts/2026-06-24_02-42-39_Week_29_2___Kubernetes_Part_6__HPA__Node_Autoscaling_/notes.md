# Week 29.2 | Kubernetes Part 6 (HPA, Node Autoscaling)

## [00:00]
forward. We'll go through horizontal pod auto scalers. How can you scale the number of pods
that you have, increase the number of pods, decrease the number of pods? Automatically,
that's what auto stands for over here. Then we'll go through node auto scaling. If you have a
website like this, sorry, a Kubernetes cluster, which has, let's say, two nodes, how can you
increase the number of nodes if your load increases? How can you decrease the number of
nodes if your load decreases? Until now, if when we have created Kubernetes clusters, we have given
it number of nodes. Yeah, I want two nodes in my Kubernetes cluster. If you ever feel there is an
event, you might increase this number of nodes to be, let's say, eight nodes and apply this. Then
## [00:30]
your Kubernetes cluster becomes bigger. But what if you could auto scale this? What if you can give a
min and a max and somehow some cluster auto scaler automatically picks the right number of nodes at
some point. If the load is high, this goes up. If the load is low, this goes down. That's what we'll
discuss today. Lastly, we'll understand about resource management, which means whenever you're
starting a pod, how can you ensure that single pod, I repeat, whenever you're starting a pod,
how can you ensure that single pod is not taking up all the resources of your node? If this is the
node where you're running this specific pod, how can you restrict that this specific pod is only
allowed, let's say, two vCPUs and 200 MB of RAM or maybe 500 MB of RAM. So that even if the process
## [01:00]
inside this pod, even if there's a container that's trying to run multiple processes that are trying
to get more than one vCPUs, they cannot. Even if this pod is trying to create a very big in-memory
array, let's say, it cannot be more than 500 MB. It will almost be like this pod is running on a
machine which only has two vCPUs and only has 500 MB. That's what we'll be discussing today.
Three fairly simple things. Shouldn't take more than an hour, hour and a half maybe. And then we'll
open it up for questions. The last slide also has the lab that we're supposed to do. I'll discuss
this a little bit as well. Try to target this yourself. It's a mildly hard lab. At least some
## [01:30]
parts of it, some parts of it are easy. So, you know, try to build this yourself after the class
happens. I will also read an offline video that solves the specific lab. Let's get into it.
Let's understand horizontal pod autoscaler. This should not be accelerator. Autoscaler.
You can read more about it here in the official docs.
In Kubernetes, a horizontal pod autoscaler automatically updates the workload resources,
such as deployments, with the aim of automatically scaling the workload to match demand. What is it
saying? Here, if there is a lot of demand, it will increase the number of pods, the number of replicas
in a deployment. Your replica number that we have hardcoded until now. How have we created pods until
## [02:00]
now? Okay, if this is my Kubernetes cluster, I would create a deployment where I would say
the replicas are five and this would start five pods in my Kubernetes cluster. I had to
hard code this number five. If I know there is going to be a lot of traffic on my website,
I'm going to change this replicas number to be 10 and then 10 pods would start. And then if I know
the traffic is going to go down again, I will then again make this number back to five. This is
highly manual. What if you are sleeping when there's a sudden traffic? You need to make sure your system
autoscales. You need to make sure you have more pods added to your system in case there is a lot of load
## [02:30]
on your systems. How would adding more pods help? Well, what is the process that we're starting?
It's a Node.js process. Can a Node.js process take more than one CPU? No, it cannot. And hence,
even if your node has, let's say, 10 CPUs, a single pod can only take one CPU over here. So if you
scale them up, if you have one, two, three, four, five, eight replicas, then you have eight, the
power of eight vCPUs in your Kubernetes cluster being used. Okay, then why not start 10 only? If you
know there are 10 CPUs, then just start 10 replicas because you know your Node.js process is single
threaded. Your Node.js process, a single pod, doesn't matter how much resources you have on the
machine, a single pod can only take a single CPU. Then why don't you start 10 processes? Because what if I have
## [03:00]
else on my Kubernetes cluster? What if I also have a Postgres table running? What if I have
another process? Then these 10 Node.js processes are over-provisioned. I want to make sure this
number is apt. Okay, if the number of requests that are coming are, let's say, 500 requests per
second, then I only need five replicas. That is what I want my Node.js pod number to be.
How can you decide is requests per second a better metric, a good metric? Usually the good metrics
is how much CPU are we using, how much memory are we using. If I know that amongst the five Node.js pods
## [03:30]
that I have running, the average CPU utilization amongst all of these pods, let's say, is 50%
or like each one of them is taking half a core over here. We know for a fact, a single Node.js
process can only take a core. Node.js is single threaded. If I go over here and create a simple
index.js file, which looks something like this, I already have one, which just runs an infinite
loop. This cannot take all of the resources of my machine. Node.js is single threaded. I have
16 cores on my machine. If you look at it, how many cores do I have? 10 cores on my machine.
My Mac has 1, 2, 3, 4, 5, 6, 7, 8, 9, 10. I have 10 cores. Notice none of them is 100%
## [04:00]
used right now. What if I start the Node.js process that I was just showing you? What if
I do? Node.js.js, which is running an infinite loop. What was the index.js file? It's running
an infinite loop. Would you expect it to use all of my cores? Now the infinite process is running
over here. If I look at the CPU utilization, only one of these cores is being used to the
full. If I run the command top, you will see Node.js is using 99% CPU. One CPU it is using.
It is not using 1000% CPU. 99% means one CPU, 99% it took. Amongst these 6, 10 CPUs that I have,
## [04:30]
one of them is running at 100%. Htop is not the best visualizer, which is why you don't see
a single core at 100%. But if I run top, it shows me, can your Node.js process is using 99.9%
of one core. This number can also be 200%. If I write a Golang process, you will see this number
go to 200% because Golang can run parallel. I can start two separate Go routines, which run on separate
vCPUs of mine. And hence, Node.js, since it's single-threaded, even if your cluster has 10 CPUs,
## [05:00]
if you run a single Node.js pod, your Node.js pod can at max use one of these 10 CPUs. Nine of
them are idle. And hence, when you start the Node.js process, you should probably have metrics
like this. If the CPU utilization of my Node.js pod is going above 50%, I should probably start
another pod over here so that it becomes 25%. If I start two pods now, the loads begins to be
shared amongst both of them. This will go down to 25%. This will also go down to 25% because
the load was 50% on a single node. This was handling, let's say, 100 requests. But now this
will handle 50 requests. This will handle 50 requests. Load halved. Now let's say the request
## [05:30]
number of requests goes up again. And again, this one is at, let's say, 80%. And this one is also
at 70%. Then you again know, your CPU threshold, what was our threshold? 50%. And if the average
CPU usage goes above 50%, what is the average right now? It is 80 plus 70 divided by 2, which
is equal to, how much is 80 plus 70 divided by 2? 150 by 2? 75? 75 is above 50%. And hence,
I probably need to add a third pod over here so that again, the load distributes. This becomes
50. This becomes 50. And this also becomes 50. Now the average load on every pod is 50. We
are good. What if it goes up again? What if now this becomes 60? This becomes 60. And this
## [06:00]
let's say remains 50 only. My average load is again about 50%. If you take the average of
all three of these, it'll be some 55 points, something, 58 points, something, some number
like that. So you will start a fourth pod so that each one of them has, let's say, you
know, 40%, 40%, 40%, so on and so forth. So that is how you might want to auto scale based
on a better metric. What is that metric? CPU usage. We know it's a Node.js process. If it
goes above 50%, start another one. If it goes below 50%, or maybe below 20%, if this becomes
10, and then this becomes 10, and this becomes 10, then you know, okay, I can stop all four
## [06:30]
of these and move all the load over here so that my single machine now has 40% load. That
is fine. We want the average to be 50. If it goes above 50, we want to scale up. If it goes
below 50, we want to scale up. Let's look at, what if it becomes 49.99? Yeah, of course, you
don't want to exactly upscale on 50. Even if it remains, you know, 45, you'll let it
be. When it becomes 35 is when you can downscale. You need to make sure, okay, when you downscale,
I repeat, you need to make sure, you need to make sure you don't have a system where you're
thrashing. You take them down to three, and then suddenly you realize load the barghia,
then you take them down to four, up to four, then you realize load the barghia, you keep
## [07:00]
doing this. You do not want to do that. So, you know, you want to make sure, okay, this
was at 49.9, this was at 49.9, this was at 49.9, this one was at 49.9. Even though
we are below 50%, we still don't downscale. Why? Because if we downscale, then we
go above 50%. We need to make sure whenever you are downscaling, after the downscale,
you still remain below 50%. If that is the case, then you downscale, else you do not downscale.
Even if the average is below 50% right now, if I try to downscale, it will become above
60%, 50%. Then I will have to upscale again. Then it will go back below 50%. So, you know,
## [07:30]
you have to make sure you're not thrashing between both of them. You make sure, yeah, I
will downscale. If after downscaling also, if all of these were, let's say, 30, then it
makes sense to downscale because even if I did this, 10 goes over here, this becomes
40. 10 goes over here, this becomes 40. This becomes 40. That is fine. They're both yet not
about 50. So this is the general algorithm you use to autoscale up and autoscale down.
Now, the question is, how do you do this in Kubernetes? Automatically. And the answer is
what's called a horizontal pod autoscaler. Why is it called horizontal? Because you are
increasing the number of pods. You are not increasing the size of a pod. Even if you
increase the size of a pod, if you make, yeah, this specific pod can handle a lot of, has
## [08:00]
access to 10 CPUs. Then also it doesn't make sense. It's a Node.js process. The Node.js process
can only use this much of CPU. And hence, in case of a Node.js process, it anyways doesn't
make sense to vertically scale. It only makes sense to horizontally scale. It makes sense
to add more and more pods to your system. Let's see how we do that. Before that, let's
quickly go through the architecture of the horizontal pod autoscaler. The horizontal pod autoscaler
is a controller in the Kubernetes controller manager. If you remember the architecture of
Kubernetes from a few classes ago, there were a few parts to the architecture of Kubernetes.
## [08:30]
Let's go over it really quickly. The architecture of Kubernetes looks something
like this. There are a bunch of components. We discussed this in the very first class.
The master node of Kubernetes. If I'm on Walter right now, and I started a Kubernetes cluster, this
cluster has two nodes. This cluster has two nodes running. If I go to my compute section over here, you
can see both of these nodes. One of them is a master node. Other one is a worker node. You can add more
master nodes and more worker nodes over here. The master nodes architecture looks something like this.
Sorry, something like this. It exposes an API server. This API server is what you talk to whenever you run a
## [09:00]
command like this. Whenever you run, kubectl get pods and it returns you something. If I run kubectl get pods -v = 8
You will see it shows me. Yeah, this is where I sent a get request. I sent a get request to
https colon slash slash d7b some very big url.walter-qs.com colon the specific endpoint
/api/v1/namespaces/default/pods. This is where it sent a request. Who is handling this request?
## [09:30]
It's being handled by this master node by a process called the API server. This API server does a bunch of things.
It makes sure you have access to this specific thing that you're trying to access. It makes sure
that you indeed can access this valter cluster. It checks etcd which is your primary store. This is
your primary store where you store the pod specifications. We want three pods running in
this specific using the specific image store and so forth. This is the primary store of Kubernetes
where all this data is stored. Kubescheduler which lets you schedule pods whenever you run a command.
If I run a command kubectl create pod dash dash image equal to nginx something like this. This request will reach here.
## [10:00]
It will reach the etcd. A user wants a pod to be created. The scheduler will find a relevant worker node and schedule it over there. That is what the scheduler does.
The last thing was cube controller manager. This thing as the name suggests is a cube controller manager. There are a bunch of controllers that are inside.
What is a controller? An infinite loop that keeps on running to check if it has anything changed. For example, if you look at this is the master node. It has the controller manager which has a bunch of controllers inside. Deployment controller.
## [10:30]
Replicaset controller. What is the job of these controllers?
What is the job of these controllers? In the infinite loop keep checking. Has anything changed? Do I need to deploy another? Is there a pod that I need to deploy? Is there a pod that went down?
If it did, then it will reschedule a pod. Is there a new deployment that has happened? Did the user change the image they wanted to deploy? If there is, then I will take the relevant steps to deploy the freshly created image. I will create a fresh replica set.
What did the deployment controller do? What does the deployment do? It creates replica sets. If the image has changed, then I should create a fresh replica set. We don't have a deployment file, but if I show you a deployment file, this is what a deployment looks like.
## [11:00]
I want to start, let's say this 100x devs/week-28 image. If I ever change this image, then this controller is what is checking again and again. Has Herkir changed this image? Does he want to deploy a new image now?
And if there is, then, you know, it again talks to the API server and creates a new replica set. Then the replica set controller comes into the picture and realizes that's how new replica set has been created. Let me schedule more pods.
So these individual controllers are infinite loops that keep on running to check has anything changed. They manage, they control their respective API resources, beta deployment, beta replica set.
## [11:30]
Similarly, there exists a HPA controller, a horizontal pod autoscaler controller, which doesn't run infinitely, runs once every 15 seconds. You can also configure this to change.
The HPA controller does all of these checks. Is there any node that is above 50%? Is the average utilization above 50%? Do I need to scale up? Do I need to scale down?
That is what this HPA controller does. Just like a deployment controller keeps checking all the deployments, the HPA controller keeps checking all the horizontal pod autoscalers that you have created, gets the metrics and makes sure if anything has changed, I will update the number of replicas on that specific deployment.
## [12:00]
To quickly recap, what are we trying to learn about today? We are trying to learn about horizontal pod autoscaler. What is the horizontal pod autoscaler?
An HPA is a Kubernetes feature that automatically adjusts the number of pod replicas in our deployment. It automatically adjusts the number of replicas. It will change this number based on some constraints that you give to it.
If it is below 50% then decrease it. The architecture has the, in the cube controller manager that exists, a HPA controller, which every 15 seconds runs a loop and checks at 20 to upscale or downscale.
## [12:30]
But where does it get the metrics from? How does it know, you know, the current pod usage is 30% or is it 40% or is it 50%? And the answer is the metrics server.
The metrics server is something you need to install in your Kubernetes cluster. It doesn't come by default.
HPA controller does come by default. Metrics server does not come by default. So the first step you need to take is install this metrics server,
which aggregates all the CPU usage, memory usage from various pods and exposes it over this API server.
## [13:00]
Just how right now I got the pods by running this command and this send a request over here.
What if I could run another command over here, which looks something like this, let's say cube cutletop pods and it gives me the CPU usage and the memory usage of my pods.
Now this won't work for you because as I said, you have to bring this into your Kubernetes cluster.
I've already done it, which is why it appears for me. I will start a flash very soon.
But what if you could do this cube cutletop pods or cube capital top nodes to get the node usage as well as the pod usage.
## [13:30]
If the HPA controller can get the usage of both the pods, I can, it can find the average and then, you know, update the number of replicas to be able to do this.
You need to install the metrics server. Let's see how can you install a metrics server, you know, fresh Kubernetes deployment.
So I already have a Kubernetes cluster. Let me get rid of this and create a fresh one.
If you have time right now, you can write out locally as well.
Although you will face a lot of issues on this locally.
When you try to install the metrics server locally, most probably it won't work for you, especially if you're using kind because there are only certain ports that you expose.
If you're using kind and you know where the metrics server is exposed will most probably not be open.
## [14:00]
You can try to make it work basically, but it will be really hard.
So if you want to type, just create a Kubernetes cluster in any cloud provider.
it doesn't have to be Walter. You can create one in Kubernetes. Even CVO gives $250 of credit. I saw this yesterday.
You have to put your credit card, but you know, it gives you credits. So does Walter.
So if you have a credit card, you know, feel free to get one on the cloud.
If you don't have a credit card, get a credit card. It's free only for like $250, but you have something you have to do eventually.
All right. I'm getting a Kubernetes cluster. We have created it many times. I've given it a name.
I've given it the node pooler name and I'm going to deploy this.
A fresh Kubernetes cluster. In this fresh Kubernetes cluster, I will try to run the top command and see, does it work?
## [14:30]
And you can see now my top command stopped to work because I deleted my old Kubernetes cluster.
I'm now creating a fresh Kubernetes cluster. As soon as this completes, I will connect to it and now start to install the metrics server.
How can you install the metrics server? The metrics server you can find over here, github.com/kubernetes6/metricsserver.
The metrics server is a scalable, efficient source of container resources metrics for Kubernetes' built-in autoscaling pipelines.
Kubernetes is built-in HPA, Horizontal Pod Autoscaler.
## [15:00]
The built-in autoscaling pipelines need the metrics server to expose the metrics on the pod level.
That is what the Kubernetes metrics server lets you do.
How can you bring it to your cluster?
You can run this kubectl-apply-f in this YAML file or you can independently download this YAML file.
If you look at this URL, it says github.com/kubernetes6/metricsserver/releases/latest downloads/components.yaml.
If I download this file and open it in Visual Studio Code, you will see it's a YAML very similar to the YAML we have seen until now.
It has a deployment whose label is metrics server. The name is metrics server.
## [15:30]
It runs in the kubesystem namespace.
So it's very similar to how we are starting our own resources.
We are going to apply this very long YAML file, which has a bunch of things.
This deployment is, you know, the real metrics server that grabs all the metrics from everywhere.
How can I apply this specific file to my Kubernetes cluster?
I first need to download the configuration for my Kubernetes cluster.
I can only do that if the status here changes to running, so I'll just have to wait for a few more minutes.
Until then, maybe I will quickly look at chat if you have any questions.
This should start fairly quickly.
## [16:00]
Sorry about that.
Let's see if my cluster is ready.
And it indeed is.
Let me download the configuration.
Let me open it in Visual Studio Code.
This is my Kubernetes cluster configuration.
This file lets me connect to my Kubernetes cluster.
If I copy this and replace .cube/config with what I just downloaded.
I repeat.
I took the configuration from here, from my Kubernetes dashboard.
There was a download configuration button over here.
Whatever file I got, I pasted it.
## [16:30]
Here in .cube/config.
Now if I run kubectl get nodes, it gives me the two nodes that I have.
kubectl get pods, it gives me I have no pods in any namespace.
If I run kubectl top pods, it says metrics API not available.
If I run kubectl get top nodes, it says metrics API not available.
I need to install the metrics server over here.
How can I do that?
By running, you know, applying the specific configuration.
I downloaded it locally, I could do it.
Or I can apply it like this.
kubectl apply -f, you know, the YAML file.
## [17:00]
I can download the YAML file and I can also then be kubectl apply -f, the actual YAML file.
If I now try to inspect the pods, do I have any pods? No.
But do I have any pods in the cube system namespace?
I have a lot of them.
One of them is the metrics server that is running.
This metrics server is what is grabbing all the metrics and exposing them.
Now if I run kubectl top nodes, still not available because it hasn't get started.
You will wait.
Now it's running.
kubectl top nodes, it tells me 2% users here, 8% users here.
## [17:30]
kubectl top pods, it tells me no pods running right now.
No pods are running, so no stats for pods.
2 nodes are running, stats for 2 nodes.
Now that we have the metrics server installed,
we can now create a horizontal pod autoscaler which will autoscaler our pods.
Let's look at what application we are trying to run today.
The application for today is a highly CPU intensive Node.js process.
We look at the code of the Node.js process.
Express application simple HTTP server.
Defines a very big value over here, which is a numerical value.
10 times per 9 times per 10.
## [18:00]
And anytime you hit the landing page, anytime you hit localhost:3000,
it iterates over this.
It creates a for loop that runs these many times.
And then finally returns hello world to the user.
This is a CPU intensive process.
We are going to use a lot of CPU while we are running this.
You know, very busy process that's running so many iterations.
Why are we doing this?
Because we want to test.
If the CPU usage goes up, do my number of pods increase?
So, if you hit this endpoint, you will see the CPU usage spike up very quickly.
So, this is the Node.js process.
We can dockerize it and push it on Docker Hub.
I've already done it.
I've pushed this application on Docker Hub.
If you run this locally, if you run the command,
## [18:30]
docker run -p 3000:3000, 100xdev/week28,
it tells me Docker is not running for me locally.
If I start Docker locally and run this,
you will see it says server is running on port 3000.
3000 of the container is pointed to 3000 of my Mac machine.
if I go to low-colose colon 3000,
it takes some time because it's a CPU intensive process.
It's iterating through a very big for loop.
And eventually you will see hello world render over here.
Let's wait for a few more seconds.
## [19:00]
It seems like this is extremely CPU intensive.
10x10, not 10x9, whatever that number was.
If we keep waiting, eventually you will see hello world written over here.
Let's wait for like five more seconds.
If it doesn't happen, we'll just proceed.
We will proceed.
We come back to this.
This is still loading.
Whenever this loads up, we'll see hello world over here.
I don't think I'm missing anything.
I think this is fine.
It's just the for loop is really big.
While this is happening,
let's try to deploy this application on our Kubernetes cluster
without a horizontal port auto-scaler.
We want to deploy a simple node.js backend.
It is a very simple node.js backend.
## [19:30]
It doesn't do anything,
but it's a simple node.js backend that returns you.
Hello world if a request comes in,
it does a high CPU intensive process first.
Let's create the manifest for it.
What do we have to create?
We have to create a deployment,
which runs the 100x devs/week28 image on this specific port.
Two replicas we create on the top.
We're creating deployment,
which belongs to the apps/v1 188.
apps/v1 API version.
This is the metadata for it.
This is the name that we're giving to our deployment.
We are hard coding the replicas to two.
Eventually we'll see this go up and down,
but initially we're hard coding it to two.
We are saying,
okay, the labels that you need to match for the deployment,
## [20:00]
how will it find its pods?
Any pod that has app set to CPU dash app,
that pod belongs to this specific deployment.
If one of those pods goes down,
the deployment controller knows,
I only have one of these replicas now.
Only one pod has app set to CPU app
and it will restart another one.
This is how a deployment knows what pod belongs to them.
And the template,
which means when we are starting the application,
we want to attach the same labels to the pods that we are starting.
We want to say app,
the label app for the specific pod is CPU dash app.
And this is the specification for it.
These are the containers we are starting.
A single container with the name CPU app.
The image is this Docker image that I showed in the last slide.
## [20:30]
And then the ports that are open is,
this specific container port is open.
This is the deployment.
This still hasn't resolved,
which tells me there might be something fishy,
but we'll see.
We'll see if this runs over here.
If it doesn't run over here,
then we have a big problem.
Why would it not run here is something I'm curious about.
Oh, there you go.
Finally, it came.
After a long time,
local score in 3000 came,
which means this number that we have chosen
is actually really big.
And you know,
it took the CPU for a really long time,
but that's fine.
Yeah, shouldn't matter.
As long as the CPU spikes up,
that is what we need to test for.
This is the deployment.
We are also creating a service.
Kind is service.
Name is CPU service.
## [21:00]
The specification is,
any pod that has app set to CPU app,
which is all the pods right here.
Any pod that starts,
starts with these labels.
Any pod that has this label needs to be exposed
on port 80 of a load balancer
with the target port of the final pod being 3000.
What are we doing?
We are creating a service.
We have created a deployment and created a service.
This is how we usually create applications.
How do we usually deploy a Node.js application?
You create a deployment.
The deployment creates a replica set.
## [21:30]
The replica set creates a bunch of pods.
Let's say two pods in this case.
And then you expose both of the pods via a service.
Where if a request comes,
it gets load balanced to both of these pods.
This is what we're trying to create right now.
What are our pods running?
They're running a CPU intensive Node.js application.
Let's try to apply both of these deployments.
Let me create a open visual studio code.
Create a new file here called manifest.yaml.
Where I will be putting my deployment as well as my service.
## [22:00]
No auto scaling just yet.
Just the deployment and the service.
This will start the deployment.
This will start the service.
The deployment starts replica set.
Replica set starts pods.
If I apply this,
it says deployment has been created.
Service has been created.
If I do kubectl get deployment.
It shows me a deployment.
Hasn't yet started.
Should start very soon,
but hasn't yet started.
Kubectl get replica set.
A replica set has been created.
The desired capacities to the current capacities too.
Kubectl get service itself.
A load balance set is created.
Service itself.
## [22:30]
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
## [23:00]
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
## [23:30]
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
## [24:00]
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
## [24:30]
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
## [25:00]
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
## [25:30]
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
## [26:00]
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
## [26:30]
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
## [27:00]
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
## [27:30]
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
## [28:00]
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
## [28:30]
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
## [29:00]
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
## [29:30]
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
## [30:00]
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
## [30:30]
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
Kubectl get service itself.
KBA still has unknown.
For the CPU usage.
It cannot get the CPU usage.
## [31:00]
How does it get fixed?
If I can add resources.
To my pod.
Or deployment more specifically.
If you look at the deployment.
You can also add resource limits.
What are resource limits?
That this specific pod.
Needs at least.
Half a core.
And at max.
One core.
I repeat.
Whenever this pod starts.
Make sure there is at least.
Half a core available on that specific node.
And make sure at max.
This pod only takes one core.
What is that?
This is what's called.
The resource management.
What are we supposed to learn today?
Horizontal pod autoscaling.
## [31:30]
Node autoscaling.
And resource management.
We are discussing resource management.
A little bit earlier.
Because if you add these resource limits.
The HPA becomes happy.
It's able to fetch the resources.
The metrics for the pods.
What is this resources section say?
It says.
Yeah.
This is the pod that we are starting.
But.
Whoever is starting this.
Make sure.
If you are scheduling it.
Wherever you are scheduling it.
It has.
At least 500.
Mini core.
Which means.
Half a core available.
That's what it's requesting for.
Eventually.
If this is your Kubernetes cluster.
Inside which.
Let's say you have.
Two worker nodes.
And this has two CPUs.
And this also has two CPUs.
## [32:00]
You could start a hundred pods over here.
If you want.
But that's not practically right.
You don't.
They will all be competing.
For these two vCPUs.
So what can you do instead?
You can be like.
Here every pod that is starting.
Will at least.
Take 0.5 CPU.
Every pod that is starting.
Will at least take 0.5 CPU.
So when you are scheduling these.
When these are being scheduled.
The first pod will be like.
Where can I find.
Half a core.
I can find it here.
Now only 1.5 core is.
Available to be claimed.
On this machine.
Then it will be like.
If they are available somewhere else.
Okay.
So available here.
It will schedule another pod here.
This will go down to.
One.
Then.
## [32:30]
Another one.
Of nodes.
Will take down the.
vCPU to be 0.
Does this mean.
All the two CPUs.
Are here being used.
No.
It is just that.
This pod will at least.
Need half a CPU.
So it said bro.
It doesn't matter.
If I use it or not.
Schedule me on a machine.
At least.
0.5 vCPU is available.
Now if another pod comes.
It cannot be scheduled on this.
Specific node.
It will go to this node.
4 nodes will get.
Pod will get scheduled working.
Now what will happen here.
You started 8 nodes.
They took up.
All of your nodes.
Your nodes has 4 CPUs.
How much CPU do we have.
In our Kubernetes cluster.
## [33:00]
2 of them.
Are on a master node.
Only 2 of them.
Are on a worker node.
So for us.
This other node.
Is actually a master node.
We cannot schedule pods over here.
And hence.
For us.
We can actually.
Only start 4 pods.
As soon as the number of pods.
Becomes 5.
The 5th pod will not schedule.
The 5th pod will.
Begin to error out.
Until.
I add another node.
Or.
Until this node.
Also gets.
Auto scaled up.
If somehow.
When the 5th pod started.
And it realized.
I don't have enough resources.
If somehow.
A new node was created.
That is what is called.
Node auto scaling.
But what are we learning right now.
## [33:30]
Resource management.
Here.
I am going to start a pod.
It is requesting.
Half a core.
So make sure.
Wherever you are putting it.
Half a core is available.
That is.
Purely.
For this machine.
That half a core will be used.
Just by this pod.
More than one core.
If this person is very noisy.
Then make sure.
You know.
You restrict it.
To only use one.
It shouldn't take up the resources.
For everyone else.
If we do this.
And apply.
This again.
Whatever I did.
Just this resources section.
Right here.
Now you will see.
New pods are being created.
Old ones will eventually get destroyed.
When you add resource.
## [34:00]
When you change these resource limitations.
Whenever you vertically scale also.
If you ever change this from 500 to 1.
It will have to restart a pod.
It cannot change the constraints.
On an existing pod.
So it starts a new pod.
Then eventually destroys both the pods.
Now these two pods have some limits.
They have been scheduled on a node.
These two pods exist on this node.
This node still has.
One CPU available.
It can still handle two more pods.
Let's see if the HPA is happening now.
HPA.
It still says unknown.
Let's delete the HPA.
CubeCuttle.
Delete HPA.
And then let's.
Reapply the manifest.
HPA has been created.
Again.
If I now do CubeCuttle.
Get HPA.
## [34:30]
Still says unknown.
But let's wait and see.
Eventually it catches up.
It is able to.
Get the metrics.
Suddenly it became 0%.
It is now able to hit the metrics.
How is that?
How does.
Adding resources over here.
Make the HPA.
Reach the metrics.
I don't know.
That issue sort of.
It is something that's wrong.
With some cloud providers.
This only happens on.
Happened for us on Walter.
It also happens on AWS.
Most probably doesn't happen on GCP.
Could happen as well.
But you know.
When I was reading through this issue.
This is a cloud specific issue.
And you know.
This is one way of fixing it.
Can you just add.
The resources.
To your pods that you're starting.
CubeCuttle.
## [35:00]
Get HPA.
Gives me 0% usage.
Let's see.
Does that happen?
CubeCuttle get SVC to get the service.
This is the external IP of the service.
If I hit it.
What would happen?
If I hit it in two tabs.
Or maybe let's say multiple tabs.
Then the CPU usage would spike up.
Right?
All of these requests are highly CPU intensive.
CubeCuttle top pods.
As you can see.
It's already upscaled to three.
It already has three pods now.
If I wait for a little bit more.
You'll probably have four.
If I do CubeCuttle.
CubeCuttle.
Get HPA.
And then try to see the.
Events that have happened on this HPA.
CubeCuttle.
Describe HPA.
## [35:30]
This thing.
It says.
New size.
Three.
Reason.
CPU utilization.
Percentage of requests.
Above target.
CPU utilization went above 50%.
It changed the number of pods to be three.
If I do.
CubeCuttle.
HPA.
It's now at 196%.
Which means four pods are probably using.
Or maybe three pods are using.
70, 70, 70%.
Or whatever that is.
69, 68, 67%.
The total uses this.
It will still scale up.
If you wait for some more time.
You will see.
You know.
CubeCuttle.
Get pods.
All five are running now.
It started five pods.
It changed the replica count to be five.
## [36:00]
But notice.
Only four have started.
One hasn't.
Why is that?
Why have.
Five started.
Sorry four started.
But one hasn't.
Can you guess.
The HPA did its thing.
Autoscaler.
There's a lot of load.
A lot of people are sending these.
CPU intensive requests.
Let me keep sending them again and again.
The HPA said.
QPR will get HPA.
It's about 147%.
A lot.
I will keep scaling up.
It reached its capacity of five.
But.
Only four of them are running.
Why is this guy not running?
If you remember.
How much compute do we have at our disposal?
If I go back to Excel at all.
## [36:30]
We only have.
Two CPUs available.
Each one of them requests.
Half a CPU.
We have exhausted through all of our resources.
Our single worker node that we have.
Can only handle four such pods.
Hakirath.
Even if they are at 0% usage.
Yes.
Since you requested.
Every pod needs to have at least half.
It will.
Save that half for you.
Even if you are not using it.
Which is why.
If you look at the fifth one.
If you look at the.
CubeCut will describe.
Pod.
This specific pod right here.
It says.
Zero out of two nodes are available.
Two insufficient CPUs.
Zero out of two nodes are available.
I need to scale up.
The number of nodes that I have.
If I go to my Walter cloud.
## [37:00]
If I go over here.
And change.
The number of nodes.
Go to the Kubernetes section.
Open my Kubernetes cluster.
Go to the node section right here.
Desize pool.
And increase this number to five.
Let's say.
Then this pod will get scheduled.
In one of these newly created.
Clusters.
Newly created nodes.
Or.
I can decrease this request number.
To be 300.
I only require.
More than four.
Can accommodate in our cluster.
But do we understand.
Let's do the first poll for today.
Do we understand.
Horizontal pod autoscaler.
If I leave this running for a while.
Then of course.
You know.
This number will go down eventually.
## [37:30]
And then it will.
Downscale as well.
88% is great.
Let's go to the next section.
In that case.
And let's finish this off.
We hopefully.
Understand.
Autoscaling.
This is the formula for autoscaling.
In case you were curious.
Okay.
The new desired capacity.
Is the interval of the.
Horizontal pod autoscaler.
15 seconds.
Every 15 seconds.
It tries to run a formula.
What is the formula?
The formula states.
Okay.
The new desired capacity.
Is going to be.
Total CPU utilization.
Divided by.
The target CPU utilization.
The seal of this.
The sealing of this.
This will be a decimal number.
A lot of times.
## [38:00]
The sealing of that decimal number.
If you know sealing form.
If it's 3.3.
The answer would be 4.
If it's 4.4.
The answer would be 5.
Sealing means.
If it's a decimal number.
Go to the right side.
That will be the new desired capacity.
For example.
If your target is 50%.
New number of replicas.
Would be.
70 plus 80 divided by 50.
Which is equal to.
Exactly 3.
150 divided by 50.
Is exactly 3.
But if this was 85.
Then this would be.
3.11.
Which would scale up to.
4.
So.
The sealing.
## [38:30]
Of.
Total current CPU utilization.
Divided by.
The you know.
The average CPU utilization.
If another.
Node has.
Let's say target of 50%.
But.
They're running below capacity.
40% here.
40 plus 20 plus 10.
4.
70 divided by 50.
Which is.
1.4.
But it would scale up to.
2.
And hence.
The new replicas stack will become.
2.
You have.
Slowly scaled it down.
That is the formula that.
The HPA uses for.
Scaling up and scaling down.
The metrics that we're using.
And you know.
Very simple metrics like.
CPU usage and.
## [39:00]
Memory usage also you can do.
The difficulty becomes.
When you know.
You have custom metrics.
Is there anything that's left.
Was it lagging.
50 50.
Or 40 60.
We can take a breather.
If it is lagging.
Okay.
Let's see.
How's it going.
Is it still lagging guys.
Let me turn off screen share.
Or it might be.
Because I have.
The docker.
No.
Okay.
We'll wait.
Let's take a small breather.
Anyway.
It's break time.
It's 8 p.m.
Any questions.
If you can hear me.
If it is not lagging on your side.
That is fine.
Let's wait for five minutes.
## [39:30]
We'll restart at 8:10.
Any questions.
What about unpredictable situations.
Like world cup match streaming.
Where views can vary randomly.
At random times.
Will it not be complicated.
Hold on.
Hold on.
Will it not be complicated.
To auto scaling.
Since we auto scale.
Randomly at random times.
Exactly.
This is exactly.
Why you should go through.
This video that I will post.
Hot star.
Does.
Scaling.
There you go.
There is this video.
I am posting it in chat.
This video will take you through.
How hot star does scaling.
Which is the exact question.
You are asking.
Okay.
What happens in a match.
PLDR is.
## [40:00]
Of course.
Before the match.
They don't auto scale.
They manually scale up.
By a lot.
And of course.
There might be some auto scaling on top.
But if they know.
2CR people are going to hit their servers.
They will pre prepare.
For that event.
And you know.
Have a bunch of compute.
Already deployed.
They will not use auto scaling.
Or rely on auto scaling.
Because there will be a spike.
Auto scaling is really bad.
If you have spiky workloads.
You know.
If there is.
Load that is increasing.
Increasing steadily.
It goes down steadily.
But if you have spikes.
Then you have to pre prepare for them.
If you know.
Tomorrow is the JE examination.
And you are running a.
Whatever you know.
## [40:30]
25 lakh people are going to give it.
Then of course.
You will upscale the.
Minimum number of replicas.
To a thousand.
Right before the night.
So at least determine that a thousand.
What do you mean.
By 0.5 CPU of a node.
If it has 2 cores.
2 CPUs.
It means 0.5 CPU.
Therefore.
Can have 4 pods on 2 core machine.
That is correct.
But how could a process.
Run on half a core.
Simultaneously run on a single core.
Right.
Well that is.
A very basic.
A single core.
Can context switch between.
Two processes.
If that was not the case.
Then on my machine.
In which I have only 10 cores.
How am I running.
Zoom.
Node.js.
## [41:00]
Because they are all context switching.
I have a 10 core machine.
I have 100 applications running on it.
How.
Because they are switching between those cores.
If what you are saying was true.
If a single process can hog a core.
Then you cannot run more than 10 processes on a machine.
Right.
So.
Half a CPU means.
You know.
It will context switch.
50% of the time.
It will have access to a CPU.
50% of the time.
It will not.
In like a second.
Or maximum pods.
Considering you might have to keep some warm pool for this.
Walter calculates cost.
Any cloud provider calculates cost.
Based on the number of nodes you start.
Not on the number of pods.
Unless.
We are using elastic.
Kubernetes.
Which you shouldn't.
## [41:30]
If you are using serverless Kubernetes.
Then of course.
If you deploy 20 pods.
It will handle the node creation for you.
It will charge you based on pods.
But for.
Most companies.
Most use cases.
If you are doing something like we are doing today.
You will be charged for the nodes.
Doesn't matter if you are running one pod.
Or if you are running 10 pods.
They do not have a warm pool.
They do not have a warm pool.
When your fifth.
We will see this very soon.
For a new node creation.
And then the pod will get scheduled there.
You will get charged for that new node.
Does the matrix solution work for Prometheus use case.
Where we can monitor CPU.
Memory.
Pod status.
Alerts as well.
Does the matrix solution work for Prometheus use case.
What do you mean.
## [42:00]
Does the matrix.
Are you saying.
Can we use the matrix server.
To export pod level stats.
Is that your question.
If that is.
Probably can.
But.
Again this has.
Prometheus has this node exporter.
That you can use.
That you know.
Spit out all the.
At least node level stats.
I don't know if it.
It will spit out pod level stats.
But yeah.
If you do want pod level stats.
And you don't.
I'm sure there's a library that already exists.
Very similar to the node exporter.
In Prometheus.
That you know.
Using everything automatically.
If not.
Yes.
Then you can use the.
Prometheus.
The matrix server.
## [42:30]
To store all of these in.
Prometheus.
Does setting up a resource quota.
In the working namespace.
Also work.
This is something I will have to Google now.
Resource quota in the namespace.
It works for that specific namespace.
As the name suggests.
Resource quota probably.
Limits the number of resources.
That can be created in a specific namespace.
Resource quota.
Defined by resource quota offset.
Provides constraints that limits.
The aggregated resource consumption by namespace.
That does work.
But for what?
Does setting up a resource quota.
In the namespace.
Also work.
Also work for what?
For respecting.
The usage for a team.
Yes it does.
So.
The reason we had to use resource.
Limits right now.
Was to make the HPA happy.
## [43:00]
Setting up namespace based quotas.
Probably.
Might not do that.
But of course.
If there is a backend team.
Then you have 10 teams.
And you want to make sure.
The backend team.
Cannot hog the complete cluster.
Then you restrict the backend team.
To create pods.
Only in the backend namespace.
You also restrict.
Yeah.
The backend namespace.
Can only have.
X number of CPUs.
8 of 10.
Then we will proceed.
Just out of curiosity.
If the pod was handling.
Socket connection data.
And there is another pod.
Created at the same.
If the replica set to 2.
Then how can we handle.
Socket connection in a single pod.
So connection data is handled properly.
So I'm assuming your question is.
## [43:30]
What if there was a.
Socket connection between a pod.
And a user.
And another pod came up.
If the original pod did not die.
Then you will have connection to it.
If the original pod died.
And you.
Started a new pod.
Let me answer your question again.
If one pod is handling.
Stock connection data.
And.
Then there is another pod.
Created for the same replica set to 2.
Then how would we handle.
This socket connection in a.
Let me pause that here.
Then how would we handle.
Socket connection on a single pod.
So connection data is.
Handled properly.
Could you repeat the second line.
If your question is.
Yeah just repeat.
The second line I guess.
If Postgres is running inside a pod.
## [44:00]
In a Kubernetes cluster.
And Postgres data is.
Mounted on a path.
In an NFS storage.
So Postgres process is running.
Inside a pod.
And all the.
Query planning and execution.
Is running.
In the pod.
And the data lies in NFS.
Isn't it going to.
It will slow down the.
Index file.
It is correct.
Does it affect the transaction.
It.
Does not.
Refresh on NFS.
And then to be processed.
And also.
Doesn't it affect the transaction.
Capability of a database.
How.
Is it working.
And the same thing for Redis.
How does it differ over here.
For.
Both for Redis and Postgres.
## [44:30]
Yes it will be slower.
If you use NFS.
You can use a block storage.
That is in the.
Same VPC.
As your.
Store image.
That is.
A question I had as well yesterday.
But if you use.
You know.
If you are in the same.
Cloud provider.
If your storage.
Is in the same.
Cloud provider.
In the same VPC.
As your compute.
Then you know.
That problem goes away.
Even when you are starting.
An EC2 machine.
You will mount some sort of.
Storage on your EC2 machine.
Right.
Where you are storing the data.
And you know.
That is why.
Input output is very slow.
On a virtual machine.
## [45:00]
Like AWS.
Because you know.
In cloud provider.
And use the block storage over there.
Then the problem remains the same.
Even if you start an EC2 machine.
Where you are deploying Postgres.
It will take similar time.
To store it on the block storage.
Compared to you know.
If you have a Kubernetes.
Cluster on one side.
And you know.
Block storage on the other side.
It means nodes.
How are we charged.
For auto scaling nodes.
We are not charged.
For using the auto scaling service.
Or maybe we are.
Probably not.
We are charged.
Care if the number of nodes go up.
Then of course.
You have more compute.
Let's see if the.
Lag is any better now.
What I was saying was.
You are charged based on.
The number of machines over here.
## [45:30]
Charges before.
Now if you auto scale.
And the number of nodes go up here.
Then of course the charges.
That each and every one.
Of these you know.
Nodes has goes up.
And then eventually.
If you down scale.
Then you know.
The servers that are gone.
All right.
We will proceed either way.
If you have a lot of lag.
Then you know.
Feel free to get the local recording.
I am recording it locally.
Feel free to drop off.
If not.
Then let's proceed.
Let's get on to.
The last thing for today.
Resource and limits.
I am assuming is.
Already self-explanatory.
Let's quickly go over what it says.
It says.
When you specify a pod.
## [46:00]
You can obviously specify.
A few as well as RAM.
There are two types of resource types.
Requests.
How much minimum.
Compute memory should be.
Available for this user.
Limits.
When you specify a resource limit.
For a container.
The cubelet enforces.
That those limits.
Are not allowed.
To use more than those resources.
If you say.
Catmax one vCPU.
Even if you have a multi-threaded.
Java program.
That is trying to get more CPU.
It will not.
You will only be able to get.
One CPU at a time.
There will not be any point.
Of multi-threading.
Requests.
Resource requests are the minimum.
That needs to be reserved.
For this specific container.
Difference between limits and requests.
If the node.
## [46:30]
Where a pod is running.
Has enough resources available.
It's possible.
For a container.
To use more than the resources.
It requests.
For that resource.
However.
Containers are not allowed.
To use more than.
The limit.
I can have 256 MB.
Or 300 MB.
Or 400 MB.
But I cannot use more than this.
Fairly straightforward.
There are two experiments here.
In case you want to quickly try them.
The first experiment.
Restricts the CPU.
Says the minimum CPU needs to be 100.
And the maximum CPU needs to be 100.
And the maximum CPU for a node just process.
It needs to be 300.
If you run a node just process.
It needs to be 300.
If you run a container.
If you run a node just process.
If you run a container.
If you run a container.
If you run a container.
If you run a container.
## [47:00]
If you run a container.
If you run a container.
The container.
If you run a container.
The first experiment.
Restricts the CPU.
Says the minimum CPU needs to be 100.
And the maximum CPU for a node just process.
It needs to be 300.
If you run an infinite.
For loop over here.
Or even if you have.
Even our CPU intensive process.
Running over here.
You will see.
The number will not go.
God.
Wait.
Let's let go.
You will see.
The number will not go above 300.
Let's quickly try that.
Let me.
Bring in this manifest file.
Let's try to understand it one more time.
Let me delete all of my resources.
From my Kubernetes cluster.
kubectl get pods.
Sorry.
## [47:30]
kubectl get deployment.
kubectl delete deployment.
kubectl get svc kubectl.
kubectl delete service.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
kubectl get svc kubectl.
## [48:00]
kubectl get svc kubectl.
kubectl get svc kubectl.
30% of a single code should be allowed.
If I run kubectl apply -f manifest.yaml,
I also have to create the service
so this specific pod can be reached.
So let me quickly copy the service from the last slide.
Let's reapply.
Service has been created.
kubectl get svc.
Whenever this gets an external IP, I will try to hit it.
When I hit it, you will see kubectl top pods.
This will never go above 300.
Even though it's a not just process, it can reach a thousand.
## [48:30]
We have seen it reach a thousand in the past,
but you will see when I hit the process too much,
both of these pods will at max reach 300
as the maximum CPU that you can use.
You will see something like, see.
This wrong photo.
Wrong photo, my bad.
You'll just see 300 over here at max.
It will not go above it.
Whenever the SVC starts, we'll wait for a few more minutes.
Whenever it starts, I'll hit it.
You'll see this at max reach 300.
It's fairly self-explanatory I would assume.
The limit is 300.
So it doesn't matter the Node.js process,
how much CPU it can use.
## [49:00]
Even though it can use a thousand M,
it will only be allowed to use 300 or like 30% of a single code.
The second experiment is,
try requesting two vCPUs on 10 replicas.
Say the minimum request is going to be,
let's say one CPU for 10 replicas.
What problem will you see here?
Okay, two of them will be able to schedule,
but eight of them will be pending
because we don't have enough compute in our Kubernetes cluster.
If you look at Kubernetes cluster, it only has two machines.
This is a master node.
This is a worker node.
Worker node can only handle it.
It has two CPUs available.
And if I have limits here, I'm requesting itself one CPU,
it will only be able to start two pods.
## [49:30]
So the question is, how can I start multiple pods?
The answer is either I scale this up manually,
I increase the number of these manually,
or I do cluster auto-scaling.
What do I do?
I do cluster auto-scaling.
You have a component that automatically adjusts
the size of a Kubernetes cluster
so that all the pods have a place to run
and there is no unneeded nodes.
Suppose several public cloud providers, including Walter.
So what can you do?
Go to Kubernetes.
And rather than having a hard-coded number over here,
rather than having two nodes, resize the pool,
click on auto-scale,
and say here I can have between two to six nodes.
My minimum cost would be $90 a month.
## [50:00]
If it does auto-scale, if it does become six nodes
and remains six nodes throughout the month,
then of course I will pay $270.
If it is somewhere in the middle,
then I will just pay based on my usage.
My min and max are decided.
So whoever's asking how do you get charged,
you purely get charged based on nodes.
A single node costs $45.
This is your min, this is your max.
You will rely somewhere in that range.
If I apply this,
now I have this node pool,
which you know, can start it to end at six.
Now let me apply.
Let me change the replica count here to be N.
And let me change the request to be 500.
I want at least 500 vCPUs.
I want at max that is specific.
## [50:30]
CPU can, pod can use 500.
Maybe let's make this 1,000.
This is the minimum.
This is the maximum.
And I'm starting 10 Kubernetes pods.
That means I need five vCPUs.
A single node.
A single node has two vCPUs,
which means I probably need three worker nodes now.
And one master node,
which means it should probably auto scale up to four nodes.
Let's see if that happens.
While this is applying,
let's do kubectl get pods.
I see a bunch of pods,
but most of them are pending.
Let's try that again.
Some of them are terminating.
Running, running, running, running.
Four of them are running.
Four of them were able to get a single node.
## [51:00]
Four of them were able to be scheduled here.
As you can already see, it's scaled up.
We have another node that has come up.
If I check the logs of, you know,
any one of these pending pods,
kubectl, log slash f, or kubectl describe pod.
This specific pending pod.
Four of them are running.
What is the replica count?
10, kubectl get pods.
There you go.
Four of them are running, some of them are running.
Most of them are pending.
Let's look at one pending pod.
Describe pod this thing.
It says zero out of two nodes
## [51:30]
are available insufficient nodes.
But as you see, you know, this scale up,
this specific node get joined to your cluster,
one of these will get assigned over there.
If I do kubectl get nodes,
I still only have two nodes,
but eventually you will see when this, you know,
becomes running, I will have three nodes
and some of these pods that, you know,
were unschedulable,
will get scheduled to the new node
that is starting right here.
That is how you auto scale up.
If I ever take this down to zero again,
then of course, it will slowly auto scale down
and your cluster will reach two nodes again.
Then we do a quick poll.
Do we understand this?
Are we good to go?
Same logic applies to AWS.
If you go to AWS, you create what's called a node pool
and a node group, one of these two.
## [52:00]
You give it a min and a max
and it will auto scale up and down
based on these resource limits that you give.
Good to go.
Alrighty, is there anything else that's left?
We'll see this in action very soon.
We'll see the number of pods go up.
What is happening here?
Someone doing kubectl get deployment.
Someone playing with my deployments over here.
Does any one of you have my credentials to my cluster?
And are you playing with it?
Kubectl get pods.
Who downscaled this to two?
I did not.
I'm assuming one of you guys did.
You guys saw my config when we started.
I would assume that's the case.
Kubectl get pods here.
## [52:30]
All right.
Let's take a breather.
Let me quickly recap what we discussed today.
We discussed horizontal pod autoscaling, which means how can you increase the number of pods
based on resource limits like, let me show the HPA manifest one more time.
Based on, okay minimum I want this much, maximum I want this much.
Based on some metrics, the metric in our case being a simple CPU metric, this being the average utilization.
If it goes above 50, upscale.
If it goes down to 30, 20, then slowly downscale.
That is what we learned.
The first thing we learned, there's another thing called vertical pod autoscaling.
Very similar.
These things that you see, when you created a pod, we had resource limits.
## [53:00]
You can change these resource limits based on, in case you want to vertically scale your pods.
In case you want to increase the request that you have put in, you can use the vertical pod autoscaler.
Not really use, it is used when you're using, creating things like databases, because database
is a master node, you can only scale that up vertically.
You cannot scale the master node horizontally, you cannot have multiple rights to a server.
If you have a use case like this, okay, you know, something can only be vertically scaled.
You need a single server only for that, a single pod only for that.
Then you can use the vertical pod autoscaler, very similar to the horizontal pod autoscaler.
You know, only thing is you have to bring it to your Kubernetes cluster.
It does not come in the Kubernetes cluster by default.
## [53:30]
Node autoscaling, the thing that we just saw, okay, the number of nodes that we had
are slowly going up, as I agree with the number four, as you can see, four new nodes are created.
One is the master node, four are the worker nodes.
Let's do kubectl get pods.
Again, it's down to two.
Oh, we have the HPA running.
Makes sense, kubectl get one of you doing it.
This horizontal pod accelerator autoscale is what's bringing it down.
I thought some of you, I thought I deleted this.
HPA, let me delete this.
Let me reapply the config.
Now it will start 10 pods again, and then, you know, some of them will get scheduled here,
some of them will get scheduled here, so on and so forth.
What else is it?
## [54:00]
Resource management, you know.
I'm assuming fairly straightforward.
Whenever you're starting a container, sorry, starting a pod, you give it,
every container gets its own set of resource limits, the maximum amount
of resources that that specific container can take.
Given all of this knowledge, here is an assignment.
It is not an easy one.
It is not expected you to do the complete thing yourself.
There will be a video that explains this, but maybe try it out.
It only, it takes everything that we've discussed until now and a little bit more.
There are a few things you might have to explore yourself,
which again, I will cover in an offline video, but you know,
great lab to try out in case you want to get your hands dirty with Kubernetes.
This is the code for this website, algo.100x10s.com.
## [54:30]
It is currently deployed on a single EC2 machine, raw on the machine.
It doesn't even dockerize at the moment.
What does this let you do?
It lets you create a contest and once a contest is running, very similar to code for this contest,
you can come over here and solve algorithmic problems.
For example, here is an algorithmic problem on the left.
You click on the submit button.
It sends the submission somewhere.
The submission gets evaluated.
Something is down.
Then eventually you see results over here.
I don't see results.
It tells me something is up right now with the website,
which is exactly why we need to deploy it somewhere.
500 internal error.
I think I migrated the database without...
## [55:00]
Never mind.
I will debug this eventually.
But the point is, what is this?
This is a code for this website.
What is the architecture of this Akira?
It's on YouTube in my latest video.
How do you deploy this to a Kubernetes cluster?
Now, this is sort of complicated.
Not really complicated if you've followed along everything until now.
We have, if you look at the code over here,
we have a Next.js process, a simple Next.js project,
which is the main website.
The main website that you see over here,
when you go to algo.100xms.com,
that's a simple Next.js process.
So at the very least, what do you need?
You need a load balancer that handles all the requests
coming to algo.100xms.com,
## [55:30]
that get routed to this Next.js application.
You need a Next.js pod running.
This should ideally auto-scale as well,
but let's say it doesn't right now.
A simple Next.js application that you've deployed inside a pod.
Maybe a deployment that has two or three replicas.
How is it exposed?
It is exposed as a load balancer service over the internet.
Any request that comes, reaches here.
Here onwards, a few complicated things happen in the architecture.
The end user's code isn't evaluated on this Next.js server.
It is actually forwarded to a separate service called JudgeZero.
JudgeZero is an open source project,
where you can simply send it an HTTP request with some user's code.
## [56:00]
You send it a request with something like this,
it evaluates and gives you the response.
So the Next.js server needs to talk to a JudgeZero API server.
If you look at the JudgeZero code,
you will see it also has a few services.
It is a well-architected system.
If you open the Docker Compose here,
you will see it needs four things.
Number one, it needs an API server.
This API server is what I've built
over here, so I have to see it.
This API server is what, you know, this specific,
## [56:30]
sorry about that.
This specific Docker container starts.
If you look at the Docker Compose file here,
it starts four things.
A server, a worker, and then just a Postgres database,
and a Redis instance.
Ignore Redis and database for now.
Two other things it starts is an API server and a worker.
What does the API server do?
The Next.js app tells it, please run this code.
The JudgeZero API server.
Now this is the pod for it,
and this is a cluster IP service.
The Next.js app talks to the JudgeZero API server
through a JudgeZero API service,
which is cluster IP.
I don't want this API server exposed over the internet.
## [57:00]
Right now it is.
If you go to judge.hundex.com,
this is done, that's why it broke.
Makes sense.
But initially it was deployed over here.
Anyone could use my JudgeZero server.
I don't want that.
I want.
Just my Next.js application can talk to my JudgeZero server,
and hence this is exposed only inside the Kubernetes cluster,
not exposed to the outside world.
Request comes here, goes to the JudgeZero service,
takes it to the pod.
You need a single pod for this,
don't really need to auto-scale it.
If you want to, feel free too.
As long as there's a service in front, it's fine.
This JudgeZero API server,
if you remember, needed a Postgres server,
also needed a Redis server.
So this does talk to both of them.
## [57:30]
And whenever you submit something right,
it makes an entry over here,
KR submission has come.
And it also adds something to a Redis queue.
KR yellow, this needs to be evaluated.
And this evaluation then happens on JudgeZero workers.
These are, if you remember,
there were two services that we started,
a JudgeZero API server,
this thing right here,
and a JudgeZero worker,
which is these right here.
These workers are what you auto-scale up and down,
because if you have a hundred people
during a contest that are making a submission,
then you need to make sure,
you have at least 10 workers running.
These are the one things that take the code of the user,
and actually run it and return the response.
## [58:00]
Okay, why doesn't it happen directly over here?
When the Next.js app sends me a code,
why can't I evaluate over here and return it to the user?
The answer is what if a hundred people send you?
You'll start to run a hundred things over here.
No, right.
When you know there's a very expensive operation
that is happening.
Running, if someone wrote a while loop over here,
an infinite while loop, what will you do?
You will keep running an infinite while loop over here.
It'll choke your JudgeZero server,
which is why this server doesn't evaluate any code.
It just pushes it onto a queue.
Then these workers pick it up.
These actually evaluate the code.
Once they're done evaluating the code,
they also update the Postgres server.
Here, you know, this code has been evaluated.
This is the response that I got.
And then eventually,
## [58:30]
the user just keeps polling to get the response.
And eventually, the Postgres server tells
that your submission was successful or failure.
This is the architecture that I have thought in my mind.
So you need one, two, three, four, five,
five deployments.
One for your Next.js app.
One for your JudgeZero API server.
One for your JudgeZero worker.
And then one for Redis, one for Postgres.
Postgres, of course, needs to have a PVC.
Redis needs to have a PVC.
Both of these need to persist data somewhere.
Ideally, I would keep Postgres outside.
But, you know, we are very...
I mean, eventually, we might move Postgres outside.
But just so that the lab covers literally everything,
## [59:00]
the Postgres also needs to be deployed over here.
So does the Redis need to be deployed over here.
Five deployments, two PVCs,
two PVs.
This should be a PV, not a PVC.
Three services.
And then a fourth load balancer service over here.
If you have this, you're good to go.
You know, this architecture pretty much explains everything.
The thing that you have to keep in mind is,
you know, what would this service URL be?
The JudgeZero API server needs to have
the correct Postgres URL.
The Node.js app needs to have the correct JudgeZero API service URL.
The JudgeZero worker, you know, needs to know
which Redis URL to pick up from.
Things like these.
That'll be the first extra thing you will learn.
Second extra thing you might learn is,
how does this auto-scale?
There's a horizontal pod auto-scaler here.
## [59:30]
Yeah?
The number of JudgeZero workers might need to be increased
because if there's a contest,
we probably need a hundred workers running.
How can you auto-scale this based on the length of a queue?
When should there be 20 instances?
When there are a hundred submissions that are pending,
we probably need 20 of us.
But if there is just one submission that is pending,
no one is on your website,
then you want to downscale this to one, right?
So how can you scale up and down not based on CPU usage,
but based on the, you know, length of a queue?
How can you use custom metrics?
There are a few ways to do this.
There are hints here as well, you know.
You can either expose it on an endpoint on your own application,
you can expose it via Prometheus,
## [60:00]
or you can use something called KIDA event-driven,
what's the full form of this guy?
Full form, event-driven auto-scaling.
What's the, Kubernetes event-driven auto-scaling,
which most probably automatically should, you know,
scale for a Redis list, which is,
I think, which is what JudgeZero uses as well.
So that's a brief.
I'll try to solve this by today or tomorrow myself.
In fact, there's already a PR here that someone is trying
to solve this, I don't know if they're using this architecture
or something else, but there is a PR that's trying
to handle the same thing.
Try this out, else I will, of course,
post a solution by tomorrow or the day after.
That's a brief, guys, that's all I had for today.
If there are any questions, chat is open.
## [60:30]
All right, let's see.
I have a scenario in which there is some replicas of a pod
that is responsible for real-time video processing tasks.
Makes sense.
I can have two types of nodes be spawned.
One is for handling high computations
and other is for handling normal tasks.
As the nodes differ in resources,
I want to place the pod to the right node.
Is there an automated way to handle this?
Yes.
There is something called node affinity,
which you can use.
And also, whenever you're starting
your Kubernetes cluster in AWS or otherwise,
## [61:00]
you can create various node pools.
One for, you know, smaller machines.
Let's say, if I go to nodes here,
I can add another node pool where I have my very big machines,
you know, $195 machines.
And this other node pool is what you can use for,
you know, your video processing pods.
And you just have to add a node if you read about node affinity.
I haven't talked about it too much,
so I'm not explaining it too much,
but that lets you decide this specific node
is what the specific pod should pick.
It will automatically get assigned to the right node.
Or, you know, here's a hack.
You know, whatever node pool that you create.
Add a node pool.
## [61:30]
You know, select this one.
For example, it has eight CPUs.
Select one which has eight CPUs,
and then select the minimum number of CPUs
that are required to be four.
Then there is no other place they can be assigned
other than this one.
I repeat.
The second node pool,
make sure it has, you know,
some minimum four BCUs,
whatever machine that you're starting.
And that the pod that you're starting
has a minimum request of four BCUs.
That way, there is no other node
that can be assigned to.
It can only be assigned to the specific node.
There is also something called carpenter
that you can read about.
That automatically creates a node pool for you.
I repeat.
There's something called carpenter,
which if you look at what I'd say,
just in time nodes for any Kubernetes cluster.
## [62:00]
If you describe the right limits over here, right?
Okay, you want to use a GPU, let's say,
or you want to use, you know,
in your case, since it's a video processing pipeline,
probably eight CPUs you need,
it will automatically create nodes for you.
It does node management as well,
in case you want to get very fancy.
I say, creating another node pool is good enough.
In architecture, what is CAdvisor?
Yes, CAdvisor, irrespective of,
sorry, irrespective.
This is not a Kubernetes specific thing.
CAdvisor lets you, gives you,
gives you stats for all the containers that are running.
What do we want the metrics server to have eventually?
## [62:30]
We want all the stats, right?
This pod, how much CPU is it using?
The metrics, the CAdvisor lets you get pods,
not just inside a Kubernetes cluster,
otherwise as well.
If you run this and open whatever port this exposes it on,
you'll be able to see, you know,
a bunch of stats on your specific,
on Docker that you're running locally on your machine,
not even Kubernetes cluster.
Stats like how much CPU is a specific container using,
how much memory is a specific container using,
and you can use those stats to do whatever you want.
Just look at them basically.
The same thing is used by Kubernetes to expose,
you know, the pod level stats on the kubelet.
So, you can always look,
you don't need the metrics,
metric server aggregates them,
stores the metrics, you know,
## [63:00]
the CPU uses the memory,
but see, and you have to bring this into your cluster,
CAdvisor is running by default,
and you can always, you know,
hit the kubelet to get,
how much CPU are the containers using,
how much memory are the containers using,
things like this.
All right.
What happens when we have a stateful server with stickiness,
and a user connects to a particular pod,
and the pod gets scaled down?
Beautiful.
What happens when you have a Kubernetes cluster,
which has let's say pod number,
sorry, node number one,
and node number two,
and you have incoming requests coming,
but you also have a bunch of pods.
Let's say you're making a game basically.
It's a stateful game.
Every person in the same game room
## [63:30]
needs to be connected to each other.
What will you do?
You will say everyone from the room number one,
please connect here.
Everyone from room one will be connected to this pod.
Now the pod dies for some reason.
This is not a Kubernetes specific problem.
Even if outside Kubernetes servers can go down.
Let's say you have a non Kubernetes AWS deployment
on an auto scaling group,
and your server went down.
What will you do?
So there are a few things you can protect,
you can protect on your side as well.
You can,
when you know a pod needs to be downscaled,
you don't immediately downscale it,
you what's called drain it.
I repeat,
this is pod number one that you have,
you have pod number two,
and pod number three.
## [64:00]
Whenever you are downscaling,
rather than downscaling it,
you drain it.
What does draining mean?
It means no new rooms will connect to this.
I am almost dead.
So if a new room is started,
if there's a new chess game that has started,
this is a multiplayer chess game,
please route it to a different pod.
I am almost dead.
I am remaining alive for some time,
for an hour,
for two hours,
whatever you think that time out is.
But after that,
I will die.
So if it is in your hands to downscale,
so you don't immediately downscale a pod,
you slowly drain it.
You take it out of your,
you know,
whatever is your room selector service,
which sometimes is called the router service,
that you know,
if a new user comes and starts a game,
they ask the router,
"Kir,
which pod should I connect to?"
The router tells them this one.
## [64:30]
So they go over here.
Every other person in that room
also goes to that pod.
So this router will take this pod out of rotation.
"Kir,
it almost dead hai."
Now,
if any new user comes,
I will give them this pod.
If the pod scaling down is in your control,
if it is not in your control,
if the pod died only,
then these guys will see loading for a second
and you move them,
you know,
to a different pod that is currently alive.
Basically,
each one of these clients
will then re-ask the router.
The logic on the client looks something like this.
If this is your browser code,
it looks something like this.
"axios.get router const server equal to this."
You ask a router,
## [65:00]
"Kir,
which server should I connect to?"
This guy returns it to you,
you connect to it.
Now you have,
you know,
whatever const ws equal to new web socket connection.
You have a web socket connection
to this specific server.
You ask the router,
it told you connect to this pod.
You connect to this pod.
Now you have logic like this,
ws.on disconnect or on disconnect.
If you do disconnect from this pod,
you will just re-ask
the router.
"Kir,
give me a new pod,
sorry."
And while this is happening,
you will show the user disconnected for a second.
Then eventually,
the router will return back a new thing.
## [65:30]
All the users from that specific room
will go over here.
You get your,
you move your state from this server
to this server.
If that is what you meant by state.
Now you might mean,
"Kir,
by state I meant
I'm literally storing some data over here.
Then there's nothing you can do
that data is lost.
You should back that data up.
Kubernetes or otherwise,
if you have a stateful server
that is literally storing data in memory,
there should be a backup
of this data somewhere
so that you always recreate the state.
Else of course,
it has lost.
What is a good example of this?
A good example of this is
you know,
any in-memory object.
The chess game is such an example.
If you go to the chess video on YouTube,
I explain over there,
you know,
even though you have an in-memory chess object,
## [66:00]
you should be backing it up
to some sort of a queue.
All of these events that have come in
so that if you ever want to recreate the chess game,
you can based on this external queue
where you know,
put all of these events that have come in.
If there was an E4 move,
then an E5 move,
and then G4 move.
If you have a set of moves
that happen in a chess game,
sure you just store them in an in-memory object,
but also back them up
in a queue.
And in case the server does die,
you can recreate the chess game.
All of these moves are stored in a queue
that you can recreate it from.
All right.
Difference between context and namespace.
Namespace,
## [66:30]
kubectlget namespace
shows you all the namespaces that exist.
Context says,
which context I'm currently in.
If I'm doing kubectlget pods,
I'm in the context of the default namespace.
If I want,
I can set my current context to be,
let's say namespace equal to
cube dash system.
Now, if I do kubectlget pods,
it shows me all the pods of
this specific namespace.
So a namespace is a segregation
where you put all of your pods,
nodes,
not nodes,
pods,
deployments,
replica sets,
and context is here.
Currently,
I'm in the context of
which Kubernetes cluster
and which namespace in here.
## [67:00]
You might have 20 different
Kubernetes clusters.
You can put all of their configs
in, you know,
cube slash config
and you can switch your context.
I want to currently connect
to my digital ocean server
and then you might be like,
I want to connect to my
AWS Kubernetes cluster
so on and so forth.
What happens?
We'll answer that.
Someone else also tried
the assignment partially.
Okay.
Let's see this very soon.
All the stuff that we are currently
learning comes under DevOps.
This is DevOps.
This is not a backend.
Rarely do you have to do this.
Unless you're a very ambitious employee,
you can do it,
## [67:30]
but you know,
this is DevOps.
The DevOps team will handle this.
Rarely do you touch any of these files.
You explain to the DevOps team,
you know,
this is our final binary that you need to run.
They create a Docker files for it.
They create,
you know,
everything else including this for it.
This isn't expected,
but you know,
great knowledge to have.
If you want to grow,
if you want to have DevOps for you,
generally want to be full stack.
Okay.
Okay.
Let's see this.
Scaled object named judge zero worker.
Namespace redis test deployment name redis node.
Let's look at this deployment.
Why is this not used anywhere else?
Let's see.
Minimum replica account,
maximum replica account,
scaled ref.
## [68:00]
So there you go,
judge zero worker deployment.
The question is,
what is the triggers type redis,
metadata redis host,
judge zero should be the name of a judge zero worker queue.
Okay.
We will have to check this list length hundred.
What does this mean?
When does it scale up or scale down?
In case you are here,
does it mean if there are a hundred,
then we'll have two,
that we'll have three nodes.
We'll have four nodes or does it mean something else?
Let's open check.
Is NFT,
which NFT is going to dominate the summer?
I have no idea.
Very,
what is Miladi?
What would be the resource requirements for next year's application?
## [68:30]
The next application shouldn't be too difficult.
You have,
you know,
when you have a key rate limits to make sure people are not spamming,
have simple DDoS protection,
simple next year's server,
you know,
simple,
maybe four CPU machine.
That's probably a little too much as well.
Should be able to handle it.
Maybe 80 CPUs if you have a context,
but that's it.
That's all you need for the next year's application.
How to auto scale manually.
The one you explained is stateful pods,
how to auto scale manually,
how to auto scale manually.
What does that mean?
Does deleting a namespace delete everything inside?
I don't know.
Let's see.
Let's find out.
kubectl get namespace.
## [69:00]
kubectl create namespace test.
Let's change the context to be.
Can we get the AWS bill?
Like how much bill?
Sorry,
one second.
Let me just finish this first.
kubectl get pods.
Create.
Let's create an next image.
kubectl get pods.
I have one pod running over here.
Let's set the context back to be the default namespace.
Okay.
kubectl get pods.
Now let's delete namespace test.
## [69:30]
Namespace is deleted.
Even I'm curious.
Looking at this,
it seems like it would delete everything inside,
but let's see.
I have a banking application such as Paytm
and we use horizontal.
One second.
Yeah, I think that pod is that, right?
Yeah.
Yeah.
It seems like it does clean everything.
Can we get the full version of AWS?
Like how much bill for which EC2,
for which day hour debug,
how much cost unwanted bill?
AWS bills are usually very big,
but you know,
they give you,
you can drill down as much as possible.
I don't know if you can drill down.
Yeah.
This machine was on from this point to this point.
And hence your bill is this much.
## [70:00]
You usually trust them if I'm being honest.
Yeah.
As long as you know,
it is in some reasonable range.
You just trust them.
I'm sure there's a way to drill down and see,
this server started at this point.
And at this point,
hence, you know,
you charge this much.
I have never tried it.
I don't know this.
I don't know how detailed the AWS bill is.
Usually you just trust them.
Or I just trust them, I guess.
So does company.
So do a lot of companies.
If I have a banking application such as Paytm
and use horizontal auto scaling,
but the customer couldn't complete the transaction
due to some reason.
And simultaneously,
there is someone else does their transaction.
And that is completed.
My cluster goes down.
What will happen if the transaction will be stored
## [70:30]
in the PVC of the Postgres?
If I have a banking application like Paytm,
which is horizontal auto scaling,
but the customer couldn't complete the transaction
due to some reason.
They were sending a transaction,
some reason couldn't complete.
And simultaneously,
someone else does the transaction.
Okay.
Will that,
and that is completed.
Okay.
And my cluster goes down.
What will happen to the transaction?
Will it be stored in the PVC of the Postgres?
Yes, it will be.
So, again, this isn't Kubernetes.
Oh, sorry.
I want to open Brave.
This isn't a Kubernetes specific problem.
## [71:00]
Even if you have a simple node,
which is connected to,
let's say, you know,
a database,
and you know, someone came,
sent a request,
and the node went down for some reason.
If this database request had succeeded,
then irrespective of if the node is down,
the thing has been,
you know, updated in the database.
But if, you know,
before the transaction reached the database,
the node went down,
then the transaction hasn't reached the database,
and hence, you know,
you cannot see successful on your site.
The third case comes together,
this thing did update in the database,
but then the server went down.
## [71:30]
Now the user has made the transaction,
yet they have not received,
you know, a confirmation
that the transaction has happened.
That is fine.
Whenever the server comes back up,
they can go to the transaction section,
they will check the database,
and they will see catch up.
My transaction did actually succeed.
That's a brief of what might happen here.
What if authentication is done by one pod,
and it scales down,
how is the state going to be maintained by other pod?
You have stateful authentication,
don't have stateful.
There's a simple answer there.
What if authentication is done by one server?
You know, if you have an auto-scaling group,
an authentication,
I'm assuming you have in-memory authentication.
You store some sort of a cookie here.
So, you know, if the user hits this server,
## [72:00]
they authenticate, they hit this server,
they're not authenticated.
And hence, you know, you should never have
in-memory auth, you know.
A single server should not be the only person
that's able to decode a cookie.
Every server should be able to do it.
Same for pods.
You should have,
if you do want to store,
you know, cookies somewhere,
you can store them in Redis.
Or, you know, just use JWTs,
which are completely stateless.
You don't need any of this.
The first server can issue the JWT,
and the next server can just,
you know, decode the JWT
without there being any state.
Generally, don't do stateful authentication.
All right, wish to have more questions.
All right, combine all my PRs on CMSHS.
## [72:30]
Let's see.
We can put a number, sir.
This should be increased.
Maybe the PRs are big, let's see.
Share the game.
This is actually a good one.
This probably was the one that
caught my eye.
And these are all of yours.
Oh, you already heard some before.
This one is good.
Yeah.
This is not bad.
Decent.
There's no, other than the link PR is not great.
I'm just giving feedback here.
I mean, of course, it's decent enough.
I know you can code.
Of course, there's a decent piece
## [73:00]
company looking for, you know,
some sort of an engineer.
These are mild green flags.
Nothing too ambitious here.
Hardware, what is an ambitious PR?
Good question.
You know, like this thing was a great PR to pick up.
I say, the one that Sujith is doing right now.
You know, Kubernetes,
the Ops files or something like this.
Merging the JudgeZero server.
Basically, you know,
something that requires a lot of context gathering,
but it requires you to dive a little bit deep into the code.
Your chess PR is like that.
The rest of them are slightly, you know, simpler.
So don't even worry about simple PRs.
The number doesn't matter.
You know, have good big PRs.
Okay, questions.
Is it a good practice to run Node.js process
using cluster module inside a pod for better resource utilization?
## [73:30]
You can, or, you know, just increase the number of replicas
and have a service in front.
You can still use cluster module, but either is fine.
I would not use the cluster module.
I would just increase the number of replicas
you get the same performance, right?
Does replicate use an HPA for every user?
And also for every user, you know,
they probably have, you know,
some autoscaler could be an HPA could be something else
that probably does autoscale up.
But not per user.
You know, if there are a hundred people
who are currently on replicas,
they have a hundred pods running.
If a thousand people come,
then you know, of course,
they have to scale up the number of pods.
That is why, you know,
everyone visits replicas together.
They're not able to suddenly scale up so much
because they probably need to provision more nodes
## [74:00]
on which the new pods run.
It does specify resource limits
that are not done in the HPA.
That is done at the deployment level
or, you know, container level.
When you're defining the container,
you say you are at max allowed 0.5 CPUs.
Can you somehow run Prometheus and Graphite inside?
You can.
Prometheus has this Prometheus controller.
What's it called?
Prometheus search for Prometheus inside Kubernetes.
A bunch of YAMLs you have to,
you know, apply and you're good to go.
You get full service discovery.
Basically, the thing that you have to do manually,
you can do a few commands in Kubernetes.
You can get logs or metrics from all of your pods.
## [74:30]
We will probably cover that.
We will most probably cover that, you know,
in an offline video.
Just out of curiosity,
how difficult is it to build something like Kubernetes?
And how does Kubernetes make money?
Building something like Kubernetes is pretty difficult.
It has a lot of these things they've thought of, right?
If you compare this to Docker Swarm,
Swarm does not have a concept of services.
Everything is open by default.
They have consciously taken so many decisions
to, you know, run it a certain way.
So, you know, services, PVCs, PV,
have these aggregations.
So, you know, there are people who are creating
these specifications and eventually implement it.
It's very hard to do.
Very hard to do.
I don't think they'll be,
unless a company like Facebook comes and builds
a competitor, it's very hard to build
a container orchestration that competes with Kubernetes.
## [75:00]
How do they make money?
How does Flutter make money?
How does React make money?
They don't, you know.
Of course, Google sponsors it,
or someone else will sponsor the foundation
that will pay the employees that are working.
But there's no business model behind it.
Most employees spin out of Kubernetes,
create their own companies, you know.
It's a property of companies.
You have so much knowledge,
you can build on top of Kubernetes.
Build businesses and make money.
But as an employee, you just get paid.
And Google was the,
used to fund it initially.
I don't know.
I don't think Google fund it anymore.
Whatever foundation does have a lot of money.
Can we release a video
where you deploy all code head projects
to Kubernetes on a single repo?
Exactly.
Yes, we will.
Glad you asked, but we will, yes.
Okay, my message template.
Hi, I have experience in...
## [75:30]
No, so...
Let me stop sharing.
Let me quickly open Notion here.
All right.
Screen share.
So I would change this a lot.
Very generic message.
Feels very spammy.
Hi Burn and Do.
Great work with...
Let's say this person is building,
## [76:00]
you know, whatever.
Let's say we go to dev.
Let's say they'll be trying to build this.
Most VC companies are building some AI version of this.
Great work with this thing.
Yeah.
You know, I recently came...
All of these are startups.
I see companies.
You know, they are looking for curious people
who are helping them out.
Giving them some feedback.
Something extra gets out.
So you will just look at my product.
This is as generic as it gets though.
I don't know.
I don't know.
You can have video0.dev
Have been building...
## [76:30]
I've worked on similar systems in the past.
Past.
In fact, open sourced
a similar...
Similar project here.
You know, you need to have some project that does build something.
You don't have to build a complete video.
Some simple chat box that spits out some website.
Peak curiosity on that person.
I saw that you guys are working on a tailwind integration.
## [77:00]
And wanted to check if I can help contribute to it.
I'm open to full-time roles.
But can also help with one of projects if you're...
If it interests you.
Could you accept my email of no need for this?
Because this doesn't help at all.
If they have to reply, they will.
If not, that's fine.
So basically, this is what you...
You know, this is a buddy application.
What does that guy...
Why would that guy be interested?
This is exactly a decent one.
## [77:30]
Immediately have the call to action here.
No sign up anything.
Just immediately let the user interview.
And yeah, this one also gives no context.
Try to build something similar to this.
What they're building.
Maybe even copy the UI of it.
If you know, their website looks like this.
Create a very similar UI.
User comes immediately.
Most of these are AI companies that...
The landing page for them looks like this.
Some of them build websites.
Some of them build images.
Some of them build agents.
So you know, just create a similar website where the user comes.
And you know, puts in a prompt.
Gets out whatever they need.
Enough curiosity.
Either way, give them some feedback.
Give them open source.
You know, give them feedback after reading their code.
Otherwise, you just give them feedback.
You know, I was recently trying a variation of this with the recent open AI model.
## [78:00]
And found some interesting results.
And then just post a UI to whatever you found.
Things like these.
What is it doing in our niche that I can, you know, that can help me out.
Basically, what is the other thing that you sent?
## [78:30]
After accepting the collection.
I'm super impressed.
That you thought it was.
How?
I would love to join the team.
It was a little aggressive initially.
I want to have a similar problem.
I would love to join the team.
My open source contributions.
These contributions need to be some project.
If you contribute to, you know, whatever.
Any library that you know for a fact these guys are using.
That's a much bigger signal than these.
I don't think these help at all in, you know, applying to a YC company.
Let's see.
Can you share some open source web 3 repos similar to decentralized 5 that you will?
So you contribute to those with this knowledge.
## [79:00]
Most smart contracts are open source.
If you go to Drift Protocol, GitHub, you can go to OpenZeppelin GitHub.
Although it'll be very hard to contribute here.
But, you know, you'll find some front-ends here.
Some CLIs here.
Third Web, GitHub.
All of their code is open source.
So you'll find some front-end repositories here as well.
But you have a bunch of contracts and contract libraries as well.
Yeah, these guys are pretty good if you want to get into ETH specifically.
You know, they've built almost every abstraction on top of ETH.
So, yeah, worst case, you learn something new.
This is a, you know, DEX, Perth, on-chain.
So, you know, I don't know, very hard for you to contribute here.
## [79:30]
Maybe, I don't know.
But they probably have clients, you know, for the protocol.
There is a client that exists somewhere that's in TypeScript or JavaScript.
You can read through that.
Why was there V1 protocol in TypeScript?
That sounds weird.
Probably the SDK is in TypeScript.
The programs are in Rust again.
So, yeah.
Yeah.
So, these are two.
Third Web is probably a good one.
You'll find like a variety of projects there.
Good questions, good questions.
But, yeah.
So, in my case, two red flags.
One is not red flags.
You get the idea.
One is to contribute a little bit more, you know.
Look at the other people.
So, look at that lawyer's notion, if you've not seen already.
You know, who was a lawyer?
Who?
I had like 8, 9 PRs.
All of them were pretty good.
So, I'll come to this.
## [80:00]
So, one is that.
Two, if you're applying to VC companies, you know,
these contributions won't help them.
So, you know, find something like you contribute there.
Or, you know, some other.
There are a lot of open source AI libraries today.
Now, I'll go there.
All right.
Lastly, could you explain this part?
I'll just go there actually.
Let's see.
Red is secret.
Username, password.
Application server.
Which starts.
This image.
PBs, PVCs.
Postgres.
## [80:30]
Volume mount.
That looks right.
Should you be.
How do you pass a secret?
Are these started without any usernames and password?
Have you tried this?
Does this work?
The Postgres image, I think, requires, you know,
some sort of environment variable.
Either way, it's fine.
I'll try.
Okay.
That looks fine.
Expose the application looks fine.
This is a load balancer.
That was quick too.
If you did it today, it's pretty quick.
Service.
This is for.
DB service.
## [81:00]
Sounds good.
This is for.
Your zero service.
Sounds good.
And this is for.
Deployment service.
For this for.
API server deployment.
Looks good.
worker deployment.
That looks good.
Three replicas.
Name.
Host path.
And.
Config map and.
Needs to have this in the host.
I don't know if you need this in the host.
It might not work if you have this in the host, right?
Because these could be scheduled on different workers.
Probably needs to be other position volume.
## [81:30]
Where all the problems are stored.
So we can eventually seed them over there.
From GitHub.
Somehow directly push them from GitHub to there.
So this can probably be another PV.
Config map.
Deployment.
For Redis.
Service.
For Redis.
HPA.
For judge zero.
Now this.
Looks bad.
This looks wrong, right?
So why did you have the metric on the top then?
Where are you using this?
Name.
## [82:00]
Trigger authentication.
Are you still in chat?
Are you here?
No, you're not.
All right.
Let's see.
This looks wrong.
The worker auto scale.
But let me know if that's not the case.
If the length is a trigger.
List length is a trigger to scale the pods.
If there are more than a hundred items.
In the list, then HPA auto scales it.
Got off ref from here.
As in key.doc.
It says average target value.
Kind of confusing.
How do you convert crypto to cache?
You DM me, sir.
I don't know.
It's very hard now.
I think.
## [82:30]
The blocking back counts just don't.
You know.
Move to the bandwidth there.
Secondly.
If someone pays you back crypto in Web3.
And even before it gets stored in my.
Database.
My Node app goes down.
How can I keep back out the payment?
Great question.
This problem remains the same.
Even if it's a Web2 system like Razorpay.
Where if someone pays a bank.
And the bank system goes down.
You keep pulling, right?
You keep checking on the blockchain.
Has this request happened?
Has this request happened?
You actually index the blockchain.
You don't even, you know.
Your Node server is not constantly checking.
Your transaction transaction.
Your Node server is indexing the blockchain.
Every block that comes on the blockchain.
It's trying to get a transaction.
Is there any transaction that I'm interested in?
And then if it goes down.
It's fine.
## [83:00]
It'll come back up after an hour.
It'll start to repole the blocks on the blockchain.
Where it left off initially.
So, you know.
That is how you get decentralized payments.
In a centralized database.
By indexing the blockchain.
You know.
And not by hitting.
Is it we are ambitious?
Let's see.
This is very good.
This is very good.
You know.
I mean.
This is very good.
Because I have.
You know.
I don't do mobile app development.
This might be an impressive mobile company.
Maybe it does.
I don't know.
But yeah.
It's very good for me.
But will it impress a mobile company?
Depends on how you've written the code.
Things like these.
Is this very basic DevOps?
Isn't DevOps quite small?
DevOps is quite small.
There are a lot of other things here.
We haven't discussed.
You know.
## [83:30]
Authentication.
Authorization.
How can you.
You know.
People not reach your systems.
There are 10 different.
Things built on top of Kubernetes.
A lot of other.
If you have.
If you've heard of Caddy.
That lets you do.
You know.
Ingress is slightly better.
Carpenter.
That lets you start nodes automatically.
So you don't.
You know.
Create node pools of your own.
So you can get as complicated as you want.
A lot of times you get this complicated.
Based on a use case.
Let's say you have a use case.
Where you.
You know.
Need nodes to be auto scaled automatically.
Then.
Of course you do.
But you can create your own API resources.
You can create policies.
When an XYZ team is trying to deploy.
They only get.
Every part of this only gets one vCPU.
Overall.
As someone mentioned today.
You know.
## [84:00]
Every namespace.
You can restrict the amount of.
Resources that someone has.
So you can get very fancy.
For a full stack application.
Yeah.
This is more than good enough.
You don't need anything more than.
This may.
I might be speaking a little too early.
But.
Yeah.
As you see here.
You can deploy.
At least.
You know.
Code forces like application.
Which has some synchronous systems.
Some asynchronous systems.
I'm trying to think.
You know.
One of these.
Like.
What all.
Do we use.
And is there something extra.
So the only other thing is.
You know.
We use Helm for deploying.
And not Kubernetes.
And a lot of normal full stack companies.
Like Dukan.
They use Argo CD.
Or GitOps for deploying.
And you know.
Don't deploy directly from the Kubernetes.
From like.
Their main repository.
Their manifest.
And stored in their main repository.
They stored in a different GitHub repository.
## [84:30]
From which they're getting picked up.
By various clusters.
You know.
Using something like Argo CD.
So those are the other things.
That you can do.
Probably should do.
If you're building a simple full stack company.
Then you know.
Have GitOps in there.
If you want to get fancy.
Then of course.
Use Argo CD.
If you really want to work.
You know.
Core Kubernetes.
As you know.
Let's say a company like.
Not Kubernetes.
But not even Docker.
Like Civo is a good example.
If you want to work at Civo.
Then which you know.
Let other people.
Provision Kubernetes clusters for them.
Is when you need to get.
A little bit more lower.
And you know.
Understand a lot of things.
## [85:00]
That we might not have covered.
Yeah that's a brief.
Full stack applications.
More than.
Good enough.
But yeah.
I would call this basic.
I mean.
I call it the full stack.
That's also very basic.
If I'm being honest.
You know.
There's.
You can do a lot more.
But do companies do it?
No.
Unless you really need it.
Kubernetes in itself is you know.
Avoid it as much as possible.
Unless you know.
You've reached a scale.
A bunch of teams.
Where you need you know.
Things like these.
That Kubernetes provides you.
Or you know.
If some.
Sometimes founders just want to get fancy.
Then use it.
Alrighty.
Cool guys.
Last PR.
I'll look at it.
Then I'll call it.
Maybe someone.
Repo.
It seems.
Is previewing the site.
## [85:30]
How are there more conflicts?
There still are a few conflicts.
I don't know why.
I don't think much has been merged.
But could you get rid of this?
This is a decent PR.
I'm sorry.
Yeah.
It's a very big overhead.
To move.
You know.
A normal repo to a normal repo.
So it's much appreciated.
It's a lot of gun to work.
Right?
This specific PR.
So it's not technically.
Very challenging of a problem to solve.
But it's a lot of manual work.
Which is something.
A lot of times.
Companies are looking for.
They are looking for engineers.
Don't need to come.
You know.
This is that company.
No city wants to do this.
It requires a lot of testing.
A lot of you know.
Imports.
Updating.
Imports everywhere.
Making sure you haven't broken anything.
So it's a great PR as an employee.
## [86:00]
You know.
Great thing to swap as well.
You know.
If someone looks at this.
It will be best.
Of course.
Under through it.
It's just moving a bunch of files in various places.
But you also have to test a lot.
So you know.
Yeah.
We'll be basically a pretty good PR.
Alright guys.
Let's call it here.
I will see you guys next week then.
Have a good night.
Thank you for joining.
See you guys next week.
Okay.
Someone asked one question on stake.
Last question then I'll go.
In the context of stake game that you build.
How should we approach building the backend of a multiplayer carom game?
Should we compute the game physics in the backend?
That is a good question.
That is a good question.
Carom game.
## [86:30]
That is a really good question.
You will have to compute physics in the backend.
Can you somehow not do it?
Can you somehow?
So this is similar to pool, right?
I was thinking of making pool.
Pool, carom is exactly the same thing.
You have a lot of physics running.
But as you said.
The server needs to make sure.
Okay.
You know that's the exact path that they did.
But that's very hard to run on the server.
How is it happening then?
I'm curious.
I don't know.
I don't know.
Is there a formula that you can run?
## [87:00]
Probably.
Okay.
So here is the thing.
You don't have to run physics.
Thankfully for carom.
As well as for pool.
This is a much simpler problem.
What is buzzing?
For both carom and pool.
You know.
When the ball is let's say here.
And the user sets it out.
In a certain direction at a certain speed.
Thankfully the obstacles are fairly you know known.
There's a wall here, wall here, wall here, wall here.
Let's say the speed at which they sent this out was 20.
And you know.
The direction is whatever.
30 degrees.
Then.
It will hit here and here and here and here.
## [87:30]
You know.
Let's say it will land here.
So number one.
Assuming there's no friction on the walls.
You can calculate your distance.
That you can calculate.
Okay.
This is going to take 20 meters of distance.
Right?
Now that you know that.
That means it will go in the upward direction.
For you know 20.
Whatever.
Cost.
30 degree.
And it will go in the right direction.
For.
Oh.
This won't.
Never mind.
This won't work.
There are balls.
There are obstacles.
I totally know that.
Hmm.
Given there are obstacles as well.
Yeah.
This is.
I don't know.
Would you just do client side logic thing?
I would assume all the gaming companies that you do carom and pool just do client side logic.
## [88:00]
Unless someone has any better ideas.
Let me open chat.
Is there a way to do this in a non-hackable way?
Can you do.
How can you verify on the server?
Okay.
Indeed.
This is how balls should have gone out.
Okay.
I have no idea.
Let me think over this.
I was thinking of making a pool game.
But there's no library to index blockchains on Solana.
Solana you'll have to run your own like client or you know at the very least a what you call non-voting
non-voting node on which you know you you can deploy a small program that's just listening
## [88:30]
for all of your transactions.
It's not as easy as using a library.
On Ethereum it's much easier.
On Ethereum you can use EtherJS you know or whatever.
EtherRS based on whatever language you're using and you know.
Hit the specific.
Hit the blockchain.
Get the blocks.
Open all the blocks.
Because Ethereum does like 20 transactions or something like that right.
So you can just keep getting block by block.
You can do the same in Ethereum.
Oh sorry Solana.
If you really want to you know get around it very quickly.
You can use a service like Helios that lets you index the blockchain for you.
Just give it a bunch of interested addresses.
Here I'm a user address is you know this XYZ.
Whenever there's a transaction then they'll hit your callbacks.
So you know if you want to.
## [89:00]
Yeah exactly.
You can.
Someone mentioned the same thing as well.
You can use something like Helios.
The problem remains the same.
What if when they're hitting you your node is down.
You have to make sure Helios is retiring.
In case your node is down.
But yeah.
There's a problem with probably.
Backend might give signal for each shot to each player.
And client side updates can be handled.
Might use.
Backend might give signal for.
No this is going to be weird.
But it gives me a good challenging problem to think about.
Okay.
How does the backend of a pool or a Karim game work.
Where you have so many obstacles.
And you know they're not constant obstacles.
The stake program had constant obstacles.
Karim doesn't have constant obstacles.
I'll think about this and you know.
## [89:30]
We'll probably make a video next.
All right guys.
Now we'll call it.
Have a good night.
See you guys next week.
Bye bye.
