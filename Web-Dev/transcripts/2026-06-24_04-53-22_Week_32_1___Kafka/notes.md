# Week 32.1 | Kafka

## [00:00]
Hi everyone, and welcome to the video on Kafka.
In this video, there are nine topics over here.
We'll first understand what is Kafka.
We'll understand some jargon you need to know
to be able to understand, so let's proceed from here.
We will start Kafka locally using our friend Docker.
We'll play with it a little bit.
Then we'll understand how we can connect
a Node.js process to it.
Start to produce events, consume events.
Then we'll break our Node.js process
into some smaller producers and consumers
to run a quick experiment.
From that experiment, we will build some intuition
for our consumer groups and partitions.
Then we'll see partitions in action.
We have some three specific use cases to discuss
## [00:30]
when it comes to partitions and consumers.
And lastly, something called the partition strategy.
This is all that we'll be discussing in Kafka.
Without any further ado, let's get right into it.
What is Kafka to begin with?
Kafka is an open source distributed events streaming platform.
The key words here are distributed and events streaming.
We have in the past seen systems like these.
If you remember, we have seen Redis queues.
What were Redis queues?
There would be a producer.
It can publish events to this queue,
and there can be multiple consumers
that can start to consume events from the queue.
## [01:00]
This is something we have seen in the past.
One way for backend systems of ours to talk to each other.
Another thing we have seen in the past are pub subs,
which means this is a publisher subscriber.
There is a producer on one side.
There are subscribers on the other side.
The subscribers can say,
I am subscribed to channel, let's say,
you know, BTC underscore ETH price,
the current price of Bitcoin.
Not a good example, but you get the idea.
BTC underscore USD,
or I am subscribed to the Ethereum price with USD.
And then a producer can publish the current price.
## [01:30]
These consumers, this guy will get all the Bitcoin updates.
This guy will get all the Ethereum updates.
These are two asynchronous systems
we have discussed in the past.
Pub subs, as well as queues.
What are we going to learn about today?
We are going to learn about an events streaming platform.
Now this isn't too far off from Redis queues.
It is very similar to Redis queues.
It gives you some extra things.
But in the end, it's a system in the middle,
where there can be a producer.
The producer can publish events to Kafka.
And then there can be various consumers
that can start to consume events from Kafka.
## [02:00]
It is closer to Redis queues.
In case of a Redis queue, this is the queue.
And one of your, you know,
let's say all of your consumers go down.
Then the queue maintains these messages, I repeat.
As the producer produces more of these events,
they stay in the queue.
And whenever your consumer comes back up,
it starts to pick these messages.
Kafka is very similar, okay?
You can publish events onto Kafka,
even if all of your consumers are, let's say, down.
That is fine.
Whenever they come back up,
they will start to consume messages from Kafka.
It is actually one of the biggest strengths of Kafka.
You can store all of these events for a really long time,
## [02:30]
based on, you know, how much space you have.
You can store, let's say,
historic data of the last one year,
and you can always replay.
I repeat, you can replay these events.
We had all these events for the last one year.
I want to again replay them to all of my consumers.
Let's say you want to, you know,
resend emails from a past.
Let's say this has all the emails
that you had to send out, I repeat.
Let's just take the example only that's present here.
If you look at the example that's present here,
the example is of a payment application,
where, let's say, you know, something like Paytm,
if you pay your friend 20 rupees,
then immediately your bank account gets debited,
that bank account gets credited,
database entry changes.
## [03:00]
But, you know, them receiving an email,
a phone message that says you have received 20 rupees,
a push notification, can happen in its own time.
It can happen in 20 seconds, 10 seconds, doesn't matter.
And hence, it makes sense to process
these events asynchronously.
Like here, why not do this directly in the node.js server?
Why can I not send email here?
Because your node.js process is already
handling a bunch of transfer requests.
Let it just do the bare minimum,
which is change the database amounts.
Everything else, all other expensive operations
should be outsourced.
Eventually, some of these guys will pick them up,
and you know, asynchronously process them.
Let's say, you know,
your email service was down for the last two days.
## [03:30]
You were picking up messages
and sending them to some email service,
like SendGrid, if you've heard of it.
What is SendGrid?
It's just, you know, it lets you send email.
It's an email API.
You hit an HTTP endpoint,
you give it some email and message,
it sends out an email button.
Let's say you are using SendGrid over here.
You are pulling a message and sending it to SendGrid,
but SendGrid is down for the last two days.
So Kafka would let you replay messages.
It would let you go back two days ago,
and all the messages since,
you can resend it to your email service.
That is one thing that Kafka lets you do.
What is distributed?
## [04:00]
Again, what was it?
A distributed event streaming platform.
Distributed means you can scale Kafka horizontally.
You can add more nodes,
if you think the throughput that you have to support,
the number of messages that you have to support,
let's say, you know, go up to,
if there's just a hundred messages a second,
it doesn't matter.
Just use, you know, a single node in your Kafka cluster.
If this goes up to a million requests,
then probably add more nodes over here,
add more brokers.
You can scale it distributely.
You can add more nodes.
You can add more Kafka processes that you can start.
The benefit of this is number one, you can scale it.
And number two, this is fault tolerant.
## [04:30]
I repeat, this is fault tolerant.
If two of these nodes go down, it's fine.
Data is replicated amongst D3.
And they will take care of it.
And they will handle the cluster
until you bring these other nodes back up.
So what is the other benefit
of being a distributed system, fault tolerance?
What is the easier benefit?
You can scale.
If you know your throughput is going higher,
just increase the number of nodes in a Kafka cluster.
What does event streaming mean?
Very similar to a Pub/Sub producing events on one side,
consuming them on the other side only.
The thing in the middle
is holding these messages for a long time.
So that if ever you want to replay these messages,
you can.
Event streaming means if you want to build a system
## [05:00]
where one process or even multiple processes
are producing events that can be consumed
by multiple consumers.
What was the example we saw here?
A payment application,
where if you send your friend 22Ps,
this event gets published onto a Kafka cluster
and three different consumer,
or more specifically consumer groups in this case,
we will discuss the difference very soon,
start to consume messages
and start to, you know, do their own thing.
This one will send them an SMS,
this one will send them an email,
this one will send them a push notification.
Let's understand some jargon before we proceed
because Kafka does come with some extra jargons.
Pub/Sub's, no, not too much jargon, right?
You have a publisher, you have a subscriber,
## [05:30]
good to go.
But Kafka expects you to know a bunch of jargons.
Number one is cluster and broker.
This I'm assuming is straightforward.
Cluster we've done in Kubernetes also.
So this probably means your cluster of machines,
if you have three machines that are currently running
Kubernetes, not Kubernetes, Kafka.
This is what you will call your Kafka cluster.
And each one of these is what is called a broker.
So what is a broker?
A single instance of yours running Kafka.
What is a cluster?
All of them together are called a cluster.
Producers and consumers are straightforward.
Producers will, you know, produce an event
## [06:00]
and let the cluster know.
Consumers will be consuming these events from the cluster.
So these three are consumers.
This is a producer.
Topics is the place where messages are being
published and subscribed.
It is similar to a channel in Redis Pub/Sub.
Whenever you're publishing, you will say,
my message is that rupees 20 have gone from Ankit to Raman.
This is the message body that you have.
But you will also be sending this message on a channel.
You have to send this to the payments channel
or the payments topic.
So that everyone that's consuming
from the payments topic consumes this.
## [06:30]
Let's say this guy is consuming from the payments topic.
This guy is consuming from some different,
you know, I don't know, random topic.
This guy is also producing on some,
consumers on some random topic.
So this message that went to the payments topic
will be received by this consumer right here.
So what is a topic?
A topic is where are you producing?
Who, which consumers do you want to send this message?
I repeat, if this is your Kafka cluster,
then you could have multiple producers.
And each producer could be producing
to the same topic or a different one.
## [07:00]
This one could be producing to,
let's say the payments topic.
This one could also be producing to the payments topic.
This one might be producing to a random topic.
And consumers may, this consumer might be like,
give me all the messages from payments.
This guy might be like, give me all the messages from payments.
This guy might be like, give me all the messages from a random.
So if there's a message that is produced,
let's say over here, can you guess where all it will go?
It will go here.
And it will go here.
Will it go here?
No, because this guy is not consuming on that topic.
## [07:30]
Now a good question you might ask is,
if a single message is produced,
is it going to be consumed by one of my consumers?
Or both of them?
I repeat, consumers have two, we have two consumers.
But how does Kafka work?
Does it expect, if a message has come on the payments topic,
does it expect it goes to one consumer?
Does it distribute load across consumers?
Or does it send it to all of them?
Basically, is it similar to a Redis queue?
Or is it similar to a Redis Pub/Sub?
## [08:00]
What happens in a Redis queue?
If this is a Redis queue,
let's say you have multiple consumers.
The reason you have multiple consumers
is to distribute load.
Here, I will pick the first message.
I will pick the second message.
I will pick the third message.
I will pick the fourth message.
When I am done, I will pick the fifth message,
so on and so forth.
They pick one message after the other.
What happens in a Pub/Sub?
I am publishing a message, send it to every subscriber.
This message is not load balanced.
It is sent to everyone on the other side.
How does Kafka do it?
That is a good question we will answer eventually.
## [08:30]
Kafka does both, basically.
If you have a producer,
it will produce onto a topic, let's say payments.
And then if you have multiple consumers, right?
They are usually given what's called a consumer group.
I repeat, they're given a consumer group,
and then inside the same consumer group,
they will load balance.
This will pick the first one.
This will pick the second one.
This will pick the third one.
But if you have a different consumer group,
which also has two consumers,
then these guys will also parallel,
pick the first one,
pick the second one,
amongst these two.
So it has a concept of consumers and consumer groups.
We will eventually get to it.
For now, the thing to know is clusters and brokers,
## [09:00]
producers, consumers, topics.
I hope you understand this much.
Last thing is an offset.
Every message that comes in,
just look at the diagram, it'll make your life easier.
Every message that comes in,
has a number associated with it,
which is called a topic.
It is sequential, goes up by one.
So the first message that comes,
will have an offset of one.
Second message will have an offset of two.
So on and so forth.
The benefit of having offsets is,
if you know, let's say this SMS service was ever down,
or if it was whatever external service this was using,
to send SMSs, let's say Twilio it was using,
and Twilio has been down for the last two days,
then it can be like actually the last offset was three.
## [09:30]
After offset number three,
Twilio went down.
You can always replay all the messages,
after offset number three.
The benefit of this offset is,
you can always decide,
okay, I want to consume all the messages,
since this offset,
because this is the offset,
and let's say, you know, things went wrong.
So, every message that's coming in your system,
will have an offset associated with it.
It is an increasing number,
starts from one, keeps making it way up.
Lastly, the retention,
you can have these stored forever,
based on, you know, how big your machine is.
Usually you have some expiry policies,
okay, after six months,
you don't really need the data.
So you can get rid of all the events,
## [10:00]
after six months.
This is based on, you know,
purely your business,
sometimes your business may,
you might need historic data forever,
in which case you should pack it up,
you know, to some object store,
some Glacier store,
in the worst case.
But usually, you know, Kafka is used for event processing.
There is a transaction that a user did,
on a PTM application.
Let us send out an SMS to the end user,
and the email to the end user.
So if you lose this data after three months,
does it really matter?
Does the user care,
about receiving an email,
after three months,
three months ago I had a transaction?
No, they have forgotten about it forever.
So for a use case like this,
## [10:30]
maybe even a two day retention policy is fine.
You have the benefits of replaying,
but if you are sending out emails,
and SMS on a time sensitive information,
okay, you sent out,
you received 100 rupees right now,
then this message only makes sense for,
you know, a day or two.
After that, the third day,
even if the SMS did not go out to the user,
the user should receive a message after three days.
Okay, you just got 20 rupees from your friend, right?
So the expiry can depend on your specific use case.
For a use case like this,
keep like a week,
but even if you keep one day, it's fine.
If Twilio was down for a day,
sorry, I'll move to the next slide.
If Twilio was down for a day,
and you know,
## [11:00]
you weren't able to send transaction messages to your users,
you will anyways ignore those transaction messages
and move on.
Your users will just have a bad experience.
They will have to open your Paytm app to see
whether they have received the money.
They will not get an SMS
or a push notification or an email.
Cool.
That is all the jargon we need to know right now.
Eventually, as I said,
we will discuss consumer groups and partitions,
or now consumer is fine.
You know, you have a producer,
you can have multiple consumers,
and consumers will consume messages.
Do they consume messages one by one,
sequentially, parallely,
we'll get to eventually,
once we reach the consumer groups part.
Let's start Kafka locally,
and start to run Kafka,
## [11:30]
produce some messages,
consume some messages,
and go from there.
All right, starting Kafka locally on your machine.
We have done this many times now.
If you want to start an external service,
we use Docker to start it locally.
Apache.
Apache Kafka has a few ways to start locally.
You can also do it raw.
You can download the binaries and start it.
And in fact, you know,
up until a few years ago,
the right way to start Kafka
was using something called Zookeeper.
You would have had to start another service
called Zookeeper
that used to store a lot of Kafka metadata.
And then you would start Kafka brokers independently.
Now they've introduced something called Kafka with Kraft,
## [12:00]
which is a new way to start Docker,
sorry, not Docker,
new way to start Kafka locally,
where you don't need Zookeeper.
They've gotten rid of the Zookeeper dependency.
Back in Goldman,
four or five years ago,
when I used to work at Kafka,
you had to start two services.
Now you only have to start one service.
That you can start locally
by running this Docker command,
or you can download a bunch of binaries
from, you know, the releases page here somewhere.
There you go.
Download the latest releases and extract it.
And you can run it directly on your machine.
We are going to prefer using Docker to run Kafka locally.
So what is the command to run?
Docker run port mapping from 9092 to 9092,
Apache slash Kafka,
whatever version of Kafka you want to start,
## [12:30]
which in our case is 3.7.1.
Let me copy this.
Let me open my terminal and paste this command.
And as you can see, Kafka has started locally.
For you, it might take some time.
You might not have this image locally on your machine.
So it might take like 10, 20 minutes
but to download the image.
I already had it.
I see a bunch of logs.
Hopefully Kafka is working fine for me in this terminal.
Let me split this terminal up.
I have this terminal on the left.
I have two terminals on the right.
How can I do the same?
You can download I term.
I repeat, you can download I term.
If you want to warp.
## [13:00]
I'm sure they let you do it.
I term lets you do it.
You can also use tmux, doesn't matter.
Or you can just open three terminals side by side.
It doesn't matter.
The reason I've opened three terminals
is because now that we have Kafka running,
let's start to produce some events from here.
Let's start to consume some events from here.
You can do this directly in Node.js.
We will eventually do this in Node.js,
but Kafka also gives you a bunch of shell scripts
that you can use.
I repeat, it gives you a bunch of bash script,
a bunch of commands that have been wrapped into a file
that you can use to do things like creating a topic,
publishing to a topic, consuming from a topic.
If you remember from the last slide,
what were the jargon that we learned?
## [13:30]
Yeah, there is a topic.
For example, let's say payments is a topic.
First, we have to create this topic.
Then we can have a producer producing to it.
We can have various consumers,
consuming from it.
So step one after you've started Docker
is that you need to find this Kafka topics.sh shell script.
Do I have this on my machine?
I don't.
If you would have gone down the other route,
if you would have downloaded the Kafka reads,
then you would have had this binary over here
in this Kafka 2, 13, 3.5.1 version.
But since we used Docker to install it,
we will actually have to get bash access
inside our Docker container.
I repeat, I have this Docker container running here.
I will have to go inside this Docker container
## [14:00]
to find these scripts, Kafka topics.sh,
Kafka console producer.sh,
Kafka console consumer.sh,
this will let me create a topic,
produce some data, consume some data from it.
So let's find the folder in our Docker container
where these three scripts exist.
How can you go inside a Docker container?
First run Docker PS.
It will show you the container ID.
What is the container ID in my case?
It is this thing right here.
Then do a Docker exec.sh-it container ID, slash bin slash bash.
And now as you can see, I'm inside the Docker container.
Let me do the same thing over here.
## [14:30]
What have I done in this command?
I've gained shell access or bash access to my Docker container.
Now, any command I run here or here,
that command is running inside my Docker container.
Let's find the folder, which has these scripts.
Let's go into the folder.
Let me just do this better again.
Let me go into the folder, which has these bash scripts.
The folder is opt Kafka bin.
What do you have to do?
You have to go to slash opt slash Kafka slash bin.
Let me do that in both of these folders.
And if I press LS over here, you can see a bunch of scripts
## [15:00]
that are available for me.
Using these scripts, I can produce data, consume data.
What is the first thing I have to do?
Create a topic.
What is the shell script I can use for it?
Kafka dash topics.sh.
And I have to give it a bunch of arguments.
Okay, I want to create a topic.
This is the name of my topic.
And this is the URL at which Kafka is running.
I repeat, create a topic with this name.
And you can find the URL of Kafka over here.
Localhost colon 9092.
That is where Kafka is running inside this container.
So if I copy this and paste this,
it says created topic quick start stash events.
## [15:30]
So a topic has been created for me.
Why have you named it this?
Just a random name I chose.
You can choose payments as a name, really depends on you.
In my case, I have created a single topic
where now producers can produce, consumers can consume.
Let's create a consumer first.
Let's start to consume from a topic.
This is the script for it.
What does it say?
Kafka console consumer.sh.
There is a Kafka console consumer.sh.
This file right here that exists in my Docker container
that I can use to, you know, start consuming.
This is the topic I want to consume from.
I want to consume from the beginning of this topic
from offset, the very first offset.
And this is the server where Kafka is running.
Let me copy this.
## [16:00]
Let me paste this.
And as you can see, you know, this terminal is stuck.
It is waiting for publishers to publish events.
So what is the next thing I will do here?
I will start to publish events over here.
How do you do that?
Again, there is a script.
I want to produce on, this is the server where Kafka is running.
Let me start a producer here.
And now I can start to produce events.
Let me send, hi there.
It went from here.
It reached over here.
The producer is producing.
The consumer is consuming.
Hello.
Hello, he's over here.
Let me create a third terminal.
Let me do a Docker exec over here.
Let me do a /opt/kafka/bin.
## [16:30]
Let me start to consume here as well.
Here, I also want to consume right from the beginning.
And you see, hi there and hello, KM here as well.
I said, I want to consume from the beginning.
So this consumer also started to consume events from the beginning.
If I send a third message here, hello, three, you will see it is here.
It reaches here as well.
That is how you produce events and you have multiple consumer groups.
I repeat, these are consumers, but they're part of separate consumer groups.
What are consumer groups?
We will get to very soon.
But this producer, long story short, it's the thing you have to learn right now.
## [17:00]
This guy is producing and this event is reaching this person also.
This event is reaching this person also.
It is similar to a Redis Pub/Sub.
It is not similar to a Redis Q.
If I publish an event here, it is not like one of these consumers is pulling it.
Both of them are pulling it.
So it is like I'm publishing to a topic where two people are consuming from.
Now, that is how we've been able to build our very first Kafka producers and consumers.
We need to move into a Node.js process next.
Let's understand how to do that.
But hopefully you get an idea of how you can number one, start Kafka, sorry, start Kafka.
Then create a topic by running this command.
Then create a producer by running this command.
Create two consumers here and here.
And then anything you're producing here is reaching both of your consumers.
## [17:30]
Let's see how can you do the same inside a Node.js process.
Let's say you have a topic that you created manually.
But given that topic that you have already created manually,
how can you now produce and consume from a Node.js process?
How can you not do it directly from the CLI over here, but through a Node.js process?
The same logic applies to if you want to do it in Golang, then Rust, then or Java.
Each one of them can consume from a Kafka or produce to a Kafka cluster.
Let's get into the Kafka in Node.js bit.
Firstly, we have to initialize an empty TypeScript project.
Let's do that quickly.
I'm going to keep this terminal open.
Producers and consumers open.
That is fine.
Let me open another terminal on the side.
## [18:00]
And here, let me go to my projects folder and create an empty folder.
Maybe go to 100x files.
I'm going to call it week32 Kafka.
And here, npm init -y to initialize a package.json npx.tsc -init to initialize tsconfig.json.
Let me open this in Visual Studio Code.
I open.
There we go.
What is the next step that we usually do?
We change the rootdir to be ./source.
We change the outerdir to be ./dist.
## [18:30]
And then we create a source folder over here.
Then we create a index.ts file over here.
And here we will be writing all of our TypeScript code.
We've done step one.
We've done step two.
Let's write the source/index.ts file.
What is the library that we are using for this?
We are using Kafka.js.
It lets you produce and consume to a Kafka cluster.
So what is the first thing you have to do?
Npm install Kafka.js.
After this is done is when I can, you know, start to import and
events from Kafka.js or even export from Kafka.js and use them.
## [19:00]
How do I write this code you already wrote it?
Search for Kafka.js on NPM.
It will give you the boilerplate code to, you know, get off the ground.
What does it say?
The code I've written is just copied from here.
It says, first import Kafka from Kafka.js.
Now they use the required syntax.
We use the import syntax because we're using TypeScript.
But other than that, the first line is just importing something from there.
Then you initialize a new instance of the Kafka class.
Give it a client ID and the brokers,
which means the URL to where your Kafka cluster is running.
You create a producer, you create a consumer.
You call a function called run, which first connects to the producer.
Sends an event to a specific topic.
This is the message I'm sending.
## [19:30]
This is the topic I'm sending to.
And then it awaits for the consumer to connect.
Then it subscribes to the topic from the beginning.
And then all the messages will come.
They will get logged over here.
Consumer.run.
It takes an object as an input.
The object has a key called each message.
I repeat, this is just an object we're sending in as an input.
The each message key over here is a function,
which will get called every time an event comes to that specific topic.
This is the topic that I'm subscribed to.
Anytime an event comes on this topic, this function will get called.
And here I can do my logic of, let's say, you know, sending out emails
to the end user, sending an OTP, so on and so forth.
So we can copy this code only.
## [20:00]
Let's start from here.
Or you can copy this code as well.
Both of them are written fairly similarly.
Let's start from here.
Let's improve upon the boilerplate code that we already have.
The first thing you have to do is not use the required syntax,
but use the import syntax.
So import Kafka from KafkaJS.
Then you will say, what are my list of brokers?
Localhost:9092.
This is where I'm running it currently, right?
In production, you will be running it somewhere else.
But right now I'm running it over here.
Producer and consumer have been created.
Run has been called.
Connect to the producer.
Produced to which topic?
What was our topic called?
Do you remember?
Our topic was called quick start events.
## [20:30]
So this is the topic that we have to produce to.
And this is the topic that we have to consume from.
This is the message we sent.
Hello, KafkaJS user from nodeJS process.
And anytime a message comes, we want message.value to get logged.
Now message.value can be null.
If you hover over this, what does it say?
Message.value is possibly null.
If this will be null, then .toString will cause a runtime exception.
You cannot do null.toString.
So it is telling you, check over here, does value exist?
So you can do a bunch of things to get rid of this TypeScript error.
You can first check.
If not message.value, then maybe simply return over here.
## [21:00]
If message.value is null, then I don't want to log it anymore.
So I will just return.
Else, I will print message.value.toString.
That is one easy way to get rid of the TypeScript error.
Again, what was the TypeScript error?
If I remove these three lines of code, TypeScript begins to complain.
It says that message.value is possibly null.
Maybe someone published null onto the Kafka cluster.
So hence, you should first check if it is null.
If not message.value, message.value does not exist, early return over here.
If it does exist, then you log it over here.
Cool.
Let's see it in action.
Let's see what happens when the run function gets called.
First, we will connect to the producer.
Then we will produce an event.
Then we will connect to the consumer.
We will receive all the events since the beginning.
## [21:30]
And you know, if one of these events, when they get called, then we're going to log them over here.
Next step is running, adding a start script over here, which will, you know, compile and node.dist slash index.js.
It will convert my TypeScript code into JavaScript code and then run node.dist slash index.js.
If I run npm run start, now for some of you, this might cause errors.
If it does, just do a npm install TypeScript.
If it works for you, great.
If it doesn't work for you, just do npm install TypeScript and then run npm run start.
What would npm run start do?
It would first compile my code into JavaScript and then run the JavaScript file.
Can you see one, two, three, four, four events have been published.
## [22:00]
I published one event.
Hello from the KafkaJS user process.
But three events that we had already published, the consumer, I repeat, the consumer said from beginning to, I want all the events since the beginning.
Three events that we were already playing with, if you remember the terminal, I had already published one, two, three events.
And the fourth one, as you can see, came here also.
It was produced on the quick start events topic by our Node.js producer.
It got consumed here.
It got consumed here.
It also got consumed in our Node.js process.
It got the first three.
It also got this fourth one.
## [22:30]
So that is how you produce and consume events.
I'm hoping this is very straightforward, very similar to Redis.
Redis Qs may you put and you pop.
Redis Pub/Sub may you publish and you subscribe.
Here also, you first produce events.
You can produce multiple events if you need to be.
As if you have a pay team application, this logic would run every time a transaction happens, for example.
And your consumers can subscribe anytime an event comes on that specific topic, this logic would run.
Here you can put whatever logic you want to, you know, send out email to end users, send them an OTP, so on and so forth.
That is how you build a very basic Kafka application in Node.js.
## [23:00]
Let's go to the slides.
And as you can see, if you run NP1 start, when I was trying this locally earlier, I got all of these.
But notice, there is something called as a partition here.
We haven't yet discussed this.
What is a partition?
It is zero for all of these.
But what exactly is it?
If you remember from the last slide, the jargon slide, what did I say?
I said, there are a few things we have discussed.
But we need to understand partitions and consumer groups.
We will consider this eventually.
We have understood the simple stuff now.
We created a topic.
We have a Node.js process producing.
We have a Node.js process consuming.
## [23:30]
But we need to understand partitions and consumer groups next.
Let's go to slide number four.
Sorry, five.
It says, let's run a quick experiment here.
You might feel that everything is working fine.
I produce from here.
I consume here.
I also consume here.
Here.
I also consume here.
But let's try an experiment and see, does that always happen?
What is the experiment?
The experiment simply says,
KR, break our logic down into two separate files.
Produce from a separate file.
Consume from a separate file.
As simple as that.
It's just extra, nothing new, nothing out of the ordinary.
## [24:00]
Break your index.ts file.
We had this index.ts file,
which is both producing and consuming right now.
We say, let's break this logic down.
Let's create a producer.ts.
What does producer.ts do?
It just picks up the producing bits from here.
Let me import the Kafka producer.
Let me copy the run function.
And let me simply produce.
I don't want to consume.
Hoping this is pretty straightforward.
Okay.
Now if I run producer.js,
## [24:30]
it will only produce an event.
It will not be consuming events anymore.
It will just produce a single event.
What's this?
Let me create a consumer.ts.
What does this guy need to do now?
It needs to just consume.
So it will no longer need to create a producer.
It no longer needs to send an event to a producer.
It simply needs to consume all the messages that are coming.
Okay.
Hoping this is fairly simple stuff.
Nothing out of the ordinary.
Let's see does this work correctly or not.
## [25:00]
To do that.
Let me again.
To recap.
What did I do?
Index.ts go broke it down to two files.
Separate file called producer.ts which calls a run function which produces.
Consumer.ts which calls a run function that simply consumes.
Move this logic or broke this logic down from the combined index.ts file that we have.
I can now remove index.ts also.
I don't need this file anymore.
I just need producer and consumer.
Let me update my package.json to have a produce which will simply call dist/producer.js and a consume that is simply called dist/consumer.js.
## [25:30]
Cool.
Let's run the experiment.
The experiment is.
Let me open a terminal.
A fresh terminal.
Let me divide it into two parts.
Here I will produce from.
Here and here I will consume from.
So let me go to projects slash where is this.
Increase the font size a bit.
Alright.
Here, this terminal I will call the produce script.
## [26:00]
Let me quickly do npm run produce.
It has hopefully produced an event.
I can also go to the other terminals that I had and see how it indeed produced.
It got consumed here and here.
Here I'm going to start first consumer and then I will start second consumer.
I repeat, I started two consumers over here and this is my producer.
Notice two things.
Number one, only the fourth event came over here.
I repeat, only the fourth offset came over here.
## [26:30]
I had set from beginning to two, Harkeerath.
I had set from beginning to two.
Why did I not get all the events from the beginning?
That is one thing, like question you should have.
Second question you should have is, okay, why did this terminal not receive the event?
This guy is also consuming.
This guy is also consuming.
Let me produce one more time.
Now it came to this guy.
Let me produce one more time.
It came to this guy.
Let me produce one more time.
It came to this guy.
One more time.
Came to this guy.
Can you see this one is no longer processing events?
It's like either events have somehow been load balanced between them or only one of them is receiving events.
The other one isn't receiving events only.
## [27:00]
Produce again.
Only this consumer is receiving it.
If I start a third terminal, npm run consume, then also only one of these three will be receiving this event.
If I produce, it comes here.
If I produce, it comes here.
The other two consumers are sort of idle.
Why is that happening?
This is in contrast to the consumers I have running here.
Here both of them are receiving events.
The Kafka.sh, the shell script that I was running, these guys are receiving all the events.
But the three consumers I started using nodes here, only one of them is receiving events.
## [27:30]
Why is that happening?
Try this experiment.
Look, yes, well.
If I produce, you will see only this guy is receiving events.
And the answer lies in this group ID right here.
When we created a consumer, we gave it an ID, test group.
Now, this is what's called a consumer group.
What were the two things we had to learn about?
We had to learn about partitions and consumer groups.
Here, I'm introducing the very first concept called consumer groups.
Here, anytime you start the, you run npm run consume, you start this consumer.
It is attached to this specific consumer group.
## [28:00]
And Kafka says, if there are multiple consumers of the same consumer group, I will somehow load balance events there.
I repeat, if you start three consumers, but they have the same ID, they are part of the same consumer group.
Then Kafka says, yeah, they are all the same.
They are all processing the same thing.
I don't need to send the event to all three of these.
I will send the event to just one of them or I will load balance events in there somehow, which is why you produce an event.
Since all three of these are part of the same group ID, all three of these are running the same node.js code, it says, that is why, you know, this event only reaches to one of them.
Let me update this.
Let me say, your group ID is something random.
## [28:30]
It is test group plus something random.
Now, if I start npm run consume, of course, it will have three different consumer IDs.
And hence, produce, consume.
Now, if I produce, it reaches all three.
This event reached here, here, here.
Why?
Because now their consumer IDs are different.
It's test group plus something random.
Math.random returns your random string, which is why.
Now, if I produce something, Kafka is like, okay, here's a separate consumer.
Here, this is a separate consumer, separate consumer, separate consumer.
I will publish to all three of these, all three of these, more technically, pull events versus if they had the same group ID, then only one of them was pulling events.
## [29:00]
Now, the question is, number one, what is this group ID?
Number two, what are partitions?
Number three, how does Kafka decide who to send events to?
Why was it sending it to only one?
Why was it not load balancing events?
If it knows it has three consumers, why would it not load balance across three consumers?
For that, we need to understand partitions and consumer groups.
Let's get into that next.
All right, let's understand about consumer groups and partitions.
Consumer groups.
A consumer group is a group of consumers.
As you can see, there are two of them here that coordinate to consume messages from a Kafka topic.
## [29:30]
If I have a producer that's producing to a topic, let's say, payments, and I have a consumer group, I have two consumers that belong to the same group, let's say, my app three.
Then both of them will coordinate to receive messages.
And as we saw a while back, only one of them was receiving messages.
As I produced, only one of them was able to receive the messages.
They weren't really being load balanced.
They weren't really coordinating to receive messages one by one.
A single consumer was the one that's consuming all the events.
As long as the consumers were part of the same consumer group.
Now, if you have different groups, then of course, messages will go here.
A message will go to the other group as well.
But if you have multiple consumers in the same group, then these messages will get either load balanced.
## [30:00]
But in our case, these messages were directly reaching one consumer.
Let's see this in action one more time.
If I open the terminal, let me just have, let me go to Visual Studio Code and let me change the consumer group to be my-app3.
That is the consumer group that we saw in the slides as well right now.
My-app3, my-app3.
Let me start both of these consumers.
Let me go to my terminal here and run npm run consume.
npm run consume.
## [30:30]
And let me start to produce now.
As you can see, this guy received all the events.
This guy received anything.
And now if I produce, the message reached here.
If I produce again, the message reached here.
The first one has sort of been starved.
It is not receiving any messages.
All of our messages are receiving to the second consumer.
What is the purpose of consumer groups?
Ideally, it is load balancing.
Here you have two consumers, one message go here, second message go here, third message go here.
Load balance.
So that the load can be balanced between two consumers of the same consumer group.
Faulted tolerance.
If one of them goes down, this too happens right now as well.
If by mistake, let's say you had two consumers and one of them went down.
## [31:00]
Then the other one will come into the picture.
And this guy will start to consume the events.
If I produce an event now, wait for some time until this consumer gets assigned.
There you go.
It takes some time for Kafka to realize, okay, this consumer has gone down.
Let me assign a different consumer.
And as you can see, all the next set of messages that I was sending one by one, it reached the other consumer over here.
So fault tolerance is what you get.
First, this consumer was alive.
## [31:30]
But since this consumer died, the other consumer came into the picture.
What happened?
This consumer died.
And then all the messages that had been piling up now got pushed to the second consumer over here.
It took Kafka some time to reassign this consumer as the primary one on this partition.
But after that happened, as you can see, all the events came here.
So the second thing you get, if you have multiple consumers, is fault tolerance.
13 event is parallel processing.
This guy and this guy in the process.
Events parallel.
But why is it not load balancing by default?
Why is it sending all the messages from here to a single consumer?
Why is it not sending one here, one here, one here, one here?
And the answer is partitions.
## [32:00]
Partitions are subdivisions of a Kafka topic.
I repeat, if you have a Kafka topic, you can divide it into various partitions.
Each partition is an ordered immutable sequence of messages that is appended to by the producer.
When the producer produces an event, it puts it on one of many topics.
One of many partitions.
Your single topic can have multiple partitions.
And whenever you produce a message, it might reach this partition.
It might reach this partition.
It might reach this partition.
Partitions enable Kafka to scale horizontally and allow for parallel processing of messages.
The reason we were not able to parallelly process messages here was that we had a single partition.
## [32:30]
When we created the topic, I repeat, when we ran the command over here, if you remember,
to create the topic, we did not specify the number of partitions.
And hence, it had a single partition.
If you want to scale horizontally, if you want, here, half of my messages go here,
half of my messages go here, you have to create multiple partitions.
For example, here, I have two consumers, but I also have three partitions so that any message
that comes to this partition can go here, comes to this partition can go here, comes to the
third partition can go here.
This is how you can horizontally scale consumers.
## [33:00]
You need to have multiple partitions and then Kafka will decide, there are three over here.
Let me assign the first two to this one.
Let me assign the third to this one.
If we had four, then first two might have gone here.
Second two might have gone here.
So on and so forth.
So Kafka lets you horizontally scale only if you have multiple partitions in your Kafka topic.
How is a partition decided?
Before that, do we understand the concept of partitions?
If you create a topic by default, how do we create the topic?
If you remember, create, this is the command we run, kafkatopics.sh, create.
This was the name of our topic.
## [33:30]
And this was the server where we were creating it.
Now we are saying, we are also passing the number of partitions to be, let's say, three.
Okay, I'm creating a new Kafka topic called payments.
And here I want three partitions to be there.
What is a partition?
Events are, they are going to three queues.
They are not going to a single queue.
They might go here, might go here, might go here.
So that your consumers can be assigned specific partitions.
Here you are assigned to this consumer, you are assigned to this consumer, you are assigned
to this consumer.
So everyone that's coming here will be handled by this guy.
Everyone that's coming here will be handled by this guy.
Coming here will be handled by this guy.
## [34:00]
This is why earlier we had, since we did not specify a partition, it had a single partition.
And this consumer got assigned to that partition, which is why every message that was coming
was reaching here.
This guy was completely starved.
And hence, if you have more than one consumers, make sure you have more than one partitions
in your topic as well.
Let's create a partition called payments, which has a topic called payments, which has three
partitions.
Partition key spelling.
The flag that I'm sending is most probably wrong.
Let's see what the exact flag is.
It'll be present probably on the next slide.
## [34:30]
Partitions, there you go.
You can also copy this command from here.
If you go to the next slide, this will let you, this will teach you how can you create
a partition.
The only extra thing is we are passing in the partitions flag.
Let me just copy this.
And the one, the topic that we are creating is called payment dash done.
Why is it called payment done?
Yeah, this is something your ATM application, let's say, would publish events to whenever
a payment is done.
It says created a topic payment dash done.
And this topic has three partitions.
Ensure it has three partitions.
There is another script.
The same script Kafka dash topics also lets you describe a specific topic.
## [35:00]
Describe the topic, this thing running on this specific Kafka instance.
So if I copy this in case, it tells me, yeah, this specific topic has three partitions.
Partition number one, partition number two, whatever, partition zero, partition one, partition
two.
Now let's start to produce and consume from it.
Let's change our node.js code so that we have an architecture that looks something like
this.
We have a payments done topic.
We have three partitions inside.
Let's create a consumer group, which has two consumers and let's see here, does this
consumer get assigned, let's say the first two partitions and the third consumer get assigned
the third partition.
Let's see it in action.
## [35:30]
Let's change our code.
Here the producer will remain the same, but it is now going to publish to the payment
dash done topic and the consumer will start to consume from the payment dash done
Everything else remains the same.
Both the consumers will have the same group ID.
What is the group ID here?
My app three.
That is what I'm giving it here as well.
I have consumer.js consuming from payment dash done, producer.js producing to payment dash
done.
Let's open the terminal.
Let me stop all the existing processes.
Let me start to number one, consume from here, npm run consume and number two, consume
## [36:00]
from here, npm run consume.
No messages have come yet.
It is all good.
Let's let the Kafka cluster know if two consumers have come.
Wait for like five, 10 seconds.
And then we will start to produce events as well on the same payment done topic.
This time when I produced the first event for each year, what does it say?
Okay.
Partition zero, offset zero.
Where did my very first event reach?
My very first event reached zero partitions, zero offset, which means this guy right here.
The first partitions, first offset.
This is where my first event reached and it got consumed by my first consumer over here.
## [36:30]
Let's produce it one more time.
What does it say?
Again, partition zero, offset one.
Now the second point came here, the second event came here, it also got consumed.
Here it's not load balancing.
That depends on Kafka.
Kafka can decide or you know, a bunch of other factors.
You can tweak that as well.
But for now it decided this is where it needs to go.
This is where it went.
This guy consumed it.
Let me produce a few more events.
Notice the third event was on partition one, offset zero and got picked by this guy.
The third event came to partition one, offset zero and got picked by the first consumer.
And the fourth event was on partition two, offset zero.
## [37:00]
Partition two, offset zero, got picked by the second consumer.
Now we are very lucky in this case.
The first two got assigned to this guy.
The last one got assigned to this guy.
The segment could have been different.
This would have been here.
These two could have been here.
This could have been here.
This could have been here.
A lot of things could have happened.
We were lucky.
So you know the same thing that's in the diagram right now, which is first two partitions
getting consumed by the first consumer.
Last partition getting consumed by the last consumer is exactly what is happening in our terminal right now.
Okay.
Anything that's coming on partition zero or partition one is coming here.
Anything that's coming on partition two is coming here.
Let's try that a few more times.
Reduced.
## [37:30]
Reduced.
Hopefully this is straightforward.
All the events from partition zero and one are reaching here.
Partition two are reaching here.
Let's see what happens if I crash one of these consumers or if I add one of another consumer.
If you add a third consumer, it would be nice if you know first one reaches here,
second one reaches here, third one reaches here.
Does Kafka do some rebalancing if we add more consumers?
Let's see.
Let's open a third terminal.
NPM1.
Consumer over here as well.
Let's wait for you know a few seconds for Kafka to be able to realize.
What does it say?
Group is rebalancing.
## [38:00]
So a rejoin is needed.
Why is group rebalancing?
Because the number of consumers have been increased.
Let's see.
Reproduce now.
Anything from partition two is now reaching here.
As you can see, a very weird rebalance happened.
Anything from partition two, go to the first consumer.
Anything from partition zero, go to the second consumer.
So anything from partition zero is going to the second consumer.
Anything from partition one is going to the third consumer.
I added a third consumer to the same consumer group.
Anything from partition one is going to the third consumer.
So partition zero is coming here, partition two is coming here, partition one is coming here.
## [38:30]
I increase the consumers to be three and now my three partitions are producing to three consumers.
Very well load balanced across three of my consumers.
Can you guess what would happen if I add a fourth consumer?
What do you think would happen if I add a fourth consumer?
Do you think this guy will be able to pull any messages?
If the number of consumers that you have is more than the number of topics that you have,
then your consumers will remain idle.
That is exactly what was happening originally.
Number of consumers was more than the number of partitions.
There was a single partition, two consumers.
So one of them was not receiving any messages.
## [39:00]
And similarly, if you create four consumers now, of course, only three of them will be able to receive messages.
This might get assigned to the first.
This might get assigned to the second.
This might get assigned to the third.
Fourth one can't really be like,
Mujabi, give me also one of these partitions.
No, fourth one will remain idle, which is why it makes sense to have,
if there are X partitions you have, you should not have more than X consumers,
unless you want extra fault tolerance.
If one of my consumers goes down, I have an idle one that is waiting.
Let's see it in action.
If I produce, it reaches the first terminal.
It reaches the last terminal.
It reaches the third terminal.
It will never reach the second terminal.
It will never reach here.
This is an idle consumer.
## [39:30]
There is no point of having four consumers.
There is no point of having one, two, three, four consumers.
So the number of partitions that you have itself is just three.
Cool.
This takes us through, also maybe one more quick thing to learn is,
this is if you have one consumer group, which has two consumers.
If you had another consumer group, which had two consumers,
then of course these messages will get consumed.
All of these five messages will come here also.
All of these five messages will come here also.
Now this might receive two, this might receive three,
this might receive two, this might receive three.
But if you have separate consumer groups,
they are meant to consume all the messages.
There is no load balancing happening between both of them.
There is load balancing happening between these two.
## [40:00]
There is load balancing happening between these two.
There is no load balancing happening, you know,
across the two consumer groups.
Because in a separate consumer group,
this one's, for example, you know, there's a payment that is done.
You need to send it via email.
You need to send it via phone number as well,
which is why.
Sure, there should be load balancing here.
Sure, there should be load balancing here.
But these all five events should reach here also.
All five events should reach here also.
Let's see some of this load balancing in action.
Let's say,
I start three consumers,
npm run consume,
npm run consume,
npm run consume,
and I will have one producer.
You can always go to the Kafka CLI
## [40:30]
and see here this consumer,
which partitions are you assigned to,
this consumer, which partitions are you assigned to,
and which one is this assigned to.
If you stop consumers,
then you can also see how the rebalancing happened.
You can either produce things here,
I can do npm run produce.
And it will tell me if partition two is assigned to this guy.
Partition one is assigned to this guy.
Now, I closed it by mistake.
Let's wait for another minute for this guy to rejoin.
And if you remember,
let's wait for this guy to come up,
get added to the group,
and then we'll go again.
Produce.
Produce.
## [41:00]
There you go.
We have three of them.
Let me clear all three.
If I produce,
anything from partition zero goes here,
anything from partition two goes here,
and anything from partition.
There you go.
One goes here.
So we have three consumers
and a single producer right now.
Now,
if you go back to your Kafka CLI,
your Kafka command line interface,
and try to run this script.
## [41:30]
And if you go back to your Kafka CLI,
you're going to be able to run this script.
And if you go back to your Kafka CLI,
you're going to be able to run this script.
And if you go back to your Kafka CLI,
you're going to be able to run this script.
And if you go back to your Kafka CLI,
## [42:00]
you're going to be able to run this script.
And if you go back to your Kafka CLI,
you're going to be able to run this script.
And if you go back to your Kafka CLI,
you're going to be able to run this script.
And if you go back to your Kafka CLI,
you're going to be able to run this script.
And if you go back to your Kafka CLI,
you're going to be able to run this script.
And if you go back to your Kafka CLI,
you're going to be able to run this script.
And if you go back to your Kafka CLI,
you're going to be able to run this script.
And if you go back to your Kafka CLI,
you're going to be able to run this script.
And if you go back to your Kafka CLI,
you're going to be able to run this script.
And if you go back to your Kafka CLI,
you're going to be able to run this script.
And if you go back to your Kafka CLI,
you're going to be able to run this script.
And if you go back to your Kafka CLI,
you're going to be able to run this script.
And I'm going to be able to run this script.
And if you go back to your Java CLI,
we have one slide number seven.
## [42:30]
If you go to slide seven towards the end,
there's a bash script called Kafka consumer groups.sh.
That lets you describe all the consumers in,
let's say the my app three consumer group.
How many consumers do we have?
We have one, two, three,
three consumers running in the my app three consumer group.
Where have you defined my app three?
If you remember the code,
if I go to visual studio code in my consumer.ts,
I've defined group ID to be my app three.
That is very,
you know,
that is what we're trying to describe over here.
If I go to my Kafka terminal and paste this,
what does it say?
It says consumer,
the partition number one,
I repeat partition number one.
## [43:00]
Let me make this slightly bigger.
It says partition number one of this topic is assigned to my app 4538.
This is the first consumer.
Partition number two of this topic is assigned to my app 6443.
Partition number zero of the same topic is assigned to my app 80.
Ignore this one.
This is an older topic that we had.
Quick start events.
Ignore this one.
But the rest three partitions,
partition one, partition two, partition three.
Partition two, partition three.
As you can see the IDs of all the consumers are different,
which means all of these three are being consumed by different consumers.
This guy, this guy and this guy.
## [43:30]
What if I kill one of these consumers?
Let's say I kill the first one.
The one that had partition one,
I have now killed.
Does that mean,
you know,
the partition one consumer ID should now change?
It should.
These are the other two available partitions.
Sorry, consumers.
So most probably one of these two is what we'll get assigned to.
Partition one and two as well.
There might be a complete rebalance as well.
In which case, you know,
this might be something else.
But the rebalancing would happen and you know,
only two consumers will now be handling these three partitions.
Partition zero, one and two.
Let's see the connection.
Can you see now?
Partition zero belongs to six, four, four, three.
Partition one also belongs to six, four, four, three.
## [44:00]
And partition two belongs to eight, zero, six.
So this is how rebalancing happens.
If I delete a third consumer as well,
what do you think will happen?
Then all three partitions will be handled by the same consumer.
If I now wait for some time, let's say, you know,
10 seconds and then read on this command.
It will show me here.
Only one consumer is left now.
This guy right here.
So only all three partitions will be handled by this consumer.
For an NPM and produce.
Zero partition comes here.
Let's wait for the rebalance to happen.
It hasn't happened yet.
There you go.
Partition two events are also coming here.
## [44:30]
Partition one events are also coming here now.
One, two and zero.
All three partitions are being handled by this consumer.
This and this consumer are dead now.
I can also close these.
And if I go back here and try to re-describe everything in my app tree,
you will see all three partitions are being handled by the same consumer.
So this is how the rebalancing happens.
If your consumers ever die, Kafka itself will rebalance partitions.
It will start to send messages from, you know,
all three partitions to the same consumer.
If let's say this one dies,
if they come back up, it will again rebalance again.
Let's discuss three cases.
Okay. You know, what should you do?
How many consumers should you have?
How many partitions should you have?
Let's say you have three partitions and three consumers.
This seems most ideal.
## [45:00]
If you had three,
let's say you have only the money to afford three consumers right now.
You only have three EC2 machines.
In that case, you will consume from three partitions.
And you know, three partitions, three consumer groups makes a lot of sense.
But what if we have four partitions?
That is also mostly fine, right?
It is fine.
One of these partitions will get assigned to two of them.
You can have six partitions.
Then two of them will get assigned here.
Two of them will get assigned here.
Two of them will get assigned here.
Hopefully.
So as long as the number of partitions is more than the maximum number of consumers you will have,
you are sorted.
If you are expecting to have five consumers at peak load,
if your company can afford a hundred consumers or let's say 50 consumers,
then you can have 50 partitions here.
## [45:30]
So that, you know, one partition will get assigned to one consumer.
But does this ever make sense?
You have only two partitions, but three consumers.
The first partition will get assigned here.
Second will get assigned here.
Third consumer will remain idle.
It's good for false tolerance.
If this consumer goes down, this partition will get assigned here.
But, you know, generally the number of consumers doesn't make too much sense for them to be more than the number of partitions.
You should always estimate upfront that how much would you want to horizontally scale?
How many parallel processes can you run?
How much compute do you have?
Let's say you're building lead code.
Then you know how much compute can you afford during a contest?
And let's say the answer is 50 machines.
We cannot go above 50 machines.
## [46:00]
That's our maximum amount of money we can spend.
Then in that case, having at least 50 partitions makes sense.
So that when you have peak load, you have 50 consumers here.
Each is getting assigned to one partition over here.
You don't have, you know, a case where you have 50 consumers.
But since you only have two partitions, only two of them are active.
48 amongst them are idle.
So defining or deciding the number of partitions upfront is super important based on your use case.
Cool.
In this case, consumers will remain idle.
The only good benefit here is if you get some fault tolerance.
Lastly, one important thing to discuss is partitioning strategy.
When producing messages, you can assign a key that uniquely identifies an event.
## [46:30]
Slightly confusing statement, but bear with me.
Let's say you have a lead code like platform.
I repeat, you have a lead code like platform.
And there's a single user that is spamming your server.
I repeat, there's a single user that starts to submit very aggressively.
Then what will happen?
Let's say you're using Kafka.
Then, you know, 100 of that person's events are in this partition.
100 of that person's event are in this partitions.
Both of these queues get choked because of a single user.
A single bad actor can choke all of your partitions, which means, you know, if you had 100 partitions,
all 100 of them are choked right now because a single user did a DDoS attack.
A single user made a bunch of submissions.
So, what can you do?
How can you fix this?
## [47:00]
You can try to have a partitioning strategy.
You can try.
Here, if user 1 makes a submission, right?
Make sure it only reaches this partition.
It never reaches this partition.
It never reaches this partition.
You can have a partitioning key, which is the user ID of the user.
What is a partitioning key?
Here, based on the partitioning key, the user will reach one of these partitions.
And if the same partition key is used, the same user is submitting, it will always go to the same partition.
So, at max, only one of your queues will get choked.
Only one of your partitions will get choked.
Other partitions will behave smoothly.
So, if you ever want to have a use case, or another use case here is, if you ever want to have a single person key messages only get processed sequentially.
## [47:30]
I repeat.
This is also the second very important use case.
If you want, if user 1 comes and their first event gets picked up, processed, and only then that user 1 second event gets picked up.
Then also it makes sense to have a partitioning key.
If all the user's events are in the same queue, then they will get picked up one by one.
But if they go to different queues, then you have no guarantees.
This might be an older event that gets picked up first because this queue is really long.
And hence, if you have a use case where single user's email notification should go out sequentially.
You know, go out sequentially.
Now it's key, 7 o'clock value notifications should go out.
Then their 701 notifications should go out.
Then their 702 notifications should go out.
## [48:00]
In that case also, you need to restrict.
Your notifications will only reach this specific partition.
This is getting sequentially processed.
So we can ensure user 1's notifications go out sequentially one by one.
But at the same time, you can parallelize across users.
User 2 key notifications can go here.
User 3's notifications can go here.
But user 1's, all notifications will go here.
They are getting picked by a single consumer.
And hence, then you can have time based ordering here.
Your 701 notification will first go out.
And only then your 702 notification will go out so on and so forth.
But if they were in different partitions, then you know that person's 702 notification might go out first.
And then if this specific queue is choked, then 701 notification might go out later.
## [48:30]
So these are the two reasons why you might want to have a partitioning key, which is the user ID of the user.
So that whenever a single user submits, their events reach a single partition, which are being processed by a single consumer and hence are processed sequential.
Let's see this in action.
Let's create a new producer-user.ps file.
Now we will produce with some context on the user.
Producer.user.ps.
What does it say?
Let me initialize an instance of Kafka.
Let me create a producer.
And when you call the main function, it connects to the producer and sends a message with the value as well as the key.
## [49:00]
This is the extra bit we have added.
This is the event of user1.
So that Kafka knows that this is my partitioning key.
It will somehow hash this, convert this into one of 0,1,2.
Let's say you have three partitions.
It will convert this user1 into one of these three.
And every time it gets user1 events again, it will still get the same output.
Let's say the output that it got was 0.
Then it doesn't matter how many times you publish.
Every time it will know that key is user1.
Let me hash it to one of 0,1 and 2 because we have three partitions, 0,1 and 2.
And whatever this hashing leads to, let's say it leads to 0.
And you know in that case, 0 is where the user's message will be put.
## [49:30]
Let's just see this in action.
Let's go to package.json and add a fourth script here called produce slash user or produce colon user.
Where we call produce slash user.js.
Now let me open the terminals one more time.
Let me create two consumers.
Let me actually create three consumers.
npm run consume
npm run consume
npm run consume
## [50:00]
npm run consume
## [50:30]
npm run produce
now this guy
when it is sending a message
it is also sending across
a key
it is not just sending the value
## [51:00]
it is also sending a key
and this key
based on this key
the user's message will reach
one of the partitions
since we have three partitions
that means it will reach
one of these consumers
the single user's message
will be processed by only one worker
it will never be parallelized
why is this beneficial?
because if a single user is choking your server
only one consumer gets choked
other two consumers can you know
still handle the traffic normally
partition 0 is where
user 1 is getting assigned to
let's try that one more time
again it is getting assigned to partition 0
let me try that one more time
a bunch of times
can you see every time
this user's message
is reaching partition 0
it is never reaching partition 1
## [51:30]
it is never reaching partition 2
because
I have given it a key
user 1
user 1 is getting mapped to 0
and hence every message
that has user 1 here
is reaching partition 0
of course if I change this to user 2
then try one more time
user 2 gets assigned to partition 2
and every message from user 2
is reaching partition 2
and similarly if I do
some random user
user 3 let's say
it is again user 3 is also reaching partition 2
let me do user 4
user 4 is reaching partition 1
and it doesn't matter how many events I publish on user 4
it will always reach partition 1
so what is the benefit of passing in a key
you can ensure
## [52:00]
if this key is user 4
it doesn't matter how many times you send this key
how many messages you send
it will always reach the same partition
and hence it will always reach the same consumer
cool
that is what partitioning keys let you do
and why are they important
you know bunch of reasons
if you want sequential transactions for a user
then it is important
if you want to make sure
your single user isn't choking your servers
then also it is important
another use case where
you wouldn't exactly do this
you know you have
multiple partitions
and you have
send in based on key
another just normal use case
I can probably share is
a lot of times you have
multiple topics
premium users
which let's say you know
this is a topic which has
## [52:30]
three queues
Q1
Q2
and Q3
and you have
you know another
one called
free users
let's say you have
lead code like platform
in that case you want to make sure
the people who have paid
they have 100 consumers ready for them
they have almost minimal latency
to receiving their submissions
right
so that is what
that is how you might want to
differentiate your free users
from your paid users
because our free users
will have only two consumers
we are only going to spend this much money
two EC2 machines
for these free users
but for our paid users
you will have you know
let's say 100 machines
## [53:00]
and 100 partitions over here
so that as premium users submit
their queue length
idle queue length
the number of idle events
isn't always
isn't very long
and you know
you have multiple consumers
consuming here
versus for free users
you know
even if they have to wait for some time
it is fine
even if this queue becomes
really long
for free users
that is fine
you know
these are free users
they haven't paid
so we will make them wait
and you know
in your node.js application
let's say this is your node application
whenever a user makes a submission
in your node.js application
you will send a submission
to either the premium users queue
or the normal queue
based on
if they are a premium user or not
you will first check with your database
## [53:30]
is this user a premium user
let's say this is your DB
and if this user is a premium user
then you will produce to
the premium queue
else you will produce
to the free users queue
cool
that is all I had for this one
I will see you guys in the next one
bye bye
Thank you.
