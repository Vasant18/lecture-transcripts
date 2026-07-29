# Week 26.2 | Prometheus and Grafana

## [00:00]
of these two. We are going to understand Prometheus and Grafana today. There are three
things that are actually left, Prometheus, Grafana and Loki. If you understand all three
of these, you can get almost feature complete with New Relic, the thing that we had discussed
yesterday. Yesterday we discussed how do you use New Relic to do monitoring, which is a
paid service, very big company, you know, can get expensive over time. Today we'll understand
the open source alternatives, specifically Prometheus and Grafana, which are the popular
ones to do monitoring. Before we get into monitoring though, let me do a quick revision
of what was done yesterday. I'm not diving too deep into it, the videos on the dashboards,
but I would urge you to, you know, understand high level in the next two minutes. If not,
## [00:30]
if you weren't in yesterday's class and you don't understand this, then just skip this
one and, you know, go to yesterday's video, first look at it and then come here. In the
last live, we understood what is monitoring. High level, what is monitoring? Monitoring is
when you have a dashboard like this, which has your CPU usage, let's say, your storage,
that the amount of space you have filled on your machine, the logs from your specific
Node.js process, the amount of error logs that happened and they let you put alerts on top
of these metrics. So what is monitoring? Monitoring is grabbing all of these metrics on a website
like this. Yesterday, we created this dashboard, if you remember, where you could see the stats
## [01:00]
of my EC2 machine. Now that machine is down right now, which is why you don't see anything.
But if I change this interval to 24 hours, you will see a bunch of stats we did in yesterday's
class. We checked the CPU usage, it spiked over here a bit, storage, a bunch of logs.
We also tried to, one second. Nevermind. We also tried to get all the logs and look at them over
here. What is the benefit of this? The benefit is you can monitor your systems. You have a dashboard
where you can clearly come and see. Now that machine of mine is dead, if there is a bug in my
## [01:30]
website, how will I debug it? Since the machine is dead, as you can see, there's no logs for the
last 10, 11 hours. The answer is because I stopped the machine yesterday. How will I debug things over
since the machine is gone? All the logs are gone. I can debug it by going through all the
logs that I've stored somewhere. That is what monitoring lets you do. That's the first thing
you do with it. What's the second thing? You set up alerts. You say, if my space, my storage is
going up of 80%, send me an email so I can clean up my machine or I can make my machine bigger.
And similarly, if the CPU percentage is going up of 80%, then send me an email. I need to figure
out what's up. This is what monitoring systems let you do. You don't use them for a long time,
## [02:00]
but as your company becomes bigger, you want, you're able to monitor systems and get alerted rather
than someone calling you and telling you, hey, this specific issue is being caused. Please look
into it. So that is what monitoring lets you do. But what is the problem with a service like
Datadog, New Relic? They are paid, can never be self-hosted. They are not open source. These
guys own your data. You don't own your own data. So, you know, if there's a breach, you lose your
data. It doesn't really happen. This isn't really a good point. The only good point here is that it's
paid and it's very expensive. You have a lot of dependency on them very quickly. And when that
happens is, you know, when it's very hard to move out of them, but you need them and hence you
have to pay them a lot of money. So hence there are open source alternatives like these. Now you
## [02:30]
should pick and choose which you want to do. If you're early, if money doesn't matter to you, you
should go with something like this only. Easier to get off the ground. What we are learning
today though, is number one open source. And since it is open source, there are a lot
of tools that are built on top of these open source libraries. For example, hello. Yes.
All right guys, sorry about that. What I was saying was, you will see today. Oh, there you go. What I was
## [03:00]
saying was, you will see today how hard it is to, you know, number one, deploy these. A lot of them
are not horizontally scalable. You can't deploy them in a distributed fashion. So, you know, it is a pain
to maintain these. So you can choose whether or not you want to do it. But if you do do it, by the end of
today's class, you will have dashboards that look like this. Let's try to gauge where we're trying to
go. Let's try to gauge what we'll be able to self-host today. As you can see, this looks very
similar to New Relic. You can come over here, open a dashboard and, you know, see a bunch of charts
that you've created, which I just did a while back. But all of this is self-hosted. It is hosted on
## [03:30]
grafana.100xteps.com. And if I have the credentials, I can look at it myself. This is my machine.
I can look at the code of Grafana, modify it, so on and so forth. If you look at the
connections that I can make or the data sources from which I can grab this data, there are so many
supported, you know, data sources. What does data sources mean? Wherever this data is being
grabbed from, wherever these metrics are being grabbed from. So that is why you might want to
use an open source tool. The second thing you will learn slash build by the end of the class
would be a very ugly page like this. This ugly page has all of my stats from which these charts
were made. These charts were made from this very ugly page. If you try to understand this page,
## [04:00]
let me zoom in a bit. It's basically saying, yeah, this website, week25.100xteps.com,
the total number of HTTP requests on slash v2 slash underscore catalog was one. Total number of
requests on slash about was one. So on and so forth. It's a very long text file which has all
of my data. And this is where your charts are finally created from. That's the second thing we'll
be building. This is just a metrics endpoint. Other than that, this is a normal user application. If
you go to the slash user endpoint, you will see it returns you some data. But the metrics endpoint
here is, you know, a very long file which has a bunch of your data. We'll see how this is
## [04:30]
eventually used. Lastly, we'll build something like this, a UI for Prometheus. There are two big
things to learn, right? There is Grafana and there is Prometheus. Prom.100xteps.com is the
Prometheus UI. Grafana.100xteps.com is the Grafana UI. So that's what we'll be building today.
Let's understand these step by step to begin with just Prometheus. Prometheus is great independently
as well. Grafana lets you do a bunch of visualizations with it that even Prometheus lets you do the
same, but Grafana lets you do it a little bit better with a lot of data sources. But before we reach
Grafana, let's focus on Prometheus. What is Prometheus? It's an open source library. But
## [05:00]
what does this library let you do? It lets you monitor your system. Prometheus is a time series
database and it can monitor your processes, hosts, it can actually monitor your databases, whatever
data you have, it can monitor that. If you want to monitor the number of orders you are getting
every day for your e-commerce website, it can do that. Whatever numerical values you want
to graph out ever, Prometheus will let you store them somewhere and eventually create graphs
out of them. But its architecture is a little weird. So here we have to spend at least five
minutes to understand how Prometheus works. Unfortunately, this is very different from
## [05:30]
how New Relic works. On New Relic, you don't even care where the data is going. It's going
somewhere I will query it. But here, the way Prometheus works is it's a very weird sort
of an architecture. So let's understand this architecture. If this is your Linux machine,
ignore everything else here. If this is your Linux machine where you're running a Node.js
application, let's say this is a Node.js application, ignore everything else. This application
will expose a slash metrics endpoint or could be anything else, doesn't matter. The point
is, it needs to expose an endpoint where it's dumping all of its stats. If you remember,
a while back I showed you week25.100xf.com, which has a slash metrics endpoint where something
## [06:00]
is being dumped. Very hard to read and understand what it is, but some data is going over there.
That is the first thing you have to do if you ever want to monitor a process. That process
needs to export its stats in a certain way. That is something I've done for a Node.js application,
but you can do the same thing for a Golang application, you can do the same thing for
a Rust application. All of these have libraries that let you export a page that looks like this.
Once you've done that, is when you can start Prometheus and Prometheus will begin to pull
stats from it. I repeat, when you start Prometheus and give it an endpoint, here you are supposed
## [06:30]
to monitor this endpoint. This is where all the stats are going. It will start to pull data from there.
So it's Prometheus that is asking for data at a certain interval and getting it back? Yes.
The Node.js process isn't pushing data. The Node.js process is simply exposing an endpoint
and whenever Prometheus wants, it'll ask for, okay, what is the current stats tell me? What is the
current metrics tell me? So what is happening is, every 15-20 seconds, my Prometheus that is
running somewhere, this library, this time series database is checking the Node.js process,
is hitting this endpoint and getting back, yes, the total number of requests on, let's say,
slash user endpoint is two. There are two people who have visited the slash user endpoint until now.
## [07:00]
After 15 seconds, it will repoll it and it will see, let me visit this a few more times,
after 15 seconds, it will repoll it and it will understand, now there have been seven requests,
specifically if you look at the GET request that returned to 200. Now there are two requests that
have gone to the slash user's endpoint. So it's pulling and maintaining a database here.
Last time I checked, there were two requests, now I checked there are four requests. So this
## [07:30]
number keeps on going up and up and your Prometheus database keeps on pulling and understanding,
it was two before, now it is four, which means there's been a spike of two and then there's
been a spike of four, so on and so forth. It will keep on maintaining this data by pulling
every process you give it. Right now I've given it only a Node.js process, but if I give it a
Golang process, it will take its data and store it here. That's how Prometheus works for
processes. But you can also export all of your machine stats. If you want to export your CPU
usage, incoming bandwidth, the things that we did yesterday for a host, you can export
those as well. They provide you, there's an open source library called Node exporter,
## [08:00]
which the Prometheus works have only created. You start this binary, it will create an endpoint
where it will start to export all of your node stats. What does node here mean? It means your
machine. So this is your machine stats. Node here does not mean Node.js. Node here means machine.
So it starts to export your machine stats. Similarly, on some endpoint, let's say this is on
an EC2 machine, then EC2-222. On some such port and endpoint, it will start to export data that looks
almost like this, but you know, it's not HTTP request total, it's CPU usage total or it's total
space field or it's CPU idle time, things like this. So if you start this binary on any machine,
## [08:30]
that will also start to export the stats of that machine. You can pull those here as well.
The key thing is it works on a full architecture for most use cases. Sometimes you have to push as well.
For example, if you have a very short lived job, there is a job that starts, runs for 10 seconds and stops,
then you know, it might, 10 seconds isn't enough of an interval for Prometheus. Prometheus doesn't
keep scraping. It scrapes once every 20 seconds, once every 30 seconds. There is an interval you can
set. But if there's a short lived job that starts and then immediately stops and it needs to push
some metrics, then it can also use something called as a push gateway to push these metrics over to
## [09:00]
Prometheus. Usually you don't use this. Rarely do you have short-running jobs, but sometimes,
you know, if service discovery is hard, what is service discovery? Let's say you have an auto
scaling group where you're starting machines stopping them very quickly. Then also you will see,
sometimes you force pushing to Prometheus, but by default, Prometheus was built for,
to be a pull-based system, which means you expose your metrics. I will take them from time to time.
I will maintain your graph of how things have changed as time goes by.
That's what Prometheus scrapes. Normal services, node, stats, stats of this Linux machine,
get your rom short lived jobs. It also has a very nice service discovery for a Kubernetes cluster.
## [09:30]
If you have a Kubernetes cluster, problem remains the same. Pods come up and down very quickly,
you auto scale very fast. And here also, you can very easily connect your Prometheus process to
a Kubernetes cluster and it will be able to discover your pods and, you know,
hit the right set of endpoints to get back the metrics. So what is Prometheus supposed to do?
It is supposed to pull a bunch of stats and store them on its side. That is what Prometheus does.
And it provides you with a very nice UI where you can visualize them. It's able to gather all
the stats. You can visualize these stats on the Prometheus UI. Same thing that you saw over here,
when we went to prom.hendex.com. You can write a simple query. For example, you know,
## [10:00]
if you remember here, what are the various stats we see? It's total requests or HTTP requests total.
So I can run HTTP requests total and see them in a textual format. There have been 325 requests
to the /metrics endpoint. Can you guess why there have been so many requests to the /metrics endpoint
on this website? Because Prometheus itself is polling it. Since Prometheus is polling
the Node.js process every 15 seconds, the amount of requests that have gone to the /metrics endpoint,
they were 288 the last time I refreshed. Now if I refreshed, they have gone up to 330. So it keeps
## [10:30]
on polling it. The UI lets you visualize them. It also lets you create graphs out of them. For example,
it lets us see the total number of requests that have happened on the /metrics endpoint is a
straight line. The total number of requests that have happened, let's say, on the .env route is
just one, so on and so forth. We'll later see, you know, Prometheus is very notorious in one thing.
It always gives you cumulative stats. It is telling you total number of requests. It is not telling you
requests per second. If you look at it here, it's not like if I refresh, this starts from 0. It's not
like if Prometheus pulled this specific endpoint. It starts back from 0. It starts again from 330.
And you know, next time it pulls, it will reach some 340, so on and so forth. So it's always
## [11:00]
cumulative. So it's a little hard to convert these trade graphs into time series graphs.
The number of requests at this time were 2, and then 5, and then 7, and so on and so forth.
Basically, you need to get the slope of this graph to be able to get how many requests are happening
per second, but we'll get there when we get there. That's a brief about the architecture
of Prometheus. To quickly recap, Prometheus, only Prometheus, no Grafana right now,
is a process that you start. It runs on a single machine. It is not distributed in nature.
You cannot horizontally scale Prometheus, unfortunately. People have tried it. It
has been weird experiments, but Prometheus, by default, is not supposed to run on multiple
## [11:30]
machines. If you want to scale it, you unfortunately have to just keep increasing the space on the same
machine. There's no way to do remote storage, things like these. It's a single node
process. It runs on a single node. If you do want to scale it, a lot of times you start multiple
Prometheus services, and you shard your process. Here, the Golang matrix will go to my Prometheus
server 1. My node matrix will go to Prometheus server 2, so on and so forth.
What is it supposed to do? You give it a bunch of services to discover. For example, your node
process, your Golang process, your Kubernetes cluster. It will keep hitting its endpoints.
It will start to store the data here in a time series format. As time went by, how many requests
## [12:00]
were being hit? You are giving it this information on this matrix endpoint, and it is scraping it and
storing it with it. Finally, it gives you a UI like this, where you can then eventually check
what were the number of requests as time went by. So that's how Prometheus works. Is that clear?
If you understand this, then smooth right from here, we just have to build all of this. Can we do a
quick poll on, is this clear? 90% is great. Oh, fluctuating. 86% is good. Let's proceed a bit.
As we write some code, we'll understand this better. This is the official definition. Prometheus is an
open source system for monitoring and learning. These are the properties of Prometheus that I've
## [12:30]
discussed a bit. Multi-dimensional data model with time series data identified by metric name and key
value pairs. What does this line mean? It means it lets you store, not just a metric that you're
storing, the name of the metric, for example, total number of requests, but also lets you shove some
key value pairs in there. Total number of requests for the get method on the user route that returned
the status code of 304 are over here. Total number of requests for the get endpoint on the user route
that it returned the status code of 200. So you can, for the same endpoint, you can have different
metrics by changing the key value pairs. This is for the ones that have status code of 200. This is for
## [13:00]
the ones that have the status code of 304. That's what multi-dimensional means. You can
eventually search also. You can want to search only based on, you know, where the method is get.
And it'll just give you all the, however you query this, it'll give you the response to all the get
queries. And you know, how they're, how the number of metrics will get, give it the idea. The number of
requests for all the get requests. If I make this post, then it'll show me the number of requests for
the post requests that have a status code of let's say 304 or 200, not a stream, 200.
## [13:30]
We'll figure it out. I'm missing something. Status underscore code. Status underscore code of 200.
And it'll show me only the slash metrics endpoint and the slash user endpoint were returning status
codes 200. That's what multi-dimensional means. What is the benefit of making it multi-dimensional?
You can search not just the total number of requests, but also the requests that have a status code of 200.
What's the second point? PromQL is a flexible query language to leverage this dimensionality.
## [14:00]
That's exactly what we're doing here. Okay. We are writing a query in this specific language
called PromQL, where you can leverage the dimensionality and search narrowly. How many
requests were 200? What you really would be interested in, how many requests were returning
500? How many requests crash the server? And you know, these are the queries that you'll be
eventually interested in. No reliance on distributed storage. I don't know if this is a pro or con,
but it is a single server node that are autonomous. You don't have distributed, you can't scale this
horizontally basically. Time series collection happens via a pull model. As I said, pulls from time to time. But if you want,
you can also push via a bunch of gateways. One that these guys have created is the push gateway.
Targets are discovered via service discovery or static configuration. You can either statically say,
## [14:30]
okay, these are my machines, some server.100xf.com/metrics, or you can do service discovery,
especially if you have, you know, auto scaling groups or a Kubernetes cluster. And lastly,
multiple modes of graphic and dashboarding support. You can create various sorts of dashboards,
both in Prometheus UI as well, or, you know, other tools like Grafana that you create charts on top.
So that's what, that's a brief of Prometheus. Now, let's write some code. You guys understand,
there's a metrics endpoint we need to expose now, and then we need to start Prometheus. And we need to,
you know, quickly see this locally on my machine. A UI like this, where I have an express application
running, people are hitting it, and I can query to see some stats, stats like, you know, how many
## [15:00]
200 status code requests happen since the beginning of the application. Let's try to code all of this
locally. We're doing it for Node.js, but you know, similar libraries you'll find for Golang,
and so on and so forth. So let's build this thing right here. Let's build a Node.js application,
where we have a bunch of routes, and then we'll have a slash metrics endpoint that can be hit
by Prometheus. Steps are fairly straightforward. All the code is actually here on week 25 or 26.
Week 26 prom. So you can go over here, Akashp is posted in chat. You can go over here and clone
## [15:30]
the repository, or if you want to code along, feel free to, we'll slowly build up what we're trying to
build eventually. If you feel like this is too slow, for a few people might already know, you know,
have interested in JavaScript already, or have already built Express application in the past. This is what
we're doing today. Until, yeah, nothing here is too difficult if I'm being honest. So if you think the
class is going too slow, feel free to, you know, go back to the recordings. Or we can do a, that's fine,
let's code slowly, slowly and go from there. First thing we have to do is initialize a TypeScript project.
So if you want to follow along, create an empty TypeScript project. Let me pull this on the left.
Let me open Visual Studio Code on the right. And let me create a fresh folder
## [16:00]
called week26live and open this in Visual Studio Code.
Once I do, let me initialize a empty TypeScript project, npm init-y, npxtsc-init.
And then let me do the standard things we do again and again. Change the rootdir to ./source,
change the outdir to ./dist. Once we've done that,
## [16:30]
let's install all the dependencies initially. They'll of course be express and @types/express.
If you're creating a simple Express application, let's just create a simple Express application,
not to worry about Prometheus before, you know, the next few minutes. I've installed the two
dependencies and then I can create a source/index.ts file where I'll be writing all of the code.
What code will I be writing? Simple Express application. Import Express from Express,
const app equal to Express, app.get/user, let's say. And then maybe if needed a post endpoint as well.
## [17:00]
That's it. App.listen 3000. That's how you create a simple Express application. The question is,
how do you start to monitor the time it takes for, you know, a request to come and go? Spoiler alert,
I'm almost 99% sure there is some library in Express that might be called, I don't know,
Prom Express. That gives you all of these metrics out of the box. That just hooks up to the app object
and gives you all of these metrics. We'll be writing all of it from scratch, but you don't have to.
Express most probably has a library that, you know, you can just do a app.use express
## [17:30]
prom or whatever that library is called and it will automatically start to export the necessary
things for an Express application. What are the necessary things in an Express application?
How much time does it take for a request to succeed? How many total requests are being sent?
So on and so forth. There might be a library that does this automatically. We'll be writing it from
scratch. How can I start to monitor all of my endpoints? How much time did it take for them to happen?
The answer is, you can write some code here. Let's say, you know, this also creates a user,
let user equal to something, name herkira age 20 and then does some expensive db operation. Then
## [18:00]
lastly, returns this to a user. So there might be a few things happening here. How can you measure
the time that it took for all of this logic to run? You can add a start time here, key const,
start time equal to date dot now. You can add an end time here, key const, end time equal to date dot now.
And you can do something like this. It took whatever, you know, end time minus start time milliseconds.
So you can do this. You can, in every end point of yours, have the start time at the beginning,
have the end time at the end and log it at the end of the file. Or you can create a middleware. You
## [18:30]
can create a middleware, let's call it simply middleware right now, which does what? It first
calculates a start time, then waits for the next function to run and then calculates the end time
and logs it. This is not correct completely. I'll explain very soon why. But you know, theoretically,
this looks right. Okay. I will first calculate a start time, then next will get called. What does
next do? It takes you to the actual route, which will do its things, store things in a database,
return to the user, and then control reaches here. You get the end time and you log it on the screen.
If I do app dot use middleware, that will begin to happen. Start time will log here. Next function
## [19:00]
will get called. Whenever this succeeds, control will reach here and then end time and start time will get
logged. This is not completely correct because if this is an async function, then we won't be awaiting on next.
If there's a DB call here, while the database call is happening, control will reach here and you know,
end time will get logged. So you can't really do exactly this. Let's do this for now, then we look
at the right approach as well. If we just do this much and if we ignore the type errors for now,
what have I done? I have defined my endpoints and I have said app dot use this middleware. What does
the middleware do? It first calculates the current time, calls next, which will actually call the route,
## [19:30]
which will do its thing and then calculates the end time and then logs it on the screen. We're not even
sending it to Prometheus right now. Let's see if this works. TSC dash B to build it. Of course,
it will give me an error, so I'm going to ts ignore it for now. We'll fix this very soon.
And then node dist slash index dot cs. If I try to hit any endpoint now, let's say I try to hit the
slash user endpoint. I get back the right thing. And also in the console, it logs, it took 10 milliseconds,
2 milliseconds, so on and so forth, keeps going up and down. So we've sort of implemented what we wanted.
## [20:00]
We have something that's printing metrics, but we don't want to print metrics. We want to expose them to
Prometheus. Let's do that next. Let's first fix this as well. As I said, this won't work for
an asynchronous function. And then we'll also introduce how to expose this to Prometheus.
Let's go back to the slides. Code looked very similar. We have a middleware that does whatever
it's supposed to do. App.use middleware, and if you run it, you see things get logged on the screen.
Let's add Prometheus to this. Let's see how can you create the endpoint that exposes data in this
format. Before that, we need to understand what kind of data Prometheus lets you export. If you saw here, there were various
## [20:30]
types of things. There is one thing called HTTP requests total, which looks like a counter. What
is a counter? Thing that keeps going up again and again. So HTTP requests total is probably the total
number of requests that happens, which probably lies in the very first category here. The first type of
metric you can store is a counter, which is something that keeps on incrementing as time goes by. What is
a good example of this? Number of HTTP requests that are happening. So what are all of these metrics
you see over here? They're all counters. They're going up by a certain number. They never go down. A counter
only goes up. Second type is a gauge. What is a gauge? It can go up. It can go down. So you can
## [21:00]
increment it. You can also decrement it. What is a good example of this? Measuring the current memory
usage. Memory usage can go up. It can also go down. So if we had a gauge here, we do not. No, we do
actually. Active requests is a gauge. The code is incorrect, which is why it's saying five over here.
Ideally, the number of active requests should only be one. What does active request mean? A request
that's currently not yet resolved. There is someone else on the internet who's hitting this,
who hasn't gotten back their response. They will lie in the active requests section. Another good
example might be the number of WebSocket connections you have. The number of WebSocket connections your
server has. Gauge is a good place to put it because that number can go up. That number can also go down.
## [21:30]
And lastly, the most difficult one to understand is histograms. If you have something, histogram samples
an observation and counts them in configurable buckets. Now, there are two new things we have to learn
here. Observation and buckets. Let's first understand these two will get to histograms soon enough,
but just to give you a brief, the thing that you see here are histograms. What does it say? It says,
the slash metrics endpoint took less than 0.1 milliseconds for 18 requests. The slash metrics
## [22:00]
endpoint took less than 5 milliseconds for 554 requests. And then again, the slash metrics endpoint
took less than 15 milliseconds for 554 requests, so on and so forth. All of these that you see here
are various buckets. It took less than 0.1 milliseconds for 18 requests, but less than 5 milliseconds for 554,
so on and so forth. Okay. Why is this data being stored like this? Why can't I store? Why do I need
histograms? Why can't I store? Okay. One request took 30 milliseconds, second request took 40 milliseconds,
so on and so forth. The answer is you can't make this page very big. You can't have, this isn't your
database. You can't have a million rows over here with million records of a slash metrics endpoint,
## [22:30]
but there was a request for 50 milliseconds. Then there was another request for 100 milliseconds,
so on and so forth. So you limit it to some buckets. I eventually don't want to know how many people got
30 milliseconds of latency, but I just want to know in some buckets, how many of my people are seeing very
good response times? How many of them are seeing slightly bad response times? How many of them are
seeing very bad response times? So for that, you create these buckets and only store that much data.
So even if a million users hit the slash metrics endpoint, there are like some 100,000 users who
are here, and then maybe 200,000 that were here, and then 500,000 that were here, so on and so forth.
## [23:00]
So that's what buckets mean. And one weird thing about buckets is they are cumulative,
which means there are 18 people that took less than 0.1 milliseconds, but there are 554 minus 18 people
that took between this and this. And then there are 554 minus 554, which means 0 people that took between
15 and 5, which basically means for most people, the latency is between 0.1 and 5. So that's why
these are all 554, because these contain everything on top plus the people who joined right now.
We'll discuss this again when we reach histograms. Let's first focus on counters and gauges,
and how can you add them to your application? The first thing we'll be adding is a counter,
## [23:30]
very simple, get back from histograms, keep things simple. Let me do a quick poll. How's the pace,
guys? Are we good to go? Either way we'll go, but just to understand. Okay, not great.
Let's take a small breather, guys. 79% isn't great. What do we need? Do we need a quick recap or
something else? Let's open chat. Let's take a small breather for five minutes. Small five minute,
call it a break, call it a breather. Recap. Histograms recap. We'll be getting to histograms
eventually. But let me quickly recap the types of metrics you store one more time without even
## [24:00]
implementing them. Counters, if you look at this, even though this is a very ugly thing to look at,
just focus on one line. This line right here. Kidab slash metrics endpoint that returned a status
code of 200 was hit 554 times. 554 people got back a 200 status code when they hit the slash metrics
endpoint. Similarly, the slash user endpoint, four people got back a status code of 200 and seven
people got back a status code of 304. What is 304? 304 means the page was cached. So if you refresh
sometimes, you don't get back 200, you get back 304. This is a counter. This number will only go up.
The number of requests will only increase the time. That's what a counter is. What is a gauge? A gauge says,
## [24:30]
what are the active people on the website right now? It could be 100 people who are currently sending
requests. It could be two people. It could be 10 people. So it could go up and down. And hence,
a gauge is used when you know a thing can go up as well as down. But the last thing, the most difficult
thing is histograms. Unfortunately, Prometheus, the way it works is, this is a long file. Here you have
to put all of your data. All your metrics need to be here. This cannot be a database. Prometheus
eventually is a time series database, sure. But your process in a very small file needs to expose
## [25:00]
all the metrics. So if you want to calculate KR, the slash user's endpoint, what is the latency here?
You will not store, for person one it was one millisecond, person two it was 100 millisecond,
person three it was 50 millisecond, so on and so forth. You will not have a million rows here.
Prometheus will go crazy trying to scrape it, right? With time, this file will become really long.
And hence, what the Prometheus guys said was, yeah, you can't store the exact value. Sorry,
it might be one millisecond, 100 millisecond, we don't care. Here are some buckets. These are user
defined buckets, you can define them yourself. Here are some buckets. Did the time it take, was it
less than 0.1 millisecond? Yes, it was. Okay, the count here is one. Was the time that it took for this
## [25:30]
request to be handled less than five milliseconds? Yes, it was. Okay. One, this number goes by up by one
as well, so on and so forth. But then let's say another request comes, which took 12 milliseconds.
Another request comes that took 12 milliseconds. Will it be able to increase this? No, it won't.
It is more than 0.1. Will it be able to increase this? No. Will it be able to increase this? No.
Will it be able to increase this? Yes. This is what our histogram buckets would look like after
the second request. Let's say the third request is, it took three milliseconds. Did this number increase?
## [26:00]
No, it did not. Did this number increase? Yes. There is now one more request that took less than five
milliseconds. Did this number increase? Yes. There is now one more request that took less than three
milliseconds. Did this number increase? Yes. There is now. Unfortunately, they stored it in a cumulative fashion.
God knows why. They could have totally done, okay, this is one, this is one, this is two, this is one again.
No. It accumulates. So if you ever want to calculate, okay, how many of them took less than 0.1 milliseconds?
The answer is one. How many of them took between 0.1 milliseconds? Two, five milliseconds? The answer
is one again. It's two minus one. Because one request took 0.5. Two took less than five. One of them
## [26:30]
is already here. And hence, you know, between 0.1 and five, the answer is one. How many of them took
between five and 10? The answer is zero. How many of them took between 50 and 10? The answer is again,
three minus two, which is one. So there were total three requests only. But these accumulate. Eventually,
the last one basically has everyone. The last one is usually infinity, which means zero. A request that
was less than infinity, which will be every request. But even if it's 50, you get the idea. It
accumulates up like this. That's exactly what's happening here. 18 requests took really long,
short time, less than 0.1 milliseconds. 554 minus 18 took between this and this. But total number of
## [27:00]
requests that took less than five. LE5 less than five, 554. Now 18 of them already lie here. And hence,
this number will be 554 minus 18. Eventually, when we need it. For now, this is just getting dumped
somewhere. But eventually, if you remember this chart, it kept on going up, right? But this chart is not
related to histograms. So let's not discuss the chart. Can we do one more poll now? Can we proceed
with at 7:45 now? Do we understand histograms? Eventually, we will code them. But do we understand
how to create them? We will also eventually understand why we have to break them down into
buckets. The answer really is because you don't really care about 80, good to go. You don't really
care about how many people have 0.55 milliseconds. You care about buckets. Care how many people
## [27:30]
were at less than 30 milliseconds. They're having a good experience. How many people are less than 500
milliseconds? They're having a really bad experience. So you can break things down into buckets. You
care about those buckets. Why do you need to do that? Because you don't want this file to become really long.
You don't want the metrics file to be really long. So every metric will get at max five rows.
And you will distribute your data there. All right. Let's start to write some code now.
Let's expose a simple counter to begin with. We want to expose the number of requests. Let's add logic
to counter. Number of requests. The throughput of our application. Remember, yesterday we did this in
Urelic. Today, we want to now create a row over here that says HTTP total requests with some labels.
## [28:00]
And what is the number of requests that happened here? No cumulative logic here. Simple counter. How do you
create it? Thankfully, Node.js has a library called PromClient or Prometheus Client that even lets you
expose your custom metrics. As I said, I'm sure there's a library out there that you just hook up with express.
And it all automatically exposes the right set of metrics for an HTTP server. Request count,
request times, so on and so forth. We are building it from scratch. For us, this is a custom metric.
What does custom metric mean? It means we have defined it. We don't want number of requests.
We could want twice into number of requests as well. It is in our hands. Let's create our very first
custom metric. Let's install PromClient here.
## [28:30]
Let's get rid of this middleware. Let's move it to a better file. So this is what our simple
express app looks like right now. No PromClient at the moment. No metrics either. I've gotten written
off all the logic. Let me create a new folder here called monitoring. Inside which
I will expose the very first middleware, call it request count.ts. What is this guy supposed to export?
It will export a middleware only. What is this syntax? You can also do export function request count.
## [29:00]
Something like this. Both of them are fine. What is this supposed to do? It needs to number one,
or it just needs to increase the counter. It doesn't need to do anything complicated. How do you do that?
You first have to define a counter. You have to use the Prom-Client library that we have just used
to define a counter. How do you do that? You first import client from Prom-Client and then you write
export. If you want to export it for now, we don't need to. Cons request count equal to Client.Counter.
## [29:30]
And what are the arguments you can give? I guess the same thing here and here. And method route
status underscore code. These are the three labels that we need on our application.
Client dot or new Client.Counter. There you go.
There we go. We have named it request underscore count. This name is what will finally appear
## [30:00]
here. HTTP request total. We have given it some help as in some description of it. This will also
appear somewhere here. If you search for help, there will be a bunch of comments that basically state
catcher. This specific counter key. This is the description. You can again use this in the future
in whenever you're showing things in a UI. And lastly, the most important thing. Okay,
what all labels do we want to divide the data on? As I said, it's multi-dimensional. If you saw here,
it did not just count total number of requests. It counted total number of requests with this method
on this route with the status code and then total number of requests on this method on this route with
## [30:30]
this status code, so on and so forth. So you can add as many dimensions as you want. You will later on
aggregate your data. It's not necessary. It will only always give you 615. You can say,
I want all the get requests. It will add all of them for you.
## [31:00]
Thank you.
## [31:30]
For now, we have three separate labels, you can also make this lesser, depending on, you know, your use case, whatever you want.
Now, what needs to happen here? Whenever the request comes, what needs to happen? We need to increase this counter by one.
The request count middleware, when the request finishes, does a request counter dot inc, doesn't matter, you can also do it, you know, to keep things simple, you can simply do request counter dot increment, method is this, route is this, and status quo.
## [32:00]
The method, if you even log all three of these, and you realize, this represents, you know, the method of the user request, could be get, post, so on and so forth, this is the route slash, you know, the path, and lastly, this is the, this status quo you can only get after the request has succeeded, and hence, you know, you can't do this, you have to wait, that's why, rest dot on finish is something you need to wait for.
If you don't wait for the response to come back, you don't know what this status quo will be, this will probably be null, and hence, you first have to wait for the request to finish, thankfully, the response object here, has an event listener that you can listen on, anytime the request finishes, is when you increment it.
## [32:30]
If you don't need status quo, then this is fine as well, if you want just this much, and you don't want to keep things simple, this is fine as well, you simply increment it, and call next.
What does calling next do? The control actually reaches the route.
So this is our final file, if you are following along, feel free to write it, most of it is in the slides, here is a more trimmed down version of it, okay, if a request will come, it will first reach this middleware, which will increment our counter, and then call next.
Akira, what does incrementing the counter mean? The metrics endpoint will just add a one to that specific, you know, method and route. What are we saying?
## [33:00]
If this method and this route, please add one to it, because a new request has come, so this will go up from 615 to, let's say, 616.
That's the first thing you have to do. I'm going to wait for 20 seconds, and then I'll proceed.
To quickly recap, we are dealing with counters right now. What are counters? That go up one by one, never go down.
How can you define a counter? You can use the prom client library, you can create a new client dot counter, and you can give it a name,
a help, which means, you know, some description along with it, and lastly, a bunch of labels, okay, this method, method, route, and status are going to be our dimensions.
## [33:30]
Then, whenever a request comes, we'll hook it into this middleware, ignore the start time, you don't need this, we're not logging this anymore.
We simply say, when the request finishes, whenever res.on finish gets called, we increment the response by the request by one, on this method, on this route, and then for this status code.
For our code, we completely ignore the status code, which is why we don't have to wait for the response to come back, or, you know, the response object to be resolved, because we don't need the status code.
Unfortunately, this status code will be calculated here, right, in the method body, and hence, you can't just use it up front, until the response has finished.
## [34:00]
That is why, there is a res.on finish here, but this is a simpler version of the same thing.
If I save this, TS, ignore this to keep things simple, but if you want types, they're present here in the slides, you can look at the types, and you know, where they're imported from, they're all imported from Express.
We export this, what is the next thing I have to do?
I need to tell the app, app.use, request count, which is coming from here.
That's all that you have to do, to start to call requestCounter.Inc.
We still haven't done one thing.
We haven't done app.get slash metrics.
## [34:30]
What should happen whenever the metrics endpoint is called?
We still need to do that, but we have hooked up a middleware, which will be called.
Every time any request comes, this will be called, and the founder will go up.
Let's lastly expose this metrics endpoint, which again, the prompt client library gives you a function called client.registers.metrics,
which will basically export all the metrics that you can just send back to the end client.
You just need to import the client at the top.
So import client from prompt client, and then anytime a request comes to slash metrics, you need to return the content type as well.
## [35:00]
You can also hard code it to whatever this is.
I think this is going to be, I don't know, probably text plain text, something like that.
And then client.register.metrics is the function that gives you all of those metrics that has access to catcher.
There's a request counter, and then, you know, you return that to the user.
If you run this, tfc-v and mode.register.index.js, and you try to go to locals.com3000.metrics, you see an error.
It says, cannot read property of undefined reading path, probably happening in the middleware, path, request.path, I guess.
## [35:30]
Let's try that one more time.
The route needs to be not request.route.path, it simply needs to be request.path.
There we go.
You can also write this more foolproof logic if you want.
Either sign.
I think this depends on the express version you're using, whether or not request.route is, request.route.path is valid or request.path is valid.
Let's try that.
Let's go to slash metrics, and now, as you can see, it says one request has come to the slash metrics endpoint.
This is sort of, unfortunately, vague.
You don't ever need to track this, so, you know, you should ideally just ignore increasing the counter if a request has come to slash metrics,
## [36:00]
because this, of course, will only be hit by Prometheus, right?
No human will be hitting it.
You don't have to actually pull this specific or, you know, worry about this specific endpoint.
But if I open localhost colon 3000 slash user, and refresh this a few times, and then go here,
you will see it says seven requests to the slash user endpoint.
Okay, converting this into times these data is taken care by someone else.
You just have to export your metrics.
That's exactly what we're doing here.
We're able to export the number of times a certain endpoint was hit.
The same thing is happening here for, you know, a more foolproof application with a number of endpoints are much higher.
## [36:30]
Some bots are running that are trying to, you know, hit this specific.
Most obvious is a vulnerable endpoint.
There's some bot running there that's trying to hit it.
And, you know, trying to find a vulnerability on the system.
But for us, our application has two counters right now.
Fairly simple application.
Are we good to go, guys?
Let's do a pull.
Do you understand counters?
Oh, we don't understand counters.
Okay, 80%.
Quick three-minute Q&A we'll do.
Also break for people who need it.
## [37:00]
Start is open.
Any specific question or do I need to recap?
What are you, what are you using to export metrics in 100x.com slash metrics?
You mean, so there are no metrics being exported on this website.
That's your question.
That's why it isn't even on this.
Recap, recap, recap, recap, recap.
Okay.
Can we have from this next application?
You indeed can.
You have to write similar code.
You just have to make sure.
It runs on server.
It should be the server component.
Everything else should be exactly the same.
To recap counters, if you ever want to calculate the number of requests or, you know,
eventually create a graph that looks something like this.
## [37:30]
Sorry, not this.
This, how many requests are coming to our service?
Maybe you want to boast of your friends.
We received a million requests in 2023.
So you need to keep a track of these, right?
How can you track them?
The answer is you can expose these endpoints on your specific application or not.
Expose these stats.
And what is the stat that you need right now?
Counter only goes up and hence you need to create a counter.
How did we create a counter?
Prometheus, thankfully, exposes a client.counter class that you create a new instance of.
You give it a name.
Whatever name you give here is the name that appears here as well.
## [38:00]
You give it some help text.
This specific request count.
This is the description for it.
And lastly, you give it some label names here.
Method and route are two things that will exist on every route of yours.
And then lastly, for every metric of yours, whenever you're increasing the counter now,
when you call requestCounter.increase, you tell it increase by one on this method and on
this route.
And hence, that is exactly what you see on the left.
Anytime there is a getRequest to slash metrics, as I'm refreshing this, there is a
getRequest coming to slash metrics, right?
And you can see the number is going up.
More and more people are visiting this.
That's how you can keep a track of your total number of requests.
And this is a counter because it only goes up.
## [38:30]
That's what a counter is.
Let's go to a gauge next.
And then I'm happy to take a pause and breathe for a bit.
You know, take a break as well.
Let's try to complete.
Oh, we have to understand.
Structure the application a little bit better before we reach the gauge.
Let's not worry about that.
Let's directly go to the gauge.
And then I will share maybe a little bit as to why I want to structure the application
a little bit better.
Let's go to the gauge.
Let's say you want to track the number of active requests.
What is an active request?
A request that has currently reached our systems, but not been resolved.
## [39:00]
I repeat, anytime a request comes to, you know, app.get user, when the request is here
or here until it has responded back to the user, that is an active request.
This is something you usually don't track for HTTP servers.
You track it for WebSocket servers.
What are the currently total number of active WebSocket connections I have on this server?
That can go up.
That can also go down.
And hence you use a gauge over there.
How can I replace, let's say, we just, in the same file here, try to create a gauge now.
Rather than creating a request counter, I will create a request gauge, let's say.
That's the variable name.
## [39:30]
And rather than doing a client.counter, I will create a fresh gauge, which again can have
the same properties.
A name, which could be, what are we trying to call again?
Number of users.
So I'll call it active user gauge.
I will call this active underscore users.
And then some help.
Total number of users whose request hasn't yet resolved.
And then let's say we do it again on, you know, this method and this method.
How can you calculate this?
How?
When should you increase this?
When should you increase this?
The answer is, whenever a request comes, control reaches here.
## [40:00]
You need to increase this.
Now there is an active request that is being handled.
So over here, you can do a request active user gauge dot increment on this method and this
round.
And when the thing finally resolves, rest dot on finish.
Whenever this next function gets called, it eventually does its thing, responds back to
the user.
Whenever that happens is when you decrease it by one.
You want to make sure it goes up when a request is being handled.
But as soon as the request handling finishes, you want it to go down as well.
That is how a gauge works.
Let's see if I replace this.
## [40:30]
I'm still using it right here.
The name isn't the best.
It should be called, you know, active user gauge or something.
But this is fine.
Now if I run this again, and try to look at the stats, it says active users is a gauge.
Method get route metrics.
There is one active user here.
Unfortunately, this will always remain one when you're hitting the metrics endpoint.
You yourself are the active user.
But if I go to another, you know, this thing here, another URL here, it will go up by one.
And then, you know, after the request response, it will go down by one.
And hence it says zero over here and zero over here.
## [41:00]
Unfortunately, it will be very hard for you to recreate.
Yes, I refresh and immediately I see an active user.
But you get the idea.
For some small time, this gauge value is actually going up by one.
And then, you know, it's eventually going down by one as well.
You can put some logs here.
Or you can, you know, let's add a small set in the set time out here.
We will only decrement this after 10 seconds.
That way you can see the request go up.
And only after 10 seconds of the request finishing are we decreasing it by one.
Let's say you're measuring the number of people that were active in the last 10 seconds.
Or the number of requests that were active in the last 10 seconds.
Then you would defer the decrement by 10 seconds.
## [41:30]
If I now restart the application.
If I now go to slash user and refresh metrics again, you can see user says two.
Eventually, this will go back to zero.
But since I opened user in two cases and the gauge got incremented but hasn't yet been decremented.
After 10 seconds, it goes down to zero again.
So do we understand counters and gauges?
I will take a break after this and happy to recap.
But let's do a quick poll.
Can we understand these two slides?
One on gauges.
This is how you create a middleware.
Where whenever, let's just, oh, 78%, 78%, all right.
## [42:00]
10 minute break guys.
So we take a break until 8.15.
Next 10 minutes, let's discuss what's up here.
You know, let me look at Q&A for, sorry, chat a little bit.
Gauge versus counter.
Counter will only go up.
You cannot decrement a counter.
Gauge can go up.
Gauge can go down.
Why can't there be more than one active requests?
There can be.
There can be 100 active requests.
I said it's very hard for you to humanly create them.
Okay, I go here.
I refresh.
By the time I come back and refresh here, that request has become inactive.
But of course, in the real world, there will be 100 active requests.
## [42:30]
Matrix endpoint doesn't show anything for you.
Try to debug it.
Try going here.
Go to the matrix endpoint.
Send your own thing from here.
Press or send.
Send your own data from here.
Do you see this?
If you don't see this also, then maybe try commenting out the app.use.
Maybe your middleware has a bug.
Maybe you're not calling next.
It's probably just like Splunk.
No idea what Splunk is.
It's a Cisco product.
Probably.
I don't know.
Splunk, Cisco.
Can you open chat?
Let's keep it open for a while.
## [43:00]
All right.
Please explain route.
Okay.
So this part right here, as you saw, I just simply wrote rec.route.path.
Sorry, rec.
Yeah, exactly this.
This is what I initially wrote.
But if you log rec.route, you will see this is undefined.
In some older version of Express, this was defined.
In a new version of Express, rec.path has your actual, you know, route.
And hence, to ensure backward compatibility.
Some of you might be using the old version of Express.
I'm using the new version of Express.
And hence, what we say is, if request.route exists, this is called the ternary operator.
## [43:30]
Maybe you've not heard of, like, tried this.
So you can also do this.
Let route equal to null.
If rec.route exists, then route is equal to rec.route.path else route equal to rec.route.path.
And you can simply use route over here.
This is just another way to do an if-else.
It's called the ternary operator.
In a single line, you can do all of this if-else logic.
But what you've written, that's fine as well.
All right, this is done.
Look at chat one more time.
Great question.
Is exposing the endpoint, say, from a security perspective, or shall it be allowed on an ACL
## [44:00]
basis?
Because always highlight an endpoint, yes, you will have 100 types of authentication over
here.
At the very least, you will check.
If request dot, you know, whatever, headers dot secret is not equal to some secret, you
will not allow anyone to hit this endpoint.
You will have some basic authentication, maybe even more complicated authentication here,
to make sure this is not exposed to the world.
Is Prometheus created in-house, creating an in-house variable to store data?
Can we create a counter class of our own end to this?
No.
I mean, you can.
If you can create your own counter class, and then eventually export it like this, the
## [44:30]
goal is, okay, final thing should look like this.
It should follow this.
I would assume this is Prometheus query language syntax.
If you can maintain the counter yourself, and finally export this file yourself, the shape
of which looks like this, then you're good to go.
You don't need Prometheus client at all.
The thing that the Prometheus client gives you is exporting this in this format, you know,
in this specific query language.
If you can do that yourself, you can create your own set of counters.
You don't have to use the library at all.
If this data structure only works for Prometheus, while migrating from Prometheus, Grafana,
and low-key data.com, will we need to structure our application?
Yes, you will.
I would assume there is a way to convert this into a format that can be understood by other
## [45:00]
monitoring services, or, you know, this language is being understood by a bunch of
other monitoring services that came.
But yes, if you want to move from here to there, or there to here, there is, you know,
some effort required in how you're exporting data.
How do these guys make money when they're cell phones?
Like most open-source companies, consulting, helping with a company set up, they have their
own cloud sometimes, you know, you go through.
How does MongoDB make money?
MongoDB is also open-source site.
There are ways to make money as an open-source company.
All right, we'll come back to this question.
Okay, let me quickly recap what we have done, and then let's defer a few things to an offline
## [45:30]
video.
Let's understand histograms and the final code, starting Prometheus.
Let's try to just cover this much.
Let's try our best to cover everything before Grafana, and then let me cover Grafana in
an offline video.
To recap from the beginning, today, we thought of learning about a very new stack, not a new
stack, like something we've not learned until now, for monitoring.
The stack is called the Prometheus and Grafana stack.
How does it work?
Before we got there, we understood what is monitoring.
It lets you create charts like this.
That's exactly what we're aiming for today as well.
Okay, by the end of the class, we can create, you know, some charts that I already showed
you in the beginning of the class on grafana.hundexsteps.com.
## [46:00]
Today, we'll just be focusing on Prometheus.
We went through the Prometheus architecture.
Okay, if you have an application, be it a Node.js application, a Golang application, or your
full machine that wants to export its metrics, things like CPU usage, storage,
you need to export it a certain way.
You need to export it in a syntax that looks something like this.
And once you do that, Prometheus can start to pull them from time to time and maintain
a time series database over here.
Given this time series database, a Prometheus UI can, you know, pull it and store things
here.
That is what, that is what, that is the architecture of Prometheus.
## [46:30]
Then we discussed, let's create an express application that starts to export some of these
metrics, specifically things like these.
If the total requests that have happened on this endpoint with this status code, how many
of them are there?
Or the total number of active users on the website.
The people who are trying to hit the website, we haven't yet gotten back a response, whose
request is currently stuck on the server in some database call, let's say.
We try to cover both of them.
We realized this number only goes up.
The number of requests will keep on increasing as time goes by.
And hence this can be a counter.
And similarly, this thing can go up, but can also go down as people, if no one's using
an application, this will be back to zero.
## [47:00]
If a hundred people come together, your database becomes very slow.
Then there might be a hundred active users on your website.
So since this can go up and down, it can decrement as well.
This will be a gauge.
This will be a counter.
How did we create a counter?
We use this library called prom-client.
That lets you create a counter like this.
Const requestCounter equal to new.
Client.counter.
You give it some metadata.
But most importantly, you give it your dimensions.
Here I want you to segregate data based on method, route, and status code.
And then whenever a request finishes, or in our case, we made a simpler version, even before
it finished, we did a requestCounter.int, which means incremented by one.
## [47:30]
Whenever control reaches here, this event listener will get registered.
Next, we'll get called the endpoint would do its thing, and then you'll control it reach
here.
The thing would get incremented by one.
Then the most important thing was that we, number one, registered this middleware as well.
We did an app.useRequestCounterMiddleware.
And then we did an app.get slash metrics.
If anyone is trying to hit the metrics endpoint, they should get back all the metrics that come
from the same client, prom-client.
And by the end of this, we saw a page that looks like this.
Yeah, the slash metrics endpoint was hit with a get request 17 times.
The slash user endpoint was hit with a get request 6 times, so on and so forth.
## [48:00]
That is how we created our first metric, which was a counter.
The second metric that we had was a gauge.
What is a gauge?
It lets you increase as well as decrease.
That's the only difference.
There might be some other difference actually, but the bare minimum difference that you need
to know is if something was up and down, you use a gauge, you cannot use a counter.
We created a gauge.
We gave it a name.
The number of active users that you have.
Maybe you don't even need to know them on a route-by-route basis.
Okay, how many people are hitting endpoint A or endpoint B?
You can use them globally as well.
That's exactly what's done here.
This is why you look at it.
Active users has no dimensions.
It has none of these.
Single active requests, which is the number of requests that are currently active.
We created the, okay, we did it a different way here for better structuring.
## [48:30]
But if you remember in Visual Studio Code, the way we did it was, we defined the gauge.
We added labels as well, which you know, feel free to remove.
And then we can simply increment the gauge over here.
What is over here?
Whenever a request comes and this middleware gets called, we increase it by one.
Whenever the request finishes, it triggers this endpoint where we can decrease it by one.
That is how we have created a gauge.
Only two things we have discussed.
Creating a counter, creating a gauge.
Next thing is a little difficult.
We'll probably just do that and call it here.
I'll do even Prometheus in an offline video.
And I'll probably start from scratch and explain everything.
## [49:00]
So, seems like this is a heavy class.
Happy to, you know, redo it in an offline video.
But let's try to finish histograms a bit.
And once we do finish histograms, let's open it up for questions.
All right, I'm going to proceed now.
But as I said, if you know, you're at a point where you can't understand,
there will be an offline video that will start from scratch and cover everything.
Let's get into histograms next.
As I said, there might be some metrics that you need, you know, that can have infinite values.
This can only go up and down.
Active user count will go up by one, go down by one.
Total number of requests will, you know, become, keep going up, but it'll be a single number.
But if you want to calculate time, for example, the amount of time it took for a request to be resolved,
## [49:30]
if I'm going to localize for a 3,000 slash user, might take one second, might take 0.1 second.
Every time it'll be different.
How do I store this on this page?
Do I have a million rows over here for a million requests that came?
Or can I somehow create buckets?
What is a bucket?
Something like this.
Here, how many requests took less than 0.1 millisecond?
Let's say 10.
How many took less than 5 milliseconds?
50.
1 second?
100.
Infinite, which means how many requests eventually got resolved.
It doesn't matter in how much time.
120.
I can store data like this as well.
I can just have 4 rows in my final thing.
## [50:00]
Over here, as you can see, I have 8 rows for the total number of time that it takes for the slash metrics endpoint on a get request that we turn on 200 status code.
I can have infinite of them, but I just say I'm worried about the buckets only.
Because eventually my query will also not worry too much about 3 tha to 5 tha.
I don't care if it was 2 milliseconds, 3 milliseconds, or 4.
I care how many people are doing very good, how many people are doing good, how many people are doing okay, okay,
and then how many people are doing really bad when it comes to the latency.
So we break them down into buckets.
If you break it into 4 buckets, you will see 4 rows over here for every route.
If you break it into 10 buckets, you see 10.
Okay, what if I create million buckets here only?
## [50:30]
Then you're shooting yourself in the foot.
That's the thing that we're trying to avoid.
Okay, mota, mota, how much do you need?
How much is good enough metrics for you to collect?
The answer is you find some, you know, good middle ground.
And then you store data like this.
The only thing to keep in mind is, this data is cumulative.
What does cumulative mean?
It means it adds up.
This has 10, which means the number of requests that were less than 0.1 milliseconds are 10.
There are 10 requests here.
But if this is 50, it means 10 are here and 40 are here.
The total number of requests here are 50.
10 are here, 40 are here.
And 50 lie between 5 millisecond and a second.
That is why this is 100.
## [51:00]
And then 20 lie over here between 1 second to infinity, which means they took more than 1 second.
20 is the total of our requests there.
So, this data is cumulative.
And you sort of use it that way.
Do we understand this?
Can we do a poll?
Cumulate your data, we understand.
If you look at the requests here.
19 requests that took less than 0.1 milliseconds.
594 requests, which is, you know, this number, minus this number.
That took, and it was great.
That took this much.
And then, you know, basically zero requests that are between 5 and 15.
Zero requests that are between 15 and 15.
So on and so forth.
Let's understand how can you create a histogram mix.
How can you export data like this?
How do you use this data for a chart is something we'll get to eventually.
## [51:30]
But let's understand.
If you have this data that's, you know, very vague in nature,
can be 0.10.110.2.
How do you create a histogram for it?
The answer is, again, it exposes something called as a histogram.
But the inputs you need here are not just the name
and some helper text along with it and some labels.
You also need to define the buckets over here.
What are these buckets?
These things right here.
What are your checkpoints on which you worry about data?
Number of people that had less than X, Y, and Z.
You have to define those buckets over here.
And then you can just, you know, again, do an increment, decrement.
That part is straightforward.
You can't do an increment, decrement.
You have to do an observe.
We'll get to what that is very soon.
## [52:00]
Let's bring a histogram into our code-based text.
In the same middleware, let's replace the gauge with a histogram
for the total time it takes for a HTTP request to happen.
How do I calculate that?
I first need to calculate a start time, which is date.now.
And when the response ends, when the request finishes, is when you can calculate.
And any time, which is also date.now.
And then you can do HTTP request, millisecond, whatever, dot observe.
You are now, you are not increasing or decreasing.
You are observing a specific metric.
## [52:30]
With, you know, these inputs.
With these dimensions, okay, the method was, the ec.method, the route was, the ec.path or ec.path.
And the status code or the code was x.status code.
And the second argument you give it is the total time it took, which is end time versus start time.
This will be, you know, 0.1 millisecond, 1 millisecond, 2 millisecond based on how much time it takes for this specific next function to, you know, eventually resolve.
Database, maybe data goes, fetches happen, everything happens.
## [53:00]
Then control reaches here.
We observe, okay, this time happened.
This time could be 0.11, 0.123 or, you know, 1000 milliseconds, so on and so forth.
If I save this now and try to rerun it and go to the metrics page, it says access was denied because I added a check over here.
Let me remove it.
And right now, you see nothing.
If I refresh, you see a bunch of buckets are created.
Here, 0.1 milliseconds, it took one request, less than that much time.
It took five requests between 0.1 milliseconds and five milliseconds.
## [53:30]
It took one request between five milliseconds and 15 milliseconds, and then, you know, everything else is seven.
This is the total duration of, you know, what, this is the actual total duration.
You also store the cumulative duration.
0.1 plus 2 milliseconds plus 4 milliseconds.
If you add them up, that adds up to 23, and this is the total number of requests that went out.
This becomes useful when you want to find the average.
Okay, what is the total average time it took for any request to be handled?
But do we understand how to generate metrics?
More specifically, a histogram metric.
Let's quickly recap it.
You use the client.histogram, which is something that the prompt light exports.
## [54:00]
Again, you can do this yourself.
Someone asked, can I create this yourself?
You can.
You can write logic over here.
That checks, does this lie in the first bucket or the second bucket or the third bucket and stores it in some sort of a class.
And whenever you're exporting, you export your own, you know, better version of this right here.
So you can do this yourself as well.
But we have done it using the prompt client library.
And how do you use the prompt client library?
You create a histogram and you do a histogram.observe.
These are the dimensions.
And this is the net time that it took.
If you want to keep things simple, you remove the dimensions.
You're like, I just want to find how much time any request takes.
It doesn't matter if it's a get or a post or what the status code of it is.
## [54:30]
So if you do this and read on the application, if you refresh, you see, they're not being divided based on you.
There's only one thing here, one dimension here, which is the ones that are less than 0.1, the ones that are less than 5, the ones that are less than 15, so on and so forth.
The other dimensions went away.
It doesn't matter if it's a get request, post request.
It doesn't matter if it's to slash metrics or if it is to slash user.
We are simply calculating the total number of requests or like total time on any request irrespective of the dimension.
That's how you create a histogram.
Do we understand the histogram?
Can we do a poll?
## [55:00]
Oh, great.
So this is great.
We're only at 824.
85% is great.
So let me cover the next slide as well and, you know, take you guys through.
If you have a decentish application, you know, that looks, that basically exports a bunch of endpoints.
As you can see now, prom.xf.com exports a lot of things.
How can I start Prometheus?
How can I start this thing right here?
And, you know, start to plot them a little bit.
Let me give a little bit of belief into it and then, you know, have to take a positive link.
We have done this until now.
We have one service which is exposing a slash metrics endpoint.
## [55:30]
We now need to actually start Prometheus.
Halkyat, you don't use the prom client library.
Yes, that is a library.
That simply lets you export metrics a certain way.
It lets you export metrics this way.
It does not actually start Prometheus.
It does not store your data anywhere.
It expects someone to start and ask for the metrics from time to time.
We need to now start this thing over here.
We need to start Prometheus locally.
Can you start it without Docker?
Yes, you can.
You can install it from source, get the library on it.
Or you can use our favorite friend Docker.
We've used it many times to pull this data, to start Prometheus locally without, you know, actually installing it.
## [56:00]
So, you know, feel free to do either.
Here is the way to do it using Docker.
You, number one, have to create a config file called Prometheus.yaml.
And this will have a bunch of your configuration.
This is a really small one.
You can put 10 different things here.
For example, you know, if you want to alert via emails, you will put your SMTP credentials here.
If this specific target has some sort of authentication, you'll put your headers that you need to send along, so on and so forth.
Since ours is an open application right now, running on localhost colon 3000, this prom.yaml is a valid YAML.
What will it do?
It will, every 15 seconds, pull localhost colon 3000 slash metrics.
It knows that's the default endpoint.
## [56:30]
You don't have to write it here.
If you have changed the endpoint to something else, then you have to add, you know, a bunch of other keys here that explain this is the endpoint to hit.
You create this configuration file, that's step one.
Let me create that right next to this code.
And the second thing you have to do is actually start Prometheus and tell it, this is where the YAML file exists.
So if you look at the Docker file, the Docker command, it looks like this.
It says Docker run port mapping because 1990 is where Prometheus finally runs, so prom.xf.com, that process starts on 1990 by default.
## [57:00]
A volume for ./prometheus.yaml to map to /etc/prometheus/prometheus.yaml.
We're putting this file over here.
Basically, you can make this easier by creating a Docker file and, you know, copying over the file there, or you can just create a volume that sort of points to the Prometheus.yaml file from inside the container.
And then lastly, we're starting this image right here.
It won't work yet because in another terminal, I need to start my Node.js applications.
Now that this is running, we have this as well.
Let's try to go to localhost:1990.
## [57:30]
And you will see, I see some sort of a UI, it says Prometheus here, I don't know what to do with it, but is it currently working?
I have started this inside Docker and my localhost:3000 is running outside of Docker.
This is not containerized.
This is containerized.
If you go to status and targets, you will see it says nothing exists on HTTP colon slash localhost:3000/metrics, even though if I go here, something does exist.
Can you guess what is wrong here?
And why is my Prometheus server not able to visit my main server, my Node.js application?
## [58:00]
Anyone in chat?
Network admin application, right?
Yes, you will have to add a network that is correct.
To quickly recap, if you go back to the Docker class, if you start a container and do a localhost:3000 inside, this localhost points to the same container.
This container does not have anything running, your Mac machine has something running.
Your container can't talk outside your container, localhost there does not mean Mac machine.
It means the same thing.
And hence, you can do a few things.
You can either containerize the application, you know, add them to a network and make sure they can talk to each other.
That's the easiest thing that you can do.
That's what I've done here as well.
I created a Docker file for my Node.js application from Node.20.
## [58:30]
This is the working directory, copy over package.json, run npm install, copy the rest of the files, expose port 3000 and then this should be npm or node index.js.
So let me copy this and, you know, create a Docker file right here.
This should be replaced with Node.dist/index.js.
Ideally, there should be an npm run build here as well or, you know, tsc-b here as well.
I'm just ignoring that for now.
Since we're just copying everything, we'll copy the dist.
But ideally, since this is a TypeScript application, you should do a tsc-b and only then will you be able to do this.
Then we create a Docker Compose file.
## [59:00]
We create Docker Compose.yaml where we have, you know, two services.
Now, if you're not in Docker Compose, this might be a little hard to understand.
But we start two services in a single Docker Compose file.
What does Docker Compose mean?
It means start multiple services, compose multiple services together.
We say this should build using the Docker file in the root folder.
What does build.meanl means?
Pick this Docker file and build using it.
This is the port mapping for our application.
This is the networks for our application.
We have created a fresh network called monitoring.
Why did we have to do that is a question I will leave at the end of the class.
## [59:30]
Because if you have Docker Compose, if you remember from the class, you don't have to create networks.
Everything is automatically connected via a default network.
But I still created a network here at the bottom.
Just how we, if you remember in the past, I've created volumes.
You know, whatever, Prometheus data, let's say.
I created a network and I'm attaching both my node app as well as Prometheus to the same network.
How does Prometheus start?
It simply starts this image and we have a volume over there so that the current folder, which has Prometheus.yaml, gets mapped to /etc/prometheus.
This is not great.
This means my full folder, I'm mapping here.
My source code also I'm putting here, which we don't need to.
## [60:00]
We just need to put the Prometheus.yaml file.
And then this is the port where it starts.
The key thing to notice here is these guys, since they're part of the same network,
they can talk to each other.
But do you remember how services can identify each other inside a Docker network?
It was using their names.
So I also have to replace in Prometheus.yaml, localhost with a node-app.
What does this even mean?
Is this a website like google.com that you were able to write node app over here?
No.
Anything that you see, be it localhost or google.com, effectively is a domain name that points to something.
If I do ping google.com, it points to this domain name.
## [60:30]
If I do ping localhost, it points to this domain name.
And similarly, inside that container, if you try to do a ping node-app,
it will be able to find the IP of that specific container and talk to it.
That is why localhost will not work here, but node-app will.
Why is it node-app?
Because that's what we named it here in the Docker container.
If there are two things connected to the same Docker network, they can talk to each other using their names.
Their name is also the IP of the other container.
If I run this now, docker-compose up.
What does this command do?
This command will start both the services.
## [61:00]
It will start the Node.js application.
It will also start the Prometheus application.
And I've already said, Prometheus.yaml, this is where you will find the, this is your target, this is where you will find the metrics that you're trying to find.
If I do docker-compose up.
Taking a long time.
Alright, it says network has been started, container has been started, container has been started.
## [61:30]
There is also an error.
Port is not available.
That is because I had this running in another terminal.
Let me turn this off.
Let me try this one more time.
And now things seem like things are up.
If I go to localhost colon 3000 now, I do see everything.
If I go to localhost13000 slash metrics, I do see the metrics.
Seems like they're doing that thing.
If I go to localhost colon 1990, I see the Prometheus dash code.
If I go to the status and click on target, it says, this thing is up.
## [62:00]
Node dash app colon 3000 slash metrics is up.
It is able to discover the node container.
I won't be able to.
My server pay node dash app means nothing.
But from inside the container, from inside this Prometheus container, there is another container next to it.
And they can talk to each other by using this sort of addressing.
For that specific container, for the Prometheus container, the Node.js container can be found out at node dash app.
That's how our Prometheus is now scraping data from time to time.
What was the architecture?
We have started this now.
We have given it another source.
It's pulling metrics from there.
And, you know, we can now query on top of those metrics.
## [62:30]
If I go here to Prometheus and write, you know, what are our metrics?
HTTP request duration bucket.
I can see all of those buckets and, you know, how much time was present here.
If I go to the graphs, I can also graph out each and every request and how it goes up over time.
What we need to do eventually is, you know, add better graphing, not just have cumulative graphing.
We don't have anything else here right now.
But let's say, you know, total request duration sum, HTTP request duration basically count.
There you go.
If I add this specific metric, which, you know, we dive a little bit deeper into as we go to the offline video.
## [63:00]
This metric is the total number of requests that have come.
And if you see, it keeps on going up.
It will keep going up and right.
This is not the rate of the number of requests.
This is not the rate at which the requests are going up and down.
This is literally the total number of requests, which will always go up.
So we will eventually understand how can you, you know, get the rate or, you know, as you can see now,
that there were some requests, then no one was sending requests, then more people were sending requests.
How can you convert this, get the slope of it basically and, you know, make dumb graphs like this.
And then we will understand about Grafana and how you can make, you know, slightly better graphs that look something like this.
By the end of it, we'll try to create these sort of graphs, which are, you know, the number of requests that the user sent per second.
## [63:30]
As you can see, this is constant.
This is, or here, the number of requests to metrics is constantly going up to the right.
But you can also find the metrics requests per second, which will go up and down based on, you know,
the number of requests that happen.
If you look at this number of requests to metrics per second, it is 0.0667.
This number is also 1 divided by 15.
So what does that tell you?
Okay, 1 divided by 15 is 0.066.
And the number of requests per second is also 0.666, which means this endpoint is indeed being polled every 15 seconds.
And that is how, that is the interval that we had over here in Prometheus.yami.
15 seconds was the interval.
And indeed, in a single request, 1 divided by 15 requests are happening on the metrics endpoint.
## [64:00]
That is something you can see over here.
That's a brief of, you know, monitoring using just Prometheus for now.
There's a lot to do next, but let's, you know, take a pause here and cover this in an offline video.
Going to open chat now if anyone has any questions.
How's the pace?
Overall, 10% slow, 80%, 70% perfect, and then 22% fast.
So not a lot of people slow, which is great.
But that means, great.
That means offline videos are going to be much more, you know, well-paced, structured.
Thank you for the feedback.
20% feels fast.
Thank you for the feedback.
20% is a little too much.
All right, guys.
Opening it up for questions, class or otherwise.
## [64:30]
Chat is open.
And if you want to understand everything, don't have any questions.
Of course, we need to drop off.
The class, we'll pause here.
All right, start from the top.
What is the limit of the small file?
There is no limit.
Let's Google it.
I don't think there's any limit.
How big can slash metrics be in Prometheus?
I'm doing a project where I'm wondering if it's good practice to let Prometheus servers create all these metrics.
If not, you know, it's basically a lot of them.
## [65:00]
Why Prometheus can manage many metrics and services?
It all depends on hardware, mostly CPU, disk speed, and network.
So with many metrics, memory might become important.
I would say having multiple Prometheus is easy to get Prometheus to scrape from different devices.
So basically, there's no limit.
But, you know, if you have a machine, it will work if you have a small machine, it won't.
To name some production ready, you must have practices in Web3.
Like Shamir Secrets, MPC, indexing, blockchains.
Depends on the use case.
For example, you know, the ones that you've mentioned, Shamir Secrets, MPCs, are required for private key management.
If you want to create a website where people can come, log in with Google, log in with phone number,
and then, you know, have a friend that can verify, then there are also Shamir Secrets are used.
## [65:30]
This is this website, there is all money, magic bottling, kind of something like that.
That lets you do, you know, crypto wallets, we just log in with Google.
Another good use case came to my mind and went away.
That was related to...
It was a good one.
Indexing comes in mostly everywhere.
If you're creating a wallet, if you're creating an exchange, if you're creating an application where you want to show transaction,
if you're creating a block explorer, if you're creating a social media website,
you have to index the blockchain.
You have to store all your relevant data in your SQL database and not, you know, keep it in the RPC again and again.
What are all the big things that you build? I guess that's your question.
What are the difficult things to build other than, you know, simple things?
Something came to my head, went away.
## [66:00]
I'll think for 10 more seconds and then I'll proceed.
Yeah, sorry, went away.
If it comes back, I'll reply.
What if the server goes down?
Can we start from zero?
Yes.
Can we start from zero?
You can export metrics before server goes down and re-import them.
But the good thing is, you worry about the rate.
You don't worry about total number of requests.
So the total number of requests will not go down to zero.
For one second, you will see a very bad, you know, spike on your metrics.
Yeah, there were minus million requests per second on this end point.
But then, you know, again, start from zero.
Since you only worry about the rate of requests and not the total number of requests,
## [66:30]
you will spike down to zero, you'll see an anomaly in your graph and then, you know, it starts again.
Why do we have the Prometheus.yaml file?
If you start Prometheus, look, it is the configuration file for Prometheus.
Prometheus, you can tweak a bunch of things.
For example, you might have multiple targets.
You might have this application deployed on backend1.100xf.com and backend2.100xf.com.
And hence, you need to make sure your application is, you know, you need to tell this to Prometheus.
Where do you scrape from?
Or, as I said, if you want to alert in Prometheus, you might have to send an alert via email.
How will it send an alert via email?
Unless it has, you know, some SMTP credentials.
So, you know, you might have to give an SMTP underscore creds, which has, you know, username and some passwords, so on and so forth.
## [67:00]
So, it's a configuration file for Prometheus.
When Prometheus starts, it picks up the configurations from it.
It's like your .env file where you put your secrets, right?
This is the endpoint you have to.
This is my secret for XYZ service.
Similarly, this is the scrape interval, how often it needs to, you know, scrape.
You might ask yourself, why not do it in the UI?
I'm sure there's a place in the UI where you can tweak this as well.
Maybe, I don't know.
But, you know, yeah.
This is where you just define all of your configuration.
What if the server goes, okay, so that, hi, recently, okay, hi, here.
Recently, I landed my first freelance gig, and the requirements are similar to Apprentheus.
I'm planning to do it with Prometheus and React.
Makes sense.
My client is a question.
## [67:30]
How much the website costs for a monthly deploy line?
Depends on the number of users in the simplest answer.
For our server, it runs 20 different things.
Still, it's like $300 a month, something like that.
It's over-provisioned.
We don't need that big a machine.
I just want to know average monthly costs.
It's $100 on the side, yeah.
Only $300 manual costs is very minimal users also.
It's just over-provisioned because when I was on a $100 machine, it would just go down from time to time for some reason during a spike.
So, on a $300 machine, it takes like 3-4% of CPU, even on peaks right now.
Also, with Lambda, 150 users, 100 users, Lambda's fine.
You know, Cloudware, fine.
Very simple, cheap.
Almost zero cost.
It only becomes a cost problem at scale.
## [68:00]
Also, when you have a thing increases, what should I do?
Then it should be easy to do.
Else your costs will be really high.
Lambdas are really slow.
Coldware problem, all that jazz.
So, you would want to move to EC2, you know, VMs eventually.
Initially, it's fine to just go with you.
Cloudware is good because Cloudware, if you like it using Hono, it's very easy for you to flip from Cloudware workers to, you know, a simple EC2 machine.
What if the server can do that?
Is there an easy way to complete the Webflow website in XJS?
Convert?
Oh, no.
What did I know of?
Don't know of any library that you can take screenshots.
Webflow lets you export things.
I would assume.
I think so, yeah.
It lets you export websites.
So, if you have access to that template, maybe buy that template, then you export the website, it'll export in HTML, and then you create your components from there.
## [68:30]
So, you can do that.
What if the server goes down?
I'll answer that.
Is there a better way to find time difference?
Oh, yeah.
Rather than using date or now?
Not really.
I mean, there are various variations to do to get current time and the future time.
But, yeah.
What's the better way to find the time difference between a request?
You can do, I mean, so the thing is, one thing that we're missing is, you know, that we're not doing date, is that we start the timer when the request comes here, when it reaches this guy.
But, you know, it might have gone through a bunch of middleware before.
The request came, was in a buffer somewhere, and then eventually reached here.
## [69:00]
So, you can make this time more realistic.
This isn't the best estimate of a time because it starts when the control reaches here.
And then, you know, finishes when.
So, please, still, I would assume that this, you cannot optimize or optimize further.
But, the start time, you might be able to, you know, get a little bit more before the control even reaches here.
How do you do that is, I would have also time.
You know, how can you capture your request came?
Maybe there's, you know, some event that Express gives you, but you can capture my request only.
Request has come.
So, you know, over there itself, you start the timer.
That's the only other optimized thing you can think of.
What if the, okay, I'll do that.
And what if the endpoint accepts ID, dynamic URL, will that count in different specific ID?
## [69:30]
That depends.
How have you written your endpoint?
Have your, yeah.
So, what have we written here?
We have written, when we wrote it a while back, we're observing on route.
If the route is dynamic, then every route, dynamic route, will have a separate entry metric.
So, you should parse this.
You know, if, whatever, if rec.route.starts with courses, then, you know, only have the route to be slash courses slash, you know, that's it, or pull an ID, something like this.
You don't want the actual ID here.
Else, you know, if a million people send requests at slash courses slash XYZ, you will have a million rows in your thing.
All right, I lost chat.
## [70:00]
It went to the right.
Notion.
And then, docker comes up is not working.
Whatever are you saying?
Can you put it in a notion doc?
Ask a TA.
We have a lot of them now.
They're pretty free as well.
So, ask a TA.
They'll help you out.
Sure.
There's a simple thing.
Phone pay has 0% UPI integration fee for initial for months.
And then only 1%.
So, can integrate before a three quote and join and save 2%.
Why do I know that?
Thank you.
It's also development effort.
You see, don't have phone call.
You're searching payment, PR on CMS.
I'll call it.
Who is this?
Two horizontally and vertically centrative.
One can use this.
Oh, nice.
To create a boil.
## [70:30]
Flex.
I'm just sharing my screen so people can see us.
Looks like interesting.
So, who is this?
MVP.
Oh, wow.
Actually, this is you, sir.
What are you?
Do you know Python?
And let me open chat.
Do you know Python?
Oh, God.
I'm opening chat for you, sir.
Do you know Python a little bit?
MVP person.
Vishnu.
Vishnu.
Bobby is Vishnu, right?
No, Mahesh.
Mahesh.
Mahesh.
Do you know Python a little bit?
Chat is open.
Oh, you know him?
Okay, we can touch.
Cool, cool, cool.
What I was saying was, to create a boilerplate code for React, use roughk, sounds good.
## [71:00]
Slow and speed, sounds good.
To create React frontend, I'm sure I'll do it at the end, that's nice.
To create, we should just put this somewhere on, you know, as an extra on the website.
To create a file after folder.
Oh, you just do this, that makes sense.
Okay.
Two degrees, none of them, two degrees, none of them is in CS.
By the way, I have a BSE and LB.
Oh, wow.
Your PRs are good compared to, you know, being this.
I started cohort in Fab and learned everything development cohort.
That sounds wrong.
If you were able to do this, I don't know if I haven't seen your PR.
Let's see.
Let's see the code that you write.
## [71:30]
Okie dokie.
Okie dokie.
That is good.
That is good.
Looks pretty good.
Let's see.
What was your question again?
Currently, I'm currently traveling two hours to go to court.
Taking a month off.
Bros, it would be quite a story, man, if you get in.
So, there's this company that just asks how you don't know your comp expectations.
See if they should be fine.
Referral of any amount would be, help me sustain.
Beautiful.
That's what we're looking for.
## [72:00]
So, there's this.
Yeah, just get in touch with Akash, I guess.
We can go from there.
No promises either way.
In the meantime, Piaz is full-time, as it's my full-time earning a job.
Sounds good.
I will definitely put an out there on this one, like a decent one.
Let me review the code before doing that.
But let me just start this.
So, let me review all of these first, and then, you know, go from there.
And, yeah.
Let's see what we can do when, school.
And, no promises either way.
But, we were looking for some one-view Python.
But, it seems like if you start learning this two months ago, you'll be fine.
I don't think the background should matter, if I'm being honest.
If I know the company well, based on the code that you've written.
But, we'll see.
Let's open chat one more time.
## [72:30]
Get in touch with Akash, we'll go from there.
A few more.
Okay, let's pause it.
NotionDock.
Come on, where does it go?
One.
NotionDock, two.
Everything's working fine in the code.
How does something continue its count?
If we stop and it starts from zero, unfortunately.
But, as I said, you know, you can also export it.
You can export the metrics and re-import them when the server starts.
But, it doesn't matter because the slope is what you worry about.
If it starts from zero, you'll see a spike.
## [73:00]
Okay, there's about minus million requests a second.
Then, you know, come back again.
So, since you're ready by the slope, if it goes out to zero, which it does, everything's working fine.
Offer the answer, we're still getting, it's been on the side.
But, for some reason, I'm unable to see remote video.
Have you gone to About, WebRTC internals?
Did you see incoming bandwidth, incoming video?
And, if that is the case, if you do see that, then you should be fine.
You just need to play it.
You know, you have some DOM issues which happen from time to time.
Just call videoelement.play again.
Just give them a button.
Add controls to the video element so the user can play.
And, you know, it'll work.
If you don't see that, then there's a problem.
But, open WebRTC stats, open about colon WebRTC-internals, go over there and, you know, look at the connection state.
Do you have incoming audio video or not look at that?
## [73:30]
And, and how can we monitor a single user?
Like, what Google meta must be doing?
Oh, you.
Prometheus is probably not the best way to do that.
If you have a million users, you don't want, you know, user-wide metrics, Prometheus is not the way to go.
You probably need, you know, another service.
Now, is there an open source?
Or probably there is, let's see.
User-based analytics in Prometheus.
Let me share my screen as well.
I'm sure there's someone who has to read out something.
## [74:00]
Let's see.
Prometheus is a...
If they accept, allow for spikes is...
There you go.
So, scalability stuff like this is the repetition.
Linux has your numbers, benchmarks about reads and writes, feasible, not read historical data, hot backup, etc.
It's a sort of cardinality.
You understand cardinality?
Number of dimensions.
When you're probably getting working, this is unlikely the best option.
You'd probably best off doing a log-based approach such as Ekl stack or something like this.
## [74:30]
That makes a lot of sense.
Log, yeah, use...
We'll be doing logging data as well.
But, like, log whatever stats you need with the user ID and then, you know, you can search based on them later on.
Prometheus is probably not the way to go if you want to do user-based metrics.
That's a great question.
All right, stop, share.
Let me start from the bottom here.
How does Prometheus...
Okay, I'll answer that.
When starting Prometheus in AWS, we would need to provide time series DB before starting...
No, Prometheus is the time series DB.
You don't have to start anything else.
You just have to start Prometheus.
It already has, you know, it is already showing your data at times these points.
How many projects are left in upcoming weeks?
## [75:00]
We have Kubernetes is a big thing to cover.
Monitoring is done.
Let me first get this and come back.
But I think everything is done...
At least there might be some other things in there.
But, you know, Kubernetes is left, and then first, that's Zeradha and the other ones, Zapier.
So, yeah.
Maybe we do lead code instead of one of them, I don't know.
Because Kubernetes is, you know, buying this case, and also we need to do it anyways.
So, Zid is doing it.
We'll do a poll.
Hi, Kiat, I'm doing...
Looking for a job at very low salary.
Is it going to continue or should I focus on learning?
It's fine.
I'm doing a job for experience at very low salary.
Depends on very low, but if you're learning at school, but if it's, you know, really low and it doesn't matter to you, then leave.
A lot of times when you leave, you don't actually spend that time learning or working.
So, make sure you spend that time learning and working in your time.
## [75:30]
Can we...
Can and how we monitor...
I'll answer that.
Logging will...
We'll have to do is low-key.
We will do that.
Probably in the out-time video only.
Or next week, we'll do low-key.
Which is a good way to do logging in Node.js or, you know, other like this.
All right.
When you graduate, have done freelancing, have given some interviews.
Recently, you've got a job.
Can you help me with a referral, thank you with a reminder.
Akash is your geyser.
And, you know, PRs are always appreciated.
Are the best place for us to look at as well.
For example, you know, the one that we saw right now, the person had really good PRs.
That's sort of what we looked for.
What is this?
Kubernetes commands.
Display all the nodes.
Okey-dokey.
## [76:00]
Are these like nodes for Kubernetes?
Oh, is there a question here?
There's no question in these nodes.
Pretty cool.
That sounds good.
Is this using Notion?
How are you doing color series?
I guess I can just do that.
I don't do that.
I shouldn't do that.
But yeah, this is pretty cool.
Looks cleaner than my slides for some reason.
But yeah.
Saga.
What's your name?
Saga.
Cool, man.
If you have any question on it.
If you want to show the slide, if you want to show the slide or something else, let me know in chat.
Vishal has a very long file with no question.
Oh, this is your WebRTC thingy that's feeling.
Yeah, try the thing that I tried.
Very hard for me to look at this and tell until I look at stats.
Slides, I won't be able to tell.
## [76:30]
Sorry, stats.
Until I look at the stats, I won't be able to tell.
Look at the stats.
Still doesn't happen.
Tag me only.
I don't think I will be able to help you out on this.
So yeah, let me know.
But again, look at WebRTC stats.
If there itself, if you open about colon WebRTC internals, you see that the peer connections are not connected, then there's a problem before only.
But most only my guess is because you're using React.
React may have video can be problematic.
So I think if you open stats, look at search for inbound-video-outbound-video and here you'll see incoming outgoing audio video.
If you do see some bitrate there, that means everything is fine.
You just need to play it.
It's a front-end issue.
Else it's a back-end issue.
All right.
This is this.
Middle English with WebRTC stats.
## [77:00]
You should also get in touch with Akash.
But I don't know if you know Python.
But basically, that's the guy I asked yesterday.
And he said they have one opening now.
So you should also get in touch with Akash.
Which would be cheaper option for a single machine, Prometheus, Grafana, or Neuralik?
Which would be a cheaper option for a single machine?
Oh.
Depends on the number of analytics you have.
If you have a million, a billion records, then of course, I'll post it to be better.
But, you know, you have very little, then Neuralik is free, usually.
So, you know, depends on what scale you are.
That's true for all sources.
We use some less equity, cheap, easily expensive data on the same for others.
When will you go Kubernetes?
What is the standard for things to deploy in companies?
Kubernetes is a little bit of an over-engineering.
## [77:30]
If you, you know, either have a use case where you need to bring things up and down really fast.
Or, yeah, you just want to go fancy, you use Kubernetes.
You don't usually need to for a long time.
You know, things just work on bare metal, slash VM, slash auto-scaling groups.
Yeah, it's basically just last thing.
Companies want to get fancy, they go to Kubernetes.
Or there's a real use case where you need to.
Or you want to go multi-cloud, easiest way to do that is using Kubernetes.
How does open source companies earn when they earn on Salesforce?
People don't self-force.
People understand that these guys have the expertise and they let them, you know, they host through them.
Also, a lot of times companies host, like, open source some part and don't open source the real mode.
## [78:00]
They say, if you want to build it, build it.
This part, we will not open source.
For example, LifeKit is completely open source.
But distributed WebRTC-based test of use is one part they haven't open source.
So, it depends.
That's like one of the companies.
And a lot of times, open source doesn't mean you can't make money on top of it.
The problem happens when it is open source and Amazon makes money on top of it.
Most people use Amazon.
A new service came as a Kubernetes.
Amazon released a one-click Kubernetes deploy.
And then, you know, everyone's deploying.
Amazon is making money.
We use open source 2.
That's when it becomes a little problematic.
Build these companies and sponsors.
Yeah.
Yeah.
Are you, answer that, answer that, answer that, answer that, answer that.
Building this week, Web3 SaaS, nice.
## [78:30]
Pending things work on the front end, nice.
Perfect.
Thanks for doing Web3 content already.
Great, great, great.
Cool.
PSP is going to start this as well.
So, you two guys will be the first one that I look at.
With that, I think it's in the Notion doc.
No.
Let's see it.
Cool, guys.
This was it for today.
I will see you guys next week.
And with some offline videos.
Someone said they're piling up.
So, see if they have to put in a few.
With that, let's end it, guys.
I will see you guys next week.
Have a good night.
And, you know, stay safe.
Have dinner.
Oh, someone said I'm a Python developer.
If you are, get in touch with just Akash.
Just ping Akash.
Go from there.
Bye, guys.
## [79:00]
Have a good night.
