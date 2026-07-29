# 15.1 | Docker part 1

## [00:00]
engineer. It's not technically part of your role. Back two years ago, you know, when companies would
have a full stack team, a front end team, a back end team, a DevOps team, today it's very highly
convoluted who is what. And for that reason, I feel it's good, probably bare minimum expectations
for a full stack engineer to know about Docker. So that's what we'll be covering today. The other
benefit of using Docker is if you are using Docker, you can set up open source projects easily on your
machines compared to if you don't know what Docker is. That's the high level of why we want to go
through Docker. The code is present here on a track called Docker end to end on projects.100xdevs.com.
Today we'll try to cover some beginner stuff, as in enough to, you know, do Docker in most cases.
## [00:30]
Tomorrow we'll do some advanced things which are, they're not needed for a long time and, you know,
very theoretical things. But today's pretty actionable, which basically means, you know,
if you go to today's class, you're pretty much okay with Docker for a long time. If you want to dive
deeper into some internals of Docker, not exactly internals of Docker, some advanced concepts,
then you can attend tomorrow's class as well. Feel free to skip tomorrow if you feel like it because,
you know, yeah, those things are not really needed. You don't really have to worry about them for a long
time. Let's kick things off. First thing, why Docker? Why do you need Docker? Why was it introduced?
And I'll give you some jargony answers right now. These will come back to you later on when we reach
Kubernetes and container orchestration. But Docker, or more specifically containers,
## [01:00]
there's a big difference between these two. This is a company. This is a more generic concepts on
machines. Both of these things are sort of important for a few reasons. Reason number one,
is if you've heard of Kubernetes or generally something called container orchestration,
you cannot understand this until you understand these. So that's the first reason,
unless you understand Docker from the high level, actually not even from the high level really well,
you won't be able to, you'll get very confused in Kubernetes because there are 10 different
things to learn here. This is a prerequisite for that. Number one. Number two, if you want
to run processes in an isolated environment and what isolated environment means, we'll come to very
soon. But if you've seen my Replit video on YouTube, if you've heard me build lead code in the past,
## [01:30]
I've kept on saying one thing, which is you should run code in an isolated manner, whenever you're
building something like Replit or lead code. Docker lets you do that or more specifically containers,
let you run code in an isolated environment. There are many benefits to this, to run code in isolated
environments. I can name a few. If you have one very big EC2 machine, if you have isolated environments,
you can run 10 different applications on them. And those applications can't talk to each other.
They're very isolated. So that's the benefit of using containers. There are 10 different benefits,
you know, that you'll eventually understand as you begin to continue those applications. But these
are the ones that really pop off initially starting projects locally and starting auxiliary services
## [02:00]
locally. What do I mean when I say projects? I mean, any open source project, if you look at,
if you look at our website, if you look at cal.com, if you look at WSS, I'm sorry, WSS maybe,
but most projects will have what's called a Docker file. They will make it very easy for you to
start the project locally. So you can start contributing using Docker. So that's another benefit.
And what do I say when I say, what do I mean? When I say auxiliary services,
these are things like Postgres, Docker. In fact, there is a whole video and track
that's called actionable Docker somewhere here. Let's see this one right here. There's a video
as well that basically takes you through how you can start auxiliary services locally using Docker.
## [02:30]
So that's another benefit of knowing Docker and understanding it. These are just like few
of many benefits of Docker. We'll see a lot of these as time goes back. Number two,
before we start and understand Docker, we need to understand what containerization is. As I said,
this is not Docker specific. Docker isn't the only technology that lets you create containers.
Containers are something you can create on a Linux machine without Docker as well. Although Docker is the most
popular sort of framework or container runtime that you usually use. What are containers? If you look
at the photo, it's basically a container, right? It's sort of a bowl, which has not just your code,
## [03:00]
but a bunch of other things. Usually a container specifically in the context of computers or Linux
machines is an environment or the best way I can explain it. It's a mini machine. It's a small machine
running inside your very big Mac machine. If this is your Mac machine, you can start a small,
let's say Linux box inside. That's not technically true. You're not starting a Linux box,
but you can think of a container as something which has some code as well as a file system,
as well as a network, very similar to a small machine running on your very big Mac machine.
Containers are a way to package and distribute software applications in a way that makes it easy
## [03:30]
to deploy and run consistently across different environments. It's a way for you to package various
softwares, Node.js, Golang Rust, a terminal, let's say, bash to talk to terminal, file system where you
have a bunch of files and folders, your actual code, packaging all of this together into a single
container, nuanced. This is not like technically, so there's a difference between images and containers,
there's a very subtle difference we'll get to eventually, this isn't technically true, but for
now, think of it as a single place where you put a bunch of things when you want to run them on
## [04:00]
your machine. They allow you to package an application. Here, what is an application? It could
be your Node.js application. It could be your Paytm project that you have created. You haven't yet
containerized your Paytm project, but we'll see today how you can do that, along with all the
dependencies and libraries into a single unit that can be run on any machine with a container runtime,
such as Docker. So what is Docker? It is a container runtime. What is a container? Something in which you
can package not just code, but 10 different things and give it to someone else to run.
The key thing here is, be run on any machine and run consistently. These two are important. This
basically means, I can create a container for my Paytm backend on my Mac machine, I can give it to you,
## [04:30]
and you can run it on your Windows machine in a single command. Why is this important? Because this
might have been you over the past few weeks, if you're on a Windows machine, you've been extremely
frustrated with some dependencies that don't work for you. They work for most people on the cohort,
people who have Macs or Linux machines, but they don't work for you because Windows is just, you
know, not the most developer friendly environment. Everyone has a different operating system and
steps to run a project can vary based on an operating system. If I give you a Paytm backend run, then you
have to first install Node.js, then install MongoDB, then maybe install, you know, some other dependency
that I'm using Postgres, and then you can start the project. That process might be very easy for
## [05:00]
someone on a Mac, very difficult for someone on a Windows machine, which is why containers are useful,
because you can give the same container, you can give the same container, let's say this is a container,
to a Mac user or a Windows user, and they have to just run a single command. This thing has
the JS code, Mongo, Node.js, everything installed. So you don't have to take an extra step to install
Node.js on this Mac machine. It comes bundled in this container. So this container can be run on
different operating systems consistently. That is what a container lets you do. Extremely hard to keep
## [05:30]
track of dependencies as project goes. If you're on a Windows machine, and I give you, you know,
a Node.js project today, and tomorrow tell you we also have a Golang microservice, and then day after
I say we have a Rust project as well, you have to install all of these on your Mac machine. It's very
hard to keep track of what dependencies you have, and let's say tomorrow I fire you from my company,
it's been happening a lot now. Then you have Rust on your machine, you have Golang on your machine,
and you no longer need to work on the project, it just stays there. Versus, if I just gave you a
container, you could simply start this container. Whenever you get fired, you just read this container,
very convenient. Lastly, benefits of using containers include, and this is like a very brief mental
## [06:00]
model of what a container is. A Mac machine can have, you know, a container inside which a React
application is running, a container inside which a Node.js backend is running, and let's say a third
container where MongoDB is running, rather than running them natively on the machine, you can run them
inside multiple containers. We'll let you describe your configuration in a single file. If you look
at this diagram, there is a React application running, right? You can, in a single file, write,
how can you create this container? What does this container need? It needs Node.js, NPM,
it needs your React application code, that's all. You can write a single file, please add Node.js,
please add NPM, please add, copy this code base, and then run NPM run dev, and you have a container
## [06:30]
running. Similarly, Node.js application, similarly MongoDB as well. If you have in the past started
MongoDB locally, you run a single command, and you know, that specific project came up. And whoever
had written, let's say the MongoDB container or image, they wrote it in a very big single file. So a
single file to describe your configuration. Can be done in isolated environments. This code is very
isolated compared to this code. What does isolated mean? It means it's very hard for this guy to talk to
this guy and vice versa. It's very hard for this guy to take the complete CPU of the Mac machine. It's very hard for this guy to
talk to this MongoDB database unless you, you know, provide it a way to communicate. So it gives you
## [07:00]
very restricted permissions on this guy, this guy, and this guy. Makes local setup of operating,
of open source projects a breeze. You run a command, just like you can run React project or Node.js
project. You can run the whole cal.com code base in a single container by running a single command.
You don't have to worry about, you know, first installing MongoDB, Node.js, so on and so forth.
And lastly, as I said, you can easily start auxiliary services. That's all for this slide.
That's what containerization is. There are some references at the very end. If you might remember,
this is how you start a MongoDB container if you've gone through the past lectures. So it's a single
command to start something like this. A MongoDB container can be started by running a single
## [07:30]
command on your Windows, Mac, Linux does not matter. Docker isn't the only way to create containers.
Keep that in mind. Docker is just the most popular runtime for containers. History of Docker. I don't
follow the founders of Docker. This guy might have changed, but I think this is the most up-to-date
founder of Docker. I could totally be wrong here. I found this photo here on the reference. But Docker
is a VC-backed company, so it's not, you know, completely an open source. It's not free though.
They're a company. They sort of envisioned, okay, they envisioned a world where containers would be the mainstream,
containers would become mainstream and people would deploy their applications using them. And hence,
this sort of back in 2014 introduced Docker. It has changed a bit since then. But today, Kubernetes is
## [08:00]
sort of, you know, written not on top of Docker, but you know, it requires Docker if you're using Docker
as your container runtime. So a lot of products were built on top of it. These guys built the base layer.
Okay, my people will in the future deploy applications like this to let us build something that lets people
create containers. Back in 2013, today they're a pretty big company, make a lot of money. We'll discuss
later how they make money. But yeah, most of their code is open source. Most open source projects that you see on
GitHub will have some variation of Docker in that. And you can start those projects locally by running
a single command. All right. So here, let's quickly install Docker. The first thing you have to do
when you're learning a new technology is install it locally. I'll wait for two minutes or three minutes.
## [08:30]
I did announce you should do it. I'm unsure how many of you have done it. So we can take a breather
here and you guys can install. But here is a link to install based on what operating system you're on.
There's also something called Docker desktop that, you know, will make your life a little bit easier.
Initially, I also have it somewhere here. Lets you see everything in a GUI. So feel free to pick and choose what you want to install.
Whether or not you have Docker installed. If you can run the Docker command in your terminal or, you know,
if you're in windows and your command prompt or if you're using Git Bash over there. This is where
you need to reach before we proceed on the slides. You need to be able to run Docker and you should
## [09:00]
see something over there. You should not say Docker does not exist. Let me quickly do a poll and let's
see how many people actually followed the announcement and installed it. Have you already,
do you have it installed locally? Are you good to go? Wow. That's surprising. That's a surprising number.
So 80% already has it installed, which I'm very happy about. Good that you guys came to bed. I'll wait for,
as I said, a minute or two. Then we proceed. Let me talk a bit about the history of Docker,
I don't know something else. But yeah, then we can proceed. So what can we talk about? Let me just
show you, you know, a lot of projects and Docker files inside them. So if you look at cal.com GitHub,
you'll find, oh, they don't have it here. They have it in like some other organization or some other
## [09:30]
repository. If I remember correctly. Yeah, there you go. They have like a Docker repository inside which they
have all their Docker files. I don't know. I think it's somewhere here. I picked the wrong organization.
Let's see. There you go. So this is the place where they have their Docker file. They're a very big
company, which is why it probably makes sense for them to have it in a different repository. I don't
know. Most projects you'll just find it in the same repository. So if you look at app.100xapps.com,
this Docker file was added by someone. I think there was a bounty on it as well. But basically,
this is something you can do by the end of this class is add this thing called a Docker file in a
## [10:00]
project. And it's pretty small, as you can see. And it lets you, anyone, if you want to now start
this code base locally, you can start it in a single command. You'll find this very popularly in, you know,
a lot of code bases, this top level docker compose.yaml and this Docker file, right? And that's
also a decent contribution to make if you're ever contributing to a company and they don't have a
Docker file there. Cool. I think we can proceed at this point. For the people who weren't able to
install, I would ask you to quickly install. I don't think we're reaching commands very soon,
but we will. So yeah, I would ask you to do that. Let's move on to the next slide. Let's understand some
jargon. You can go very deep in Docker. Docker lets you do these things only, but you know,
## [10:30]
if you want to understand the architecture of Docker in depth, we're not doing that today. We'll understand the
things that you need to know very well. I mean, a few things that you don't need to know as well,
but you'll get good to know. And then we go through some jargon that will eventually come back.
This is the general flow of when you're running Docker locally, specifically when you're running
Docker locally to start something like MongoDB. If this is your Mac machine and inside which you run
the command Docker run Mongo, let me quickly show you that. If I run Docker run Mongo, we've run this in
the past. If you might remember, we've added a port mapping over here, which don't worry about what it is,
but there's something we've done a few times. I've asked you to do in the actionable Docker
## [11:00]
class that we had. What happens when I press enter over here? MongoDB begins to run. It's not running
right now because this port is already taken. I already have something running on that port.
But if I change that port mapping, you'll see Docker starts running for me. I see a bunch of logs.
Sorry, Mongo starts running for me. I see a bunch of logs. What exactly is happening under the hood?
Number one, the terminal is actually talking to something called the Docker engine. What is the
Docker engine, Akirat? This is basically the thing that's running on my machine. This, you know,
open my Docker GUI. This is a GUI or a graphical user interface or an application that is showing
## [11:30]
me what a Docker has. It says Docker has, you know, these containers running for your Akirat,
and these images and a bunch of other things. Similarly, just how this GUI is getting this
information from somewhere, this terminal is sending this information to somewhere. That somewhere is
the Docker engine. It's basically the code base that you look at. If you open Docker on GitHub,
it's the thing that actually runs and lets you create containers, start containers, create images.
It's the thing that you install when you go to this website and, you know, click on install Docker engine.
The actual software of Docker that's running on your machine is what's called the Docker engine.
You can talk to the Docker engine in various ways. You can talk to it via a terminal. You can talk to
## [12:00]
it via this GUI. You can talk to it via REST APIs as well. These are all clients as to how you talk
to it. In the end, this engine is what can start MongoDB containers and do a bunch of other things,
but it can be called or a command can be sent to this from various places, from either a terminal,
this Docker desktop or a terminal, or you can also send REST API calls also. That's a little
difficult to set up, but yeah, you can talk to this engine from various places. What happens when
I run Docker and Mongo? A command goes there. It talks to this engine and says, bro, please run
MongoDB locally. This person wants to run Mongo. And the engine basically checks, do I have this
## [12:30]
Mongo image? Do I know what Mongo is? And if this is the first time you're running this command, you
of course don't have the Mongo image. What is the Mongo image? It's basically a container that someone
has created and pushed out there. It's not a container. It's an image, very big difference between
both of them, but it's basically similar to code base, right? If I, if I want to start cal.com locally,
my machine will first get it from GitHub and clone it locally, right? Similarly,
if I want to start MongoDB locally, my machine will first or this Docker engine will first get this
image from somewhere, which we'll discuss what this is eventually, the Docker registry,
and then it will start the container locally. So there are a few components here to look at.
Number one, the terminal, this thing right here, where I'm running this command.
## [13:00]
Number two, when I run this command, this command reaches the engine and the engine first fetches
Mongo from the Docker registry. This takes some time, like three, can take five seconds,
can take 50 seconds based on how good your internet is. It fetches what's called an image from here to
here. And then it runs it over here. This is the general flow of what happens when you have Docker
run Mongo. But I've talked about a few things. Let me explain all of them in a little bit more detail.
Specifically, let's understand three things, the Docker engine, the Docker CLI, and the Docker registry.
These are good three things to know. Eventually, it's basically this thing right here,
this thing right here, and this thing right here. Eventually, we'll understand containers as well.
## [13:30]
But for now, let's understand these three things slightly in depth. The Docker engine.
Docker engine is an open source containerization technology that lets developers package
applications into containers. It's basically the pitch of Docker, what Docker does. What does it do?
It lets you, allows developers to package applications into containers. What are applications?
Could be cal.com code base, could be MongoDB. All of these are applications that you can package
into containers by using Docker. Or more specifically, that's what the Docker engine does.
Containers are standardized executable components combining application source code
with the operating system libraries and dependencies required to run that code in any environment.
## [14:00]
Slightly jargony of a statement, but what does it say? It says, a container lets you get your
application source code, which means cal.com source code, plus
the operating system libraries, whatever library you have in your machine that lets you
do LS or, you know, the complete file system of your machine, depending on what operating system
you are on. And lastly, dependencies, Node.js, NPM, these are just the two dependencies that you need.
But let's say, you know, your project had rust as well. Then this dependency as well, all of these
can be packaged into a single thing called a container. Docker engine lets you do that.
It lets you package things together. CLI, command line interface, name is pretty self-explanatory.
## [14:30]
It is basically this thing right here. When you run Docker and press enter, this is what's called a
command line interface. It's the, it's basically, so this is the NPM CLI, NPM command line interface.
If I press node here and press enter, this is the node CLI. And similarly, this is the Docker CLI.
It's just a client that lets you talk to the Docker engine. That's what the command line interface
stands for. And lastly, the Docker registry. This is sort of important eventually. This is a place where
people have stored very popular code bases already, very popular applications, applications already.
## [15:00]
For example, MongoDB. If you go to hub.docker.com, this is very similar to GitHub. And it lets you
find a bunch of images, not code bases. GitHub lets you find code bases. This guy lets you find,
for example, if I search for Mongo here, it shows me the MongoDB document database provided high
availability, easy scalability. This, as you can see, it has 10K stars, very similar to GitHub.
It has 1 billion downloads. So this is, this thing is called a registry. Hub.docker.com is one
registry. There are many Docker registries similar to how there is GitHub. Then there is GitLab. Then
## [15:30]
there is Bitbucket. There are many code registries as well. There are many Docker container registries
as well. Hub.docker.com is the one that the Docker folks own, but Google has its own, AWS has its own.
Depends on where you want to push your code, but most of the popular code bases are present here on the
Docker registry. If you have an application that you want to deploy on AWS, then it's usually a good idea
to use the AWS registry. But most of the code bases that you'll be using, you know, for the next few
slides, for example, MongoDB, you can find here on the Docker registry. Cool. That's as deep as you want to go as a full
stack engineer in Docker. You can go deeper, but this is more than enough to be able to, you know,
do everything you need to do for many years. One, two more things you need to know are images and
## [16:00]
containers. So what do we understand? We understand Docker engine, Docker CLI and Docker registry.
The one other thing you need to understand is this thing right here that's running the container.
And another thing that I was talking about called the image. So images versus containers is a
popular interview question, something you need to know. A Docker image is a lightweight standalone
executable package that includes everything needed to run a piece of software, including the code,
a runtime, libraries, environment variables, config files, everything you need to run MongoDB.
## [16:30]
Packaged together is what's called an image. A good example of an image is if you've ever tried
to install Ubuntu on your Windows machine, you might have taken an ISO image from your friend,
very similar to that. An image is a slightly more lightweight than that. If you install Ubuntu from a
friend, it has 10 different things that a container does not. Containers are supposed to be lightweight.
But images mentally are the same thing. They are not just your code base, similar to, you know,
what's present on GitHub. This Mongo image is a lot of things on top. It has a bunch of libraries that
MongoDB needs. It has a bunch of, you know, libraries, dependencies, environment variables,
## [17:00]
and config files, and your actual source code. It has more than just your source code, packaged
together. Similar to when your friend gives you a pen drive with Ubuntu in it, it has 10 different
things that, you know, let you see the GUI of Ubuntu and create files, so on and so forth.
A good mental model for this is your code base on GitHub. If you're comparing images and containers,
then images are your code base on GitHub, and containers are when you actually run the code base
on your machine. The difference between images and containers is, if you run Docker and Mongo three
times, let's say, then only one time you will fetch the image from the registry, and you can run it two
times, three times, four times, as many times you want. You might run MongoDB on this port,
## [17:30]
and then start another MongoDB instance on this port. You can run a Node.js application 10 times,
right? You can run a React application 10 times, but you need to pull its image, you need to pull its,
all the dependencies and the source code from the Docker registry just once. So that's the difference
between an image and a container. Don't worry too much about the commands that I'm running right
now, but if I run Docker images here, you will see I have a bunch of images, including Mongo. I have
a single Mongo image over here. That is what this Docker, this image is right over here. This image
that you see, when I run the Docker images command, you won't see it, so don't try to run this
## [18:00]
command locally, but just to understand what all images I have, I have a Mongo image, which is similar to
this green thing right here. If I type docker ps, it'll show you the containers that I'm running,
and as you can see, I'm running two Mongo containers. I just ran one in front of you,
I closed that one, but I was running two before the class started, which is why you can see,
it says five hours ago, Herkirath had created a Mongo container, and this is another Mongo
container. This one is running on port 27018, this one is running on port 27017, so I can start
multiple containers, but I only have a single Mongo image over here. I don't have to pull it twice,
right? If I have some Node.js code, I can pull it in my file system over here by doing a
## [18:30]
Git clone, right? I can pull it once, I can run it 10 different times. I can start a React application on
port 3000, 3001, 3002, and start it many times, that's what a container is. I need to pull the source
code only once, that's what any image is. Do we understand this? How were the first 30 minutes?
Pretty theoretical, but are we good to go? Do we understand the five jargings that we've just learned?
85%, good, not great. Let's see what do we have to discuss next. Port mapping, common docker commands,
let's take a breather. Let's open chat for six minutes, and we will restart and understand port
## [19:00]
mappings after that. Make sure you have docker running locally until then. Let's take a small
breather and understand what's up. Any specific questions that you have or what's up, 15% what's up?
Let's see, quick recap, okay, I guess it's just a recap. Cool, let me start from the top and quickly
recap things for the next five minutes. What I mentioned was, let me just go to Excel it all here. What we've
discussed in the last 30 minutes is that if you have your Mac machine, you can run code directly over
## [19:30]
here, node index.js. You can run mongodb directly over here. I don't know how many of you tried running
mongodb, but the thing that you have to run if you want to start mongodb locally is this mongod command,
or you can start both of these things by running docker run some image name over here. And similarly,
you can start mongodb locally by running docker run mongo. Docker is a container, call it runtime,
it's something that lets you create containers. It's something that lets you run containers. It's
something that lets you manage containers. And the way docker works is that it has
## [20:00]
what's called an engine, which has something called a demon, which is basically the thing
that's listening. You won't really know what's happening under the hood. It has a demon. Demon
basically stands for, you know, something that's listening on events. And this guy is listening
for people to tell it, okay, bro, please create container or please start container, create image or start
container. And there are various ways you can talk to the demon. One of the ways is by creating a
terminal. So you're going to a terminal and typing docker, whatever, run mongo, or you can go to this
## [20:30]
docker GUI, which I just showed you, which is this thing right here that lets you at least view
containers. I'm sure there's an easy way to create them as well by clicking buttons. And you can also
talk to this demon and tell it to start containers by hitting an API. Where you hit the API is a little
weird. You don't get like a HTTP endpoint to hit it unless you tweak it a bit. But you can also send
like what's called a REST API call to the demon and tell the demon, bro, please start a container.
You can send the post request only, you know, it does not go to localhost: something. It goes to
what's called a socket URL and you can very easily convert this socket URL to an HTTP endpoint. But yeah,
## [21:00]
the basic point is this demon can be talked to in various ways. The one that you usually do is,
you know, this terminal through which you talk to the demon. And what do you usually do when you're
talking to the demon? You usually do two things. You either create an image and push it to Docker Hub.
This is what the person who has created this Mongo image did. Or you start containers locally using
other people's images or your own. These are the two things that you usually do when you're creating,
## [21:30]
using Docker locally on your machine. Eventually, we will see how you deploy to AWS machines using
Docker slash Kubernetes. But this is something that will come eventually. For now, locally,
we'll be doing just these two things. All right. That's a brief of what we've discussed. The big
thing to know until now, the big thing that will confuse you is the difference between images and
containers. If you understand this, you're sorted for the theoretical, not theoretical, practical part
of this video and I'm happy to dive deeper into theory later on. Shall we proceed guys? Are you good to go?
Either way we're going to proceed. Let me just see where the poll's at. All right. Beautiful. Let's proceed.
## [22:00]
One more thing before we proceed that will confuse you eventually is something
called port mapping. If you remember the way to start MongoDB locally was not simply docker run
Mongo. It was docker run, ignore this dash B, dash B and a port mapping. The reason this is
important for you to give is because I've said this a few times, these containers are very
isolated. This is my Mac machine. Whatever container you're starting, Mongo container,
## [22:30]
react container, they are very isolated. What does isolated mean? It means, even if this
Mongo container is listening on port 27017, it is listening on its own port. As I said,
this is sort of a mini machine, which means this has its own set of ports. This 27017 port is
different from the Mac machines 27017 port. If I go in my browser to localhost:27017,
it will hit my Mac machines 27017 port. Right now I'm running this Mongo container which is why you see
## [23:00]
Mongo logs over here. But if I did not have this port mapping, you would see nothing over here even
though I'm running Mongoli locally. Let me stop on the containers. So I start from a clean slate just like
you might. Okay. If I go to localhost:27017, I'm going to my Mac machines localhost:27017, which is
different from any containers port. This container has its own set of ports. This container has its own
set of ports. It is not necessary if this container is running something on 27017, then if a request
comes on my Mac machine on the same port, it will not reach here. Unless I specifically add a port mapping,
## [23:30]
it will not reach here. I might just be running node index.js natively on my machine, which is
listening on this port. And this Mongo container is running on its own. This is also listening on its
own 2717. This is running on its own 2717. So whenever you start a container, you have to
specifically tell it, okay, if there is a request coming on this Mac machine, please transfer it to
this port of my machine. This is what's called a port mapping. If you look at the command again,
it says docker run, please map this port of my Mac machine to this port of this container,
## [24:00]
and then start the container. It says run this container, but please add this port mapping,
so that any request coming to the Mac machine's port gets routed to the Mongo container's port.
This is exactly why if I just run docker run mongo, you will see mongodb started to run over here.
But if I go to localhost:2717, I see nothing. But if I run docker run -p27017:27017, which means
## [24:30]
Mac machines this port, please go to mongo machines this port and press enter. Then I will see
something on localhost:2717 because now this request is getting routed to this request because I
mentioned that when I started the container. Akirat, what happens if you change the second one to
27019? There is nothing running on 27019 on this Mongo container and hence my machine will
basically arrive at nothing. It will start to hit this endpoint of the Mongo container, which is not
running anything, which is why I won't see anything. Akirat, what if I change the first one to 27090,
## [25:00]
let's say, then your Mac machines 27090 is routing request to the Mongo container. So if I go to 27090
over here, I see mongodb. That's what port mapping is and why it's useful is because docker by default
will run these in very isolated environments. If you want to expose some functionality, you expose it
via port mappings. A lot of times you don't need to expose a container. You just want to start a
container that does some random task and you don't need the world to be able to talk to it, in which
case you don't have to add a port mapping. Do you understand what a port mapping is and why we need
to add this whenever we are starting, let's say, a Mongo container or a Node container. Again, if you
## [25:30]
have an application that doesn't need to talk to the internet, then it can just independently run. You
don't need to add a port mapping over there. All right, beautiful. So let's proceed in that case to some
common Docker commands now that I've been writing on my side, but you guys maybe have not written. So let's
look at the CLI, explore it a little bit and see what commands are commonly used when you're using Docker
locally. All right. So I would urge you to, you know, open your terminal now and run some commands with me.
The first command, maybe before you run the Docker images command, just once for me, run docker run
## [26:00]
mongo. You don't have to add a port mapping, but just run this once, docker run mongo and press enter.
What this will do is it will pull the Docker image from this Docker hub so that you have it locally.
This thing right here that I was talking about, the green image right here, so that you have some
image on your machine that you can explore as you're running some of these commands with me. So just once,
when you run this the first time, it will show you some logs that say pulling the image from
Docker hub, something like that. So just quickly do that. And then we'll try to run these commands.
I'll give you guys 30 more seconds and then we'll proceed. Let me quickly look at Q and A.
## [26:30]
I can get to it really quickly.
Unable to file mongo locally. If you don't have it prior running docker pull mongo. I would have hoped
it would just pull it by default. I thought when you run docker and it just pulls it directly,
automatically. If it does not for you, it seems like it does not in your,
in a few cases for people on windows. So just run docker pull mongo and that should pull the
mongo db image for you. For some people who see some socket error, you're not able to talk to
the Docker engine. Run sudo docker and then the command rather than running docker.
Docker whatever, run mongo. Just add sudo in front, give it your password. That should fix your error.
## [27:00]
All right. I see a few people who see that. Cool. Let's proceed. If you were able to do this,
if you were able to run docker and mongo locally. Now if you run docker images, it will show you
all the images that you have locally. I have a few of them. Ignore all of them. Which is the one that
you should, might be having locally. It is this mongo image. This is this green thing right here.
Your mac machine or windows machine now has this image locally. You can now run this as many times
as you want. And that is what will start a container. Hopefully the difference between images
and containers is clear. And we understand what docker images does. It shows you all the images that you
## [27:30]
have locally. I have a few of them which you can ignore. The one that you will have right now
is this one right here. And as you do a lot more coding and you will use docker more effectively,
you will have like a lot of these on your machine as well. The next command is docker ps,
which is basically, it will show you all the containers that you're running.
These three blue things right here. So if you run docker ps right now, you will most probably see
no container running locally, because even though you have the image, you have not yet started the
image. The way to start the image, as I've talked a few times now, is docker run. If you want to
## [28:00]
add the port mapping, feel free to add it. If you don't want to add it, that's fine as well. But docker run mongo should start the
image in this terminal. Now you have a container running. If you open another terminal now,
and run docker ps here, you will see you have a container running. If in one container you run this,
docker run mongo, and in another container you run docker ps. Because if you exit this container,
the container will stop. So you need two terminals for this experiment. Or what you can do is, you can run
docker run mongo, but add a -d argument here. So basically means run it in the background, run it in
## [28:30]
detached mode, so that this terminal becomes free. So if you run docker run mongo with dash d, it will
start a container in the background. And now you can run docker ps in the same terminal. And see, you have
one docker container running locally. Okay, how do I start three? Just run the command again. If you run it
three times, you will have three mongo containers running locally. Doesn't make sense to run three containers,
but you get the idea. If you want to, let's say, I don't know, have a different mongo db instance
running for one application, different for another one, then you can start this many times. Of course,
this won't work at all because we haven't yet added the port mapping. So ideally what you should run is,
## [29:00]
docker run -p, a port mapping, and then -d mongo. And then this one, okay, now we visit it on the machine.
That's what docker ps lets you do. As time goes by, you'll create more of these and then, you know,
if you want to get rid of them, then you will kill a lot of them as well. So maybe the next command
we should quickly look at is docker kill, so that you can clean up your containers quickly. Docker kill,
followed by this container ID is what will kill that container. We'll just run this command a few
times. And now I again have zero containers running on my machine. What if you want to get rid of the
## [29:30]
image as well? Let's say you got fired from the company, you no longer need mongo at all, you don't
have any use case for mongo. Then it's a good idea for you to clean up this green image from your machine
as well. It's just taking unnecessary space. So you can remove images as well. I forgot the command,
but I think it's docker remove mongo or something like that. No such container, no. Docker, I mean,
you can figure it, happy to figure it out. You can also use the, if you really want to, you know,
quickly do this. You can delete it from here. GY or I'm sure there's a easy way to docker.
## [30:00]
Okay. Time to open chat. What's the way to remove an image guys? RMI, I think, docker RMI. Yeah. So docker,
RMI mongo. There you go. Oh, it'll say it's not running. So you have to force it. And when you do
that, it'll just, it'll clean up the mongo image as well, which basically means this green thing goes
away. And if you want to restart it now, if I run docker run mongo one more time, it'll say unable
to find this image locally. And hence it will start to pull it from Docker. Cool. That's the life cycle
of how you start and stop and remove container images from your machine. What are the commands we've
## [30:30]
understood? List all the images, list all the containers, and then docker kill to kill a container,
docker kill to kill a container and docker RMI to remove an image. Do we understand these four?
Are we good to go? Let's possibly take some time to, you know, practice. And as you just saw,
I forgot the RMI commands, so be free to remember them by heart. It's fine. But you need to know
what all you can do with the Docker CLM. All right. Great. This is great. Beautiful. Let's proceed.
In that case, the two other commands you need to know are docker run and docker build.
Docker run, I'm sure you know many times now, so I'm not going to digrate. It's just how you start a container.
## [31:00]
Docker build is an important one. We will eventually get to this is when you start to create your
own containers. Right now, we're just using someone else's container locally on our machine. Eventually,
you will create containers of your own, which is when docker build will come into the picture,
for now we can ignore. And then I have a few other extra ones, docker kill we've discussed,
and docker exec is something we come to eventually in the slides. All right. These are the six commands
you need to know. The important ones right now are these three and maybe docker kill. All right.
Let's proceed and understand how can you create images of your own now. This is, you know,
not where you'll spend a lot of your time. These docker files are created just once. As I showed
## [31:30]
you in the code base of app.hundredex.com, someone created this once and then it just stays there
forever. So it's not, you know, a recurring effort to update these a lot of times. They get changed very,
not very often, but if you have a project where you want to containerize that project, let's say you start
an open source project where you want other people to contribute to it, you should add a docker file to it.
You should make it easy for other people to run it on their machine by running a single command. You should, if you want,
you can deploy it on, you know, docker hub as well, so that other people can pull your code base.
If you create a database of your own, it's a good idea for you to create a docker file for it,
which is a single file, which will describe how can you create this image. That's what a docker
## [32:00]
file is. But let's read through the definition. It says, if you want to create an image from your
own code, if you create a MongoDB competitor, if you create your own open source project, if you want
to create an image for that, that you can deploy here on docker hub, that you can push to docker hub,
you need to create a docker file for your application. It's a single file where you can describe everything.
This is how you start Mongo containers. This is what you need to start a Mongo container.
You need node, you need an NPM, whatever dependencies you need.
And this command you need to run and it'll start the container. That's what the docker file is.
A docker file is a text document that contains all the commands a user could call on the command
## [32:30]
line to create an image. If I, if the way to start, you know, your node.js application on a Mac machine
is number one, install node.js. Number two, do a git clone of the project, install node,
do a git clone and then, you know, do an NPM install and then do an NPM run build and then do a node.js/index.js.
If these are the five steps that you take to start your application on a Mac machine,
you just have to write the same commands in a docker file so that you're able to create a single image,
something similar to this that people can run on their machines.
So that's a lot of garbage. Let's try to read through this and look at what a docker file,
## [33:00]
what a docker file looks like for a basic node.js application. So what we're going to do is,
there's an open, not an open source project, there's a simple code base that I've deployed,
which has Express as the backend and what do you call it, Prisma as the ORM,
MongoDB, PostgreSQL as the database. We'll try to containerize this application. We'll try to
add a docker file over here so that if someone else wants to start this project on their machine,
they don't have to install node.js. They don't have to go through any readme. They will run a single
command. It will start for them. For that, we need to create a docker file for this code base.
## [33:30]
So let's quickly clone this code base locally. Oh, we're at timish, so let's take a break as well.
But yeah, that's what the next step is, creating a docker file. This is basically the same thing that
someone did for this CMS project as well, a few days ago. We're doing it for a slightly smaller
project. The one that I've created today, right? Let's do a poll. Do we want a break? Yes or no?
Do we want a break? I'm pretty good, so I can go without a break. The first time I'm seeing no win,
even though it's marginally. Let's take a small one. It's pretty much 50-50. So let's take a small
## [34:00]
break and then we'll proceed. By small break, I mean three minutes. Three to five minutes, take a small break,
and then we'll proceed. Any questions? Until then, I'm going to open chat.
A lot of questions. Let me speed through them. Difference between virtual machine and a container.
A virtual machine is what you run on AWS. So a virtual machine is basically, so there's
something called a hypervisor. What do you think happens when you go to an EC2 machine and start it?
It's not like they have 20 EC2 machines and they give you one. They have one very big, what's called a
hypervisor, which has 100 GB, 1000 GB space, 1000 GB RAM, and you get some small part of it. So a virtual machine is a
## [34:30]
virtual machine on top of that hypervisor. It's a small
machine that has access, that gets those resources for that time. What is a docker container?
It's something that you might run on a virtual machine or on your own Mac. It's much more lightweight
compared to, you know, you getting a virtual machine. When you go to AWS and start an EC2 instance,
that's a virtual machine. Why do they have a virtual machine? Why do they don't give you a complete
machine? As I said, shared resources, right? They want to, they don't want to buy a thousand
T2 large machines and then a thousand T2 X-large machines. They want to buy a very big
hypervisor and then, you know, create virtual machine on top. Do we need to write docker file
## [35:00]
in every project to make the project openable in a container? Yes. If you want to make any Node.js
project, any REST project, any Golang project openable in docker, in a container. Docker isn't the
only way to create containers, but one way. So if you want to open it in a container, you can do it using
Docker or by creating a Docker file. Is downloading MongoDB, does it download on my machine or in the
container? It downloads an image on your machine. It does not download the MongoDB binary. It downloads this image,
which of course has the MongoDB code base inside it. And when you remove this image that MongoDB code
base goes away. Images is similar to NPX create. Okay, great question. Oh, sorry. Should we,
## [35:30]
sorry, there's a better question here. Images is similar to NPX create VDL rate of latest and
container is same to NPM run dev. You can see that. You can see that. And bhai, speed.
Okay. Let's see. Do a quick poll. We started it, but let's do a quick poll.
Poll. How's the speed? Slow. Okay.
Fast. All right. Let's do this poll and then we proceed. And I'll change the speed based on the
## [36:00]
results of the poll. 70% okay. 20% slow and then 7% fast. So I'll try to go a little bit fast,
but not too much. And with that, let's proceed. Let's start to write a Docker file for this Node.js
application. Let's quickly clone this project locally now. So I would urge you to go to github.com.
We post this in chat. So if you want to follow along, just clone this project locally
and open it in Visual Studio code. Let me try to explore it a bit.
## [36:30]
All right. Let me quickly take you to the project, but it's basically a very simple project. You
might see a bunch of these errors because we have not run NPM install. Feel free to run it,
although it will give you some errors eventually. So maybe don't run NPM install just yet. I'll share
what those errors are. It imports Prisma client from @prisma/client. It imports Express from Express,
## [37:00]
initializes an Express application, adds a body parser, JSON parser so that you can receive body from
the user. Initializes a new Prisma client and then has two endpoints. One very simple endpoint,
which is usually called the health check endpoints that simply returns a message that says the server is
healthy. And then a post endpoint that actually creates a user and then returns back, you're done
signing up. This is where we use Prisma to actually, you know, put something in the database.
Other than that, there are standard Prisma files, migration files, um, and the package.json,
if you look at it, it has a script over here called build, which does nothing but psc-d.
## [37:30]
That's what the application is. If you want to try it out locally, you can run NPM install, um,
followed by, you know, npx Prisma generate to generate the Prisma client, follow. Okay. If you want
to do it, these two steps, you don't have to, but NPM install, npx Prisma generate, and then NPM run dev,
or sorry, NPM run build to start the project, sorry, build the project, create a dist/index.js,
and then node dist/index.js to start. You don't have to do this. If I went too fast, it's fine.
I'm just showing you, if you wanted to start this application locally without using Docker,
this is how you would start, right? You would first run NPM install, then run NPM run build,
## [38:00]
and then run node dist/index.js. And that should hopefully start the application on port 3000.
You should see message healthy server over here. This is the non containerized way to start this
application. This is how you might be starting applications on your machine until this point.
Now we need to start it in a container. And for that, what you have to do is, as I said,
create a Docker file. That's the first thing you have to do in the root folder, doesn't matter where
you create it, but let's create it in the root folder right here and call it the Docker file. And here
you have to describe almost the same steps that I ran in this terminal. The steps that I was running in
## [38:30]
this terminal, NPM run build, NPM install, NPM run dev, or node index.js. I just need to write them
here one by one. And that'll tell Docker, this is how you start this application. Let's look at the Docker file for the
specific application. You go back to the slides, already created the Docker file. As you can see,
it's less than 12 lines of code. And a lot of this might just feel very familiar. Okay. Oh,
NPM install, NPM build, node.disk/index.js. So let's look at and understand this Docker file from
the top. The first thing you have to do whenever you're defining a Docker file is define what's called
a base image. You have to say, this is the base image from which we will start. Now node:16-alpine is
## [39:00]
a very famous image on, again, hub.docker.com. If I go here and search for node, you will see there's a
node image over here. It has various, what are called versions or tags. And the version that we
are using is 16-alpine. There are many Alpine versions as well, but this is the one that you
can start. This basically means node 16 and Alpine basically means a slightly more trimmed down version
of Linux. So you don't get like a 1 GB image. You get like a very small 200 MB image. But doesn't
matter. You can start, you know, any node.js base image to start from. You can select node:latest.
## [39:30]
You can select node:slin. Really depends on you, what version of node.js you want to start. What is key here? The key thing is,
every Docker file at the top needs to have, this is our base image. Now, since some people have
already created a base node image, which basically means this has Ubuntu, let's say, and node and NPM
and NVM. They've already installed all of this in this base image. So we can just start from there.
We can be like, yeah, this is our starting point. And then from there, we will run all of our
application specific commands. If you want, you can select Ubuntu here. You can be like, I don't want node.
I'm going to start from Ubuntu. And then you can run a few commands to actually install node:js in this image.
## [40:00]
So if you want, you can start from a scratch fresh base image as well, and then run a few commands to
install node:js. Or you can be like, yeah, this is our base node.js image. We'll just start from there.
We'll probably go with this one. So what's the first line you have to add? It is
from node: whatever version of node you want. Let's say from node 20 or 22, doesn't matter.
Whatever version of node you want. If you want a slightly leaner version, you can select the alpine
image. If you want full node.js with a very big file system and a bunch of dependencies you might not need,
then you can start from the base image. If you want, you can start from Ubuntu as well, and then you
## [40:30]
know, run whatever, whatever the installation steps are for node:js and then continue. Or I would just,
you know, start from a base node:js. What if you need both node:js and golang? Yes. In that case,
you will start from a base node:js image and then run a few commands to install golang or vice versa.
You can start from a base golang image and run a few commands to start a node:js image.
Second step. One important thing you'll see in every docker file is something called the working
directory. This means you are going to run a bunch of commands after this. Where
should we run these commands? That's what workerdir means. This is going to be your working
## [41:00]
directory for all the commands that are going to come. We are doing a few things after this.
Before we do them, we tell the docker runtime, okay, this is your working directory. Please
put all the things here. Please run all the commands that are running in this working directory.
And /app is a very common one. It basically means whenever the container starts,
put everything in this /app. So feel free to define the name of your own. Or if you want,
workerdir /app is a commonly used, you know, mount for your application.
Number three. This one's important. And this is not the most optimal way of doing it. This is a very
basic way. We'll eventually optimize this. But this says copy dot dot. This is important. This basically
## [41:30]
means if I run docker build eventually, which will actually, you know, look at this docker file
and start to create the image. If I run docker build over here, if the third line here is copy
dot dot, it means copy everything from this folder. That's what the first dot means over to the working
directory of the image. So what are the two arguments here? It is, if I copy the source code of this application,
copy everything over here, including node modules. Right now it will also include node modules because
you haven't told it to exclude node modules. So it will copy everything over to the working
## [42:00]
directory of /app. That's what the first three commands will do. If you leave your application
here, if you don't write any more code, then your image will basically have all the source code and
have the node.js runtime. It won't do anything else, but these three things it will do. What you want
to do is actually run it, which is why we'll look at the fourth command now, which is run. And here you can be like,
run npm install, run npm run build, run npx prisma generate. All the commands that you run here in
the terminal to start the application, you'll run the same commands in the image. These don't start the
application. I repeat, these just build the application, bring all the dependencies, convert the TypeScript
## [42:30]
code into JavaScript code, generate the Prisma client. They don't start the application. We'll eventually come
to how you can start the application. That's the first few commands from what base image you need to start,
working directory, where you want to source your store, where you want to run all of these commands,
basically. That's what the working directory is. Copy from wherever you're running Docker build,
which is, you know, this week 15 live, copy everything from here over to the working directory,
run these three commands, and then expose a port because you want this specific container to,
## [43:00]
you know, be exposed on a certain port. You know, index.ts over here is listening on port 3000.
We have to tell the Docker container or Docker image creation. This is the port that will be exposed
on this specific container. And lastly, cmd node list slash index.js. This and this might feel very
similar. Here you were running three commands. Here you wrote cmd to run node index.js. Why did you
not write run node index.js? Why did you have to run cmd over here? That's a very good question.
## [43:30]
The answer is, okay, all of this runs when you create your image, I repeat, all of this runs when you
create your image, whatever you've written after cmd runs when you start the image, runs when you start
the container. So all of this runs when you're starting the image or creating the image. This runs when
you're starting the image or starting the container, which is why this cmd is different from run. And
you know, you write cmd on things that actually start the thing, actually start your application. You
write run on things that bootstrap your application. If we were using ubuntu over here, then here you
would run, you know, run whatever is the way to install node.js on ubuntu. So if you don't want to use the
## [44:00]
node.js base image, then you would, you know, whatever other commands that this blog post gives
you, which for example is, you know, run this command. Then you can be like run this curl command and then
run source bash, so on and so forth. So you can run multiple things that bootstrap your environment.
We're not going to, we'll just go with the base node image, but the cmd means what will actually
start when the container starts. That is the brief of the docker file for a node application.
This changes, you know, as you move to a next application, the command that to start there might be
npm run start or, you know, if you start a golang application, then you know, you might not have to do
## [44:30]
npm install, but have to do a go add or whatever is the way to add dependencies and golangs. So,
this docker file will change based on what file you have, but for a simple node.js application,
this is what it looks like. Is this the most optimal? No, you can optimize it a little bit
more. We eventually come to that. The one thing you should keep in mind is, when you're copying
everything, you're copying over the node modules as well, which is something you shouldn't do. You
shouldn't copy node modules from your host machine. Since you're running npm install, eventually
node modules will come to your image. Don't copy them over from here. So either delete this or add node modules
to something called a docker ignore file. So create, create a top level dot docker ignore file,
## [45:00]
inside which you can add, you know, node modules, dist, all the things that you don't want copied over.
And you know, you want the image to eventually generate. So feel free to add this dot docker
ignore along with the Docker file, which looks like this. As you can see, it's a little different.
I forgot to put npx prisma generate here. Ideally, you should have npx prisma generate here as well.
If you want the solution, if you want to just copy it, it's present here. So you can just copy this. I think this and this look pretty similar or exactly the same. But do we
understand how can we create a Docker file? And these are, you know, more detailed explanations of what each
one of these commands are. But can we generate a Docker file? Do we understand from work.dir,
## [45:30]
copy, run, expose and CMD? Great. So in that case, the only thing that's left is building the image,
creating the image. And for that, the command is as simple as make sure you're in the same folder,
which has, you know, your Docker file. And then here run docker build dash t, which basically means
what tag or what name you want to give to this specific image. For example, if I was the creator of
Mongo, I would tag it with Mongo. But since this is our own application, you can write, you know,
whatever backend app or whatever name you want to give to this image. This name is important
because whatever name you write here is eventually the name that reaches here. So if you, you know,
## [46:00]
if you try to reuse node as a name, you won't be able to push to Docker because it's already taken by
someone. So for now, add whatever name doesn't matter. We're not pushing yet. And try to build the image.
Docker build dash t backend dot. You have to tell where to build the image from,
which in our case is just the same folder. So just add dot at the end. No, sorry. I'm just getting used to
There you go. Docker build dash t backend dot created an image. Did what? It created this green thing
## [46:30]
on your local machine. I did not have to pull it from Docker registry. Yes.
You created your own image on your machine. You will push it to Docker Hub. You did not pull it from there
because you created it yourself. The Mongo image that I pulled and this image that I just created by running
this command. Are they the same? Yes. They're the same. You know, if you run Docker images, you will now see
You will see the backend image and you will see the Mongo image, which basically tells you.
Pretty much the same. This one you got from Docker Hub. This one you created locally. What's the next step?
After you've created your image, what's the next step? Simply running it. So Docker run dash t
## [47:00]
3000 colon 3000. And then the name of your image, which I named it backend. So I'll run this,
whatever you named it, just run this and you go to Docker run dash t 3000 colon 3000. If you do this and go
to localhost.com 3000, you will see your backend is now running on your machine inside a container.
You also added a port mapping so that any request that's coming on your host machine goes to port 3000
on the backend container. That's how you create an image for a Node.js application. Steps remain
the same to create it for any type of application. And that's it for slide number nine. Yeah.
## [47:30]
And slide number 10 and slide number 11. So slide number 12 is what's next.
Were you able to run it? Are you good to go? Do you have running a Docker image running locally on your machine?
Okay. Basically can you run a container? I guess my question. And the answer is, oh, not a lot of yeses.
It's okay. I think I took the results from the last one, a little too hard and bend a little fast.
Anything specific that I missed? Any specific errors that you're seeing? Breather recap. Okay. Cool, cool, cool.
So slow game back. Okay. I guess the Docker build command was slow for a few people. Um,
so let me do a Docker PS and let me kill everything on my machine. Let me take you guys to the steps one more time.
## [48:00]
I have a Node.js application on my machine and what did I add here? I added a Docker file.
I added a Docker ignore. If I do a git status, it shows me, you have modified it dot Docker ignore
and Docker file ignore here. You've added these two files to your code base. So this is my,
this is all I need to do to create a Docker file for my Node.js application. The next step is,
how can I create an image from it? How can I tell Docker, okay, please go through step one,
## [48:30]
step two, step three, step four, step five, and create this image. And the answer is
Docker build dash T, which means give a tag to this specific, give a name to this image,
which, you know, the Mongo founders wrote Mongo here. You can write whatever it's key at backend
cool app. And then where is the Docker file? Where can Docker file into the Docker file,
which is in this folder itself. So dot over here, this is the command that might be taking some time
for you guys. Oh, I guess I understand. Yeah. I did not take a long time for me because we'll discuss
this tomorrow, but the answer is layers. So these steps happen for me really quickly. They might be taking a long
## [49:00]
time for you, which is why, you know, a few people, like 50% were able to do it, 50% weren't. So this build
is taking time. Feel free to let it take time. Once it finishes though, then, you know, try to run the
command again and you will notice it happens immediately for you because Docker is really good at caching.
And this is something we'll discuss tomorrow when we discuss volumes. But yeah, high level, if you run this
once, the first time it'll take a lot of time, a lot of time because this NPM install will take a lot of time.
But eventually you'll see how this happens like this. All right. So I'll just wait for, you know, another minute.
I'm hoping now it happened for most people. Let's do it. And just show the other command as well.
Docker build followed by simply Docker run name of your application. And if you want to explore,
## [49:30]
then Docker images and make sure your image has been created, whatever name that you gave to your image.
So see, now, were you guys able to build and try to run it and see if it works?
Still at 70%, you know, is it just taking time or is there something else that's problematic?
Time. Okay. We can wait. Why are we running database in a container?
## [50:00]
So when we close container, will data be erased? Yes. And this is where volumes come into the picture.
But generally just use Docker for database locally. Do not use Docker for database, you know, in production.
Yeah, run it directly on your machine. Docker build x command request. If you see this error,
you forgot to give the dot argument. So make sure you have dot at the very end.
I'll just do this for two moments, guys. Then we proceed. Just try to answer a few questions.
Can we use Docker to route requests just like nginx? Inside Docker, you can have nginx running.
Inside a container, you can have nginx running. That can route requests. Docker specifically is
not used for routing. How can we give an environment variable to Docker container? That's exactly what
## [50:30]
we'll discuss next. Can we get a GUI for Ubuntu container in any way like SSH or something?
You can. You can SSH into these containers. Can you get a GUI? Yes, you can get a GUI as well.
I think. Yeah, pretty sure you can get a GUI. You have to run x. I'm forgetting the name.
Even for a remote machine that might be running in AWS, you can get a GUI for an Ubuntu machine,
I think. Not I think. Pretty sure. And same thing you can do when you're running locally.
But if not GUI, you can definitely get SSH access. I'll show that by the end of this class.
Taking time, taking time, taking time.
Emulate Docker CLI using podman. Create /etc is quite necessary. No content.
## [51:00]
Podman related question. I will defer.
Bhaya, should we add a .inv file to Docker container? That's a great question.
So we'll get to that next. We'll be discussing environment variables next.
It's a good question, whoever has it. And I'll give you a few practices to, you know,
where to store environment variables when you have Docker images. All right.
So for the people who, for whom it's still building, I'm not trying any more commands.
Let me just share a few things around environment variables. So right now, if you look at it,
our source/index.ts uses the Prisma client. And if you remember, there is a top level .env file,
## [51:30]
which I don't see because I probably removed it. Do you know .env.example? No. Okay.
So there's a, if you remember when you used to run npx Prisma init to initialize Prisma,
it would create a top level .env file for you. It would create a top level .env file,
inside which you would write, you know, database URL equal to whatever was your database URL.
This is how you stored your database URL. For example, let me quickly go to console.avian.io
and get my database URL from here. Copy. And I've already migrated this database using the schema.
## [52:00]
So it will work for me. It will not work for you yet if you're trying it. So don't worry about it.
It doesn't work for you right now. But this is how we stored the database URL using Prisma.
If I run node index.js now and go to postman, I can send the other request as well. The post request
that will actually store some data in the database. It will not work for you because you've not yet
migrated your database. We'll eventually get to doing all of this. Don't worry about it.
It's giving a high level idea of where you store your secrets. This specific URL is something you
should never share with anyone, right? You guys can see it right now. So you guys can clear my data,
## [52:30]
you know, use my database, use my resources. I'll pay for them. So you should never commit this,
which is why if you look at the GitHub for this specific week, you don't see a top level.env anywhere.
I have not committed this specific secret. The question is, considering this never has this,
you know, secret, should the image have that secret? Should the container have that secret?
How will our final application work? When I start the container, how will it have the database URL to
deal with? That's a good question to ask. If I go to postman right now just to show you if this works,
if I go here and send a post request to /only with a username and a password, it says socket hang up.
## [53:00]
I could probably build. I would have hoped it would have worked without a build. Let's see.
Validation error, database URL.
Environment variable not found database URL, even though I have a top level.env.
Can anyone quickly tell me what's up? Missing something obvious here. Database URL is present in .env,
## [53:30]
but I'm not able to see it. Double quotation. I don't think that should matter.
Yeah, that's not it.
Db UI not in string. No, it's not that.
Container. Oh, no, I don't have a container running. I'm just running it locally.
Notedist/index.js. Forget Dockerfile. I don't have a Dockerfile. I have a simple .env file where I'm
## [54:00]
running this. It's not quotes. It's not source error.
Single quotes, someone said. I don't think they will change anything.
Try Pisma Migrate or Generate. Oh, yes, that's it. Thank you, sir. Bounty $50. Sangram wins it.
So I updated the .env. I did not regenerate the client. So, you know, whatever this client is,
wherever this is coming from, it does not have my database URL. So I just need to run npx
prisma generate. And there you go. And you run this, as you can see, it says environment variables
## [54:30]
loaded from .env. So it's getting my environment variables from there and then putting them here
in the client. And that was the issue. Now, if I run npm run build
and start it, you will see I can, you know, actually connect to the database. This request is
taking time. It says done signing up. So this is how you would do it locally. But the question is,
how do you do it in an image? There are a few ways. Number one, you can pass an environment
variable like this. Env, Docker, whatever database. I'm sorry, this is the right syntax. This, you know,
## [55:00]
A equal to B, I think is this. You can pass it over here. But what's the problem over here?
Whenever I come into my Docker file, this secret reaches, you know, GitHub. I don't want GitHub to have
this specific secret, which is why you don't usually want to hard code the database URL in the Docker file.
In fact, you don't even want it on Docker Hub. If I have this, you know, image that I eventually
deploy to hub.docker.com, I don't want anyone to come into that image, pull that image and see my secret.
Your image should be secret independent. When you start the image is when you should inject
an environment variable, which is why you will notice in slide number 12, I say Docker run,
## [55:30]
add the port mapping and here I introduce the database URL environment variable and run the
specific image because I don't want my image hardcoded here. Can I do it? Yes. I can hardcode my image,
my secret in my image. And this is basically the question. Do you want your secret to be part of
your image? It depends. If this specific image that you're pushing to Docker Hub is a private image,
you probably can do it. You still shouldn't do it. You should pass your environment variable during
execution. When you start the image is when you should inject the environment variable. So I'm going to
## [56:00]
remove this from here and then run the Docker image with the environment variable and it'll work. It'll
not work for you. You don't have database URL yet, but after the class write out and yeah, this is the
right way to inject a database URL into your image. I forgot what the name of my image was. So let me
quickly show you that it works. Docker ps. So Docker run port mapping and then inject the environment
variable over here. Do not have it in your image. If you look at, if you start the, if you start only
## [56:30]
the image without this injecting environment variable, the post endpoint for signup will not
work. It does not have access to the environment variable. If I started with this environment variable
and then go to postman and, you know, try to hit it with a new username and password, you'll see it
takes time. It says done signing up, which means this environment variable was injected to the final
node.js application. You might ask Akirat, if it was injected here, it means it was never run in
this npx prisma generate. Then how did it work? It was not working on your machine a while back when you
run this command. The answer is, if you inject an environment variable, then even if you did not have
anything here, during execution, the prisma client will sort of get the database URL from the environment variable.
## [57:00]
Just because I'm speaking a few things here, but let me know if you want me to repeat this.
The thing I'm saying is, okay, now I did not have the Docker URL, the database URL at all here.
How did injecting it inside when running this specific command create the database connection?
Because during client generation, we did not have the database URL, which is something, you know,
when we tried a few seconds ago, I will explain this very well again from the top. But for now,
the thing to learn is, this is how you inject environment variables. And this is how you start
the application. This is the only exact thing that I've added. And this environment variable will be
## [57:30]
started like put where? It will be put in your EC2 container. It will be put wherever you're deploying
application, which is why, you know, there's no secret leak anywhere. You don't have it here. You don't have it on
Docker Hub. You don't have it in your GitHub code base. This secret exists nowhere.
It exists only during execution when you actually start the Docker image. All right. Cool.
Do we understand this? Or was this a little bit early? Do we understand environment variables
and how you can inject them at runtime? By runtime, I mean, you know, when you're starting a container.
If you don't understand this, if you might remember from a few weeks ago, when we were starting Postgres,
## [58:00]
then also we were injecting environment variables. Let me take a pause here and let's see what's left.
More commands. Fine. So let's take a pause. Let me open chat. And then, you know,
after 15, 20 minutes, I'll go through, we already know Docker kill. So this is just one extra command
we can go through. And if we get time, we'll understand Docker Hub. We can do this tomorrow as well.
But we'll see based on, you know, how the ratio goes up, but right now it's like 70%. So any specific questions?
Okay. I'm going to answer questions now. If you want to drop off, you can drop off. I'll answer questions for a while.
## [58:30]
And then I'll just take through one more command on slide 13 and then this slide 14 we'll do tomorrow. So feel free to drop off.
It's a simple command. You can, you know, look at the recording. So you can basically call the class here.
I'm going to answer questions now. Fine. Can we make container inside a container? Yeah.
There's a whole project called Docker inside Docker, B-I-N-D. Not recommended, pretty anti of a pattern,
but apparently you can do it. Shouldn't do it. I've gone down this rapid hole only to realize something you shouldn't do.
Docker database versus cloud database. Cloud database. How Prisma get access to environment and time?
Okay. So this is a very good question. And, you know, let me share a few examples of, you know,
## [59:00]
the thing I was talking about that I thought for a while, let me explain in a while. The thing was,
let's say during, how do I stop this?
So forget Docker for once. There is no Docker. There is a simple .env, not just project,
forget this Docker exists, forget this Docker exists. There's a simple .env where you have your
database URL. And when you are generating your client, you run npx Prisma.
generate with this over here, when you run npx Prisma generate with this over here,
then your Prisma client will, as you can see, it says environment variables loaded from here.
## [59:30]
It will understand. It will have access to your database URL, but let's say I make this empty.
If I make this empty and do npx Prisma generate one more time. Now, my client doesn't know what
the database URL is. It's not present anywhere in my source code, which is right. Now,
if I run node index.js, whatever, so npm run build followed by node distrash index.js.
You will see if I send a request, it's pretty much, you know, breaks. It says cannot find the URL,
database URL. But if I do this database underscore URL equal to
## [60:00]
something, I'm not putting it in .env, .env is still empty. But if I do this, if I, this is a way to
inject an environment variable inside a node.js application. If I inject an environment variable
while starting a node.js application and send this command, you will see it works. Did not work.
Did not work. Let's see. Let me try one more thing. Maybe I'm not, most of you are not. Let's try to
set. So there's another way to set an environment variable. Let's see if that works. Export database
## [60:30]
URL equal to this thing. And then run node dist slash index.js. Send. And did not work again.
Let me try one last thing. Start. I'm sure someone in the chat knows the answer. I can see a few people
popping up. But let me quickly try and then I'll open chat. If I run this
npm run start database URL that looks right. Still not work. Okay. Now, so let's just see first, do we get
## [61:00]
console.log process.env.database URL. Let's try to log. If you're able to get, we are able to get a
database URL. If we start, it does not work. But then how did it work in the docker file? Because
in the docker file also, when we were generating the client, we did not have access to the URL, but
when we were running it. Oh, it didn't work here as well. Now, what does this work the last time we did it?
## [61:30]
Database URL, what did I do? Let me add something up.
This did work the last time, right? Let me open chat. Okay, so I had ad hoc of slow, slightly ad hocish of a class. Let's see a few people are saying something.
Prisma migrate. No, I get it. Miss and and. Email error. Can we get variable at the toggle.tmv file?
No compose file, show about the docker file. Email field. Production. Don't think that's it.
## [62:00]
Oh, yes, yes. Thank you, sir. Unique constraint. Saurabh Padman. Sorry, Padman. What? I apologize.
Saurabh wins the bounty. And the thing why it was, the reason it was running and it's not running right now is
because of a unique constraint. Uh, $50 bounty, sir. Thank you. It's because I'm sending the same email
again. Um, and you know, that email already exists in the database. Now it does work. So now,
trying this one more time. Let me stop the docker container. Docker ts, docker kill.
And now, uh, what I was saying was, even though my .env file is empty, if I start, uh, you know,
## [62:30]
there you go. If I start node index.js and while I'm starting it, I inject this variable. It will still work.
As you can see, the variable got logged, which means, you know, process.env.database url exists. So basically what's happening
this Prisma client somewhere is, it basically gets, you know, my process.env.database url or
the default url, which we did not give it a default url. But since we injected an environment variable,
it worked. Uh, and now if I go to postman and send it, it does work. I was just, you know,
sending an email that already exists, which is why it was throwing basically this error. The same
## [63:00]
email cannot exist twice in the, um, database because, you know, we have a unique constraint over here.
All right. Thank you, sir. Sorry. Kudos to you, sir. Good one. All right. Uh, now I'm going to open chat.
Um, firstly, how are we doing? Uh, did you understand this part? I went a little quickly.
Uh, so I can summarize this part again, but do we understand this? Are we good to go?
Or should I summarize? Are we good to go? Yes or no? All right. Good to go. Pretty good. Um, cool.
So in that case, uh, the next thing then quickly that we should learn slash is good to know is this
thing right here, um, on slide 13, which is, um, some more commands, um, specifically docker kill
## [63:30]
we understand. So docker exec, this is a common command to execute a command inside your container.
You have started a container, but let's say you want to see the contents of a file there.
Let's say you want to SSH into that container and you'll get shell access. For that you can use
docker exec. So if I start another container, docker run, doesn't matter what, let me start a docker
container. And now let me go to another terminal where first I run docker ps to see all the containers
that I'm running. I'm running this one. If I want to see the file system inside this specific, you know,
um, container, if I want to literally explore the container and, you know, get bash access to it,
## [64:00]
then I can run docker exec. Now, if you want complete access to it, you have to run it in
interactive mode, which basically means, you know, you're not running a single command. You
want to perpetually open this container. Then the ID of the container, which you can get from here,
space slash bin slash dash, basically means run this command in this container interactively.
And now, as you can see, I'm in the slash app folder. I'm in the working directory. If I pass
ls here, I see my node modules, I see package log.json, I see dist, I see prisma, I see source.
This is all of those files inside my mini container. If I run top, I can see the CPU usage. If I run,
## [64:30]
I don't know, PWD, I can see I'm here. If I want, I can explore this container a little bit more.
And whenever I'm done, I can exit out of it and I can reach back my Mac machine. So this is my Mac
machine. If I run docker exec dash it, the ID of the container and then slash bin slash bash,
this is my actual container, the file system of the container. You know, if I want, I can kill the
process that's running on 3000 and my container would die. So, you know, you can do notorious things,
but if you want, you can just, you know, explore your code base, do things like these. So yeah,
docker exec lets you run commands. You can run them interactively, or you can simply be like,
## [65:00]
I don't want to run them interactively, docker exec on this container ls. Then what will it do?
It will just run ls in this container and return you and exit out. You're not running it interactively.
If you want to run it interactively, then dash it. Cool. I'm hoping that's pretty straightforward.
That's pretty much it. That's a decent chunk of docker. The good thing to learn,
or the big thing to learn here is creating your own docker containers for your application.
So if you look at, you know, the contribution that that person made, let's see.
If you look at the pull request for whoever added, or this guy added docker ignore,
but there's another, so this is also a good contribution, right? Someone added docker ignore,
## [65:30]
but there's, I think the same person only added docker file as well. Let's see.
There you go. So this person added a docker file, updated the readme,
added something called docker compose, which we'll discuss tomorrow. But if you look at the docker
file, it's pretty similar, right? From node 20 alpine, working directly, they selected slash,
slash, slash, slash, slash, it doesn't matter. There's something different they did.
They copied these separately for some reason, and then ran npm installed, and then copied the rest.
They could have just, you know, have a single copy over here, but they selectively copied a few
things, ran npm install, and then copied everything else. We'll see why they did that tomorrow.
## [66:00]
And then exposed 3000 npm run, dev colon docker, which is some script that, you know, they introduced
over here, which as you can see, injects the database URL, and then does bisma migrate deploy,
and next dev. This next dev is what starts the application. So this is the contribution that this
person made. I think there's a boundary. I could be wrong. That's what probably was I know.
If there wasn't, there should be a boundary to this. It's like pretty obvious boundary to win.
And they updated the, believe me, that Docker Compose is, I'll share what this is tomorrow.
This just seems like they cleaned up the schema a bit, changed the log file, that's it. So yeah,
this is hopefully something you can understand and do now. And the only thing that's left now,
## [66:30]
for at least today, for the simple stuff was pushing to Docker Hub, which you can follow these
steps. It's very simple. Just Google it if you want, but just sign up to Docker Hub, create a new
repository over there, similar to how you create a repository on GitHub. And then, you know, do a Docker
login to actually login to Docker CLI, and then simply run Docker Push. The only thing that's weird here is,
you know, you have to make sure you name it a certain way. For example, if you have 100xDefs username,
then whenever you create a repository, that'll be 100xDefs slash that repository name. So make sure
you're tagging your image correctly with that specific name, 100xDefs slash your repo name,
and when we're pushing, you know, you're doing the same thing. That's really it. We'll cover this
tomorrow as well, but you know, feel free to take it as an assignment and try it out. With that,
that's all for today. A quick recap, what have we done? We understood the why's of Docker,
## [67:00]
we understood what is containerization, history of Docker, the founder of Docker, things like this,
how to install Docker on your machine, inside Docker. This was, you know, containers, images,
what are the other things we learned here? Totally forgot. I remember the diagram a bit. Yeah,
Docker engine, CLI, things like these. Then we understood containers versus images,
boot mapping, common Docker commands, Docker and Docker build, what is the Docker file,
creating a Docker file for Node.js application, building the image, running the image, passing
environment variables, and then some more commands like Docker kill, Docker exec. Tomorrow,
we'll understand. Pushing to Docker Hub if you want to know more, we'll understand volumes,
we'll understand networks, we'll understand layers. If you understand layers, networks,
volumes, and pushing to Docker Hub tomorrow, that's great. That's more than enough for,
## [67:30]
you know, what you need for most use cases, at least for a long time. With that, open for questions guys.
All right. Start on top. All the images have base Alpine versions. No. So Node, Golang,
all of these will have, you know, base version and Alpine version, which like, so depends. So
Node.js, if you, if, if you select the base image as Node, if you look at, you know.
Oh, sorry.
Okay. Something's up here.
## [68:00]
Okay. One second guys, something has broken.
Okay. What I was saying was, if you look at Docker images,
you'll notice this has a size of what? 1.29 GB, because this brought a very fat
image on that machine. The Alpine versions are slimmer. If you install, if your base image was
Alpine, Nodealpine, then you'll see like 200 images over here. So it depends on, you know,
who has created that image or not. It's not necessarily every, every, you know, Golang,
Node.js, every language has its own Alpine versions, most of them do. Always have to use,
## [68:30]
for using, always a good idea to use smaller images. Do we have to kill container every time
we change project? Not necessarily. Your container can run perpetually. If you want to run something
else on the same port, then yes, then you need to kill the container. Docker images may change
. Can we change the image? You can change the image. You can regenerate the image.
You can repush the image. In fact, every image has multiple versions. If you go to, you know,
hub.docker.com/mongo, you'll see, you know, Mongo has multiple versions. So as you update your images,
you give them new tags and push them. This is 5.0, this is 5.0, this is 5.0, local,
5.0 and so forth. So there are multiple versions for every image. You can keep regenerating them.
And as you regenerate them, you will, you know, create new versions and push them.
## [69:00]
Um, I don't think worth G-Soc organizations worth this time. I'm confident getting set in an org,
but I don't want to work because the technology is outdated. Yeah. If money doesn't matter to you,
so back then there was a lot of money for me. So I would still do it. But if money doesn't matter to
you, I don't know how much they pay. I think they still pay a lot. Um, that's fine. That is two.
If it's a very outdated technology, but the good thing you get is, you know,
the motor work experience. I would still do it. You know, you can do a half-hearted job,
but I don't think it's the worst idea. If you, if you're saying you're getting it,
I would still take it. Um, but that's just my opinion. Um, what, okay,
Docker images, what I'm confused about is Docker images like a snapshot of the code.
It is a snapshot of not just the code, but the file system. It is a snapshot of what everything
## [69:30]
looks like after all of these things are done. It's not just a snapshot of the code. It is a snapshot of
another snapshot, which has node.js plus a bunch of your code and then a snapshot. Um,
what I'm getting confused is that, um, code or image updates, the code changes,
and then we have to build, you have to build image again and push it. So anytime the code changes,
you will recreate the image. You will push a fresh image to Docker Hub. Um, we might not might,
## [70:00]
we will do this eventually. Okay. You know, we add a CI/CD pipeline and what will happen in that Python
is anytime you push to GitHub, anytime a commit happens, a new image is generated and that new image
goes from GitHub to Docker Hub. Uh, we'll get, I don't know, this was very easy to understand,
but, um, we did this in the last cohort, which is why, you know, we'll probably do this here as well.
Okay. We'll write a CI/CD pipeline so that whenever on GitHub, a new commit happens, um,
there is a pipeline that runs here that pushes this new code over to, you know, Docker Hub.
And then if you get the time wheel also in the same pipeline, right, once this has reached Docker Hub,
go to AWS and, you know, pull the latest image from Docker Hub and rerun it. We did this in the last
## [70:30]
cohort. Um, we might do in this code as well. That was what we did in CI/CD last time,
but yeah, every time there's a new commit, a new image is created and then you pull it again.
Every time there's a new commit, a new image is created. Yes. Isn't that a lot of space? Yes.
So you add like expiries after three months, all images get deleted. Um, or you know,
you have only 100 images at a time, but it's not too expensive, you know, keep pushing images on every commit.
Um, version control may manage hota hai, code changes are happening in Docker,
in Git to Docker images is also getting upgraded. How? So yeah, as I said,
every time there's a code change that gets pushed to GitHub, you will eventually add a CI/CD pipeline
that will push that change over to Docker Hub and then pull, go to the AWS machine and pull that
## [71:00]
new image over there and rerun that image. Why /bin/bash inside container? Because /bin/bash
starts that bash session for you on that container. Basically means I want to start a bash session
in this specific container. Does Docker have its own network like a private subnet in AWS? No,
not exactly. Your Docker, uh, container has its own network, um, has its own private IP. Um, but it
does not have its own network in AWS. You have your host machine, your host virtual machine, wherever
you're running it. And it's just a network of that machine. Um, use case, if I have one container front
end, one container backend and don't want the backend to be exposed. Oh, then you just don't add the port
## [71:30]
mapping for the backend, right? If you don't want the backend to be exposed, you start the frontend
like this Docker and dash B, whatever your port mapping is. Frontend, whenever you start the backend,
you don't add any port mapping. So no one will be able to reach that backend container. Um,
honest inputs, please consider once. I need to make a project for internship application. Can you
suggest a good one? It solves the problem using stack types of data. So here, the project doesn't
matter. I mean, so make something close to the company, but more than that, use the most modern
## [72:00]
syntax. Make them very, uh, make them very super impressed. Yeah. This code base is even cleaner than
ours. Add a CI/CD pipeline that pushes to AWS or whatever the cloud provider is, you know, show them
this extra bit of things that you can do so that they're like, Oh, this is a person. I mean, don't do a
little too much. If it's a big company, the employee might get intimidated.
You know, he'll come and take my job. But if you're talking to the CEO, over and press.
Add a CI/CD pipeline. What matters is how clean your code is, what technologies are
using. Project does not matter, but you know, if I had to pick a project, I'd pick a project close
to what that company does. Currently, I'm going through week two and week 15 classes are very big
to me. I guess, yeah, you'll have to finish the. Yeah, that's correct. Um, another motion
## [72:30]
doc. Uh, another motion doc. I want to use S3 client on the medium clone for posting images.
Is it necessary to use connection pooling for that too? No S3 client.
If you're, if you, so if you're using, if you're uploading images in medium clone,
search for something called pre-signed URLs so that your browser directly sends an image to AWS
and it doesn't go through your, you know, middle server. Um, yeah. Uh, in that case,
you have to worry about connection pooling. Um, if you do send it from your backend,
I think it's fine. You don't need to, I don't, I don't know if there's a concept of connection
pooling basically. Um, and anyways, it doesn't, so S3 initiates a new connection. Anytime you're
## [73:00]
sending an image or a video from a server, which is why you know, it doesn't matter in your case,
you probably don't need this concept of connection pooling in S3 clients. Um, not found after this.
Yes. NPM run dev is not found. That, what does that tell you? It tells you your package.json
doesn't have a dev script over here. So add a dev script in package.json that does whatever
node index.js or whatever node dist/index.js. Uh, let's see.
Um, does Docker have its own network? Like, I'll answer that.
Please, uh, advanced div commands. Sure. Like, sure. Like rebase and stuff. Okay. Uh, way down
## [73:30]
the line. There are a lot of things on the stack too completely. We have to complete it up next
and stuff. But eventually, sure. Docker run this thing, dash E this thing. That looks right. Um,
so image name, Vijay, make sure you're replacing it with your own image name. Um, my company works on
payment devices and we have to deploy many devices in different locations. And can we create an image
every time of the entire OS and all the software there? Can Docker be an alternative? And we create an
image every time of the entire EIE. Exactly. So yes, Docker can be an alternative there,
even better is what you can do is, so your use case sounds pretty straightforward, right? You have,
um, an application that needs to be put in various locations. And you know, one location might have
## [74:00]
AWS servers, one location might have GCP servers, one location might have your own native machine,
you might own a data center. So in these cases is where Kubernetes is actually much more,
call it useful than Docker. You still use Docker. You probably still use Docker at the least.
And you know, so what you'll do is you'll, in every machine of yours, you'll just start Docker,
the Docker runtime and then you can just run that image. Um, but eventually you'll see a lot of power.
Like this is exactly what Kubernetes solves. If you have various cloud environments where you have,
you know, multiple machines all around the world that are not on AWS, let's say,
very easily orchestrate, you know, code on these machines. Um, let's look into that. Um, if,
if I was here to start off, it's plain Docker file syntax onboarding. The good thing is,
it's not too many lines of code. It's 13 lines of code. It says,
## [74:30]
KONSI BASE IMAGE HAI, where, what should be the starter image, which means, you know,
another image from Docker Hub from where we build the rest of the image. Starter image is Node.js,
a basic Ubuntu machine, which has Node.js installed. Then it says,
working directory KIA HAI, what is the place where you want to copy the code and run these commands.
And we say /app. Can you name it /arkirath? Yes. Depends on you. /app/user/local/app,
these are like common cases where you store your application. Copy over the source code from here
dot into the container. Can I do this?
## [75:00]
Copy package.json over to dot, then copy package -lock.json to dot, and then copy source to dot,
so on and so forth. Yes. If you don't want to copy everything, you can go line by line. The goal is,
you copy all the contents of the project over to the container image, then run, and install,
and run build, and generate. Tell what ports the container should expose. And then finally,
a command that runs eventually, that runs when you actually start the container. These run when you
create the image. That's a high level. Can we delete .env then? Yeah, you can delete it.
You usually have it for local development. So usually what you have is actually .env.example,
## [75:30]
which is something you commit to, you know, GitHub as well. You have a database URL equal to
your DB here. This is what you usually have. And whenever a new developer clones your project,
they get this .env.example, copy the contents from here, paste it over here, and then replace this
with their own database URLs. That's how local development works. And for prod development,
yes, you don't need .env, you can just inject the environment.
Why didn't you start cmd node index.js in one go? Why separately? Oh, so this is like common
syntax when you're starting. So when you do node index.js, when you do node index.js, you're actually
## [76:00]
running node the command and giving it various arguments. Index.js is the first argument. Whenever you're
running docker run exec dash it slash bin whatever you're running, this is the command that you're
running. These are the arguments that you're giving to it, which is why not just here, you know, in
various places you will see, you know, you're giving us an array of commands rather than, you know,
writing node this slash index.js because you're not running node index. This is not the command you're
running. You're running node. You're giving this as the first argument. Can you give more arguments?
Maybe if your application does not, that's a high level of, you know, why you'll always see, you know,
## [76:30]
even when you're using something like either spawn or exec, which one probably exec in node.js, you'll see, you know, you first pass in node and then you pass in a bunch of, you know,
a bunch of, you know, array of arguments. So yeah, that's why. Cool. Yeah, I'm a little busy right now. What CMS PRs have I not reviewed?
I thought I, I tried to clean it up here. I'll get to it. Thanks for the reminder. This week was a little busy. Can we go through CMS codebase?
One more thing. Wait for another. So we have a few things left in next.js, specifically middlewarez, client side rendering,
source side rendering, and next auth. There'll be offline videos on them 99% next week. After that, after that, you can go through it. Cool. Let me go through all the notion docs.
## [77:00]
Very long recall doc. Let me come to it. Let me look at the smaller answer. This one's not open. Check Docker version. Check Docker container running.
Remove Docker. Check Docker. Create a new Docker container. To pull an image manually. To start an existing container.
To stop running container. To execute a command running. To get out of a comma. Oh, I didn't know this. Nice.
To expose a container on multiple environment variables. Beautiful. So $50 bounty, sir. I'm going to yoink your thingy.
And if you could just take $50 from. From rookie.
## [77:30]
Yeah, I'm just going to copy this over to.
To this week's whatever.
Oh, it's the wrong one. Never mind. I'll copy it. I hope you don't forget.
Yeah, thank you.
Oh, sorry. Where did the recall one go?
Feedback.
Refresh this page while counter questioning. I am updating it live. Okay.
Please extend this thing. This was happening, I say. Probably a little bit more than this.
But yes, this is happening. March end at the very least.
## [78:00]
Challenging topics to cover. We'll cover.
How to integrate verification. Email. If.
Probably can get it covered from someone.
Very simple. If you know, very simple.
If I don't do it somewhere else, I'll get somewhere else to do it.
MVC sure.
Because MVC next.
Very low down the breadline. Sure.
This will probably come very well during the open API spec.
Auth into React application. So React application cannot use next auth.
But I'm assuming you're saying.
Token on the client side. How to proceed.
So React right. We can do React auth.
We've already done React auth. We probably want cookies.
And a bunch of things that I did not.
## [78:30]
As you know, simple. This will definitely come.
Here's a little bit AMS session with you are the best.
So I request you to start at least one AMS session per week on Wednesdays.
On weekdays. I will not commit this.
Because you know, time commitments. But we'll see.
This is a. Let me do a quick poll.
Thank you for the small a lot here.
And honestly tell.
Are TAs responsive?
Yes and no.
In your class, that's not the case.
The second question will be, you know.
What do you prefer?
TAs or personal level?
So 66% which is good, not great.
Not as bad as ice cream on them.
## [79:00]
What is better?
So I have a few options here.
Discourse.
Like I'm sure you guys don't know what discourse is.
But it's pretty good.
Discourse.
Not discord.
If you don't know what discourse is.
Select Reddit.
A subreddit where people can post doubts.
And you can answer them.
TAs, discord, doubt sessions.
And then lastly, you know.
Harkira's live session.
Almost.
This is a very skewed sort of a question.
Of course you guys will select Harkira's live session.
Shouldn't have asked this question.
Okay.
Cool, cool.
This is great by the way.
Thank you for this.
Bookmark.
So I won't forget.
A lot of these topics are in my head.
Just not getting the time to get with them.
And extension.
Don't worry about it.
March end.
## [79:30]
April mid.
April end.
Doesn't matter.
As long as 0 to 1 people are getting value.
And it's not getting very high level.
You guys can stay.
There's a recoil question.
Can you just help me?
I have a single API.
I have two different atoms.
For example, one atom will store an array.
Another one will store an object.
How can I set data in both the atoms using a single selector?
Is it possible?
No.
You can never set data on a selector.
You can give it a default value.
You cannot update data on a selector.
It's called selector for a reason, right?
Can you please tell if this is correct if you do it?
If no.
How to achieve it?
So you need to achieve it by atoms.
## [80:00]
You can't update data on a selector.
You can give it a default value.
Or you know how to fetch that selector's data from other.
Set data.
Use set recoil state.
Atomy.
Atomy.
These two look right.
Use recoil value.
Okay.
Why are you doing all of this inside a selector?
This is just hitting an API endpoint, right?
And getting the data.
Why not do it?
## [80:30]
It does not make sense for this to be a selector.
This needs to be a selector.
If the data inside is reactive.
If this data depends on another atom or depends on another selector,
then it makes sense to get a selector.
This is just standard data.
This is just, you know, an HTTP.
You cannot write return one from here.
I mean, you can't believe.
No need for it to be a selector, right?
You store things in selector.
It's reactive.
Which this thing depends on something that changes.
If this was a hook, which it isn't.
It's a simple fetch call.
If this was a hook is when it would make sense.
Basically, you do this inside a function.
And then go from there.
This data IDB come from a function.
Which basically means you might have to do this inside effect.
And then set the data.
Oh yeah, that's a high level.
## [81:00]
Hopefully I answered your question.
We're going to open chat one more time, guys.
And then we will call it.
By the way, excited to see you guys in Bangalore.
We're doing a few things.
At least I'm trying to do things.
I don't know what will happen.
A lot of people are coming.
X thing is coming.
All the fan people will be there.
Someone from Solana is coming.
It's a big venue as well.
I'm continuing to one of the orgs.
You shared from the previous cohort.
There was another guy that came in that org.
And now made very good contributions.
And within a week, he got the GitHub sponsor from the founder in Bangalore.
And I'm sure he would get the remote job.
I'm sure too.
Now I stopped contributing there.
Should I figure out a new org?
## [81:30]
So it's a GSoC org, right?
No, it's not a GSoC org.
I mean, you can still get that in the same company.
But it's not a zero-sum game usually.
If someone's contributing, it doesn't mean you cannot contribute.
That shows someone's discord.
Yes, they're going to fill him in first.
So we can choose.
Yeah, this is probably part of life.
And you know, timing.
He came, if you would have probably stayed for a week and offered an interview,
did not happen.
Now it mostly won't happen.
So, you know, he'll get first parties.
Depending on how much people they need now, I would either move or stay.
Three questions.
## [82:00]
How to find good repos for contributing?
Let's find what interests you.
I don't point to repos anymore because they get spammed.
But you can do two things.
One, find a repo that's very good code that's written.
So a lot of websites are open source.
I can say one name because I sent it many times and the contributor is very nice.
Do it for the skills.
Don't do it for a job.
Job will be an eventual outcome.
Yeah, that's what I say now to avoid any spam.
Why not use Docker in production for databases?
Yeah, so a few reasons.
One, so it's not like you don't.
You do.
Sometimes you do as well.
It's just generally a little scary to own database deployments.
## [82:30]
Because if data gets lost, you're screwed.
So it's usually something you defer to cloud providers.
If you use RBS from AWS or you use whatever, NeonDB, AVM.
Database is something you don't usually want unless you have really sensitive data
that you don't want to share anywhere.
So that's one, but generally when you're starting it by running inside a Docker container
is a little scary because of a little bit because of persistence.
You can add persistence to Docker.
By persistence, I mean if a container goes down, the data gets lost.
You can get rid of that when you're using Docker.
I've seen people, in fact, you know, by previous companies,
the database was owned in-house and ran not using Docker,
but you're using Kubernetes, which is running Docker under the hood.
## [83:00]
And in Kubernetes there's a concept of something called persistent volumes,
which pretty much lets you do the same thing.
It lets you create as a persistent volume where data remains always.
So you do it.
But generally, you know, unless you have a very data sensitive application,
just defer the database, outsource it to, you know, a provider.
How can we trust if a Docker file on the registry is not corrupted?
You cannot.
Can you, can you trust a software that you're downloading a machine?
No, right.
You can't read the code base.
Similarly, you can't trust a Docker image.
What if Ubuntu image itself gets corrupted?
Yeah.
Yes, that is true.
What if the express NPM library gets corrupted?
Everyone that uses it gets corrupted, right?
So, yeah, a little bit of trust there,
## [83:30]
huh, people are not putting corrupted code, but yeah.
How often, and also like these are audited from,
like there might be a certain version that gets corrupted,
which is why it's usually a good idea to, you know,
whenever you are using Docker containers locally,
you download a certain version or what's called like a hash
of a certain version that's been audited by someone.
So you know at least this hash is not corrupted,
a future one might be,
but this specific tag is not corrupted, it's been audited.
A lot of times, whenever you have a security review
in your company, the first thing they will tell you,
I know this because I did this and then you know,
the security review company came back with this and said,
tag this to a certain version and the version needs to be,
you know, some version has been audited.
## [84:00]
So you know, it's a clean version.
How to find, okay, I answered that.
So your future for Django developers.
Yeah, it's like most of the, not most,
a lot of GSOC organizations this year are Django and Python.
So, and the only side looked at,
but I know a lot of companies,
the Web3 company that I referred a few people to,
they use Django, that's a private stack.
They're in Bangalore on site.
I mean, if you want to get referred,
let me know, but you know, they're very smart people.
So I don't know, make sure you're very good at Django.
And then they have, the whole stack is
I'm happy for you, but it's on site in Bangalore.
I'm trying to build and grow an application
that got some errors like crypto does not want,
## [84:30]
well, yeah, yeah, yeah, exactly.
Crypto does not work.
And the crypto library does not work on the edge,
specifically, not specifically,
especially if you're using it on, you know,
Cloudflare workers, but let me give you a question.
This is really confusing with all the sessions and stuff.
What are the things that I have to
use to do all the stock graphs,
get the stock data in real time.
I found upstocks has some APIs,
but it's haven't really dig deep into it.
So you want to create a crypto native,
okay, I don't understand what you mean is crypto here,
the crypto library of cryptocurrencies.
But if you want to, you get crypto data,
CoinGecko has an API.
If you want to get, you know, some other data,
there are bunch of APIs, as you said,
upstocks, bunch of similar, you know,
## [85:00]
API providers that let you get the current price of stock,
which I'm assuming is what I need.
Um, three questions here.
Medium application.
Well, right off the bat, it's a little what's up here.
You know, you see the issue.
Yeah, this isn't great, my friend.
Not something I would doubt on a chat over here.
So this is exactly what I built.
It's like an earlier version of it.
So make something better and then I'll be happy.
But it's good.
It's good start.
But again, a lot of things to do before you can, you know.
How do you know the current app is running on a Mac port
## [85:30]
or running on a mapping from a Docker?
And why are you using npm build if it's already there
in the Docker file?
Um, so how do you know something's on the Mac machine
or the Docker machine, the Docker container is...
So there are a few things that are happening, right?
You're telling the, you're telling Docker,
I'm going to expose something here.
You're running this thing,
which is actually starting something on the port 3000 here.
And then you're giving a port mapping here.
Okay, something on Mac 3000, please,
any request that comes here, please go here.
Lastly, you know, always run commands on your Mac machine
to check what is running on a certain port.
## [86:00]
For example, if an ns-f3000 basically nothing is running.
If I...
Something should be running here.
Maybe I'm just not able to read the output here.
But again, it's like very easy way to find out
if something is running on your Mac machine.
And whether or not something is running on the container
depends on your application logic and, you know,
what you're starting over here.
Go to the bottom.
Fail to solve, fail to read Docker file, open...
## [86:30]
Thank you.
## [87:00]
Thank you.
## [87:30]
Your answer is right there, right?
It says Dockerfile doesn't exist,
which means you're either not in the right folder
or you have named the file incorrectly.
It's not, you have not named in Dockerfile.
So just fix that.
I can explain drawing how Docker and Docker under Ubuntu
and Ubuntu ke under app and dependency kaise kama karta hai?
Kaam karta hai.
I can explain Docker and Docker ke under Ubuntu
and Ubuntu ke under app.
Oh, okay, okay.
Yeah, so my Mac machine,
I can start an Ubuntu container here,
## [88:00]
which means I can start a mini machine that is running Ubuntu.
How do you know how?
I can just go here.
I can say, bro, base image needs to be Ubuntu,
whatever latest version.
I just need to make sure, you know,
something keeps running always.
Otherwise, it will start and the container will stop.
But if I'm able to run a command that's perpetually running,
then I just need to run this specific container
and then I'll have a mini Ubuntu machine running.
If you remember, I showed you a command,
Docker exec that lets you go inside this mini machine as well,
SSH into get shell access basically,
and then you can run multiple commands inside that container.
This is your Mac machine,
inside which you have an Ubuntu container.
## [88:30]
Harkirat, is this Ubuntu container inside some Docker thingy?
No.
Docker is just the thing that lets you create these containers.
Whenever I run a command,
my Docker starts something.
Docker will be like,
okay, I am going to start a container.
And then that's what's starting over here.
That's a beef of, you know,
Mac inside Ubuntu,
someone asked,
can you start Docker inside Ubuntu?
Can I create a small Docker instance inside,
inside which I can have another container?
And the answer is,
from a few years ago,
when I've had the same question,
I had reached something called,
Docker inside Docker,
D-I-N-D.
There is a way to do it,
## [89:00]
but it's a very weird pattern,
you probably shouldn't do it.
In some use cases,
it feels like this is something you should do,
but almost always,
you can find another way to do it.
Okay.
How can we answer that?
Bro, authentication,
so we have done authentication using,
okay,
authorization,
there's a little difference,
okay,
there will be an authorization,
authentication,
cookies,
I guess these are the three things,
that a lot of people want to learn.
This was part of that Docker,
that person pushed it,
so I will do it.
How is Docker useful,
## [89:30]
when we are hosting our applications to AWS?
It's not useful,
if you host it on an EC2 machine,
but eventually we will see,
okay,
you know,
this is GitHub,
from GitHub,
you push,
anytime there's a commit,
you push your new image to Docker Hub,
and then once you've pushed this image to Docker Hub,
you will see a few things,
which you know,
mostly is,
you know,
usually a Kubernetes cluster,
or something called ECS inside Amazon,
that'll pull this latest image,
and start it automatically.
So,
we'll see how this happens later on,
but you know,
the idea is,
if you are running it on a single EC2 machine,
## [90:00]
like we've done until now,
like we've done it until now,
probably don't need Docker,
but eventually when you want to auto-scale,
auto-deploy Docker images on a Kubernetes container,
is when you'll see,
you know,
when it becomes useful in hosting applications,
what does the VM on AWS,
run the Docker file,
the entire project we do locally,
it runs the Docker file,
it starts right now,
the way we've done deployment until now,
it runs directly on the VM,
you can start it,
inside a Docker container,
on a virtual machine.
Is Docker file only useful,
when we are cloning,
and running someone else's application on a machine?
No,
it is also useful,
when you want to deploy from GitHub,
to Docker Hub,
if you want to create an image on GitHub,
actions,
and then you know,
push it to Docker Hub,
so if you have an action,
anytime there's a commit on GitHub,
## [90:30]
it will start a small Ubuntu machine,
run your Docker file here,
generate your image here,
and then push it to Docker Hub,
so it's useful there as well,
whenever you want to create an image,
it doesn't matter where you want to create it,
locally or somewhere else,
we use Docker files.
How is any variable passed for the Docker file,
when we deploy it?
That's what I said,
it is never present,
or it usually shouldn't be present,
in the image that's present here,
you should not have any secrets in this image,
whenever this image starts over here,
whenever you're starting a container,
is when you should inject the environment variable.
next auth we will cover,
and Docker hosting on AWS,
## [91:00]
can cover,
it's just you know,
it's just going to be me starting Docker,
on Ubuntu machine,
and just running the Docker on command,
so that's what you want to do,
have to do it,
but eventually we'll see,
how you actually deploy containers,
and you don't do container orchestration.
I'm currently,
it's a slightly off topic of a question,
so I'm going to ignore for now.
Why we should build lead code,
and replicate an isolated environment?
Oh,
I have a video on this,
where we hacked,
I got hacked Akira Singh.
Just go through this video,
it basically explains what you're asking.
Biggest mistake that said,
I was making 23.
The other question,
## [91:30]
oh sorry,
it was in the dock.
Should we always build containers,
for example,
to-do application?
No,
depends.
Depends on your company,
the company that you're working at,
the scale that you're going to hit,
do you need auto-scaling,
do you need aggressive auto-scaling,
do you have a lead code-like application,
you don't have to allow people,
a lot of companies work without containers,
without Kubernetes,
this is the fanciest thing to perceive you,
has some benefits,
you don't really need it,
unless you have a lot of scale,
you have a lot of orchestration,
when do you use Docker?
Initializing project,
in the end while deploying,
please try to restart your screen sharing,
face not visible in full screen,
last time it worked,
okay,
got it,
makes sense.
## [92:00]
Add this to your shelf,
what is that,
let's see,
clean architecture in React,
okay,
we put it,
alrighty,
any more questions guys?
can we configure a base,
we're going to need an organization,
you can,
you can have an organization specific base,
image that you deploy,
and all your organization,
yeah,
you can do that.
Yeah,
I was the one who implemented Docker file for CMS,
been following us already,
thank you for everything,
## [92:30]
oh,
thank you sir,
I appreciate you.
What if you have multiple environment variables,
you can just pass dash,
dash, dash, dash,
multiple times,
the column is long,
it will,
which is why,
you know,
you can write,
so eventually when you reach container orchestration,
you'll see the way you pass the environment variables,
something else,
if no one goes to an AWS container and starts,
you know,
Docker,
runs a Docker run command,
you use Docker for deployment,
when you use some sort of container orchestration,
and there the way to pass it,
it will be something else,
it's not,
you know,
passing more dash E,
what do you want to,
so yeah,
if you want to add multiple,
if you want to add the dash E command multiple times,
I think that was,
could be wrong,
let's see,
Docker run,
maybe just pass,
you know,
## [93:00]
if I'm not,
it could be wrong,
I think you can pass dash E,
that equal to something,
and then,
you know,
keep doing that,
this will be different,
I think you can do this,
thank you,
I also use it in my,
G-Sock video,
but you know,
I was being like,
oh,
I have a fancy setup,
I have a keyboard only setup,
but you know,
there are two things I recently learned,
which is like,
I think thanks to you or someone else,
I don't remember who suggested it,
and Vimium,
which is,
you know,
yeah,
another thing I used,
so yeah,
I'll be curious,
they have $200 on digital lotion credit for two years,
and Heroku,
should I use them?
## [93:30]
You can use them,
yeah,
you don't have to go with AWS,
for these KD applications,
all right guys,
let's call it,
instead of pulling Docker images to AWS machine,
you need to pull it on the machine,
you need to have the email somewhere right,
so you can't,
you know,
skip putting it on,
on the app.
## [94:00]
you need to pull it on the machine,
you need to pull it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
## [94:30]
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
## [95:00]
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
and then you can use it on the machine,
