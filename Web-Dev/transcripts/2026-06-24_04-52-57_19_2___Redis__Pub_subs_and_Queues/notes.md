# 19.2 | Redis, Pub subs and Queues

## [00:00]
Today's class, if you've not gone through yesterday's class, it'll be slightly difficult.
I wouldn't say it'll be too difficult because, you know, we'll be reintroducing everything.
But this was yesterday's class on advanced backend communication and WebSockets.
Today's class is on, we need better search over here.
Today's class is on Redis, PubSubs and Messaging Queues.
So let me share the link to the slides.
But yeah, if you did not go through yesterday's class,
today's class might feel overwhelming at some points,
but I'll try to take everything from the basics.
## [00:30]
Just to give a brief about yesterday's class,
yesterday we understood how do you do advanced backend communication.
More specifically, how does one backend system talk to another backend system.
This is something we did yesterday.
I sort of introduced PubSubs as well as Messaging Queues yesterday.
Today we're diving deeper into PubSubs and Messaging Queues.
What did we discuss yesterday?
HTTP, we already know.
WebSockets we discussed yesterday.
Even though WebSockets aren't really used for backend to backend communication,
they are usually used for frontend to backend communication.
PubSubs and Messaging Queues are almost always,
## [01:00]
maybe not even almost always,
always used for backend communications.
For two different backends to talk to each other,
you will never have a browser over here publishing directly to a PubSub.
You will never have a browser.
Most probably unless I'm missing some very weird use case.
Publishing directly to a Messaging Queue.
It is for communication between one backend and another backend.
Akira, can you give me an example?
We gave two examples yesterday, a Paytm example and a LeadCode example.
Today, we will dive deeper into the LeadCode example.
What are we learning today?
We are learning Queues, PubSubs and Redis.
If you want to code along, you will need Docker on your machine because we'll be using Docker to start Redis.
## [01:30]
So, if you don't have Docker, you might not be able to code along.
You can still figure it out by getting a Redis instance online on Avian or some other provider,
but I would just say use Docker because even if you use Avian,
you will still not have a few things locally that you might need.
So, please make sure you have Docker installed.
And what are we learning?
Queues, PubSubs and Redis.
More specifically, we are learning how would you build a system like LeadCode.
How would backend communication happen in a system like LeadCode?
Where does a queue come into the picture?
Where does a publisher subscriber come into a picture?
## [02:00]
Akira, then why are we learning about Redis?
Because Redis gives you a bunch of things.
Two of those things being PubSubs and Queues.
Akira, can I do PubSubs without Redis?
Yes, you can.
There are many projects or libraries or implementations that let you do PubSubs.
What was the name of that?
I'm forgetting.
Queues also, there are many implementations.
RabbitMQ is a good example of Queues.
What is a good example of PubSub?
Is SNS a good example of PubSub?
Probably.
Simple notification system.
Someone can notify.
Other people can listen on to notifications.
Maybe not technically true.
SNS is a service by AWS.
But if not SNS, there are various, you know, PubSub implementations.
## [02:30]
Redis is one of them.
Redis gets you to PubSubs.
What are PubSubs, Akira?
We will get to very soon.
Let's understand.
In a LeadCode-like system, where do you need Queues?
And where do you need publisher subscribers?
The first part.
The final architecture of LeadCode is sort of complex.
This is the final architecture.
Before we reach the final architecture that has both the PubSub,
and the Queue, let's just look at a simpler example with just the Queue.
The architecture says, anytime the user is on your platform, for example,
the user is on LeadCode.com and they try to submit a problem.
## [03:00]
Let's say I open the two-sum problem over here.
Anytime I try to submit the problem, a request should go to the primary backend of yours.
Akira, what is the primary backend?
Your Express Server.
Simple Express Server that received a request from the browser.
Okay, by for problem ID 1, or you know, in this case, it will be problem ID 2-sum.
Code is some code snippet.
In this case, the code snippet would be this.
And then the language, in this case, is Python.
But here, whatever the input might be.
This input reaches a primary backend.
## [03:30]
And this pushes it onto a queue.
Akira, why does it push it onto a queue?
We have the code of the user.
We should just execute the code of the user here.
Tell them the response.
Yeah, there you go.
Your code succeeded or failed.
The problem is, the reason you need to delegate this out, is that what if the user sent you a code?
That's malicious.
What if they sent you something like this?
While 1, or whatever is the way to do, while loops in Python, C++, C equal to 0, something like that.
What if they sent you code like this?
You will take their code, run it on your primary backend.
The CPU of your primary backend, that is supposed to serve other users, is now being used to run the user's code.
## [04:00]
Which is why, you delegate the user's code to someplace else.
You say, your code will run someplace else.
Let me take your code and send it to that worker.
That is why it says W1 here, because this is a worker node.
Why is it called worker?
Because its job is to work on something.
To pick things, do its thing, and then respond back, and then pick the next thing, do its thing, respond back, so on and so forth.
Hence, usually, these are called workers.
The primary backend puts this onto a queue.
It puts your problem onto a queue, and your workers pick problems from a queue.
## [04:30]
Why do you need a queue?
Why can't my primary backend simply tell worker1, please execute this code.
That way, I have delegated it.
It is not running on my machine.
There is no security issue.
The reason you cannot do that is because what if 100 people send you requests?
If 100 people send you their code, you don't want to send them to, you know, the same worker, which only has 4 GB space.
You want to guarantee, whenever you're on lead code, lead code guarantees, okay, your code is running on a two-core machine with this much CPU, so on and so forth.
You have to make sure those guarantees are met.
You have to make sure every worker runs a single code at a time.
## [05:00]
And queues become a very popular use case in this case.
Yeah, even if you have only two workers, and 20 people submit problems, you will have a long queue.
And you know, workers will pick them up slowly.
A lot of people will be waiting for their response.
But you can guarantee, worker1 will only pick one item at a time.
Worker2 will also only pick one item at a time.
It will run it.
It will store the final response somewhere.
And then it will pick the next thing.
So to make sure you pick things one by one, to make sure if your primary backend is overwhelmed, if everyone is trying to do a very expensive operation very fast, you can smoothen out that operation.
If I let me push to a queue, slowly we will do it.
## [05:30]
If you submit on lead code, take some time, test results, because there's an asynchronous backend process that's processing your code.
That is where you need queues.
Another benefit of queues is, if you have zero workers, then also at least, you know, people's submissions remain in queue.
Whenever you bring up a worker, they start to get picked up.
Another benefit is, you can auto-scale your workers.
You can be like, if the queue length becomes 100, I should probably start 20 workers.
But if the queue length becomes 3, I should probably stop most of them.
Only one is fine.
So you can auto-scale your workers up and down.
This becomes super important because in lead code, if there are 100 people on your platform, you don't really want to bring up, you know, keep 100 workers alive at the same time.
## [06:00]
These are very expensive machines.
So you have to make sure you auto-scale them very aggressively.
Queues are a good use case for it.
So that is one place you might want to use queues.
Generally, whenever you have an expensive operation that needs to run on a single machine, another good example of this is video transcoding.
What is video transcoding?
If I go to YouTube and upload a new video, it takes some time for the video to process.
I upload a single 1080p video.
That video gets converted into 4-5 different qualities.
This is called transcoding.
This is also a very expensive operation.
## [06:30]
Here also, you want to buy whenever there is a user uploads a video on YouTube, it goes into a queue and then workers eventually pick it up and transcode the video.
So that is another use case where a queue makes a lot of sense.
A good example of queue is RabbitMQ, SQS, Simple Queuing Service in AWS or Redis also lets you do queues.
And the second part that we have to learn is PubSubs.
So quickly to revise, what have we learned?
Whenever you have users who want to do an expensive operation on your machines, a long-running expensive operation, be it submitting a lead code question or uploading a video for transcoding or converting into 720p, 360p, you probably want to use an architecture like this.
## [07:00]
You probably want to upscale and downscale workers based on the length of the queue.
That is where you need queues.
Where do you need PubSubs or Publisher Subscribers?
Even before that, what are PubSubs?
What is a Publisher Subscriber?
The name is sort of self-explanatory.
Let's look back at our example.
User submits some code, sends it to the primary backend, sends it to the queue, gets picked up.
Once it is picked up, the worker needs to tell the browser, right?
## [07:30]
Okay, you have accepted, you have rejected.
It needs to send the final result to the browser.
If you remember from yesterday, how does lead code do this?
Lead code uses polling.
If I right-click over here and click on Network and click on Submit, you will see after the submit request goes through, it starts to send a slash check request again and again and again and again.
It starts to poll the backend.
Is it done?
Is the submission done?
And once initially it gets pending, pending, pending, and then eventually it gets que bhai, it failed for this specific error.
## [08:00]
So lead code uses long, not long polling, polling.
But can you do something better?
Can you use WebSockets, the thing that we had learned yesterday?
Akira, what is the benefit of using WebSockets here?
If you use WebSockets, the browser won't constantly poll the backend.
Okay, bro, who are kia?
Has it happened?
Has it happened?
Has it happened?
It won't overwhelm your primary backend, which will in turn overwhelm your database because, you know, at every step here we're writing to a database as well.
I have not kept it in the diagram for ease of understanding it, but whenever you make a submission, an entry goes into the database that says, this problem is processing.
Whenever the worker is done with it, the worker updates the entry, this problem has been accepted or rejected.
## [08:30]
So there is a database here, you're not looking at it, but when the user is long polling, then they're overwhelming the backend again and again.
Okay, bye, please give me a result, give me a result.
Asking it 10 times.
What if the server could push, okay, bro, I am done, your submission was a TLE, a time limit exceeded, and tells the browser so the browser can show it on the frontend.
For this, for pushing events from a server to a client, what can you use?
Something we discussed yesterday, WebSockets.
So what can happen after the worker is done?
After the worker is done processing your code, getting the response, checking if it is correct, it can send the response to a WebSocket server, which is connected to the browser.
## [09:00]
Whenever I go to leadcode.com, what if there is a persistent connection to a WebSocket server, and whenever, if I'm on this page, what if there is a, along with the HTTP request that I'm sending when I click on this, there is a persistent connection to a WebSocket server.
Anytime I click on run, and you know, the worker finally processes it, the worker can signal to the WebSocket layer, okay, please tell user with ID1, if he's connected to you, if the user with ID1 is connected to you, tell them, okay, the status of the recent submission was time limit exceeded.
## [09:30]
That is how a worker can talk to a WebSocket server and publish an event to the browser.
Hakirath, why did you not use WebSocket layer here?
Why did you not, sorry, why did you not use messaging queues here?
Why did this guy not directly talk to this guy?
Why can't worker directly talk to the browser?
Why are you complicating it with so many services?
Good question.
A lot of questions.
Let's answer one by one.
Worker can never directly connect to a browser.
Workers are very transitive.
They come up, go down.
They should never be exposed over the internet.
The worker's job is, okay, bro, give me a code.
## [10:00]
I will run it.
And I will put the entry in the database, zada say zada, I will publish to a PubSub.
That is all.
I will not do anything more.
So the worker's job isn't to connect to a user.
Workers anyways go up and down very quickly.
So you don't want your end user to connect to a worker.
So you have a fresh service.
What do I mean when I say service?
Another Node.js application that the browser connects to.
Your browser is connected to this WebSocket layer.
And whenever the worker completes the submission, it can tell a PubSub,
whoever has user ID 1, please send them this specific status for their submission.
Why do you need a PubSub?
Why can't this worker directly talk to the WebSocket layer?
## [10:30]
Great question.
This is a beautiful question.
Why do you need a PubSub?
Why can't worker directly tell the WebSocket layer, tell the browser his problem is done.
This guy can talk to this guy via HTTP.
Why does it need to go via a PubSub?
And the answer is something we discussed towards the end of yesterday's class.
In the real world, you have a fleet of WebSocket servers.
You don't have one WebSocket server.
One WebSocket server can only support 10,000 users.
You have multiple WebSocket servers.
And your user could be connected to anyone.
They could be connected to, let's say, a persistent connection to WS3.
So whenever the worker is done, it doesn't know, should I send this information to this guy?
## [11:00]
Or this guy?
Or this guy?
So what it can do is, it can publish an event to a PubSub.
And then, whenever a user connects to a WebSocket layer, I repeat, whenever there is a WebSocket
connection between a user with ID 1, let's say, and a WebSocket server, it can subscribe
to an event called, maybe, you know, user ID 1, something like that.
This guy can subscribe to an event called user ID 1, and the worker can publish.
If the worker knows, okay, this submission was for user ID 1, it can publish to the PubSub.
User ID 1 has this submission.
## [11:30]
That way, this worker can directly reach the WebSocket layer versus trying to figure out,
okay, are you the person who's connected to user 1?
So you are not.
Are you the person?
So on and so forth.
This guy's like, I will publish to PubSub.
Whoever wants it, please subscribe from here.
It might happen that you have, you know, two browser tabs open, or, you know, you have
a mobile app open, and the mobile app is connected to WS WebSocket one server.
You share a lot of lead code accounts.
You might have a friend who's in Maharashtra.
You might be in Chandigarh.
You are both sharing lead code accounts.
He submits.
You should still receive the notification.
You know, your recent submission was successful or failure, let's say.
So, multiple WebSocket servers can subscribe to the same event.
## [12:00]
And then, this single event goes to person in Maharashtra as well, person in Chandigarh as well.
Why do both of them need?
Only one person will be here.
Assume there is a use case, whenever you make a submission, a notification comes here that
says, you have a successful submission, irrespective of if you have this page open or not.
So, if your friend in Maharashtra is on lead code, and you make a submission here, and
it is successful, they should also see a notification here, as long as it is the same account.
You guys are sharing an account.
They should also see a notification here that says, you know, something has happened.
Now, I will take a pause, because I feel I'm connected to a VPN, which I shouldn't
## [12:30]
in.
But, let me just take you through the final thing, the final architecture one more time,
and then I'll take a pause.
But, this is the brief of a publisher-subscriber system, where, you know, in this case, a worker
publishes to a pubsub, and whoever wants can subscribe to the pubsub.
If we had a single WebSocket layer, then the worker could directly talk to the WebSocket
server.
But, since we might have a fleet of them, you probably want to go through a pubsub.
Cool.
This is what the final architecture looks like.
There is a browser over here that sends the request, reaches the primary backend, goes to
a messaging queue.
Whenever the worker has the time, it is doing its thing, let's say there are only two workers.
He'll first pick this one, then this guy will pick this one, then he'll pick this one.
## [13:00]
They'll sequentially pick up all of them.
Whenever they pick a problem, and they find the final solution, whether it's an AC or a
TLE, they tell a pubsub that user ID 1 has done something.
Whichever WebSocket layer user ID 1 is connected to, receives this via the pubsub, and, you
know, sends it back to the browser.
That is the brief of the architecture for today.
That is where you need messaging queues and pubsubs.
Now, let's do a poll.
Did we understand this to begin with?
Yes or no?
Only 77% understood, which is fine.
We will do recap very soon.
## [13:30]
Second question is, is my internet good?
Yes or no?
It's good.
All right.
So, let me look at Q&A really quickly.
Let me spend maybe six more minutes on the architecture before we proceed to coding.
After this, it's just a bunch of coding, understanding that is understanding how you can create a pubsub, a queue.
Any specific question?
Could you repeat the architecture?
Let me try to repeat the architecture of something like lead code.
Let me recap it.
Let's build the ugliest version of lead code.
The one that you might have seen on some other YouTuber's website that was hacked by someone.
## [14:00]
I don't know who, not me.
The ugliest version is, this is my EC2 machine.
This is running a Node.js process.
And someone, some user comes and sends a request.
Okay, I want to submit a C++ code that looks something like this for user ID, whatever.
I'm user ID 1.
The ugly version says, okay, our Node.js process will spawn another C++ process.
And, you know, run the code.
What is the problem here?
Why is this approach ugly?
This approach is ugly because the C++ code could look like this, while one do something.
Then your server is choked.
## [14:30]
You are letting a malicious user choke your server.
What else can the user be writing in C++?
They could write something like this, system of LS.
The user came to your website, selected C++ as the platform, and wrote the code that looks
something like this, system LS.
They can explore your file system.
What does this do?
It runs the command LS on that machine, which is running.
And if you're running it natively on your EC2 machine, then this C++ process that you're
starting, the final output will get returned to the user in the browser, and they
will be able to explore your .env files, your MongoDB URL, your Postgres URL, so on and
so forth.
This is exactly what happened with one of the websites I was exploring.
## [15:00]
I was like, hmm, I can find, like, you know, a MongoDB URL here.
So what is the learning?
This is the ugly approach.
What is the better approach?
The better approach is, this machine doesn't run anything.
This is your primary backend.
You don't want to run any external code here.
You want it to run on a different EC2 machine.
But the problem is, how do you know how many EC2 machines you need to have?
Should you have one EC2 machine?
Yes, one is good enough.
What if 20 people submit at the same time?
How will a single EC2 machine handle 20 submissions?
It cannot.
Which is why what you can do is you can maintain a queue.
Here, I am Garib.
I have just started lead code.
## [15:30]
I am self-funded.
I am bootstrap.
I don't have funding.
I only have a single EC2 machine.
If more than 20 people or 20 people come to my website and submit, they will slowly see
the response.
If 20 people click submit, first person will immediately get it.
Second person will get it in a while.
20th person will get it very late because they are one by one getting picked by my worker.
And this worker is on a separate machine.
If the user's code looks like this, it's fine.
It's running on an empty machine.
This machine doesn't have any code.
If the user code has a while one, then we can, you know, this machine gets choked for
one second.
We can always, of course, have a timeout.
If the code of the user takes more than one second, then you TLE it.
And you say the problem solution was TLE it out.
## [16:00]
Time limit exceeded.
So one by one, it gets picked up.
That is why you need messaging queues to make sure if 20 people come, your expensive operation
can still be handled by a single machine.
Of course, if this queue becomes really long, then you should ideally scale up the number
of workers that you have that are running the end user code.
That is the first part of messaging queues.
What is the second part?
Second part is once this guy is done solving a problem or, you know, solving the end user's
code, which let's say looks something like this.
It reached this worker.
It was able to solve it.
It needs to tell back the user.
You have a TLE.
Your code look like while one.
You have a time limit exceeded.
## [16:30]
How can this EC2 server talk to this user?
There is no easy way.
Either way, this EC2 server puts an entry in your database.
Okay, or the submission ID 1 status is TLE.
Either we do this.
Okay, whenever the response is done, EC2 will set this in a database and the user is polling.
Okay, is my submission done?
Is my submission done?
And then this NodeGIS process is hitting the database and getting back your status.
This is called polling.
This is what lead code actually does.
Lead code actually does this.
We just saw it in action.
It was polling the server again and again.
This is one approach.
This is easy.
## [17:00]
This does not use PubSubs.
Why do you need PubSubs?
Okay, if you are using WebSocket servers.
If you have a fleet.
What do I mean by fleet?
I mean multiple WebSocket servers.
That you can use to, you know, push events to the client.
Your user will randomly connect to a WebSocket server.
And when it does, it can tell a PubSubs system, a Publisher subscriber system.
Okay, I have user ID 1.
If you have any information related to user ID 1, tell it to me so I forward it to him.
This guy is very interested in his own feed.
If there is any real-time feed, if there is any submission that has been accepted, if there
## [17:30]
is any, you know, TLE that has come, tell me so I can forward it to him.
And then the EC2 worker will of course put this entry in the database as well, but will
also tell the PubSub.
Okay, our user ID 1 just got a submission done.
It was a time limit exceeded, please let them know, and then this event can reach WebSocket
2.
Another reason for having a PubSub is, what if, you know, there is another feature in
LeadCode.
If you are on LeadCode, there is another feature.
Okay, whoever is live on LeadCode, there will randomly be a bounty here.
If you do more LeadCode, if you are active on LeadCode all day, you will randomly one
day see, claim $5 or claim premium and you can click on it.
## [18:00]
Let's say LeadCode introduces this.
Okay, if you are very active on LeadCode, randomly throughout the day, we will have a lottery
and it will come for whoever is currently active on LeadCode.
If they want to add a feature like this, all they have to do is,
again, publish to this PubSub, irrespective of user ID, user ID, any user ID, please send
the lottery button so that whoever is currently connected, whoever is currently on this website
will have a persistent connection to the WebSocket layer, be it this one, this one or this one,
it doesn't matter.
And you can say by WebSocket 3 and WebSocket 2 and WebSocket 1 will all subscribe to the
## [18:30]
event user any.
If there's an event that comes for user any, it will reach all of them.
And then, you know, they can forward it to everywhere.
This might have gone, you know, above your head, which is fine.
If you did not understand the lottery use case, it is fine.
I just want to show you how you can have multiple publishers also and multiple subscribers also.
But right now, let's keep it simple.
Let's forget the lottery use case.
The simple use case is the worker tells the PubSub, this person has a TLE.
And if the person is currently active on the website, then the specific WebSocket layer
is subscribed to that PubSub.
If there's no user with that ID, then this guy will publish to the PubSub.
## [19:00]
No one will pick it up because this user isn't even active.
If this user isn't active on the website, you don't have to send them the event.
Whenever they come back, they will refetch their submission directly from the details.
That is how you do message queues and PubSub in lead code.
But the thing to understand is architectures.
The first set of architecture remains the same if you're building a YouTube transcoding
website as well, also YouTube transcoding system as well.
The second part of the architecture remains constant.
If you ever want to have a PubSub-like implementation, you know, there are use cases of it.
Chat is, if you remember from yesterday, I told you, if you want to ever scale chat,
then also PubSub is a decent way to do it.
But you can go to yesterday's video and look at that.
## [19:30]
Now let me do another poll and see if this revision makes it a little bit clearer.
Because if you understand the architecture, writing the code is, you know, not too difficult.
It's actually fairly straightforward.
90%.
Go to not date, but, you know, I think I should proceed now.
And for the people who do not understand, try to understand the PubSub and, you know,
implementations of PubSub and queues, you can worry about this architecture later on.
Let's learn Redis.
This slide has nothing to do with the last slide.
So if you did not understand the last slide or specifically the architecture, it is fine.
Let's understand Redis.
What is Redis?
## [20:00]
You might have heard this as, you know, a very big buzzword.
Redis is an open source in the memory data structure store used as a database, as a cache,
and as a message broker.
Alkitath used as a database.
Is it SQL database?
Is it no SQL database?
Why have we never used this?
Why did we never introduced Redis as a database to us?
Why did we only worry about MongoDB and Postgres?
The answer is, even though Redis lets you store data, you should never use it as your primary database.
Alkitath, why should I not use Redis as my primary database?
There is a video at the end of slide, well, some slide here, whenever it comes, that explains this in very good detail.
## [20:30]
It's a 20-minute video.
There you go.
It's called, I've been using Redis wrong this whole time.
It will show you if you really want to use Redis as your primary data store.
You can, but, you know, it will make your life very complicated.
Alkitath, if you cannot use it as a database, why did they even introduce Redis?
Then you don't need Redis.
What is the use case of it?
The use case is, Redis is used aggressively for caching data.
Alkitath, what does caching data mean?
Caching data means, okay, if you have a website, and this is the, let's say this is the browser.
## [21:00]
Let's take an example of a website.
Let's say, take the website, daily code, the website that we are on, projects.kindexes.com.
It has, let's say, 20 tracks like these.
Whenever you come to the landing page, assume this is a simple React plus Node.js application.
Nothing too complicated.
React plus Node.js plus Postgres.
Whenever your browser sends a request to, let's say, the backend, okay, bhai, get requests to get all the tracks,
the Node.js backend then forwards this request to a database.
Your Postgres database gets back the response, and then returns it back to the user.
## [21:30]
What if 100 people come to your website together, then you are sending 100 database calls.
What if 1000 people come together, then you are sending 1000 database calls.
How often do you think this page changes?
This stack only gets added on, one on Saturday, one on Sunday, and now one on Tuesday, one on Thursday for DSA classes.
That is it.
If this never changes too often, do you really need to hit the database?
Hargirath, yes, I know the answer, static side generation.
No, static side generation is for Next.js.
This is simple Node.js backend.
Here the answer is caching.
You want to cache the data.
Hargirath, what does caching mean?
## [22:00]
It could mean many things.
You could, in memory, have a variable called tracks.
And then, you know, only the first time the user asks on this endpoint, should you hit the database?
And then you should just cache it in memory.
Okay, what does in memory mean?
It means, you know, put it as a variable in your Node.js process.
Here I got the values from Postgres.
However, you would get it, like prisma.tracks.get or find first, whatever your request was.
Constract equal to this.
Then just do, you know, globals.tracks equal to tracks.
Or, you know, cache this request in memory.
In memory means in the Node.js memory.
You can do that.
And then all future requests for the next 10 minutes, let's say, you can serve directly from here.
## [22:30]
From your Node.js backend, you don't have to hit the Postgres database anymore.
You can cache them for 10 minutes, let's say.
That is one thing you can do.
Or, you can cache them in Redis.
Hargirath, why would I cache them in Redis?
I will just cache them in memory.
There are a few reasons.
Firstly, what even is Redis?
Like, what do you mean cache it in Redis?
As I said, Redis also lets you store data, right?
So why not, first time send the request here, get back the response, and cache it to Redis.
And then in all subsequent requests,
just get it from Redis, Hargirath, if 100 people come, I'm still hitting Redis 100 times then,
## [23:00]
then what's the benefit?
I will hit Postgres, I will hit Redis.
Redis is a in-memory, let's see, provides in-memory storage.
Hargirath, in-memory storage, it is running a process, very similar to a Node.js process here,
where your data is stored in the memory.
So it's very fast retrieval, compared to your primary store, or your Postgres or MongoDB.
That is why, usually, very often, you will see Redis as a caching layer.
Rather than caching in memory, you should cache on Redis.
Another benefit of caching it on Redis is,
in a real application, you'll have more than one server,
## [23:30]
because you'll have a lot of traffic, so you'll have a bunch of servers.
You can do distributed caching.
Hargirath, what does distributed caching mean?
It means if one backend server,
if one backend server,
got the data from Postgres and put it in Redis,
and now if another browser comes to the second person,
the second person can also just check from Redis,
or the second server can also just check from Redis,
and respond back.
Versus if I had it in memory,
then you know, this guy's memory would have it,
but this guy's memory would not have it.
You would not be able to do distributed caching.
But now you can do distributed caching because you have a separate Redis instance running,
## [24:00]
which has, you know, in-memory data storage,
where you're caching your data.
So that is the most popular use case of Redis.
I don't know, I mean, this is debatable,
but like the most popularly I've seen Redis being used in big companies or small,
is to cache data that comes from the database
to minimize the number of requests that are going to the database.
This is a decent example of, you know,
how Redis runs on your machine.
As I said, it's an in-memory data store.
You should ask a very good question at this point.
Keirat, you are saying it is in-memory data store.
If this is running on an EC2 machine,
## [24:30]
this Redis server or Redis process is running on an EC2 machine,
you are saying it's in-memory,
which means it's similar to a Node.js process running here.
What if the process dies?
What if Redis dies?
The data was in-memory, then the data got lost
because you said it's storing it in-memory.
The same thing would happen here.
If you did not have Redis, forget Redis
and forget multiple servers.
If you have even a single server
and, you know, you cache the data here in a variable called tracks,
if your backend goes down,
then this variable is lost, you know,
## [25:00]
when you restart the process,
you will have to hit the database and at least get it once.
So in-memory data gets lost.
In-memory means it's in the process.
The process that is running, it is stored over there.
It is not stored on a disk.
Keirat, how will, what if Redis goes down?
Then your data is lost.
Firstly, if that happens,
let's say if the data is lost,
it doesn't matter.
It was cache data.
It's not your primary store.
Your primary store is still this.
If this goes down
and assume the data also got lost,
## [25:30]
it's fine.
It will bring, it will come back up as a fresh instance.
We will re-cash the data over here.
We are good to go.
You had to hit the database a little bit more,
but that is fine.
So in case Redis did not back up the data somehow to the file system,
your life would have been sad.
But if Redis does back the data up into the file system,
it still stores data in memory.
If you ask for it,
it will immediately respond back with the data.
It doesn't need to hit the file system to get the data.
It has it in memory.
You ask it for data,
it will return you the data immediately.
## [26:00]
But in case it goes down,
it can recover back its state
by doing two things.
Two jargon to introduce
and very commonly used jargon in systems like these
where you know you need something to be in memory,
but you also need to be able to recover it.
I repeat,
you need something in memory,
but in case it goes down,
you want,
you can recreate the state again.
How can you do this?
Let me give another example of this.
Whenever you go to backpack.exchange
and place an order,
let's say you click on buy
or you click on sell.
Anyone clicks on buy or sell.
This request goes to a queue.
## [26:30]
This request goes to a queue
and from this queue,
it gets picked up
and it's stored in a in-memory order book.
Hakir, what is an order book?
Order book is this thing you see over here.
Whenever you place a limit order,
Hakir, what is a limit order?
Forget about it.
Whenever some traders place some orders,
for example,
someone has placed an order,
I will buy one USDT for
or sell one USDT for 1.0003
and someone has placed an order.
I will sell one for 0004.
Traders place these orders.
All of these orders
## [27:00]
are also in-memory in a rust process.
They are not stored in a database.
They are in-memory,
which means, you know,
literally a variable called
order book equal to this thing
because this needs to be very fast.
The order placement needs to be very fast.
So here also,
what if the rust process goes down?
Then your order book was in-memory.
All the data got lost.
So here also,
a similar architecture is used.
To redis.
To make sure,
if the in-memory thing goes down,
you can still recover the state,
the exact order book
before it went down.
Even though you are storing it in-memory,
if it goes down,
you can recover it back.
## [27:30]
How can you do it?
There are two ways.
Way number one is,
can you maintain a queue of every event?
If I someone placed a trade on,
you know,
an order to buy for this much
and sell for this much.
Since the beginning,
all the orders that have been placed,
you maintain them in a queue.
And if it ever goes down,
you just replay all of these events.
Okay,
if someone came and placed one order,
remove one order,
so on and so forth.
You can replay all events
and store them in a queue.
Redis also lets you do the same thing.
Redis lets you store data
in two ways.
Either append only file,
which means,
it will keep appending.
Okay,
you added this data,
you remove this data
in a very long file.
And then whenever the Redis process goes down,
## [28:00]
if you have to bring it back up,
you will take that file
and, you know,
run all the events from top to bottom
and be able to recover the state.
That is one.
You literally have a record
of all the events
since the beginning.
Okay,
you know,
if your exchange has been up
for one year,
you have the record
of every order that was placed.
You can replay that queue of messages
and recover your in-memory order book.
Can you guess the problem
in this approach?
The queue will become very long.
What if this has been going out
for a year?
Whenever the order book goes down,
it will take 20 minutes
for the order book to come back up
because it will replay
all the million,
million events that have been here.
How can you do something better?
## [28:30]
How can you make sure
if I was able to recover my order book,
it would have been nice?
And the answer is by
doing something called
snapshotting.
You can snapshot
the current order book
every one hour.
Here,
hour number one
of our exchange
being our website being up.
First hour,
the state looked like this.
And then, you know,
on 22nd Feb,
2 p.m.,
it looked like this.
So you have snapshots every hour
and you have the whole queue.
You can take the latest snapshot
plus all the events
that came after
and recover the order book.
That is another way
you can recover
and in memory variable
and Redis does the same thing.
## [29:00]
You can do a
Redis database file.
The Rdv database file
performs point-in-time snapshots.
You can tell the Redis configuration,
okay, save 900 one,
save the data set
every 900 seconds
if at least one key has changed.
What does one key has changed mean?
It means some single
thing changed in the queue.
Someone, you know,
put some data in Redis
or removed some data.
If at least one key changed
in the last 900 seconds,
take a snapshot.
So you have, you know,
snapshots of Redis
at every point
and you can recover
the data from here.
If you don't understand this,
it's mostly fine.
You know,
that might be asked
in an interview,
but it's good to know
## [29:30]
if you want to ever build
something like this.
If you ever want to build
an in-memory data structure,
why would you want to build
an in-memory data structure?
What do I mean by
in-memory data structure?
I mean, you know,
something that's stored
in a variable
in a Node.js process
or in a Rust process.
You want to do it
because you want this system
to be really fast.
That is why you might want
to do it.
And what is the downside
of this?
If the backend goes down,
if the Node.js process
ever dies,
your in-memory variable
dies with it.
So you need a way
to recover.
And how can you recover?
Either you have a list
of all the events
since the beginning
or you have snapshots
every one hour
plus the events
in the last one hour
let's say or last two days
so you can recover
using the latest snapshot
plus all the events
that came after
and you can reach back
## [30:00]
your order book state
in-memory.
Do we understand
how Redis persists data
and how, you know,
an in-memory data structure
can be persisted
even if it is not Redis?
Architectures are very similar.
In fact,
a lot of, you know,
this was,
Backpack architecture
was inspired from Redis.
80%.
Even if you don't understand
this, as I said,
it's fine.
No one really needs
to know the internals
of Redis.
I'm happy to take
doubts at the end.
In fact, happy to,
oh, it's 7.48.
So let's take a break only.
Wow, we've not done
any implementation
in the first 48 minutes.
This is like
field-ledged system
design cohort now.
## [30:30]
So let's take a 12-minute break
and I'll answer some questions.
And until then,
please run this locally
and make sure this works
for you because, you know,
it's going to start coding
and you need Docker
so you know,
let me look at the thing.
What if the queue dies
before a snapshot was taken?
Do you mean the queue
is unstable and, you know,
if data gets missed in the queue,
yeah, you scoot.
You missed data.
But generally,
for example, in Backpack,
first the thing reaches the queue
and then the Rust process
picks events from this queue.
So it can never happen
if something reached the queue,
so if something reached
the Rust process
and did not reach the queue.
Everything first reaches the queue
and then the Rust process
picks it up from there.
Why don't you keep it
in a HashMap
rather than using Redis?
## [31:00]
I've seen you're doing
caching in CMS5 HashMap.
Yeah, you can do it.
As I said,
you cannot do distributed caching then.
If I have two backend servers,
then you can't store it here.
That is one of many reasons
you might want to use Redis.
What if you have a very big variable,
then if you're storing
that very big variable in memory,
your EC2 might run out of memory.
Those might be the reasons
you might not want to do
in-memory HashMaps,
but it works.
Like, you can still do that.
Once the snapshot is taken,
do we clear?
Depends on you.
You can clear the queue
if you want.
Redis, from what I know,
does not clear it.
Redis maintains the,
you know,
append-only log forever
from what I know.
If you enable
append-only log in Redis,
it will maintain the log forever.
Could be wrong,
## [31:30]
but I think so.
Same happens for Postgres also.
Postgres also has a concept
of a write-ahead file,
WAF.
Pretty much the same thing.
Every event before it reaches
the actual Postgres database,
every event before it reaches
the actual Postgres database,
assume this is a Postgres database,
it gets written to a file.
What if the value
in the database changes?
Will Redis cache change?
No, that is the question.
Exactly, great point.
Someone said,
you are caching data for 10 minutes.
What if the database value changes?
Then people will see
stale data for 10 minutes.
So usually what happens is,
whenever there is a write,
whenever let's say an admin
comes and sends a request,
write event,
you clear Redis as well.
## [32:00]
You send a request to Redis
and you clear the specific thing
so that whenever someone asks now,
they get fresh data
from the database.
So, another interview question
in case you are interested
now that you have,
you know,
you have topics shared in the afternoon.
If there is,
you know,
get requests,
you cache them in Redis.
I mean,
let me just make this cleaner.
This was asked to me
in an interview
very early in my career.
Let's say,
this is your architecture.
Browser,
there are two browsers.
There is a user browser
that is sending requests
to GetTracks.
There is also admin browser,
I repeat,
there's an admin browser
that is adding new tracks.
## [32:30]
Whenever you see a new track
being added here,
there is some admin
that goes to
projects.hundredics.com
slash admin slash add,
clicks a few buttons,
clicks on submit
and a new track gets added over here.
Now, the question is,
you made caching,
forget admin exists.
If the user sends a request,
you cache it in Redis,
only one request goes to Postgres
for the next 10 minutes
and you know,
after 10 minutes,
the Redis cache gets cleared
and then you re-ask the database.
If on the third minute,
I repeat,
if on the third minute,
the admin sends a request
to add a new track,
what should you do?
You have three options.
Option number one,
clear Redis,
## [33:00]
put data in Postgres.
Option number two,
update data in Redis,
update data in Postgres.
Option number three,
update data in Postgres
followed by
update data in Redis.
From first principles,
try to answer this.
Even the admin comes
and adds a new track
to the backend,
you need to make sure
that Redis gets the updated data,
else everyone will keep
getting the stale tracks,
the new track that was added,
let's say,
you know,
DSA 3 track was added.
Users won't see it
for the next 10 minutes
or the next seven minutes
if this happened
on the third minute.
So you should do
one of these three things.
## [33:30]
Either just clear Redis
so that whenever
the user asks for it,
they get fresh Postgres data
with your DSA 3 track,
it gets pushed to Redis,
you get fresh data.
Or,
you can update the data in Redis,
clear,
a new DSA 3 track was added,
please keep it here
and then you can do the same
and then you can do the same
in Postgres
or vice versa.
You can first send it to Postgres,
then send it to Redis.
What would you do?
Option 1 or option 2
or option 3.
Think from first principles,
there is just a single answer for this.
I will do a poll very soon,
but the answer should be very obvious.
What would you do?
## [34:00]
Wow.
Majority has failed.
Most people chose
option number 3.
Some people,
second option is choice number 1.
Choice number 1 is the right answer.
And then 32% selected choice number 1,
42% selected choice number 3,
24% selected choice number 2.
Choice number 2 and 3 are wrong.
Why?
Because it might happen.
Okay, this request succeeded.
Update data in Redis succeeded
and your backend server went down
or in this case it might happen,
updated and Postgres succeeded
and your backend server went down.
## [34:30]
You cannot guarantee
that both will happen.
Your backend server is very unpredictable.
What if Redis is not responding this time?
What if, you know,
yeah, the server went down
is the best example.
You updated data in Redis,
you told the user,
admin,
data update has been done,
but you forgot to update
the data in Postgres.
Or you know,
Postgres update failed
for whatever reason.
Then you have stale data in Redis
which will get cleared
after 7 minutes
or 10 minutes
and then you know,
backend, Postgres
the data never used.
Same for this guy.
One of them might happen,
which is why
the cleanest is
clear the data in Redis.
If the Redis data cleared,
then store the data here.
If clear Redis request fails,
## [35:00]
then don't do this.
Just tell the admin,
sorry,
request has failed.
But the first thing you should try
is clearing Redis.
After this succeeds,
you should try
putting data in Postgres.
If this also succeeds,
then you can tell the user.
What if first succeeds
but second doesn't?
That is fine.
If the first succeeds,
clear Redis succeeded,
put data in Postgres failed.
You tell the end user,
sorry,
your update failed.
Of course,
you cleared a cache key,
but that is fine.
It will get refreshed
in the next database
from the user.
The problem comes
when you're able to update one
but the second one fails.
Then you will have to revert this.
I updated in Redis.
BSE3 was added
and whoever is sending
get requests
is able to get the data from Redis.
## [35:30]
But I forgot to,
this request failed
to update it in Postgres.
I will have to revert
this Redis request.
Doesn't starting a new EC2 machine
takes time.
Do we use AWS Lambda
to mitigate this
or something else infrastructure?
So,
it does take time.
There are a few options here.
Number one,
you don't usually use EC2 machines.
You don't bring EC2 machines.
You have a Kubernetes cluster
where you bring up more pods
and bringing up pods
or Docker containers
is much faster
than bringing up this thing.
You have compute.
You have 100 machines running
## [36:00]
and as people
come to your website
and submit,
you start small Docker containers.
When we finish this
lead code code,
we'll be doing this
when we reach
the Kubernetes part.
If you are interested
to learn about this right now,
you can go to YouTube
and search for my
Reflate video
where I discuss this.
But short answer is
you don't start EC2 machines.
You have a cluster.
This is an auto-scaling cluster
which will have,
you know,
whatever,
50 to 100 machines
based on current load
on Kubernetes
and you can go from there.
How often would data be cached
in that is?
Is there a possibility
that data could be stale?
If yes,
why not use materialized use
which is either updated
via a cron job
or whenever the underdite table is updated?
Why did you use a new
cog in the infrastructure
which is also expensive?
What do you mean by expensive?
Firstly,
materialized views
sounds super expensive
## [36:30]
in this case.
You're saying
create a materialized view
anytime data is updated.
Data is updated very often.
If you're,
you know,
let's say this is your table
and you know,
a row changed over here,
you're saying
recreate the materialized view
versus
if you know,
this is your Redis cache
and you know,
a data changed,
you are just changing
a single key over here
in the red side.
You have data changed,
you're changing
a single key over here
versus here you'll have to
recreate the table
and what is the other thing?
You can also say
why do you need any of this?
Just do it in memory.
Why do you even need
materialized views?
## [37:00]
This is your Node.js process.
Do it in memory.
In fact,
that is exactly what we do
on abodexf.com.
This tracks that you see,
these contents that you see,
or you don't see right now,
but you get the idea,
are cached in memory.
So yeah,
you don't need it.
I'm saying it's the most
popularly chosen thing
that you'll cache in Redis.
Why is it popularly chosen?
God knows.
I joined company one,
they were doing it.
I joined company two,
they were also doing it.
So I realize this is just a pattern
that happens.
How expensive is Redis?
You can start,
I think,
I could be wrong on this,
let me Google this,
but I think Redis
runs on single core,
which means you can run it
on a,
it runs itself
is single threaded,
which means you can run it
on a very cheap machine
and it scales very well
to like a million requests
## [37:30]
for a second.
Okay, two more minutes.
When you say workers,
are these Linux machines?
These are Linux machines,
let's say they're Docker containers.
Like eventually when we use Kubernetes,
if you're really building lead code,
you probably want them
to be Docker containers,
but they can also be EC2 machines.
Yeah, they're VMs.
Redis is no longer open source of free.
Yeah, there's some controversy
but yeah,
something is happening there.
Make a PR,
so how to get assigned the issue?
Just contribute.
Create a PR, dude.
This is one project
you can,
don't spam with readmeans,
but you know,
try it out.
I will close it,
worst case.
Don't feel bad.
How two different backends
access same Redis?
If it's in,
oh,
it's in memory of a different machine.
Good question.
This is EC2 machine one,
## [38:00]
which is running back end one
and then EC2 machine two,
which is also running the same back end.
You have auto scaled backends basically
and then this is EC2 machine three.
Where in memory Redis is running?
Here in memory Redis is running.
It's not running in the memory
on this machine or this machine.
It's running in memory
on this machine.
That is why I know
these guys can access it.
One more minute.
So using the,
this architecture only
while building lead code on YouTube.
We were never able to reach
building lead code architecture on YouTube.
We are now building it here
on projects.netx.com.
## [38:30]
This is the architecture
that we followed.
Where is Q stored?
Again,
on an EC2 machine.
Everything is on,
you know,
a VM.
Q is nothing but,
you know,
in the end it's all Redis running
which lets you do Qs
or if you're using,
you know,
something else,
you're using Rabbit and Q.
It's just a process running
on a machine
that is maintaining a Q for you.
It's all running on an EC2 machine.
Usually it'll be on a separate EC2 machine.
If this is your backend EC2 machine,
you'll have Rabbit and Q
running on a different machine.
Size of Q matters.
In what?
What does in-memory data mean?
How does Postgres save data?
In-memory data means,
okay,
the process that is running.
If you're running a Node.js process,
if there's a variable A over here,
that variable is in-memory.
## [39:00]
It means it's currently in RAM.
If you remember the architecture,
it's sort of in CPU right now.
Not CPU,
it's in RAM.
It's in random access memory,
which is,
you know,
very frequently and easily accessed,
very expensive.
You only have 8 GB RAM.
You have one TB SSD.
Why?
Because this is very cheap,
but this is very hard to access.
If you store data here,
it takes time to fetch that data.
If data is stored in RAM,
you get it immediately.
What is the downside?
Downside is,
you know,
sorry,
your other question was,
where does Postgres store data?
It stores data in disk.
Yeah.
Unless I'm very mistaken,
it does store data in disk.
And whenever a request comes,
it will get that data not from RAM,
where it will get from,
you know,
your SSD somewhere in this folder.
## [39:30]
If you remember,
how did we start MongoDB?
We said Docker run.
I don't have it right now.
But you know,
if you remember we ran Docker run,
we had a volume,
just slash data slash DB
mounts to something.
This slash data slash DB
is where Mongo dumps
all of its data.
So it's stored on the file system.
What is this?
Right is it stored in memory.
Okay,
I think we're at 8.02 now,
so I should start.
Snapchatting thing again,
how data is posted in,
yeah,
just,
Google read,
but like,
high level is forget append only file.
Let's keep it very simple.
You know,
you just take a snapshot of the database
every few minutes.
## [40:00]
You dump the database every 900 seconds
or let's say 60 seconds
or every 300 seconds.
You might dump data back up,
if there is something happens
in the 60 seconds,
then you're screwed.
That data gets lost.
If you don't have append only log,
then you can just have a snapshot
every few seconds,
every 60 seconds,
every 30 seconds.
And if there's some data that gets,
if it sort of broke
between two 60 second intervals,
then this much data will be lost.
But that is fine.
It's not a lot of data.
You still have a snapshot
from very recent snapshot.
But if you want,
you know,
literally no data gets missed,
then you need a append only file log.
You need a log of every event that happened.
Cool.
All right.
Let's do a poll again.
I think I've answered a few questions.
Hopefully,
## [40:30]
things feel better now.
But either way,
I think we will proceed
and write some code next
because it's eight already.
And, you know,
code writing is very straightforward.
All right.
92% is great.
Let's move on
to writing some code now.
First thing you have to do is
start Redis.
This is similar to starting Postgres.
This is similar to starting MongoDB
on your machine.
You can either go to Redis,
you know,
documentation and install Redis on macOS.
You can totally do this.
You can do a bro install Redis.
Same for Windows or whatever.
Or,
we have learned this many times now.
You can run Redis using Docker.
Sorry,
you can run Redis using Docker.
This is usually the standard port
## [41:00]
on which Redis runs,
which is why the port mapping
is from 6379 to 6379.
Run it in detached mode.
You don't have to give it a name.
We need to give it a name.
But what are we running?
We are running Redis.
Let's copy this.
Let's open a terminal.
Let me kill
everything I have currently.
And let me rerun Docker
by running this command.
Now, it will work for some of you.
Might not for some of you,
depending on, you know,
your Docker configuration.
It might take a long time
for some of you
because you might be
fetching the Redis image.
So,
either way,
try to run this.
And for me,
I will have to change the name
because there is one
that already exists with this name.
## [41:30]
Docker run dash dash name.
Give it a random name.
You don't have to give it a name.
You can remove this completely.
In detached mode,
which means run it in the background
with this port mapping,
what are we running?
We are running the Redis image.
If I do a Docker PS now,
it tells me,
on your machine,
port 6739 is serving Redis
to the port 6379
on the Docker container.
This is starting Redis.
What does Redis let you do
if you remember
from the beginning?
Redis is an open source.
In-memory data store
used as a database,
cache,
and message broker.
We understood
it is used as a cache,
## [42:00]
so it can be used as a database.
I shared there as a video
that you can go through
if you want to understand
how you can use it
as a primary database as well.
But message broker
is interesting.
What does message broker mean?
It means the two things
we discussed initially.
Messaging queues
as well as pub subs.
Redis lets you run
both of them.
That is what we'll focus on today.
We'll understand
how you can use it
as a database
or cache as well.
But we'll focus on messaging queues.
After you run this command,
you have to run one more command.
See, we have started Redis.
If you run the first command
which is Docker run
Redis with this port mapping
in detached mode.
After you run this command,
## [42:30]
on your machine,
if this is your Mac machine,
then you have Redis running
in such a way.
Here, any request
that's come to 6, 3,
whatever the right port is,
this might be the wrong port,
is being forwarded
to a Docker container
that is running Redis.
On, you know,
the port here is also 6, 17,
and you get the idea.
The problem is,
how do I talk to this?
Let's say I started,
very similarly,
I started Postgres.
If I started Postgres
on my machine,
very similar using Docker,
how would I talk to it?
How would I send
an insert request there?
## [43:00]
How would I send
a delete request there?
I would create
a Node.js process.
I would use the PG library
or I would use Prisma.
And I would give, you know,
the Postgres URL to it.
And it would be able
to send a create,
a delete,
an update,
so on and so forth.
This is how I would do it
if I was using Prisma.
Sorry, Postgres.
Do you remember
PSQL?
I shared,
you can use the
PSQL CLI,
Command Line Interface
to also send
an insert query,
you know,
insert into users,
something,
or you know,
delete from users,
so on and so forth.
## [43:30]
PSQL was a,
if you remember,
Command Line Interface.
What is a Command Line Interface?
Something you can run
here in your terminal.
If I run PSQL here,
give me something.
Connection is not correct
because I haven't given it
the right username,
password to my Postgres database.
I don't even have
a Postgres database running.
But it is nice to have a CLI
that talks to Postgres.
So I can directly run
commands in the terminal.
I don't have to start
a Node.js process.
I can,
we will of course
eventually start a Node.js process.
But before we get there,
let's try to interact
with Redis
via CLI,
via a Command Line Interface.
## [44:00]
Akirat,
so you are telling me
I need to install
something on my machine now.
You will tell me
to install some Redis
dash CLI.
Very similar to PSQL.
Yes.
Ideally,
you would have
had to install this.
But thankfully,
whenever you start Redis
in a container,
this already has
Redis CLI inside.
This already has
Redis CLI inside.
You can just go
inside the container
and run Redis dash CLI
and talk to Redis.
You don't have to install
it on your Mac machine.
Can you install it
on your Mac machine?
Yes, you can.
You can install the Redis
CLI on your Mac machine.
## [44:30]
But why should you?
It already is in this container.
Why not go inside
this container
and run Redis CLI
directly there?
How can I do that?
If you remember,
you can go inside
a container by running
the Docker exec dash IT
which means interactively
container ID
slash bin slash bash.
If you run this command,
you will be able to go
inside your container.
I have a container running.
I want to go inside.
What does going inside mean?
It means I want to run
bash commands.
Nothing else.
It doesn't mean I'm not
going inside the Docker
container.
I'm just running bash
commands on that Docker
container.
How can I do it?
Docker.
First run Docker PS
to get the ID
## [45:00]
of your container.
Then run Docker
exec dash IT
which means interactively
the container ID
slash bin slash bash.
Run this command
to go inside the container
and then run
Redis dash CLI
inside the container.
Once you reach the container,
run Redis dash CLI.
Reach this point
and then we will proceed.
What have I done?
Started the container
by using what command here?
I used this command
to start the container.
Then I used this command
to go inside the container.
Then I ran Redis dash CLI
already exists in this container
and I'm seeing something
like this.
## [45:30]
Now I can send it command.
So this was Postgres.
I could have written
select star from something.
This isn't Postgres.
So of course SQL
won't work over here.
Something else will.
But have you reached
this point?
Take two more minutes.
Try to run it locally
then connect to it locally
using Redis CLI.
If you want to go down
the fancy route
you can also install it
directly on your machine.
You can download it
from source code.
You can build it
from source code.
You can do this basically.
If you want to
if this doesn't work for you
you can also download it
from here.
Unzip it
and then you will find
Redis server
or you also have to make it
you need to have C++
on your machine
which is why
this is just easier.
You can still follow this.
I'm happy to post this
## [46:00]
if you want to
directly install it
on your machine.
But it's just easier
if you use
a Docker container.
How many of you
are able to run
this much locally?
How many of you
are able to interact
with your Redis
instance that you just started?
Oh.
Well most of you are.
So great.
There's 90 then
84, 85-ish.
I think that's decent.
Cool.
So now the question comes
let's make Redis
do some magic.
What did Redis say
it can do?
It can store data
and it can act
as a message broker.
Let's start by storing
data in it.
The way to store
data in Redis
is set,
give it a key
## [46:30]
for example
user and then
give it a value
I don't know
what is happening here.
Value could be
something is happening here.
Press enter.
This is the command
that I have.
Set user
It's like storing
a key value pair.
I just stored
a key value pair
over there
that the value
of user is
If you were
using Redis
as a cache
I would have
stored something
like this.
Set tracks
of whatever tracks
exist on
projectorsonidex.com
So you know
unfortunately you can only
store a string over here
you cannot store an object
but you can always
store an object as a string
right?
You can always stringify it
and store it.
## [47:00]
So I would have
stored something like this
give it an array
the first one of which
is you know
typescript
so title
typescript
comma
description
whatever this description
is so on and so forth
this is how I would
use Redis
of course
this set would happen
via a node.js process
this wouldn't happen
in a terminal
but this is how I would
cache data
if I was using it
as a cache
if I was using
Redis as a cache
I can set data like this
how can I get data
can you guess
get tracks
it gives me
these are the current
tracks that you have
and as you can see
it was pretty snappy
it happened pretty quickly
I can also delete
tracks
## [47:30]
and now if I try to get tracks
it says nil
which means nothing
got to get out
that's a brief of
setting data
probably the simplest
thing in Redis
it lets you
set
get
and delete data
very similar to
a database
so nothing new over here
only you know
this isn't SQL
there are no tables
there is no structure
to your data
that if you want
to read through
this video is exactly
that
this video is what
I call over engineering
just because Redis
can be used as a database
does not mean you should
I think this video is
satirical also
from what I remember
I could be wrong
but you know they say
if you really want
to use Redis as a database
you can
## [48:00]
but you will see
how complicated it gets
so feel free to look
at this video
one more thing
I will quickly introduce
which if you don't
understand it is fine
sets and gets are good enough
is hash set and hash get
if you want to store
multiple things
for a single key
user colon hundreds
name is jordone
email is this thing
and age is this thing
if you want a more
SQL like structure
user with ID 100
has these things
if you want to
associate multiple data
or multiple things
with the same key
you can use H set
which means hash set
set on the hash
the user with ID 100
has this name
## [48:30]
this email
this age
in the future
if they have an address
this address
so on and so forth
here you can set
just one thing on a key
for tracks it makes sense
if we have a very long
array of tracks
that we cache
for projects
on 100x.com
so you know
it's fine
we don't need H set
but if you want
to use it as a database
you will need H set
if I copy this
and paste it
you will see it says
integer 3
it says I've set
three things
I've set the name
email and age
now if I do a
H get user colon
100 name
it says jondo
address
email
## [49:00]
so on and so forth
so hash get
basically means
create a hash map
for this key
create an object
for this key
name is jondo
email is something
age is something
you can add more things
so H set
user colon 100
you can be like
address
or you know
city
Delhi
now it has four keys
I can do a
H get user
100 address
so on and so forth
so if you want to store complex data
you use H set
if you want to store simple data
which you know
for example you know
caching could also be in a way
that this website is built in a way
that the people who have paid
see some tracks
the people who have paid for DSA
## [49:30]
see DSA tracks
so you know
it might be user specific
in that case you know
then also you don't need H set
then also you can do something like this
set tracks
for the user with ID 100
so you can do set tracks colon 100
as this
and then whenever user with ID 100 comes
you can do this
get tracks 100
because it might happen
this website becomes user specific
the tracks become user specific
who have paid
will see something
not paid will see something else
so on and so forth
so that's gets and sets
not really needed today
but you know
a thing you have to introduce
if you are doing
this
do we understand get sets
we don't
we haven't done it using
Node.js yet
## [50:00]
but do we understand it
you know
using the CLI
we do
very simple
then the next organic step
is how to do it using
Node.js
oh
very easy to do it using Node.js
yeah
we'll see it eventually
but let's
you know
not do it using Node.js
let's do
queues
using both CLI and Node.js
because if you understand
how to do queue via Node.js
you can very easily understand
how you can do sets
and gets via Node.js as well
so let's understand
Redis as a queue
let's build a system like this
okay
a browser sends a request
to a primary backend
backend puts it in a queue
workers pick it from a queue
so we have to write the code to
## [50:30]
number one
this code right here
a primary backend in Express
number two
we have to write worker code
that's it
we can send the request
from Postman
we don't need to write
any client site code
but we have to write
two Node.js servers
a primary backend
that pushes to a Redis queue
sorry
a Node.js worker
that pulls from the Redis queue
and processes the thing
Redis has a queue
you can also push to a topic
or queue on Redis
and other processes
can pop from it
that is what we want right
we want one process to push
other processes to pop
good example of this is
lead code submissions
that we need processed
asynchronously
let's understand
how you can push
and pop using CLI
## [51:00]
once we understand this
in the next slide
we will actually build this
and write some Express code
and Node.js code over here
the way to push
to a queue
in Redis
is this
we have the queue called problems
I am going to push
let's say one over here
of course you wouldn't push one
when the user comes
and gives you all of these things
you will most probably
put all of this data in the queue
because you want the final worker
to know
problem ID 1
code this has been submitted
by this user
so on and so forth
so it won't be as simple as this
but just to start
let's understand
what L push means
what does L mean over here
push I understand
what is L
it means push from
## [51:30]
the left side
as you push more and more things
they get put here
on the left side
we should use R push
I want first thing to be pushed here
then second thing to be pushed here
it doesn't matter
the main point is
if you are pushing from one side
you need to pop from the other side
if you are pushing from the left
make sure you pop from the right
yeah
otherwise it will become a stack
so if you do an L push
make sure you are doing an R pop
if you are doing an L push
and you do an L pop
you have a stack
you don't have a queue
because you know
if I push something to the
this is my queue
and if I am pushing from the left
first thing I pushed is 1
and then second thing I pushed from the left is 2
and the third thing I pushed from the left is 3
where should I pop from
should I do an L pop
## [52:00]
no
I should do an R pop
I want 1 to be picked up first
then 2
and then 3
so this always gets confusing
if you want to create a queue
if you are pushing via L
pushing from the left
pop from the right
if you are pushing from the right
pop from the left
and if you want to create a stack
then L push and then L pop
let's see this in action
forget the database
forget setting data
it's a different
that doesn't conflict with this
this is queues
push two problems
one
one is a very weird
you know
payload
to put over here
what should we ideally put
something like this
like a JSON object that says
you know
problem ID
1 comma
you know
user ID
## [52:30]
2 comma
so on and so forth
a bunch of data here
this is what you should ideally push
even though this looks like an object
it's actually a string
the Node.js process
will be able to parse it as JSON later on
but
Redis doesn't support
JSON
you have to store a string
so we have you know
JSON.stringified string
I have pushed it twice
how can I pop
now what will pop in the real world
the worker will pop
but you know
just to try out here
if I do an L pop
sorry
L push that to R pop
problems
what am I missing
oh sorry
I exited out of the CLI
R pop
## [53:00]
problems
I get one first
one was the first thing I pushed
one is the first thing I popped
very similar to what I showed here
in Excel later
if one was the first thing that got pushed
one was the first thing that should have gotten popped
what was the second thing I pushed
this thing right here
if I do an R pop problems again
I see the problem ID is over here
which means
and if I do it again what happens
it says mail
the queue is empty
this is how you push and pop
do we understand push and pop via CLI
if we do then you know
we can move on to the Node.js code
there's one more thing
called BL push
sorry BL pop
but if you understand this only then you should move to that
we do understand this
the last thing I said is blocking pop
## [53:30]
the last thing I said is blocking pop
to the end of the day
the last thing I said is blocking pop
to the end of the day
the last thing I said is blocking pop
to the end of the day
the last thing I said is blocking pop
to the end of the day
## [54:00]
the last thing I said is blocking pop
to the end of the day
the last thing I said is blocking pop
to the end of the day
the last thing I said is blocking pop
to the end of the day
the last thing I said is blocking pop
to the end of the day
the last thing I said is blocking pop
to the end of the day
the last thing I said is blocking pop
the end of the day
the last thing I said is blocking pop
the end of the day
the last thing I said is blocking pop
the end of the day
a lot of times you want CR
I want to wait for when something comes here
I want to block the thread
until something comes to the problems queue
## [54:30]
so let me open another terminal here
docker ps and then you know
docker exec dash ip slash bin slash bash
and here if I do select
oh what am I doing
redis dash cli
I have two redis clients
I will produce from this one
I will subscribe on this one
I will do a blpop problems
I repeat not lpop
blocking lpop
sorry has to be rpop
my bad
blocking rpop problems
and from here I will do a
lpush 1 let's say
## [55:00]
or problems 1
if I press enter in the left terminal
oh sorry I also have to give a third argument here
I will share what this third argument is
for now let's just select 0
you will see it is blocked
it doesn't let me do anything
it is saying bro I am blocked
until someone pushes on this queue
and if I push on this queue
you will see the blocking went away
so what does brpop problem 0 do
it says bro I am going to be blocked
for an infinite time
that was 0
that's what 0 means
okay I will be blocked
for an infinite time
until someone comes and pushes something
until then I will just wait
okay what if I make this 5
it means I am going to wait for 5 seconds
## [55:30]
1, 2, 3, 4, 5
nothing happened
it exited
it said bro sorry nothing came
5 seconds passed
so usually you do 0 over here
you will do 0 in the final process
you know whenever something gets pushed
the blocking goes away
you are able to get something here
cool that is what blpop is
brpop is hoping it is straight forward
I am not going to do a poll now
let's move on to what
let's move on to implementing this
first part of
## [56:00]
let's move on to the next step
let's move on to the next step
let's move on to the next step
let's move on to the next step
let's move on to the next step
let's move on to the next step
let's move on to the next step
let's move on to the next step
let's move on to the next step
let's move on to the next step
let's move on to the next step
let's move on to the next step
let's move on to the next step
let's move on to the next step
let's move on to the next step
## [56:30]
let's move on to the next step
let's move on to the next step
let's move on to the next step
let's move on to the next step
let's move on to the next step
let's move on to the next step
let's move on to the next step
if we implement this
I think it's good for today
I don't think we'll be able to do more
what's left is pubsubs
## [57:00]
I'll cover in an offline video
we'll cover pubsubs
and then you know the code of Node.js
in pubsubs
basically the second part over here
what we're covering today
in the live class is this code
what we'll cover in the offline video
is this code right here
even though a lot of this
sorry not this code
this code
a lot of this second WebSocket part
was left as an assignment
so I had to either way do it
in an offline video
but let's first you know
talk to Redis via Node.js
let's do the same
interactions with it via CLI
via Node.js
very simple
you use
the Redis library
what is the Redis library?
what is the Express library?
let's you create HTTP servers
## [57:30]
what is the Axios library?
let's you talk to
an HTTP endpoint
what is the PG library?
let's you talk to a Postgres database
so what is the Redis library?
let's you talk to Redis database
let's write the code
just for this primary backend
that pushes on to a
queue
let's not worry about
the worker code today
I'll just create an offline video
for it soon
okay
even though it's right here
so you can copy it
alright
so ideally you should create
two folders
let's just do it
let's just do both of them
let's write the primary backend
let's write the worker code
and you know
let's try to publish here
subscribe
push to the queue
pop from the queue
and see if it works or not
create an empty folder
and inside this
create two another folders
I repeat
## [58:00]
single empty Node.js folder
inside which you create
two folders
one called Express server
one called worker
let me do a poll
because this is a very simple code
do you want me to just
I already have the code locally
should I just explain the code
yes or no
if you select no
then we will write the code together
but should I just explain the code
yes or no
if you select no
then I will write the code
from scratch with you
yes
I'm very close competition here
it's almost a 50-50
so we can write it
it's a 50-50
okay
create an empty folder
inside which you create
two other empty folders
I will do it fast though
so
what did I say
let me exit out from everywhere
## [58:30]
you can exit out from the CLI
you don't need it anymore
we will be now interacting
via the Node.js process
create an empty folder
call it week 19
you know
lead code clone
or whatever you want to call it
## [59:00]
...and here create a new function.
## [59:30]
And here create two folders, call one worker, call one express-backend.
Open this in Visual Studio Code.
You can call them like something else as well, the name doesn't really matter.
Alright, going to give you guys maybe 15 seconds, create two empty folders, nothing too fancy,
very simple stuff.
Two empty folders that you know, don't have anything, open it in Visual Studio Code.
## [60:00]
Ten more seconds, then I'll proceed.
Alright, next up what do you do?
You initialize empty package.jsons, tsconfig.jsons.
Done many times, not going to repeat it.
I'm going to go to the first folder called express backend and run these two commands, npm-init-y, npx-tsc-init.
I'm going to go to the other folder, run the same two commands, npm-init-y, npx-tsc-init.
I'm going to go to the other folder, run the same two commands, npm-init-y, npx-tsc-init.
## [60:30]
If this doesn't work for you.
If this doesn't work for you.
You can copy over tsconfig.json from you know, a random project on 100x devs cohort to GitHub.
You'll find the typescript project.
Just copy over tsconfig from there.
If npx-tsc-init doesn't work for you.
What is the next thing we do?
We go to tsconfig, we change the rootdir to source, src.
We change the outdir to dist.
Done this many times.
Hoping it straight forward.
Going to wait for 10 more seconds.
What did I do?
These were the two commands I ran in both the folders.
Now both the folders have package.json and tsconfig.json.
And I change the rootdir and outdir.
Here we go to 10 more seconds.
What did I do?
These were the two commands I ran in both the folders.
Now both the folders have package.json and tsconfig.json.
And I change the rootdir and outdir.
Here we go to 10 more seconds.
What did I do?
These were the two commands I ran in both the folders.
Now both the folders have package.json and tsconfig.json.
## [61:00]
Here also.
What's the next step?
Create source slash index.ts and both the places.
Source, index.ts, source, index.ts.
All the steps are present here as well.
Do these two things and then you know, maybe ignore this and this for now.
## [61:30]
Just create a source slash index.ts in both the folders.
Going to wait for 20 seconds and then I will proceed.
This is what my folder structure looks like right now.
Yours should look the same as well.
If you want, feel free to, you know, install these dependencies as well.
Make sure you're installing the right dependencies in the right folder.
Express server.
Only this one needs express.
This guy does not need express.
So make sure only here you're installing express.
Five more seconds.
## [62:00]
All right.
Now let's install the dependencies.
The worker needs a single dependency.
What does the worker need to do?
It just needs to pull something from Redis and you know, do a fake processing on it.
We are not writing the code to actually run the end user's code.
That will come once we reach Kubernetes.
We're not writing the code to actually run the end user's code.
We are just writing the code to pick and then maybe, you know, run a fake timer of one
second processing code and then sending back accepted to the user.
So this only needs one dependency, the Redis client.
So in the worker, all you have to do is NPM install Redis.
But the primary backend needs to do two things.
Expose an HTTP endpoint, which means it needs express.
## [62:30]
And also needs to push to a queue, which means it needs Redis.
So on the express backend, NPM install express, add types, slash express and Redis.
Cool.
Now comes the part to write code.
This guy needs to have a single endpoint.
You can also copy this code.
I'm going to write it from scratch.
Import express from express and import create client from Redis.
This create client lets you, well, as the name suggests, once client equal to create a Redis client.
## [63:00]
And then, you know, on this client, you can call client dot, what was it?
L push or L pop.
So it's pretty much that easy.
You just have to create a client.
There's one thing I'm missing.
You also have to do a client dot connect over here.
Ideally, you should await this as well.
You cannot await on, you know, the global thread over here.
If you look at the final code over here, that's a little more cleaner.
If you look at the final code over here, we have a start server function.
Inside which we first await client dot connect.
Make sure the Redis client has actually connected.
And then we listen on the express code.
## [63:30]
So this is the right way to start the express server.
First, make sure you are actually connected to Redis.
Otherwise someone might send a request and you might not be connected to Redis itself.
So, you know, it will become a problem.
So this is the right way to do it.
I'm just going to, you know, bring it right now.
And, you know, hope the client dot connect happens before a request comes from the user
on the app dot post submit.
Let me write the rest of the code.
Const app equal to express app dot use express dot JSON.
And then app dot get or whatever, sorry, post slash submit const, you know, whatever problem
## [64:00]
ID, user ID, and code, maybe language, you know, all these things.
And what do I have to do?
Ideally, I should push this to a database.
So I should do, you know, Pisma dot submission dot create.
create.
## [64:30]
Thank you.
## [65:00]
I don't have any Prisma schema yet, which is why I'm not doing it, but ideally you should
store it in a database as well.
And what else do we have to do?
Client.lpush
Submissions
Client.lpush
## [65:30]
to the Submissions Queue. What does the first argument mean here?
The first argument is, I'll close that.
The first argument is, you know, whenever you're doing a
push, if you remember from a few seconds ago, whenever we were doing a push, I did a
lpush problems, and then I gave it, you know, some object, ID, one, so on and so forth.
So this problems, the name of the queue is the first sort of argument.
The second argument is all the payload. I've taken all the payload from the user, dumped
it over here.
That is all that you have to do.
S.JSON
Message
Submission Receipt.
## [66:00]
This guy is publishing to the queue.
We haven't written any worker code. No one is consuming from the queue, but at least, you
know, publishing side is done.
How can I confirm if it is working?
Now, if this code has less than 18 lines of code, if you look at this code, it's slightly
more, because it has, you know, the start server logic to make sure the client connects first.
This also looks very fancy the way I've extracted it, but you know, it's pretty much very similar code.
The way to make sure it works, is I will do a
psc-v to actually compile my TypeScript code into JavaScript. You can also copy this code, paste it here, and compile it, because both the codes do the same thing.
and then node.disk/index.js2 actually starts the express server. How is it starting, considering I haven't done an app.listen.
## [66:30]
App.listen 3000.
Yeah, I forgot that.
psc-v.
Now I'm listening on port 3000. Let me try to send a /submit via postman.
You should send a, you know, whatever. If you've copied this, then submit is the same, but the arguments are a little different.
So make sure you send the right arguments. They're actually pretty similar only.
All right, local.disk/submit. Yeah, pretty similar-ish arguments. I think user ID is one thing that's missing here.
Send, and it says Submission Receive, which means what? Control reached here, which means what?
## [67:00]
Most probably this has succeeded. This is an asynchronous operation. You should ideally await it, or, you know, this will probably have a callback at the end.
I'm sure there's a way to, you know, await it.
I'll push.
Type of the, what is the, putting by default?
Uh, see, do we have something here? Wait, you can await it, right? Oh, okay. I was not able to await it because, async, there you go.
So you ideally should await it. I mean, if you don't await it, then it might happen to nothing reached the queue. You still send the user, you know, this thing.
So you should ideally await it. You should ideally, ideally, put this in a tie-catch. Yeah, only if it succeeded, should you send the user this.
## [67:30]
Else you should send the user. Submission failed for whatever reason.
Failed.
So you can make it as fancy as you want, or, you know, whatever. Catch.
But yeah, if I restart it, compile, no differences, go to postman and send data.
Let's say submission received. Question is, is it actually pushing something to the submissions queue?
How can I check?
How can I check?
Okay, anytime, anytime
the endpoint is being hit by postman, something is reaching the queue.
## [68:00]
How can I confirm this?
I'll just go to my terminal, do a
docker exec.
do a
redis dash cli, do a
rpop submissions, because submissions was the
key of my
when I was doing an L push, where was I pushing?
To submissions. So where am I popping from? rpop submissions.
And I see problem ID 1, user ID 1,
code something, language something.
Pop again, I see it again. If I do a, let me clear the queue.
## [68:30]
Now let me do a
brpop. Okay, I will remain blocked
until something comes over here.
brpop submissions
0.
As you can see, it is blocked. And it will remain blocked until
I send the request from postman. So it is blocked right now, as you can see.
This is, you know, not exit out. If I send the request,
you will see the submission came over here. So
we are able to populate the redis queue correctly. We have confirmed this.
The worker logic is pending. But do we understand this part?
Sending data to the redis queue. I'm assuming it's pretty straightforward actually.
## [69:00]
Great.
So let's write the worker code. What is the worker code?
What is the worker code? It's as simple as going to
worker, doing an NPM install of, you know, redis,
opening worker/index.ts. And what does this guy need to do?
It also needs to create a client from redis. That is the first thing this guy also needs to do.
But after it has created a client and after it has connected, what does it have to do?
It needs to infinitely keep hitting, you know, keep doing something again, again, again, again, again, again, again.
Until pretty much infinity, until you stop the process. It needs to keep blocking and waiting for other people.
## [69:30]
What do these workers do? When you start these workers, they are just polling the queue.
Do you have something? Do you have something? Do you have something?
Do you have something? Give it to me. I will run it.
And then, you know, whatever. Do things afterwards. Send it to a pub/sub.
But, you know, they infinitely need to keep polling the queue, which is why you can put a while one here.
Infinite for loop doesn't matter.
And do, you know, here you should probably want to await the client.connect because, you know,
the while loop will initially, immediately do a, you know, client.rpop
submissions and you don't want that.
I think I can just await this as well.
const response equal to await client.rpop this.
I just need to put it in an async function
## [70:00]
because I'm doing a bunch of await calls over here and I can do this here and I can call it main.
I've done a few things here. Nothing too complicated.
I just called the main function, which is asynchronous,
inside which I first awaited my client.connecthoji.
Let me first connect to the Redis client.
Once I do, then I'm just getting the response.
Then I can, you know, here I will actually run the user's code.
We don't have any of that logic yet.
We haven't, we're not writing the logic.
Even though it's very simple, you can do a Docker exec over here.
You know, if you want to build a janky version of it, just run the user's code in a Docker container.
We're not going to do it.
But yeah, we'll just do a, you know, await new promise, resolve set time out.
## [70:30]
Akhirath, what does this line do?
You have introduced a very weird line.
It just, you know, awaits for one second.
How Akhirath, what does it say?
It says await a new promise, which will be resolved after one second.
It's a very complicated syntax, put it in chat.gpt.
It will tell you how it does it.
But this is similar to simulating an expensive operation, similar to awaiting or something that's
taking more than one second.
Awaiting on it, not blocking on it.
Your thread isn't blocked here.
Still do other things.
There is nothing else in this application.
It's just doing this, you know, it will just await, but you get the idea.
We're just simulating, running the user's code.
## [71:00]
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
## [71:30]
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
## [72:00]
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
## [72:30]
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
There is nothing else in this application.
Then, you know, process submission, which here, you know.
Yeah, it just does the same thing.
Extracts the data from the...
Yeah, you can probably also, you know, console.log response
to actually see the thing that was put in the queue.
The thing that was actually put in the queue.
Let's log that over here to see what it looks like.
Cool.
Let's compile the worker code.
## [73:00]
Let's run it twice.
I repeat.
I'm going to run the worker maybe more than twice.
Let me run it four times.
Because in the real world, you will have multiple workers.
Because your website could have 100 users.
So let me open the terminal.
Let me split it into four windows.
And let me go to this worker folder and run four workers.
CD, node, disk/index.js.
Run the same thing here.
Node, disk/index.js.
I'm starting four workers on my machine.
And now all four of them are waiting.
Okay, when will something come in the queue?
Let me put something in the queue.
## [73:30]
How can I do that?
I will start the express backend as well.
Node, disk/index.js.
And I will start sending postman requests.
So let me put this on the left.
The four workers.
Let me put postman on the right.
Let me start sending requests.
As you can see, they are getting picked up by random workers
as time goes by.
And they are processing all the submissions.
What if all the workers are down?
What if all the workers are down?
It is fine.
They will keep piling up in a queue.
And as you can see,
more and more people are sending submissions.
It's fine.
They are waiting.
Your workers are down.
But you can always bring back up workers.
And they'll start processing the code again.
So that is the benefit of, you know,
such an asynchronous system.
## [74:00]
If the workers are ever down,
you can just bring them back up.
They'll start pulling from the queue.
I can keep resending.
These guys can keep resending.
That is how you build the first part of what we're building today.
Which was this architecture right here.
What is left to be built?
This architecture right here.
I will cover in an offline video.
Both.
What is a Pub/Sub
and how a worker can publish to a Pub/Sub to a WebSocket server.
You know, pull it from there.
All right.
I think that'll be it guys.
I will do a poll.
Did you guys understand everything?
And then we will open it up for questions.
## [74:30]
Great.
All right.
Going to open chat.
Feel free to drop off.
The class has obviously ended.
Thank you everyone for joining.
And if you have no questions,
I'll see you guys.
Maybe next week.
Because next week might be a holiday.
We'll do a poll.
And if people want to break before 1-200,
we'll do a holiday.
All right.
Questions, questions, questions, questions, questions.
Let me.
Oh my God.
So my question stop.
Okay.
Recap, please.
Let me do a quick recap.
Won't do a very deep recap.
Because, you know,
I'm presuming that is pretty simple.
What we learned today was
queues,
publisher, subscribers,
and Redis.
## [75:00]
Why did we introduce Redis?
Redis lets you create queues.
And Redis also lets you create pub subs.
Question is,
what are queues and what are pub subs?
Queues,
as the name suggests,
is a queue
where one Node.js,
or Golang,
or Rust process
can push something to a queue.
And another,
again,
Node.js,
Golang,
doesn't matter.
Any process can pick things from here.
This message queue architecture
is very popular
when you're building a system like lead code.
Akirat, why is it popular in lead code?
Because in lead code,
you're letting the end users
run an expensive operation on your compute.
What is compute Akirat?
Your machines.
## [75:30]
You're letting the end user run a C++ code
on your worker.
When you do that,
you want to make sure
you don't run it on your primary backend.
You also want to make sure
that I only have limited workers,
three, four workers.
If a lot of people send me data,
I can't simply tell the workers,
do this, do this, do this, do this, do this.
I can only push it to the queue
and hope
the workers will auto scale eventually.
If the queue is very long,
they will become 20 workers
and pick up and start to process them.
That is why one use case of using message queues.
What is the other thing we learned?
Pub sums.
What if a worker
that has processed the user's code,
what if they want to send the end user?
## [76:00]
There you go.
Your submission was accepted or rejected.
How can they do that?
The worker cannot directly connect to the browser.
The worker is very protected somewhere.
When we run this,
I might be buying three machines
and running the workers there.
Why would I rent a worker on AWS
when I know it needs to run all day
and three are good enough.
So this thing can't directly connect to the browser
is the point.
These might be running in someone's home.
These might not necessarily be running
on an AWS machine.
So what these guys can do is
they can publish to a Pub/Sub
which is running on the internet,
running on EC2.
If I please tell user ID 1,
if something has happened
and the WebSocket server
that is connected to user 1
in case the user is on the website.
## [76:30]
If the user is not on the website, great.
But if the user is on the website
or more specifically,
if the user is waiting
on this page
after submitting KR,
what was my response?
Was it accepted or rejected?
I'm waiting.
Then the user has a persistent connection
to WebSocket server.
The worker can tell the WebSocket server
via a Pub/Sub
here, user ID 1 go,
send this thing.
That is the general architecture
that we learned today.
We just learned a little bit of
implementation of this as well.
Can we implement
Redis push in Next.js as well?
Want to optimize my API project?
You can.
As long as
you are doing it on the server.
Just don't do it
## [77:00]
in a client component.
It will not work.
But if you're doing a server component,
you'll be fine.
What is Q equal to messaging queue?
That is a good question.
I'm being very cautious.
What is a messaging queue versus queue?
You have been very cautious
of saying the word queue
and messaging queue.
Message queue versus message broker.
I would assume queues
and message queues
can be used interchangeably.
Message queues and message brokers
are different things.
But I think queues and messaging queues
can be used interchangeably.
Could I be wrong?
Yes.
So please Google this.
Don't take my word on it.
All workers are taking all the items in the queue.
Right?
Only one should take it.
Right?
## [77:30]
No.
Not everyone is not taking it.
Only one is taking one item.
If you look at the code.
If one worker will pop,
then the other will pop a different one.
Let me open the terminal.
I have three running.
I have three workers running over here.
Let me restart the three workers.
I have three workers running.
Let's run two workers.
I have two workers running.
If I go to postman and send,
only one picked it up.
Both of them did not pick it up.
If I send again,
only one picked it up.
Both of them did not pick it up.
So the code makes sure
only one is picking it up at one time.
Does this worker try to pick up the work?
## [78:00]
Yeah.
So it's similar to this.
Okay.
It's similar to if I open two terminals
and in both of them I run,
you know,
VR pop submissions,
then VR pop submissions.
Then, you know,
whichever one got there first
will be able to snag the item from the queue
and the other one will still have to wait.
So, you know,
that's what's happening.
Both of them are going to get the same item.
Topic later.
Question one notion.
Does multi not answer that?
If autoscale the fourth worker with the third,
a lot of people are asking the same question.
The answer is Redis will make sure
only one item is able to,
or one worker is able to pop.
As long as one pops it,
the other one will not get the same thing.
## [78:30]
If I auto answer that,
answer that,
all work answer that.
Can we implement to answer that?
Okay.
Same question again.
Worker code repeat.
I will go through worker code.
One more time.
Are there limits of Redis cache to store data?
There should be.
I'm sure there's a limit.
Redis except limits.
Redis can handle up to 2 to the power 32 keys
and was tested in practice to handle
at least 250 million keys.
For instance,
every hash list can store up to these many elements.
So your answer is right there.
You should learn to Google by the way.
## [79:00]
Most things you ask me,
I don't know the answer.
I will Google in front of you.
Can we implement this Redis?
Okay.
Answer that.
Answer that.
Answer that.
Worker code repeat.
I will repeat worker code.
Let me answer all the questions and I will do it.
Trying to answer questions only related to the class.
Why Redis Q?
Like why can't we get Q away from C++?
DSA problems.
Dude question.
Question bhai is asking.
Okay.
Harkirat.
Why have you done this?
Very bad.
We come from the DSA world.
Why are you doing this?
This is an EC2 machine where you are running a Node.js process.
## [79:30]
And this is pushing to a queue in a different EC2 machine.
Or maybe the same one doesn't matter.
But you know a different process it is pushing to.
Why do you not create a queue like we do in a C++ process?
The queue in a C++ process is in memory.
It is a variable in your Node.js process where queue equal to empty queue.
How will another Node.js process that's running someplace else get access to this queue?
It cannot.
It's in memory over here.
I mean it can technically but it can't.
A different machine though it cannot.
That is why you have a second process whose job is to maintain a queue.
## [80:00]
So that this guy can pull things from here.
If you put it in memory like you do in C++ when you are doing algorithmic problems.
Other processes don't have access to it.
When you are solving C++ problems you have a single process.
When you are doing a lead code problem you have a single C++ process.
You don't need another C++ worker process to get access to this queue.
But here we do.
So you cannot store it in memory.
You store it someplace else.
More specifically in a messaging queue.
That hopefully answers your question.
Worker code repeat a lot of people.
One person was saying again and again.
I don't know.
One of the two.
## [80:30]
So let me do that.
Let me repeat the worker code one more time.
As you can see thankfully not a lot of lines of code.
We create the client.
Actually okay I get why it might be charging.
Let me see if I can make it slightly better.
I cannot.
I can make it better like this.
There you go.
This is as good as it gets.
I just call a main function.
And inside that I run all of this logic.
Harkeerath why?
Why can't you do this?
I cannot do this because you cannot have an await at the top level.
And hence I just copied all of this logic.
Put it in a main function.
And then called the main function over here.
I create a client.
A redis connection.
## [81:00]
I connect to it.
And then I infinitely run a loop.
Okay bhai is there any response?
And as soon as I get a response I just log it for now.
Eventually I should actually execute it.
I wait for one second.
If you don't understand this.
Where do you move this guy?
It doesn't matter.
Eventually you'll have some you know.
Docker orchestration here.
And then you log something on screen.
So that is the worker code.
It's actually pretty straight forward.
Chat went away somewhere.
Okay.
Let me open chat one more time guys.
Oh there were a few Notion docs also.
I will look at them.
I'll be very soon.
Any more questions?
A lot of questions.
Where do we integrate redis with Docker volumes?
Then will the data be lost if something went on?
## [81:30]
No.
If you integrate redis volumes as long as you're.
As long as you're mounting the place where you know the.
Append only log is stored.
You'll be fine.
You can most probably 90% you can.
Persist data.
If you have the volume out to the right place.
What do I mean by the right place?
The place that has a snapshot stored.
As long as you have volume mounted there.
You'll be fine.
How does.
How brp makes sure that only one worker will pop the task?
Do you remember when I said redis is single thread?
What does that mean?
That means wherever redis is running.
If this is my Mac machine where I'm running redis currently on you know.
Inside Docker.
This is running on a single core.
## [82:00]
So if two people do a br pop.
I also want to do.
I also want to do.
Redis can only process one at a time.
It is not running on multiple cores.
It will first try to process this.
And if it returns this guy something.
Second I will not get it.
It is not.
It cannot.
Parallely handle both of these requests.
It runs on a single thread.
Which is why.
Oh am I sharing my screen?
I am not.
I was saying.
If this is my Mac machine and I'm running redis over here.
And there are two people who have done br pop.
And br pop.
Then.
Both of these people.
Redis cannot process both of these requests together.
## [82:30]
It's probably catering to this.
And then catering to this.
And then catering to this.
Flipping between them.
And when it gets some item.
If something gets pushed.
It will just send it to one of them.
It cannot parallely handle both the requests.
It is running on a single thread.
Run sequence.
Redis under a single thread.
It will be slow slow.
No.
Thankfully even though redis under a single thread.
It is incredibly fast.
As fast as it can get.
You know.
That's never a problem.
My chat went away.
I have to keep stop sharing.
Okay.
Chat app project.
Looks pretty good.
What will happen.
After we pop.
Our worker goes down.
That's a problem.
That's a good question.
So there you do acknowledgements.
A lot of things.
## [83:00]
That is a very good question.
The question is.
I missed this.
Okay.
What if you pop.
And then this goes down.
You were not able to process.
You popped it from the queue.
The queue became empty.
And then you weren't able to.
You know.
Actually solve the problem.
Or you know.
Actually.
The first submission.
Because the node.js process went out.
You can add an acknowledgement.
To a queue.
I'm pretty sure that redis lets you.
Redis.
Queue.
Ac.
Pub.
Ac.
Ac.
Ac.
## [83:30]
There is a way to do this.
I think there is a way like.
In redis to do this.
By default.
If not.
You can implement it yourself as well.
But you know.
But here's how you can implement it.
From first principles.
Even though I think.
There is a way to do it in redis.
I'm happy to do it.
Google after the class.
And let you know.
Hmm.
What can you do?
I mean.
I have a few ideas in my head.
But all of them will have.
One case where it will break.
Basically.
If this question was asked in a session.
In an interview.
I would have failed.
This is your queue.
And.
In this queue.
There is a node JS process.
That is picking from that queue.
It can be like.
## [84:00]
Bro.
I will take something.
I will take something from this queue.
But if I don't respond back.
In the next five seconds.
I repeat.
If I don't tell you back.
In the next five seconds.
I am done.
Your process is done.
Then please push this.
Again to the queue.
If you can have some sort of.
Acknowledgement.
On every item.
Whoever is picking it.
It's their responsibility.
To acknowledge back.
In five seconds.
Either the assumption was done.
Or.
If they don't acknowledge back.
Then the queue can assume.
It failed.
And add it back to the queue.
Or make sure.
Mark this as not processed.
So that someone else can pick it.
Question is.
## [84:30]
How can you do it?
I thought.
You can easily do it.
Because some argument.
To be a popular accent.
While you are popping.
You know.
In the end.
You will do a BR.
Not exactly this.
But you have a faint memory.
That you can do this.
Does someone already know this?
I am sure someone in chat.
Already knows this.
No one knows this.
Cool.
No one knows this.
I will answer this question.
I will forget this question.
But.
What was it?
How to do acts in.
Queues in Redis.
Alright.
Cool.
That's a good question.
## [85:00]
Good.
Let me look at.
The notion docs.
Not loading.
Loading.
Why web sockets.
Can be.
Be in.
Both asynchronous.
And synchronous.
Depends on your definition.
Of asynchronous.
And synchronous.
If your definition.
Of asynchronous.
Is here.
I will send.
And the.
I will send.
And the.
Asynchronous.
Is here.
I will send.
And the other person.
Might pick the thing.
In their own time.
Then it is not asynchronous.
When you send data.
Via web sockets.
You send it.
## [85:30]
Immediately.
So.
That is what makes it synchronous.
But what makes it asynchronous.
If you say.
Que the definition.
Of asynchronous.
Is.
Que whenever I am sending data.
I don't worry.
About an acknowledgement.
Whenever I am sending data.
Over web sockets.
I don't worry.
Que bhai.
So.
The question.
It gets down to.
You know.
What is the definition of asynchronous.
And the answer is.
Web sockets.
You know.
At least.
I think if you read.
Online.
Everywhere.
It will tell you.
Asynchronous.
Because you don't worry.
About the response.
Send it to the other side.
## [86:00]
The other side.
Takes care of it.
Redis.
And then update.
Postgres.
What if backend.
Sends a request.
To redis.
And redis.
Gets refreshed.
Before the.
Put operation in postgres.
Suppose we.
Clear redis.
And then update.
Postgres.
Okay.
What if backend.
Sends a request.
Refreshed.
What does.
Refreshed mean.
It gets cleared.
Because if it gets cleared.
You are fine.
Redis is cleared.
Redis has no data.
And.
You are saying.
If the backend request.
## [86:30]
Came to update.
Something.
And you send a request.
From here.
Redis refreshed.
What does.
Refreshing mean.
If refreshing.
Means the data.
Got cleared here.
Then you are fine.
Because whenever.
The next.
Get request comes.
You will not find it.
In redis.
And find the latest.
If you mean.
When you say.
Refreshed.
It went down.
Then the answer for you.
Is.
I told you.
Whenever you are hitting.
The backend.
You will first.
Try to clear redis.
If this fails.
You will tell the end user.
Your request has failed.
You cannot add a track.
## [87:00]
Only when the first.
When you put data.
Here.
When you put data.
In both the places.
Is when if one of them.
Fails.
You will have a problem.
Hopefully that's clear.
How does express.
Yes.
Backend service.
Pushing to redis queue.
We haven't provided.
Any url.
Oh yeah.
Good question.
Client.
You know.
There you go.
Something like this.
In our case.
It just picks the default url.
And you know.
Connects to localhost.
But you.
If you ever get.
You know.
A cloud redis url.
If you go to.
Console.avian.io.
You can you know.
## [87:30]
Buy a free.
Or you can get a free.
Create service.
Create redis.
There you go.
And you get one for free.
There's a way to just pass that argument here.
And then you're good to go.
Might not be this.
Might be you know.
Something like.
More complex.
Yeah.
User name.
Whatever my.
User name over here is.
Let me preview it.
You know.
Default.
You get the idea.
You can you know.
Pass all of these here.
And then you know.
That is how.
Your client will connect to.
This cloud.
Redis instance.
Good question.
What if we run.
Mongo container one.
## [88:00]
And bind it to the same volume.
For project one.
And run.
Mongo container two.
With the same volume.
Config for project three.
Do you mean.
What if.
I start one.
Mongo container.
By the same volume.
Path for project one.
Okay.
And then.
Mongo container two.
The same volume.
Config for project three.
Do you mean.
What if.
I start two.
Mongo containers.
Mounted to the.
Mounted data directly there.
To the same volume.
And the question is that.
The answer is.
If you.
The first container.
You put data.
It will appear in the second.
## [88:30]
So on and so forth.
Before start teaching.
Just cross.
Check layout.
It always gets fixed.
Cool.
I refresh the page.
I don't see any changes.
Oh no.
I see much changes.
Awesome.
I use.
Postman.
Why can't see it.
In redis CLI.
It just means.
You're doing a problems here.
You're.
Popping problems.
Are you sure.
You're pushing to problems as well.
When you do a.
L push.
Are you pushing to problems.
Or are you pushing to submissions.
That might be the only thing.
Other than that.
If you still see a problem.
Log this response.
See what the response is.
## [89:00]
Debug from there.
This one.
I'm not able to start.
I've started this.
Oh there you go.
We use queues.
To have processes in queue.
Whenever the worker is free.
It will pick up the task from the queue.
Redis is for caching data.
To make systems optimal.
Does not make it useful.
So it does not make.
Not so useful requests.
It does not duplicate requests.
It does not make.
This is your Postgres.
So it doesn't overwhelm.
Your database with reads.
If you want to you know.
Cache some of these reads.
In redis.
It's not.
Useless.
Information.
It's just.
Yeah.
Protecting your database.
With you know.
## [89:30]
A lot of reads.
And redis has also.
Queues thingy.
Which will save multiple income requests.
And process them accordingly.
Those are the queues.
Yeah.
Can you elaborate on this.
Whenever client on website.
Makes a get request.
Primary backend.
Will make a request.
To the database.
And send it to the user.
Push that data.
So whenever I make.
The same request.
And DB did not change.
It will get go from redis.
Whenever the client on website.
Makes a get request.
A get request.
Primary backend.
Will make a database correct.
And send it to the user.
And also push it to the.
Redis correct.
So when I make the same request.
And DB did not change.
It will get from redis.
## [90:00]
Yes.
But you usually add an expiry.
You make sure.
This data is cached for 10 minutes.
Or.
You write your code really well.
So that whenever.
There's an update happening.
You clear redis as well.
But ideally.
You just add expiries.
It's fine if one request.
Goes to the table every 20 minutes.
SQS.
Simple queuing surface.
Is the same as a redis queue.
Redis provides you a database.
Redis provides you a pub.
Sub.
More things it provides you.
SQS is simply a queue.
SNS is similar to.
Messaging queuing.
SNS.
Even though I have not used it.
My guess is.
It's more similar to a pub.
It is a notification system.
SQS.
Simple queuing system.
## [90:30]
SNS.
I have not used it.
But 90%.
99% so it's this.
Simple.
Notification system.
This is used for maintaining a.
Queue.
This is used for.
There will be a notification system.
I will notify on a topic.
Even though again.
I haven't used this.
Don't quote me on this.
Do google this.
If this does the same thing.
But my guess is it does.
I will put something on a topic.
And then you know.
Other processes can.
Consume.
More similar to a queue.
Both of these we are discussing.
Right now.
Alright.
Cool.
Let's do one more guys.
And then we call it.
## [91:00]
Simulating lead code.
Bit was great.
With respect to materialize your question.
We don't always regate materialize your question.
Can be.
Upsorted.
Upend only.
Okay.
That makes sense.
That makes sense.
Don't get me wrong.
I would.
I would love to understand.
Redis more work.
But I'm trying to understand.
If the effort is worth it.
Now even I'm trying to understand.
If the effort is worth it.
If you are telling me.
When you create a materialized view.
You can.
You know.
I'm hearing this for the first time.
You can only update.
You know.
Some.
The updated views.
## [91:30]
Rows.
Can be updated in the materialized view.
Would I use it?
How does a materialize view help?
Now that I'm totally.
Back to square one.
How does.
Yes.
It's not hitting the main database.
You're getting data from.
A view.
Currently.
We are using redis network.
To save.
Total counts of get resources.
I'm trying to understand.
If you should use it.
For other getting points.
Or use materialize views.
This is an interesting.
Redis caching.
Let's see.
I'm sure someone has.
Had this.
Problem.
This is a good question.
Because.
When I use redis.
Instead of postgres materialize views.
There you go.
## [92:00]
We have something.
If I wanted to.
Relive.
Relive.
Relive.
Relive.
Relive.
Load on my database server.
Easier to scale redis.
Than to scale out.
RDBMS.
This is what I was seeing as well.
It's still in your database.
Even though it's a materialized view.
Your get requests.
Are still going to a database.
Versus redis.
Now this might be too much of an optimization.
Maybe you don't need it.
If I wanted to cache something.
That isn't relational data from postgres.
So this is not a problem.
If I frequently.
If I was frequently writing this data.
Didn't need those to be asset compliant.
And I want those to be right.
To be immediately available.
Then I would use redis.
When I use redis.
Come here.
Let me also post this in chat.
So you can read it as well.
It is an interesting question.
That you know.
## [92:30]
I have never thought of.
Or someone you know.
Has asked me.
But.
Let me know what the answer is.
I'm sure the answer is there on the internet.
Oh.
Okay.
Let me know what the answer is.
I'm sure the answer is there on the internet.
Okay.
Okay.
Okay.
Okay.
I'm sure the answer is there on the internet.
Oh.
Yeah.
So yeah.
Alright.
Yeah.
Good question.
Akhil Pator.
Let me open some Notion docs here.
## [93:00]
Message.
Redis.
SMQ.
Redis.
SMQ is a.
Node.js library for queuing messages.
And processing them increasingly with consumers.
Backed by redis.
It allows scaling up your application and ease of use.
What's new?
This will probably have you know.
Some sort of acknowledgement.
Let's just see.
Producer is a producer.
Producer dot run.
Producer dot consume.
Producer is the consumer.
Consumer dot consume.
Message acknowledgement.
Once a message is received.
To acknowledge it.
You invoke the callback function without arguments.
You invoke the.
Callback function without arguments.
So this is how you can take it.
## [93:30]
Okay.
You can use this project called.
How often is this used?
Not very often.
I'm sure there's a better alternate.
I mean this doesn't look like.
It's used too much.
But yeah.
You basically need to build something like this.
Where there is.
Some acknowledgement of every message.
And if the acknowledgement doesn't happen.
It stays in the queue.
You can send someone else.
Am I sharing my screen?
Sorry.
My chat went to the other place.
Someone send this.
Redis SMQ.
Read about it.
TLDR is you know.
Whenever you create a consumer.
Whenever you have that final message handler.
That will actually do your lead code submission.
You call the callback function.
That actually you know.
Acknowledges this in the queue.
The thing was actually processed.
And if you.
## [94:00]
If callback is not called.
That means you know.
The message isn't processed.
Which means.
Someone else will pick it up.
So yeah.
This is a good find.
Now I have to stop sharing.
See the chat went somewhere else.
How is easy to machine.
Brought up automatically.
In the use case of load balancers.
We can control.
Yeah.
Just read about something called.
Autoscaling groups.
The name itself.
Autoscaling groups.
ASG is in AWS.
Very simple to implement.
Press a button.
Give it a number five.
It will start five machines.
Give it a number two.
It will downscale to two machines.
You can also do it programmatically.
When does someone subscribe.
To the Pub/Sub.
After clicking the submit button.
Or continuous connection.
## [94:30]
Depends.
Good question.
So you know.
Good question.
In lead code.
It's probably continuous.
Initially the person will be like.
Any event.
On user one.
Please send me.
But.
For a use case like this.
It will depend on.
What page you are on.
If I go to backpack.exchange.
This is not working right now.
There you go.
If I'm on this view.
Then I want to be subscribed.
To all of these messages.
And you know.
This sticker.
And so on and so forth.
Please give me these updates.
And if I'm back here.
I want to tell the server.
Please give me these updates.
So you know.
## [95:00]
That is how you move across.
You know.
You change what you subscribe to.
Based on what screen you want.
You have a single connection.
If you look at all the.
Logs over here.
You know.
If you go to the network tab.
And you know.
Go to the WebSocket stream.
Over here.
Um.
It's hard to find it.
There you go.
You go to the WebSocket stream.
You will see.
Notice the messages.
Unsubscribe to something.
Subscribe to something.
As I change the view.
I send to the backend.
I want to subscribe to.
One hour data.
Of this specific chart.
And then you know.
If I change the view from.
Go to the bottom here.
## [95:30]
And if I change the view.
From book to trades.
You will see I send.
I am subscribing.
To the trades on this market.
So you know.
You tell the WebSocket server.
I am changing.
I want subscription to this.
And now if I go back to book.
Then I will send a message that says.
Unsubscribe to this thing.
And you know.
Subscribe probably was already there.
So.
That is how you subscribe.
You know.
You can.
Based on what page you are on.
What layout you are on.
You can subscribe and unsubscribe to events.
Let me take.
Motion lock.
Here.
Worker snippet this.
## [96:00]
Worker connected to Redis.
It is processing it.
Isn't it?
Oh.
So what is happening is.
You are pushing.
And then the Node.js code is popping it.
So you are not getting the time.
To see it in the CLI.
The other worker is getting.
Stop your worker.
If you stop this worker of yours.
Then you will see it here.
You push.
And your worker pops it.
So you are not able to pop it here.
You are doing an RPOP.
It is not as fast as a BRPOP.
BRPOP is waiting.
As soon as you push my customer.
This guy picks it up.
So your RPOP will not return you anything.
Until.
You stop this process.
Or you do a BRPOP here as well.
So that you know.
This also blocks.
## [96:30]
This also blocks.
First one this guy picks.
Second one this guy will pick.
That you will call it.
I will see you guys next week.
And in some offline videos.
Oh maybe not next week.
Please don't know.
If you might.
With that let's end it.
Let's see if you question my PC.
One PC has 8GB RAM.
How many workers are running.
On my PC.
Good question.
My PC has 8GB RAM.
How many workers can I run.
Depends on what.
SLA you have given to your users.
When you go to codeforces.com.
It says.
We are only.
Whenever you submit code.
We run it on a 4GB machine.
So in your case.
You can only run 2 workers.
Whenever you are starting.
Video transcoding.
You can see the stats.
## [97:00]
On an 8GB machine.
So you can start 4 workers.
Depending on you know.
How expensive that operation is.
You can scale up the number of workers.
Or scale up the number of workers.
Cool.
Good question.
With that.
I will call you guys.
Have a good night.
Bye bye.
