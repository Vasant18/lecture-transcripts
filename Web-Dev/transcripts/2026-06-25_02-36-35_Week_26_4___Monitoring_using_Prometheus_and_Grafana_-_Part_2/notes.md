# Week 26.4 | Monitoring using Prometheus and Grafana - Part 2

## [00:00]
one's concept called histograms and then we will move on to just creating a bunch of dashboards
in the Prometheus UI and Grafana. Before we get there, let's understand histograms. Histograms
let you store data in various buckets in a cumulative fashion. Very jargony statement here.
What have we learned until now? We have learned about counters. We have heard about gauges. What
is a counter? It's a value that keeps on going up as time goes by. As time goes by, there'll be a
value that will never go down, but only go up. For example, number of requests that have been
sent to your backend server. And what is a gauge? A gauge is something that can go up as well as
it down as time goes by. It doesn't necessarily need to keep going up. What is a good example of
## [00:30]
this? The number of active users that you have. The key property of both of these is that they're
both integral. The counter will only go up by one. The gauge will go up by one and then down by one.
The number of active users will always be integral. You will have 5,000 users. You will have 3,000 users.
You will never have 3,000.1 users. And similarly, you will always have 50 requests or 80 requests.
You will never have 50.1 total number of requests. But what if you are tracking something like the
average time it took for a request to be handled? If this is your backend server
and there is a HTTP request that comes here, what have we tracked until now? We have tracked the
## [01:00]
number of requests that came. We have tracked how many people are currently in the pending state,
the number of active users. We haven't tracked how much time it took for this request to get
resolved. What if you want to store this? If what if amongst all these metrics that exist,
so many of them that you see here, I also want to store the total time it took for a request to be
handled. Can you see a problem here? Can this be a counter?
It can be a counter. It can be a counter that looks like this. Okay, the number of requests
that took 0.1 second is, let's say, you know, 20. The number of requests that took 0.2 milliseconds
## [01:30]
is 100. The number of requests that took 0.3 milliseconds is 200, so on and so forth.
You can use a counter here, but the problem with the counter is you will have too many rows.
The number of requests that took 0.11 milliseconds is 10. The number of requests that took 0.1132 milliseconds
is 100, so on and so forth. You will have almost infinite number of rows
because the thing on the left can be infinite. You can have a request that took 0.1 second,
you can have a request that took 0.11 second, and this will keep on going. So you can't really
create infinite number of counters. That is one approach to take, but unfortunately, you know,
## [02:00]
you will have too many rows, this will become very big, and you don't want this file to be
infinitely long because a bunch of people will send requests. Each user will probably have some sort
of a unique time it took because, you know, time can go really long, 0.1131 milliseconds.
So you can't really store all of them as separate counters. Counter 1 is going to be the number of
requests that took exactly 0.1 milliseconds. Counter 2 is going to be the number of
requests that took exactly 0.11 seconds, so on and so forth. So what can you do? How can you
limit the number of rows and have the thing on the right be really large? What will happen right
now is you will have infinite rows, but usually there will be one request that took 0.1 second,
one request that took 0.11 seconds, one request that took 0.11 seconds. There will be a very low
## [02:30]
probability of two requests taking the exact same time. So you will have a lot of rows with one
on the right side. Can you somehow convert this so that you have less number of rows, but more value
on the right? What can you convert this into so that you only are restricted to let's say five
counters. You don't have infinite number of counters. Can you do something like this? Here the number of
requests that took between 0 and 0.1 seconds is 100. The number of requests that took between 0.1
to 0.5 seconds is 200. And then the number of requests that took between 0.5 to two seconds is 400. Two
## [03:00]
seconds to let's say infinity, or you know, maybe 100 seconds is 500. And then lastly, 100 seconds to
infinity is let's say 300. You will know every request that came to your server will lie in one
of these five buckets. It will either take 0 to 0.1 milliseconds or it will take 0.1 to 0.5 milliseconds or 0.5
to 2 milliseconds, so on and so forth. That way you have restricted the number of metrics that you are
tracking. You are not tracking every time 0.11 how many times came? 0.1132 how many times came?
## [03:30]
You say, yeah, I'm going to worry about only five things. There are only five metrics that I worry
about. Okay, how many of my users had really good response time? How many of my users had
decent-ish response time? How many of my users had very bad response time, extremely bad response
time, and you know, unbearable response time? That is why this is how you can convert an
infinitely wrong row into something manageable. You in the real world don't need to worry about
how many users got 0.1132? How many users got 0.2222? You need to worry about how many users got
between, you know, this range, this range, this range, so on and so forth. You can decide
what that range is for you, but you want to break down your infinite problem into some
## [04:00]
smaller buckets. You want, KR, my final metrics shouldn't be storing infinite number of rows.
K0.128, one person took this much, then another person took 0.11, then a third person took 0.1132,
so on and so forth. You don't want infinite rows. You respect KR for every request. I'm only
worried about 5 rows, and these are the 5 counters that I will create. I will not worry about the exact
time for the request to happen. I will only worry about these 5 counters for my, what is the metric
that we're tracking? STTP response time. I only worry about here how much time did it take for the
## [04:30]
request to be handled in less than 0.1 second? How many requests got handled between 0.1 millisecond to 0.5
milliseconds? How many requests got handled between 0.5 milliseconds to 2 milliseconds? So on and so forth. Why do I do this?
Because HTTP response time can be anything. It isn't necessarily an integer that goes up.
Every user might have a different response time. Could be 0.1, could be 0.0111, could be 0.2133,
so on and so forth. Every user can have a different response time. You don't want to store an infinite
O in your final metrics. You want to restrict. You have whatever much time, it doesn't matter.
## [05:00]
Which bucket did you line? Were you less than 0.1 milliseconds? Great. If you were, that means you have
good response time. Were you between 0.1 and 0.5 milliseconds? Great. If you were, then you know you still have
decent response time. If you were between 0.5 milliseconds to 2 milliseconds, let's say that's,
you know, not great. That way, you can break down your users into various buckets and you worry about
the number of people in those buckets rather than worrying about their exact time. There will be
information loss here. What does information loss mean? Here, unfortunately, I'm not storing,
if there are 100 requests that came, I'm not storing the 100 rows over here. I don't know
## [05:30]
the exact time every of these 100 requests took, but I do know, okay, here, 20 of those 100 requests
lied in the first bucket, 30 lied in the second bucket, so on and so forth. There is information loss,
but we don't care about the information loss. We don't care about the exact times.
We only care about which bucket is the specific HTTP response time lied in. So if you go back to the
slides, you will see if you have to track something like this, something like total response time it
took for a request to get handled, you store it in buckets like these. Care how many of these took
less than 0.1 milliseconds? How many of took less than 5 milliseconds? How many of those requests
## [06:00]
took less than 1 second? And how many of them, you know, took less than infinite time,
which means every request that came. One important thing here is, in Prometheus, histograms are
cumulative. I repeat, when you create histograms, when you create something like this that we're
creating, when you create these buckets, they are cumulative. What does cumulative means? It
means if you received total of 120 requests, then less than infinity, all requests took less
than infinite time, but 100 requests took less than one second time, which means the number
of requests between one second and infinite time is 120 minus 100 equal to 20. I repeat,
## [06:30]
when you use Prometheus histograms, they are cumulative in nature. You are not storing how
many requests went from 0 to 0.1. You are storing, how many went from 0 to 0.1? How many
went from 0 to 0.5? How many went from 0 to 2? How many went from 0 to 100? How many went
from 0 to infinite? That is the buckets that you create. You don't create range buckets. You
don't say, here, Kithi requests went from, how many requests went from 0 to 0.1? And how
many went from 0.1 to 0.5? You don't do that. You say, how many went from 0 to 0.1? How many
went from 0 to 0.5? How many went from 0 to 2? So on and so forth, which basically means
## [07:00]
this number will always go up. Can you understand this math? This number will always go up. If
there are a total of 600 requests that your backend server received, then all of those 600
will lie between 0 to infinity. All of those 600 took some time between 0 and infinity, but
some of them took time between 0 to 100. Which means if 500 took between 0 to 100 milliseconds,
then how many took between 100 to infinite milliseconds? 600 minus 500. You need to understand this cumulative
nature of histograms. Let me show a better example here. If you go to v25.100xf.com/metrics,
## [07:30]
you already have some histograms here. For example, if you look at this specific nine
rows that we have here, they say HTTP request duration for less than 0.1 milliseconds on the
get endpoint on this specific route slash dot AWS slash credentials that returned a status
code of 400 happened once. There is one request that took less than 0.1 milliseconds. And there
are, let me zoom this in a bit, and there are four requests that took less than 5 milliseconds. Can you,
let me copy this and bring this over to Excel later. What does it say? It says the number of HTTP
## [08:00]
requests that took less than 0.1 seconds is 1. Let me get rid of all the rest of the labels here.
It says the number of HTTP requests that took less than 0.1 seconds is 1. The number of HTTP requests
that took less than, LE stands for less than, less than 5 milliseconds is 4. So can you tell me how many
requests took between 0 to 1 milliseconds? How many requests took between 1 to 5 milliseconds? And then the
## [08:30]
third row is for less than 15 milliseconds. How many requests took between 5 to 15 milliseconds? The
number of requests that took between 0 to 1 milliseconds, sorry 0.1. The number of requests that took between,
that were less than 0.1 milliseconds is 1. But how many requests were less than 5 milliseconds?
Is the answer 4? Or is the answer 4 minus 1? It is 4 minus 1 equal to 3. The number of requests that
took between 0.1 milliseconds and 5 milliseconds is 3. The number of requests that took between 0 and 5
is 4. But the number of requests that took between 0.1 milliseconds to 5 milliseconds is 4 minus 1.
## [09:00]
4 requests took less than 5 milliseconds. One of those four took less than 0.1 milliseconds, which means the rest
took between 0.1 and 5 milliseconds. By the same logic, can you tell me how many requests took 5 to
15 milliseconds? The answer is 0. That sounds right, right? Most requests will be, would get handled very quickly or there was something happening on the server. So they took more than 0.1 but less than 5 milliseconds.
Almost 0 requests would take 15 milliseconds or 15 milliseconds if your server is doing something very simple, which in our case it is. When you try to hit this dummy endpoint, you get a 404 almost immediately, which is why 1 request took less than 0.1 milliseconds. 3 requests took between 0.1 to 5 milliseconds. How did I arrive at 3? 4 minus 1. How many requests took less than 15 milliseconds? 0 or between 5 to 15?
## [09:30]
15. The number of requests, I repeat, there are two things here. Number of requests that took less than 15 milliseconds is 4. But the number of requests that took less than 15 milliseconds is 4. And all 15 or 4 of them were also less than 5 milliseconds, which means they were either, the 4 of them were something like this, 1, 2, 3, 3. So the number of requests that took between 5 to 15 is 0.
## [10:00]
Why? Because 1, 2, 3, 3, 3. None of these lie between 5 and 15. Let's go back to the histogram example. If this is what your buckets look like, finally, our buckets look fairly simple. First row has 1, then 4, 4, 4. But if it looked like this, if first row had 10, then 50, then 100, then 120, this means there are 10 requests that took less than 0.1 milliseconds.
## [10:30]
There are 10 seconds. There are 40 requests, 50 minus 10, 40 requests that took between 0.1 to 50, 5 milliseconds. There are 50 requests, 100 minus 50, that took 5 to 1 second. Then there are 20 requests that took more than 1 second, but less than infinity.
Do we understand buckets? Do we understand? If we have a dynamic thing to crack, something that can be anything, it can be a floating point number that can look, you know, something like 0.1131.
So you store these in buckets. You store these in buckets of how many of them took less than X, Y, Z, so on and so forth.
Because your final question that you have to answer when we create dashboards out of this, the final question that we have to answer looking at the dashboard is how many of our users had a very good time?
## [11:00]
How many of our users had a decent time? How many of our users are having a bad time? How many of our users are having a really bad time?
And you can create alerts on top of this. If there are a lot of people that begin to lie in this bucket, then you know there needs to be an alert.
It's a very long time. Requests are taking a really long time. But if most requests lie in this bucket, most of the requests are less than 0.1 milliseconds, then you're good to go.
You don't worry about the exact time. Is there a request that took 0.011 seconds? We don't care. We care about buckets.
How many number of requests took this much time, between 0 to this much, how many took between 0.1 to this much, how many took between this much and this much, so on and so forth.
## [11:30]
Let's understand how can you create histograms next. We have understood them a little bit. We have seen them a little bit here.
You have created a histogram with 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11 buckets. But how can you create it programmatically?
And the answer is, again, the prompt line library exposes something called as the histogram that you can use. Give it a name, give it a helper text.
If you want to give it label names, if you want to, you know, create multiple dimensions from it. But the most important thing here is you give it buckets.
Here, what buckets of time do you worry about? In our case, we worry about how many requests took less than 0.1 milliseconds, how many requests took between 0.1 and 5 milliseconds, so on and so forth.
## [12:00]
Let's try to write this code. Let me quickly write this very simple version of this, let's say without any labels.
So I'm going to have a single endpoint here. Let me remove this dummy call that we had. A single endpoint / users and a metrics endpoint.
Rather than creating a gauge, I'm going to create a histogram. I'm going to call it request_time. Time it took for a request to be handled.
And buckets, which is going to be, let's say 0.1, 1, 5, 10, 100, 1000, 3000.
## [12:30]
In the middleware, I'm first going to create a variable called start_time. Here, this is when the request came in.
This is when we started to handle the request. Then we call next. Whatever happens, happens. This returns back to the user some variable.
And then inside here, we create a variable called end_time, which is the current time in milliseconds over here.
And what do we store in histogram? What do we do? We say, yeah, the time that it took between the request coming and the request ending is, let's say, end_time minus start_time.
## [13:00]
That is how you fill a histogram. I have created various buckets of histograms, but this is how you put values in various buckets.
If this value is 0.009, let's say, then this value will increase the final value of this bucket, as well as this bucket, as well as this bucket, because 0.009 is less than 0.1, is less than 1, is less than 5.
But if this value over here is, let's say, you know, 1500 milliseconds, which is equal to 1.5 seconds, let's say, then it will only increase the value for the last bucket.
## [13:30]
Let's see this in action. I've created a histogram over here, I've created buckets over here, and I've written the code to tack end_time minus start_time, where the start_time is when the request came, and the end_time is defined after we define the start_time.
You can also, if this feels confusing, you can call next_right_after. You shouldn't. You should call it here only, because this is the synchronous function.
But just because we have this line of code written here, doesn't mean after this line, this line runs. No, no.
This line runs, and when the handler registers, it will be called later on, whenever this next function, which means, you know, control reaches here, this succeeds, and then this will get called.
## [14:00]
Just because we have line number 1, and then line number 2, doesn't mean that this line of code runs, and then, you know, this line of code starts to run. No.
This line of code runs, we register a handler. We say, res.on_finish, any time the response finishes, we are able to return the final response to the user.
Then the controls should reach here, and we call next. The next function gets called, we return something to the user, and then control reaches here, and you observe this on the histogram.
What does observing it means? Basically means filling here, which bucket got increased. Let's see this in action.
## [14:30]
Let's run this code, and try to go to localhost.com/user. Let's go here. Oh, excuse me. Crashed.
Value is not included in the initial label set. Let's see what that error is.
Observe. Ah, my bad. The first argument here is the dimensions, which we have none. The second argument here is,
the actual value, but it looks something like this. When you call the histogram.observe function, the first argument is the dimensions. We will get to this when we get to it.
## [15:00]
Right now, we don't have any dimensions over here, so we're good to go. We don't have to give anything as the first argument.
Second argument is the actual time. Now let's run it again. Let's go to the user endpoint a few times, and then let's try to go to the metrics endpoint, and you will see so many things have come.
What has happened here? I did not write the code for a counter. I did not write the code for a gauge. I wrote the code for a histogram with various buckets.
And what do the metrics say? Metrics say that the number of requests that took less than 0.1 milliseconds is 0, which means no request was extremely fast.
But there was one request that took less than 1 milliseconds. So can you say that the number of requests between 0.1 millisecond and 1 millisecond is 1? That is correct.
## [15:30]
How many requests took between 1 to 5 milliseconds? 8 minus 1, which means 7 requests. How many requests took between 5 to 10 milliseconds?
The answer is 9 minus 8. Let's confirm that. Let's log the thing that we are observing here.
We are observing end time versus start time. So let's log that here. Let's try this one more time. Let's go to user a few times.
And you will see that happened a little too many times. Let's try that one more time. 1, 2, 3, 4, 5. Okay.
5 requests went out. How many of these requests took less than 0.1 milliseconds? None of them. That is exactly what we would have seen.
## [16:00]
No, one of them. One of them took less than 0.1 milliseconds. That is exactly what we see.
How many took between 0.1 to 1 milliseconds? That is one request. So 2 minus 1. How many requests took between 1 to 5 milliseconds?
3 lies between 1 and 5. 4 lies between 1 and 5. And 2 lies between 1 and 5. Hence, 5 minus 3 equal to 3 of these.
1, 2, and 3 lie between 1 and 5. How many of these requests took between 5 to 10 milliseconds? None of them. None of them.
## [16:30]
As you can see, is there any number between 5 and 10 over here? No. That is why 5 minus 5 is equal to 0. 5 minus 5 is equal to 0.
The only thing to learn here is this is cumulative. This doesn't, first row stores the number of requests that took less than 0.1 milliseconds.
Second row stores the number of requests that took less than, what does LE stand for? Less than 1 milliseconds.
This does not store the number of requests between 0.1 and 1. This stores the total number of requests less than 1.
If you go back to the histogram, what did it look like? It was cumulative. There are 10 requests that took less than 0.1.
## [17:00]
There are 50 requests that took less than 5. 10 of those 50 lied less than here. So how many of them lie between here and here?
50 minus 10 equal to 40. So 10 over here and 40 over here. The cumulative value stored here equal to 50.
50 is not between this and this. 50 is between 0 and this. 10 is between 0 and this. And hence, from here to here, we have 40 values.
Hope that is clear and hope you understand how can you start to store request times in various buckets.
Two extra things it gives you is the total number of requests that you have sent. For example, we have sent 5 total requests, request time count, and the total time it took for all 5 of these requests, which is equal to 10 milliseconds.
## [17:30]
So it also gives you this, a total time, a sum of all the values and the total number of requests that you have sent. You can find the average by dividing this by this. The average is basically 2.
It took 2 milliseconds on average for every request to be handled. These are 2 extra things that you get. But the primary thing that you get is these buckets and how many of the requests lied in various buckets.
Why does this become useful? When does this become useful? Because eventually you query, how many of my users are having a great time? How many of my users are having a decent-ish time? How many of my users are having a slightly bad time? So on and so forth.
## [18:00]
Each of these buckets represents a final customer satisfaction number. And you know, for that, you don't need to worry about the exact times. You need to worry about the bucket time. How many requests lie in this bucket of less than 0.1? How many requests lie in this bucket of between 0.1 and 1? So on and so forth.
We will eventually see how you create graphs out of these. So, you know, put out alerts on if a lot of people are taking more than 3 milliseconds or 3 seconds, then it's a bad thing. It's a problem.
But if most of the people are taking less than 1 milliseconds, then that's a great thing. That is not a problem. Let's get to that next. Before that, you know, let's look at the final code really quickly.
## [18:30]
My internet is disconnected. Let me try to reconnect it and come back. All right, let's look at the final code now. The final code that's currently deployed on week25.hennetextebs.com is the code that's present here on this GitHub repository.
And if you go to metrics/middleware/index.ts, you'll see our final middleware, number one, increases the active request count. Number two, when the request finishes, it increases the request counter, which is this is a counter, this is a gauge.
We increase the counter, we decrease the gauge, and we observe the duration, which is n time minus start time with a bunch of dimensions.
## [19:00]
The only difference with what we had implemented over here, where we have name, help, and buckets. In the production repository, if you look at the request times, we have some labels along with it.
We have dimensions that we observe on, which is why the final website that you see here, the HTTP request duration exists separately for the /version route with a GET request with this status code on less than 0.1, 5, 15, so on and so forth.
The code that we just wrote did not have any dimensions. The code that is deployed here has three dimensions, method, route, and code. This is the status code, this is the route that is being hit, and this is the method that the request was hit with, and we have various buckets for all of these endpoints.
## [19:30]
That is the thing that is deployed in production. This is the final code for it. If you run this locally, you will see something very similar to this locally on your machine, but we have only written this metrics endpoint until now.
We haven't created any graphs. We haven't even turned on Prometheus. The thing that we have done until this point is just this metrics endpoint that is exposed on the Node.js app.
## [20:00]
In the process, we have learned about counters, gauges, and histograms, but we haven't even yet started Prometheus. We haven't started a process that will pull the Node.js process and, you know, start to store the time series data.
We need to do this next, then we're going to Prometheus UI. So next up, let's look at how do you actually start Prometheus. This thing is done. This thing is what we're doing in this slide.
Until now, we've exposed the /metrics endpoint, but no one is scraping it. No one is pulling it currently. Prometheus actually scrapes the endpoint so that you can visualize that over time.
## [20:30]
So that you can see graphs eventually, how did metrics go up and down as time went by. To be able to do this, number one, you have to create a Prometheus.yaml file.
We've done YAML a few times now when we were in CICD. A YAML file is just a key value pair. For example, global is a key here, and the value is an object where scrape interval is a key, which is set to 15 seconds.
This basically means every 15 seconds, we want Prometheus to pull our metrics endpoint, and scrape configuration is an array.
This dash over here means, you know, scrape configs is an array, the first value of which is a job name called Node.js app, and the configuration for which is, this is the target that you need to hit.
## [21:00]
The application is running on localhost:3000, and Prometheus knows that localhost:3000 is very stunning, so I need to hit localhost:3000/metrics.
This configuration file is where you can put a bunch of code so that Prometheus knows what all jobs to scrape.
If you remember the architecture, Prometheus can hit various endpoints, not just one.
So this configuration is where you can have, you know, multiple jobs.
Each job, one for, you know, your Node.js process, one for your Golang process.
You define all of that here.
For us, since we only have a single Node.js application right now, the scrape configuration has a single job called Node.js app.
## [21:30]
Let's copy this.
Let's go to Visual Studio Code, and let's create a top-level Prometheus.yaml file.
I'm always confused if the spellings are right.
So let's just copy this and make sure they are.
Looks right.
And then let's start Prometheus locally.
Let's start this thing locally.
How can you start a software locally on your machine?
You can either download it from GitHub, from Brew, you can do a Brew install Prometheus, or you can use Docker to start it.
We have done this many times.
## [22:00]
If you ever want to start a process locally, use Docker to start it rather than, you know, downloading the whole thing on your machine.
So let's keep this running in one terminal.
Let's have localhost:3000 active.
If I go to localhost:3000, I see something here.
If I go to /metrics, I see all of my metrics.
We just have the histogram right now.
Eventually, we'll see how we can add everything together.
And in another terminal, start Prometheus by running.
Docker run port mapping 1990:90, which means your machine's 1990 port should map to the container's 1990 port.
So a volume so that ./prometheus.yaml points to or mounts to /etc/prometheus/prometheus.yaml.
## [22:30]
This is inside the container where we want this YAML file to go.
That is what this -v./prometheus.yaml:/etc/prometheus/prometheus.yaml does.
There is a video we have on bind amounts where we discuss exactly this.
And lastly, the image that we're starting with is prom/prometheus.
If I run this and try to go to localhost:9090, you will see a Prometheus UI running.
This UI is very similar to what we're running on prom.hundredexsteps.com.
This UI lets you query your Prometheus database.
## [23:00]
When you run this, you are running Prometheus locally and you also start the Prometheus UI.
This is storing your data in a time series format.
This is scraping your metrics and, you know, storing them every 15 seconds.
This UI is where you can, you know, query the time series database and show graphs to the end user.
The question is, is this currently working or is there a bug?
If I go to localhost:1990, is it correctly able to scrape localhost:3000/metrics?
Let's check. If you go to status/targets, you will see it says localhost:3000/metrics is down.
## [23:30]
Even though it does work. If I open this locally, it works.
But Prometheus says it is down. Can you guess why? We have discussed this a few times now.
The reason is, Prometheus is running inside a container. It is running inside a Docker container.
And hence, localhost:3000 over there means the 3000 port on the container, not the 3000 port on the Mac machine.
Hence, Prometheus cannot discover, cannot hit the 3000 endpoint on the Mac machine.
It is trying to find something running on 3000 on the same container, which nothing is running over there.
The Node.js process is actually running outside on my Mac machine.
## [24:00]
If I go to Visual Studio Code, where is my Node.js process running? It is running on my Mac machine.
If I open the Docker container, this Docker container is running in its own container.
When you do localhost:3000, it tries to find something here.
How can you fix this? You can containerize your Node.js application so that both of these run in a containerized fashion.
You have, this is your Mac machine, and you start two containers. Container number one that runs Prometheus.
Container number two that runs your Node.js application. And you connect them via Docker networks.
## [24:30]
If you remember, we used networks for containers to talk to each other. Go back to the Docker class if you don't remember this.
We can somehow start both of these in containers and then, you know, Prometheus can discover the Node.js process that's running on port 3000 inside Docker.
So both of these will run, will be containers that are inside the Docker runtime.
And they can talk to each other because we will connect them via a network.
How can you do this?
Number one, you need to containerize your Node.js application.
You can't run Node.js application.
You can't run Node.js now.
You want to containerize your Node.js application.
## [25:00]
How can you do that?
You will have to create a Docker file for it.
How can you create it?
What does the Docker file look like?
It looks something like this, right?
Look at it.
It's a very simple Docker file from Node 20.
This is the base image.
This is the working directory.
Copy over package.json.
Run npm install.
Copy over the rest of the files.
Export port 3000.
And then run node dist/index.js.
This is a basic Docker file.
That is enough to containerize our Node.js application.
And now we can either build the container using this Docker file.
Run the container.
Or use docker-compose.
## [25:30]
If you remember, if you want to start multiple services together.
Which we do.
We want to start Prometheus.
We also want to start the Node.js process.
You can use docker-compose that starts multiple things together.
If I go to the slides, you will see I have a docker-compose file.
Let me bring that in.
What does it say?
It is a YAML file again.
It says we have two services.
A Node app service and a Prometheus service.
This one builds using the Docker file we have here.
What does ./ mean?
It means find the Docker file here.
Has this port mapping.
3000 of the Mac machine should point to 3000 of the container.
## [26:00]
And it is bound to the monitoring network.
This network we have defined at the end.
You don't need to define networks in docker-compose files.
If you remember, whatever containers you have, they are by default connected through a network.
But we have explicitly written it over here as well.
Prometheus is another container you need to start.
This is the image it needs to pick.
This is the volume mount that needs to happen.
The same thing we wrote a while back here.
What did we write?
We wrote volume./prometheus.yaml points to etc prometheus.yaml.
That's probably a better thing to put here.
Prometheus.yaml points to /etc/prometheus/prometheus.yaml.
Or the other thing is fine as well.
Only that will bring in everything.
This is slightly better.
This is the volume mount that we have.
This is the port mapping that we have.
And this is also attached to the monitoring network.
## [26:30]
This single Docker compose file will now start the Node.js application as well as Prometheus.
How do you do this?
How do you run a Docker compose file?
Do you remember?
Docker-compose up.
This will start both the Node.js process.
As you can see, it's building the Node.js process.
It is going into the Docker file, getting Node.js, copying the packages.
Then it will run NPM install.
As you can see, what is it doing right now?
It's just fetching Node.js.
Now it's running NPM install.
Now it's running NPM install.
It's just fetching Node.js.
Now it's running NPM install.
It's running NPM install.
It's running NPM install.
It's running NPM install.
It's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
You can see what is it doing right now?
It's just fetching Node.
Now it's running NPM install.
Now it's running NPM install.
## [27:00]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [27:30]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [28:00]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [28:30]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [29:00]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [29:30]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [30:00]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [30:30]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [31:00]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [31:30]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [32:00]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [32:30]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [33:00]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [33:30]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [34:00]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [34:30]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [35:00]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [35:30]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [36:00]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
## [36:30]
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's running NPM install.
Now it's been going up straight for the past few days.
And you know, I would have been able to do the same thing here.
## [37:00]
But since I just started Prometheus locally,
it has just started to scrape this endpoint.
It only has data for the last, you know, one hour,
which is why I think this is why too much.
It says no default.
You know, this WIC is really small,
but if I go to prom.hundex.com,
which is the same thing,
but deployed on a server of mine.
And that has been running for the past few days.
You can see, you know,
the sum of HTTP request total has been going up for the past few days,
because, you know,
lot of people are let's say visiting that website.
That's not the real reason.
The real reason is the metric endpoint is being pulled by this request only.
But here you get the idea.
You can create graphs like this.
What is another good graph you might want to see?
## [37:30]
Let's go back to the slides and see, you know,
what comes afterwards.
We've been able to create the Prometheus UI.
We see that it is running.
We can run queries in it.
But what are some interesting queries you can run?
What are some interesting graphs you might want to see?
Let's understand that next.
All right.
I'll be running all my queries on the production endpoint.
If you're trying this out in the next week or two,
this endpoint is mostly going to be up.
So you can try the same things here.
This production endpoint holds what?
It holds the week25.100xf.com/metrics endpoint.
Which means, you know, it has a lot of data.
We have a lot of endpoints that are being hit.
## [38:00]
We have a bunch of buckets with, you know,
the duration of how much time it took for that request to happen.
So you can do, you know, some fancy queries here.
Let's look at some common queries you can do.
HTTP request count.
Request total.
This will give you basically the same thing over here.
HTTP request total for the label.
First set of labels, second set of labels, so on and so forth.
I can add method equal to get over here and it'll give me just the requests that were get requests.
I can find the sum of all of these to find the total sum, the total number of requests that have happened that were on a get endpoint.
If I remove the filter, then it will be the total number of requests that have happened till date.
## [38:30]
Almost very similar to the total number of requests that were get requests.
The total number of requests that have happened on the slash metrics endpoint, let's say.
That number is this 32598.
I can also graph this out.
The total number of requests to the metrics endpoint over time have been like this.
In the last few days, 26th May is when we had the live class.
Until today, you know, it's been steadily going up because Prometheus itself is scraping the slash metrics endpoint.
If I look at the slash user endpoint.
Then you know this endpoint I had hit on that day when we had the class.
## [39:00]
And then no one hit this for a really long time.
And then today also, I hit the specific endpoint, which is why there is an update over here.
So sum, call it construct, lets you sum over all the individual values that are present over here.
If I just do this, you will see various graphs.
Here, get endpoint, pay the ones that return the status code of 200 is this graph.
Get endpoint, pay the number of requests that return the status code of 304 is this graph.
If you do a sum, it pretty much just adds both of them and you see an aggregated graph over here.
That is the first type of query you can run and you know, create graphs.
These are things you would be interested in, right?
## [39:30]
You would want to see, yeah, what are the total number of requests that my system is handling?
This is how you can chart them out.
Another important one might be HTTP request duration.
We had created these buckets, if you remember.
We had created these buckets.
HTTP request duration MS sum.
Yeah, this is not a great one.
But if you go to the metrics, you will see for every bucket that we had created.
There was another thing, if you remember I told, which is the sum of the total time that it took.
There are 2400 requests that took somewhere around 0.1 milliseconds.
Then 35000 minus 24 that took somewhere around 5 milliseconds.
## [40:00]
If you add all of these up, the total time that our server has spent serving this request or get request to slash metrics is 67918 milliseconds.
That's 67 seconds approximately because there have been so many requests.
If I do it for the route equal to slash metrics, you will see it shows me 67 seconds is what our server has spent serving the slash metrics request.
If I graph this out, you will see it's a number going up over time.
If I want to see the average time it took for a request on slash metrics to be handled, can you tell me what that might be?
We have the total duration.
## [40:30]
We also have the total count over time.
How many number of requests we have gotten over time.
So what if I divide this by the total number of requests that have happened over time.
And this gives me the average time it took for a slash metrics request to be handled.
The average time is 1.1 milliseconds.
And then it drops down really low to some 0.67 milliseconds.
And it has been consistently going up.
Can you guess why?
Can you guess why?
Whenever anyone is sending requests to week25.100xlx.com/metrics,
## [41:00]
the amount of time it takes for this request to be handled on average has been going up.
Can you guess why?
The answer is this file is increasing in size over time, right?
More and more people are adding things here.
So it is expected.
More and more routes are being hit.
So it is expected for this time, this average time to go up.
At some point it will normalize.
When you know this file has the same size and only these numbers are increasing.
But right now, as some watts hit more and more of our endpoints like this,
the size of this specific file will increase.
And hence, you know, the total, the average time it takes for this request to be handled is also increasing.
At some point it will normalize.
It will plateau because the size of this file will stop to increase beyond a point.
## [41:30]
That's another good metric to look at.
What else do we have here?
Let's look at HTTP, duration, milliseconds, bucket.
This is how much time it, over time, how many requests, how many get requests are less than, let's say,
Duration, yeah, this is not a good rate metric to look at.
This is just, no, this is less than right.
So how many requests took less than 0.1 milliseconds on the slash metrics endpoint over the last few days?
## [42:00]
Not too many.
Initially some did, and then it normalized too.
Duration of the second bucket.
What is this number?
Is this 2.5k?
Around 2500 requests.
That is the same thing we see here.
Around 2500 requests.
Got 100 in less than 0.1 milliseconds.
Most of these 2500 requests happened initially, but as the size of the file increased, most of the requests are now taking between 0.1 and 5 milliseconds.
So if I look at the second one over here, 5 milliseconds, this is where most of our requests are lying.
Alright, we have also gone through some graphs over here.
## [42:30]
One important thing we should discuss before we proceed at all is something called the rate.
We have discussed the sum until now.
If you want to find the sum of all the HTTP requests, let's say, this is how you find it.
Let me do it on the production endpoints.
So we have some data in there.
This is how you can find the total number of requests.
The total number of requests.
The sum of all of these individual requests.
Be it one to, you know, slash endpoint, be it one to slash dot ds store, be it one to slash dot AWS slash AWS credentials.
If you add all of them up, this is the total number of requests that have happened.
## [43:00]
Let's say one last one hour, two hours, six hours, twelve hours, so on and so forth.
But what if I want to find the number of requests per second?
I need to find the rate of requests rather than the sum of requests.
And the answer is you can just put rate over here.
But whenever you put a rate, you also have to specify here.
How many duration of time do you want the rate on?
I repeat.
Do you want to sum up everything in this five minutes and then divide that by five into 60 seconds?
Do you want to sum up everything in this one hour and then divide that by 3600 seconds?
## [43:30]
That is what this extra argument here means.
If I write five minutes here, it means it will take the first five minutes.
Find the number of requests that happened in these five minutes.
Divide that by 300.
What is 300?
60 into 5.
300 seconds is what exists in five minutes.
So it will find data in five minute chunks.
It will find the difference that has come in these five minutes and then divide that by 300
and give you the total number of requests per second over time.
If I run this, it says.
Do you need to be five minutes?
Oh, in the wrong place.
The rate of sum of this thing, five minutes.
## [44:00]
That looks right.
See.
I'll probably have to do rate of sum of rate.
Something like this.
There you go.
If I do the rate of HTTP request total five minutes, it tells me the number of requests
that have been happening per second by taking five minute intervals.
five minute intervals.
What does this interval mean?
It basically means.
Here HTTP requests total.
So I have been, let's say these many.
If I take the interval as five minutes, it will take a five minute bucket.
## [44:30]
Let's say five minutes is from here to here.
And it will find.
How much increase happened?
How much did the number of requests increase?
Let's say that number is Y.
And then it will divide it by five into 60, which is, you know, 300 seconds.
So that by the end of it, I get the total number of requests that have happened per second
in five minute intervals.
If I look at that value, it's closer to 0.66.
Can you see the value over here?
It says 0.66.
Most of the times.
Can you guess why that is?
Why are the number of requests per second?
0.66.
If in one second, 0.66 requests are happening, how many requests are happening in 15 seconds?
## [45:00]
0.66 into 15, which is 0.066 into 16, which is almost one request.
What is this number?
0.066.
If you look at the number, the value over here, if you see it, it's 0.066.
This number over here is 0.066.
And why is that?
Why are there 0.066 requests happening per second?
Because there are 15 requests happening.
So there is one request happening every 15 seconds.
## [45:30]
What was our scrape interval?
It was 15 seconds.
Every 15 seconds, we are hitting v25.100xf.com/metrics.
The Prometheus server is hitting this, which means every 15 seconds, we are sending one request.
And what does that translate to in requests per second?
That translates to 1 divided by 15, the request per second, which is 0.066.
That is exactly what we see here.
Of course, when I hit the server a little too much, this request count goes up.
But most of the time, the request count is this much.
So what does the rate of sum metric give you?
I can also sum this up to get, you know, the rate across all the requests.
Rather than if I don't sum this up, then, you know, I can individually see them for every request.
## [46:00]
But if I want all the requests, I can sum this up.
And the number is still closer to, you know, 0.066 for most cases.
Of course, when I'm hitting the server myself, this number would go up.
But usually, it is 0.066 and you can also see it's going up and going down.
Because we are now finding the rate of HTTP requests.
We are not finding, yeah, number of HTTP requests, of course, will go up over time.
This number will always increase.
If I go back here and just do total number of HTTP requests, that will go up only.
But if I do a rate of HTTP requests, that can go up or down.
That is the slope of this server.
## [46:30]
That could be up.
That could be down based on, you know, what the slope is.
The slope is less over here.
The slope is very high over here.
Then, you know, the slope might normalize eventually.
It might plateau.
It will not go down ever.
But it might plateau if the number of requests becomes 0.
In that case, you know, this slope would also go down to 0.
If you have done, you know, basic physics back in school.
If you find the slope of this, when this flattens out, the slope of this will become 0.
When it is really high, then the slope of this is also really high somewhere here.
So, the thing that we have learnt is, okay, you can now query Prometheus using this Prometheus UI on various stats.
## [47:00]
Now, that stat could be the total number of requests or the sum of the total number of requests
or the sum of the rate of the total number of requests at a 5-minute interval.
So, this is how you can query Prometheus.
Get graphs like these.
If you want tablet data, you can also get that.
You know, the number of requests per second is 0.136 or whatever.
But what do we really want?
We want alerts.
We want a graphical dashboard.
We want something that looks like this.
Even though Prometheus UI is powerful enough, it does give you these graphs.
A more powerful tool that connects not just to Prometheus, but to various other sources is something called Grafana.
## [47:30]
That is what we'll be learning next.
We'll understand, if I go to the Grafana slide over here.
We'll understand, sure, Prometheus UI is great and you can use it to do queries on top of your Prometheus data.
But Grafana is another popular open-source framework that lets you query and create dashboards on top of Prometheus.
Let's understand how does Grafana work, what is Grafana and how can you use it for both creating charts
as well as throwing alerts whenever, you know, a certain threshold is breached, whenever your CPU percentage,
whenever your number of requests go above a certain endpoint, whenever your number of requests per second go above a certain threshold,
## [48:00]
how can you alert a developer, how can you send out emails, so on and so forth.
Let's get into Grafana next.
If you go to Grafana.com, it will say observability plus at your service, metrics, log, traces, profiles and 100 plus pre-built solutions.
What is Grafana?
Even though you can use the Prometheus UI interface, Grafana makes your life much easier.
You can connect your Prometheus data to Grafana to be able to visualize it better, create charts, alerts, all that jazz.
So Grafana is going to be a fresh service that we introduce that will pull data from our Prometheus that can query our Prometheus time series data
## [48:30]
and you know, you can create charts on top of this.
Is it similar to the Prometheus UI?
Yes, it is very similar, but Grafana is a generic solution.
It can connect to Prometheus, but it can connect to other data sources as well.
So Prometheus is just one place that it can pull the metrics from and create dashboards.
You can have other data sources for Grafana, which is why it becomes a more ideal choice.
Not every time will you have Prometheus as your only time series data.
You might have other places Amazon has its own metrics solution.
I forgot the name.
There's this company called Logstash that lets you do logging.
## [49:00]
Any one of these services you can use as a source and then use Grafana to create dashboards on top of it.
We are of course only focusing on Prometheus as our source for now.
Let's understand how can you install Grafana/start Grafana locally.
Again, what would you want to use if you want to start an external open source project?
What did we use when we wanted to start Prometheus?
We used Docker compose or used Docker more specifically.
And similarly, now that we have to start Grafana, we can start Grafana in the same Docker compose.
We can introduce the Grafana as the third container we would want to start in our Docker compose.
## [49:30]
That way, we will have a Node.js application that starts.
We will have Prometheus that starts.
We will also have Grafana that starts on port 3001 on our machine.
Let's copy this.
Let's go to Visual Studio Code.
Let's go to Docker compose and introduce a third container over here, Grafana.
We have the Node.js application.
We have Prometheus.
And we are saying, Grafana, please pull this image from Docker Hub.
Grafana by default runs on port 3000 inside the container.
Then we map it to 3001 because we are already running the Node.js application on port 3000.
We connect it to the network.
And we add an environment variable.
## [50:00]
I think by default also, the password is admin only.
So this doesn't really matter.
I think we can get rid of this.
If I now do a Docker compose up, it starts three containers.
So I go back to the top, do my logs.
So it got lost, but it starts Grafana as well.
As you can see in the logs, we see Grafana as well over here.
If I go to localhost:3001, which is where you know, Grafana is running right now.
It will show an interface like this.
By default, the password is admin.
It's the same thing that we passed over here.
Even if you don't pass it, I think the default password in Grafana is admin.
If you log in, it asks you to change the password.
## [50:30]
I'm going to stick to admin for now.
So the new password also, I'm going to keep as admin or you can just skip this step.
And then, you see a dashboard.
Very similar to New Relic.
If you remember, New Relic also sort of looked like this.
It had, you know, concept of dashboards, charts that you can create.
Sidebar and then, you know, bunch of stats over here.
Similarly, Grafana also has this concept of dashboards that you can create.
But before you create a dashboard, you need to add a source.
You need to tell Grafana, here you are polling data from Prometheus.
So, you'll use these terms very often, you'll hear them very often.
The Prometheus plus Grafana stack.
## [51:00]
What is our monitoring stack?
Prometheus plus Grafana.
What is Prometheus?
The place that stores all of our time series data.
What is Grafana?
A UI on top of all of this data.
Is Prometheus UI also a UI on top of this data?
Yes.
But Grafana gives you 10 different things, is more maintained.
And, you know, is something you want to use for your final graphs, dashboards, charts, alerts.
Prometheus UI is good, but not something you might want to use for your charting needs.
Prometheus is great, has your data source, but you might want to use Grafana over Prometheus UI.
The first thing we have to do is tell Grafana, yeah, this is our Prometheus URL, pull the data from here.
## [51:30]
How can you do that?
You can add a new connection.
And as you can see, it can pull data from Google Analytics.
It can pull data from Amazon Athena.
There are many analytics, dashboards, Google sheets it can pull data from.
So you can create charts on top of any data that you want.
For us, our data is going to come from Prometheus.
So I'm going to select Prometheus over here.
And then click on add a new data source.
Now it will ask me, where is Prometheus running for you?
And where is Prometheus running for us?
It is running on http colon slash slash.
Should I write localhost colon 1990?
Or should I write something else?
Where is Prometheus running?
It is running on localhost colon 1990.
## [52:00]
But can Grafana find it at localhost?
Grafana itself is a container.
So how will Grafana find Prometheus?
Will it find it at localhost colon 1990?
Or will it find it at the name of the container colon 1990?
It will find it at the name of the container.
So this is where you will find.
This is where Grafana will be able to find Prometheus.
It will not be able to find it at localhost.
Why?
Because we currently have a Docker.
We have a Mac machine.
And we have three Docker containers.
## [52:30]
A Node.js application.
Prometheus.
And Grafana.
Grafana.
All three of these are independent containers.
If I do a localhost colon 1990.
It will try to find something running on 1990 on the same container.
All three of these are connected by our networks.
So Grafana can actually identify Prometheus.
At the name of the service colon 1990.
Rather than you know.
Finding it at localhost colon 1990.
So Prometheus colon 1990.
Is the right URL.
Rather than localhost colon 1990.
Of course.
If I want this to connect to my production Prometheus.
If I want this to connect to my production Prometheus.
If I want this to connect to prom.hundexefs.com.
Which is you know.
This.
Production Prometheus instance that I am running.
Then I can simply put prom.hundexefs.com here.
This will now connect to my production Prometheus.
That's probably a good thing for us to do.
Because there is a lot of data over here.
Compared to my localhost.hundexefs.com.
But you know.
Either is fine.
I am probably going to stick to prom.hundexefs.com.
Let me just quickly show though.
## [53:00]
This connection does work.
If I do click on save and test.
It says.
Successfully.
Successfully.
Query Prometheus.
And it worked.
But let me also connect.
Production Prometheus.
As you can see.
Even the production Prometheus.
It was able to connect to.
Why am I connected to my production Prometheus.
Because it has to connect to my production.hundexefs.com.
And it has to connect to my production.hundexefs.com.
If I do click on save and test.
It says.
Successfully.
Query Prometheus.
And it worked.
But let me.
Also connect.
Production Prometheus.
As a source.
Save and test.
As you can see.
Even the production Prometheus.
It was able to connect to.
Why am I connected to my production Prometheus.
## [53:30]
Because it has a lot of data.
From the past seven days.
Versus the local Prometheus.
That I am running.
Just started like a few seconds ago.
So it doesn't have a lot of time series data.
For the past few days.
So I started Grafana.
And I connected it to my production Prometheus.
This seems to work.
Now.
If I go to dashboard.
I can create a fresh dashboard.
And you know.
Add some visualizations here.
Let's see how to do that.
What is going to be our source for the dashboard.
It is going to be Prometheus.
When you go to a new dashboard.
You start to create various charts.
You see an interface like this.
This can be a little daunting of an interface.
But if you go to a new dashboard.
And how can you create your very first chart.
I actually have.
A few assignments over here.
That you can try to create.
For example.
This is what we want our final.
## [54:00]
Grafana dashboard to look like.
We want to see.
The total number of requests.
To the slash metrics endpoint.
That is the very first visualization.
We need to create.
Let's see how can we create that over here.
If you look at it.
We look at the UI.
It has a few things over here.
It has the final chart.
That will appear here.
It has our data source.
Which is the very first visualization.
We need to create.
Let's see how can we create that over here.
If you look at it.
We look at the UI.
It has a few things over here.
It has the final chart.
That will appear here.
It has our data source.
Which is going to be Prometheus for us.
It is what type of data do you need.
We just need simple time series data.
But you know.
You can create.
Bar charts.
## [54:30]
You can create a bunch of things.
We need simple time series data.
And it has.
A variable called.
A over here.
Here.
This A.
Is what will get charted over here.
And here you have to write the query.
Here.
What metric do I want.
I want.
The total HTTP requests.
HTTP requests.
Total.
On.
Which route.
On the.
Metrics route.
This is what it looks like finally.
Remember.
This query.
Is very similar to.
What we had put in the.
Prometheus UI.
If I go to.
Prom.100xFs.com.
What was the query that I was writing.
To see a graph.
That shows me the total number of requests.
## [55:00]
It was this right.
Total number of requests.
On the slash metrics route.
The same thing got created.
Over here.
I created it.
Using a GUI.
I created a variable.
Which points to this metric.
With this filter.
But you know.
I could.
This eventually translates to.
This query itself.
If I run this.
It shows me a graph.
That runs like this.
How you create.
Your very first.
Visualization.
In Prometheus.
By creating.
A single variable here.
A.
You can get very complex.
You can create another variable B.
Then you can do A divided by B.
Things like these.
But we have a simple chart for now.
Where.
## [55:30]
This is the metric we are querying.
On these filters.
This is what this hint is eventually.
But if you do just a metric.
With these filters.
It will show you all the.
Requests that have come to the.
Slash metrics end point.
If you want.
You can create more filters.
Here I only want.
For the method.
Get let's say.
That is actually the only method.
That is anytime hit.
On the metrics end point.
So this filter doesn't really matter.
Metrics is never hit.
With a post request.
Until now.
That is why the only option.
That you see here is get.
So this filter won't change anything.
The very first dashboard.
The very first visualization.
In your.
New dashboard over here.
If you press command S.
You can save it.
You can add a description to this change.
## [56:00]
Call it.
Added the.
Total requests.
Chart.
Save.
That is how you create your.
Very first visualization.
Which is.
Total number of requests that came.
A number that only goes up over time.
I can change this date range.
To the last two days.
And then I see the same data.
Over the last two days.
Let's add another visualization.
Now let's do.
The rate.
Of total number of requests.
How many requests are happening.
Per second.
So what is the metric I want to do.
Again total number of requests.
What filter do I need it on.
I want it on.
When the route is.
Slash metrics.
But.
As you can see.
There is a hint over here.
It says.
## [56:30]
Selected metric is a counter.
Consider calculating the rate.
By adding.
Rate.
It gives you a hint.
Yeah.
This is not very useful data.
How much requests have come over time.
What is more useful.
Is the rate.
Of this.
So I click on the rate hint.
My query becomes.
Rate.
Of HTTP total requests.
On this metric.
And then what is the time interval.
It is a variable over here.
Written as.
Underscore.
Underscore.
Rate interval.
Here.
But you know.
As you change your graph.
This variable becomes dynamic.
Which is why.
It is a good idea.
To not hard code it.
If you want.
You can actually hard code this.
## [57:00]
Inter to be like.
One minute.
Five minute.
Whatever you want.
Longer.
Longer for data.
Using.
If you see a three day data.
Then of course.
This interval will become.
Slightly bigger.
If you see.
Just the data over the last one hour.
Then this interval will become.
Something like you know.
30 seconds.
So.
Leave this as the.
Dynamic variable.
That will eventually be set.
Based on.
The date range that you have.
The number.
Statically.
It's very hard to see.
Let's do this.
To the last 15 minutes.
This number is.
0.133.
Number of requests.
Per second.
## [57:30]
On the metrics.
End point.
At this interval.
Yes.
I know why it is 0.133.
But do you know.
Why it is 0.133.
We will see very soon.
Let's apply this.
Apply and save.
We have two charts.
Let me put them side by side.
Let me change the.
Title on these as well.
Edit.
Let's call this.
Total number of requests.
To slash.
Metrics.
And let's call this.
Rate of total requests.
To slash metrics.
So now.
I have these.
## [58:00]
Two.
Um.
Graphs.
The first one is.
The total number of requests.
That are coming.
The second.
That are coming.
This number is 0.133.
If you remember.
Earlier.
This number was 0.066.
We did this calculation right.
0.066 into 15.
Equal to.
1.
Now it has.
Suddenly doubled.
It has become 0.13.
Something like that.
Why has that happened?
Because now there are.
Two people that are scraping.
The slash metrics end point.
That is why you know.
This number has sort of doubled.
Even locally.
I am hitting the production.
Prometheus end point.
So now two things are scraping.
## [58:30]
Metrics.
At every 15 seconds.
And hence this rate.
Rows up to 0.133.
When I was testing this before.
0.667.
This is the.
What the number should ideally be.
Of course.
If you have no external traffic.
This number should be this much.
Even if you have external traffic.
Because we are only doing it.
From the metrics end point.
The metrics end point.
Should be pulled.
Once every 15 seconds.
Or the rate.
Should be 0.0667.
But since.
We have.
Two people that are currently.
Scraping the metrics end point.
We have.
Two processes that are doing it.
The number has doubled to.
0.13.
These are the two.
Graphs that we had created.
Similarly.
## [59:00]
Can you create.
Very similar graphs.
The number.
And I.
Replace this with.
Total.
Oh sorry.
I don't.
Clone this one.
Let me clone this one as well.
I will replace this with.
Total number of requests.
That are coming to.
Let's say the slash user end point.
I can.
Change this filter to be.
Slash user.
Run query.
And then.
Save.
This is the total number of requests.
That are going to the slash user end point.
This number is 0.
Because we are not hitting it at all.
Let me.
Quickly hit the user end point.
A few times.
Just to make sure that.
You know.
This is actually working.
## [59:30]
There we go.
Hit this a few times.
Now we will see this number go up.
Hopefully.
Let me also change.
Rate of total request to slash users.
And let me make this.
Total request to slash users.
And replace this with.
Slash users.
Apply.
Slash users.
Edit.
Slash user run queries.
There you go.
Method equal to get.
As you can see.
There are two types of queries.
One that return a status code of.
200.
One that return a status code of.
304.
So if you want.
You can you know.
Change this to be.
Wherever the status code is.
## [60:00]
200.
And apply.
And now you will see.
Change this interval to be 30 seconds.
The number of requests to slash users.
Was usually 0.
Just spiked over here.
And again.
The rate of total requests.
Went up by a bit.
To you know.
0.08 requests.
Per second.
It will of course.
Come down again.
Because I'm no longer.
Sending any request to.
Slash users.
That is how.
You can create.
Graphs in Prometheus.
The two graphs.
That we have focused on.
Is.
The total number of requests.
To an endpoint.
The rate.
Of requests.
To an endpoint.
And when this rate.
Becomes really high.
## [60:30]
Is you know.
One use case.
Where you might want to.
Throw an alert.
Yeah.
The number of requests.
That are coming.
For example.
You know.
Number of exceptions.
On your server.
The number of.
511 status codes.
The number of 500 status codes.
That is coming on.
Any endpoint.
These are better things.
To query on top of.
But you know.
This is a good start of.
How you can create dashboards.
Another type of dashboard.
That you can create.
Is you know.
Basically.
Trying a different.
Type over here.
You can create a gauge.
If you remember.
We created this thing.
## [61:00]
Called the number of active requests.
The number of requests.
That are currently hung.
You can create.
A gauge like this.
That you know.
Look at a total number.
Of active requests.
Currently on your server.
This makes much more sense.
If you have a.
Web socket server.
And you're tracking.
The total number.
Of active users.
Currently on your website.
Why is this number 7.
Is a whole different story.
Our active request.
Is currently sort of broken.
If you go to.
Week 25.100xf.com/metrics.
If you look at.
Active_requests.
This number is stuck at 7.
Because of the way.
We have written the code.
Refreshed a few times.
It sort of.
The active request.
## [61:30]
Increases by one.
And it does not decrease.
As you can see.
I was able to increase it to 8.
So.
That's purely because of a bug.
In our.
Implementation.
That we can fix.
But.
I hope you get the idea.
Of how can you.
Create a gauge like this.
And this value will of course.
Go up to 8 now.
Because.
We just.
Increased it.
In like 15, 20 seconds.
You'll see this value.
Go up to 8 as well.
That is how you can create.
Dashboards.
Save the dashboard.
Add it.
More visualizations.
If you want.
You can share this with your friends.
And you know.
Show them.
## [62:00]
Hey this is our dashboard.
Whatever.
Have this up on LCD screen.
In your company.
Where everyone can see these stats.
The other thing is.
No one is going to see these stats.
Throughout the day.
What you want is alerts.
Even when engineers are sleeping.
And the rate goes up by a lot.
You want to alert an engineer.
So how can you.
Given these stats.
Add alerting on top of it.
And.
It's fairly straightforward.
Thankfully they have.
An alerting section over here.
Where you can.
Create a bunch of alert rules.
There are a few complex things here.
You create alert rules.
You know.
When should someone be notified.
Then you create contact points.
Okay.
Who should receive these notifications.
Should it be by email.
Or something else.
And then you create notification policies.
## [62:30]
Here.
When an alert is triggered.
Who should get notified.
Notified.
Which contact point should get notified.
Let's understand alerting next.
Alright.
Let's understand the.
Alerting section of Grafana.
Basically it's divided into three parts.
Alert rules.
This is where you set.
If the number of requests.
Per second.
Goes above.
Let's say 200.
Then that means you need to.
Fire off an alert.
Contact points.
Which means.
Every employee of your company.
You probably put here.
This is the back end team.
This is the front end team.
This is one user.
Who gets notified via Slack.
This is another user.
Who gets notified via email.
And lastly.
## [63:00]
Notification policies.
Configure.
How firing alert instances.
Are routed to contact points.
Down in the back end.
Then the back end contact points.
Should be notified.
If something went down in the front end.
Then the.
Front end contact points.
Should be notified.
Let's begin by adding.
A basic alert rule.
Whenever you do.
You first have to select a data source.
We have.
Prometheus is our only data source right now.
So on top of this data source.
Let's create.
An alert rule.
What metric are we.
Creating an alert rule.
Let's say you.
Want to again.
Check the total number.
Of HTTP requests.
The rate of that.
If it goes above a certain number.
You want to.
Throw out a query.
## [63:30]
And probably say.
The sum of rate of that.
Server.
Called sum.
Run query.
This gives us.
0.133.
This is close to the number.
If you remember.
How did we arrive at 0.133.
Two Prometheus servers.
Are scraping our endpoint.
At 15 requests.
Per second.
That means.
One request.
Every 15 seconds.
Is happening.
From two Prometheus servers.
Which means.
Two requests are happening.
Every 15 seconds.
Which means.
Two divided by 15.
Which is 0.133.
0.133.
Is the.
Current rate of requests.
Per second.
And that's exactly.
## [64:00]
What this guy gives us as well.
We want to set.
An alert condition.
Here.
If.
Firstly.
This is what we store in.
Variable number a.
Then.
They give you a way.
To convert a.
Into you know.
Something else.
If you want to magnify it.
If you want to convert it.
From requests per second.
Into requests per hour.
Or requests per minute.
You can do that here.
With simply taking.
A as the input.
Which is you know.
This variable.
We have defined here.
And if this variable.
Goes above.
Let's say you know.
One request per second.
Then let's say.
We will.
## [64:30]
Fire off an alert.
If you can preview.
It will tell you.
Here right now.
Things are normal.
Right now.
The rate is 0.1334.
So if you.
Put the threshold.
As one request per second.
No alert is being fired.
But if I take this down to zero.
Then you will see.
It says.
The alert would be fine.
Let's keep it at.
0.122.
So it's easier to test later on.
Let's preview this.
It is currently normal.
The return rate.
Is 0.133 requests per second.
And we have set an alert.
At 0.22 requests per second.
Of course.
In the real world.
This should be a very big number.
In the real world.
You probably wouldn't even.
Query or alert on top of this.
## [65:00]
Number of requests.
Can go really high.
When you want to alert is.
The number of requests.
That are returning.
A 500 status code.
Is really high.
That is when you want to.
Actually alert in the real world.
But since right now.
We don't have a lot of.
511 status code.
That our server is sending.
We are simply doing.
If the number of requests.
Per second.
Goes above 0.22.
Throw an alert.
This is something you have to do.
Whenever you create an alert.
You have to put it in.
Some sort of a folder.
For example.
I can create.
Alerts.
On.
Backend folder.
And you can.
Store your.
Specific alert over here.
## [65:30]
And lastly.
You should.
Give it some labels.
These become important later on.
Let me create a label called.
Team.
And set it to be.
Backend.
You can almost.
Already guess.
Where these labels.
Will come into picture.
They will come into picture.
When we are finally sending alerts.
Here.
More things here.
For example.
You know.
Requests.
What kind of.
Alert is this.
This is.
High threshold alert.
So on and so forth.
You can add.
Various.
Key value pairs here.
Type.
Let's say.
Error.
## [66:00]
You know.
You can.
Give it various labels.
And these labels.
Become useful later on.
When you want to decide.
To be notified.
If the type is warning.
And team is back end.
Then maybe only the.
Lower level employees.
Should be notified.
If the type is severe.
And team is back end.
Then the CTO.
Should be notified as well.
So you know.
These labels help you.
Design.
Device policies later on.
And hence.
You should you know.
Be very descriptive over here.
Add a bunch of links.
Annotations.
Feel free to ignore for now.
And click on.
Save rule.
And exit.
You have to give it a name.
## [66:30]
Let's call it.
Alert one.
There's another error somewhere.
Select an evaluation group.
Yet.
So let's create one called.
What is an evaluation group?
It basically means.
How often.
Should you evaluate this?
Let's call this.
Slow evaluations.
And let's.
Let's say the interval.
At which it should be.
Checked.
How often.
Is the rule evaluated?
Let's say we want it to be.
One minute.
Five minutes is a little too less.
A little too much.
We want.
Every one minute.
We check.
The evaluation.
So we have created a new evaluation group.
What is the goal of an evaluation group?
## [67:00]
How often.
Would you want to check this alert?
If you select very low number.
Then you know this is working really hard.
Every second checking it.
If you select one hour.
Then your systems can be down for one hour.
And you won't get alerted.
So you know.
Somewhere in the one to five minute range.
Is good enough.
All rules in the selected group.
Slow evaluations.
Are evaluated every one minute.
Because that's what I.
Set the evaluation period for this time.
Pending period.
Period in which an alert rule can.
Be in breach of the condition.
Until the alert fires.
The thing about these alerts is.
Here you might have a spike randomly sometimes.
Something happened.
Your system went down.
For some reason you had a spike.
You don't want to wake up an engineer.
If there was a random spike.
And then you know it went down again.
And hence.
## [67:30]
If this alert.
Is triggered for more than five minutes.
Is when you should actually call an engineer.
So what is this period over here?
The pending period.
The period in which an alert rule can be in breach.
The alert has been breached.
The number of requests.
Have gone above 0.22.
But.
You don't want the alert condition to raise.
Just yet.
Wait for five minutes.
If after five minutes also the alert is up.
Then you know.
This is the time to.
Wake up an engineer and call them.
Now let's save it.
And it says alert one.
Rule has been saved.
Step two.
Add a contact point.
Let's say you have only one engineer in the team.
Named Kirat.
Or you know.
Maybe.
Let's call it backend.
Which basically means you have.
## [68:00]
The emails of.
All your.
Backend team employees.
And you can save this contact point.
What is the contact point?
You can pretty much you know.
Put all your notification rules for a team over here.
There's this user.
And then there's you know.
This user.
You can.
Store all of these emails over here.
You can also decide a different way to.
You know.
Ping them for example.
Discord.
And you can save the contact point.
This won't work.
And email won't be sent out right now.
Because we haven't really added.
Email credentials anywhere.
You can't just send out emails from Grafana.
Unless you have.
SMTP.
An SMTP server somewhere.
So if you want to actually send out an email.
You will have to.
## [68:30]
Create an SMTP server.
Put the credentials in your.
Prometheus.yaml file.
Somewhere here.
You'll have to put SMTP credentials.
And you know.
Put your host username.
If you're connected to Discord.
Similarly.
You might need a Discord bot.
That can actually send those messages.
So.
Whenever you create.
An alert tool.
Wherever you create it.
For example.
PagerDuty.
You need to connect PagerDuty.
To your Grafana.
Lastly.
Notification policies.
We want to create.
A new notification policy.
That says.
Here anytime.
The team is equal to backend.
Oopsy daisy.
Edit.
Anytime.
An alert happens.
## [69:00]
For the.
Alert which has a label team.
Which is set to backend.
Then you send out an email.
To the backend team.
Being used by.
One notification policy.
The backend team.
Contact points.
Will be notified.
Whenever.
An alert happens.
That.
Has the label team.
Set to backend.
And maybe you know.
The type.
Set to error.
Similarly.
You can add another policy.
If the team is backend.
The type is severe.
Then the CTO.
Also gets notified.
You add another contact point.
Here for.
The CTO.
That's wrong.
And then you can say.
Here.
If.
## [69:30]
An alert happens.
With.
Any team.
Doesn't matter.
But the type is severe.
Then we have.
The CTO needs to be notified.
And you know.
CTO needs to know.
Something like this has happened.
Let's trigger this alert rule.
We have an alert rule.
And as you can see.
It says.
Normal.
Nothing is wrong over here.
The rule is working as expected.
So.
That's right.
So.
The number of requests.
Per second.
Go up.
At least.
Over you know.
0.22.
Which is the threshold.
That we have set.
Let's open the dashboard.
In another tab.
## [70:00]
And see.
The total number of requests.
Per second.
To slash user.
That should spike up.
Really soon.
Send some more requests.
Send it to the metrics.
End point.
Doesn't matter.
Our.
Alert is on.
The total number of requests.
Doesn't matter.
If it's on the metrics.
End point.
So let's just pull all of these.
End points.
Very aggressively.
And then as you can see.
The status became.
Pending.
The alert is.
About to be fired.
We set a five minute interval.
Which is why.
It hasn't yet fired.
It will wait for five minutes.
And even after five minutes.
## [70:30]
If this specific.
Alert is up.
Which means people are still sending.
A lot of requests.
Will this become fired.
And you know.
The contact points.
Which in this case.
Is going to be.
You know.
Me only.
Will both get notified.
Again.
No email would actually.
Get sent out.
Because I don't have.
A website like.
Mailgun.
Or Bravo.
These are all.
Email provider companies.
So you can go here.
Sign up.
Create SMTP credentials.
Put them here.
If you actually.
Want to send out.
Emails to users.
Go on.
Go on.
## [71:00]
Go on.
Go on.
Go on.
Go on.
Go on.
that are happening to /users, it shows you the total number of requests that are happening to /metrics, so on and so forth.
We've also created some alerts on top of these conditions.
For example, one alert rule that we have created, which currently is in the pending state,
is if the total number of requests, the rate of total number of requests, the sum goes above 0.22,
is when this alert should be thrown. And if I run this query, it shows you the current values back down to 0.133,
## [71:30]
because I'm not hitting these endpoints aggressively anymore.
But if I do hit them, then you know, this number would again go up by, you know, above the 0.22 threshold.
That would mean the alert would fire again.
That's how you can do alerting. If I go to the alert tools, now you will see it is back to normal
because, you know, the number of requests per second decreased.
If I hit this endpoint again, it will again go to pending.
If it remains in that state for more than 5 minutes, is when the user would actually get alerted.
That is how you do alerts on Grafana, and that's all I had for this video.
## [72:00]
Let me go back to the slides and make sure there's nothing I'm missing.
The last light wasn't alerting, so I think we should be good to go.
Yep. With that, let's end it. I'll see you guys the next one. Bye-bye.
