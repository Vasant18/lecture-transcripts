# 29.1 | Kubernetes Part 5 (Volumes, PV, PVCs)

## [00:00]
nodes, pods, deployments, and replicasets.
Now, if any one of these is a buzzword to you,
you know, it'll be a little hard for you to follow along.
You might have to go back to the classes
and then come back to this video, feel free to drop off.
Week two, we understood namespaces, ingresses,
two types of ingress controllers,
Nginx and traffic, config maps and secrets.
If you don't understand some of these here, it's fine.
You should be able to follow along.
This is the core of what you should understand for today.
Even if you don't understand a few things here, it's fine.
Specifically, if you don't understand ingresses
and even secrets and content max, you should be fine.
Yeah, only namespaces is something you need to know
before you proceed on today's class.
And lastly, today and tomorrow,
we'll be going through volumes and persistent volumes,
resource management in Kubernetes,
## [00:30]
horizontal pod autoscaling,
maybe even virtual pod autoscaling,
even though it's not used too much.
And lastly, cluster autoscaling.
A brief about these is,
this lets you persist data in Kubernetes.
Kubernetes data is ephemeral.
Ephemeral means just like Docker,
if you stop a Docker container, data goes away.
Similarly, in Kubernetes, it goes away
unless you use persistent volumes.
Resource management means restricting
the amount of CPU a pod can use.
This is very useful if you're trying to build something
like lead code or replete.
Horizontal pod autoscaling,
which means scaling the number of pods that you have
and scaling them down in case traffic goes down.
And lastly, cluster autoscaling.
If you have only two nodes in your cluster,
## [01:00]
how can you increase them
in case you have a lot of pods now?
Lastly, there will be an assignment.
If you have the time,
I would urge you to try this assignment tonight
before tomorrow's class,
because everything that we've learned until now
is decent enough context for you to Google
and try to solve this.
The assignment is,
you know, we have this open source project now
called algorithmic arena.
It's like read code.
So try to deploy this via Kubernetes.
Try to write all the manifest files
that let you run external user code on your machines,
you know, on the computer that you have.
And it autoscales based on some custom metrics,
based on if your lead code website
has a hundred people submitting,
you need a lot of pods.
## [01:30]
If it only has 10 people submitting,
you need less pods.
How can you do?
Scaling based on custom metrics.
This is an interesting experiment to try out yourself
in case you have the time today,
else we'll discuss it tomorrow.
What's left generally in the cohort
are these topics,
maybe a little bit more or less,
I don't know,
few offline topics you can suggest,
we're happy to add them.
And then, you know, we'll go from there.
A lot of these will be covered live,
a lot of these will be covered offline.
But yeah, that's a brief of,
I think what we have left in one to a hundred.
If there's anything else,
just tag me on Discord,
let me know, we'll add it to the list.
With that context, let's have an wait.
Let's get into it.
Today's class,
let's first go through volumes.
Now volumes was supposed to be covered last week,
which is why
it's still part of the old slides right here.
## [02:00]
We have three set of slides for Kubernetes.
There is Kubernetes part one,
Kubernetes part two and Kubernetes part three.
Volumes and persistent volumes
is part of Kubernetes part two,
half of this we did last week,
the other half we're going to cover this week or like today.
Over here, jump over to slide number 18,
where we kick things off with a quick recap
of volumes in Docker.
We've already done volumes in Docker.
If you remember bind amounts,
if you remember general volumes in Docker,
we've already done this once.
We're quickly going to revise this
because this is the foundation of volumes
in Kubernetes as well.
Let's get into it.
## [02:30]
Let's understand /revise volumes in Docker.
The following Docker image runs a Node.js app
that periodically writes to the file system.
I have already deployed a Docker image
and what does it do?
It runs this Node.js code.
If you go to this Node.js code,
it imports the file system library,
it imports the path library.
Here, what is the path library?
Ignore for now, bear with me for two seconds.
Ignore everything over here.
There is a set interval,
which calls a function called
write random data to file on this specific path.
On the slash generated,
the current directory,
slash generated slash random data.txt,
on this location,
## [03:00]
we write some code periodically.
What code do we write?
If you look at the write random data to file function,
what does it do?
It generates some random data,
basically a random string it generates,
and then it just writes it to the file path.
So if you run this code locally,
let me quickly run it.
This is Node.js code.
It's not even like JavaScript code,
not TypeScript code.
So if I quickly go to projects,
create a new project called project three,
and create an index.js file here,
where I paste this code,
and create a generated folder,
where all the file would be put finally,
and run node index.js.
## [03:30]
You'll see every 10 seconds,
it will start to write a file over here
in the generated folder.
Let's wait for one iteration to happen.
Let's wait for it to write some code in there.
It says data has been written to this specific file.
If I go to the generated folder now,
even after exiting the Node.js process,
I can see that there is a random data.txt file.
What does that tell you?
Here we have persistent data.
Even if the Node.js file,
the process stops,
random data.txt exists.
If you look at the contents of random data.txt,
as the name suggests,
it has a lot of random data.
The question is,
will the same thing happen in Docker?
## [04:00]
If, let's say I dockerized this application,
and pushed it onto Docker Hub,
as I said,
I've already done that here,
in 100x devs slash write dash random,
this specific Docker repository,
so if you try to run this locally,
do you think the newly generated file will persist,
or do you think,
if this is my Mac machine,
which has the container running,
the final file will be created somewhere in this container,
random file.txt,
and if the container ever dies,
the file will die with it.
## [04:30]
What do you think happens?
The file dies with it.
We have tried this many times.
If you start a MongoDB container locally,
if you destroy the MongoDB container,
all the data inside dies as well.
If you restart the container,
you will have to start a fetch,
unless you attach this to a volume.
That was the concept of volumes in Docker.
When you're starting a container,
if you want data to persist,
you should take a folder over here,
for example,
let's say slash etc slash generated,
and you should mount this folder,
either to a volume,
or to a folder on your local machine,
## [05:00]
slash akirat slash projects slash generated.
This folder in this container is mounted to this folder on my Mac machine.
So if there is a file that's generated here,
random file.txt,
it will reach here as well.
Even if the container dies,
the file remains on my Mac machine.
Let's try this experiment out really quickly.
What is the Docker container called?
It's called 100xdev slash write-random.
You can try this on your side as well.
It's just a containerized version of this Node.js application
that takes some random text and puts it in a file path.
What is the file path?
The current directory slash generated slash random text.randomfile.txt.
## [05:30]
If I run the command docker run 100xdev slash write-random,
it says docker is not running.
So let me start Docker locally on my machine.
Now Docker is running.
Let me try that one more time.
When I run this,
it says Node.js app is currently writing to the file.
If I open another terminal and do a docker ps,
it shows me if this specific container is now running on my machine.
If I try to go inside this container,
how do you go inside a container?
docker exec dash id,
the container id slash bin slash bash.
If I go inside the container
and go to the generated folder here,
I can see random file.txt.
## [06:00]
I can see random data.txt,
but it exists in the container runtime somewhere.
It's present in some docker container runtime.
It's not part of my Mac.
It is part of my Mac machine,
but it will get cleared
when I delete my docker container.
If you look back at the,
this thing here,
whatever is present in the generated folder,
unless I mount it to a volume,
which I haven't right now,
when the container dies,
this data dies with it.
So if I exit out of this container,
or you know,
let's say run the command
docker kill container,
this container has died
and the generated folder died with it.
How can I mount a folder
## [06:30]
on my Mac machine
to the container?
How can I do?
This,
yeah,
this slash atc slash generated
should be mounted
to a folder on Hakijat's machine,
slash Hakijat's project slash generated.
The answer is by using something called,
there are two ways to do this.
You can either create
a docker volume and do it,
which you know,
go back to the docker classes
we've discussed this,
or you can create a bind mount,
which also we have discussed.
You can bind it to a folder
on your machine
as long as the docker container
is mounted to that volume.
You can mount
two separate docker containers
to the same volume.
They can both read and write data
from the same volume
## [07:00]
or the same folder
on your Mac machine.
This volume is a docker concept.
You can create a docker volume
which exists even if you kill
both the docker containers,
this volume will remain.
Or if you don't want
to use docker volumes,
you can mount this directly
on your own Mac machine
or Linux machine.
Let's try both of them
if you want to
or you can just try
a single one as well.
Bind mounts,
how do you run docker now?
When you're running docker,
you don't simply run
docker run 100x devs
slash write random.
You run your docker run
and one argument you give
dash v which is a volume.
You have this folder
on Harkeerat's machine
slash user slash harkeerating
## [07:30]
slash project slash netx
slash mount
should be mounted
to this folder
on the docker container.
On the docker container,
where are files being written?
They are being written
to slash user slash source
slash app slash generated.
Harkeerat,
how do you know this folder?
How do you know
it is being stored here?
I wrote it in my docker file.
When I was containerizing
the application,
I made the working directory
this, which is why
I know all the generated files
will be present over here.
Let me create this folder locally.
Projects slash 100x slash mount
or I can create another folder.
Let's say call it
week 28 mount
and then I can mount this folder
## [08:00]
docker run dash v
to slash user slash app
slash
slash user slash source
slash app slash
generated
and then 100x devs
slash write random.
What am I doing?
I'm not simply doing
docker run this.
I don't want this
to just run.
I want this to run.
I also want
here when this is running,
all the data that is stored here
should be the same
as the data stored here.
This folder
is mounted
to this folder
inside the container.
If I press enter now
and let it run for a while,
now this data,
## [08:30]
whatever is being written
to this folder
inside the container
will also exist in
this folder
outside the container.
If I go to this
freshly created folder,
you will see it now
has a random data.txt file.
If I catch this,
it has some random data inside.
This random data
is the same data
that's in this file.
It just got overridden.
Let's see if the contents changed
and the contents did change.
Now the contents will remain
the same until it gets
rewritten again
and now this changed as well.
That's how you persist data
in Docker
and Kubernetes is very similar.
Let's kill this Docker container
and get to Kubernetes next.
Okay.
Okay.
We understand how to persist data
in Docker.
## [09:00]
How can you persist data
in Kubernetes?
And the answer is the same.
Kubernetes also has
the concept of volumes
which let you persist data
even if your pods die.
In Kubernetes,
a volume is a directory
possibly with some data in it
which is accessible to a container
as the part of its file system.
Here also,
this folder on my main machine
was accessible to the container
as its own file system.
Same thing can happen in Kubernetes.
Kubernetes supports
a wide variety of volume types
such as empty dir,
persistent volume claim,
secrets, config maps and others.
We'll understand
what these various types are.
Although,
from last week,
you might remember
we did do a little bit of volumes
## [09:30]
when it comes to secrets.
We were able to create
a secret .env
and we were able to mount
that as a volume
on a Node.js container
if you remember this from last week.
The same thing you can do
in config maps.
Today we will discuss
what is empty dir
and what are persistent volumes
and persistent volume claims.
Why do you need a volume?
If there are a few reasons.
The biggest reason
you can think of now
is if you want to start
a database
inside a Kubernetes cluster,
you need a volume.
If the pod dies,
you need the data
to be persisted somewhere.
That was our most common use case
in Docker as well.
Whenever we wanted to start
Redis, Kafka
or even Postgres or MongoDB,
we attached it to a volume
so data persists.
Similarly,
if you want data to persist
specifically for use cases
## [10:00]
like these,
like a database,
you need a Kubernetes volume.
But what are the other use cases?
Other use cases might be
if two containers
in the same pod
want to share the file system.
If you remember a little bit,
if this is a deployment file
that you have created
or if this is a pod file
that you create,
a single pod can run
multiple containers.
Here I have just written
a single container.
In fact,
here I have written two containers.
Container number one
and container number two.
You can have
two different containers
running in the same
Kubernetes pod.
but they can't share
their file system.
This is one Docker container.
## [10:30]
This is another Docker container.
If I start
two different Docker containers here,
let's say run
and then docker run
100x dev slash run two,
both of them can't really
talk to each other
or like share file system
unless of course
you attach them by volumes, right?
This will have its own
file system.
This will persist its own data.
This will have its own file system.
This will persist its own data.
And hence,
if you want both of them
in Kubernetes,
not in Docker,
in Kubernetes to share data,
that is one use case
where you might want to use
this concept of volumes.
If you want to create a database
that persists data
even when the container
already starts.
Your node only goes down.
Your full Kubernetes cluster
## [11:00]
goes down.
In either one of these cases,
you might want to persist
your database somewhere else.
Yeah, even if,
let's say Amazon as a company
goes down tomorrow,
AWS goes down,
you hopefully have persisted
your data in Google Cloud
somewhere or, you know,
your own file storage somewhere.
So, persistent volumes,
this other concept
that we'll be learning about
very soon,
exists outside
your Kubernetes cluster.
If your Kubernetes cluster
has three nodes,
you can persist data
in one of these nodes as well.
Here, I will just put this
extra data that I want to persist
somewhere on this node,
but ideally you store it
outside your cluster
so that even if the pod
goes down,
this data is still there.
## [11:30]
Even if a node goes down,
this data is still there.
Even if all three nodes go down,
you go to a different
cloud provider,
you go to Google Cloud,
you start a Kubernetes cluster there,
you mount this volume over here.
Now, if wherever you have
this persistent volume
goes down,
if you had this persistent volume
in AWS and then AWS goes down,
then of course,
you will lose data.
So, for this you have,
you know,
you take daily backups
of this specific database
in your own,
let's say you have a machine
over here in your data center,
you back it up
over there,
things like these,
especially if you're building
something like,
you know,
RazorPay,
let's say,
for a bank,
you need to be sure,
even if Amazon as a company
goes down,
even if there is an attack
on all data centers
of Amazon and you know,
there's a disaster
that happens everywhere.
## [12:00]
Your data is persisted
somewhere else,
else of course it will get lost.
There's no magical place
where you can store data.
It is on servers only.
You just try to make sure
it's replicated in various places
so that if this does go down,
where you're storing data,
then you know,
you have it replicated
someplace else.
But pods are very,
you know,
stateless.
They're supposed to be stateless.
The best architectures
if they die,
it's fine,
you start another one,
you connect it to the place
that actually stores the state.
So second use case,
if you want to persist,
if you want to create a database
inside a Kubernetes cluster,
you need an external volume
so that even if any one
## [12:30]
of these goes down,
you have data stored outside.
And what is the third use case?
If your pod just needs
some extra space
during execution,
if you want,
can this pod is going
to backup images,
let's say,
then you might want to
store those images
outside this container
or in a different
persistent volume
that is storing
all of these images
somewhere.
If you have restrictions
on how much data
a pod can store,
you can store
the extra data outside,
you need a volume,
an external store
to put the data over there.
What are the types of volumes?
I think there are more types,
these are the most common ones.
Ephemeral volumes,
temporary volumes
that can be shared
amongst various containers.
When the pod dies,
the volume dies with it.
The first category here,
## [13:00]
you are saying here,
I just need some
ephemeral volume only.
What is the word
ephemeral means?
It means temporary.
I just need some
temporary volume.
If I start two containers,
both the containers
should use this.
If the pod dies,
then okay,
kill the ephemeral volume with it.
What is the use case of it?
If two pods want to
store data,
or sorry,
this container has its own file system,
this container has its own file system.
If they want to share data,
you can create an ephemeral volume
and you can be like,
both of you put data here.
This is how you can
share data amongst each other.
That's what an ephemeral volume is.
Last week we did
config maps and secrets,
which were also mounted
## [13:30]
onto a container.
If you started a pod,
you can mount a config map
or a secret there.
If the pod dies,
the secret doesn't die,
but that volume dies.
You no longer have the secret
mounted on that pod
if the pod dies.
Empty dir
is the important one
that lets you do this.
If you are starting two containers
and you create an empty dir volume,
what kind of volume do you create?
Empty dir,
which means it is an empty directory
that is started in this pod.
All containers can use,
talk to it,
and when the pod dies,
the empty dir volume dies with it.
These are ephemeral volumes,
temporary volumes.
What are persistent volumes
on the other side?
As the name suggests,
this thing,
## [14:00]
not even this,
this thing.
If you have data persisted
either outside your cluster
or even inside your cluster,
you can persist it on
a node, let's say.
That is a persistent volume.
Even if the pod dies,
the data still persists.
A persistent volume
is a piece of storage
in the cluster
or even outside the cluster
that has been provisioned
by an administrator
or dynamically provisioned
using a storage class.
This cluster,
this storage that you see
might have to be created
by a DevOps admin
of your company.
These nodes
are created by a DevOps admin.
If I go to Walter
and create a new Kubernetes cluster,
## [14:30]
you know,
there are teams
whose sole job is to make sure
is this cluster big enough?
Do we need another Kubernetes cluster?
They are provisioning resources
for you
and the same team
would provision,
you know,
we need a new database.
Let me provision
a new file system
somewhere that they can use.
So,
a persistent volume
is a piece of storage
in the cluster
that has been provisioned
by an administrator
just like we provision
Kubernetes nodes,
you can provision
a file system.
It is a resource
in the cluster
just like a node
in the cluster resource.
It is a resource
just like this node 1,
node 2,
node 3 are resources
that developers
can use to deploy pods.
These volumes
are also not this,
## [15:00]
but these volumes
are also resources
that developers
can then try to use
and be like,
I need some file system.
Is there some file system present?
And if there is,
they'll get access
to that resource.
Persistent volumes
are volume plugins
just like volumes
but have a lifecycle
independent of any pod
that uses a persistent volume.
If a pod uses
a persistent volume,
the lifecycle
of this persistent volume
is bigger than
the lifecycle of this pod.
Even if the pod dies,
the persistent volume stays.
This API object,
persistent volume
is an API object.
What is an API object,
Tarkirap?
This is like deployment
## [15:30]
is an API object.
You can create a deployment,
you can create a pod,
you can create a service,
you can create
what's called
a persistent volume
and a persistent volume claim.
These are two jargons
that we need to learn about next.
Persistent volume
and persistent volume claim.
Very closely related.
Let me quickly read through
PVCs or persistent volume claims.
But first,
let's do a very basic
ephemeral volume experiment.
Then we'll understand
what PVCs are.
A persistent volume claim
is a request
for the storage by a user.
It is similar to a pod.
Pods consume node resources
and PVCs consume PV resources.
So this is a pod
## [16:00]
where you would not
directly get a persistent volume.
Here I want this persistent volume.
You would create a PVC,
a persistent volume claim.
Here I want to claim
a persistent volume.
This is what the flow looks like.
You are a company,
you created a Kubernetes cluster.
The DevOps person on your team
created three nodes.
One of them is a master node,
two of them are worker nodes.
Worker node one,
worker node two
and then a master node.
Then you are the developer,
you deployed one application over there,
your backend application.
This is your backend application pod.
And then you're like,
I also need to deploy a database.
## [16:30]
So what will you do?
You will first ask the administrator
to create a persistent volume.
I repeat,
just like the administrator
created node one,
node two and node three,
they will create a persistent volume.
How do you create a persistent volume?
We will see very soon.
All cloud providers
have the concept of storage
that you can use
or you can create
your own network file system.
We'll understand both of these very soon.
How can you create
your persistent volume?
Is this stored in AWS?
Yes.
Every cloud provider
lets you do persistent volumes or storage.
You can get to any one of these.
You can use or create
a persistent volume
in any one of these.
Let's see I created it in AWS.
I created a 20 GB
persistent volume in AWS.
## [17:00]
A pod hasn't started yet.
A pod hasn't started yet.
This hasn't been attached to this yet.
Just,
this hasn't been attached to this yet.
Just a persistent volume
has been created.
Just how nodes were created.
And now,
before the pod starts,
before the pod starts,
the developer would be like,
persistent volume claim.
They would create
another API object called
PVC,
which states,
here I want,
I want 10 GB of space,
let's say.
The developer would first create a PVC.
## [17:30]
This PVC would find,
here are there any available PVs?
Are there any available
persistent volumes right now
that I can attach to,
that have this constraints,
that have space more than 10 GB available?
And if there is,
then this persistent volume claim
would attach to this persistent volume
after which the developer can
create a pod
that is mounted to this
persistent volume claim.
So what are the steps
if you ever want to have
persistent volume in Kubernetes?
You first have to ask the administrator
or yourself,
if you're the developer,
create a persistent volume.
Now what are popular
persistent volumes available?
NFS is one,
networked file storage,
## [18:00]
if you've heard of it,
it's a protocol
that you can deploy yourself.
If you've ever had a NAS machine
where you put all of your,
you know,
files or videos,
that's another common way
to store data somewhere,
backup data somewhere.
Networked file system,
as the name suggests,
is a file system
that's present somewhere else,
but can somehow be mounted
on a pod.
So NFS is one,
elastic block storage
is something AWS provides you,
Volta also provides you
some block storage,
I forgot the name.
If you go over here,
you'll see cloud storage,
block storage and object storage.
So this block storage over here
pretty much gives you a same thing.
You can create a networked
persistent volume
## [18:30]
and after you've done that,
after you've created this
and written the manifest for it.
For example,
here I've written a manifest.
We'll read through this very soon
if you don't understand it,
it's fine.
But first you create
this persistent volume,
then the developer
creates a PVC.
They create this persistent volume claim.
Kubernetes finds out
what is the best place
for me to attach.
Is there another,
there might be another
file system over here.
So it'll decide,
should I attach to this guy
or this guy or the third guy?
It'll attach or bind itself
to a PV.
A PVC will bind itself to a PV.
And then in your final pod,
## [19:00]
I repeat,
if you look at
pod.yaml here,
you can be like,
hey, I want to attach
to a PVC.
I want to attach
to a persistent volume claim.
The pod doesn't directly say,
give me this AWS 20 GB split.
No.
The pod says,
give me a,
I want to claim 10 GB.
Let me know where it exists.
And then Kubernetes finds
the best volume
that is available,
mounts the PVC to the PV,
and then you can
mount yourself to the PVC.
Why is this done?
Why is this so difficult?
It's just,
there are a few reasons,
right?
You don't,
volumes can be very,
everyone can have
## [19:30]
different resource requirements.
You might have,
you know,
another developer
who might want
100 GB of resource,
another developer
who might want,
you know,
30 GB of resource,
let's say so on and so forth.
You don't want
the application developer.
I repeat,
if you are an engineer
in a company,
full stack engineer.
Do you really need
the full stack engineer
to worry about,
yeah,
let me first provision
something in
elastic block storage
in AWS.
Let me understand
what elastic block storage is.
Let me go there.
Let me attach it
to over here.
No.
The developer
just needs to worry
about creating
a persistent volume claim.
Yeah,
I want to claim something,
please create it.
And then,
whenever they're creating
the pod,
they can mount it
over here.
The developer
shouldn't worry
about provisioning resources.
## [20:00]
They shouldn't be the one
creating an AWS block storage.
Which is why
if you keep these concepts
separate,
the application developer
can simply worry about
that's fine.
I want 10 GB.
Doesn't matter if it comes
from AWS,
doesn't matter if it comes
from someplace else.
This also has 30 GB.
So I can mount here as well.
I don't mind.
Or here as well.
Totally fine.
As long as I get 10 GB
of resources,
I'm good.
That is what the
application developer
needs to worry about.
Creating a pod
and creating a PVC.
Creating the persistent volume
should be on a different
diagram.
Whatever these guys
are called.
Administrators of resources,
resource administrator,
cloud administrator
of your company.
That's a brief.
We'll again be writing
this very soon.
And you know,
understanding what
PVs and PVCs are.
## [20:30]
Before that,
let's quickly do
ephemeral volumes.
Ephemeral as the name
suggests means temporary.
If you want a use case
like this,
where you start two containers
that can share data
amongst them,
you will have to create
what's called
a ephemeral volume.
The specific type
of volume that you create,
if you look at this
very long file over here,
is an empty dir
volume.
Empty dir volume
means I will start
with the pod,
but when the pod dies
I will dive with it as well.
Before that,
do we remember this
from last week?
Okay.
Let's look at this
specific deployment
and let's try to
understand what's
happening here.
If you want to try
## [21:00]
this out yourself,
feel free to.
You will also first
have to of course
create a Kubernetes
cluster,
so let's quickly do that.
You can start one
locally as well
using Minikube
or Kind,
but you will face
some problems
eventually when we reach
what else are we
doing today?
Whatever we're doing
after this,
I totally forgot.
Let's see,
Kubernetes 3
really quickly.
Scaling.
When we reach
horizontal pod accelerators,
yes,
you will face
some issues
over there.
So yeah,
feel free to just
get a cloud
Kubernetes cluster.
I'm going to do
the same.
I'm getting it
on Walter.
Easy,
straightforward
and free
for $200.
## [21:30]
You've done this
many times
not explaining it,
but I'm creating
a Kubernetes cluster,
giving it a name,
selecting a location
where I want to
start it,
and then giving
the node group
a name as well.
This will also
come in handy
eventually when we
reach node autoscaling.
For now,
I'm just starting
two nodes
and deploying this.
This will start
a Kubernetes cluster.
This is the
admin of that
company that I was
saying,
DevOps admin
creating the
Kubernetes cluster.
The first part
is done.
Again,
in a big company
it will be done
by the DevOps
admin and not
by a full stack
engineer.
Full stack
engineer only
needs to worry
about the
pod manifest
file.
They just
need to worry
about this
file right
here,
creating this
file.
The cluster
is created
by someone
else.
Let's wait
for this
cluster
## [22:00]
to start.
You have
five minutes
so feel free
to.
If you want
to get
access to
one really
quickly.
If you want
to try it
locally,
what are the
steps?
First,
install KIND
on your
machine.
KIND stands
for Kubernetes
inside Docker
and then
KIND
create cluster
will create
a fresh
Kubernetes
cluster
for you
locally.
That works
as well.
If you
do this,
you can
just run
the same
commands
that I'm
running
and create
resources
on your
local
Kubernetes
cluster.
feel free
to choose
whichever.
Just have
one ready
in the next
two minutes
which is
usually the
time it
takes for
one to
come up
here on
Vulture
as well.
It's still
pending so
## [22:30]
we will
wait.
While we
wait,
let me
quickly take
you through
this
manifest
file.
It looks
very complicated
because
it has
some extra
things.
Bear with
me for
a second.
Let's
see what
it says.
There we
go.
It says
I want
to create
a
deployment.
KIND
is
deployment.
This is
the name
that I
want to
give to
just one
replica.
With
this
selector
whenever
the
pods
are
started
to
understand
selectors
from last
to last
week.
Whenever
the
pod
is
started
this
is
how
you
know
that
pod
belongs to
## [23:00]
this
deployment.
Whoever has
app set to
shared volume
app will
belong to
this
deployment.
There
should
always
be
one
such
pod
that
is
running.
And
then
the
template.
This
is
how
I
know
the
pods
that
are
running
belong to
this
deployment.
This
is
how
you
start
the
pods
of
this
deployment.
You
also
attach
the
same
labels
over
there.
So
that
whatever
pod
you
are
starting
it
has
this
label
and
then
you
know
this
pod
belongs
to
me.
This
pod
belongs
to
this
deployment.
That
is
the
basic
this
part
right
here.
Nothing
extra
more
than
we
already
done.
Let
me
make
this
easier
to
write.
Then
comes
the
final
## [23:30]
container
specifications.
I
want
two
containers
this
time.
I
repeat
we
have
one
container
and
we
have
two
containers.
Why
do
we
want
two
containers?
Because
we
are
trying
to
create
this.
The
pod
that
we
are
starting
will
have
two
containers
which
will
share
an
FML
volume.
So
first
we
say
a
new
container
called
writer.
The
name
of
this
is
writer
because
it
will
be
writing
to
this
blue
file
system
right
here.
The
command
that
I'm
using
is
called
busybox.
Busybox
is an
image
that you
can
use
that
continuously
runs.
If I
start a
simple
node.js
application
that is
not an
HTTP
server,
it will
start
the
container
immediately
stop.
Busybox
think of
it
like
it
has
an
infinite
by
loop.
So
it
will
## [24:00]
keep
on
running.
You
can
also
run
Nginx
it
starts
a
perpetual HTTP
server.
Similarly
busybox
hello
from
writer
pod
and
put
it
inside
data
slash
hello
.txt
This
data
folder
we
will
mount
to
this
blue
volume
so
that
the
writer
is
able
to
write
to
a
volume
and
## [24:30]
the
reader
is
able
to
read
from
this
volume.
What
is
the
reader
doing?
It
is
simply
trying
to
cat
slash
data
slash
hello
.txt
trying
to
get
the
contents
of
this
file.
So
what
are
we
this
container
but
before
that
the
extra
things
here
are
volume
mount
1
volume
mount
2
and
volumes
we
discussed
this
little
bit
last
week
last
week
we
created
secrets
if you
remember
and
## [25:00]
then
we
put
a
volume
over
here
this
volume
will
get
all
the
secrets
and
put
them
in
a
file
this
volume
was
of
type
secret
if you
remember
from
last
week
and
then
in
every
container
we
said
you
can
take
this
specific
volume
you
can
take
this
volume
and
mount
it
over
here
and
same
thing
we
did
for
the
reader
you
take
this
volume
mount
it
over
here
so
this
volume
section
is
different
from
this
container
section
you
can
put
as
many
volumes
as
you
want
you
might
have
another
volume
that is
a
secret
you
might
have
another
persistent
volume
describe
all of
them
here
and
your
containers
can
decide
here
I
want
to
use
this
shared
data
volume
I
## [25:30]
want
to
mount
it
over
here
and
this
section
right
here
you
describe
all
the
volumes
that
your
pods
might
want
to
use
I
repeat
that
your
containers
might
want
to
use
and
then
your
containers
can
decide
here
I
have
these
mounts
shared
data
I
want
mounted
on
slash
data
slash
SRC
let's
say
this
guy
might
like
I
want
the
same
thing
but
mounted
on
slash
data
source
to
slash
ABC
so
hopefully
this
syntax
is clear
convert this
into a
JSON
it will
become
very
clear
YAMLs
are a
little
hard
to
read
JSON
are
much
easier
to
read
and
then
## [26:00]
you
are
trying
to
use
this
volume
here
mounted
on
slash
data
so
in
this
container
if
I
go to
the
slash
data
folder
it
will
point
to
this
volume
let's
see
it
you
will
see
I
have
two
machines
running
now
how
can
I
connect
to
this
kubernetes
cluster
I
can
download
the
configuration
I
can
open
this
in
visual
studio
code
let's
say
copy
the
whole
thing
and
then
replace
dot
## [26:30]
cube
slash
config
first
going to
delete
this
rm
tilda
slash
dot
cube
slash
config
and
then
v
dot
cube
slash
config
and
then
paste
all
the
contents
of
that
configuration
over
here
now
if I run
kubectl
get pods
it tells
me you
have no
pods
running
if I
do
kubectl
get
nodes
it tells
me you
have
these
two
nodes
running
if you
were able
to see
my
configuration
and if
you
pitch it
on your
own
side
you
will
also
be able
to
connect
to
my
kubernetes
cluster
don't do that
but you can
this
configuration
file
this
one
right
here
basically
has
all
the
secrets
that
let me
connect
to my
cluster
if you
get
the
same
file
you
can
connect
to my
cluster
now
## [27:00]
let's
do
a
deployment
over
here
kubectl
apply
dash
of
v26
slash
deployment
dot
yaml
this
file
I'm now
applying to
my kubernetes
cluster
I'm
creating a
deployment
which will
start
pods
which will
have
two
containers
container
number
one
and
container
number
two
mounted
to
this
volume
it
says
deployment
has been
created
let's
do
kubectl
get
deployment
what
does it
say
the
deployment
hasn't
started
yet
the
single
pod
single
## [27:30]
replica
hasn't
yet
started
it
will
start
hopefully
soon
now
kubectl
get
pods
it's
running
now
I have
two
containers
running
in this
specific
pod
how can
I see
the
contents
let's
see
the
logs
first
kubectl
logs
dash
f
this
thing
now
we need
to
also
specify
what
container
do
we
want
to
see
the
logs
of
if
I
simply
do
kubectl
logs
and
then
the
id
of
the
pod
it
will
say
defaulted
container
writer
out of
writer
reader
there
are
two
containers
that we
are running
now
we are running
the writer
container
we are running
the reader
container
so it said
I am going to
## [28:00]
default and show you the logs of the writer container
I wanted to see the logs of the reader container
so you can give it a name I think like this
something else we will have to see
dash dash help
dash c
dash c equal to
reader
and it says
hello from writer pod
Akirat
what is this log right here
if you remember the reader
what was the reader doing
it was
catting
printing the
contents of
slash data
slash hello.txt
but this file was written where
it was written in
the writer
does that mean
## [28:30]
the writer is able to
put data somewhere
the writer is able to
put data somewhere
that the reader can read from
seems like it
if I
do a kubectl get pods
kubectl
exec dash it
slash bin slash dash
dash c equal to reader
you must specify at least one
dash c equal to reader
as such
oh container id
sorry pod id
if I
## [29:00]
go into the reader
over here
and go into the
slash data folder
you will see hello.txt
is present over here
hello.txt is present on
slash data
of the reader
even though
this file was written
from the writer
are we good to go
is this clear
let's do a quick poll
and then proceed
but are ephemeral volumes
clear
why is this ephemeral
because if I kill the container
this hello.txt is gone forever
if I start two replicas
if I start two replicas
then you know pod one
will have its own shared volume
pod two will have its own shared volume
so you know
this is ephemeral
because number one
this doesn't exist outside the pod
number two it dies with the pod
let's do a quick poll
and see where we're at
then we will proceed
## [29:30]
to persistent volumes
and persistent volume claims
okay good to go
let's 85% is great
if you have any questions
happy to do it at the end of the class
let's go to PVs and PVCs
that's the only thing that's left
only three slides
fairly simple
if you understand ephemeral volumes
you'll understand this
just like our Kubernetes cluster
has nodes
where we provision our pods
we can create persistent volumes
where our pods can
claim for resources
persistent volumes
can be provisioned statically
or dynamically
this part is cool
you can provision them statically
just like I statically provisioned this cluster
## [30:00]
I went here
then I started it
I had to manually do it
that's what statically means
you can also
at least persistent volumes
you can start dynamically also
which means
the developer will create
a persistent volume claim
which would automatically
create a persistent volume
we'll understand both of these
let's do the simple one first
how do you statically
create persistent volumes
there are as I said
various popular persistent volumes
out in the world
you can go to
cloud storage over here
block storage
and you know
create a fresh block storage
you can use that
as your persistent volume
you can go to AWS
use elastic block storage
as your persistent volumes
or you can create one your own
## [30:30]
you can use this protocol
called network file system
NFS is a famous implementation
that you can deploy
on your own persistent volume
if you want to try this yourself
from scratch completely
you can run your own NFS server
NFS here stands for
network file system
how can you run it
there are various implementations
of this protocol
just how you can create
HTTP servers using Express
or Spring Boot
or Actix Web and Rust
there are various implementations
of a network file system
one of them is here
so you can go to your EC2 machine
what I'm going to do next
is I have this
Kubernetes cluster
in Walter
but I'm going to create
a fresh EC2 machine
## [31:00]
I'm going to create
a EC2 machine
where I'm going to
run a Docker container
that will run my NFS
my networked file system
the Docker container
is not persistent
yes
I will mount this
to a folder
on my machine
so that you know
whatever data
this NFS is storing
gets mounted over
to my machine
I will of course
I can also run it directly
I don't necessarily
have to run it
inside a Docker container
on my EC2 machine
I can simply run
an NFS container
directly
that exposes
you know
the networked file system
protocol
on a specific port
I can either do this
the thing that I'm doing
manually
or you know
if you want to keep
your life simple
which we'll do
## [31:30]
in the next section
you can just get
some block storage
from EC2
by clicking a few buttons
you don't have to
deploy it yourself
we are going to
make our lives
a little bit harder
and deploy our own
networked file system
let me open
let me open my
AWS dashboard
why are you not
deploying this
NFS
in your
Kubernetes cluster
only
because I want
to make sure
if my
Kubernetes cluster
goes down
my network file
system still remains
what if EC2
machine goes down
then yes
I'm screwed
if EC2
machine goes down
then all of my
data is lost
which is why
if you're using
a database
you also
back this up
on your
local machine
from time to time
so that you know
if the EC2
machine or AWS
does go down
you have a backup
of all this data
somewhere
## [32:00]
you can recreate
your database
I have an EC2
machine running
over here
let me go inside
this EC2
machine
connect
this is a
Amazon EC2
machine
if I look at
the Docker
containers that
are running here
you will see
it's running
it's network
slash NFS
file system
Alpine
it is running
this specific
container
which starts
NFS on this
machine on
20494
how can you
run the same
on your site
this is the
Docker file
or Docker
compose file
that you can
use as you can
see
it mounts
## [32:30]
the .slash
data folder
to a folder
inside
this container
it also
takes the
2049 port
on my machine
and then you know
points it to the
2049 port
on the NFS
container that will
start
so you can
copy this
compose file
on your
EC2 machine
Vultr machine
GCP machine
and then run
you know
whatever
Docker dash
compose up
and when you do
it will start
this Docker
container for you
this one right
here
what is the
other thing
you have to
do if you
are using
Amazon
you have to
make sure
the 2049 port
over here
on this machine
is open
I repeat
## [33:00]
you have to
make sure
this port
is actually
open to the
world
so that
your Kubernetes
cluster can
connect to it
so if you
have this
EC2 machine
go to the
security section
and add this
rule over here
anyone should be
allowed to
create a
TCP connection
on this
port
on this
machine
now of course
you should
have some
security measures
here
right now
this is an
open
NFS container
you can also
connect to it
if you want
but ideally
you should have
some basic
security in there
maybe firewall rules
that make sure
only certain
IPs can access
this EC2 machine
this means I am
already running
this part
right here
I have already
provisioned a
network file system
what else do I need
I need to make sure
my VOLTER system
## [33:30]
now has a
persistent volume
it has a
persistent volume
that has the
credentials for this
NFS server
so that eventually
developers can create
a persistent volume
claim
so step 1
is creating a
persistent volume
in my Kubernetes
cluster
these are the steps
we follow to
create a network
file system
if I go to my
container now
or my EC2
machine now
and go to the
data folder
in NFS
talker
data folder
right here
you will see
it has some
folders in here
already
there is one
called mongodata
there is one
called exports
I am going to
create a third
folder here
## [34:00]
called
week 26
I repeat
in this network
file system
eventually we will
be putting data
from our Kubernetes
cluster over here
but I have
created my own
folder here
called week 26
let's say
I will tell
my persistent
volume to use
this specific
folder and put
data over here
let's see if
that happens
whatever I done
I created a
week 26 folder
over here
if you look at
the data folder
now it has
some things
ignored I can
also delete them
week 26 is
where we will be
mounting our
final point
creating a
persistent volume
and a PVC
step 1 is
just create the
persistent volume
just do this
over here
let's copy the
persistent volume
manifest
let me create
## [34:30]
a new file here
called pv.yaml
and what am I
saying I am
saying I want to
create a persistent
volume this is
the name of
the persistent
volume this is
the capacity of
this persistent
volume whenever
the user creates
a persistent
volume claim this
is how I check
here can I assign
this persistent
volume to the
user does that
final persistent
volume does have
10gb or not so
this is the final
storage you need to
make sure 10gb is
actually available
there when you're
provisioning it
access mode there
are like various
types of access
mode read write
many means many
pods can read and
write to the same
persistent volume at
the same time
this is sort of
important storage
## [35:00]
class name this is
the thing that will
change based on are
you storing this to
an elastic block
store are you storing
this to your own
NFS in our case
we're using a
network file system
and hence the
storage class name
is NFS and
lastly the
configuration for
the NFS we are
on this path what
is our path going
to be our path is
going to be week
dash 26 on this
path on this
server what is
the ID of my
server sorry IP
of my server if I
go to instances
this is the IP of
my server so on
this server on
the default port
232049 it
## [35:30]
knows that already
by default NFS
2049 on this
specific path is
where they're going
to do all put
all of the data
get all of the
data from next up
what do you have
to do you have to
apply the persistent
volume what are we
doing just system
admin stuff we are
not yet doing what
a developer would do
I'm just provisioning
resources in my
cluster I'm letting
my kubernetes
cluster know
there is a
persistent volume
that eventually
developers can
claim if I do a
kubectl
apply dash f
pv.yaml
it says
kubectl get pv
it says this
specific persistent
## [36:00]
volume of 10 gb
is available no one
has yet claimed
it it is available
to be claimed by
any developer who
would like to
create let's say
a mongodb database
what does the
developer have to
do developer will
write its own
mongo.yaml file
let's say and
here he will say
start mongodb
container and
mount it to the
specific persistent
volume claim and
create a persistent
volume claim I
repeat pv has been
created persistent
volume has been
created what does
the developer have
to create the
developer has to
create a persistent
volume claim which
will try to find
one pv that it
assigned to right
now this is
available it has
10 gb we will
ask for 10 gb so
## [36:30]
this pvc will get
bound to this
persistent volume
and the developer
also has to
create a pod so
these are the two
things that we
need to create
next persistent
volume and
either a pod or
deployment really
depends on you
what you want to
create we're just
creating a pod here
feel free to create
a deployment as
long as you have
the volume mounts
it will work the
same what does
the persistent
volume claim
conflict look like
this is the name
of my pvc
access mode I
want all my pods
they can read and
write to this and
resources here I
want 10 gb of
space if there is
a persistent
## [37:00]
volume of this
storage class
with this much
space available I
will take it
what if it's not
available your
container won't
start then if
there is no
persistent volume
if there is no
persistent volume
that is available
that can handle
these constraints
your container
won't only start
only when the
pvc gets
bound to the
pv will the
pod be able
to actually
start that is
the configuration
for the pvc
can you understand
this very simply
the pod
configuration
what does it
say okay I
want to create
a pod with
this name with
these containers
running there is
a single
container it is
running mongodb
now I've done
something special
here so we can
go inside the
mongodb container
and put some
data but you
can simply run
mongo here as
## [37:30]
well that will
also do your
thing okay I
want to run the
mongodb image
with these ports
exposed because
this is where
mongodb is exposed
like this is your
default mongodb
port right and
then volume
mounts are I
want slash
data slash db
if you remember
this is the
folder where the
mongodb data is
stored even when
I was running
docker run
mongodb locally
if you remember
go back in history
a bit
but whenever we
used to run
docker run
mongodb we
used to mount
this volume
is mounted
## [38:00]
to slash
data slash
db this
slash data
slash db is
where mongodb
stores all of
the data the
real data that
you store in
there is stored
in this folder
which is why
you mount this
to your machine
so that if the
container goes
down your data
still exists on
your machine
the same folder
we are now
mounting to this
nfs volume
whereas this
volume exists
right here it
says I want to
create a volume
what is the
type persistent
volume claim
what claim do
I want to get
it from I
want to get it
from this
nfs pbc
right here
what did
the developer
had to do
they had to
create a
persistent
volume claim
create a
volume over
here and
then attach
it to their
container
right here
## [38:30]
these are
the two
things you
have to do
as the
developer
what has
the database
admin on
the cluster
admin done
they have
already created
a persistent
volume
they have
let the
kubernetes
cluster know
10gb is
available over
here on
this storage
class name
if anyone
wants it
please give
it to
them
let's see
what happens
when I
run this
when I
apply this
let's
just apply
the pvc
first
this will
create the
persistent
volume
claim
I haven't
created a
pod yet
I have
just created
this persistent
volume claim
kubernetes will
see is there a
pv available
that I can
attach this to
and since there
is one
available
this will
get bound
to this
persistent
## [39:00]
volume
if I run
kubectl
get pvc
it says
this specific
persistent
volume
is bound
to this
volume
this pvc
is bound
to this
volume
if I do
kubectl
get pv
if I get
the persistent
volume
it is no
longer
available
it is now
bound
to this
pvc
so what
have we
done
we created
a pvc
that is
now bound
to this
pv
no one
else can
now claim
this persistent
volume
this is not
available
it has
already been
bound
to this
pvc
if I
now run
add back
the pod
over here
if I
add back
the pod
specifications
before I
apply the
pod
before I
## [39:30]
apply the
pod
let's
go back
to my
nfs
my network
file system
does the
week 26
folder
have any
let me
remove
everything
probably
shouldn't
do this
if I
do this
this will
just
create
problems
but
I'm
sure
someone
already
knows
I
created
a pvc
I
created
a pv
do I
have
a pod
no I
don't
have a
pod
yet
so what
I'm
surprised
by is
why
does
this
already
have
## [40:00]
data
this
should
be
empty
it
seems
like
already
has
mongody
time
there
I'm
trying
to figure
out
why
I'm
happy
to
let's
this
let's
quickly
create
the
pod
like
apply
the
pod
configuration
I'll open
chat
after this
we can
discuss
during the
break
it says
pvc is
unchanged
but the
mongopod
has been
created
let's
do
kubectl
get
pods
it's
creating
the
container
let's
look at
the
status
kubectl
get
describe
pod
sexually
assigned
pulling
image
created
## [40:30]
started
kubectl
get
pods
error
describe
back up
restarting
yeah
something
is up
so the
mongo
container
has an
error
kubectl
let me
try all
of this
one more
time
let me
delete
the
pod
let me
delete
the
pvc
kubectl
get
pvc
let me
open
chat
and see
if
anyone
knows
anything
oh
## [41:00]
someone
else
is
doing
the
work
makes
sense
maybe
one
of
you
guys
tried
to
do
this
and
it
makes
sense
cool
so I
should
not
have
shared
the
nfs
makes
sense
maybe
one
of
you
guys
has
also
mounted
to
the
same
machine
so let
me
quickly
do
something
so that
I can
hopefully
mount
and no
one
else
is
doing
the
same
thing
week
27
I
## [41:30]
do
I
so
I
I
I
am
deleting
all
the
persistent
volumes
and
persistent
volume
claims
I
am
changing
this
folder
to
something
random
that
I
will
quickly
apply
my
configuration
on
so no one
else does
the same
thing
I'm replacing this with week 29
right now I have
no PV
I have no PVC
I have no
pod running that's using either one of these
I'm quickly now going to replace this with week 30
apply dash of
pb.yaml before I do that
## [42:00]
let me create a folder over here called
week dash 30
right now this folder is empty
I apply pb.yaml
I apply
mongo.yaml
and let's see
okay the pod is running now
if I see the contents now
it has some data in there
so now I've been able to start the whole thing again
with this week 30 folder
I repeat
the week 30 folder over here now
mounted to this PV
which is bound to this PVC
which is a volume on this pod
hopefully this is clear
but we'll do a poll very soon
the only other thing to try after this is
## [42:30]
okay you know even if I stop the pod
if I do a kubectl pod like delete pod
and then restart the pod
the data still remains
so if you try to put some data in this mongodb
pod slash no try to connect to it
how can I connect to it
you can use mongodb compass
if you're using mongodb compass
make sure you expose it as a service
only then will you be able to use
you know this mongodb compass
and connect to it
or you can run these commands
you can go inside the kubernetes cluster
the specific pod
kubectl exec dash it mongopod dash dash mongo
let's try that
kubectl get pods
what container did I start
## [43:00]
oh I started mongo
that's why
yeah
if you start mongo
then there's probably a different way to do this
this is how I should have started it
with this command right here
then I would have been able to
you know
run this kubectl
command
that would run mongo
inside the container
after I get in there
I should have been able to insert
some data in a collection
for example
db.mycollection.insert
then I would delete the pod
then I would recreate the pod
and then
if I would re-go inside the container
I should have been able to see my existing data
you can try that experiment out
## [43:30]
even if not
as you can see since
you know
the data is present here
you can see you've mounted
your machines folder
or like your containers folder
to kubernetes
and to an external persistent volume
can we do a quick poll
before we proceed
8-10
decently on time
only thing that's left
is automatic pv creation
which is much simpler
85% is great
all right
happy to do questions
after we do one last thing
which is automatic pv creation
automatic persistent volume creation
you can read through this
it explains it fairly well
same happens on AWS
same happens on GCP
## [44:00]
basically
as you can see
this is a lot of steps
I had to go to an EC2 machine
create an NFS
if not I would have to go through
you know EBS over here
and create a block storage
a file system
that I would mount over here
or if I had to go
to Walter over here
and create a block storage first
of 100 gb let's say
and then a developer
would come and claim it
what if
the developer only creates
the pvc
and the pod
the pv automatically
gets generated
I repeat
what if
persistent volume
gets generated automatically
sounds like a fairly simple thing
why did they have to
complicate it so much
why did they have to
first have pvcs
as a different thing
and pv as a different thing
## [44:30]
as I said
this was to
have some separation of concern
the developer doesn't need
to worry about provisioning
so then they said
if that is the case
why does the
database admin
also have to worry about this
the developer will create
the persistent volume
and we will automatically
create some sort of a storage
based on what cloud provider
you are on
just how
a cloud provider
was able to create
a load balancer
a cloud provider
was able to create
a load balancer
outside the cluster
the cloud provider
can create
some sort of storage
for you right
or if you create a pv
what if the cloud provider
would automatically
create the pvc for you
that is what
dynamic or automatic pvc
## [45:00]
pv creation means
how can you do this
in valter
the storage class name
now changes to
one of four storage classes
that you can use
if you are deploying it on valter
if you deploy the same thing
on kubernetes
and try to use this
this storage class
will not exist in
aws
unless you add it
explicitly
if I do a
qcuttle get
storage
class
you will see
whenever you start
a valter cluster
it creates
four storage classes
for you
you can add more
if you want to
ever use ebs
plastic block storage
you can add a
storage class
for ebs
since we started
in valter
it by default
put these four
over here
if you ever want
to automatically
## [45:30]
create pvcs
use one of these four
let's try to
use the valter
block storage
hdd
which I think
is the cheap
one over here
and see if it
automatically
creates a pv
if we create
a pvc
it automatically
creates
a persistent
volume
if we just
create a persistent
volume
claim
what does the
developer have to do
firstly let me quickly
get rid of
everything we have
kubectl get pods
kubectl delete pod
mongo
kubectl get pv
kubectl delete pv
nfstv
kubectl get pvc
kubectl delete pvc
## [46:00]
now let's try to
create a new file
called automatic
pv.yaml
what will we have
here
just a persistent
volume claim
with the storage
class name set to
valter block storage
and then
the pod configuration
with again the
we do not have to
specify storage
class name here
even if we do
I think it should
be fine
even if we don't
I think it should
be fine but I
would put the
storage class name
here or would I
no we won't
this is good
no sorry we put
the name right here
we put the name
of the claim and
here we put
storage class name
let's try to
apply kubectl
apply dash
automatic pv
## [46:30]
and all we have
to do is wait
now if I do a
kubectl get pv
it says no
resources no
persistent volumes
there is a pvc
it is pending
is there a pv
that is created
not yet
we have not yet
created a persistent
volume but since
you know something
over here very
soon for us
that will attach
so as you can
see it already
did if you go to
block storage it
automatically created
a 40 gb
persistent volume
for us and
eventually you will
see this here in
your cluster as
well as you can
see kubectl get
pv now gives me
this persistent
volume which is
bound if I go to
## [47:00]
kubectl get pvc
you see this is also
bound to the
specific persistent
volume they name
this pvc
and then if I go
to kubectl get
pods as you can
see this pod is
running if this
pod is running
it does mean
you know the pvc
has been attached
else the container
wouldn't even
start we understand
dynamic provisioning
as well let's do
one more poll this
is much simpler and
you know this is
something you might
want to use if you
don't want to have
the headache of
provisioning your
own storage do you
ever provision your
own storage not
really you know
you usually have
databases outside
the kubectl cluster
not the best idea
in the world to
have you know the
need for persistent
## [47:30]
volumes 80% 20%
left okay we are
done with pvcs and
pvcs I will now
take a 15 minute
break and answer
some questions before
we proceed to the
next section of
scaling in kubernetes
I don't think we'll
be able to do too
much of this but I
think you know we
can get around
some parts of this
slightly easier to
understand but let's
do a quick break over
here let's try to
answer a few
questions let's open
chat we'll meet
back at 830 we'll
do very basic scaling
stuff today so if
you want to drop
off we'll drop off
on you tomorrow is
where we can continue
again recap recap
recap real life
use cases of
persistent volume in
kubernetes databases
are the best use
case if you ever
## [48:00]
want to create a
database you cannot
without having a
persistent volume
nfs not working
locally it cannot
write your kubernetes
cluster that is
running in valter
cannot connect your
local machine you
have to start the
nfs on a public
facing ip only then
will this valter
kubernetes cluster be
able to connect
to it it cannot
connect to your
local host machine
right real life
use case of
mongo container
data dot yaml
explain anything
yes so if you
look at the
mongo dot yaml
file what does it
say it says
number one I
want to create a
persistent volume
let me recap and
then come to the
site let me recap
what we have learned
today until now we
## [48:30]
said yeah this is a
kubernetes cluster it
has a bunch of
nodes this is what we
have learned until
now you have
nodes which have
pods which have
containers and they
are highly ephemeral in
nature pods are
ephemeral if you
start a pod you
might kill it it
might get restarted
that is fine but for
the same reason you
don't want to store
any data in here you
don't ever want to
create a mongo db
pod directly on your
machine on your
kubernetes cluster
okay I'm starting
mongo db here why
because all the data
you put in will get
stored here on this
mongo container and
## [49:00]
if the mongo
container ever dies the
data dies with it
stateless applications
are the best
applications you run on
a kubernetes
cluster on even
docker or docker
transform because
these pods are
meant to be very
stateless highly
ephemeral delete it
start another one
autoscale up down
scale kill a lot of
pods when you're
downscaling create a
lot of pods when you're
upscaling so these are
highly ephemeral you
don't want to store any
data in here hence
you might want to
kubernetes understand
this is a use case
people might want to
deploy a mongo db
cluster so they say
here if you want to
deploy a mongo db
cluster no first
create a persistent
volume somewhere what
is a persistent
volume this block
## [49:30]
storage section right
create a separate
storage that you can
mount to your
machines yeah this is a
separate block
storage exists outside of
your machine right
now you can mount
this storage to your
machine if you want
that is step one of
doing if you ever want
to create a mongo db
set of pods in your
kubernetes cluster which
you know a lot of
times you don't do you
don't have stateful
applications in a
cluster but let's say
you want to do this
you will first create a
persistent volume how
can you do it we saw
one way to do it using
a self hosting creating
our own network file
system we saw another
way of doing i can go
here to block
storage and either
automatically create it
or manually also
## [50:00]
create it and attach
it to my cluster
after i've created a
persistent volume i will
number one apply this
pv.yaml file i will
tell my kubernetes cluster
can you now have this
persistent volume
available claimable if
anyone wants to start a
mongo db cluster give
this to them what is the
step one you create this
you create a manifest
you apply this manifest
after you apply this
manifest what are the
what are the contents of
the manifest since this
one is an nfs in the
v1 version of kubernetes
you can create a
persistent volume this is
the name for my
persistent volume and
these are my
specifications here the
capacity of this guy is
type zb i want to
## [50:30]
allow multiple pods to
be able to read and
write from it storage
class name is nfs and
nfs on this specific
path of my final
machine this is my
final this specific
path slash week dash
30 is where i want to
store all of the
data is where i want to
mount my mongo db
container whatever
container and this is
the url of the server
this is the url of my
currently production
running network
file storage that's
how you create a
persistent volume when
you apply this it has
no vajout it is not
connected to any pod yet
## [51:00]
you just have created a
computer which runs a
specific protocol similar
to how we have created
nodes over here just how
you have to start a pod in
these nodes to actually do
something you have to
claim i repeat you have
to create a pvc you have
to claim a storage yeah
this storage belongs to
me now i want to
persistent volume claim
this is my persistent
volume and then your
mongo container can
mount it yeah this pvc is
mine i am connected to
this pvc and this pvc is
connected to this pvc so
container mounts to a
pvc pvc mounts to a
persistent volume why did
they do so many
segregations why did
they not simply do
## [51:30]
this kr mongo db
connects directly to pv
so that you can have
the logic to create
various storages on one
side and you can have
the logic to claim them
separately on the other
side this is what the
full stack engineer does
this is what the devops
engineer does if i go
back to the mongo file
after the devops
engineer has run this
the full stack engineer
will number one create a
persistent volume claim
they will be like i want
to claim a storage i
don't care which one as
long as it has 10 gb of
storage available and as
long as it belongs to
this storage class as long
as it is a networked
file system it understands
the nfs protocol that
is what i need right
now what does the pod
## [52:00]
specification look like
api version v1 my pod was
the pod specification was
introduced so i want to
create a pod this is the
name of my pod it has a
single container which
runs mongo the image that
it runs is mongo the
ports that are open on
this is 27017 and the
volume mounts are slash
data slash db points to
nfs dash volume what is
nfs volume this is the
volume that's described
over here again the last
slide we said multiple
containers can mount to
multiple volumes so you
can define or describe
multiple volumes here and
then you can describe your
volume mounts here this
## [52:30]
specific folder is mounted
to this volume and if i
want to you know mount
another volume let's say
you know slash data
slash config then i can
mount it to a separate
volume let's say
config dash volume and
then i can define the
config volume here okay
name config dash volume
and then secret secret
name something like this
or secret ref whatever is
the way to mount a
secret onto your volume
and you'll have multiple
volumes over here so
what are we doing we're
describing all the
volumes can a single
guys connect to
multiple pvcs yes
can i start another
pod can i start
## [53:00]
another pod called
mongopod2 that also
mounts to the same
pvc yes a single
pvc you can connect to
multiple pods um
you know so i can
have something like
this another mongopod
here which also has
the volume mount
to this pvc in your
mongo specification you
give the name of the
pvc okay i want to
claim this specific
persistent volume
clone okay and then
here you simply specify
okay i just need 10
gb of space which
you can attach over
here all right
questions if you have
## [53:30]
multiple pvs available
in storage which one
would be chosen by the
pvc also how would you
keep track of one that
was selected you don't
need to keep track of
it the developer needs
to worry about many
pvc when i also
10 gb media i wanted
10 gb space i got 10
gb space i don't care
as now this nfs pvc is
mine i don't care where
it is attached behind
the hood if it connects
to ebc that's fine if
it connects to an nfs
it's fine if it connects
to older storage it's fine
um and how does this
decide number one you
can give it a storage
class name but if you
have multiple nfs pvs
available i repeat if i
created another persistent
volume over here for you
know another server of
mine let's say i have
three persistent volumes
## [54:00]
that are available for
you know of this
specific storage class
category nfs then you
can decide one which
follows these constraints
if multiple follow these
constraints it will just
pick one if you know
this was let's say 20
gb and this one has
20 gb available this
one has 40 gb
available this one only
has 10 gb available
so it definitely cannot
use this but it can
pick any one of these
will it pick this is
it optimal enough probably
i will have to read
through this
does it pick the
right one the smallest
one amongst the
variables probably does
i don't know um but
yeah you can uh you
know based on the
storage class name
whatever persistent
volumes are available
it will pick one of
them if there are
multiple at all in
the category what if
storage gets full
what if storage gets
## [54:30]
full on your machine
you get errors right
what if this happened
today only you know
if today website went
down or abertnxf.com
went down why because
the thing got full what
happens when your
machine gets full right
now as you can see
19 gb is used only
633 mb is available
again so this is like
something is filling this
machine very quickly
um so you know what
happens if this
reaches full the
website stops to
function you see
a bunch of others
people complain and
you know you clean
it up and you move
on or you increase
the you know pvc
this thing over here
capacity over here
are there any
benefits of
precision volumes
over something like
rds or planet
scale or databases
no mostly no
the only benefit is
## [55:00]
you know your
database is inside
your kubernetes
cluster you know
um so you know
it's faster your
pods mongopod and
you know your
backend pod can
exist inside the
same let's say
virtual private
network you can
still do this if
you use rds or
planet scale as
i said 95% of
the companies don't
do in-house
databases if they
do they
probably don't do
it on kubernetes
maybe one percent
some companies do
it like our
company does it
but you know
should you do it
i don't know
the biggest problems
that we saw were
persistent volume
would fill up from
time to time and
back when i did not
know any kubernetes
the way i learned
it was somehow i
read through the
code list i went
through the post
## [55:30]
list logs and
i saw it said
file system is full
and i somehow i
read through the
code list and
realized okay let
me increase this to
80 gb and
reapply and then
you know that
fixed it so
our configurations
use persistent
volume automatically
generated
persistent volume
games in aws
and if you ever
increase this from
40 to 80 it
automatically
provisions your
aws stories to
become bigger so
you know the
only times you
face problems or
you know production
has gone on is
because of this so
you know pick and
choose if you ever
want to do this
in-house but
when should it
showing available it
should be occupied
by someone else but
then it was
showing available
it should be
occupied by someone
## [56:00]
else no no no
okay you are
confused this is
harkirat's machine
this is i will say
naughty bacha's
machine whoever
took over the
nfs today
naughty bacha
this bacha has
their own kubernetes
cluster
harkirat had
its own kubernetes
cluster
separately there is
this networked
file storage that
is available
now this networked
file storage i can
go to my ec2
machine and
connect to this
nfs i can write
data to this nfs
from here this
person can also
write from it i
can also write from
it when this
## [56:30]
person created a
persistent volume
and then created a
pvc on their
cluster this pv
got bound to this
pvc on my
cluster i created
a persistent volume
this cluster
doesn't know
someone else is
using the nfs
site this
cluster doesn't
care the pv to
pvc mapping is
happening on a
cluster to cluster
basis if ec2 is
putting data here
doesn't mean it
has blocked this
nfs right i can
also connect to
it the other
person can also
connect to it
his pvc will be
bound to this
pv my pvc will
be bound to my
pv my persistent
volume claim doesn't
know okay this
person's persistent
volume claim is
## [57:00]
you know already
bound to this so
you know because
we're in different
clusters for them
it would not this
thing is bound to
this for them they
cannot create another
claim that is bound
to the same pv
but for me my
pvc and pvc
i hope you get
the idea all right
we're at 830 here
let's do one more
poll and then we
proceed let's do the
poll in the
background while i
move on to
horizontal pod
auto scaling node
auto scaling and
resource management i
think resource
management is
actually the
simplest thing we
can do today but
let's start from
the top let's go
from hpa whatever
we'll cover today
we'll cover and
the rest we'll
cover tomorrow and
then we'll do a
lab an assignment
again the assignment
is this you can
still start to you
know target it if
## [57:30]
you want and you
know the first
person who does it
with this thing
right here
hundred dollars
if you can do
this i'm not i'm
going to share a
little bit of what
this is you know
you have to you
have to go through
the code for this
video on youtube
first we are using
judge zero which
uses redis as its
queue if there are
100 people who
have submitted a
problem on lead
code there'll be a
queue of length
100 somewhere there
will be a queue of
length 100
somewhere you need
kubernetes cluster
scales up based on
this queue length
if you ever create
lead code or code
forces you'll have
a contest if there
is a contest a lot
of people might
submit all the
submissions are
present in a queue
based on this queue
length you should
have you know if
this is 100
you should have
at least 10
## [58:00]
pods running and
each one of these
pods needs to have
resource limited
requests here i need
to have at least 2
gb ram and at
least one cpu
because you know
if there are
multiple people who
are submitting on
our website then
you know you want
to make sure they
all get equal
resources you also
want to make sure
a single person
doesn't hog the
node if someone
has written a
while one loop
over here their
pod should only
get 2 gb max
one cpu max
minimum also should
be as much the
most difficult bit
here is you know
based on this
queue length you
auto scale the
number of pods
we're doing
horizontal pod
auto scaling but
what we're not
doing is this
using something
like
what did
## [58:30]
geta to do
event based
auto scaling we
want based on
the skew length
of the auto
scaling fairly
common use case
but here you know
read about this
if you do after
this class try to
do this a little
bit try to solve
it first person
to do it first
two people do
it first person
to get 100
dollars first
two people do
this once the
first person does
the other person
just copy all
right let's get
into it we're
learning about
horizontal pod
auto scaling the
name is pretty
self-explanatory
right okay if you
have a kubernetes
cluster until now
we have hard
coded replicas
everywhere I
have I go to
any pod.yaml
sorry deployment.yaml
I have written
replicas one that
means this is my
## [59:00]
kubernetes cluster
it has let's say
five nodes or
maybe three nodes
I have a single
pod running in
one of these nodes
now what if there
is a spike in
the traffic suddenly
let's say this is
exposed via a
load balancer
service this is my
kubernetes cluster
there is a load
balancer service
that exists outside
which you know
eventually takes
the traffic to
my single pod
right now now
let's say you
have a contest or
something happens
## [59:30]
you have high
traffic you need
to auto scale
up right you
need to scale up
you need to
auto scale up if
you know okay at
11 a.m is when the
traffic is going to
come you can
simply increase the
number of replicas
to be three and
then reapply this
manifest you're good
to go but this
isn't auto scaling
if you know up
front 11 a.m great
a lot of times you
don't hence you
need can these
replicas need to be
controlled by someone
else i cannot
control if the
cpu usage on
these pods is
becoming very
high if the
memory usage on
these pods is
becoming very
high or if you
have some custom
metric of yours
you have the
requests per second
on this endpoint
is becoming very
high you need to
auto scale up if
it goes low then
you can auto
scale down that
is what the
horizontal pod
autoscaler lets
## [60:00]
you do a
horizontal pod
autoscaler is a
kubernetes feature
that automatically
adjusts the number
of pods in a
deployment it
basically controls
this number it
does not control
your final pods
or the count it
controls your
replicas how many
replicas will be
there then of
course the replica
set controller
eventually takes
the number of
pods up and
down it just
controls this
number and
reapplies the
manifest this
helps ensure that
the application can
handle varying
loads by scaling
out adding more
pods or scaling
in which means
reducing the
number of pods
why is it called
horizontal scaling
we've discussed
this before but
horizontal scaling
## [60:30]
means adding more
things horizontally
which have similar
resources even in
the non-cubernictus
world when we did
auto scaling groups
in aws we
increase the number
of machines that
was horizontal scaling
because on the
same level you're
adding multiple
machines what is
vertical scaling
if you increase
the cpu or
number of vcpus
this guy has or
the memory that
this guy has if
you increase that
that's vertical
scaling what's
horizontal scaling
you just add more
pods or more
machines in this
case so if you
have single pod
if you increase
the number that's
horizontally scaling
up if you
increase the
resources on
## [61:00]
this that's
vertically scaling
up decrease
that's vertically
scaling down
let's briefly
discuss the
architecture of
the horizontal
pod accelerator
sorry autoscaler
the architecture
looks something like
this if you have
a pod that
you're running
all the
resource usage
of this pod
how much
memory is this
pod using
how much cpu
is this pod
using is fetched
by this thing
called the
cadvisor this
is an independent
project you can
run this locally
as well if you
run cadvisor locally
you can look at
all of your locally
running docker
containers let's
say and you
know how many
resources they are
using if you
try to run this
command locally
it will start cadvisor
locally on your
machine it will
start to look at
## [61:30]
what docker
containers are you
running and you
know how many
resources are they
using every
container you can
get the internal
resources or you
can get aggregated
resource usage
we take these
resource usages
pod 1 is running
this thing and we
put it inside
something called a
matrix server this
matrix server is
something you have
to add to your
kubernetes cluster
your kubernetes
cluster by default
does expose these
pod level metrics
it doesn't store
them anywhere
this storage every
10 seconds you
take the stats from
cadvisor and you
put them in this
matrix server can
be done only if
you have something
running in your
machine that is
storing these every
## [62:00]
10 seconds and
exposing these so
what is the
matrix server what
are the two jargon
we need to learn
number one something
called the cadvisor
which gets the
stats from a pod
number two a
matrix server which
takes these stats
takes these from
every worker node
that they have and
hosts them on this
API server all the
stats of a specific
pod all the pods
stats from which you
can get all the
worker node stats as
all right if you
have three pods here
which have xyz usage
you can get the
worker node pods
usages as well all
of this is stored in
the matrix server and
then in your this is
one side this guy is
storing it this has
nothing to do with
the horizontal pod
accelerator ignore this
## [62:30]
part completely this
matrix server is super
useful generally as
well if you ever want
to see your usage of
a pod or of a node
this matrix server lets
you see it let's just
focus on this first
let's not focus on
horizontal pod
accelerator autoscaler
or HPA controller
let's just worry about
this part how can I
add a matrix server to
my Kubernetes cluster how
can I look at the
stats of pod level
matrix and worker
level matrix there
are this is the
matrix server the
matrix server is a
lightweight in memory
store for matrix it
collects the resource
usages such as cpu and
memory from the
kubelets and exposes
them by the kubernetes
API as I said it's not
## [63:00]
present by default in
your kubernetes cluster
you have to add it how
can you add it you can
either use helm or you
don't even need to use
helm you don't even need
to use helm here is the
yaml file that you can
directly apply to your
kubernetes cluster this
is a yaml file that you
can directly apply to your
kubernetes cluster there
are some changes you have
to make to it if you
want HPA to
eventually work I have
made those changes
here so I've changed
this a little bit and
have a modified version
here how did I reach this
modified version this
specific github issue
when I was trying to
attach the HPA I
reached this specific
github issue based on
## [63:30]
some errors that I saw in
the pod and then you
know whatever was
mentioned here which was
you know passing these
arguments as well is
what I added to this
original yaml file so
this is an original yaml
file if you add this and
try to run it on AWS
walter you will see
problems that's what this
issue states as well a lot
of people are facing the
same issue in AWS how
can you fix it by adding
you know some extra
things that I've added over
here so let me get the
manifest from here you
will find it in this
deployment no oh okay
is it clear that is not
clear okay okay good we
have someone who also
learns and whenever he
feels confused he just
over here this is our
## [64:00]
Kubernetes cluster it has
bunch of nodes there is
a master node and then
there are worker nodes you
are running pods inside
this worker node you want
to get the stats here how
much CPU were you using
how much CPU were you
using so on and so forth
you want to get all of
these stats somehow
aggregated how can you do
it okay if Kubernetes
doesn't provide something
out of the box Kubernetes
does provide you a lot of
things out of the box a
lot of things are
installed on the master
node by default a lot of
things you can bring in
## [64:30]
in case you need that
specific use case there's
another thing that we did
in the last class I
totally forgot which was
an external dependency that
we had to bring in
Nginx controller if you
remember in the last
class if you go back to
the Kubernetes
architecture let's go back
to the Kubernetes
architecture briefly
Kubernetes part one and
here in the third slide
in after Kubernetes we
saw here the master node
has a bunch of components
the etcd where it stores
all of it's like a
database that it has
API server that you
talk to whenever you run
kubectl apply manifest.yaml
## [65:00]
a kubescheduler that
finds where should I
schedule a pod what is
the best node that I can
schedule this part of
and a kubes controller
manager this guy ran a
bunch of control loops
replica set controller if
you remember deployment
controller if not that's
fine the point is a lot of
things it gives you by
default everyone would
need this some things
you have to bring in
one such thing was the
Nginx ingest controller
the kubes controller
manager controller manager
I manage a bunch of
controllers by default
has a deployment
controller a replica
set controller what does
it not have an ingest
controller that you can
bring in externally
similarly if you want
to expose the metrics
## [65:30]
on your machine if you
want to expose all of
these individual pod
level metrics you can
use something called
the metrics server
which also you have to
install externally the
metrics server is a
lightweight in-memory
store for metrics it
collects the resources
uses from kubelets and
exposes them via the
kubernetis api it gets
the individual pod
resource utilizations and
then exposes them on
the kubernetis api what
is the kubernetis api
we'll see eventually but
you know the when you
run kubelet will get
pods if you remember
dash v equal to 9 it
actually sends an http
request somewhere it
actually sends an http
request in my case to
## [66:00]
this url k https this
is my valter url my
kubernetis cluster api
url slash api slash v1
slash namespaces slash
default slash pods it
sends a request over here
and gets back the pods
if I open this in google
chrome it will say you
don't have permissions
are clear which you
know because I'm
trying to access this
from my browser but if
I run a kubectl command
get pods it is still
sending a request here
it's just sending my
config parameters along
which is why I can see
all the pods over here
what if I could expose
pod level metrics over
here metrics are not
being exposed on any
endpoint yet what if I
could expose them for
that you bring in the
metrics server how can
you bring in the
metrics server the
easiest way is kri-ray
## [66:30]
deployment if I go to
let's go to github.com
slash kubernet is
sigs slash metrics
server what does it say
metrics server is a
scalable efficient source of
container resource metrics
for kubernet is built in
auto scaling pipelines it is
a scalable resource for
container resource metrics
what is the resource
utilization on every
container why do you need
it for auto scaling
pipelines the horizontal
pod accelerator auto
scale where can I find
somewhere here that
final yaml file would
be that you can you know
just apply to your
kubernet cluster where is
it that yaml file
present it's right here
if I go to github.com
## [67:00]
slash kube6 slash metrics
if I download this yaml
file and open it up in
visual studio code what
does it say it says
create this metrics server
I'm getting a deployment
of this metrics server
that you know runs a
specific image this is the
image that it runs these
are the arguments that it
runs it with do you have
to understand this not
really you just apply this
you simply do kubectl
apply dash f components
dot yaml file but if
## [67:30]
you pass in some extra
arguments over here your
life will be a little bit
easier specifically on
cloud providers you have
to add some insecure
arguments here if you
look at the extra
arguments that they give
basically if you try to
apply this as such and
try to create a
horizontal pod auto
scaler you will see
some issues which is
the issues that I saw
then I googled these
issues I reached this
specific issue right here
it says I have deployed
Nginx but the metrics
server cannot retrieve
the CPU usage this is
the exact error that I
saw as well no metrics
known for this specific
pod and my cluster
wasn't auto scaling
my pods weren't
auto scaling what is the
suggestion that
they gave they gave
kare add these extra
arguments amongst these
arguments that you're
sending also add you
know dash dash kubelet
## [68:00]
preferred address types
internal IP also add
dash dash equal to two
so on and so forth so
these extra added
arguments I added these
extra arguments took
the whole file and
pushed it to github so
you guys can use it so
you know feel free to
get it from here which
has the extra arguments
if you go to
deployment.yaml or
you know what's it
called components.yaml
if you see the
deployment here it has
this host network set
to prove and it has
these two extra
arguments so you know
if you apply this
your life will be
easier eventually if
you deploy this in
AWS then also you
have to eventually add
these arguments so
we can do a bit
poll but I think
we're starting now
let me apply
components.yaml
## [68:30]
it says a lot of
things have been
created the metrics
server is the thing
that we're really
worried about but of
course it needs a
bunch of other
things which is why
creates a bunch of
API resources now
let's see what pods
have been created
what namespace does
this deployment get
created in go to
deployments this gets
created in the cube
system namespace so
let me do kubectl
get pods dash n
cube system we now
have this metrics
server running it
is erroring out
right now kubectl
get pods dash n
cube system this
## [69:00]
metric server is not
able to run get
pods kubectl
describe pod this
thing dash n
cube system successfully
assigned pulling
image successfully
container thing
already present on
machine that is
fine I don't see
logs delete pod let's
delete this pod
filling again let me
## [69:30]
apply the production
without any of my
changes maybe I
updated this file or
something components
yaml let me apply
this production yaml
and see if that
fixes it most of
the things will be
the same only the
metrics server will
change now because
now it has the
original arguments it
doesn't have the
arguments that I
give it let's see if
that works it is
running now oh no
wait cube
crash system it is
## [70:00]
running now this
metric server now
started my metric
server that I am
starting with these
extra arguments that
I gave it is
failing we have to
debug that eventually
the good thing is we
are not going to use
these arguments just
yet so feel free to
ignore this second
deployment.yaml just
apply the first one if
you have already
applied this it is
fine apply this on
top of it it was
just based on the
names understand
catcher this is the
one that I need to
update it will
update it what
happened when I
ran this command
the metrics server
began to run let's
see that one more
time as you can
see the metrics
server is now
running if I look
at the logs
kubectl logs
dash up this thing
## [70:30]
dash and cube
dash system I see
logs from the
kubectl matrix
server that we
started now I can
do this kubectl
top nodes to
see my node
level uses kubectl
get pods to see
my pod level
uses so can the
horizontal pod
autoscaler which
will eventually be
creating but what
have we done until
now we did this
part right here we
added the metrics
server to our
kubectl cluster
which is exposing
all of our stats on
this api server if
I do kubectl
get pods dash n
sorry dash v
equal to 8 you
will see it is
sending a request
to you know
slash api
## [71:00]
slash v1
slash namespaces
slash pods
which now returns
it not just you
know the pod
level details but
also its metrics
details I was able
to expose the
metrics on every
pod same thing
for the nodes
as well if I
run kubectl
sorry I ran the
wrong command
we may come
kubectl top
nodes dash v
equal to 8 you
will see it you
know sends
requests to my
kubectl cluster
slash api slash
v1 slash nodes
which you know
returns it the
resource usage of
a specific type
for example
somewhere here it
has the resource
usage for my
machines which I
can finally if I
remove this
web host tag I
can see it here
as well see it
is 2% for this
## [71:30]
one 1% for this
one memory uses
this one for this
one and same
for the pods
now next up we
need to understand
given we have
this metrics server
given we have
this right here
what is the
horizontal pod
autoscale controller
and how does it
eventually autoscale
pods we'll do that
tomorrow but that's
what we'll be doing
tomorrow if you can
by tomorrow try to
make sure you can
run this kubectl top
pods and kubectl top
nodes command and if
want me to go to
the rest of the
slides as well it's
not too difficult I
have deployed a very
CPU intensive
application I repeat
I've deployed a very
CPU intensive
application on
docker on 100x
dash week 28 you
## [72:00]
can try to run that
so you know if you
create the manifest
which gets image
100x dash week 28
and if you run this
locally let's have
two replicas it'll
start two replicas
but if you also
create this horizontal
pod autoscale
resource where you
say minimum number
of replicas is 2
maximum number of
replicas is 5 and
the deployment that I'm
trying to target is
this CPU deployment
target this CPU
deployment right here
and then you say
if there's CPU
usage I want the
average utilization to
be 50% if it goes
up to 100% start
two nodes if it goes
up to 150% start
three nodes this is
the specification if
you apply this and
you've applied this
## [72:30]
you also need to
create a service to
expose this over the
internet and then if
you try to hit this
a lot right if you
try to hit this CPU
intensive task a lot
you will see CPU
usage goes up and
it begins to
autoscale eventually
we'll discuss this
tomorrow as well but
that's a brief of
you know how you
autoscale you
just have to create
this new resource of
type horizontal
pod autoscaler
where you give the
average utilization
for example this is
a simple example of
CPU average utilization
memory average
utilization you can
do custom metrics
eventually you know
number of requests
per second length of
your liquid queue I'm
just getting two
examples right now
but you know you
might have various
types of metrics
based on which you
want to autoscale
and you know you
can do that as well
## [73:00]
how you do that
we'll discuss
eventually but that's
a brief happy to
answer questions now
I think that's a
brief this should be
straightforward tomorrow
I think so we
have a small
discussion on this
tomorrow and then
we'll try to
apply this to this
repository create you
know the kubernetes
configurations for
all the manifest
files for something
like this that's
what we'll do
tomorrow and then
we'll discuss a
something called
GitOps which is
the ideal way we
should deploy this
most probably and
then how do you
do metrics based
autoscaling specifically
event based
autoscaling and
then how do you
deploy prometheus
in a kubernetes
cluster you have
multiple pods
you can start
pods end pods
how can you do
service discovery
if you want to
gather all the
prometheus
## [73:30]
stacks of your
nodes pods
in prometheus
that's a brief
let's take a
pause here let's
do a poll and
also open chat
happy to ask
any questions
we'll probably
do this tomorrow
again so we'll
start with
kubernetes 3
from tomorrow
this part right
here any
questions guys
chat is open
all right 75%
not great but
like chat is
open any
questions from
today's class
first and then
we move on to
extra questions
all right
we are scaling
pods but new
nodes need to
be present
yes that is
why we have
another section
here called
node autoscaling
## [74:00]
and how that
happens is what
we'll discuss
tomorrow as well
if you have
enough pods
at some point
you will start
a node as well
even if you
don't have more
nodes starting
pods still have
outcomes right
if you only have
let's say two
nodes right now
but you're
running a node.js
process in one
pod right
now this node
just process
can add max
use 100% cpu
it's single
threadic so if
you start
multiple pods
that also in
itself you know
will provide
some benefits
but at some
point yes you
will have to
add another
node you'll
have to scale
up nodes as
well we'll
discuss this
tomorrow so
in bind mount
data process
in both the
container and
the file system
on the host
machine that
is correct
therefore no
no it is
mounted pretty
## [74:30]
sure it's not
present in two
places it's just
present in one
place we can
google this is
are bind mounts
present in two
places or one
is their data
duplication pretty
sure it's just
mounted onto the
host machine
which is why
you know you
won't have data
duplication
basically just
binding a certain
directory or file
from the host
inside the
container yes it's
binding the
directory which
you know means
it's the same
thing they both
pointed to the
same location
if google is a
bit more but I'm
pretty sure it's
true if the pod or
container crashed
how the data
written inside the
pod system could
be ephemeral as
it is written to
the file system that
## [75:00]
is non-volatile
memory of my
machine if the
container or the
pod fails how
could it delete my
persisted contents
if my file system
the pod failed
docker did not
fail docker is
orchestrating
contains right so
even if the pod
fails does not
mean data cannot
be cleaned up by
docker let's
answer to your
question the pod
isn't self-cleaning
anymore before it
dies it kills all
the file system
docker the
runtime does
notion doc let's
see in next
chess we can
build static
files for the
app and deploy
through a cdn as
mentioned on the
website that is
correct they also
mentioned that the
server's actions are
## [75:30]
available in this
method okay so
how do you think
server actions work
with a cdn I
don't think
server actions work
with a cdn at
all I would be
super surprised if
that is true
I think you
still need a
server you can
deploy some parts
on cdn but
server actions I
don't think they
will be on cdn you
might be able to
deploy it on the
versal edge cloud
but not on a you
know a cdn which
does not allow
code execution if
it is a pure cdn if
it just takes
content caches it
and delivers it to
the user I don't
think it is
possible to run
server actions
directly there you
when you do this I
think you partially
stored it on cdn
then you also have
a next year server
that can do
something like
running back or
handle actions
let's see next
## [76:00]
years static
content where did
you see this can
you point me to
what happens when
the database
becomes full in
prod how do you
solve this issue
then if you're
using neon db
neon db is
serverless which
means they do it
for you when you
start neon db you
know they might
give you limits
they might not
give you limits
they can scale
infinitely for you
so you don't have
to worry about
doing any of
this but if
you're self-hosting
is when you have
to you know it
will just your
if you look at
the postgres logs
you'll see a bunch
of cannot write
more to the file
system while
system is full
if you increase
the file system
you'll just
start to do
this thing
again if you
go here for
example I
think there's
infinite storage
here which means
if you create a
## [76:30]
project these are
serverless database
neon.tech you
don't give any
resources to it
it just scales up
based on the
number of load
that you have
scale for storage
so it can scale
infinitely for you
you don't have
to worry about it
thankfully but
that is also
very expensive
hence you should
upfront give out
resources use a
standard non-managed
database that'll be
cheaper but at the
same time you have
to make sure you
have enough compute
as well as enough
storage to handle
all the load
because they want
to do it for you
do you think
## [77:00]
judge0 and redis
queue in chat
GPT when they
use code interpreter
do you think
I don't think
they use judge0
I don't think
they might have
their own
implementation
yeah pretty sure
I mean they might
I don't know
I have no idea
they have to
evaluate a bunch
of things
they have to
scrape websites
that are also
done in a
sandbox fashion
this is not
the only thing
they're not
calculating
you know
algos solving
algorithmic
problems
they're a lot
of times
scraping a
website
they have to
run that
code also
in a very
sandboxed
fashion
and hence
this is
a generic
problem
they've solved
even before
we use
kubectl command
and do all
sort of
deployment
we need a
## [77:30]
cluster running
up right
yes
question is
how do we
decide beforehand
how many nodes
should be there
in my cluster
so what you
can do is
start with one
or as we
discuss
node auto
scaling tomorrow
you can do
something like
this
here my
kubernetes
cluster
give me a
second
my kubernetes
cluster
is going
to have
you go to
the node
section here
you can
create like
a pool
which can
autoscale
you'll have
minimum one
machine
maximum 10
machines
and apply
this
if you have
less resources
only one
machine will
start up
if you have
a lot of
resources
if you start
five machines
then again
goes down
downscaling
back to like
## [78:00]
one
so you can
use this
and you know
just start
if you have
no usage
decently
you just have
one
eventually as
you have
more and more
usage
your nodes
will autoscale
this is
something
we'll discuss
tomorrow
but yeah
even before
we use
same question
again
what is
total coverage
apart from
the cover
till date
there's a lot
there's no end
to how much
Kubernetes
we can do
and it's also
the things
that are coming
next are very
you know
actionable
used right now
so we should
do them
I don't know
if we'll get
the time
probably either
or otherwise
but you know
Argo CD
is great
DevOps is great
if it wasn't
part of the
code
it's something
good to know
eventually
we have to
do this
on all
of our
these
just make
sense
to learn
it
by doing
it
this is
great
all of these
are not
## [78:30]
topics
that we
need to
know
you can
do a lot
of things
you can
create
your own
resources
policies
there are
like a hundred
different things
if you go
to Kubernetes
docs
you'll see
like a lot
of things
here on the
left
you know
you can learn
a lot
we'll see
where we'll
call it
but yeah
a lot
you can do
in Kubernetes
it can be
like a never
ending
code
alright
but why is
it showing
available
should it be
okay
answer that
are there
plans of
moving CMS
yeah
everything
everything
will move
to Kubernetes
all the
why it's so
## [79:00]
CPU intensive
I haven't
looked into
it
even if I
scale down
a bit
it you know
the usage
goes down
to
it just
stops working
so we have
a very big
server
I think
we can take
this up
like a hundred
dollars
which is like
not something
to optimize for
but you see
350 dollars a month
most of this
is compute
only
I don't know
what that is
that's taxes
so yeah
most of this
is compute
and we don't
have any
computer
we just have
a single
machine running
but since
it's you know
the fuck
maybe it's a
different region
but yeah
we have a single
machine running
since it's a big
machine you know
it's costly
not something
not very costly
but very clearly
we can optimize
this also
the whole process
of deployment
right now
is this
you know
I go
## [79:30]
I go here
I log in
I pull
as you saw
maybe the first
server is almost
full
so I have to do
the cleanup
things like
these
so you know
it's much easier
to do all of
this if it's
a single
but you don't
create a PR
for it
as I said
we'll be doing
all of this
in a separate
repository
there'll be
like a github
repository here
called
whatever
you know
kts
deploy
which you
know
all
yeah
that'll be
a lot of
fun
to build
this
fairly simple
stuff
but yeah
basically don't
do this
yourself
whenever this
will be done
in a fresh
repository
all right
let's try this
one more time
guys
any more
questions
oh sorry
## [80:00]
no more
no more
no more
no more
## [80:30]
you
## [81:00]
so I'm going
to handle my
own DB
yes
we've created DBs
many times
using Neon
go to Neon
create one
go to
Avian
create one
best is if you
can create one
in RDS
in Amazon
## [81:30]
feel free to choose
any cloud provider
create one
and let them
manage it
crunchy is also
a decent
crunchy database
not crunchbase
crunchy
crunchy
crunchy data
these guys are also
pretty smart
a lot of
very big companies
use this
so you know
I don't know
if they have
pricing for
you know
small developers
would probably do
but also good resource
you know
have managed
Postgres
let's see
where are all
the notion docs
can I consider
creating a position
volume attaching
with an EC2
NFS
similar to
creating a volume
and attaching
a host
to the next one
## [82:00]
to the next one
I'll see you next time
to the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
## [82:30]
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
## [83:00]
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
on the next one
I'll see you next time
can I consider
creating a position volume
okay
and attaching to an
it's an EC2NFS
similar to creating a volume
and attaching a O
not sort of
but at the same time
it's a networked
file system
when you do
## [83:30]
bind mounts
you do it on your local machine
when you're doing this
you're just doing it remotely
that's it
yeah
but other than
you can think of it
to be very similar
you have a file system
somewhere else
it's just a networked file system
you can also create a volume
on the host machine
in Kubernetes
we haven't discussed this
but you know
it's very easy for you too
if you change this
you can also
this is your Kubernetes cluster
which has a node
you can also take some
you know
folder here on the node
and mount directly
this folder onto a pod
you shouldn't do it
because nodes can die
but you know
you can also do this
that is exactly the same
as a bind mount
what we are doing
is you know
just something extra
is there a way
we can do
node auto scaling
actually
there is a way
## [84:00]
as I showed you
go to Walter
create a node group
go to AWS
create a node group
give it a minimum
and a maximum
it'll scale up
can the PVC
can be more than
the available created
persistent volume
no
if you create a PV
that's 40 GB
if you create a PVC
that's 50 GB
the PVC will never
bind itself to the PV
how do you take a backup
of snapshot persistent volumes
and store it locally
if you have
if you're a company
let's say raise a pay
you have a database
somewhere
this isn't just Kubernetes
this is generally
even if you have
you know
your DB on Neon.tech
or if you have it on
Crunchy
you have you know
a job that runs in
## [84:30]
let's say AWS
or somewhere else
you have
in the worst case
you have you know
in your office
you have a machine
that every 5 minutes
does a PG dump
PG underscore dump
which means it dumps
the whole database
and stores it here
on your local machine
this is if you're
very paranoid
if you're not as
paranoid you know
you can every year
like every 5 minutes
every 1 hour
on your EC2 machine
take a snapshot
or you know
take a PG dump
and store it on S3
so that you know
you have
5 minute intervals
backed up
if you ever have
a hack or anything
at max
you will lose
5 minutes worth of data
and you only store
let's say
last 6 months
of database backups
## [85:00]
put on some
very old
very cheap storage
so that you know
your S3 doesn't
get filled up
with petabytes of data
because if you're
backing up
every 5 minutes
you have a lot of data
so you know
store every 5 minutes
data every 5 minutes
if you ever have
a hack
at max
you will lose
5 minutes
if your database
ever goes down
you have most
of the data
minus the last 5 minutes
in the worst case
which is fine
that's a good question
also can the nodes
be created
dynamically
without starting
from a service
provider
yeah
you mean
what do you mean
## [85:30]
cloud provider
what do you mean
by dynamically
you can create them
by CLI
you can create
a Kubernetes cluster
using Terraform
you can do
infrastructure as code
you can have
your own data center
where you deploy
Kubernetes on various
machines
but creating them
dynamically
without starting
them from the
service provider
if you mean
without going
to volta.com
can I start it
you cannot
as in you
you have to start
a Kubernetes cluster
with X nodes
over here
as I said
you can create
a node pool
and then
it will dynamically
scale up and down
you don't have to
worry about that
as long as
in your Kubernetes cluster
the node pool
that you have
this node pool
## [86:00]
that you have
if there's
you know
this is auto-scaled
between 2 and 9 nodes
then it will auto-scale
with them
it will dynamically
add or remove
resources itself
based on the load
we'll discuss this tomorrow
off top discussion
thank you for teaching
constraints
content on our topic
feels amazing
you'll learn
you're amazing
hi sir
can you
we talked about
yc linkedin
most of them
ghost are being
too remote
feeling so tired
and depressed
lately
I think
for 2 years
after graduation
in spite of putting
a lot of efforts
I don't know
how I can come
out of this situation
2 years
what happened
with that podcast
I forgot the name again
he
## [86:30]
last he told me
was he messaged
I thought you got
connected if not
if the first person
hasn't been connected
in my podcast
VK Red
that is you right
you were the one
who went to the podcast
different day
I don't know
if not
then you know
if he hasn't yet
happy to do this
but
can you show
next time
can you put a bunch
of emails
and show how
do you approach
companies
I can look at that
and tell you
if there's any
yellow flags
or red flags
over there
other than that
most people
that are getting
are getting
to IC companies
only
what are your
salary expectations
what are you
showing them
just show me
a bit
and then we can
go from there
is there opportunities
can you refer me
so there's one guy
## [87:00]
who just got
connected
I mean he has
his last interview
today
if he gets rejected
then I'll put you
on the top of the stack
basically
I thought you were
already on the top of the stack
just put your
contributions
in the same notion doc
oh I already have this
but Akash keep note of it
we can go from there
I would have assumed
you already had my number
but if not
feel free to get it
from Akash
alright
let's see
another notion doc
answer that
any more questions guys
last call
## [87:30]
any more questions
shall we call it
alright
what is the DB
of an exchange order book
how to get the latest data
how do we write
multiple DBs
master slave architecture
what if the DB
of an exchange order book
what if
you mean what is
the DB of an exchange order book
how to get the latest data
the order book
is usually in memory
which means there is no database
it's a variable in the process
do we write
to multiple DBs
master slave architecture
you don't write to a database
if you're creating an auto book
you have all the events
stored somewhere
mostly in like a queue
so that you can always
## [88:00]
recreate the state
but your auto book
is in memory
almost everywhere
I've seen this only
can you give a brief
overview of Helm charts
it's just
it's a package
what is a package
what are we doing right now
when we had to add this
kubernetes
I'm happy to do like
an offline longer class
on this
at least for an overview
let me just give you a brief
whenever you have to add
external dependencies
for example
the ingress controller
that I talk about
and you know
this other
thing that we added today
the metrics server
that we added
these are very long
deployment files
which might depend on
you know
some other service
which might be
another deployment file
so you know
what is a package manager
## [88:30]
what happens when you go
to npm.com
slash you know
packages slash
express
it has
and if I do an npm
install express
what does it do
it brings in express
it brings in all the
other dependencies
recursively
similarly if you want
to bring in the
kubernetes metrics server
a single command
will let you
apply a bunch of
configations
and bring them
to your machine
that's a brief
but you know
happy to talk
a little bit
there's a reason
I did not add this
to the cohort
because it's a little
hard of a thing
to chew
what else
notes incoming
thanks sir
what if
resources finish
will it start
not or will it
show resource
finish warning
what do you mean
resources finish
if you start
## [89:00]
100 pods
and you only have
3 machines
at max
in your
vector cluster
then you know
you start 20 pods
rest of the pods
will be stuck on
don't have enough
resources
you will just
keep on seeing a
warning that says
you don't have enough
resources right now
whenever you create
make your
they will get
assigned to the new
machines
that you create
so if you do
run out of resources
kubernetes will just
not start those pods
they will just
know
stay dead
what
that
all right
that's it
oh okay
nextjs
let's see
you don't mind
nextjs enables
nextjs enables
starting as a
static site
on a single page
application
and then
updating those
## [89:30]
features that
require server
since nextjs
supports static
export
it can be
deployed or hosted
on any server
running a static
export does not
support nextjs
features that
require server
is exactly
what I would
think of
if you statically
export the
website
and put it
on a CDN
you cannot
do server
side rendering
for anything
you cannot
use server
actions for
anything
that's exactly
what it says
where does it
say over here
you can use
server actions
in can you
open chat
where does it
say over here
you can use
server actions
on a CDN
what might be
the markup
of AWS
local server
immensely high
## [90:00]
sir
probably 90%
for AWS
probably 90%
other services
are a little bit
better
AWS is very
expensive
when will
the structure
of github
dsa problem
setter
or the structure
of the github
you can give
a PR
of all
that's actually
best
if you can
just show
a PR
of you know
explain the
segment once
again
so first
go through the
code forces
video
understand how
this is made
you know
how this
contesting has
been made
and then right
now you know
we're deploying
everything by hand
but eventually
what we should do
is we should
create a
Kubernetes cluster
where I mean
## [90:30]
the thing to
focus on really
is we'll be
starting a bunch
of judge 0
pods
judge 0 is a
code evaluation
library that we're
using which
actually evaluates
the user's code
we need these
number of pods
to be really
high if a
specific Redis
if a specific
Redis queue length
is really high
if this queue length
is 100
based on this
custom metric
we basically need
to scale up the
number of judge 0
servers
so what you need
to do is
create a cluster
which has a
deployment for
an API server
a deployment
or API
slash
next server
a deployment
for
## [91:00]
judge 0
which is
auto scaled
a deployment
for
Redis
which uses
a PVC
because Redis
needs to be
you know
persisted
and then
a deployment
for Postgres
which also
you know
uses a PVC
what else
there are some
extra services
like there is
this service
called
the scraper
or something
that needs to
be deployed
single pod
is fine
and then
## [91:30]
there is
another
that's it
really I guess
I mean if you
do this
one it's a great
start
the biggest
thing here is
how do you
auto scale
this will
need a
this will
basically need
a HPA
also
which will
depend on
a custom
metric that
comes from
Redis
now how can
you expose
this custom
metric over
to Redis
you can use
something called
Prometheus
or you know
this project
called
Kubernetes
event driven
auto scaling
gives you this
out of the box
so if you use
this out of the
that's fine
if you go to
the scalers
over here
you will see
amongst the
many things
that you can
depend on
you can depend
on Redis
lists as well
based on the
list of
## [92:00]
number of
things in the
Redis
list
now I don't
know if
judge0 uses
Redis
lists or
something else
but if it
does
you know
then you can
just
read through
what this
does
and you know
apply this
to the
then you have
to expose
a custom
metric via
Prometheus
and then
use that
in your
horizontal
port autoscale
difficult right
yeah I haven't
tried this
I just know
this is what
we have to
do
this is why
I want to
see someone
implemented
if not
we implemented
together
it's totally
fine
alright
cool guys
we'll call it
here
thank you everyone
for joining
Sweeper
here
or you might
server components
server components
also feels weird
if it might
happen you can
## [92:30]
do server components
but the logic
of server components
will probably be
running on the
client
a CDN
cannot execute
code
a CDN
should not
execute code
CDN's goal
is take a 5
forward
so if you
do have
server components
if they do
run some
server logic
it will probably
run the
client
that will be
the only
that's probably
what happens
you can't
really run
code a CDN
so that's
in it guys
I will see you
next tomorrow
where we do
some autoscaling
and try to
tackle this lab
that I talked
about
alright
bye bye
have a good
night guys
