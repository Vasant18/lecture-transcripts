# 19.1 | Websockets and Advance backend comm

## [00:00]
be enjoyable and easy as we transition to 1 to 100 you will see this very often in fact
you might have seen this in the CICD class as well okay you know this is CICD like it's
so simple and I say okay um most you know as you move to system design as you move to
senior roles the things that you are learning are harder conventionally you know it feels
very jarring but once you understand them they are so easy and they give you so much
power catch this is it and you can you know negotiate better salary you know answer questions
in senior engineering interviews so on so forth and they're also more interesting they're
one step ahead of everything we've done today is one such class um before we start the class
I will share you know some where we are at what we are doing what we are going to do I've
gotten a few points this is purely based on talking to a few people who are now being
## [00:30]
referred and you know I'm seeing some inconsistencies some things that you should try to fix if
you are going to if your goal with the cohort was getting a job um the number one if you
weren't able to afford much you got zero to one zero to one people can stay till the end
of the month learn some SE stuff for the next one month um and zero to one is almost complete
there are some very off-topic random things like open API spec that we need to cover sort
what I'll add them as offline videos but I think it's time to move on to you know some
some solid senior stuff um start contributing to these repositories you have enough knowledge a
lot of your peers are already doing it um and there are decent bunch of issues there's
like a lot of things to improve one small thing I can
point out is you know since Soham has lectures now you know we'll probably have DSA lectures
## [01:00]
a very good thing to add might be okay if this is a DSA track and you know there's a problem
the problem statement comes right here it's not very difficult to add there are some parts
that are difficult but UI is easy simple back end is easy um there are harder stuff which
you know we'll cover in 100 but simple things you can start to pick up there are a lot of
issues there I would start contributing only then do you know okay do you really understand
it can you understand other people's code so people who want zero to one try this out
there are a lot of people contributing I'm not being able to keep up with PRs but I will
like I'll be spending a decent chunk of time here um please focus on English for remote jobs
unfortunately you know the first filtering criteria is everyone wants to know can they talk do they have decent communication skills this
skills. This was a great thing about Abhishek, this is a great thing about Harpreet as well. Sorry,
## [01:30]
it's Harpreet right here. They're both pretty good in English. Even though they're good in Hindi,
they're good in English as well. Speak slowly, get a mic, have a decent background, you know,
simple stuff if you're going for an interview. As an intern, I think this is decent. It's to
ask, "Harkirath, you can talk about 4CR." Yeah, as an intern, even I did not make this much in
college. Like this was my, this little bit more than this was my Goldman offer. So I think as a
college intern, this is a decent task. As a fresh air full-time, this is a decent task. If you have
more experience, frankly, we can choose, but I think this is a decent task. That's all I wanted to
share before we start. We're very close to, I'm obviously concluding 0 to 1, but there will still
be more classes that will be beginner-friendly sort of, and you know, a bunch of offline videos
that will come throughout this month. 0 to 1 people can stay this month. With all of that context,
## [02:00]
let's get right into today's session. Today's session is on advanced backend communication.
This is the first topic of 1 to 100, where we understand, we were able to understand HTTP until
now. What else exists? How can backend systems talk to other backend systems? That is the context of
today's class. The most important implementation we will do today will be of WebSockets, which is
this thing you see right here, but there are many ways for backends to talk to other backends. We'll
discuss a bunch of these ways today. We'll discuss the implementation of WebSocket today. Tomorrow
probably we'll go through either Pub/Sub or messaging queues. That's the goal for this week. They are
## [02:30]
very jarring, but actually fairly simple backend variable to cover. Let's get right into today's
session. This is a brief graph of how backends communicate, but before that you might ask Sir Kirat,
backends communicating? Why does one Node.js backend need to talk to another Next.js backend or Golang backend?
Why does this need to hit the server? Usually communication happens between a client. There is a
browser over here that hits a backend system. Why is one backend system talking to another backend
system? And the answer is, as your application goes, you don't want to keep everything in a single
## [03:00]
server that is exposed over the internet. You are literally saying like this backend server,
people can hit from their browsers and I will put everything here, including sensitive things that
you know, probably you probably don't want exposed here. Also, there is something called asynchronous
processes. Sir Kirat asynchronous, I understand a little bit. What is an asynchronous process? A very good example is a
notification that you might get on your phone when you transfer via Google pay. When you transfer someone
hundred rupees via Google pay, the actual transfer minus hundred on your bank plus hundred on their
bank needs to happen on this layer. Most probably most probably the primary backend needs to take care
## [03:30]
of it, but the notification, the email eventually going out to them, the push notification coming out,
the SMS going out can happen in its own time. Even if it happens after 10 seconds, it's fine.
The primary backend server that's handling the core of your business should probably not be worried about
this. Another good example is analytics. If you have a lot of people coming to your website,
your primary backend server, your express server shouldn't be tracking, Oh, a million requests
are coming. Let me put them in the database. It should be offloading all of this to someone else,
even if the final response, you know, comes after something. Another good example of this is if you,
if you go to any exchange or backpack.exchange, for example, the trading bit, if I actually trade
## [04:00]
something needs to happen instantly. But if you look at the rewards, which, you know, let's say show you
how much volume have you done, which, you know, it says here $16,000 or whatever. This, even if it
happens after one day, it is fine. This is not a necessary thing for the person to see right now,
but trading, trading needs to happen instantly. These are examples of core system backend handling
the, you know, requests of the user and core thing that they need instantly. And then a bunch of
backend processes handling asynchronous requests. After a day, we will calculate how much money have
they made. Another good example of this is if you go to Dukan, if you've heard of Dukan, Shopify,
## [04:30]
if you go to mydukan.com and sell some t-shirt, you will see all of your orders. Where is Dukan?
I mean, I won't open the dashboard, but you get the idea. If I log in over here, I will see a dashboard
like this. The total sales are usually, you know, they come at end of day. At end of day, you see,
today you made 54,000 rupees sale, but every order you're seeing immediately. So this is an asynchronous
process that will calculate how much money you made throughout the day. Everything else is a synchronous
process. These asynchronous processes usually run on different servers and your primary server
needs to talk to them. It needs to tell them, okay, please, after one day, calculate the total
## [05:00]
money this person has made today on Dukan. What is Dukan? It's a place, it's like Shopify, an e-commerce
website where you can sell products to other people. And then you have a dashboard where you can track
how much money they have, how much sales they have done, you know, their total sales of the day,
so on and so forth. So this is how general backends are architected. You don't put everything in a
single place. That's the worst idea ever. It's also called micro services. If you've heard of it,
you have various small, small services talking to each other. You don't have one monolith. You don't
have one very big server. That is why backends need to talk to each other. The question is,
how do backends talk? Does this backend server send an HTTP request to other backend server?
## [05:30]
Let's take an example. Let's say you're on Dukan and someone made a sale, as in your,
some end user bought your product. A request will come here.
Thank you.
## [06:00]
Thank you.
## [06:30]
Thank you.
Thank you.
Thank you.
## [07:00]
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
What are pub subsystems?
We'll discuss tomorrow most probably.
But as the name suggests, they're called publisher subscriber systems.
Your backend, one can publish an event and that says someone has bought a t-shirt and then
this backend can pick up and send them an email.
This backend can pick up, send them a text message.
This backend can pick up and aggregate their sales, this number in the database.
There are, you know, various ways for backend to talk to each other.
We'll discuss one of them today.
I hope it's clear.
Okay.
## [07:30]
Why do backends need to talk to each other?
Cool.
Given that context, let me share some examples of, you know, when backend systems would talk
to each other and when you would have such decoupled backend systems.
Good example is for Paytm.
When you say, I want to transfer 100 rupees to someone, it will immediately talk to the database.
Immediately do a plus 100, minus 100.
It might actually do this also by an asynchronous process.
But let's assume this happens instantly, but it will push onto a queue to send them a notification.
Send them a SMS on their phone number.
Send them an email.
Why can't it do it over here?
What if the email service is down?
## [08:00]
What if whoever you are using for phone number is down?
Will you, you know, make the plus 100, minus 100 in the database and keep waiting.
Okay.
Phone number.
Okay.
You want your end user to wait?
No.
Their thing is done.
They wanted to swap balance.
The balance has been swapped.
Everything else can happen in its own time, which is why you push these onto queues.
What are queues?
Well, as the name suggests, it's a queue.
But like, show me a real implementation of a queue.
We will see this tomorrow most probably.
But like a good example here is, you know, RabbitMQ if you've heard of it.
Or Redis also has a concept of queues.
I will push this onto a queue and then the push notification service.
If it is down, it's fine.
## [08:30]
It will still remain in the queue.
Whenever it comes back up, it'll start to pick up messages and send people push notifications.
Then the push notification might take a lot of time.
It does.
Because when you send someone money on Google Pay, when your Swiggy order is delivered,
you don't instantly see a notification.
You see it after 20 seconds, sometimes after 100 seconds.
So these systems can be highly asynchronous.
Another good example is lead code, which is something like we're trying to build on projects.100xteps.com.
People come here and are able to, you know, submit coding problems.
When someone comes to your platform and submits a coding problem, should you on this backend
itself evaluate that?
You shouldn't.
Because the C++ program that they are submitting might have an infinite for loop.
## [09:00]
That will take up your core of this main backend system for running that while loop infinitely.
So you definitely don't want to run other people's code directly over here.
Where should we run it then?
You should run it on, you know, some separate service, some separate server.
You should not run it on the primary backend.
So what can you do?
You can take the user submission and push it onto a queue.
Most probably lead code and even us, you know, when we build this, we'll have two queues.
A premium user queue, whoever has paid, their submissions will reach here.
And then a free user queue.
If someone has not paid, their submission will reach here.
This is being handled by a small machine or, you know, just a single machine or two machines.
## [09:30]
Premium user queues is being handled by a bunch of big machines.
There shouldn't be any record here for more than three seconds because these people have paid.
They need to have a good experience.
So this is another use case where, you know, your backend would delegate a task to other backends.
And then eventually whenever the submission is complete, this big machine can tell the database,
you know, accepted, rejected, TLE.
And then, you know, the end user can just pull the backend and get the status.
That's exactly how lead code does it.
We'll see this very soon.
But that's a brief of backend systems talking to each other.
How you build bigger backends as you have complex applications.
What is a complex application?
## [10:00]
Great example of a complex application is lead code.
This is the complex part.
In Swiggy, delivery tracking is a concept part.
The driver keeps moving again and again.
That system needs to, you know, track them and notify the user if they are close enough.
In case of PTM, as I said, notifications is, it's not the difficult part,
but it's the part that needs to be delegated in case of an exchange.
As I said, the order filling needs to happen immediately.
When you go here and buy, or if you go here and sell, then the buy or sell needs to happen immediately.
But reward point calculation or, you know, notifying the user that your order was filled can happen in its own time.
Another good example is if I withdraw my crypto.
If I say I want to withdraw, you know, whatever, I have 36 USDC.
## [10:30]
I want to withdraw 30 USDC, click on continue.
This will also happen in its own time because this is dependent on the blockchain.
Whenever something is dependent on another service.
For example, you never buy phone numbers to SMS other people.
You usually depend on another service.
Twilio is a good example for this.
If you've heard of Twilio.
Twilio lets you send SMSs to other people.
Similarly, SendGrid is an example of a company that lets you send emails.
These are highly unreliable APIs.
Phone numbers can go up and down.
SMS might not be received.
Whenever you're dependent on something like this, you maintain a queue.
Why Hakirath?
Because whenever this service pulls the message, if it fails, it can just push it back to the queue.
## [11:00]
And then retry after some time.
That is why a queue makes a lot of sense for systems where you're dependent on an external service.
What is a good example?
Blockchain is a good example.
If you're ever doing withdrawals on exchange or, you know, this is also a good example.
Sending SMS, sending emails, so on and so forth.
That is a decent context.
I'm hoping this is straightforward.
Let's do a quick poll, but then let's proceed to the next section.
Are we good to go guys?
Yes or no?
Alright.
So next up, let's understand the types of communication.
This is common interview question.
Whenever you're in an SEO interview, they will ask you, in your last company, was there backend communications?
## [11:30]
How many?
Did you have microservices or did you have monoliths?
You will say, sir, we had microservices.
That's the more, you know, authentic answer to give.
Then they will ask you, how did your systems communicate?
Synchronously or asynchronously?
Now this is jargon.
I did not know what, I knew what HTTP means.
I knew what WebSocket means.
I knew messaging queues, pubs, everything I knew when this was asked to me in an interview.
I did not know what is synchronous communication.
What is asynchronous communication?
But if you think about it, it's pretty obvious.
If one system is talking to another system directly, as in either via HTTP, ignore this.
You don't know WebSockets right now.
So please ignore this.
This is also debatable if it's synchronous or asynchronous.
But HTTP is a good example of, okay, one system is directly pinging the other system.
## [12:00]
This is one system.
This is another system.
It's directly telling the other system, okay, bro, please send message via, let's say, HTTP call.
This is an HTTP call.
This is a synchronous call.
Okay, do it right now and give me a response.
I will wait for your response.
When you are waiting for a response from another service, what is that?
That is synchronous.
What is asynchronous by the same argument?
When you don't wait, when you just push it to a queue and you're like someone else will handle it.
As long as it was pushed to the queue, you are good.
You are good.
You don't have to wait for acknowledgement from the other service.
## [12:30]
You push it to a queue, you move on, you do your own thing.
What is a good example?
Messaging queues.
When this backend is putting something in a messaging queue, it is putting it there.
And it's like, okay, someone else will pick this up and send the final email.
My job is done.
That is what asynchronous communication is.
Messaging queues is a good example.
Pub/Sub systems are a good example.
Server side events, debatable, but I did put it here.
And WebSockets is debatable.
Why is WebSockets debatable?
If you know WebSockets, I'll share quickly why it's debatable.
Because when you have a WebSocket connection, you send the other side data.
You don't wait back for acknowledgement.
That doesn't happen in HTTP.
When you send some HTTP data, you wait for a response.
## [13:00]
When you send a WebSocket data over a WebSocket wire, you don't really wait back for response,
which is why it's very debatable whether it's synchronous or asynchronous.
I would say it's synchronous because you are immediately sending the other service.
Okay, I do this.
Versus in these asynchronous systems, you are publishing to something, a messaging queue,
a Pub/Sub, and then the other services can pick them in their own time.
You're not telling the other service directly, okay, please do this.
So that's a brief about an interview question.
How did your backend systems talk in your last company whenever you're giving an interview?
Sir, they talked asynchronously.
We had messaging queues between our main primary server and our email server.
## [13:30]
The primary server would push things onto a messaging queue.
The email server would pull it from it and, you know, send it out to the end users.
It's a brief of the types of communication.
This is just sort of an interview question I had, so I thought I'd share.
WebSockets is the next one.
Hakirath, why are we learning WebSockets?
Is this also used for backend systems to talk to each other?
Not yet.
WebSockets is rarely used for backend systems to talk to each other.
It is usually used for a browser to talk to a server.
Hakirath, browser to talk to a server?
Browsers to talk to a server via HTTP.
We have done this so many times.
You create an express server.
Why are you introducing a new protocol called WebSockets for browsers to talk to a server?
Good question.
## [14:00]
The answer is WebSockets provide you something extra.
There is actually a small inefficiency in HTTP, not inefficiency.
It's just something that's missing that WebSockets provide you.
Okay, Hakirath, what is that inefficiency?
Before that, let's understand what are WebSockets, the official definition.
WebSockets provide a way to establish a persistent full duplex communication channel over a single
TCP connection between a client, typically a web browser, can be a backend system as well,
but typically a web browser and the server.
Something like this.
It creates a persistent connection.
## [14:30]
Hakirath, how is it different from HTTP?
In HTTP, you don't create a persistent connection.
This is your browser and this is your server.
You send a request to the server.
You wait for the response.
As soon as you get the response, you close the connection.
It is not persistent.
Send, get back response, good to go.
What are WebSockets?
WebSockets say, here a lot of communication needs to happen between the client and the server.
Let's create one single connection.
The client or the browser can send events to the server.
The server can send events to the browser.
Hence the word.
## [15:00]
Full duplex communication.
What does full duplex communication mean?
It means duplex.
Both the sites.
Browser can send events to the server.
Server can also send events to the client.
Can you ever do that in HTTP?
You can never do that in HTTP.
HTTP means server can't send events to a browser.
You cannot go to the server and be like fetch HTTP colon slash slash user underscore domain dot com slash something.
The server can't ever find the browser.
The browser can find the server by hitting a certain endpoint and the server can respond back.
## [15:30]
The server can never push events on its own.
WebSockets server can do that.
That is why you might want to use a WebSockets server for use cases like this.
Given, I've given this sort of definition.
What is a use case, a practical use case of WebSockets?
When do you want server to push events to the client without the client even asking for it?
If the client needs something, it can just ask for it again and again, right?
Why does the server need to push?
Usually a good example here is, again, exchanges or, you know, 10 different applications.
But exchange is a good example because you'll see a lot of activity here.
Can you see these numbers going up and down?
Can you see these trades?
## [16:00]
So many trades are happening.
People are buying, people are selling.
If you use HTTP to get, you know, what sale has happened?
What sale has happened?
Can you give me the next order?
Can you give me the next order?
What is happening here?
Some event is happening.
Every time you see an order here, someone is going and, you know, buying some Solana.
Someone clicked on buy over here.
You see that order over here.
All of these coming back.
If you do this via HTTP, you will send a thousand requests to the server and then every second
and then it'll respond back.
Every time you send a request, you do what's called a handshake.
I don't know how many of you have gone through computer network classes, but whenever you're
sending an HTTP request, whenever you're doing a fetch, for example, you know, to API.backpack.exchange/getorder,
## [16:30]
something like that.
Whenever you're sending this fetch request, you are sort of doing a very big overhead of sending
some headers and then getting back an acknowledgement.
And then again, sending back another acknowledgement.
A three-way handshake and then you actually send the data.
So there's a lot of overhead you have to send with every request.
If you have to send a thousand requests a second, then you have to send this a thousand times.
Not good.
Which is why you want to use WebSocket servers.
The handshake happens only once.
Handshake happens once.
And then everything after that is you send data, you send data, you send data, you send data.
And in this case, the data is, you know, the orders that have been placed.
## [17:00]
Can we see this in action?
Yes.
If you right click, click on inspect and click on the network tab over here and refresh.
You will see a WebSocket connection.
Which is very hard for me to find because my search bar went away.
This happens every time.
But let me search for it.
There you go.
Ws.backpack.exchange.
If I click on this, very similar to an HTTP request, I see a WebSocket connection.
And if I click on messages, I see a bunch of messages the server is sending me.
If you look at the body of these messages, you will see it is sending you back.
## [17:30]
You know, the depth change over here.
The depth change over here.
The depth change over here.
What is depth?
Don't worry about it.
But you know, any real time events that you're seeing, all the trades that are happening,
this order book being updated is coming via WebSocket connection.
This is a primary use case of where you want to use a WebSocket connection.
And why, Kirat?
Why can I not keep sending?
Give me the current order book.
Give me the current order book.
Overhead.
You'll be sending 20, 30 requests a second.
Just create a single connection.
Tell the server if I please keep sending me messages.
And then the server will just keep sending you the current state of the order book.
The current recent trades that are happening.
So on and so forth.
WebSocket connections that you do.
Use cases for WebSockets.
Real-time applications.
## [18:00]
What is a real-time application?
A chat application is a good example.
You know, this, everything you see over here is a good example.
All these events are happening in real-time.
You don't want to refresh the page.
You want these come to you quickly.
That is why.
That is one thing, place where you want to use WebSockets.
Live feeds.
This actually is a better place to put, you know, a crypto exchange.
Financial tickers.
Graph going up and down.
Even if you open Binance, you will see, you know, a very similar order book over here
that is getting updated.
This price graph will go up and down.
This price will keep changing as orders get matched.
As you can see, it became something else and something else.
This is a real-time application.
A ticker.
Ticker being, you know, the current price is a good example of where you want to use real-time
## [18:30]
communication.
Interactive services.
Yeah.
Google Docs.
Or, you know, whatever.
Replet with two people typing at the same place is also a place where you want to use
WebSockets.
Why not use HTTP?
As I said, you will keep sending requests again and again and again.
And you don't want that.
You don't want to send.
There's a lot of overhead that comes with a request.
What is overhead, Akirat?
You're sending a lot of extra data along with, please give me Solpais.
You are doing a three-way network handshake, which is, you know, very computer networks
concept.
But if you've read through it, you're sending a request, the server is responding back.
I got you.
And then you respond back with, I also got your acknowledgement.
You do a three-way handshake and you're doing it again and again for every HTTP request.
## [19:00]
And you can still do this.
Companies still do this.
Even though it's an ugly approach, companies still do this.
In fact, Leadcode does this.
When you go to leadcode.com and try to, you know, create a submission.
Let me quickly do that.
My God, my eyes.
White mode.
Okay, there you go.
Dark mode.
If I do a submission over here, if I go to some problem, open the network tab.
Click on network.
When you click on submit, as I said, the application might take one second, 10 seconds.
It doesn't matter.
Eventually it will do your submission and it needs to push an event.
It needs to tell you, okay, your submission succeeded or failed.
## [19:30]
So WebSockets is a good use case here because the server needs to push an event.
Whenever you are submitting to lead code, if this is lead code, server, you tell them,
I have created a problem or, you know, submission.
It will tell some random, it will push this onto a queue.
Some other service will pick this from a queue and then actually do the submission.
And then whenever the submission is succeeded, it will put this in the database.
Okay.
Successful or failure.
Ideally, when this event happens, it should also tell a WebSocket server,
the submission failed or succeeded.
And then this backend WebSocket server should respond back to you.
Okay.
## [20:00]
You know, you got a wrong answer.
That's how I would expect to build the system.
But how does lead code do it?
Lead code uses something called polling.
What they do is, okay, you submit the problem.
It is still doing a very asynchronous operation.
You know, request going to a queue, getting picked from a queue, getting solved.
And then the final submission being stored in the database.
But the user doesn't connect to the lead code server via a WebSocket connection.
I repeat, the user doesn't connect to the lead code server via a WebSocket connection.
It just keeps asking every one second.
Is my submission done?
Did I get a TLE?
Did I get a wrong answer?
It keeps sending that request again and again.
It keeps polling the lead code server.
Did it happen?
## [20:30]
Did it happen?
This is another way to do real-time communication.
You can always poll a server.
Okay, did my thing happen?
You wanted to send me something.
Can you please send me?
Rather than the server sending you something, you can just keep asking again and again.
Do you have my data?
Do you have my data?
Do you have my data?
And that is how lead code does it.
If you click on run over here, you will see a bunch of slash check requests are going out.
The first request does the submission.
This one, most probably interpret solution.
Look at the payload.
I'm sending my code over here.
And then a request goes out to slash check.
That responds with status pending.
Another request goes out to slash check status pending.
Another request goes out.
I am polling.
Do you have my submission?
Do you have my submission?
## [21:00]
And then eventually, you know, when the, when this whole process succeeds and the database has your final solution.
When you ask for the data, you get back, you know, your submission was accepted, rejected, whatever.
So yeah.
Long polling is another way to do real-time stuff.
Should you do it?
Probably not.
Depends.
It works.
Does it work in case of, you know, a place where so much data is incoming so fast?
No.
For an exchange, does not matter.
Does not work.
For a lead code like solution might just work.
In fact, it does work.
They're such a big company.
They still do this.
Cool.
That's how, what are WebSockets?
Next up is just a bunch of implementation.
How do you create a WebSocket server?
How do you scale a WebSocket server?
So writing a bunch of code.
## [21:30]
Fairly straightforward code.
Let me do a quick poll.
Are we good to go guys?
All right.
So WebSockets in Node.js.
Let's understand how can you create a server, a WebSocket server?
How can you send data from a server to a client, client to a server?
There are many implementations of WebSocket in Node.js.
Just like you can create, you know, if you want to create an HTTP server in Node.js, you
can use express or if you remember, you can use, I don't know if I introduced, but that's
another HTTP framework or you can introduce, use, you know, HONO.
These are all implementations of the HTTP protocol.
## [22:00]
These are all implementations of the HTTP protocol.
These are code that a bunch of people have written.
And then you just use their code and create your HTTP server.
You don't worry about how the HTTP protocol actually works.
These developers have worried about that.
You just use their code.
Similarly, WebSocket is also a standard.
You can read about how should a WebSocket server be on, you know, IETF.
This RFC.
And you know what he'll tell you, the WebSocket protocol does this.
And then, you know, you can read about how a WebSocket server should be built.
When you're in a trading company, if you ever joined Jane Street.
## [22:30]
If you know the, what's his name called?
The YouTuber called Jomatech.
He used to work at, I don't know, some trading company.
He built, like he literally was his task was to go to this, read about the protocol and implement it from scratch in C.
A lot of times companies that really care about latency of systems talking to each other.
We'll build a WebSocket server from scratch in, you know, some low level language.
But does it matter for us?
No, we will highly depend on, you know, someone else who has written all of this code in JavaScript, C, C++ doesn't matter.
Just because you're using a library like this, that says, you know, that's on NPM.
Doesn't mean it's written in JavaScript.
It actually can be written in C++ as well and have an API on top that's in JavaScript.
## [23:00]
So I don't know how this WebSocket client is written, but it could have just been written in C or C++.
Either way, these are three popular implementations.
The first two are pure WebSocket implementations.
The third one called Socket.io is something you might have heard of, might have seen.
This is the first beginner friendly way to, you know, do full duplex communication for backends to talk to frontends and frontends to talk to backends in a persistent way.
You probably don't want to use Socket.io.
There are a few problems with it.
The biggest one being, even though it's written on top of WebSockets and you can sort of convert a Socket.io server into a WebSocket server, it's harder to support multiple platforms.
If you create, if you create a Socket.io server, your website will be able to talk to it.
## [23:30]
But if you're creating an exchange, you also have to create an app.
What if you create an app that's in Android?
Then you need a Socket.io implementation in Android.
There is one that exists, but what if you want to create, you know, a Rust server that needs to talk to your Socket.io server.
Then you need Socket.io implementation in Rust.
And all of these exist.
Like there is a Socket.io Android client, there is a Socket.io Rust client.
But you know, these are not maintained as much.
WebSockets is a very global protocol.
## [24:00]
So WebSocket clients generally exist very frequently.
There's an Android WebSocket connection.
Websites will support WebSockets by default.
So you know, in the browser Fetch, just like there's a Fetch API.
If I right click, click on Inspect.
That's how Fetch just exists as an API to send a backend request.
WebSocket also exists as a construct on the client that you can just use.
So browsers will support them from scratch.
Rust also has a WebSocket client implementation.
So even though you can use Socket.io, probably shouldn't.
A lot of companies started here because it's very easy to use it.
It gives you some constructs like rooms that let you do, you know, very simple.
Let you send data to clients very easily.
## [24:30]
But you should avoid it.
And you know, just stick with the core WebSocket protocol.
Now let's get to some coding.
Fairly straightforward code.
If you've written an express server, this would be very easy to write.
Let's write WebSockets in Node.js.
But you know, the protocol remains very similar.
You can write a WebSocket server in Rust, in Golang.
It doesn't matter.
Everywhere it's, you know, the protocol core remains the same.
It is a persistent connection between a client and a server.
If you want to, feel free to follow along.
I'm going to write this code.
Even though it's fairly straightforward code.
But yeah, let's write it from scratch.
The first thing you have to do is create an empty folder in your laptop.
So let me do that.
## [25:00]
Let's call it week 19 WebSockets.
And then let's initialize an empty Node.js repository here.
npm init -y to create an empty package.json.
I repeat, create the repository, sorry, create the folder.
Go into the folder and then do a npm init -y to initialize a package.json.
Then initialize a ts-config.json by running npxtsc -y to create.json.
Now open it in Visual Studio Code.
All the steps are here.
## [25:30]
I'm assuming it's pretty straightforward by now.
So I'm not going to wait a lot, but I'll still do a folder.
Week - 19.
All right.
I have the project open here in Visual Studio Code.
If you look at the files, simple package.json, simple ts-config.json, create a new folder,
call it source, create a new file, call it index.js.
I will take a pause here.
And you know, do a poll.
Feel free to take your time if you are behind.
I know a lot of people like to code as well.
Can I proceed guys?
## [26:00]
Can I proceed yes or no?
And select no if you want me to wait for five minutes.
Can I proceed?
No.
Okay, that's fine.
I will wait.
No rush.
Let's take a small mini five minute break.
Let me answer a few questions in Q&A until then.
All the steps are here.
Try to create a WebSocket server by your own.
Can't we use HTTP pipelining for making HTTP persistent?
First time I'm hearing this HTTP pipelining and the small answer is probably no.
Multiple HTTP requests to send.
Oh, okay.
I have heard of this.
It lets you send multiple HTTP requests with a video conference.
Does it let the server respond back without you sending a request?
## [26:30]
Maybe it does.
There are a lot of sort of ways for a front end to talk to a backend and exchange data.
Two more protocols that, you know, happy to talk about here.
Quick QYC and WebRTC.
If you use both of them, then also a client can talk to, you know, another client or another
server persistently.
There are various ways for, you know, you to do two-way communication between two clients.
But your WebSocket is the most popular one for real-time communication.
Won't the server get overloaded with so many multiple collections?
It will.
So more horizontal scaling in case of software architecture.
## [27:00]
That is correct.
We will get to that in the last slide.
Is that why lead code is ditching for cost savings?
I think it's just, okay, it's just complex to maintain a WebSocket.
Why do you want to create a fresh server?
And then, you know, make your user do two connections.
One, an HTTP connection every time and then another lead code server.
I think just to keep things easy.
They're going long-pulling.
I don't think money saving is something in their head.
Redis is not open, so I was going to ignore the, yeah.
Will you cover Rust as a WebSocket?
Something I'm thinking.
It will be very long if I do.
But we won't be able to do Solana contracts very well if you don't know Rust.
We'll see.
What is polling?
Long or short polling?
Polling is what lead code is doing.
Every second, bro, do you have something?
No, I don't.
Bro, do you have something?
## [27:30]
I don't.
I have something?
I don't.
Long polling is, okay, bro, whenever you have something, respond back.
Take your time.
I know you have something.
Your submission will eventually succeed.
Whenever you get the response, maybe it's in 10 seconds, respond back to me.
That is long polling.
I'll wait, I'll wait, I'll wait.
Keep my connection open.
When you have the response, send it back to me.
What is polling?
Do you have the response?
Yes or no?
No, I don't.
Do you have the response?
Yes or no?
No, I don't.
That is polling.
What is long polling?
Bro, whenever you have the response, send it back via this HTTP.
Reshare screen.
## [28:00]
Okay, we'll just take a proper break only then.
Seven more minutes.
We'll start at 7:50.
Ishan Sharma, just ping Rookie.
We need TAs for a 3 cohort.
It'll be a lot of questions.
Because there's not a lot of content on it.
Please explain why not use Socket.io.
Yes.
The reason I said was, okay, if you created a Socket.io server.
Very good.
You created a website, very easily you can connect from this website to Socket.io.
But now you have an Android app.
Now you have to include a new dependency in your code base.
## [28:30]
For all you know.
I/O.Socket.io Socket.io Client 2.0.
Every platform, thankfully Socket.io has good support.
It's not like it will not work in, you know, a Java program or a Rust program.
They have created clients.
But it's not the core protocol that IETF created.
IETF created WebSocket.
Every language has a WebSocket support.
Android where you can simply, I don't know, you probably have to have a dependency here.
But you know.
Website where you simply have WebSocket as a construct.
Even in Android, a lot of support for WebSocket clients.
What is a client?
Something that can connect to a WebSocket server.
Socket.io, all the clients are community-made.
## [29:00]
So we will have to create a client in Rust, in Go, so on and so forth.
So in CE.
So for that reason, you will have a lot of dependencies.
That's the only reason.
Do it next year.
We will eventually.
Like today.
Polling causes a lot of database calls.
It does.
You are polling it.
Not a lot.
Like you can handle this.
You have to delete code.
At a certain point.
20,000.
How much are they polling?
Once every two seconds.
Your database can handle 5,000 requests a second.
What if adding to the Q and Q is down does not accept it?
Exactly.
That is a beautiful question.
The question is.
## [29:30]
In fact, if you go to this video of mine.
Harkirat Singh Roadmap, Fullstack.
Somewhere I say, if your Q is down, you are screwed.
This one.
Both of this video pretty much covers what we are covering today.
Complete Fullstack Roadmap.
If my abuse a little bit.
When I say, sure.
If your Q is down, you are screwed.
Q key, you know.
If this is your server.
And you know, your end user is like.
Okay, bro.
I want to send my friend 200 rupees.
And the queue where you are storing, you know.
All the events.
Is itself down.
Then what will you do?
You can do a few things.
Either you can revert the transaction.
Sorry.
You will not get 200 rupees.
Our notification system is down.
## [30:00]
Probably shouldn't do it.
If a notification gets missed.
It's fine.
What you can do is, you know.
Send data to another backup storage for now.
Whenever you know the queue is down.
Send the data to a backup storage.
And then whenever the queue comes back up.
Seed the data from the backup storage.
Harkirat, what if the backup is down?
Yes.
What if the server is down?
Of course.
If things are down.
Your system, your people will see downtime.
The question is.
What do you consider as, you know.
An important event.
If you consider push notifications as an important event.
Then even if the database call succeeds.
You will revert the database call and tell the user.
Sorry our systems are down right now.
Please don't.
We won't accept your question.
What if backend one goes down?
Then your website is down.
If backend one goes down.
## [30:30]
Then your end users cannot communicate.
To your system.
On PTM if you send someone money.
It will say request failed.
It will show you an alert.
Your primary backend is down.
Your primary backend is down.
Doesn't happen very often.
You can't do anything.
If your auxiliary services are down.
Then you are still fine.
If your auxiliary services.
This is down.
This is down.
This is down.
It's still fine.
Okay, you know.
Main backend server is up.
Database calls are happening.
If it is a PTM application.
The person's balances are being updated.
They are not getting notified.
It's fine.
But you know.
The primary thing is happening.
But if this itself is down.
You can't send other people money.
As simple as that.
All right.
I think we have 2 more minutes.
Backpack WebTockets.
## [31:00]
There is a simple Rust WebTockets.
Nothing new.
Where do you implement queue?
In the backend itself or in the server?
It is.
You know.
A queue is just a server.
That is running RabbitMQ.
There is a server.
Like let's say whatever.
DC2 server.
That is running.
Either RabbitMQ or running Redis.
Whatever is your queue implementation.
It's just another machine.
It's nothing special.
It's a machine.
That is running a protocol.
Or you know.
A project.
That supports queues.
That lets people push to a queue.
That lets people pop from a queue.
Having error while doing npxtc-init.
Just copy a random tsconfig from a project here.
Go to an index.
Just go to.
Open a random project.
Copy all the tsconfig from there.
It just creates a tsconfig.
## [31:30]
It's nothing new.
Golang is not in battery.
We would have done Golang if we were doing Cosmos.
We're not doing Cosmos.
Probably so.
One more minute guys.
Then we'll start.
Since Cloudflare workers don't use no disk.
It's just another machine.
It's just another machine.
It's nothing special.
It's just another machine.
It's just another machine.
It's just another machine.
We're doing Cosmos.
We're not doing Cosmos.
Probably so.
One more minute guys.
Then we'll start.
Since Cloudflare workers don't use Node.js as runtime.
Then how do you use WebSockets there?
I'm sure there's a WebSocket implementation there.
WebSockets.
Oh.
Are you asking about WebSocket clients?
Are you talking about WebSocket servers?
You cannot create Cloudflare workers expose HTTP endpoints.
They don't let you do serverless WebSockets.
## [32:00]
In fact serverless WebSockets are very hard.
So this is the, you know, your Cloudflare fleet.
It only exposes things via an HTTP layer.
If your question is, can my this thing, Cloudflare worker, create a persistent connection
to another WebSocket server that's a normal WebSocket server?
Probably can.
Even though it's not in, you know, I'm sure the Cloudflare runtime, you know, supports WebSocket
clients, but this is serverless.
You probably never want a serverless server to have a WebSocket connection.
What is the point of a persistent connection?
This goes up and down very quickly.
So yeah, serverless is a big no-no for WebSockets.
All right guys, 750.
Let's proceed.
We will be understanding a WebSocket implementation in Node.js.
## [32:30]
Just writing some code.
You can literally copy this code and ask ChatGPT.
Can you give me the same code in Rust?
It will.
Can you give me the same code in WebSocket?
Sorry.
So you know, the code pretty much remains the same.
The main goal is the idea.
How do you create real-time connections?
How do you scale real-time connections?
Does not matter what stack your WebSocket connection is dictating.
Let's take things off by writing it in Node.js.
Hopefully by now, a few of you have followed these steps.
Let me quickly follow them as well.
I'll do a poll after I finish as well.
I created a tsconfig.json.
I'm going to change the rootdir to be ./src.
I repeat.
The rootdir to be source.
## [33:00]
So that all my source code is picked up from there.
Outdir to be ./dist.
Right?
The final output should be here.
Then I will add the ws library as a dependency.
As I said, there are various libraries.
Just like there is express, there is koa, there is a cow, whatever it's called.
Oh no.
Similarly, there are various WebSocket implementations.
We are using this one in the middle right here.
So I will add that as a dependency.
And then here is some code.
We can rewrite it.
We can copy it and go through it.
It doesn't matter either way.
It's like less than eight, ten lines of code.
One thing that you should know about creating WebSocket connections.
Whenever you are creating a WebSocket server, you are actually creating an HTTP server only.
## [33:30]
If you go through the protocol, the WebSocket protocol.
How is it built?
The first connection that the browser makes.
The first request that the browser sends is actually an HTTP request only.
It gets upgraded to a WebSocket connection on the server.
But the first request that goes out is an HTTP request, which is why whenever you are creating a WebSocket server, there is actually an HTTP server running under the hood.
It is still exposed on a certain port, which in this case is AT-AT.
So you are actually creating an HTTP server.
Only the server, whenever it gets a WebSocket request, it upgrades the request to be a WebSocket full duplex connection.
## [34:00]
So I have two implementations of a WebSocket server.
One using the HTTP library, which is a library we haven't ever used.
This is the native HTTP library in Node.js.
And then there is express, which we have used many times.
So feel free to choose which code you would like to write.
In the end, there will be an HTTP server that will be handling your requests.
So the very first thing I do here is create an HTTP server by calling HTTP.createServer.
And saying anytime a request comes, just send them back, hi there, if it is an HTTP request.
## [34:30]
Very similar to me putting, you know, app.get/*, send the user some response.
If you don't understand this, just go through the express code.
This is how you would write HTTP servers natively in Node.js.
What does natively mean?
It means without depending on any external library.
But you are saying we don't need express.
Yes, you don't really need express.
HTTP is good enough.
Then why do we use express?
Express gives you very clean routing.
It gives you an easy way to create middleware.
It has a very nice ecosystem of middleware that you can use.
That is why you use express.
But you can still create an HTTP server natively in Node.js.
You never have to do a, what does natively mean?
## [35:00]
It means you don't have to do NPM install HTTP.
This comes bundled in Node.js itself.
Create the server and then we will use the WebSocket library, the WS library over here.
Post WSS equal to new WebSocket server and give it the HTTP server as an argument.
You can also do this without HTTP servers.
You can do no server colon true.
It will still create an HTTP server.
You need, you still need an HTTP server, but you know, a lot of times you want multiple WebSocket connections.
You want, whenever a user connects to WS colon slash slash API dot Binance dot com slash WS slash one thing.
## [35:30]
They go to one WebSocket server.
And then, you know, if they connect to whatever, I don't know, WS slash user data, they connect to another WebSocket server.
So you can read through, you know, the code of WS library.
They have a bunch of examples on their website.
Let me quickly show you.
Now let you do very fine grained configurations of, you know, creating a WebSocket server.
As you can see, it lets you do something related to performance.
How much should you allow the user to send?
Sending and receiving data examples, sending binary data over the virus, so on and so forth.
We have a bunch of examples.
We are choosing a very simple example.
The client can send some data, server can respond back to some data.
So create an HTTP server, create a WebSocket server instance, new WebSocket server.
## [36:00]
And then this might seem a little jarring.
So let's come to this later.
But lastly, server.listen.
You can remove all the WebSocket logic, comment on the WebSocket logic.
This will just be a simple HTTP server.
That's handling requests.
When you add the WebSocket.
When you add the WebSocket.
## [36:30]
You can remove all the WebSocket.
And then you can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
## [37:00]
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
## [37:30]
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
You can remove all the WebSocket.
Any time there is a connection.
Any time someone, if this is a client over here,
and then this is a server.
## [38:00]
Any time someone initiates a connection,
control should reach over here.
Control will reach this specific function,
and you will get access to something called,
you can call it whatever you want,
but you know, a WebSocket instance.
A socket instance.
And on this socket instance,
you can be like,
any time there is a message,
WS, WS.on, not WSS.on.
WS, or you know,
to make it even cleaner.
Let's call this socket.
Socket.onError.
Any time there is an error,
just log the error.
If this feels jarring,
this is similar to, you know,
the error,
and then console.logError.
## [38:30]
And any time there is a message,
then to every client that is connected,
there might be multiple clients,
there might be this guy,
there might be a second guy,
so on and so forth.
To every client that is currently connected
on the WebSocket server.
WSS.client.forEach,
for every client,
if the socket connection is open to them,
because a lot of times,
it takes time for the socket connection to close,
sorry, to open,
a lot of times they might drop off,
so this will, you know,
throw an error.
So you should make sure that the connection is actually open,
and then send them the data.
If the data,
incoming data was binary,
send them binary data.
## [39:00]
If the incoming data was ASCII or, you know,
simple UTFA or text,
send them the text.
This feels jarring,
remove is binary as well.
You will anyways not use any, you know,
binary data today.
So,
this might feel a little weird.
There's too many things have happened.
Socket.
These two are just registering a few events.
This one is,
if error happens,
do this.
If a message comes,
do this.
This is,
as soon as the user connects,
send them a hello.
Tell them hello,
you have connected to the server.
Send them a message.
This is a simple send.
These two are event registers.
We have registered.
Whenever there is an error on the socket,
## [39:30]
log the error.
Whenever there is an incoming message,
for every client that is currently connected,
send them the same data
that was sent by the end user.
Very similar to a chat application,
right?
If you are in a chat application,
if one user sends you a message,
you broadcast it to everyone.
You send them,
this person said hi,
you send them hi,
send them hi.
In a multiplayer game,
if I shoot you,
or if I move one step ahead,
for example,
if you're,
this is like another one of,
another company I used to work at
that was a real time game,
very similar to a real time game,
something like this,
where people can come talk to each other,
move around.
If I move,
## [40:00]
everyone in the room needs to know
I have moved to, you know,
X, Y,
which is why I send a message here,
it gets broadcasted to everyone.
It needs to be broadcasted to everyone.
That is exactly what our server is doing.
Whenever there is a message,
broadcast it to every client,
because this is the most common use case.
You might have some logic here.
So, you know,
if client dot room equal to,
Harkirath room,
only then forward them the message
or something like that.
But you know,
let's say everyone is part of the same room
in, you know,
a game like this.
Everyone is part of the same room.
If I move a bit,
everyone's machine needs to see,
Harkirath has moved to X, Y.
And we can, you know,
ignore this part.
## [40:30]
I think that was a decent explanation,
but if not,
we will do a poll.
Let's quickly run it and see it in action.
Let's see,
whenever you create a connection,
do I get back a message from the server?
And whenever you send a message,
does it broadcast the message to everyone
that is currently connected?
Let's see.
How do you create a connection to this server?
I have written some server code.
I have written this thing over here.
How can I write the client code?
How can I make this client connect to this server?
First, let's run the server.
TSC-D to run the server.
Compile the TypeScript code
## [41:00]
into JavaScript code.
Node-disc/index.js to run the server.
This will start your HTTP server on port 8080
or, you know, whatever,
WebSocket server,
whatever you want to call it.
Given that the server is running,
how can I connect to it?
You need clients,
either a browser
or something like Postman.
Maybe Postman,
if it lets you send HTTP requests,
maybe it lets you send WebSocket corrections as well
or a mobile app.
All of these can be various clients to an HTTP server.
Let's use something called Postwoman,
which was an open source project created.
Someone created a few years ago when I was in college.
Eventually got acquired, renamed.
## [41:30]
I don't know.
But it's called hopscotch.io today.
So if you go to hopscotch.io,
it looks very similar to Postman.
It lets you send HTTP requests.
It also has a real-time layer.
I think someone told me Postman also supports this now.
I could be wrong,
but this will definitely support this.
I've used it many times.
So what you can do is go to hopscotch.io.
Let me just paste this in chat.
And go to the real-time section.
What is the real-time section?
You can't say you can send HTTP requests.
From here you can create WebSocket connections.
So let me try to create a WebSocket connection to localhost:8080.
## [42:00]
The way to do that is click on connect.
Let me inspect.
Go to the network tab.
And let's try to click on connect.
See what happens.
I'll wait for 15 seconds.
What have I done?
I've followed all the steps here to create an HTTP server.
Then I have run the HTTP server locally by first compiling the code
and then running the code.
It is running on port 8080.
If I go to localhost:8080,
I do see hi there.
So if I send an HTTP request,
then this server does respond back with hi there.
If I create a WebSocket connection,
let's see what happens.
Again, if I go to hopscotch.io,
## [42:30]
and then this is my connection URL.
Let me expand the network URL.
Click on connect.
It says connected over here.
And as you can see,
there's a WebSocket connection in the network logs.
Very similar to the one I showed you on the Backpack Exchange
or on Binance.
Everywhere, whenever you create a WebSocket connection,
you can track it in the developer tools.
Thankfully, you know,
Chrome supports this now.
And if you go to messages,
you will see hello message from the server.
Where does this come from?
The server sent me a message.
It comes from this line right here.
What was this line?
It said whenever a connection is created,
send back to the user hello message from the server.
## [43:00]
If I put a log here,
user connected.
And then, you know,
maybe maintain a user count.
Let user count equal to zero.
Connected.
User count plus plus user count.
I can see as users connect.
And you know,
I can log that in my terminal.
If I restart it.
And, you know,
try to connect one more time.
Now I see user connected one.
Let me open another tab.
And connect from here.
Now I see user connected two.
Let me send a message from here.
Hello from client two.
Send.
I get back some object.
There's a bug somewhere.
We can fix it very soon.
## [43:30]
But I do get back a message from the server.
I also get back a message in my other.
Where did it go?
Where did it go?
In my other one as well.
It says object blob.
Because I removed all the is binary logic.
Let me add that back.
From our binary.
Data.
Is binary.
Was this the logic?
Let's look at the slides.
Binary is binary.
Binary is binary.
All right.
Binary is binary.
All right.
Binary is binary.
All right.
Binary is binary.
I'm sorry defaulted to false.
And it will still work.
Because we're not sending binary data.
We're sending textual data.
## [44:00]
Let me start.
I just reverted the code to what it was here.
And then if I connect from here.
And then connect from here.
It says two clients are connected.
Because one is connected here in browser one.
Another is connected here in browser tab two.
If I send message from the first one.
Hi from client one.
Send.
I get it back.
And then the other user also gets it back.
We have created a real time chat.
This guy can send hi from client two.
It comes back to me.
I also send it.
I also get it back.
Another guy also gets it.
This is how.
You can do two way communication.
I am sending messages to the server.
Server is responding back to me.
Server is also sending the same message.
## [44:30]
To another client.
Very common way to build a multiplayer game.
A multiplayer chat system.
So on and so forth.
Is this clear enough?
Because if this is.
Then we'll be moving to something more interesting.
Are we good to go guys?
Do we understand this?
Not a lot.
Okay.
We will take a pause.
Let me answer a question.
I'm sure there's something obvious I'm missing.
What's up?
I'm looking at Q&A.
Not working.
Not working.
Not working.
Not working.
Not working in Express.
Not able to do this in Express.
Not working.
Recap.
All right.
Let's first try this in Express.
## [45:00]
Let's go back to this thing right here.
Let's copy the code.
I did not test this.
Let's paste it.
Let's paste it here.
Let's run a npm install express.
And @types/express.
Let me run tsc-b.
To compile the code.
Let me run node dist/index.s.
To run the code.
It's a long running process.
It is running on port 8080.
It might not work.
I did not test this.
It doesn't work.
Connect.
It does say connected for me.
I get back a hello message from server.
Let me send.
Oh.
It says disconnected.
As soon as I send a message an exception comes.
## [45:30]
WebSocket is not defined.
Let's see.
There you go.
It does not work.
Because there is a bug.
What is a bug?
WebSocket is not defined.
Can you import it?
Yes sir.
We can.
Should it work now?
Probably should.
This was never defined.
Which is why you know.
You did not.
This line sort of crashed.
I just imported it from WS.
I think this is where it comes from.
Let's try that one more time.
Connect.
Connect.
Hi from client1.
I get back.
Hi from client1.
Other person also gets back.
Hi from client1.
So what was the bug?
When I was copying code around.
I forgot to import this from the WS directory.
## [46:00]
Other than that.
Does everything remain the same?
I import express from express.
I create an HTTP server.
Forget all the other logic I have written.
Just focus on these four lines.
App.get slash.
Let's start send hello world.
Very simple express application.
Remove all WebSocket logic.
Import express from express.
Const app equal to express.
If there is a get request here.
Send them hello world.
And then.
App.listen.
8080.
Don't even worry about.
Assigning it to a variable.
Simple stuff.
Done this many times.
If I start this, what happens?
## [46:30]
Locals.
8080.
If I go.
I get back hello world.
If I go to a random route.
It says cannot send a get request to slash ASD.
I go to this.
It says hello world.
Very simple HTTP server.
Using express.
Now what do I say?
I say.
I will also create a WebSocket server.
Const WSS equal to.
New WebSocket server.
Where the server is which one?
This HTTP server over here.
Given that we have this HTTP server.
You write this logic.
You only have to write this once.
I know this can be a little jarring.
But you know.
## [47:00]
Eventually you will see.
Whenever we create a big application.
Let's say we create a game.
Then you just send this request to another request handler.
This much is your code usually.
Data.
Something like this.
And then you know.
Request handler exists someplace else.
So your boilerplate code is this much only.
Your request handler has the meat of your logic.
If the message was.
Move.
If this is a real time game.
If you're creating something like this.
The message that the client will send you will be something like.
I have moved up.
Or I have moved down.
So you know.
Your request handler will have all the logic to handle it.
Your index.ts file won't look this big and ugly.
But since right now we're not writing any application logic.
We're creating a simple chat app.
## [47:30]
This is what we've written.
Whenever there is a connection.
If there's an error.
Log the error.
Remove this.
Whenever there is a connection.
Control should reach here.
What does control should reach here mean?
It means.
Your JavaScript thread will reach over here.
And it will have access to a WS variable.
Anytime there is a message from that client.
Control will reach here.
You don't have to do anything complicated.
Simple.
I received a message from the client.
That's all.
And you just log it on the server.
You don't send it back to anyone.
If the user sends me a message.
Server logs it.
And then.
Remove this as well.
Let's create a very simple application.
Let's create something like lead code.
Where the user.
## [48:00]
Rather than sending you messages via HTTP.
Will now send you a message via.
You know.
This message letter.
Less than 19 lines of code.
Why would the user do this in lead code?
Why would they not send a get request or post request?
Theoretically.
I get it.
They would not.
They should probably send an HTTP request.
But let's say.
You want them to send.
Whenever the person is on lead code.
And the person is solving a problem.
And the person clicks on the submit button.
Or run button.
You want them to send the data.
From a WebSocket connection.
Theoretically.
Let's say.
Then.
We are just logging it right now.
Of course.
Eventually you would put this in the database.
Do a bunch of things.
## [48:30]
But we are just logging this.
This is very simple.
WebSocket logic.
Create a WebSocket server.
Whenever there is a connection.
For that specific connection.
Whenever there is a message.
Log it on the server.
Let me try to compile and run this.
Try to go through this.
And marinate this code.
Specifically.
These six lines of code.
For like.
15 seconds.
Then let's try it.
Then we will do another poll.
This does not really use the power of WebSockets.
It is not doing server side events.
It is not pushing data from the server.
But you can.
You can always write that logic.
You know.
Okay.
Ws.send whatever.
But cool.
We are not doing that right now.
## [49:00]
Simple.
Straight forward.
Just receive messages from the end client.
Log them on the server.
If I run this code now.
Let me put this on the left.
Put this on the right.
I go here.
And connect.
It gets logged over here.
On the server.
Send messages.
Server is logging them.
Very similar to HTTP.
Only.
I am not sending a new HTTP request every time.
I have created a single WebSocket layer.
If I.
Disconnect and reconnect.
Go to the network tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
## [49:30]
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
## [50:00]
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
I have created a new web tab.
And as I send messages, let me send a few messages.
I'm sending all the messages over the same WebSocket connection.
I'm not doing a fresh handshake every time.
I'm not sending multiple requests.
Single request means I'm resending data again and again.
And what is the server doing with this data?
Right now it's just logging the data.
Can it do more?
Yes.
It can respond back to the user.
It can send messages to other WebSocket clients that are connected.
## [50:30]
It's not doing any of that right now.
But do we understand WebSockets and implementation in Node.js?
85%, 83%.
Could not create.
But as always, 15-20 more minutes of class, then questions at the end.
So let's try to wrap up because there's not much left after this.
I think at least.
So give me some time to wrap this up and then I'll take questions at the end.
I'm sure if you go through the recordings, you'll be fine eventually.
Yeah.
Let's go through the client side code next.
## [51:00]
And then as I said, questions from 8:40 onwards.
I think we'll be done with the next 20 minutes or so.
Cool.
Let's proceed to the client side code.
Given you have a server, as I said, the server can be connected from a browser.
Let's say, you know, a react app or a next app or from Postman or the thing that we just
connected from Hopspots or from a mobile app.
Question is, how does a react application connect to the server?
How can I create a game?
Very similar to, you know, how can I create a chat application?
Very similar to any chat application you might have seen in the past.
The answer is, as I said, when you create an HTTP server, when you created an HTTP server,
## [51:30]
how did your browser talk to it?
How did your react code talk to it?
How did your normal HTML code talk to it?
I use the fetch API.
The browser provides the fetch API, or we use this library called Axios,
which also under the hood uses the fetch API.
For HTTP connections, I use the fetch API.
And similarly, if you have a web socket server, you can use the web socket API.
If you search for web socket over here, it already exists.
It gives you a very nice constructs to connect to a web socket server.
Let's see how that happens in a react application.
## [52:00]
For a react application, let's quickly initialize one.
First, make sure you have a Node.js server running locally.
Make sure you have an express server running locally.
Preferably an express server that, you know, has the same code over here or over here.
If you're using this code, make sure you import web socket from the WS library.
Or you can use this code as well.
Copy that code and paste it.
Restart the web socket layer and create a react project.
Maybe right next to it.
Maybe right next to it.
Maybe not.
Right next to it is fine.
Just create it.
Create a fresh project.
## [52:30]
Create here.
It does not matter.
The reason I don't want to create it separately is because if you close this,
then you know, this will also close.
You can choose how you want to do folder management, but I'm just going to create it
inside the backend project, which is something you shouldn't do.
You should have, you know, a root folder which has the backend code and then the frontend code.
Monorepo style.
But what am I doing?
Let me also do that in this case.
Let's start the web socket server in a terminal.
Let's start it in a separate terminal so that we can open the react project here.
So let me open a terminal over here.
I'm already in week nine WS.
I'm going to start the web socket server here.
## [53:00]
The web socket server is running.
Now I will create a fresh react project in a different folder and open that in visual studio code.
Hopefully that is clear.
This one is running the web socket server.
Let it run because we have to connect to it.
Backend is running here.
We are going to create now.
So first create a fresh react project.
NPX create wheat at the rate of latest.
NPX.
I think it is this.
I could be wrong.
It is something else.
What is it?
NPM create wheat at the rate of latest.
My bad.
NPM create wheat at the rate of latest.
We'll create a fresh react project.
## [53:30]
Call it react WS.
I already have that.
So let me name it react WS week 19 and select react as the framework that you're using.
TypeScript as the language that you're using.
Let me go to react WS week 19 and open this in visual studio code.
Would urge you to do the same.
Create a fresh react project.
Open it in visual studio code.
Then run NPM install to make sure all the dependencies are installed.
## [54:00]
You don't see the red squigglies that I see over here.
We'll wait for two minutes before I proceed.
All right.
Depends it installed for me.
But I'll take a break.
Let me look at Q and A. Just initialize the react project until then.
How to persist socket data in DB.
Example, persisting group chats.
How do you think?
Just store wherever you have the request handler.
For example, you know, here you have it in.
Here whenever you're getting the data, just do a Prisma call over here.
You can optimize it.
You probably don't want to do DB calls here.
You want to again send it in a queue and eventually, you know, have the database be
eventually populated because you know, a lot of people will send chat messages.
You don't want a lot of people because you probably want to bulkify the DB calls.
So you do a bunch of optimizations, but you know, the simplest approach is do a DB
store over here.
So you can do a bunch of optimizations, but you know, the simplest approach is do a DB
store over here.
So you can do a bunch of optimizations, but you know, the simplest approach is do a
DB store over here.
## [54:30]
You can do a DB store.
How are we differentiating every user?
You don't care about the platforms they connect from every client.
You will have a client ID.
You will have a, you know, this case, you know, you can do a lot of people.
You can do a lot of people.
You can do a lot of people.
You can do a lot of people.
You can do a lot of people.
You can do a lot of people.
You can do a lot of people.
You can do a lot of people.
You can do a lot of people.
You can do a lot of people.
You can do a lot of people.
You can do a lot of people.
You can do a lot of people.
You can do a lot of people.
You can do a lot of people.
You can do a lot of people.
You can do a lot of people.
How are we differentiating every user?
You don't care about the platforms they connect from.
Every client, you will have a client ID.
You will have a, you know, this client.id, a way to identify them.
## [55:00]
They might send a first message that shares their cookie, shares their token,
so you can identify them on the server.
And then, you know, eventually, every other request, you can identify.
So this is this person.
We will not be covering Nest GF.
How does Hotspodge know to subscribe on messages?
To send the messages.
I think you are coming from the Socket.io world.
Question that you're asking is, how does it know the message,
it needs to subscribe on messages?
This is the only thing that WebSockets send.
You send a type message, you get back a type message.
You can't change this to, you know, event one, event two, like Socket.io, you can.
Go.
I think the reason you're confused is because you used Socket.io in the past.
## [55:30]
Both, you send the call.
And you're asking, you know, the message.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
## [56:00]
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message is that you're asking.
You're asking, you know, the message says any message that is coming will come here.
## [56:30]
And whenever you send, you send back a message.
There is no different types of way to send, very similar to socket.io,
where you can be like, you know, socket.onA, socket.onB.
Can't do that here.
How can I send messages to a specific user like WhatsApp?
Yeah, you iterate over all the clients and then, you know,
## [57:00]
find that specific client and then do a client.send for that user.
Eventually, this will come at some, in some project.
This will come when we build whatever Zelda, you know, you can get,
this question will get answered there.
All right, cool.
Can I proceed?
Do you have the backend running locally?
Do you have a simple react project started locally?
Are you good to go?
Okay.
So whenever you have a react project, what do we do?
We go to app.tsx and, you know, remove everything subsequently.
We don't want any random logic here.
Then we do, you know, put routing over here.
## [57:30]
We have react router DOM, all that jazz.
We're not going to do any of that today.
We'll put everything in app.tsx.
Ideally, you should have a chat component.
If you're creating a chat application and there you should create a socket connection.
I'm stating everything here.
Create a state variable called socket.
You don't really need it right now, but let's create it.
Socket, setSocket equal to useState null.
It is null initially.
Akirat, why?
Why is it null?
We'll see, but very soon we'll see.
Initially it's initialized to null.
And you know, you can also be like, if not socket, then return loading.
So that while the socket connection is being generated, the user sees a loading.
## [58:00]
And then create an effect at the top, a use effect that runs whenever the component mounts,
which means, you know, the first time the application mounts, to create the actual WebSocket connection.
ConstSocket, I mean, AI is helping me out too much here.
Yeah, there you go.
I'll go over it one by one.
Let me just type it out myself.
ConstSocket equal to new WebSocket.
Where is this coming from?
You did not import it.
It is natively present in the browser APIs.
That's how you never have to import fetch whenever you're sending a fetch request.
## [58:30]
You don't have to import WebSocket.
Akirat, I had to import Axios.
Yes, Axios is an external library.
That you have to import.
But fetch, you don't have to import.
WebSocket, you don't have to import.
You create a WebSocket connection.
And then what do you do?
Socket.onOpen.
When the connection gets completed, you have an open connection.
We're just logging connected.
You can do a bunch of things.
You can, you know.
Ideally here, you should do setSocketSocket.
You should set the state variable here.
Now you are connected.
Now the loader should go away.
The user should see a loader until the socket connection is actually open.
If I do this, if I do a setSocket outside, then, you know, the effect will run.
## [59:00]
Even when the socket is not open, the user will see the final page.
It shouldn't happen.
The user should see the final page only when the socket has been open.
So you can at least say something like this.
Connecting to socketServer.
Something like that.
And when the connection opens, you actually set the socket variable.
You will see a type error over here.
The type error says argument of type WebSocket is not assignable to parameter of type setStateActionNull.
It's basically saying, yeah, you told me the type of this is null.
How are you trying to set a WebSocket instance on it?
And the answer is whenever you are creating it, you have to pass the types that this can have as a generic.
## [59:30]
This can either be a null or can be of type WebSocket.
That is how the red squiggly will go away here.
Whenever you are initializing useState, you can pass the types that it can become.
It can be null or it can be WebSocket.
It is initialized to null, but eventually gets set to socket.
Whenever the socket is open, you log connected.
And anytime you receive a message from the server, you log message received.
Hakirath, you have written the logic.
Okay, when the server responds, we log something.
How can I show that thing?
You can just put it in a state variable, right?
You can be like const_messages set_messages equal to useStateMTI.
## [60:00]
And then whenever you receive a message, you can be like set_messages m dot dot m comma message dot data.
Something like that.
What did you write over here?
It basically means append to the set_messages data.
If you don't understand this, you can also just be like const_latest_message comma set_latest_message equal to emptyString.
And anytime a message comes from the server, you can be like set_latest_message message dot data.
Whatever data came back, I'm just going to set it in this state variable.
And let me write this state variable here as well.
## [60:30]
The latest message can be rendered over here.
Initially, it will be empty.
But as the server responds back with more and more messages, when does this run?
When does the control reach here?
The control reaches here when the server sends you a message.
Very similar to when we were on post_woman.
Oh, it went away.
But when we were on post_woman or hopswatch, we were seeing a bunch of messages here.
Right?
If I connect, the server is down.
Node.
If I connect, I got a hello message from server.
Whenever I receive these messages from the server, control will reach here on the client.
## [61:00]
On hopswatch is also a client.
And what does this guy do when it receives a message?
It puts it here in the queue.
What do we do?
What does our browser application do?
Whenever we receive a message, we set it to a state variable, which gets rendered eventually over here.
That is how you create a simple application.
Harkirath, you have written the logic to receive messages.
How can I send messages?
You have access to the socket variable.
You can just be like, you know, have an input box, followed by have a button that says send.
And you can be like onclick equal to socket.send whatever message you want to send.
## [61:30]
Whatever is the input body here or your hello world.
So that is how you can send the data from the backend as well.
Sorry, the frontend as well.
This is how you can receive data from the frontend.
So if you look at the whole code one more time from the top, I initialize a socket variable.
I added some extra types over here to make sure we don't have any red squiggies.
If you are using JavaScript, you don't need to add this.
You can also always just use the any type if you don't understand this.
Then we say initialize it to null.
And while this is null, if not socket, the browser should say connecting to socket server.
The user should see a loader.
Okay, we are still connecting right.
Then we have a use effect that says anytime the component mounts, create a fresh web socket connection.
## [62:00]
And anytime it opens is when you actually set the variable.
Okay, while the socket connection has opened, now we can get rid of the loader.
Now we can show the user an input box and you know a button where they can start to send messages.
If you don't do this, then the user will try to send messages and it will throw an exception.
Here I haven't yet connected.
The connection isn't open.
So we make sure only if the connection is open, we set the socket variable.
I can remove this last name.
And then whenever we receive a message, currently we just log it and set it to a state variable,
which eventually gets rendered here.
So as the server responds, my user will see the latest message.
## [62:30]
Let's see this in action.
NPM run dev.
If I open this, it shows me the message.
Hello message from the server.
Here did not show me the loader because the socket connection got completed immediately.
If I add, you know, some artificial delay here, set time out.
Oh, you can't wait here.
You get the idea.
If I add an artificial delay here.
If this takes a really long time.
If on open takes a really long time.
Then you will see the loader over here.
Since it's on my local machine.
The WebSocket server is on my local machine.
It happens so quickly that you don't see a loader over here.
I can send messages by clicking on send.
And whatever message I'm sending, the server is responding back with a hello world.
Which is why I see hello world over here.
Where is this logic?
If I open.
What did we write?
We said, whenever there is a message, client.send back data.
## [63:00]
Oh yeah.
Send back the same data to the user.
And what did we write?
We said whenever there is a message, client.send back data.
Oh yeah.
Send back the same data to the user.
What is the user sending?
Currently the user is sending hello world.
How should you update the application?
You should, you know, add a third state variable.
Call it const message, set message.
Use state empty.
And then anytime the input changes.
OnChange equal to set message e.target.value.
## [63:30]
And then socket.send should say message.
Send whatever is in the input box.
Whatever is in the input box.
Send that to the server.
The server will respond back with the same thing.
And you will see that, you know, in the state variable.
So if I save this and refresh now.
My server died.
Let me restart.
Refresh.
I see one client has connected.
Let me connect another client.
Let me open this in another tab.
I have two clients connected.
Let me send hi there from here.
Hi there from client one.
Send.
I get back hi there from client one here.
## [64:00]
The other person also gets hi there from client one.
So the message is being broadcasted to everyone.
Have I created sort of a chatting system?
Yes, I have.
Send some message.
Comes back here.
Comes back here as well.
That is how you write client side logic.
In React.
Very similarly, you can write it in a simple HTML CSS app.
You can write it in next.js as well.
The one thing you should do is, you know, clean up in the effect.
Do a socket or close here.
Because when you're running React in, you know, strict mode.
This gets run twice.
What if this component gets unmounted?
What if the user is on your website?
## [64:30]
And they go to a different page.
The non-chat page.
The WebSocket connection should close them.
So that is why you should do this clean up as well.
But that's pretty much it.
I'll take a pause here.
Do we understand how to add it in React?
Because if we understand this, adding in next.js is a piece of cake.
We do understand this.
Beautiful.
So let me, we can actually go through next.js, but we can also answer questions.
Because next.js is very simple.
Let me take you through it really quickly.
In next.js, just create a fresh next.js project.
Update page.tsx to be a client component.
The only thing you have to make sure is.
If you are using WebSocket logic, make sure it is a client component.
## [65:00]
Why Akilat?
Because if you don't make this sure.
Your next server.
I repeat.
Your.
This is your next server.
And this is your end user client.
Your client will be like, okay.
Can you please give me my landing page?
If you don't make the specific component that is using WebSocket.
A client component.
What will happen?
Your next server will create a connection to the WebSocket server.
We don't want that.
We want the end user.
To create a connection with the WebSocket server.
So.
The only thing you have to keep in mind is.
Especially if you are using you know.
Client server components.
## [65:30]
Is make sure it is a client component.
Wherever you are.
Creating a WebSocket connection.
I did not try this without a client component.
If I had to guess.
One of two things will happen.
If you don't make it a client component.
Either next.js will complain.
It will be like.
WebSocket is not supported on the next.js server.
Or.
It will create a connection between the next.js server and the WebSocket server.
If someone has tried that.
Let me know what happens.
But yeah.
Other than that.
Everything is exactly the same.
Your page.tsx has logic that looks like this.
It will have an effect.
That creates this.
There was another callout here.
Okay.
You know.
You can actually convert this to a custom hook.
Called useSockets.
You know.
Something like this.
Function.
UseSocket.
## [66:00]
To make your logic slightly cleaner.
Yeah.
The only problem there will be.
How will you set the state variable.
Maybe you cannot do this.
Yeah.
You can basically do something like this.
And then.
Yeah.
This will be somewhere else.
You can create.
A custom hook.
Called useSocket.
Which has all of your.
You know.
UseEffectLogic.
UtilizationLogic.
Returns the socket.
And you can simply be like.
ConstSocket equal to.
UseSocket over here.
And then.
You can add an effect over here.
That does.
This.
Socket.onMessage.
Do whatever you want.
So.
But yeah.
## [66:30]
I'll pause here.
The only thing that's left after this.
Was.
Scaling WebSocket servers.
It's fairly straightforward.
Whatever you think from.
First principle.
Is the right way to do it.
This was done.
At GatherTown.
This was done.
At Backpack.
When we had.
Chat this with.
The Backpack Exchange.
This is.
You know.
How you scale WebSocket servers.
You.
The thing about WebSocket servers.
If you have a million users.
If you have a million users.
Malo.
This is one million users.
How many HTTP servers.
Do you need to support them?
Not a lot.
Why Hakirat?
Because.
Not one million of them.
Are sending requests together.
## [67:00]
Maybe.
Five thousand are sending requests together.
One million users.
Currently active on leadcode.com.
Not everyone is sending a request.
I sent a request initially.
Now I'm just chilling.
I'm just you know.
Scrolling the page.
I'm not sending anymore HTTP requests.
Whenever I change the page.
I will send some more HTTP requests.
So.
Scale.
Scaling WebSocket.
Sorry.
HTTP servers.
Is much easier.
You don't need a lot of HTTP servers.
To support one million users.
But.
If you have one million users.
In a.
Real-time application.
But there are WebSocket connections.
Then your server fleet.
Needs to.
You know.
Be.
Connected.
To one million users.
## [67:30]
A single server won't be able to handle this.
You are persistently connected to everyone.
There are benchmarks around.
You know.
How much can a socket IO server support?
How much can a node.js WebSocket server support?
I think it's around.
10 to 20k users.
You can't support more than that.
If you have a million users.
And you have a WebSocket server.
You will need a fleet of WebSocket servers.
A single WebSocket server won't be able to support it.
Especially if you are using node.js.
Well you know.
Most probably it will be on a single core.
If you are using Rust.
On you know.
On a 32 core machine.
Then you probably might be able to support more.
But yeah.
A single machine.
Running node.js.
Can only support you know.
10 to 20k users.
So if there is a million users.
You probably need you know.
Whatever.
50 to 100 servers.
So that is how you scale WebSocket servers.
## [68:00]
The problem comes.
The problem comes.
When.
These sessions are sticky.
I repeat.
When these sessions.
Okay.
These are million users.
First.
50.
First 10,000 users.
Are connected to.
WebSocket server 2.
Third.
Connected to.
WebSocket server 3.
Now let's say this guy sent a chat message.
This guy sent.
Hi there.
And one of his peers.
In the same room.
Is on another server.
There is one user.
Connected to WebSocket server 1.
Another user on the same.
Room.
Connected to a different WebSocket server.
How will you transmit the message from here.
To this WebSocket server.
## [68:30]
Back to this user.
I repeat.
If you have.
Sticky.
Or if you need sticky connections.
What are sticky connections?
There might be you know.
50 people in the same room.
Sticky connections means.
You will make sure.
Even if there are multiple people.
You know.
One present in India.
One present in US.
One present in UK.
If they are part of the same room.
If they are part of the same.
You know.
You can go to gather.town.
And create a room for your team.
Your company.
And all those people will be part of the same game.
I hope you understand what a room is.
It's like a chat room.
It's a place where messages.
Need to be transmitted to each other.
For example.
In this room.
There are 1, 2, 3, 4, 5, 6, 7 people.
So we have 7 people here.
## [69:00]
All 7 people.
Can either be part of the same.
WebSocket server.
Believe it or not.
That is how it happened.
Until I was there.
You know.
Whenever a new room was created.
All the users were connected.
To the same WebSocket servers.
It was known that they don't support.
More than 200 users.
A single WebSocket server.
Can support 200 users.
So you know.
They would create.
Sticky connections.
You will all connect to the server.
In UK.
Let's say.
This is one way to scale.
WebSocket servers.
This is called sharding.
You are sharding the users.
They are based on your room.
You will be connected to the same.
You know.
WebSocket server.
And we don't want to horizontally scale this.
## [69:30]
You know.
That is just complicating.
So if you are in the same room.
You are all connected to the same server.
This is one ugly way.
To scale WebSocket servers.
By sharding them.
By people in the same room.
Connect to the same server.
What is a better way?
It doesn't matter what room you are in.
Doesn't matter what room you are in.
If you are in UK.
You will connect to the UK server.
If you are in US.
You will connect to let's say you know.
The US server.
And if you are in India.
You will connect to the India server.
Even if.
You are in the same room.
This is a better way to scale.
What is the problem in this?
The problem is.
If I move up.
On this gather down page.
If I move from here to here.
This message needs to go.
## [70:00]
From me in India.
To my server in India.
To a server in the US.
To my peer.
Who is connected to the same room in the US.
It needs to go from one WebSocket server to another.
Which is why this is harder to scale.
But the better way.
Why is it better?
Because I can be close to my India server.
US person can be close to the US server.
UK person can be close to the UK server.
And you can scale beyond.
10,000 users.
If you have sticky connections.
If you are.
Putting everyone in the same room.
On the same server.
You are restricted by 10,000.
That number.
You cannot have more than.
10,000 people in a single room.
But if you want to have a very big application.
With a million users in the same room.
Is when you know.
## [70:30]
This architecture works better.
How would this architecture work?
There are multiple ways.
The most easiest one is.
You create a PubSub.
Whenever a.
Person from India connects.
They tell the server.
Hey.
I am part of room one.
WebSocket server.
Tells the PubSub.
PubSub stands for publisher subscriber.
We probably discussed this today.
It tells the PubSub.
Hey bhai.
I am subscribed to room one.
If someone sends you a message on room one.
Tell it to me.
So I can forward it to Harkirath in India.
And let's say Alex connects from US.
Most American name I could think of.
And he also says bro.
I am part of room one.
Now.
Anytime Alex sends a message to the second WebSocket server.
The WebSocket server.
You switch it to the PubSub.
## [71:00]
And then the PubSub is like.
Who else needs the messages from room one?
India server.
You need one.
There you go.
Alex has sent.
Hi.
Then the hi reaches here.
Then you send it back to Harkirath.
That is how you scale.
Horizontally.
The better way.
By not using sticky sessions.
Both are fine approaches.
Gather was valued at a billion dollars.
Still use it.
You know.
The sticky approach.
It worked for Gather because you know.
There was a very big restriction of 200 people per room.
Because if you have more than 200 people.
It's very hard to support audio.
And this app supports audio as well.
People can talk to each other.
So for them it made sense.
But if your application needs to grow beyond 10,000 users.
Like Discord.
Then you probably need you know.
A distributed system that's non-sticky.
## [71:30]
But with that.
I will do a poll.
And then I will answer some questions.
That was probably the class for today.
Tomorrow let's do message queues.
PubSub.
Create some you know.
Maybe try to create a system like this.
But yeah.
Alright.
Pretty good.
92% is great.
Let's look at Q&A.
I just open chat I think.
Please share code of WS in React.
It's right here.
Create a fresh app.
I can push it to GitHub if that's what you want.
But yeah.
It's right here.
Just create a fresh app.
And then you know.
Replace app.tsx with this code.
And you're good to go.
Alright.
I'm going to open chat.
Let's just answer.
Easier to attack questions there.
Alright.
Any questions guys?
## [72:00]
A lot of questions.
Feel right.
Feel right.
Feel right.
And okay.
Let's see.
Motion doc.
Motion doc.
Mine is disconnecting.
I'm trying to use HTTP only on hopscotch.
Do you see any server logs?
Is your port correct?
Are you.
Can you debug?
Yeah.
Look at the server logs.
Is your server caching?
Most probably it might be.
I missed some classes about this Web3 cohort.
When we start one show right now.
Why are you dancing so much today?
I don't know.
Am I?
How does.
How it works in group in multiple users?
What does that mean?
Can you update on the question?
Should we learn both Socket and WebSockets?
## [72:30]
Is it not worth learning Socket.io?
There's nothing to learn in Socket.io.
If you know WebSockets, you'll understand the code of Socket.io.
Vice versa.
So both are fine.
How do I create rooms?
And one-on-one connection between two clients?
Yeah.
It actually lets you create questions, sorry, rooms very easily.
This does not.
If you look at the Socket code, especially, you know, the server code over here.
There is no easy way for you to create rooms.
You have all the clients, like all the people currently connected on the wss.clients array.
But, you know, you have to tag them.
You have to maintain a global variable that is stored.
## [73:00]
This client is in this room.
This client is in this room.
If you want to look at a repository, we actually did this in a YouTube live.
So if you go to real-time chat app, you will see the index.ts has, you know, a user manager.
You create a user manager.
This is a little too optimized.
You can just create a global area or global object.
Then you store.
This user is part of this room.
This user is part of this room.
And then you broadcast the messages correctly.
If you want to look at some code.
This is the code.
It will be hard for you to understand if this is the first time you're learning it.
But this has, you know, a lot of the logic that you're looking for.
How to create rooms.
You know, one-on-one messages.
NotionDoc.
Can I create rooms?
And one-on-one answer that.
How to make project from React and Node.js?
## [73:30]
How do I find ad hoc startups?
How much is the price of the three-codes?
Price, I don't know.
How to make projects from React and Node.js?
How to find ad hoc startups?
Ad hoc startups usually come on Twitter.
And projects.
I'm assuming your question is how do you find projects?
I don't want to name one.
But when I came on, there are a lot of people on the call.
Dub.seg is a great one to look at.
The guy is also pursuing it full-time now.
I don't know if he's hiding.
But that code base is prime.
If you look at that code base, that's pretty good.
And then, you know, a lot of code that we are writing also.
You know, it's the same.
That's different from a lot of companies that use that specific stack.
Lua5 for NeoVim.
## [74:00]
I did not make...
I made zero changes from Blazivim.
Exactly the same.
I'm at 20% your coding speed.
How to grow coding speed?
See, it comes from a lot of practice.
Write a lot of code.
And it naturally comes.
I've never used, you know, TypePacer.
Other than, you know, with friends.
There's no hack around it.
You just, over time it happens.
WhatsApp clone.
I'm probably one of the best clones for WebSockets.
WebSockets versus WebRTC.
Depends on the application.
For example, if you know, for Gatheredown.
As people are moving around.
People move around very often.
You know, this person might move everywhere.
Does it matter if the event, a few events get missed?
## [74:30]
What if this person moved here?
Here, here, here, here.
And a few events got missed in the middle.
It's fine.
Because, as long as the eventual location is transmitted.
It's fine if a few events get missed.
So, for an application like this.
WebRTC might work.
Why?
Because WebRTC happens over UDP.
It can happen over TCP as well.
But UDP, you can send it over UDP.
The benefit of UDP is.
It happens faster.
The downside is.
A few events get missed.
But does it matter?
If this chat bubble that's coming on top.
Does it matter if you don't see it?
Doesn't matter.
So, you know.
It is a choice.
You use WebSockets when you need TCP.
When you need to make sure the event goes together.
It's like a chat system.
You can't miss a chat message.
But can you miss a movement message?
## [75:00]
Yes, you can.
If the person is moving around very quickly.
Send all the data via UDP or WebRTC.
When they stop for more than 2 seconds.
Then send the final message via TCP or WebSockets.
And that's, you know.
How you can decide whether to use WebRTC or WebSockets.
More questions?
I'm looking at the NotionDoc sorry.
So, NotionDoc, NotionDoc.
Answer the room's question.
Can we spoof message event.
Send to client another way.
Can we spoof message event?
No.
No.
No.
Also run the.
Yeah, you can just.
## [75:30]
Just how you create.
An HTTPS layer on top of HTTP.
On EC2 machines.
On AWS.
How do we do it?
By creating an NGINX server.
That has your certificate and runs on HTTPS.
I have not done that video.
So, what we haven't done.
But.
Just how you convert an HTTP server in Express.
To HTTPS.
You can convert an HTTP WebSockets server to HTTPS.
The steps are exactly the same.
How does a game like Counter Strike.
Or FPS work?
Great question.
There's one extra thing that happens in these games.
Everything else is the same.
If there are 100 people currently playing Counter Strike.
Firstly they have HTTP sessions from what I know.
Why do I know this?
Because you know.
A few friends used to play it in college.
And they used to say.
I have made a server.
## [76:00]
Is what they used to say.
So I think there is the concept of a sticky server.
Whenever you are playing Counter Strike.
Everyone is connected to the same WebSockets server.
Or you know real time server.
Maybe they don't use WebSockets.
They use something else.
But everyone is connected here.
The extra thing that happens is.
There is some.
Game logic on the server.
I repeat.
The server itself stores.
When you send it a message.
I am moving up.
I am moving forward.
The server maintains.
And then someone else does the same thing.
It maintains.
Aman is at.
2,4.
Raman is at.
2,4.
So on and so forth.
Why do you need to do this?
Because.
What if.
The person tells you.
I am at.
## [76:30]
200,200.
They can spoof events right.
So everything needs to be maintained on the server.
And especially when you shoot.
I repeat.
When you shoot someone.
I don't know.
When you try to.
Play with someone.
Whatever you get there.
You shoot someone.
You send the server.
The logic.
The message that says.
I shot person from position.
2,3 or wherever you are.
With this rifle.
And then the server.
Will calculate.
Does this mean.
The other person dies or not.
The server is the source of truth.
Because.
You might be on a very bad connection.
You might be on a very good connection.
What if you send.
You know.
Shoot.
But your.
## [77:00]
You know.
Opponent moved a bit.
Who decides.
Someone gets.
Everyone needs to have the same state.
When you are in counter strike.
And this guy said.
I shot from this position.
But this event.
Reached this client.
After two seconds.
Then the person would have moved.
So this person will feel like.
He did not die.
This person will feel like.
He died.
So on and so forth.
So.
The one extra thing that happens.
The server is the source of truth.
For game like counter strike.
But when you shoot someone.
The server will be like.
Based on the current positions.
This person is dead.
And it will tell everyone.
This person is dead.
It will not tell everyone.
Shoot 2, 3 rifle.
It will tell everyone.
## [77:30]
A shot was made.
Whatever.
But.
It will also decide.
The logic to.
Whether or not someone has died.
Whether or not you have picked up a bomb.
Needs to happen on a server.
So yeah.
That's what happens in real time games.
When you play real time games.
The only extra thing that happens is.
Your server maintains a lot of logic.
Your server is the source of truth.
On who won and who lost.
And who shot and who got shot.
And your clients never decide that.
Your clients are never like.
Your shot happened from here.
So I will decide.
Is the other person dead or not.
So the events are a little extra.
Than just broadcasting it to everyone.
Good question.
You should read about multiple games.
Most multiple games are made like this.
How does that.
Socket.send and client.send.
In the server code.
## [78:00]
So firstly.
It doesn't matter if you call it socket or you know.
Client.
It's written client over here.
You can call it socket.
Let me.
Make this even.
You know.
Easier to understand.
Make this even easier to understand.
If you look at the WebSocket server,
you ignore all of this logic for now.
This WS variable is one thing.
The WS variable is one thing.
As people connect to you, I repeat.
If this is your WebSocket server,
and this is a client, a browser that connected to you,
as soon as they connect, as soon as the WebSocket connection
## [78:30]
is open, control will reach here.
You will have access to a WS variable, a socket variable.
You can call it whatever you want.
And you can be like, as the user sends me messages,
as the user sends me, hi, hello, move up, move down.
This is a Counter Strike game.
Control will reach here.
I should write logic here to, you know,
write to the DB that the user has moved.
This is a Counter Strike game.
If this is a chat game, then write to the DB
that a message has been added.
That's the logic you should write.
What else should you do?
You should tell everyone,
okay, Harkirath has moved up a bit
or Harkirath has given a message.
So what do you do?
You iterate over all the clients.
There might be other people connected, right?
## [79:00]
You're not the only person who's connected
to the Counter Strike game.
Your friend might be in the same room.
Another person might be in the same room.
So what do you do?
You iterate over all the clients.
Ws.clients, or whatever the logic was.
Wss.clients.
You can also maintain a global array.
You can be like const connected clients equal to empty array.
And then you have, you can be like,
whenever a connection is made,
connected clients.push ws.
You can maintain your own global array.
You can also tag the users with, you know,
this person is part of this room,
you know, something like this.
The type of this array is ws,
## [79:30]
the WebSocket connection, and then room,
which is string.
So as people connect, you can, you know,
store the WebSocket logic as well as the room they are in.
For example, you know, Counter Strike Room 1.
I'm going to push.
I can't do that again.
Oh, sorry.
Ari.
And then when someone sends you a message,
okay, I want to send, you know,
this data to this room.
You can get all the users in that room.
Okay, by connected clients,
you filter all the people in that room or whatever.
And then for each,
and then for every client,
you send the message, client.send.
## [80:00]
Herkirath has moved or whatever.
Oh, client.ws.send.
You know, only if client.room
equal to Herkirath room, something like that.
So, yeah, the client.send or, you know,
most specifically the ws.send,
is if I send this user back some data,
whenever someone sends you some data,
you broadcast it to everyone.
That is what this logic does.
Okay, for every connected client,
where does connected client get populated from?
From a global array that I've created over here.
I've given it a type, which is why it might seem, you know,
difficult to understand, but you can give it on any type.
Well, it doesn't matter, very simple array.
## [80:30]
Whenever someone comes, add them to this specific room.
And you know, this can be based on some logic,
based on ws.current route, you can,
like, when they use a connection,
they can also send you, they want to connect to room number one,
or room number two, they can send you the cookies.
So, you can do all that authentication logic here.
And then, you know, any time there's a message,
you just broadcast it to everyone.
Does WhatsApp use WebSockets?
I think so.
I have read this somewhere, most probably the two.
The 90% they do.
How can we do something similar in Postman?
I don't know.
I don't know if Postman supports real time.
Someone told me recently they do.
## [81:00]
We can try to figure it out, like,
this is how I would figure it out.
I would just open Postman.
And then, yeah, I don't see anything here.
Let's see.
Post get.
There is a way.
I'm sure there is a way.
I don't know what is the way, but there is a way.
I mean, maybe there's not a way.
I don't know.
Maybe it happens after you sign up.
Wait.
Lightweight Client, Explore.
Yeah, just Google it.
If there's a way, you'll find it.
I'll just use Hopswatch.
Open source repo.
Allow us to look at the code structure of WSF possible.
## [81:30]
Standard WebSocket in Node.js and open source repo.
I mean, depending on the definition of open source repo.
I showed you the real-time server.
That has a pretty decent, you know,
architecture if you want, you can look at it.
A lot of this was in backpack.
It got removed eventually, but, you know,
yeah, it won't be here now.
But this also had backpack chat at some point.
A lot of this logic was there.
Is there another repository that has WebSocket logic?
Yeah, I can find one.
I showed you one already.
That's also pretty complicated.
You know, your goal is to learn.
So, you know, you can just go to,
go here and try to look at how, you know,
user manager, things like these are structured.
This is also a lot of code.
So, so yeah, you know.
There's a message handler that I pretty much shared.
Whenever there is some data that comes in,
## [82:00]
connection to a message, it goes to a message handler.
That actually checks, oh, is the type of message
join room?
Is the type of message send message?
Is the type of message upvote message?
What we were building here was, you know,
something like this, we wanted to create a chat system
where people can come and, you know, send doubts.
And then a lot of people can upvote.
And the most upvote it out is what, you know,
comes here to this other section that, you know,
the educator can look at.
That's what we were trying to build.
Okay, you can read through this code.
Let's say Among Us game chose either server in Asia,
US, UK, and they'll join the room.
And so that will mean most use sticky connection.
## [82:30]
Yes, I would assume so.
If you have less than 200 users among us as high users,
it will most probably, there's no point distributing.
That's over-engineering right there.
If a company that's worth a billion dollars is not doing it,
why would you wanna do it?
I'm not saying it's not optimal.
It is optimal.
The optimal thing is that you don't have sticky connections.
You have a distributed web socket layer.
But do you need it for five people?
No, for example, if you're creating a web RTC call,
if it is between two people,
if it's something like Omegle, person one here,
person two here, should you use peer-to-peer web RTC?
Yes.
Can you create a distributed SFU architecture?
Yes.
Should you?
## [83:00]
No, this is good enough.
It will give you a lot of benefits.
It will give you lower latency.
These guys will be directly connected to each other.
They'll share video directly with each other,
if you're creating something like GatherTown,
but you know, in a single room, there are a hundred people,
sometimes a thousand people talking to each other,
sharing video.
Then you should do distributed SFU architecture.
So, you know, it's about the choice that you make.
With that, oh, shoot, I closed all the motion box.
Let me open them again.
Oh God, Zoom is so hard to navigate.
REST versus GraphQL, it's just different ways.
## [83:30]
How does REST work?
You send a post request with somebody
and some headers to the server.
GraphQL, it gives you a different way
to send data to the backend, a specified way.
Why is it beneficial?
It is beneficial because if you're using GraphQL
and if you have a lot of relationships in your backend,
you don't have to round-trip.
Okay, what is an example of this?
Good example is, if you are creating Facebook
or even better, Swiggy, any application,
when the user first comes to the website, swiggy.com,
you usually send to the server,
"Hey, what is this user's details?"
You get them back.
Then you send a request,
"What are the restaurant's details?"
You get them back.
Then you send a detail, "His order history."
You get them back.
You do a lot of round-tripping versus,
what if you could describe to the server?
"Okay, I am a browser client.
## [84:00]
Please give me just the name of the user
and the order details, which should have, you know,
the order type and the restaurant name,
and give me, you know, the current restaurant.
Give me their name and their rating."
What if whatever client was sending a request,
can be like, if this is the GraphQL server,
it can be like, "I need data in this shape."
And then, you know, the mobile app might be like,
"Yeah, I only need data in a different shape."
## [84:30]
I am the mobile app.
I don't really need the user to see their order details.
So, let me just skip this.
What if your GraphQL server had a single endpoint
that could support both of these,
rather than, you know, you creating two different endpoints,
one slash API slash v1 slash web,
and another endpoint slash API slash v1 slash mobile.
You create a GraphQL server.
You tell the client, "Hey, whatever you want.
Give me in the payload what you want.
I will respond back with the same."
This way you can minimize a lot of the things
that the server is sending.
If you have a single endpoint,
"Hakir, I will just have a single endpoint."
It returns everything.
You can.
But then the mobile app is getting order details,
## [85:00]
which it doesn't need.
It doesn't need to show it.
So, this became a problem at Facebook.
Because Facebook, very big company.
They realized, you know,
every client is sort of needs its own shape of data,
less data, more data.
So, they created GraphQL.
It just lets the user specify,
"Can I want data in this shape?"
So, the response back,
without you having to maintain, you know,
10 different endpoints for web, mobile, so on, so forth.
Can you explain this?
What does this say?
It says, "Ws.onError."
Error.
If there is an error, "Call this function."
You can either be like, "Call this function,"
with the error, which will do whatever.
## [85:30]
Error, game, plus error.
You can either do this,
or you can be like, "Bhai, whenever an error comes,
call this function, called console.err."
So, what will happen?
Whenever an error will come,
it will call console.err.
Rather than calling this function,
it will call this function.
You can also do this.
function.error callback.
Rather than doing this, "Bhai, whenever there is an error,
please call error callback."
We are saying, "Whenever there is an error,
please call console.error."
So, what will this do?
Whenever an error will be thrown,
it will call console.error with the error.
So, it just makes sense to do this.
## [86:00]
Why do you want to create a fresh function,
which then calls the same console.log,
or, you know, console.error.
If this callback is just going to do this,
and you know, the argument here and here
are exactly the same,
then just pass console.error over here.
You don't need to create a fresh function,
which will get an argument,
and then pass the same argument to another function.
Just give the function name here.
It will call it like this.
WebSocketConnectionError.
Error, error.
Oh, there you go.
Disconnected.
Sir, you are creating a WebSocket Server Connection.
WSS, needs to be WS.
It is called Hello World, very nice.
## [86:30]
High level overview about integrating time scale
into a graph, fancy loading animations
in our Ptm application dashboard.
Have you made this?
Very cool.
Or are you just asking?
Either way, high level overview is,
time scale DT is a place where you can give time series data.
At this point, this happened.
At this point, your portfolio value is XYZ, so on and so forth.
And you can also tell it.
You can maintain a 24-hour chart,
maintain a three-hour chart,
maintain a one-hour chart, seven-day chart.
It will cache all of those values for you.
It will store them, you know, in various databases or tables.
Okay, this is a 24-hour chart for Sol,
and this is the, whatever, you know,
one-minute chart for Sol, so on and so forth.
## [87:00]
And then, when the user asks,
because eventually the user will come to your website like this.
And they might be like,
or a better example here might be CoinMarketCap.
They come to your website,
and they might be like, I want to see the one-day data.
I also want to see the seven-day data.
Okay, looks like this.
Let me look at the one-month data.
Let me look at the one-year data.
So you don't want, okay, you know,
there's a single database that has all the entries.
You want to have a one-year database,
a one-minute database, a seven-day database,
but this data is cached and scaled from that.
That is what time scale or the time series data,
databases help you with.
Please join, but come close and make sense.
All right, more questions, and then we'll,
oh shit, I know seven after that.
## [87:30]
Notion, question one, Notion, two, three.
All right.
Apart from early-stage startups in JavaScript,
it's used in the industry, large orgs,
and it depends on the definition of large orgs.
It is definitely used in front-end everywhere.
If you join Google, if you join Amazon,
if you're writing front-end code, you're using TypeScript.
Back-end code is tricky.
In enterprise companies, probably not.
I mean, we use a little bit of it in Goldman,
but it's very nuanced as to which company uses it,
which doesn't.
Java is more popular in enterprise companies,
but big companies, for example,
depends on the definition of big right,
Caldentown is big, billion dollars,
but it does use NodeGIS.
A lot of companies are not worth a lot of them,
## [88:00]
still use Rust, so it really depends on
the founding team usually.
Is jumping between technology doable?
Yeah, I don't know why people worry about this too much.
You know, it's very easy to pick up a new stack.
If you're very good in one,
then you'll be very easily able to move to one another.
Because most organizations have,
most startups do, organization is a big thing.
Most of all, how do you build your connections
if you can't go to conferences?
I never go to conferences, right, just in case.
I go through a lot of open source code,
and talk to people there.
There are, it's very hard to reach, you know,
a Bollywood celebrity.
It's very easy to reach a coding celebrity.
If you contribute to their code base,
if you contribute to Linux,
you'll probably be able to reach the maintainer of it.
## [88:30]
If you contribute to Ethereum,
you'll probably be able to talk to Vitalik.
So it's actually, that's the best part of it, of tech.
Okay, the biggest celebrities are actually very achievable.
So why do you vote, and you know,
I hate going to conferences.
Yeah, and you, please give an overview
of the graph section is built, in the graph.
Most apps like these use something called TradingView.
So TradingView provides an API for something like this.
No one's building this in-house.
It's very hard to build this in-house.
But yeah, this is a very clean, easy API.
They have a premium version, a free version.
You know, do this, so yeah.
The graph is actually, for a trading app like this,
delegated to everyone, including,
maybe not zero, but most of them use this.
How do you learn new technology
and new tools available?
## [89:00]
Yeah, yeah.
So this advice remains very concrete from my side.
You learn a new technology
by building something big in it.
If you're lucky, you'll find a company
that's building something big in it.
For example, if you want to build a learning AI,
if you're lucky, you'll join a company
that's early with very smart people who are building it.
And you'll, everyone's figuring it out, you know,
it's not like there's a playbook for anything.
You know, how do you build a AI agent
or, you know, whatever, a co-pilot thingy.
There's standard guidelines,
how you would build it from first principles.
You will learn it very well.
If you're working at a company that's doing it,
you know, it has founders that have background in it.
So that's probably the best answer I can give.
That's the best way to learn.
But you know, I get not everyone can have that opportunity.
## [89:30]
But the second best thing is looking at open source projects,
and, you know, trying to solve issues there.
What is the difference between Express and Fetch?
Express is a library you import on a server.
Fetch is a request you send from a client.
So what is the difference between a WebSocket client?
It gets initialized in the browser.
What is the difference, what is the WebSocket server?
It gets initialized on the server.
What is sticky connection?
As I said, if you have a fleet of servers,
## [90:00]
you have multiple WebSocket servers and you have a restriction
to your users in room one need to go to WebSocket server one.
Then your connection is sticky.
You need to make sure, you know,
if all of this is in front of a load balancer, IP,
a lot of times you might have a load balancer.
You don't give the end user, you know, three URLs,
WS1 dot something, WS2 dot something.
You give them a load balancer, WS dot whatever, you know,
random website.com.
Your load balancer needs to make sure,
okay, the request is coming for room one.
I need to send it here.
If someone's connected to room two,
then where are all the room two connections?
I said they're on WebSocket server three.
I need to send it here, so on and so on.
## [90:30]
That's what a sticky connection means.
In the real-life session you said you would,
message would be broadcasted to everyone.
I'm confused because message should only be
transferred to recipient, right?
No.
If you have a chat application,
if this is my chat interface and I type hi there over here,
this message should reach a WebSocket server
and it should get broadcasted to everyone
who's part of the same room, right?
If someone else has a mobile app,
they need to see your hi there message over here.
Then if someone else has it, they also need to see it.
So it needs to be broadcasted to everyone.
What makes you think it does not?
Can you answer that?
Same question someone else asked.
## [91:00]
Oh, I have to think about this now.
Okay, cool.
I'll open it one more time guys.
I have a hard stop in maybe five, 10 minutes,
but happy to answer quickly a few more questions.
What is the difference between polling and DDoS attack
in terms of handshake pattern?
Polling is when there is nothing malicious in polling.
If this is a WebSocket server,
one of your browser is sending requests again and again.
This isn't malicious.
This guy is just like, if you're in lead code,
you're just asking, is my submission done?
Is my submission done?
There is nothing distributed about it.
## [91:30]
DDoS, what is the biggest word?
First D, distributed denial of service.
Why is a D very important?
Because if the same person sends a lot of requests,
you can rate limit them.
You can be like, sorry, you've sent too many requests.
When there's a distributed attack,
when you know the requests are coming from various IPs
all around the world together,
is when it becomes a distributed denial of service attack.
Here you maliciously send requests again and again and again.
That is what DDoS is.
What is polling?
Can I get some data?
Okay, can I get some data?
Okay, cannot.
You're not distributing and targeting a server.
You're just trying to access the service.
You're being a little impatient and sending a lot of requests,
but that's fine.
## [92:00]
You can always be rate limited.
When you do a distributed attack,
it's very hard to rate limit
because messages are coming from so many IPs.
That's why DDoS is different from this one.
Oh, shoot.
I lost my chat.
Hold on.
I'll stop sharing.
Can we please skip one week last?
Yeah, I'll do a poll.
I think most people will select, let's skip it.
Yeah, before 120, we will do it.
Even though this is sort of the beginning of 100, but yeah,
I think next week will be a holiday, most probably.
We'll do a poll.
There you go.
Postman supports WebSockets now, so you can read that blog post.
Honest feedback, please consider.
Let's consider.
Staticized generation of dynamic routes.
Yes, I added this.
Someone posted this.
## [92:30]
Which leads to this.
To cache dynamic routes during build, added this.
Does not cache for MCQ or code type questions.
Problems, only Notion blogs.
That makes sense.
Oh, you added a code.
Can you just create a PR actually?
And also like, can it not do it for MCQ questions?
Can you not have a part of the website static is integrated?
The answer could be no, but I think you can.
Let me know in that way.
Feedback.
One way.
The key to learning is feedback.
Public feedback.
I'm just trying to decide to move forward.
But sometimes it creates ambiguity.
You're getting DSA polls.
Online classes.
Recording.
I know.
I don't think I'm doing this.
This is the first time I will not follow polls.
And you know, for two reasons.
Number one.
Yes.
## [93:00]
Very hard to.
Zoom recordings are a pain.
Especially if it's recording of a live class.
To understand.
I don't think anyone will go through this.
And yeah, exactly.
Exactly.
I get your point.
And it's not happening.
The second thing is it's very expensive.
It's almost seven, eight times expensive to get a cohort from someone.
Versus you know, just getting an instructor.
And I'd rather spend that money on mountains.
I think this is a web day of cohort.
If we are going to burn money, I'd rather burn it on something that helps everyone learn
the thing.
That is the goal of the cohort.
They say something extra.
very expensive it's almost seven eight times expensive to get a cohort from someone uh versus
you know just getting an instructor and i'd rather spend that money on mountains i think this is a
webdev cohort if we are going to burn money rather burn it on something that helps everyone learn
the thing that is the goal of the code they say something extra i think a small population might
## [93:30]
uh be you know might help out from home scores especially college don't look for c plus passes
i think that's right you know but yeah yeah yeah i get it right yeah rectangle is more as useful
cool all right uh what happened to the merchant app in the picture if you're completing it can
you please write the guidance yeah yeah so the merchant app needs websockets which is why we've
done today probably in an offline video i can there are a lot of offline videos that have piled up um
let me complete them first and you know one to one like zero to one people can still stay as said
until the end of the month so if you push a little bit more and tag me on discord and there's a good
## [94:00]
chance i make you know a video on the merchant app um it'll be difficult like it'll be a three four
hour video um share some resources the rest book best one um okay so that uh i'm not excited i just
like this man this is easier i think it's more productive it's more you know something new you
learn everything else is not everywhere there which is why i'm little excited it's also easier
as i said because you know it's simple it's not a lot of code but it's when we reach kubernetes
you will actually see this run five commands and you have something running on the cloud things like
this so yeah uh what else cool i think that's it we'll call it here guys i have to meet someone but
## [94:30]
this was great thank you for joining let's do some more uh box subsystem messaging
use tomorrow all right see you guys uh they've tried to go through the video again uh most probably
will answer your questions cool guys bye
