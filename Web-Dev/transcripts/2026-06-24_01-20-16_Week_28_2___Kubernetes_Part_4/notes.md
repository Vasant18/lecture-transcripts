# Week 28.2 | Kubernetes Part 4

## [00:00]
the lab most probably is going to be us trying to deploy the code forces like application that we
have made in Kubernetes everyone should try this create your own assignments create your own
way of doing this we merge one of them I'll just do it myself but in the end this website will
eventually be deployed on Kubernetes we will hopefully this is in the pipelines but hopefully
do a contest here with you know bounties and everything for people in the cohort we might do
weekly contests based on DSA classes we have created a schedule over the next three months
for DSA classes you know actionable I have been unmuted for a while or what
never mind okay what I was saying was okay we will be probably doing contests here so you know
## [00:30]
we have to deploy this in Kubernetes so that we can scale it easily yada yada so this will be the
lab for this week before we get there we need to understand all of these volumes persistent
volumes persistent volume claims you don't need generally because you don't have persistent
volumes usually in Kubernetes you don't deploy databases in Kubernetes basically you can if you
want but usually you don't but still you need to go through this once and understand why you need it
before that let's go through config max and secrets if you do not know any one of these
today's class might be a little hard you definitely need to know all of this I repeat you definitely
need to know all of this the things that we covered last week this part even if you don't know it's
fine you can try to chug along but you know if at some point it feels like there's some prior
## [01:00]
knowledge you need it feel free to stick with that let's get that into it let's understand
secrets and config maps in Kubernetes until now Kubernetes now we have tried to deploy a few
applications we have created a Kubernetes cluster put some nodes in there put some pods running
nginx maybe our own backend over there created some deployments that let you create replica sets
that create pods for you and expose them using services this is what we did last week
yesterday I introduced something called ingresses which are very similar to services but they give
you some benefits on top of them specifically two types of ingress controllers we went through
## [01:30]
nginx ingress controller and traffic ingress controller I sort of introduced we weren't
able to get to it there are many ingress controllers that exist that you can use to expose your application
to the world so what is a very quick overview of how does Kubernetes work how will we deploy our
final applications in Kubernetes we will create a Kubernetes cluster how do you create a Kubernetes cluster
every cloud provider has a Kubernetes section today there are very big companies that are built out
of here we only support Kubernetes you can't even create raw VMC on our cloud provider we are a Kubernetes
provider so you will find a lot of cloud providers only for Kubernetes also and all big cloud providers
## [02:00]
be it GCP Amazon or Valter they have you know this section called Kubernetes where you can
create a cluster I already have one cluster running each cluster has multiple machines running what is
the cluster bunch of machines my cluster has two machines running
## [02:30]
Thank you.
## [03:00]
In there you deploy what are called pods, so this is a node, this is a cluster and inside
## [03:30]
the node there is a pod.
This is what general Kubernetes architecture looks like.
This container that you run is similar to a docker container.
Forget Kubernetes for a moment.
If you were running docker, how would you run a container on your machine?
You would do docker run container underscore image.
That would start a container on your machine.
Similarly, you can do the same thing over here by doing something like kubectl create image
## [04:00]
underscore name.
Now, one thing that is true for Kubernetes and for docker as well is this rule of thumb that
I've written at the end.
Don't bake your application secrets in your docker image.
Bake is a new word.
What does baking mean?
It means putting.
Whenever you are creating a docker image, if you have ever written a docker file.
Let me open a very quick simple node.js application.
Simple node app.
## [04:30]
I have a very simple node.js application.
It has a package.json, it has an index.js and it has a docker file.
Let me open it in Visual Studio code so it's even easier to look at.
We have an index.js file.
Ignore what this does.
Assume this is an express application.
We have a docker file.
Notice, I have not put any env variables here.
Here env database, the URL is this, some production URL of mine.
Even in my index.js, I have not done export database underscore URL equal to some hardcoded production URL.
## [05:00]
You should never do that.
Whenever you are creating your docker image, this should not have env variables, secrets, configuration variables.
Configuration variables like metrics, poll, interval.
How often should you be polling, let's say, metrics from someplace else.
Assume some secrets and some configuration variables.
You should not put here.
Okay, then where will I put it?
We will see.
Your image, if I run docker build dash t image underscore name dot.
## [05:30]
This image that is being built, this document that is being built, should not have any env variables, any environment variables.
Now, what are environment variables?
If you don't know, let me do a quick refresher.
Whenever you write Node.js applications, even Golang applications, even Rust applications.
The concept of environment variables comes into the picture.
What does it say?
Environment variables.
Here, wherever I am running, if I run node index.js.
One second, one second.
Sorry about that.
Do apologize.
Alrighty.
Back to work.
Environment variables state, whichever environment you are starting your application in.
## [06:00]
For example, I did node index.js.
Are we?
What is this environment?
Does it give me some variables?
For example, I can write something like this.
Database URL.
Database URL equal to my production URL.
Put actual production URL here.
Post guess colon slash slash admin colon password at the rate of some real prod dot db dot
unidextevs.com slash db dot unidextevs dot com slash db.
My environment is telling.
This is the database variable.
This is my environment variable.
Wherever I am starting this, this is one variable I am pushing to the application.
Here, you are running in my environment.
I am pushing to the application.
So, if you are running in my environment, you are running in my environment.
So, if you are running in my environment, you are running in my environment.
So, if you are running in my environment, you are running in my environment.
You are running in my environment.
If you are running in my environment, you are running in my environment.
## [06:30]
If you are running in my environment.
You are running in my environment.
You are running in my environment.
If you are running in my environment, you are running in my environment.
You are running in my environment.
I am telling you database URL is this.
If I run this code with the right thing over here, it starts to run index.js normally.
But if I log process dot env dot database underscore url.
You will notice postgres colon slash admin.
Whatever I had past.
You are running in my environment.
You are running in my environment.
So, if you are running in my environment, you are running in my environment.
You are running in my environment.
You are running in my environment.
You are running in my environment.
I am telling you database URL is this.
If I run this code with the right thing over here.
## [07:00]
It starts to run index.js normally.
But if I log process dot env dot database underscore url.
Whatever I had passed in gets logged over here.
So, what are environment variables?
Whoever is starting your application.
They can put in some environment variables upfront.
Whoever is starting.
This is the environment you are running in.
You can have multiple environment variables.
For example, redis underscore ul.
It is a good idea.
Whoever is starting this application.
Just let me know the environment where I am running in.
So, this is how you can inject environment variables to a node.js application.
Similar concept exists in Golan, Rust as well.
## [07:30]
Another way to set these environment variables is export.
Export database underscore whatever url.
Equal to postgres underscore one.
Let's see.
Now, in this session.
Database URL is set to postgres underscore one.
As an environment variable.
Now, if I run node index.js.
Postgres underscore one gets logged over here.
So, throughout.
If I run a Golan process now.
That Golan process will also get an environment variable.
Called database URL.
With this set as the value.
So, what are we learning over here?
Whenever you are starting any application.
If there is an image.
If there is an image.
A docker image that has been pushed.
That you are running.
## [08:00]
Either in your Kubernetes cluster.
Or you are running in your EC2 machine.
You should be injecting these environment variables.
You should be passing in these environment variables.
It should not be hard coded in your docker image.
I should not have done.
Okay, you know.
Const database.
URL equal to.
Some hard coded string.
No.
What should I have done?
I should have done.
Okay, database URL will come.
From somewhere.
And if it doesn't come.
If not database URL.
Then just panic.
Just say.
Yeah, please give me a database URL.
Only then will I run.
So.
This is the concept of environment variables.
What are we trying to learn from environment variables?
This rule of thumb.
## [08:30]
Okay, whatever secrets.
And configuration parameters.
Your index.js.
Even your index.ts.
Whatever application you are creating needs.
Whoever is starting it.
Needs to pass it.
For example.
Let's say.
Let's move to an example next.
Let's say.
I'm going to run.
A simple node.js application.
Ignore everything else.
Just focus on this much code.
A simple express application.
Let me open this in.
Visual Studio Code.
And quickly share what it does.
Let me create a fresh folder.
You don't have to do this locally.
Week 28.
I'm going to open this in Visual Studio Code.
## [09:00]
Initialize.
An empty.
Package.json.
NPM init-by.
Initialize and empty.
Ts config.json.
Create an index.ts file.
Where we will be writing all of our code.
What does the code say?
The code says.
After I install all the libraries.
There you go.
The code says.
Okay.
I'm going to initialize an expressa.
Anytime someone hits the slash endpoint.
I will show them all the environment variables that exist on this specific node.js process.
Now of course you shouldn't ever do that.
You should never let your end users see your production database URL.
We are just doing this to test things out.
See, this is how things work.
## [09:30]
If I do tsc dash b to compile the code.
It creates index.js for me.
If I do node index.js.
It starts to listen on localhost:3000.
Have I passed any of these environment variables yet?
No, I haven't.
I did not write database underscore URL equal to something.
And then node index.js.
I simply wrote node index.js.
Which means.
None of these have been injected.
By the end users.
Now of course you shouldn't ever do that.
You shouldn't ever do that.
You should never let your end users.
See your production database URL.
We are just doing this to test things out.
See, this is how things work.
If I do.
Tsc dash b to compile the code.
It creates index.js for me.
If I do node index.js.
It starts to listen on localhost:3000.
Have I passed any of these environment variables yet?
No, I haven't.
I did not write.
Database.
Underscore URL equal to something.
And then node index.js.
## [10:00]
I simply wrote node index.js.
Which means.
None of these have been injected.
By whoever is starting the application.
Environment variables aren't injected yet.
If I run this and go to localhost:3000.
It says, bro, empty array.
I don't have any environment variables.
What is the code again?
The code says.
const env variables equal to.
An object.
Where database URL is.
Process.env.database URL.
Now this is undefined.
And hence.
This becomes undefined.
This becomes undefined.
The whole object.
Has keys which are undefined.
When you send that over the wire.
Whenever you stringify that.
It doesn't create you know.
Database URL.
## [10:30]
Undefined over here.
Just ignores the keys that are undefined.
It ignores.
All of these keys.
Which is why.
The final thing.
That you see over here.
Is an empty object.
No environment variable was passed in.
Let me pass in.
A single environment variable.
Database.
Underscore URL equal to.
Postgres.
Underscore URL.
Now if I run this.
It says.
It was able to find.
The first injected environment variable.
If I started with.
Two environment variables.
Cache underscore size equal to.
Then it shows.
Two environment variables have been passed in.
So.
What are we trying to learn here.
Whoever is starting.
Needs to pass the environment variables.
But here this is the same true.
If I'm starting a Docker image.
That is running this.
## [11:00]
Yes.
If you containerize this whole application.
If I add a Docker file over here.
Finish this Docker file.
Deploy this to Docker Hub.
I've already done this thankfully.
There is an image that exists on Docker Hub.
Which has.
This code.
And some extra code.
Already deployed on Docker Hub.
How did I do it?
I created a Docker file.
Here from.
Node 20.
You know.
Wrote all the code.
Working directories this.
This.
This.
This.
This.
This code.
And some extra code.
Already deployed on Docker Hub.
How did I do it?
I created a Docker file.
Here from.
Node 20.
You know.
Okay.
## [11:30]
Working directories this.
Copy over this.
Run npm install.
Copy the rest of the code.
And then.
Whatever.
Node.
First.
Run.
TSC dash V.
And then.
Node index.
Something like this.
I wrote a complete Docker file.
I built this Docker file.
I pushed this over to Docker Hub.
This is the image on Docker Hub.
Even when I'm running this.
If I run this locally.
Let's see.
Docker run.
100x depth slash environment variable.
What is the port mapping I will be using?
Where is the container running finally?
The container is running on port.
3000 over here.
So what port mapping do I need to do?
3001 colon 3000.
Let's see.
## [12:00]
In my Mac machines.
3001 port.
Should it take me to the containers?
3000 port.
If I run just with this.
What would happen?
Again.
The application would start.
Again.
All of this code would begin to run.
But would there be any environment variable existing over there?
No.
Because I haven't passed one in yet.
So.
If I run it like this.
Dash E.
Database.
Underscore URL equal to 123.
And then run it.
And go to localhost:3000.
And one.
You will see.
Database URL.
Is injected.
As an environment variable.
So this is how.
You inject environment variables.
## [12:30]
Not just in simple Node.js applications.
Not only when I'm running.
Let me quickly.
Open another terminal.
Not just when I'm running node index.js.
I can inject an environment variable.
When I'm starting.
A javascript file raw.
I can inject an environment variable.
When I'm starting.
A docker image.
And similarly.
Whenever I'm starting.
Kubernetes pod as well.
I can pass in.
Environment variables like this.
It should be the responsibility.
Of whoever is starting the application.
To pass them.
Right environment variables.
It should not be.
Baked into the image.
It should not be.
Hard coded into the image.
The image should never be like.
Database URL is this.
Prod underscore URL.
You shouldn't have.
Production.
Database URLs in your source code.
## [13:00]
And these also.
You should have.
Production.
Database URLs in your source code.
And these also.
You should.
Allow someone to pass it in.
Now this cache size.
Isn't really a secret.
You don't have to hide it from the world.
You can have it in your source code.
But here also.
You know.
You should.
First take it from the environment variable.
If it doesn't exist.
Then you can hard code it.
To something else.
Same for payment gateway URL.
This URL isn't a secret.
You can be like.
You can tell me.
What payment gateway to use.
Or I will use.
You know.
Razorpay by default.
For example.
Similarly.
Max cart items.
How many items.
## [13:30]
Can a user add in a cart.
Either tell me.
Or something like 20.
So.
These are environment variables.
This is how you use them.
In a Node.js application.
And the rule of thumbs.
As.
Okay.
Always pass them in.
Whoever is starting it.
If there is a Docker image.
That has been pushed.
If it is being started.
In a Kubernetes cluster.
Passing the environment variable.
Running a Docker environment.
Passing as an environment variable.
How do you pass.
An environment variable.
In a Kubernetes cluster.
Is the next question.
Docker image though.
The key.
And passing in the.
Right environment variables.
In case of Kubernetes.
You can pass it.
Very simply also.
## [14:00]
Or.
You can use config maps.
And secrets to pass it.
Now.
Config maps.
Are used for things like.
Cash size.
Payment gateway URL.
Things that are not.
Secrets.
That you know.
Even if people are able to see.
That's fine.
Other thing that we are learning about.
As the name suggests.
Are for things like these.
Database URLs.
That you don't.
Want to expose.
To the world.
Not just the world.
Even your Kubernetes.
Admin team.
You want to hide it.
As much as possible.
So all your secrets.
Are put here.
All your non-secret.
Configuration parameters.
What is this?
## [14:30]
This is a configuration parameter.
It configures your application.
Okay.
What should be the maximum.
Cache that we should store.
What should be the maximum.
Cart items.
That a user should be allowed.
So these are configuration parameters.
That are non-secrets.
These should be stored in.
Config maps.
This is a Kubernetes pod.
That you are starting.
Config map.
Is very similar to a pod.
It is a.
API resource.
In Kubernetes.
It was introduced.
In the first version.
Of Kubernetes.
And it's as simple.
As writing.
This manifest file.
I am trying to create.
A config map.
The name for my config map.
Is this.
And these are the.
## [15:00]
Things that I am storing in there.
I am storing.
A bunch of.
Key value pairs.
Database URL.
Is this thing.
Cache size.
Is 1000.
So on and so forth.
If you look at it.
These are the environment variables.
Thank you.
## [15:30]
...version of Kubernetes, and it's as simple as writing this manifest file.
I'm trying to create a config map.
The name for my config map is this, and these are the things that I'm storing in there.
I'm storing a bunch of key value pairs.
## [16:00]
Database URL is this thing, cache size is 1000, so on and so forth.
If you look at it, these are the environment variables that I eventually need over in my
Node.js application.
Now you might say, these are small database URL.
Expected thing here is big.
Yes, we'll see how this lowercase database URL gets injected as a uppercase database URL.
Firstly, we need to create a config map in our Kubernetes cluster.
Now I already have a Kubernetes cluster running.
If you do as well, from yesterday, that's great.
If not, quickly start one.
You can start one in Walter or start one locally as well for secrets and config maps.
Locally should totally work.
## [16:30]
For me, I have this Kubernetes cluster running.
On Walter, I also have my local Kubernetes config pointed to it.
If I open Visual Studio Code and run kubectl get pods, you will see I have some pods running
in there.
If I run kubectl get nodes, you will see I have two nodes in my Walter server.
What do I have to introduce here?
A config map.
Do I already have a config map?
I have two config maps from before when I was testing this.
Let me delete them.
Delete.
## [17:00]
This one you should keep.
Don't delete this one.
But you know.
Ecom back in config is the same one that we'll be introducing very soon.
So I just got rid of it on my side.
You will probably not even see it on your machine.
So if you now do kubectl get config map, I have one standard one that you know, do not
delete.
And we'll be introducing more config maps over here.
How do you introduce it?
Let's create a manifest file.
Call it cm.yml.
Can you do it without a manifest file?
Can I run kubectl create config map?
Yes, you can do it directly using a CLI.
But again, a good idea is to always create manifest files from them and apply those manifest files.
How do you create a config map?
## [17:30]
API version is v1.
What I'm trying to create is a config map.
I'm not trying to create a pod.
I'm not trying to create a deployment.
What am I trying to create?
A config map.
This is the name for my config map.
I'm running it in the default namespace.
If I don't give any namespace, it starts in the default namespace.
And this is the data I want to store over here.
Five key value pairs.
Non-secret key value pairs.
None of this is extremely secret data.
You might say, okay, database URL is secret.
Look at the database URL.
It doesn't look very secret to me.
Okay, why is this not secret?
It should be some production URL.
## [18:00]
Thankfully, no.
When you are using Kubernetes, everything is in your cluster, right?
You have a small Kubernetes cluster or big one, which is running Postgres somewhere.
This Postgres is not exposed over the world.
You haven't created a service that exposes it.
So your container might be able to find this Postgres simply by doing something like this.
Que ecom-db might point to this specific Postgres cluster.
This might be a service that is only exposed internally.
That is why you don't need a production neon-db URL over here, for example.
Even this might work.
If you do need a production neon-db URL that's outside the cluster, then of course we wouldn't store it here.
## [18:30]
We wouldn't store it in plain text.
We will store it in a secret.
But let's assume, que this database URL is non-secret for now.
Or also, feel free to get rid of it if you feel like naming.
I don't want to store it.
Here it's a secret and not a config map.
If I apply this, kubectl apply dash f cm.yaml, it says config map has been created.
If I do kubectl get config map, it says one new config map has been created.
It has five entries.
If I try to describe it, it shows me the five words of command that I ran.
kubectl describe config map, the name of the config map.
This one right here, the name that I passed over here.
And it shows me, yeah, you have a database URL that is like this, max card item that I like this, so on and so forth.
## [19:00]
Now the question is, how do I inject these as environment variables?
variables in my Kubernetes cluster, in my Kubernetes pod that I'm starting.
What pod do I need to start?
What image does that pod need to run?
It needs to run this image, right?
100x dev slash env backend.
The one that I was running locally, now I want to run inside Kubernetes.
I was running it inside Docker before, now I want to run in my Kubernetes cluster.
So how can I do that?
I will have to create either a deployment or a pod, doesn't matter.
## [19:30]
You can choose either.
Let's create a deployment.
Let's see if we have one here, we do.
This deployment is sort of important, even though it looks very big, it's actually not.
That big.
It says, create a deployment, where was deployment introduced?
In the apps slash v1 version of Kubernetes.
This is the name of my deployment.
It should start, one pod finally, I can of course increase this to two, three, whatever.
Whatever it is starting, we'll have app set to ecom dash website.
This is how it knows, okay, it owns a specific pod, that is what selectors do, if you remember from deployments.
## [20:00]
And lastly, the template of what to start.
This one, as you can see, is really long.
It says the thing that you are starting, needs to start.
Start with these labels, app set to ecom backend, and this is the specification for it.
It needs to start one container, I repeat, the specification says, okay, you have just one container.
What is containers colon and then dash over here mean?
It means start one container.
This is complicated.
We will convert this to JSON very soon, but bear with me for a second.
It says start one container.
This is the name of the container.
## [20:30]
This is the image it should start.
This is the port at which, which should be exposed, where the application is running.
And finally, these are the environment variables.
The first environment variable is database URL with, you know, a capital D, it's in uppercase.
The environment variable that I'm passing is database URL.
And where can I get its value from?
From a config map key reference.
A reference to a config map.
This is the name of the config map, and this is the exact key that I want to pull from there.
That is what this first environment variable here represents.
Here, we had started a config map, right?
If I open this cm.yaml file, I had created a config map with this name and these keys.
## [21:00]
This says, here, database URL is going to be an environment variable.
An environment variable called database URL, which comes from config map key reference.
A reference to an external config map.
This is the name.
This name is exactly the same as the name that appears over here.
And then this is the key I want to pull from there.
And similarly, cache size, similarly, payment gateway URL, max cart items, and session timeout.
This is how you write your very long deployment file.
Are there cleaner ways?
## [21:30]
Yes, we will get to them when we reach secrets.
But do we, let's try to apply this.
Let's see if it works.
Let's see if it's able to inject environment variables.
Then we'll do a quick poll to understand where we are at.
If I apply this, kubectl apply-f deployment.yaml.
It says deployment has been created.
What does deployment do?
It eventually starts pods.
Let's see if pods are in.
It started an e-commerce backend deployment pod.
It's still not.
It's still creating the container.
Once it does, you know, this should be running.
What is the last thing I have to do to ensure it is working?
I need to expose this.
I have created a pod.
## [22:00]
I have created a pod, which is running my 100x devs slash ENV backend container.
But I haven't exposed this yet.
I need to either expose it as a node port or expose it as a load balancer.
If you remember, there are three types of services.
Load balancer, cluster IP, and then node port.
I need to expose this in one of them so I can actually hit my express server.
What is the next thing I will do?
I will create a service so I can expose this specific application that's running on port
3000 over here.
How can I create a service?
## [22:30]
Again, it doesn't matter.
Seems like we're using a node port service over here.
You can also create a load balancer service.
It doesn't matter.
Let's add a third file over here called service.yaml.
This one will expose the boards that we are creating over here.
What are we doing in deployment.yaml?
We are simply starting a single container.
A container that is running 100x devs slash ENV backend.
Now we are doing some complicating things and passing in a bunch of environment variables.
But if I hide these environment variables, if I make this slightly smaller, more readable,
what are we doing?
We are starting a single container called ECOM backend and we are creating one replica for
## [23:00]
it.
What do we have to do next?
Expose it.
I have created a simple service.
What does it say?
Okay, you are a node port service.
Your target port is 3000.
Your node port where you are running is 300007.
Where are you running?
You are running on the node, on port 300007.
Node port runs on all nodes if you remember.
When you create a node port service, you can hit any of your nodes.
Doesn't matter.
It will eventually reach this order right here, this container right here.
Let's try to apply this service.
It says service has been created.
## [23:30]
Let's try to go to, first let's see is our pod running now.
Crash loop back off.
Our pod is not running.
I don't know why.
Let's see.
KubeCuttle logs.
Exec.
Exec format error.
What image are we running?
Let's see.
It's a mild live debugging here.
100x devs slash ENV dash backend.
Container port 3000, cubeCuttle describe, pod, six-way pulled image.
## [24:00]
Started container, created container, successfully pulled image.
This is not working.
Let's see why.
CubeCuttle get pod.
Something is wrong here.
I started a pod.
It is not working right now.
I don't know why.
We will have to debug this together.
Get, you see.
## [24:30]
I'm just cleaning my Kubernetes cluster.
Delete.
CubeCuttle delete pod.
All right.
Let's delete this pod.
Our deployment will restart it.
CubeCuttle get pods.
Status.
Error.
CubeCuttle.
This.
Logs.
All right.
## [25:00]
DockerPoint.sh and exec format error.
Let's see if someone knows anything in chat.
I do got the capital in config map.
I don't think so.
Let's try to remove all the environment variables and see if that fixes it.
Let's get rid of all the environment variables and see does that fix it.
We have a simple application now.
Let's apply this.
CubeCuttle apply dash of deployment.yaml.
CubeCuttle get pods.
No.
Even the new one that has started is erroring out.
Something is up with this image of ours.
## [25:30]
Let's see.
Yeah.
When did I push to this image last?
Let's see.
Maybe I pushed something here that broke it.
Updated one day ago.
No, this wasn't one day ago.
If I run it using Docker, it does work.
I had it running over here in Docker.
But I don't think that should be a problem.
Docker PS.
Let me kill the Docker container that I have running.
Let's try it now.
Okay.
Now to have a very simple image.
Now let me replace this with NGINX and see does that work.
If I replace my image with NGINX and if that works, that means something is up with my image.
## [26:00]
That's why you debug.
You know, just clean up the file a bit.
When you're not getting good logs, you know, clean up the file a bit and try to see when does the problem stop.
Get pods.
It's going to go running.
So if I start NGINX, then throw it starts to run.
But if I start 100x devs slash env dash backend image.
Then it errors out.
Cubecat will describe pod.
## [26:30]
Let's see what is happening here.
Scheduler assigned pulling image, successfully pulled image.
Created container, started container, successfully pulled image.
Backing off, restarting the failed container.
He comes back in pod.
This thing.
Let's see if someone has anything.
Opening Q&A.
The image crashes immediately after it runs for the first time.
Might be because of environment variables.
We got rid of all the environment variables.
I built this image for arms.
Yeah, that's probably it.
No, I've tried running this before.
But I was running it locally.
Ooh, that might be it.
That might be it.
I built this image incorrectly.
As in for a different architecture.
## [27:00]
I built this image on my Mac.
But I'm now trying to run it on a Linux space for a different architecture machine.
What I can do is, in one of two things.
I can start a cluster locally.
Let's see if that fixes it.
That should fix it.
And then we can also try rebuilding the Docker image.
I already, Akash gave me the amount to do it.
So let's rebuild the Docker image as well.
We can try either one of them works.
You will see this from time to time.
If you build a Docker image on your Mac machine.
Some of you, if you're on an Ubuntu machine.
In fact, let me try this out.
Let me open an Ubuntu machine of mine.
Let me open an Ubuntu machine of mine.
And here, if I run the same image.
## [27:30]
Docker run 100x devs slash, what was it called?
env dash backend.
Sudo Docker run 100x devs slash env dash backend.
Let's see if it works here.
This is an Ubuntu machine.
Let's see a Docker image that I compiled on my Mac machine.
Does it work over here?
There's a good chance it doesn't.
I know that's the problem right there, if that's the case.
And you know, yeah, you have to do this from time to time.
If you compile it on a certain type of architecture,
it might not work on a Windows machine or a Linux space machine.
Let's see.
Let's see.
Download your image for this thing.
There we go.
What does it say?
The requested images platform, Linux slash arms 64 slash v8,
## [28:00]
does not match the detected host platform, Linux slash arms 64 dash v3.
How can we fix it?
This Docker image doesn't work on an Ubuntu machine as well.
It's not like our cluster is wrong.
It'll work on a Mac machine, but it will not work on, you know,
our Walter machines that are running in access.
How can you fix this?
Number one, you can either, I can show it to you locally,
it'll work on my Mac machine if I run it.
Or, we can build the image correctly.
You know, just Google this error.
What?
Yeah, this usually happens on Mac.
There we go.
This is the extra flag that you need to add when you're building the image.
Now, how do I build the image?
For that, I'll have to find the code.
## [28:30]
I don't know where the code for this exists.
I can just rebuild it, I guess.
So, this is the code that I had just written.
This is the Docker file for it.
Let me rebuild this Docker file.
Now, this image should not work on my Mac machine,
## [29:00]
but should work on a Linux machine.
Yeah, this is probably it.
Good in-class debugging session.
Why did this happen for me right now?
Why did it not happen before?
Because when I was testing in the slides,
I was running Kubernetes on my Mac.
Then this image was coming on a Kubernetes cluster on my Mac.
My Mac Docker was able to run it,
but my Walter Docker runtime was not able to run it.
So, that's why we're seeing an issue over here.
While this happens, let's do a quick poll.
Do we understand config maps?
If it did work, let's say, if you were able to see it.
Do we understand what we were trying to learn over here?
## [29:30]
Which was, given any application,
you can pass environment variables like this.
All right, we do understand it.
That is good.
Let's see if it works.
Hopefully should.
As soon as it builds and pushes.
While this is happening,
let's quickly look at secrets as well then.
If we understand this,
we should be able to understand secrets.
Let's go back to the slides.
Let's go to the next one called secrets.
Now, secrets are almost the same as config maps.
No difference.
How did we create a config map?
We wrote something like this.
## [30:00]
How can you create a secret?
The kind is going to be secret.
One extra thing that changes is you don't give the values as plain text.
I repeat.
You don't give values like this.
You encode them in base64.
I repeat.
Base64 encoding is popularly used when whatever text you are putting here.
Whatever text you are putting here can have binary data.
Can have some random gibberish strings that the YAML file might not be able to understand.
Whenever you have binary data, you know, zeros and ones or, you know, special characters that your YAML file might just panic out of,
## [30:30]
what you can do is convert it into whatever text you have, even if it has special characters,
convert it into base64.
Base64 for sure will not have any special characters.
It will only have ASCII characters.
A, B, C, D equal to, you know, the 1 to 2, 55 things that you see on your keyboard.
It will only have those characters.
Why is that good?
That is good because your YAML file won't panic when you're passing in this to a Kubernetes cluster eventually.
You're sending an API request.
This will just have simple characters from, you know, A to Z and the other things that exist in ASCII.
What is ASCII?
You know, the things that you see on your keyboard, the 255 keys that exist in ASCII.
That is the only extra thing you have to do.
## [31:00]
Everything else is exactly the same.
Does doing this mean, okay, this is a secret.
It is encrypted now.
And the answer is no.
This isn't done for any encryption.
Converting it to base64 doesn't give you anything extra when it comes to security.
It's just, you know, something you have to do.
Not for security purposes, but for, okay, if there are special characters, they can be transferred.
Why are they not, they're not special characters in config maps?
Because config maps usually have integers, simple strings.
But these guys, secrets, have, you know, TLS certificates sometimes, your HTTPS certificates.
Eventually, when we deploy this, our Kubernetes cluster, you know, attach an HTTPS certificate over there.
That certificate might have special characters.
And hence, here you have to first encode it to base64.
Everything else is exactly the same.
## [31:30]
Okay, you know, you can, rather than doing a config map key ref, you can do a secret key ref and get it from a secret that exists somewhere else.
Let's quickly do that before that, our docker image failed, run tsc-p failed, that is because, go to the Docker file, we can do run npx tsc-p, also have to do npmi.
And then build it again.
While this is happening, along with our config map.yaml, let me revert this.
Let me create a secret.yaml as well.
Let's create a secret file where we're going to, a manifest file where we're going to define the secret that we're going to use eventually.
## [32:00]
So, what is happening is, I should copy everything else first.
Debugging live here.
Let's see if this works now.
Secret.yaml.me.
Let's try to create a basic set of secrets.
Let's go to, let's copy this over.
This has the whole thing.
Let's get rid of the pod.
Secret.yaml.me.
Notice I'm doing something weird.
I'm not saying username is something.
## [32:30]
I'm not saying database underscore URL is something.
I'm saying .env is something over here.
That is surprising.
Firstly, let's see what is this thing on the right.
What does this base64 encoded data look like when we decode it?
I can go to this website.
You can do it locally as well.
There are a bunch of ways to decode base64.
If I go to base64 decode.org and try to decode it, you will see it looks like an env file that we have seen in the past.
If you go to any open source project, even if you go to CMS, you will see there's a top level .env file, which has a bunch of key value pairs.
You know, this thing is equal to this.
## [33:00]
Admin secret equal to this.
Seems like when we are creating our secrets, we are trying to create this file now.
We are not saying database underscore URL equals something.
You can do this as well.
Let's keep it simple.
Let's just do this.
Database URL equal to, you know, let's put a simple database URL here.
Let me get a production one from neon.tech, let's say.
I go to neon.tech, my database provider.
I copy over some real database URL.
Let's say.
This test database URL.
Let me copy it.
You know, paste it over here.
This is my real production database URL for a database that I'm not using.
## [33:30]
Yes.
If I encode this.
So base64 encode.org.
If I encode this, it gives me this, you know, very long base64 encoded string.
Feels like there's a lag, at least it feels like locally.
All right, there you go.
This is the database URL.
I have created a secret.
What did I create before?
I created a config map.
Let me remove the database URL from here.
I'm going to get the database URL from my secret because, well, it is supposed to be a secret.
It is a production database URL.
If I now.
Okay, so it seems like this image is built now.
Let me try to run this image locally.
## [34:00]
Docker run this thing.
And it gives me a warning.
Okay, the requested image platform does not match your host platform.
So it seems like we should be fine.
Let's try to push this to Docker Hub.
And then let's try to pull this on my Ubuntu machine.
If it works on my Ubuntu machine, it will hopefully work on my Walter cluster as well.
While this is pushing, I have created the secret.
I have created my config map.
Let me update my deployment.
To get everything from config maps.
But where will it get the database URL from?
## [34:30]
It will get it from my secrets.
Because a database URL is something I want to store in my secrets.
Everything else, I want to store in config maps.
All of this is non-secret data.
This over here is secret data.
What is the name of my secret?
The name of my secret is .file-secret.
What is the key over there?
It's database underscore URL.
So now, I have a slightly better deployment.
When I'm getting secrets from my secret store, I'm getting config parameters from my config map.
I was able to push this.
Now let me try to apply this deployment.
Which is getting 100x devs slash anv backend.
## [35:00]
Hopefully that has the right image over there now.
An image that can run in a Linux environment.
Let's see if it happens.
kubectl apply-f deployment.yaml.
This is probably called something else.
Secret map key ref.
What is it called?
Secret key ref.
That's not what it's called.
Secret key ref.
Let's apply it.
It says deployment.yaml.
Let's see the pods.
And seems like it is running.
We have a pod running over here.
Let's expose this via our service.
Oh no, this is 13 minutes ago.
That looks wrong.
## [35:30]
Oh, I have not yet applied the secret.
I created the secret file.
I forgot to apply it.
A secret does not exist currently.
So what can I do?
kubectl apply-f secret.yaml.
I totally forgot to apply the secret file.
And now, if I do kubectl get pods.
Let me reapply the deployment.
I will recap everything very soon.
Don't worry.
Here we have pods.
## [36:00]
Let me delete the pod that is crashing.
How many deployments do I have?
This is stuck in terminating now.
Describe.
Not found.
All right, there you go.
There you go.
## [36:30]
Started 35 seconds ago.
That took a long time.
And this thing has started.
Okay, too many things happened.
Yes.
Let me recap everything we did.
Number one.
Let me push this code as well so you can try it out locally.
But number one, we created this index.ts file
which uses environment variables.
Number two, we created a docker file for it
so that we can containerize this application.
Simple docker file that compiles the code
and runs node index.ts in node 20th version.
Standard, I think.
Straightforward, we've done docker files a few times.
Then I built this.
But while I was building it, I did something extra.
I gave dash dash platform, Linux slash AMD64
because this will eventually be running
## [37:00]
not in a Mac machine but a Linux machine,
a Ubuntu machine on Valter.
And hence, I have to change this platform.
Then I pushed this.
I pushed this to 100x devs slash ENV backend.
Now I have my docker image somewhere.
I can use it to run it locally using docker
or I can use it to run it in my Kubernetes cluster.
How can I run it in my Kubernetes cluster?
I have to create a deployment.
I have to create a deployment
which says here you are a deployment.
This is your name.
You are going to have one replica, one copy.
This is how you match the pods that you are creating.
This is your pods.
This is how you know that you own them.
And this is the template.
You have to start a container called e-commerce backend.
## [37:30]
This is the image it will be starting.
This is the port it will be exposing.
And then I put a bunch of ENV variables here.
The first one coming from a secrets store.
The rest of them coming from config maps.
Where have I created this secret and config maps?
I created secrets in this secret.yaml file.
I created config maps in this cm.yaml file.
I'll push this to GitHub very soon.
You can pull it and try to apply everything.
It should work on your Kubernetes cluster as well.
The last thing I have to do is expose this.
So you know everyone can see it.
What do I say?
Okay, the deployment e-com dash backend or the final pods
that have app set to e-com dash backend.
I'm going to expose them on port 3007 of my node, a node port.
## [38:00]
If I apply this, I have now exposed my application as well.
If I go to Valter and go to any one of my nodes, I repeat,
what is the type of the service?
Node port.
It is not a load balancer.
And hence for this, I will have to go to any of my nodes.
And if I go to port 3007 over there,
it tells me the database URL here.
This came from secrets and everything else.
Where did this come from?
These came from the config map.
Can we do a quick poll?
Do we understand config maps and secrets?
There's one extra thing we need to understand,
which is how you can mount them on volumes.
## [38:30]
But we have time here because of the match.
Before the match, do we understand config maps?
Cool, that's pretty good.
Alrighty, well, that sounds great.
Anything else?
Let me give a brief insight.
Sorry, I don't want to take your time too much here,
but let's see what's left.
Config maps versus secrets
and some extra things on secrets specifically, you know,
how can you mount them?
See this architecture, I'll be explaining in the offline video.
And then the offline videos this week will have, you know,
let's see, horizontal pod, auto-scaling,
node auto-scaling and a lab that you have to solve.
Also certificate management and resource management
that got skipped, even volume and personal.
## [39:00]
A lot of things to do.
So basically, we were only able to do all of this live.
I will try to cover a bunch of this offline
and then, you know, whatever you're not able to cover.
I will see you guys next week for that.
Let me open chat.
I'm also happy to open the match on the side
in case you guys want to,
I don't know where it comes.
But I'll just open chat.
You guys can tell me.
But class officially done, guys.
We'll probably stop recording very soon.
Happy to answer any questions or watch match.
I guess I don't know.
Oh, match late.
Does that mean can we extend the class?
But what if there are, let's say,
20 NV variables?
Great question.
How do I use them inside a normal Docker container
## [39:30]
in EC2 instance without writing large CLE file
and storing it in an NV file in EC2?
Great question.
So, that's a good question.
How do you inject a Docker file?
Docker inject 20
a lot of NV variables.
So you can use a,
we don't know that.
How to pass?
This is the only thing that came to my mind as well.
But there you go.
Dash env list dot env dash list.
This should let you specify an environment file
inside which you can describe everything.
But let's say they're at,
okay, I'll set that.
Autoscaling then.
Hopefully in the,
## [40:00]
autoscaling using Kubernetes,
you mean, right?
Hopefully in this upcoming offline videos
or next week live.
But, you know, we've delayed a bit.
So let's try our best not to be a little more.
And we'll try our best curriculum offline videos.
Please extend the class.
I'm happy to do a poll.
I extend the class.
You know, would be good actually.
Someone's side match is postponed.
So happy to.
Should we extend the class?
Yes or no, guys?
Should we do a little bit more?
Discuss a little bit about volumes
and conflict volumes?
Should we extend the class?
All right.
That is a yes.
So let's discuss a little bit about.
One more thing then.
Now that you have the energy
and the task has been delayed or something.
Let's discuss.
One way to use config maps is this.
You know, you describe them all.
## [40:30]
But Harkeerath,
what if I want a single
very long .env file
to be created for me
automatically?
I repeat.
What if I want
I want to specify something like this.
Database
underscore URL equal to something
and cache underscore time
equal to three
redis underscore URL equal to
something like this.
How can I take all of these secrets
and put it in a .env file
in my cluster?
I don't want to inject them like this.
One more thing about Node.js is
either you can do this
when you're starting an application
## [41:00]
node index.js
you can either pass them in like this
database
underscore URL
equal to something
node index.js
this is cool
or
you can create a
top level .env file
you might have seen this
from time to time
a .env file
where you can define your
database URL
cache size
whatever you want
this is why most repositories
that you see on the internet
have a top level .env.example file
now why do these guys
have .env.example
and not .env
because this is an
example environment file
you don't want to commit
.env to github
ever
why Kirath?
## [41:30]
because a lot of times
when you're testing locally
by mistake
this .env is
from where your Node.js application
will actually pick
environment variables
it will actually be like
a database URL
it will actually pick it from here
it does not pick it
pick it from .env.example
it was example right
so you know
when you're testing locally
you might by mistake
put your
prod underscore URL here
and forget
and commit it to github
to avoid this altogether
you usually
have .env in your
.gitignore file
this will never reach github
no matter what
you have a .env.example
whoever is starting the application
please copy this
and you know
put it in your .env
and then start the application
## [42:00]
so
common practice
across all projects
there is a top level .env file
where you put all of them
question is
how can I do this in kubernetes
how can I in kubernetes
then put
a .env file over here
let's see how to do that
first thing you have to do is
if you do want
your node.js application
to pick things from
the .env file
this thing right here
you have to introduce
you can introduce a new package
you can totally write
code yourself
I'm going to
fs.read file
I will read .env
and then get all the environment variables
from there
or I think in the new
node.js version
it just automatically
picks it up as well
but you know
the common way to do this
## [42:30]
was use this library called
.env
if you go to .env
npm
this is an npm module
that you know
as you can say
.env is a zero dependency module
that loads environment variables
from a .env file
into process.env
it loads environment variables
what does zero dependency mean
it means it doesn't depend
on any other module
why is this good
because you know
you put a lot of secrets here
so this should be very well auditable
whoever has written this library
they are not doing anything fishy
which is why
it makes a lot of sense
this is a zero dependency module
which means it doesn't depend
on any other packages
they have written it from scratch
what does it do
it passes this env file
## [43:00]
and puts all the environment variables in
process.env
how can you use it
first do an npm install.env
let's do that
and then you know
at the top of your file
you have to do this
at the top of your index.ts
you have to write
require.env.config
if you do this
then you know
all of these environment variables
will get picked up from where
they will get picked up from
the top level .env file
this thing right here
let's see if that works
let's do a ts3-v
node dist
node index.js
let's go to localeson 3000
as you can see
this environment variable
got picked from where
## [43:30]
got picked from the top level
.env file over here
so
we have now structured
our environment variables
a little better
we have said
rather than injecting them
so bad
just create a top level .env file
and I will
the node.js application
will pick
all of them from
the top level .env file
how does the node.js application
do that
using this package
called .env
now that we have done this
let's see
how can we
put a env file
a file
literally put a file
in a specific folder
on you know
a docker container
or in this case
in a kubernetes pod
## [44:00]
basically
or kubernetes container
inside a pod
first thing I have to do
is push this code
over to
docker hub
I need to make sure
I don't push .env
as I said
you don't bake
in your secrets
in your image
so I need to make sure
this doesn't get
committed over to
the docker image
so I can either delete this
or I can add this
to docker ignore
so I can create a
docker ignore file
where I will add .env
so that .env isn't
pushed to docker hub
why
the starting of the class
as I said
don't bake your secrets
over to a docker image
let me build it
again the command
that I will use
to build it
## [44:30]
sets platform
to linux
slash emd64
then I will push it
to docker hub
and then we will see
how can we replace
this .env file
with a .env file
from our secrets
let me push this
let me meanwhile
this happens
let me convert this
into base64
because I am going
to store all of
these in my secrets
and whenever you are
creating a secret
what do you do
you base64 encoded
## [45:00]
first
this is the base64
encoded form
of these five lines
over here
let me replace this
with something else
so we know
localhost
in kubernetes
so we finally know
whether or not
the right thing reached
so this is what
I will encode now
this is the base64
encoded version of it
let me go over
to mysecrets.yaml
and replace
database url
with .env
whatever I replace
database url with
.env
here does this mean
this will become
a file
no no nothing like that
I can also name it
env if needed
dot is not
## [45:30]
negative over here
doesn't matter
if you have .env or
env it's the same thing
I replace the text
to be a bunch of lines
base64 encoded
my docker image has reached
what do I want now
I want
my deployment
does not have
so many environment variables
no no no
I don't need so many
environment variables anymore
I want what's called
a volume mount
do we understand
volume mounts
from docker a little bit
if you remember
if you ever want
your host machine ka file
your host machine ki files
for example this file
to reach a docker container
we used to use
something called
bind mounts
whenever we were starting
## [46:00]
mongodb image locally
we used to use
general volumes
in docker
these are two things
we have done in docker
and volumes have a very
similar concept
in Kubernetes as well
that was the other thing
we were supposed to discuss
today but we won't be able to
but volumes
let you put files
somewhere in your
docker container
they let your docker container
this container
that we are finally creating
this one right here
you can tell it
please pick up
a volume from
a specific spot
where do we want it
to pick up a volume from
we want it to pick up
this .n file
somehow put it
in this docker container
## [46:30]
how do you do that
go to the slides
there is a section
in secrets
at the end
but even at the end
before only
what do we want to achieve
by the way
this is a good
visual representation
of this
we want
this is our
Kubernetes cluster
it starts a port
which starts a container
and inside this container
in some folder
I want the .env file
to be put
now this .env file
exists in my secrets
but I can mount it
as a file
to a folder
in my container
that is what we want
we want a .env file
to come
and somehow get put
somewhere in my container
how can you do it
by using volume mounts
## [47:00]
let's look at the final
what does it say
the container that I am starting
create a volume amount
on it
the name of the volume mount
is env-file
it is read only
and this is where
I want to mount it
now for us of course
this folder will be
something else
but other than this
mounted path
what do we want
this container
please create a volume
amount over there
create a volume mount
this folder
has this .env file
where does this volume
mount come from
it comes from
this volumes section
this section
and this section
are highly correlated
let's see how
## [47:30]
let me bring this to
visual studio code
we say
the deployment
that I am starting
it has a bunch of volumes
we just have one right now
but I can add multiple volumes
over here
what is this
ignore everything here
ignore the template
over here
ignore the pods
that we are creating
even before we create the pods
we tell the deployment
you will have access
to a free volumes
this is the first volume
you will have access to
I might add more here as well
this first volume's name
is .env file
and where does it come from
## [48:00]
it comes from a secret
whose name is .env-secret
where does
this volume come from
I am literally mounting
a secret
as a file
I am saying
this specific deployment
will have
one volume right now
where does the volume point
it points to the secret
can I put something else here
yes
you will eventually see
you can put you know
better
if you heard of NFS
network file storages
elastic block storages
a bunch of places
where you want to persist data
eventually is also put here
those are also volumes
but what is the volume
we are dealing with right now
a very simple volume
secret I want
mounted as a file over here
so number one
## [48:30]
I have to introduce that
as volumes
which any of these pods can use
I am just starting one container
but I can start multiple containers
over here
this is an array
this is the first container
that I am starting
I can add another container after
all of these
now have access to these volumes
whatever they want
they can pick
it is not necessary
that I have to use
this specific volume
it is available to me
I can create a mount for it
if I don't want
I will not create a mount
so what is this volume section
all the volumes
that your containers
can now access
now depends on your containers
here do I want
to mount
a specific
dot env file
or a specific folder
## [49:00]
on this container
slash etc
slash secret volume
over to this secret
if yes then it's fine
if not then it's not fine
you don't have to
add a volume mount
just because I added volumes
over here
doesn't mean
my container will have access to it
only if I tell
this env file
this env file
you want to mount this
and you know
this is where you want to mount this
only then will
this volume come over
can we do a quick poll here
do we sort of understand
what is this volume mount section
and what is this volumes section
this gives a bunch of
this gives access to a bunch of volumes
we don't understand this
alright
let's try this one more time
## [49:30]
you are
what are you doing
if this is your node
you are going to start a pod
this pod is going to have
one container of yours
what is this container
that we are starting
we are starting the
100x devs
slash env backend container
we want
this container
when you start right
this container
when it starts
we want it to have
a .env file over here
do we understand this much
we want a .env file
to automatically come over here
this exists in secrets
this exists outside
in the kubernetes secrets
## [50:00]
I want to somehow
mount one of my secrets
as a .env file over here
how can I do that
I can in my pod specification
or in this case
in my deployment specification
say
here I am creating a new volume
I am creating a new volume
this volume will have
everything that you see
in this secret
what did the secret have
it had .env
which pointed to this
which means
it had
a .env file
which will have
these contents
if I add another file here
called .test
## [50:30]
and you know
put some data here
then this volume
that I am creating
will have .test as well
I am not yet doing this
I am just saying
here
whenever I am creating a pod
whenever I am writing this deployment
these are the volumes
I want to access
I want to
access a volume called
env-file
which will have
all of these secrets
that I have written
in this secret.yaml file
now this only has
one secret called .env
so this will get created
as a file
in this volume
I repeat
this will get created
## [51:00]
as a file over here
if I add another secret
here called .test
if I add another file here
called .env.test
then I will also see a .env.test file
over here
when I in my deployment
write this volume section
I don't even need containers
nothing
I can just say
here whatever pods
I might start
whatever containers
I might start
here is a logical volume
I am creating
what do I mean by logical volume
it doesn't really exist somewhere
but
if any of the containers
do want to use it
I repeat
if this container
does want to mount
a folder in here
## [51:30]
a location in here
to get this file
as well as this file
it can
if you want a folder
in here
to get access
to this volume
then whenever you are
writing the specification
of that container
just add this
volume mount section
here
this slash
etc
slash secret volume
or in our case
what would this be
in our case
this would be
if I go to the docker file
what was our base directory
slash app
where do I want .env
to be put in
slash app
so I will say
when this container
starts right
when this container
starts
on the slash app
## [52:00]
folder
please mount
this specific volume
so that .env
and .env.test
both come to the
slash app folder
do you understand this now
let's do another poll
this volume mounts
section
says
the volume that's called
env file here
bring it to the
slash app folder
now let's see
does that actually happen
now I am a little
worried over here
when you create
these volume mounts
it might completely
overwrite our
slash app folder
which means
it might get rid of
all the contents
that we have here
so we might have to
change the application
logic a bit
we might have to
## [52:30]
create a you know
env folder
inside which we expect
to keep this .env file
let's see if that happens
my worry is
when you literally
mount to the same folder
where all your source
code also exists
it will just
override everything
let's see if that happens
let's run
even we have this
new manifest now
I also updated
the secrets
let me first
reapply the secrets
apply dash
secret.yaml
it says
secrets has been
configured
now we have a new
secret which has a
.env
field and this is
the data for it
and secondly
do I need config
maps anymore
no I can get rid of
this we are not
using this anymore
so kubectl
get cm
## [53:00]
kubectl delete cm
this I can delete
totally
secrets.yaml has been
updated and configured
lastly let's configure
our deployment.yaml
here now have
this specific container
should now have
on the slash app path
a .env file
let's see if that
actually happens
apply dash
I need to delete it
and reapply
get deployment
delete deployment
spec.volumes
## [53:30]
some inundation
issue here
why is it coming in
spec
it should be coming
in the template
let's copy this
some inundation
issues here
let's see
containers and
volume should be
at the same level
okay not bad
there we go
## [54:00]
much better
there we go
spec.template.spec
.template.spec
.volumes
is there a different
way to do it
using deployment
let's just create
a pod very quickly
let's not create
a deployment
even though I'm
sure if I open
chat someone will
tell me
can someone tell me
in chat what am
I missing
inundation
secret name
.file secret
I will replace
that
## [54:30]
let's see
secret.yaml
no .file secret
that looks right
secret name
inundation
let's try that
okay there we
go thank you
guys
kubectl get
deployment
it's starting
kubectl get
pods
container creating
error
yeah I think
the thing that I
was worried about
happened
okay slash app
got overridden
completely with
the secret
the real application
code also got
overridden
let's change this
to slash app
slash dot env
and try that
I don't know
if this will
work either
it'll probably
## [55:00]
create slash
app dot env
dot env
but let's
try
that fixes it
pods
container
creating
running
there we go
let's try to go
into this container
and look at the
folder structure
kubectl
exec
dash it
so what did I do
I got the pods
I know that my pod
is running finally
I had to change
this mount path
now I want to see
where does my
secret exist
this secret that I
had these key value
pairs
where in my folder
structure do they
exist
kubectl
exec
a new command
I'm introducing
here
similar to
docker exec
you can go
inside a docker
container
you can do
the same thing
here
kubectl exec
interactively
the pod id
## [55:30]
slash bin
slash dash
and now if you
look at
slash app
folder over here
it has
a dot env
folder
which has a
dot env
file
which has all
of our
files
so our file
did reach
it just reached
the wrong folder
how can we
make it reach the
right folder
I don't know
most probably what I
would do is
I would tell
dot env
to pick this
from
dot env
slash dot env
from here
that's what I
would do
maybe there's an
easier way to do
this as well
shoving this in the
right place
or you know
maybe
slash app
slash config
and replace
this with
slash app
slash
config slash
## [56:00]
env
let's try that
docker build
I hope you
understand what
the problem is
the problem is
I was trying to
mount it at
slash app
when you mount
something else
on slash app
you literally
bring that thing
in slash app
you are saying
dot env file
take over my
slash app folder
completely
so that would
get rid of
your actual
source code
that was there
our slash app
folder had
this index.js
file
package.json
it got rid of
all of that
it deleted all of that
you don't want that
and hence
you don't want
to mount
on the root
folder
or your actual
source code folder
you can create
a sub folder
where you can
mount
but if your
## [56:30]
dot env
exists in
slash app
slash config
you also have
to tell
this dot env
config
here you have
to pick
the dot env
file from
here
if I now
push this
Docker image
which will
take some
time I would
assume
while this is
happening
let's see
is this actually
right
if I create
a config
folder here
and if I
put the dot env
over there
and then
rebuild
tsc-b
node
list
slash
if I open
this I do
see the
environment
variables
picked from
the config
slash dot env
## [57:00]
folder
so I've
updated this
to pick
things from
config
slash dot env
in my
Docker
sorry in my
deployment dot
yaml also
this is where
I'm mounting
the dot env
file now
so now
if I
reapply
the
let me
delete the
deployment
let me
reapply
the deployment
cube
that will
get pods
it's running
## [57:30]
let me
go inside
the pod
exec
dash
id
slash
bin
slash
bash
let me
go to
the config
folder
let me
do a
cat
dot env
and I
see my
environment
variables
as a
file
over here
where does
this
all of
this
data
exist
this
exists
in a
secret
in a
Kubernetes
secret
I created
a secret
if I put
something
random
here
dot env
too
and you
know put
some
simple
base
maybe put
the same
data over
here
and then
maybe
dot env
database
here
and put
the same
data
here
let me
put a
bunch
of
these
things
let me
## [58:00]
recreate
the
secret
apply
secret
let me
delete
the
deployment
let me
reapply
the
deployment
you will
see
all four
of these
files
will be
created
now
in my
deploy
not
yaml
I said
here
this
secret
dot file
dash
sorry
dot file
dash
secret
this thing
right here
all the
keys
that are
there
convert
them
into
files
in
the
slash
app
slash
config
folder
so
not
just
dot env
if I
add 10
things
here
all
10
of
these
will
appear
as
files
in
the
final
place
if
## [58:30]
and
go
to
config
you
will
see
cache
underscore
size
this
thing
also
exists
over
here
now
database
underscore
url
you shouldn't
have
file names
called
database
url
dot env
also
it
doesn't
show up
over here
because
it's a
hidden
file
it
starts
with
a
dot
but
if
I
do
a
cat
dot
env
you
will
see
this
file
also
exists
now
the
contents
I've
just
repeated
the
contents
but if
you
replace
it
with
## [59:00]
by
valter
node
url
300
7
I say
you know
this post
srl
where are
all of
these
coming
from
now
all
of
these
are
coming
from
a
file
I have
a
much
cleaner
deployment
.yaml
if you
remember
the
existing
deployment
.yaml
it had
so many
environment
variables
but now
I simply
say
here
all of
these
containers
you can
use
one
of
these
volumes
or
many
of
these
volumes
I
just
have
to
find
one
volume
here
I say
the
first
container
e-commerce
backend
you are
going to
use
this
specific
env-py
volume
this
thing
right
here
you're
going to
## [59:30]
mount
it
at
slash
app
slash
config
in
slash
app
slash
config
if there is
a .nfile
your index.ps
will pick it
from there
bootstrap
do we
understand
this
we will
call it
here
good thing
we were
able to
cover this
as well
anything else
that's
left
it for
config maps
and secrets
you can do
the same
thing for
config map
in your
config maps
if you
go to
I'll take
questions
whenever you're
creating
config maps
you can
also have
.nf
a very
## [60:00]
long file
over here
and this
is how you
can write
multi-file
keys
you can write
just strings
or you can
write multi-file
keys
and when you
write multi-file
keys
or multi-line
keys
you can also
mount this
if you know
something is
not a secret
simple stuff
you can also
have this file
written over here
and rather than
mounting a secret
in deployment
you can also
mount a config
map
something along
the same lines
you can create
you can mount
a bunch of
files from
not just a
secret but also
from a config
map over to
your final
container
that's it for
today guys
we were able
to cover
volumes and
## [60:30]
config maps
and secrets
completely
we also
introduced
volumes a
bit
tomorrow
we'll deep
dive into
volumes
this is one
way to
create volumes
which is
also decent
very popularly
used
but you know
in the real
world you need
proper big
volumes
not like
some secret
mounted
somewhere
so how can
you create
those volumes
how are they
different from
the various
types of
volumes
that exist
in kubernetes
fml volumes
and
is something
we most
probably cover
offline video
I'll call it
here
the match
has started
I'm happy
to open it
here and
any questions
later to the
class
let's look at
them first
let's see
open chat
for windows
## [61:00]
for windows
people
ak just
created a
image that
you can
try on
your machine
in case
it wasn't
working for
you
quick recap
of secrets
secret maps
what do you
mean
config maps
or secrets
one of the
two
what's the
secret map
how can we
set up
project
to automatically
update the
docker image
on docker hub
## [61:30]
whenever there
are changes
automatically
update a
docker image
on docker
and trigger
restart
game
discussion
how do you
do it
remember we
did this a
little bit
when we
were doing
the cicd
class
it's a great
question
so what
you do
in this
case
this is
github
this is
your
commit
that came
to the
master
branch
you first
push your
thing to
docker hub
a new
image is
pushed to
docker hub
but it
is tagged
usually
with a
commit
id
you write
something like
this
docker
push
100x
dev
## [62:00]
slash
whatever
env
backend
colon
some hash
1, 2, 4
and usually
this hash
these 5, 6
characters
is the hash
of the
commit
I repeat
if I go
to CMS
every commit
that you
see here
has a
hash
it has
as you
can see
an
8, 8, 7, 3, 8, 9, 0
this is a small
7 letter hash
of this specific
commit
every commit
has one
so when you're
pushing to
docker hub
how was I
pushing right
now
I was pushing
docker push
env backend
when you push
it like this
it is the
same as
pushing it
like this
I want to
update
the latest
tag over
there
but if I
do this
docker push
## [62:30]
env backend
colon
let's say
you know
8, 7, 3, 8, 9
then what I'm
pushing now
I'm sure there's
a better way
to do this
rather than
rebuilding the image
but I should go
with this
when I'm
building the image
also
I've tagged
it as
8, 8, 7, 8, 9
whatever
and when I'm
pushing it
I'm tagging it
as
not latest
I'm not doing
docker push
100x dev
slash env backend
I'm doing
docker push
this thing
colon this thing
what is this thing
it is a tag
of my image
after this push
has succeeded
I just need
to update
my deployment
dot yaml
the image
that you're
## [63:00]
pulling now
is going to
be
harkir
slash
sorry
whatever
dot env backend
colon
8, 8, 7
3, 8
9
and then I just
have to reapply
the deployment
let me show
you really
quickly
docker
sorry
cube
battle
apply
I changed
something
I shouldn't
have
unknown
field
volume
it shouldn't
be
config map
this should
be the right
thing
what was
the image
name
I just
replaced
the image
tag
over here
this is
the new
tag
reapply
now it
will pull
the new
image
which has
your
changes
so
you don't
## [63:30]
ever have
justice
you don't
always pull
the latest
image
always in
production
when you
have a
website
you will
in your
deployment
yaml
file
you have
a tag
this is
the current
version
vlan
and as
you push
your code
to github
you push
it to
docker
hub
you make
sure
you push
with a
tag
and once
this is
done
the next
thing
you do
is
you update
your
yaml
file
update
deployment
and then
you
reapply
this
you do
a
you
cut
it
whatever
that will
just
automatically
pull
create a new
pod
pull a new
image
downscale
the whole
pod
everything
that happens
when you
change
a
deployment
that's
a great
question
there's another
thing called
argo cd
that makes
your life
even easier
if you want
## [64:00]
to do this
you can create
a separate
repository
you can create
a separate
repository
let's say
you know
cms-ops
or cms-ks
where you can put
all of your
manifests
you can put
all of your
these deployment
files
and all you have
to update
this other
repository
you just
have to update
the image
tag over there
to be
100x
slash
env dash
backend
colon
the new
hash that you
created
you just
have to update
the image
there
kubectl apply
happens
automatically
## [64:30]
that's what
argo cd
lets you do
that way
all you have
to do
is just
you have
number one
you have
a very
nice
history
of all
of your
images
that were
created
over the
past
your
yaml files
are well
committed
and you
have the
log of
all of
the
commits
that have
happened
and
secondly
you
don't
have
to
manually
call
kubectl
apply
someone else
does it
you know
that's a brief
of how
this happens
when you
make a production
sir how can
we set up
a product
how to find
companies
contribute to
look around
google
there are
a lot of
open source
companies
let me give
you one
there's an
open source
loom alternative
recently there's
someone who
open source
replete
as well
there aren't
## [65:00]
too many
but you know
very easy
to find
if you
look around
a little
bit
i don't think
you find
them on google
but you
know
what creates
the load
balancer
is it
the
nginx
ingress
controller
if we
add another
ingress
controller
or like
traffic
would it
create another
load balancer
yes that is
true
what did
it say
when we
were doing
this
it said
ingress
managed
load
balancer
so when
you
do
bring in
the
nginx
ingress
controller
## [65:30]
if you
remember
i showed
you this
yesterday
the thing
that actually
comes
when you
you know
install
the
nginx
controller
is
this very
big file
like this
ingress
controller
when you
install it
using
helm
all of
these
get
applied
somewhere
here
you'll
find
there
is
a
load
balancer
that is
created
so who
is
creating
this
load
balancer
this load
balance
is being
created
by the
ingress
controller
when you
bring
the
ingress
controller
these
are
all
the
things
that it
applies
bunch
of
deployments
it creates
one
such
thing
it creates
is a
it creates
a service
## [66:00]
of type
load
balancer
which
is what
starts
this load
balancer
right here
that's why
it's called
ingress
load
balancer
if you
start
traffic
you will
see
through
ingress
load
balancers
you don't
use
two
you just
use one
you decide
which one
is better
if you feel
like
nginx is not
up to mark
for you
you move
over to
traffic
or you know
if you
have
two
that's
fine
as well
you just
have
one
if you
do
apply
traffic
again
yes
you
what
happens
if
the
ingress
pod
is
deleted
for
some
reason
what
could
be
those
reasons
what
happens
if
it
did
what
happens
if
this
pod
dies
number
one
there
is
no
pod
that
is
in
this
specification
what
## [66:30]
is
there
there
is
a
deployment
there is
not a
pod
that
is
stuck
in
a
deployment
it
goes
down
it
comes
back
up
just
like
any
other
deployment
for
that
duration
of course
users
are
this
ingress
is
not
a
pod
but
a
deployment
that
is
created
so
if
this
does
go
down
the
deployment
will
restart
the
pod
and
you're
good
to go
but
for
that
time
of course
there's
no pod
you also
have
a lot
of
incoming
traffic
you
might
have
multiple
ingresses
handling
## [67:00]
the
incoming
traffic
same
thing
happens
if
this
pod
goes
down
this
is
nothing
but
a
pod
this
is
nothing
but
a pod
where
set up
on
Kubernetes
we
will
that
might
be
an uphill
battle
happy to
try it
will not
commit
we will
have
Prometheus
with Kubernetes
understand
how does
Prometheus
do
Helm
I'm not
too
## [67:30]
sure
of
but
we can
talk
in the
end
I will
have
a list
based on
votes
we will
pick up
projects
in the
upcoming
video
we are
going to
discuss
S3
load balancers
ASGs
the ones
that we
haven't
I will
cover
them
alright
can we
open
Q&A one
more time
and then
we just
watch the
match
it
became a
two-hour
class
eventually
alright
for J
result
captchas
delivered
for need
they have
## [68:00]
commented
the captchas
only followers
being sent
so you
token
and form
data
Javed
I thought
for J
also
they weren't
using
I basically
used the
same
capture
twice
they
might
be
sending
most
they
not
using
it
either
way
this
looks
great
let's
meet
after
the
call
and
have
to go
after
call
but
you have
my number
let's
do this
because
yeah
okay
let's try
to scrape
you'll need
a bunch of
application numbers
basically
to you know
brute force
on
but
there's
probably
a limit
on how
many
you have
to
## [68:30]
you have
to check
for people
who were
born
from 2004
to 2006
or something
like that
right
so it should
be fine
let's run
this before
they add
do we
have
secrets
and config
maps
specific
for
Kubernetes
or
it can
be
a
simple
Node.js
application
deployed
on AWS
Docker
there is
no concept
of secrets
and config
maps
for simple
Node.js
applications
there's
a .env
or environment
variable concept
that exists
for simple
Node.js
applications
secrets
and config
maps
are
Kubernetes
specific
concept
for
React
and
XJS
also
there's
a concept
of
environment
variables
now
React
is
heavily
client
side
you
don't
put
any
environment
variables
on
client
side
## [69:00]
you
don't
want
to
put
a
database
URL
there
right
so
it's
a little
weird
how to
do
environment
variables
you can
still
do
it
but
you
know
those
are
usually
not
secrets
your
frontend
doesn't
have any
secrets
this is
my
website
I don't
have
my
database
URL
somewhere
here
it's
in
the
backend
somewhere
so
they're
not
used
very
often
they're
like
config
variables
what
is
my
backend
URL
what
would
my
environment
look
like
for a
react
project
something
like
this
back
end
underscore
not
database
URL
equal
to
API
dot
100x
devs
dot
com
for a
next
application
of course
on the
database
URL
whatever
because
next
runs
both
on
frontend
and
backends
but
yeah
that's
a brief
dot
enbs
is a
language
independent
concept
environment
## [69:30]
variables
exist in
golang
react
no
trust
language
how does
kubernetes
use
docker
to create
containers
or they
have
implemented
their
own
logic
question
it's
a
smart
by
kubernetes
kubernetes
is highly
dependent
on
container
runtimes
the
thing
finally
comes
on
the
docker
runtime
as well
it does
not
have
its
own
implementation
of
running
containers
kubernetes
is an
orchestrator
if you
orchestrate
your
docker
containers
it will
orchestrate
your
container
the
containers
you can
use
various
container
runtimes
but it's
not running
it
themselves
it is
using
those
runtimes
and
running
it
if
on
my
machine
I
have
kubernetes
but
not
docker
it
will
not
work
it
will
not
be able
to
start
the
docker
images
because
there is
no
docker
runtime
## [70:00]
to
run
it
when
we
use
kubernetes
is it
necessary
to put
our
code
on
docker
hub
no
there
are
other
container
registries
for
example
amazon
has
its
own
container
registry
if
you
go to
valter
you
will
see
a
section
here
called
container
registry
this
is
your
private
registry
whatever
you
push
every
cloud
provider
has
their
own
and
docker
is
the
most
popular
one
if
your
question
is
can
create
private
repositories
the answer
is yes
you
don't
necessarily
have to
have
all
your
repositories
be
public
but
if
it's
private
doesn't
matter
are
there
other
registries
every
cloud
provider
has
their
own
registries
you
can
deploy
it
over
here
you
can
do
something
like
docker
push
## [70:30]
walter
dot com
slash
my
container
slash
env
back
so
yeah
there are
lot
of
registries
also
as
docker
isn't
the only
container
runtime
if
you
use
a
different
container
runtime
you
will
use
their
registries
how can
you pull
the
secrets
from
any
secret
manager
when
created
secret
yaml
for
kubernetes
how can
you
create
how do
you
sync
your
secrets
to
secrets
manager
you
have
never
tried
it
you
can
do
that
you
put
in
your
cloud
vaults
however
however
we
pass
the
secrets
## [71:00]
to
pods
if
we
can
connect
to
the
pods
and
do
echo
you
can
yes
you
have
to
have
rules
to
make
sure
your
developers
cannot
get
into
the
pods
but
that
is
true
everywhere
if
you
doesn't matter
if you're not
using
kubernetes
and you have
secrets
in a
vault
let's
say
but
your
developer
has
access
to
your
AWS
machine
what
will
you
do
they
do
there
and
do
a
on
the
source
code
files
you
have
to
make
sure
you
have
to
make
sure
I
have
full
access
on
right
now
I
can
do
get
pods
I
can
go
inside
a
pod
you
have
to
make
sure
you
have
better
access
control
so
every
developer
can't
just
go
to
every
pod
they
can
## [71:30]
pull
your
secrets
can
you
upload
another
image
for
Mac
sure
so
let
not
do
colon
Mac
use
the
Mac
tag
over
here
you
should
be
fine
push
this
what
else
I
do
vim
into
the
anv
file
in
the
pod
and
update
it
shows
the
following
error
v
not
found
try
nano
## [72:00]
try
nano
you can
make
your
container
have
vim
if
you
want
but
the
sketch
image
does
not
have
vim
so
that's
not
a
kubernetes
thing
even
if
you
did
a
docker
exec
you
will
not
be
able
to
see
vim
over
there
but
I
think
nano
works
let me
try
quickly
for
you
kubectl
get
pods
kubectl
exec
dash
ip
dash
bin
dash
bash
and
then
let's
do
a
v
v
does
not
exist
let's
do
a
nano
nano
does
not
exist
either
v
oh
then
you
have
to
change
the
docker
image
to
v1
2
or
a
different
image
does
have
access
to
him
let's
see
you can
do
something
like
this
## [72:30]
echo
hi
there
and
then
pipe
it
to
.env
maybe
try
doing
that
run
this
and
change
the
contents
it
won't
do
anything
depends
on
.env
probably
won't
do
anything
I don't
think
if you
change
.env
unless
you
restart
the
process
I don't
think
it'll
pick up
the
.env
We will
have lectures
on Kafka
offline or live
of course
I can't
skip
the syllabus
why are
we using
Kubernetes
necessary
to put
our code
on Docker
hub
how to
hide
secrets
yes
## [73:00]
so you
can't
hide
secrets
in
Kubernetes
they are
decodable
they're
also not
in
Kubernetes
vaults
how does
that
happen
something
someone
asked
but
when you
store
it
in
a
vault
you
cannot
have
access
to
it
other
than
that
unfortunately
that
link
has
unquited
base
64
you can
always
decod them
how can
we
answer
that
quick
question
I built
and posted
the image
to this
thing
from
my
Mac
does
Windows
Linux
user
pull
and
run
does
anyone
can
someone
try
feel
free
for
jresult
okay
last
set
of
questions
guys
and
we
call
it
has
the
match
started
## [73:30]
I don't
have
any
subscription
whatsoever
so
yeah
1.6
CR
that is
a lot
oh you
meant
secrets
and
is
dot
file
secret
in
volume
section
a
predefined
value
no
no
no
good
question
this
comes
from
where
that's
the
name
of
my
secret
right
if I
name
this
to be
ASB
then
I
need
to
write
ASB
over
here
it
is
my
secret
## [74:00]
is
called
dot
n
dash
secret
which
is
why
I
have
to
put
dot
n
dash
secret
over
here
so
I
have
masters
to
layoff
ho
gaya
either
ways
you
would have
left
can
you
please
tell me
the
J
thing
once
oh
just
scrape
J
results
you
should
do
it
back
in
college
you
know
get
all
the
results
for
all
the
people
just
for
fun
nothing
yeah
just
to
see
go
## [74:30]
back
here
go
to
the
slides
if
you
go
to
secrets
you
will
see
it
says
secrets
are
by
default
stored
unencrypted
in the
API
servers
underlying
data
store
etc
anyone
with
API
access
can
retrieve
or
modify
a
secret
and
so
can
access
to
etc
additionally
anyone
who is
authorized
to create
a pod
in a namespace
can use
access
to it
and read
any
secret
in the namespace
this includes
direct access
such as
the ability
to create
a pod
if you can
get into
this
you can
read it
in order
to safely
use
secrets
at least
one
of
these
should
be
done
enable
encryption
as
test
this
is
the
easy
way
to
do
it
and
then
consider
## [75:00]
using
external
secret
providers
which
you
know
are
things
like
these
AWS
has
a
provider
you
need
to
do
something
extra
to make
sure
a secret
is
actually
a
secret
and
other
developers
in
your
team
cannot
access
them
ok
what
is
this
everyone
using
these
days
create
a
config
manager
ok
that
is
also
great
US
visa
website
that
also
yeah
a lot
of
people
do
it
so
I'm
sure
there's
you
know
a
very
easy
way
to
figure
out
if
there's
a
US
visa
slot
that
came
out
alright
guys
let's
call it
I don't
have
hot
start
subscription
what
## [75:30]
score
is
it
I don't
want to
pay
right
now
as
in
2.1
people
that's
a lot
of
scale
Akash
do
you
have
access
cool
guys
any other
questions
feel free
to ask
I'll
probably
call it
soon
go out
but
no access
to screen
share
let's
see
I'll
try
now
delayed
match
16
CR
1.6
## [76:00]
CR
yeah
no
subscription
boss
alrighty
well
hard luck
well I'm not
sharing screen
I can quickly buy
I have to log in
my phone is dead
hard luck guys
we will
if we are mobile
I don't have mobile
I don't have mobile
I hope you guys see
my phone is not
charged
well I guess
we are on our own
here guys
thank you for joining
this was
fun
even if we didn't
cover volumes
but here
I can cover it offline
any other questions
before we call it
3 more minutes
can you show a diagram
of how
Terraform
Kubernetes
GitHub
cloud provider
interact in the
best practice
format
that's why I love you
## [76:30]
okay
quickly let me show it
so
this is your
GitHub repository
inside your
GitHub repository
you have a folder
called ops
which means
operations
I don't know
this has a
Terraform folder
this has a
Kubernetes folder
a lot of times
this has a
helm folder
as well
but let's not
go there
you have a
TF folder
which means
a bunch of
your Terraform
files
and a Kubernetes
folder
what will your
Terraform folder
have
it'll have a
bunch of
you know
s3.yaml
how do you
I want to
start a s3
in this
AWS account
compute.yaml
## [77:00]
or you know
whatever
ec2
I don't know
it's yaml
I have no idea
totally forgot
this did
a while back
it has all
it has all
of your
files
to create
a bunch
of things
in your
cloud
if this is
your AWS
there are a
bunch of
files that
you write
here
and then
you run
you know
TF apply
which will
actually start
let's say
five ec2
machines here
and create
an s3 bucket
for you
so on and
so forth
then you
have a
Kubernetes
folder
which has
a folder
called
deployments
has a
folder
called
services
yada
yada
where also
you know
you have
a bunch
of
yaml
files
for example
you know
service1.yaml
or whatever
backend.yaml
and then
maybe frontend.yaml
so on and so forth
## [77:30]
and this is how
your folder
structure looks like
now for the
very first time
only once
do you have
to run
this Terraform
apply
or if you
change
if you go
from one
AWS
provider
to another
AWS
provider
or if
you increase
the number
of instances
that you
have
then you
reapply
Terraform
or if you
move from
one AWS
account
to another
but these
deployments
and services
that you
have
these
change
very often
and every
time they
change
you reapply
them
you know
most of
beyond every
commit
you reapply
the deployment
for
frontend
backend
whatever
has
changed
this is
one way
to do it
the Argo
CD approach
where you
have
another
repository
Argo
## [78:00]
deploy
where you
have all
your manifest
files
if you
take that
approach
then you
have
a separate
repository
where you
have
all of
your
Kubernetes
deployment
services
whatever
and this
repository
is connected
to Argo
which lets
you redeploy
your application
with respective
Kubernetes clusters
if you have
more than one
Kubernetes cluster
let's say
and anytime
your real
source code
change
now there
was an
ops folder
there's a
Kubernetes
folder
here
and there's
also your
real source
code
your actual
Node.js
application
your actual
Next.js
application
so on and
so forth
now anytime
one of these
changes
if you're
using this
first approach
then you
update the
files
if you're
using
the second
approach
then you
## [78:30]
so I'll
give a brief
of you
know
if you
do want
a referral
just contribute
just get close
that's how
most people
have gotten
it
unfortunately
I don't
have a
referral agency
but I do
get decent
bunch of them
but it's
just very
hard
portfolio
isn't
enough
you know
some code
would be
nice
it's a
very quick
it's very
ad hoc
so you
know
might just
be nicer
if you
are able
to contribute
even if
it doesn't
get much
that's
## [79:00]
what
one
guy
did
and
you
know
these
are
my
contributions
that's
good
for
you
## [79:30]
you
## [80:00]
decrease
the number
of instances
that you
have
decrease
the number
of instances
that we
deploy the
application
here
in the
Kubernetes
cluster
then you
update the
files
over here
if you
are using
the second
approach
then you
update the
files
separate
repository
specifically
the tag
image
underscore
new
underscore
image
colon
the
new
underscore
tag
and
that
automatically
deploys
that's
a brief
of
the
architecture
that you
asked
out
all right
so I'll
give a brief
of you
if you
do
want
to contribute
just get
close
that's
## [80:30]
but it's
just very
hard
portfolio
isn't
enough
you know
some code
will be
nice
it's a
very quick
it's very
ad hoc
so you
know
it might
just be
nicer
if you
are able
to
contribute
even if it
doesn't get
much
that's
what
one guy did
and you know
I was super
impressed
he just created
notion doc
yeah these are
my contributions
they were all in a single place
all look decent
good to go
doesn't have to be
in any repository
but you can just
show some code
basically
then you know
portfolio website
that'll be cool
all right
let's call it here guys
it's 9pm
thank you for joining
I will see you guys next week
and in some offline videos
have a good match
all the best India
hopefully we win
goodnight guys
