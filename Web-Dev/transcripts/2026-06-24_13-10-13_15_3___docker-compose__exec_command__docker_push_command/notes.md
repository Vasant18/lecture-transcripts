# 15.3 | docker-compose, exec command, docker push command

## [00:00]
All right. Hi everyone. Let's go through the rest of Docker end-to-end. The thing that we
weren't able to cover in the live videos included this step number 14 and the very last step which
is step number 22 called Docker Compose. We'll cover both of these in this video. A prerequisite
for this video is the live videos from this week. So please go through 15.1 and 15.2 before
proceeding to this video. Let's get into it. Maybe even before slide 14, let's do slide 13.
This is something that we did not cover very well during our live class. So let's understand some
more commands in Docker, specifically docker kill and docker exec. The first command is
## [00:30]
docker kill, which as the name suggests is used for killing something. What are we killing?
There are only two things that we have really learned, right? It's either images or containers.
So the docker kill command is for killing containers. So if you run docker ps, you see I have two
containers running right now, a mongo app container and a mongo container. If I want to kill the first
one, I run docker kill container id and that will stop the first container. If I run docker ps,
you see I have a single container running. If I kill this one as well, you will see I have no
## [01:00]
container running anymore. That is what docker kill lets you do. This is different from docker RMI,
which lets you remove images. So if I run docker images and let's say I don't require the mongo
image anymore. I will never recreate a mongodb container for a long time. Then I can get rid
of this and reclaim 721 megabytes on my machine by running docker RMI mongo. It says mongo is still
being referenced by this container. So you can force it considering you already know that you don't
really need a container currently running the mongo image. And it says deleted this specific
## [01:30]
mongo image. If I run docker images again, you will see the mongo image is no longer here. In fact,
if I run docker run mongo, you will see it says unable to find image locally and it would pull the
image from docker hub. It does not have it locally anymore. That is what docker kill and
docker RMI let you do. The last one is docker exec where exec stands for execute. Let's say
I start a simple container. Let's say it's a mongo container. Docker run dash d mongo. If you want,
you can also add a port mapping. It does not matter for this example. If I start this mongo container,
## [02:00]
as you can see, it says unable to find image because I had just deleted this image a while back.
It's pulling the image and then downloading your image and then is most probably running it. It's
running it in detached mode, which is why it detached all of the terminal. But if I run docker ps,
you will see a mongo image is running on my machine. How can I run some commands inside this
container? Let's say I want to explore what the mongo container looks like. In the end,
what is this container? This container is, this is my Mac machine. This container is a small mini
machine inside it, right? How can I go into this container? How can I see what the file system
## [02:30]
looks like? How can I ls? How can I delete something? How can I do whatever I want inside this
container? And the answer is by running docker exec. Exec states, I want to execute
a command inside this container. So if I run docker exec container ID and a command, I think this
right would be wrong, but let's see, this is right. Docker exec inside this container ls and you will
see it shows me all the contents in the working directory of this mongodb container. Let's try
that one more time. Docker ps, I have one mongodb container running. Docker exec container ID,
## [03:00]
let's say pwd, which was your current working directory, which it says here is slash. So this
way I can run a single command inside the container. But what if I want a shell like this inside the
container? What if I want to get bash access inside the container and run multiple commands inside?
In this case, you should run docker exec dash IP, which means run it interactively so that it does not
exit out after the command runs. The container ID followed by slash bin slash bash. This basically
means you want to create a bash session on this container ID. Now if I run ls, I can go into a
## [03:30]
folder. I can look at the other folder. I can keep exploring this, you know, mongo container. I'm
right now inside this container. I'm running all of these commands inside. If I delete a folder, let's
say it gets deleted from this specific container as it says resources busy, you know, you cannot remove it.
Let's say, what can I do? I can maybe some file I can remove here. CD bin RMPR. There you go. I ran RMPR,
it deleted it. And now it cannot find it. But where am I deleting these files? I'm deleting it inside the
container. My Mac machine is untouched. I'm not running any command here. I'm running a bunch of commands
## [04:00]
inside. If I type exit, I exit out of the container. And now I'm in my Mac again, and I can run ls or whatever
I want. So what's the command? It's docker exec dash IP container ID slash bin slash bash. This is the most common
use case of exec where you'll, you know, you'll go inside the container and try to see what's up.
If you want to, you know, debug a container, let's say, see if your code is inside. This is the only
place I've, you know, used exec in docker. But as you saw, you can also run commands without
running it in interactive mode. And you don't, you know, need it only to run it in interactive mode.
You can run one off commands as well. Cool. That is what docker exec lets you. Now, let's move on to
## [04:30]
pushing to docker hub. All right. Next up, let's understand how can you push your images to docker hub.
What do I mean by this? I basically mean, if I go to docker hub Mongo,
you can see this Mongo image that probably someone from MongoDB team created.
This is an official image that they have pushed. And you also saw how you could pull this image
on your machine by doing something like docker run Mongo or docker pull Mongo will actually pull it.
But even if you don't pull it and you run docker run Mongo, if you don't have it on your machine,
## [05:00]
it comes by default. It will show you a log that says, don't have it. I'm pulling it.
And it actually runs it. This is how you get the Mongo image. But wouldn't it be nice if you could
create your own image and let other people pull it very similar to how you push your code to GitHub,
or you push your library to NPM. You can push your images to docker hub so that other people can
pull and run those images. What is the benefit of doing this compared to pushing your source code
to let's say GitHub, this source code, when people pull, they have to do 10 different things to
start the project. When they pull an image, they have to do nothing. They have to just
run docker run and the name of your image and everything works. So that's the benefit of
## [05:30]
pushing your image to Docker Hub. How can you do it? Step number one is simply signing up on Docker Hub.
This isn't the only registry on which you can push images. AWS has its own registry,
GCP has its own registry. This is a popular one or, you know, the one that I'd probably
use right now because it's maintained by Docker. But just like GitHub, GitLab, Bitbucket are many
places where you can push your code. Docker Hub, AWS has its own, GCP has its own,
are various registries where you can push your images. As you can see, I have a lot of images already.
If you have just signed up, you won't have any image over here. So you can create a repository.
## [06:00]
This repository is very similar to how you create a repository on GitHub. Give it a name. But notice,
it's part of a namespace. This namespace will become important eventually. This namespace is my username
and the repository name, let's say, week 15 plus. And let's make it public. I think you can create
a private one on the free Docker account. And if you want more than you have to pay, that's how they
make money. But yeah, let's keep it public for now. And as you can see, it says it has created a
repository for me and it shows me the command of how I can push to this specific repository. There are a few
## [06:30]
things here in this command to try to break down this command a little bit better. It says, bro,
whenever you want to push, just type Docker, push, and this very big name. Notice it has 100x devs
first, slash, and then with week 15 plus. So your image is namespaced. If you do push it like this,
and we'll come to what tag name is eventually. But if you push it like this, whoever is pulling
it or whoever is running it needs to run this. It needs to be prefixed by 100x devs. This is to make
sure you don't pollute the main namespace of Docker. And you know, you are not able to create
official images like Mongo. You will always have the 100x devs or whatever your username is prefix.
## [07:00]
And inside that prefix, you can put whatever you want, but you cannot push to the root prefix,
I guess. If you want to do this, you have to mail the Docker team, I think, or you have to have a
very big paid account. I don't know one of the two things. Most users, free users, even paid users,
cannot just take the global namespace. They need to have their username prefixed along with the
custom image name that you might have. The second thing you'll notice here is something called the
tag name. If you remember, let me open one project from, I don't know, week 15,
which has a Docker file. So this is a simple, this one doesn't have a Docker file. Week. It does,
but why does it have a raw angle? Let me open a different one. 15, live 2.2. Let's open this.
## [07:30]
All right. I opened the project up in Visual Studio code. If you look at the project, it's the same
project we did in the last video, a simple express application, which exposes two endpoints, one to
save some data of a user, one to get all the users that exist in a database and a simple db.ts file
that basically exports the Mongoose model based on this schema. The important thing here is the Docker
file, which if you look at it, it's a very simple Docker file for a node.js project, base image,
node version 20, working directory slash app, copy over the package files, run npm install, copy over
## [08:00]
the rest of the files, run npm run build, expose the 3,000 port end node.dist index.js is the
final command that runs when the container starts. If you don't understand the structure, you should
probably go through last week, the last two videos. The question comes, how can I create an image out of
this so that I can push it over to this Docker hub repository that I had created. I need to build the image
somehow and push it over here. It already gives me a hint. It says Docker push. This should be your image
name and it says colon tag name. This tag name is something we haven't really seen much. So let's
try to first build the project. Docker build dash t dot we have to give the tag name over here. Until now,
## [08:30]
we were giving names like Mongo underscore app or you know, whatever name you want to give. But since I
have to push this repository, this image eventually here, the name I would give to this specific image would be
this 100x devs slash week 15 plus. So when you're creating your image, make sure you're tagging
it with not exactly tagging it with, you're giving it this name dash t space. This thing actually means
you're giving the image this name tag is something else we come to very soon. When I build this
and do a Docker images, you will notice you make this full screen here. You will notice I have
## [09:00]
a new 100x devs slash week 15 plus image created. This specific image. Now I can push over here. If I simply run
Docker, maybe even before pushing it, if you want to try to run it, you can run, you know, Docker run
100x devs slash week dash 15 dash class. And you know, it shows something is running on port 3000.
I did not add a port mapping, which is why I don't see anything on localhost code 3000. But if I do add
port mapping, I'll see it here very soon. As always, my image has dangled. Sorry, my container is running.
## [09:30]
So let me quickly do a Docker. Let me show you what I'm doing. I'm basically trying to exit the image out.
So I created another terminal. And here in this terminal, I'm going to do a Docker kill. Let me stop everything.
Now, if I go back to the original terminal, you'll see this has exited. And now I know that the
application is able to run. What I want is for everyone to be able to run this application. And so
I'm going to push this over here. It's as simple as doing a Docker push and the name of the image.
I already have this image. I already have the 100x devs slash week 15 class image
## [10:00]
here. And as you can see, it says repository, this tag latest. We'll come to what this tag is
very soon. But for now, I can simply do Docker push and name of the repository. And this will work
if you have logged in in Docker IP. You first have to make sure you log in in the Docker CLI. So
run Docker login and put your credentials over here. In my case, it said log in the series because I've
already logged in. But if you haven't put your username and password here, if you logged in via
Google, if you logged in via Google, Facebook, you use some single sign on, then you'll have to go
here into my profile and create a new, what's called, let's see, not my profile,
## [10:30]
my account. You'll have to go to my account, click on security and create a new access token
that has read, write, delete access. Maybe just write access is also fine. But you need to generate
this and then you can use that as your password if you use single sign on. What is single sign on?
Log in with Google, log in with Facebook. Because if you did a login with Google, you have no password.
So create an access token if need be. If you have a password, just put your password over here.
And then your Docker CLI has access to your account and you can run the Docker push command.
If I now run the Docker push command, you will see it says pushing this thing over here.
## [11:00]
And now if I refresh the 100xdev/v15 class, and go to tags over here, you can see it says tag latest was just pushed.
We see one image was pushed right now. I don't know if there will be future images,
but this one image is over here. It is tagged with latest. Harkeerath, you did not tag it with latest.
## [11:30]
You tagged it with 100xdev/v15 class. No, this is the repository name. When you are doing a Docker build, this is the repository name.
The tag that gets attached, if you don't give it anything special, then the tag that gets attached is latest.
As you can see, it says, this is the repository name and the tag is latest.
Or if during build, I did something like this, if this is the repository name, colon tag is let's say version 1, v1 or v1-dev.
## [12:00]
Then the image that is being created will have a, as you can see, I have the 100xdev/v15 class with v1-dev tag.
I also have it with the latest tag. So I have two different variants, two different. I have tagged the images differently.
This is the latest image, this is v1-dev image. Let's say I make some changes, then I can create a v2-dev image.
Why is this useful? Because you have a, on the same repository, you have multiple versions of your image.
This will happen, right? As your application grows, you add more code.
You will be pushing more and more things to Docker Hub and you want all of those versions to be tagged.
For example, if I go to Mongo, Docker Hub, you will see it has latest tag, fifth version tag, 5.0.25, 5 focal, 5.0, 5 focal, 5, 4.4, 4.3, so on and so forth.
## [12:30]
It has multiple versions of MongoDB, right? It keeps on getting better and better.
And every time they reach a certain version number, let's say, they push it to the, they push the new tag to Mongo.
Similarly for us, as our application grows, we can tag our application with, you know, a lot of times this is your commit ID.
If let's say you're pushing your code to GitHub.
And then every time a new code change is made, you might just push each one of these code changes to Docker Hub.
## [13:00]
And a lot of times this ID that you see here is what's used as the tag so that every version, every commit is tagged with this ID.
So it depends on, you know, what, how you want to push your code, how often you want to push your code.
You might be like Mongo and say, okay, I will only push major versions.
Okay, 5 I will push and then 4 I will push, then 3 I will push, only certain versions I will push.
Or you can be like, bro, we will push on every commit to GitHub, depends on how your CI/CD pipeline is, how you deploy, how often you deploy to Docker Hub.
The thing to know is, okay, what exactly is a tag?
And a tag is just a way to tag an image.
Okay, this is the repository, we're eventually pushing it here, but it's tagged with latest, it's tagged with v1, it's tagged with something else.
## [13:30]
And when you're pushing, then you can also do:v1-def.
So if I now refresh this, you will see it has the latest version and it has a v1-def version.
Can you now guess what this 20 means?
It basically means the tag, right?
If you go to the official node image, if I go to node Docker Hub, when I'm saying from node 20, it is pulling this 20 tag from here.
If I filter tags and search for 20, there's a bunch of them, but you get the idea.
## [14:00]
The image that is being pulled is this 20th version wherever it exists.
And if I pull the 20-alpine version, it will pull the alpine tag from here.
So it gives your end user the option to select a version of your application in this base image.
And when you're running it also, you can run Docker run mongo, which will get the latest tag.
Or you can run, let's see, you can run something like docker run mongo: let's say 4.4.29, this version right here.
I might just want to run an older version.
And as you can see, it says unable to find this image locally.
Even though I have the latest image of mongo, I have this one.
## [14:30]
I did not have this 4.4.29, so it's now fetching it from there.
I'm going to cancel it.
I don't want more mongodb images on my machine, but you get the idea.
This is how tagging works.
And as I said, if you have real CI/CD, which stands for continuous integration and continuous deployment,
you will have on every commit, I repeat, on every commit,
and this might sound very confident, every commit you're pushing an image.
Yeah, you also have expiries, so you don't have to worry about, oh, this will take so much space.
But on every commit, you push to Docker Hub with this thing as the tag.
This is like standard practice, you might see.
Whenever you are, let's say, sending your code base with the image created to Docker Hub,
## [15:00]
and then eventually pulling it from Docker Hub in your Kubernetes cluster.
We'll do all of this eventually.
But basically, this is like a common pattern in a lot of companies.
On every commit, this is your GitHub.
Anytime there's a new commit here, it'll spawn an Ubuntu container, let's say,
which will create an image and push that image over to, let's say, Docker Hub.
And then your Kubernetes cluster that's, let's say, running in, you know, AWS,
which has a bunch of small machines.
## [15:30]
We'll be pulling the latest tag from here or pulling, you know, whatever the commit version
might need, whatever the latest tag you might have pushed over here.
This is like something we see eventually, GitHub, and that's the benefit of using tags.
The other benefit, as you know, is, you know, a repository like Mongo, these tags let the end
user select what version of Mongo you want to use.
So they're like two different use cases, right?
One is K, if you have, if you have a repository like Mongo that everyone's using,
then you will tag it with five, whatever version of Mongo is running over there.
If you have your own code base that you want to, you know, deploy using this architecture,
then you usually tag it with the commit ID. And also every time you push, you tag it with the latest as
## [16:00]
well. You can have multiple tags on an image. And then whenever an image is pushed, the latest
tag is pushed here as well. If you don't understand this, it's fine, but eventually you get to it.
That is how you push an image. Now that you've pushed an image, I pushed twice over here,
200x def slash v15 class. Now, even you, even you who don't have this, who doesn't have this image
right now, can go to your terminal and run, Docker run this thing, maybe add the port mapping,
dash v3000:3000. So even if you run this on your machine, it will fetch this image,
just like it fetches Mongo and run my complete node.js application in your machine in a single
## [16:30]
gig. So that's, you don't usually do this. Can you write node.js code and you share it with your
friend? You know, usually if you have a node.js image, you're deploying it to a Kubernetes cluster,
you're deploying it to your AWS machine, but that's what takes us right now. As you can see, you can,
if you were in a live class, since I have pushed it here, all of you would have been able to run this
specific image locally. First, not the last concept in Docker, I think there'll be a few videos after
this, but the last concept for this video is Docker Compose. This is important for number one,
when you're creating your own project, you should use Docker Compose. Number two, when you're setting
## [17:00]
up a bunch of projects, the maintainers of those projects have used Docker Compose. So you need to
understand how it works. In fact, if you go to the CMS code base, you will see there is a, if I type
this correctly, Docker Compose file at the top, the root folder. There's also a Docker file. Docker
file should be mildly familiar by now. Of course it does some, you know, Next.js specific stuff,
but very straightforward, right? Node image base directory, copy things,
mpm install, copy the rest, expose the port. But there's another file called the Docker-Compose
file. Let's try to explore it a little bit. And then we'll eventually see what it does. But if you
## [17:30]
look at it, number one, it is a YAML file, WML. What is a YAML file here? It's basically very similar to
JSON. It has a key, for example, version and a value, which is a string. And then services is a key,
the value of which is a very big object, just like JSON, right? If I put this here on the left,
if I put this on the right and try to write some JSON here on the left,
I can write something like this version 3.5 services app
## [18:00]
build, dot, so on and so forth. Like this YAML and this JSON are both a bunch of key value pairs.
Now the value can be a string, the value can be an object, so on and so forth. The idea is that
they let you describe data in the form of key value pairs. When you're creating a Docker-Compose file,
you have to create it as a YAML. Why not JSON or just the people who created Docker-Compose,
or generally Docker in DevOps usually. YAML is the preferred format for key value pairs.
That's the format of this Docker-Compose file. It's very different from the Docker file, right?
## [18:30]
Docker file is a simple textual file top to bottom. This has inundations based on, you know,
which level of key value pair you're at. Services is an object, which is why it's inundated to the
right. And then app is an object, which is why it's inundated to the right. And then build is
simply a string, container name is a string, so on and so forth. That's how this YAML file has been
created. We'll try to understand each of these things, but I hope you understand how a YAML file is
generated. If not, I'm sure you can find a document, a video that shares, you know, what are YAML
files? What's the high-level? It's a bunch of key value pairs, very similar to JSON. Every YAML file,
you can convert to a JSON file as well. The question is, what is the format of this YAML file?
## [19:00]
What is services? What is app? What is version? And why do you need a Docker-Compose file? What
problem does it solve? Let's try to understand that next. A Docker-Compose is a tool designed to help
you define and run multi-container Docker applications. Why do you need Docker-Compose?
To run multi-container Docker applications. Compose, the name itself says you're composing multiple
containers. If you have a full stack application, like we did in the last video and even, you know,
in this specific video, there was a Node.js container that we would start. There was also a
## [19:30]
MongoDB container that we would start. In fact, we would attach the MongoDB container to a volume
and we would connect the MongoDB container and the Node.js image via a network. This was the
standard flow that we had followed to create a multi-container app. Our application, if you want
to run it locally, you need to start Mongo, you need to start Node.js, you need to have a network,
## [20:00]
you need to have a volume. Only then does our full stack application start locally. In the future,
we might have more services. Let's say there's a small Golang microprocess that does something.
Let's say there's a small Kafka container that you need to start. So on and so forth. You could have
multiple containers all talking to each other. You might need multiple networks. You might need
multiple volumes. How would you write all of this in a single file? Wouldn't it be nice? Okay,
rather than running Docker run Node.js first, and then Docker run MongoDB, and then Docker create
## [20:30]
network, and then Docker create volume, and then another Docker command, another Docker command.
What if you could describe all of this in a single file? So you have to run a single command to start
all of them. That is what Docker Compose lets you do. Before we go to the file, let's look at how would you
It seems like this is not updated. Let me refresh. There you go. How would you do something like this
in the pre-Docker Compose days? Let's say Docker Compose does not exist. How would you create a
simple MongoDB plus Node.js application? It's not complicated too much, but you know,
simple Node.js application which has MongoDB. How would you start everything? You would first
create a network. Let me do that.
## [21:00]
Docker network create, and name it whatever you want. I'm going to name it harkirath_network.
After the network is created, you would create a volume. After the network is created, I will create
this blue volume over here. I'm going to call it harkirath_volume. Then I will start a Mongo container,
which will be this specific container right here. I need to mount it to the volume. I also need to
## [21:30]
connect it to the network. So if you look at the final command,
it looks something like this. Let me just type it out. Docker run dash d dash v harkirath_volume,
dash dash name. Let me call it harkirath_mongo. And then dash dash network. It was harkirath_network.
Is there anything else? No. Mongo. Harkirath, where is the port mapping? If you remember,
I told you in the last class, if containers are talking to each other, then you don't need to
## [22:00]
expose this on the host machine. Containers can directly talk to each other without any
port mapping. Port mapping is for this guy to expose it to the host machine. We don't want it
exposed on the host machine, let's say. We simply want this container to be able to talk to this guy,
which is why single network is used. Command one more time. Docker run in detached mode on this volume
with this name on this network, the mongo image. Image has been started. What is the next command
I need to run? I need to start this node.js image. Before that you need to build an image as well. So
we can again go through our example of a simple node.js application, which has mongodb data in
## [22:30]
db.ts and a bunch of routes, which are created a while back. Let me get them back in this index.ts file.
The same mongodb image we've been, or sorry, the same node.js code base we've been working with for a
while. First, you need to build the image. So docker build dash t harkirath_image. I'm using,
I'm prefixing everything for harkirath with harkirath for this specific example. Now that this image
has been created, I'm going to run this final node.js container. So docker run harkirath_image,
but what do I need to attach it to? I need to attach this to this network. So dash dash network
## [23:00]
harkirath_network and this needs a port mapping because I want the end users to be able to
talk to this node.js application from port 3000.
I want to allow the end users to be able to talk to it on port 3000, which is why I'm going to also
add a port mapping. Is that it? I think that's it. Do we need anything else? Probably not.
## [23:30]
I will not start it in detached mode. I'm just starting it, you know, natively on the browser,
sorry, in the terminal. I'll run this. I don't see a log here that says connected to mongodb,
which tells me there's some bug somewhere. But let's see if, you know, I'm able to open the
backend application. Seems like it doesn't connect to mongodb. We can quickly debug why. Oh, I know why.
The reason is the mongodb URL that I have here in Visual Studio Code is a localhost. I need to
replace it with the image name, the name of the, you know, the image name, the name of the container
that's running mongodb, which in my case, I think was harkirath_mongo. So if I replace it with harkirath_mongo,
## [24:00]
if I rebuild the image and now try to run it again, let me close the existing container.
Now let me try to restart it. This time it should work with the database connected. So this is how
you would start a multi-container application without Docker Compose. This is great. There's no downside
to this. The only problem is if you're giving these instructions to a new developer, let's say,
they have to do 10 different things to, you know, start the application. They need to understand,
## [24:30]
okay, the mongodb database, they need to run a bunch of commands. What if they could run a single
command that would bootstrap everything that would start all the containers, create the network,
create the volume, attach this to this volume, attach this to this network,
would it be nice if you can write a single file where you can describe all of this? And the answer
is yes, it would be nice. And that's exactly what Docker Compose lets you do. Docker Compose lets you,
with Compose, you can use a YAML file to configure your application's services, networks, and volumes.
## [25:00]
Services, as in the containers, networks, this thing right here, and volumes, this thing right here.
You can configure all of that with a single YAML file. Then with a single command, you can create and
start these services from your configuration. So in the end, for an application like this,
where you have a mongodb image and a backend image, the Docker Compose file would look something like
this.
Again, it's a YAML file. First, you should understand YAML, and only if you understand key
value pairs in YAML, should you aim to explore this file. The YAML says, bro, we are using version
3.8 of Docker Compose. This is just as Docker Compose as an application grows, this version keeps on going
## [25:30]
up and up. And I have two services. What are these services? These are the containers that you're
starting. How many containers do we need? Let me open these two side by side. We need container number
one to start Node.js, container number two to start MongoDB, which is why you will see it says services.
I have two services, a MongoDB service and a backend service. If this syntax seems weird,
services colon is similar to creating an array in JSON. This is the first value of the array,
and this is the second value of the array. If this seems weird, try a few conversions from
your YAML files to JSON files in JackGPT, JSON files to YAML files in JackGPT, and basically try to
## [26:00]
see if it, try to see how they're both the same thing. It's just a different way to write key value pairs.
Let's look at the two services that we're starting. What are services? These containers. The first one
is called MongoDB. This one right here. The second one is called, I've called it backend 2.2. You can
call it backend. There was a reason I took the screenshot at the wrong time. So you can name it
whatever you want. And then for MongoDB, where does the image come from? What is the image called?
If I open the terminal, what do I start Docker run Mongo with? It's this image name right here,
## [26:30]
and I don't want a specific tag, which is why I've written Mongo. Similarly, to describe the image that you need,
you put it in the image tag. What is the image for the second one? I've called it backend 2.2,
because that's how I will compile my final image. We'll see this very soon. But if you,
if you are compiled image, when you ran Docker build locally, whatever name you give to your
image is the name that you need to put over here. Let me quickly do that. Let me go to projects and week
15, live 2.2, which is the same MongoDB project that we had. And let me build this
using Docker build dash D dot and name it backend 2.2. Sorry, backend 2.2 dot.
## [27:00]
And now I have an image that's called backend 2.2 as soon as this finishes.
It takes a long time because I had removed MongoDB. So it's bringing MongoDB locally to my machine.
Sorry, not MongoDB. Node. Yeah, there you go. We'll wait for some time for this image to build.
And there we go. We have a backend 2.2 image built. So rather than running back Docker run dash P
3000 colon 3000 backend 2.2. I'm doing this. I'm saying backend 2.2, please use image this thing.
## [27:30]
This is the name of my container. The thing that I would give using the name tag. If you remember
that you are giving names to these containers, so they can talk to each other. That is what this name is.
Depends on MongoDB. This one's slightly important. Okay, this image depends on this image so that
only when this image actually starts and finishes starting, should you start the backend 2.2 container else
what will happen? This guy will start when the MongoDB image isn't ready, which is why this
depends on tag becomes important as you have a bigger application as well. If you have, you know,
a service which depends on multiple things, let's say it's dependent on a Kafka instance as well,
then you would have two values over here. This is an array. This depends on MongoDB and another thing.
## [28:00]
And if you have other services that this depends on, you would put their name over here. Lastly,
port mappings. We only have one right now. If we have multiple, again, this is an array. You can add
multiple dash 3001, 3001, 3002, 3002, below it. As long as the inundation is right,
these dashes represent various values of an array. And lastly, an environment variable,
which basically overrides mongo_url to this thing right here. Notice this mongodb is the same
as the container name over here, because that's how containers communicate, right? If they are
connected via a network, then they talk to each other using the container name. And the container
## [28:30]
name for this guy is mongodb. You might ask us, where did you connect them using a network?
Which is a great question. I have not written a network over here anywhere. If you go to mongodb,
I've written image, the name of the container, the port mapping and volumes. I have written a mongodb
data volumes needs to point to slash data slash db over here. Just how we used to do, let's see,
we used to do this docker run dash dash volumes mongodb_volume, mongo, just how we used to put
volumes here as an argument in this command. In a docker compose file, you put it here,
## [29:00]
all the volumes that you want mapped. For example, mongodb volume slash data slash db,
you can put them over here as an array of volumes. And this mongodb data, this volume name,
you can put at the end. So that docker compose also runs the command docker volume
create mongodb_data. So this thing that you see at the end creates the volume.
This thing that you see at the end actually creates the volume. And this tag that you see
over here actually attaches the volume to mongodb. So this might seem a little confusing.
So let's try to write this ourselves in our project. So let me open the week 15 to live.
## [29:30]
This looks like the right one. Let me read everything. Let me start to write everything
from the top. I of course don't remember the syntax. So I will copy paste,
but let's try to go line by line. Number one,
version. The version of docker compose we want to use. In the future 3.9 comes,
4.0 comes. We will write those versions and our YAML will also change based on whatever
specification that version of docker compose has. Services. What all containers do I want?
I want a mongodb container, which runs the mongo image. And I'm going to name this specific
container mongodb. And the port mapping it needs to have is 27017. Needs to point to 27017.
## [30:00]
If I need more, I can add more over here. So on and so forth. And then finally, volumes,
mongodb_data points to /data/db. This much, this part is the same as me doing
docker run, dash dash name, mongodb dash p 27017: 27017 dash dash v mongodb_data/data/db mongodb.
Rather than running this single command, what am I doing? I'm saying I'm going to write this
## [30:30]
specification in a file. So that eventually docker compose understands and converts this
into this command and runs it. That way, I can describe multiple docker run commands in the same
file. That's the benefit of using blocker compose. Now that I've written the first service, which again
is a key value pair. It's an object services. Services is similar to an object, which has, you know,
mongodb as the first key, and then whatever backend application as the second key. So again,
if you want to convert this into this YAML into a JSON file, you should try it, put it in chat
GPT and give you, you know, this convert it to JSON. Both do the same thing. Both are like ways to
represent key value pairs. Second thing we need is backend, we can name it whatever you want.
## [31:00]
Image that it will use is backend. What was the name of the image that we created?
Docker build backend 22. Whatever is the name of your image when you're creating it for your own
application is what you need to put here. Container name. This is not needed here,
but let's just name it backend application. Ports. This one needs to have a 3000:3000. Notice,
ports isn't a string, which is why, you know, here image is a string, container name is a string.
Ports isn't a string. It is an array, which is why it's represented like this. That's how you write
arrays in YAML. It doesn't need a volume. Does it need anything else? It does. You can put environment
## [31:30]
variables here. Probably a good idea to do that because if you go back to the code base and you
go to the Mongo, not go back, go to the code base here. And if you open the source/db.ts file,
you will notice we get mongourl from process.env.mongourl or this default URL. So if a mongourl is
injected by Docker, that mongourl is what will be used. And otherwise there's this default URL,
which ideally should be, you know, localhost. So why not inject this mongourl such that
it represents what? Mongo colon slash slash the name of this container, MongoDB colon 27017. Because
## [32:00]
if you remember, whenever two containers are communicating with each other, whenever two
containers need to talk to each other through a bridge network, they're able to find each other
by the name of that container. If you remember from the last class, I mentioned this guy talks to this
guy because whatever is the name of this guy, if I write ping mongodb or whatever the name of this
container is, this ping will respond to, you know, the IP of this other container. And that's how these two
containers talk to each other. The mongodb name resolves to this IP, similar to how localhost
## [32:30]
resolves to some IP or google.com resolves to some IP. So what am I doing? I'm saying, bro,
I'm going to inject this mongodb URL. Of course, this looks incorrect or maybe not.
MongoDB colon slash slash this looks right. Such that this container name and this name is same.
If I rename this to mongodb123123, then of course, this needs to change as well. This name
represents this dash dash name argument over here. All right. And lastly, two things that I left is,
Akirath, where did you create the volume and where did you create the network? These two things you
haven't done. And the answer is whenever you have multiple services in the same Docker Compose,
they are by default attached by a network. Docker Compose creates a network for them and says, bro,
## [33:00]
you are all going to be in the same network. So whenever it starts, it starts them in the same
network and then you can already reference each other by your names. Volumes though, we have
accessed the volume over here, mongodb_data. We haven't told Docker Compose to create it. We
haven't told Docker Compose to run Docker volume create name of volume. And the way you can do that,
we can tell Docker Compose to create a volume is by doing this volumes, which is another top level
key. Not top level, maybe it's top level. Yes. Just like services is a top level key. The second
## [33:30]
top level key is volumes, which you just have to give the name of the volume, which in our case is,
what is our volume named? mongodb_data, cool and nothing. You don't have to give it a value.
Similar to, you know, doing in JSON, doing ASD colon undefined, let's say.
So this is the key that you've defined. It doesn't need to have a value. And that is how Docker Compose
understands that you want to create one volume. If you want to create another volume, you can do
that here, mongodb_data2, so on and so forth. We're not referencing the second volume anywhere,
but if I do reference it somewhere, let's say I add a volume here, then, you know, I can reference
this thing to map it to whatever folder inside my backend container. But for now, this is our volume.
## [34:00]
If this seems weird, let's convert this into JSON. Let's Google YAML to JSON converter and see if you
understand JSON a little bit better. There you go. If I convert this YAML to JSON, this is what it looks like.
Create an empty JSON file here and open it up.
Version 3.8. Services, the first key is mongo, which has image, container name, ports, which is an
array, volumes, which is an array. And then backend is the second service, which has image, container
name, ports, which is an array, and environment variables, which is an array of objects, which
## [34:30]
has key and value. Lastly, volumes, mongodp is null. You just need the name of the volume that needs
to be created. You don't need a value, which is why, you know, it has null over here. And when you
went to the Docker Compose also, it only had the key, did not have a value. That is how you write this.
Docker Compose for a project which has two services.
How to start this project is a different question, but I hope at least understanding
how you compose a Docker Compose file is clear. If in the future we have Kafka, let's say we can
add another service here called Kafka. Image will be the official Kafka image. And then, you know,
it will also require port mapping on whatever port Kafka is exposed on. And it's a good idea to
## [35:00]
attach it to a volume as well because Kafka also has some persistent data stores from time to time.
But our application is pretty simple, mongodp and backend. This is how you started. Question is,
how do you start all of these containers? How do you make sure that all of these containers,
the volume, the backend, the mongodp, and the network, all of them start? And the answer is,
as long as you're in the folder in which the Docker Compose file is present, docker compose up is the
command you need to run. Docker-compose up, which means start all the services mentioned in the Docker
Compose file. Let's see what happens here. It's taking a long time. And it says, must be a string or
## [35:30]
environment. Let's try that one more time.
Services, dot backend, dot environment, dot zero, must be a string. Is the syntax of this thing
incorrect? Oh, environment must be a string. So it's not an array. Let's see what that does.
## [36:00]
It did start it. I already have a container named mongodb. And we'll also see why this was not an array
very soon. But before that, let's see, there's a name conflict. I already have a container named mongodb.
So let me name this to mongodb, one, two, three, one, two, three. And let me change the
container name here to mongodb, one, two, three, one, two, three. Let me try that one more time.
Now if you look at it, it says container created, container created, attaching to backend application,
## [36:30]
mongodb. This is attaching to the network, to the network, I'm assuming. And if you look at the logs,
it says mongodb, it was not able to connect to, which basically means this URL is probably incorrect.
I had a feeling it was incorrect. Let's see. mongodb:/, what's the URL here? mongodb:/, there you go.
Let's try that one more time. Now if you see, it says mongodb connected.
If I go to localhost:3000, I have my backend application running. So now I have two containers
running, a network that is connecting both of them and a volume that is attached to this mongodb
## [37:00]
one, two, three, one, two, three container. If I try to explore all of this, if I do a docker ps,
it shows me two containers are running. If I do a docker volumes ls or ps volume ls,
you will see I have, what was that volume called? mongodb_data.
The key volume is same. There you go. week15live22_mongodb_data. I have this volume that is created. It is
prefixed by the name of the folder I was in. This is the volume that is being used. And what is the
networks that we have? We have a week15live22 default bridge network that was created. Again,
## [37:30]
this you did not have to mention in the docker compose file. It automatically creates a network
and attaches all the services. So this network was created automatically. The image I had to write
over here. If I had another image here, let's go data two. And if I do a, if I restart this specific
containers, the way you can do that is exit out and then rerun docker compose up.
## [38:00]
And now if I look at the final volumes that I have, I should have a mongodb data two volume as well.
mongodb data. I don't have a mongodb data two volumes because I haven't referenced it most
probably. So let me reference it here. Data two slash data.
And now as you can see, I have the volume. I also have the mongodb_data two volume because
I've defined it here and I've also used it in one of the containers. And that's it for docker compose.
## [38:30]
At this point, there are a few other things you can do. For example, you know, a lot of times you don't
have the image for the backend container. You want to buy this backend container.
This backend container shouldn't use a backend to do image. It should
build from the Docker file in the current folder. If you want, the backend should build from the
Docker file in the current container, which means it should, when Docker compose starts is when it
should rebuild an image from the Docker file in the parent folder, or, you know, you want
Docker compose to run the Docker build command. And you don't want to run it independently.
## [39:00]
It's when you can do a build a dot rather than doing an image, something it basically says,
okay, you want to, you want Docker compose to build the image as well. You don't want the user to run
a command to build the image separately. So if you do this and you run docker compose up,
you will see it actually builds the image first, because I said build a dot, which means build
the Docker file from here. And then everything else remains the same, but rather than giving an image
name, I told it to build the image from scratch here. And as you can see,
MongoDB connected, which means it was able to build the image. All right. That's it for Docker compose.
At this point, I would urge you to open a few Docker composes across various projects and you know,
## [39:30]
try to look at them. They'll generally look very similar. MongoDB will have a bunch of services,
will have volumes at the very end. And the best part is all you have to do is run a single command
now to start everything in a project locally. You don't need to start MongoDB separately.
You don't need to build the image separately. You don't need to run all the five run commands.
You run a single command, docker dash compose up and it starts everything. That's the benefit of
using Docker compose. The name itself has compose in it, which means run multiple images together.
That's all I had for this one. I'll see you guys in the next one. Bye-bye.
