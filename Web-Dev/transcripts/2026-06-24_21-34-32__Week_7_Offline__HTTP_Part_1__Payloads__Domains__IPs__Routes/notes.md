# [Week 7 Offline] HTTP Part 1 (Payloads, Domains, IPs, Routes)

## [00:00]
All right, hi everyone, and welcome to an offline video on introduction to HTTP.
Until now, the things that you should know would be HTML, CSS, JS, slightly more complex
async JS, promises, async, await, and not really a prerequisite, but one more thing
that we've done is DOM manipulation.
These are sort of the things that we've done in the first six, seven weeks.
Today, we're starting backend a little more heavily.
Eventually, we also have to start frontend a little more heavily when we do React, but
that's somewhere we'll get before we reach React and other frontend primitives.
## [00:30]
We're supposed to complete one very important thing, express, HTTP, middleware, cores, routes,
params, query params, body, so on and so forth, a bunch of things, which all constitute the
code that you write when you're writing backends for your application.
So, full stack development actually has two parts, frontend development, something that
we have sort of learned when we did DOM manipulation, and backend development, which is what we're
diving into now. After we're done with the backend, we'll come back to frontend and understand
how frontend is done the right way using either React or Next.js. Before we get here, let's
## [01:00]
start backend development. Well, let's start by understanding the HTTP protocol. Here is a
link to the slides.
Today, we'll understand about HTTP, the protocol, and what are HTTP servers. More specifically,
we'll understand about the HTTP protocol. What does it solve? Exploring the network tab
in Chrome developer tools. So, if this is Google Chrome, I right-click over here, click on
inspect. Amongst the many tabs that I get here, one of them is the network tab. We'll understand
what exactly happens in here. The request response model, what does this term mean and how does,
you know, it's a fairly relatable term. We'll understand what this relatable term means.
## [01:30]
Diving into some more HTTP constructs, basically breaking down the HTTP protocol in various parts
of the HTTP protocol, everything that's mentioned over here. We'll understand postman or requestly.
We'll see what it is. What does it let us do? We'll try to code in-memory to-do
application. So, we will try to create a to-do application, very similar to, you know,
to-do system, which is a $50 million, $100 million revenue business. But a very basic version of it,
not the front-end, the back-end of it. Okay, how does it look like the back-end? And lastly,
we'll try to code a slightly more complex file system-based to-do application. Let's kick
things off with understanding what is the HTTP protocol, why the HTTP protocol. So, one term you
## [02:00]
might have heard from time to time would be cloud, AWS, GCP, DevOps. This honor of terms was
actually introduced around 2012-2013 when Amazon launched Amazon Vest Services. Amazon is
as you know, an e-commerce company. But they launched something called Amazon Web Services
because they realized, to create a website like amazon.com, you need access to a bunch of servers,
you need access to a bunch of data centers, you need access to these things. And because you need
access to these data centers, you need, it becomes really hard for beginners to deploy websites. Back
## [02:30]
then, it was really hard to create something like razorpay.com, like start a startup like this. Why?
Because you would actually have to talk to a data center in India, you would have to rent out a server
rack over there, you would have to negotiate a deal with them, so on and so forth. Amazon realized
this and released Amazon Web Services. Amazon said, if you want to deploy your website on the internet,
if you today want to create razorpay.com, or stripe.com, or zeppro.com, you can use us,
we make it very easy for you, we start from as low as $20 a month, it is a web interface,
you don't have to negotiate with a data center, come to aws.com, we will let you deploy servers.
## [03:00]
So, if you want to create a website today, razorpay.com, stripe.com, herkiratportfolio.com,
you need to deploy that website somewhere, that is what a DevOps engineer does. There are now many
cloud providers like these, GCP, AWS, Azure, DigitalOcean, that let you do it. What they have done is, they take a lot
of data centers, they rent out a lot of data centers, and then resell it to us with, you know, small,
small, small, small machines. The HTTP protocol, what we're learning today, is the most common protocol
that you will deal with, whenever you're creating websites. So, whenever you today create a website
and deploy it, let's say, I create herkiratportfolio.com, and I deploy it on AWS, Canada region.
## [03:30]
That means, there is a machine somewhere in AWS, that is running my front-end code, that has my front-end
code, that has my back-end code. And if any user in India goes to herkiratportfolio.com, what is really happening is,
when he goes to herkiratportfolio.com, and presses enter, a bunch of things happen. In fact,
this is a very common interview question, if you type this and press enter, what are the exact
set of things that happen? High level, what happens is, this request actually, somehow reaches this
server in Canada. This server has my back-end code, my front-end code, and that code comes back to me
here in my browser, my browser actually runs it. So, if I go to herkiratportfolio.com, the HTML of herkiratportfolio.com is
## [04:00]
not in my laptop over here. I actually, through the wires of the internet, through the fabric cables
over here, reach a server. That server then tells me back, that this is herkiratportfolio.com,
HTML, CSS and JavaScript. I receive the HTML CSS and JavaScript from here. You can confirm this by going to
google.com, right clicking, clicking on inspect, opening the network tab, and refreshing page. When you refresh,
you will notice, there are many requests that are going out. All of these are requests going to a server
somewhere, and the server responding back with many things. For example, the very first request that
## [04:30]
goes out, it goes out to this URL, which is the same URL that I sort of wrote over here and press enter.
The request went to this URL. There are a bunch of other things here, but let's just focus on this URL.
And the response that came from here is, can you guess? It is an HTML file. Now, it's a very long HTML file.
It's a very appified HTML file. It has a bunch of things, but it is a HTML file. So, when you go to
google.com, facebook.com, accelerator.com, projects.com, what is happening is your browser
is sending a request somewhere. That server is responding back to you with some response. Could
be HTML, could be CSS, could be JavaScript, could be JSON, could be text, could be XML, could be many
## [05:00]
things. If you look at all the requests that go out, notice this is a request that returns me back
an image. This is like image data. It returns me this image from my college. This one returns me an image.
This one returns me also an image, fb.png. You don't see it very well here, but I'm sure I can, you know,
preview it slightly better. There you go, Facebook logo, WhatsApp logo, so on and so forth.
All of these don't exist on my machine. They're coming from gstatic.com/something-something-something-something.
If you go to google.com, google.com needs all of these images, and hence all of these are follow-up
HTTP requests to a server somewhere. Now, this one is to gstatic.com. That server might be here in,
you know, Russia. The first request was to google.com. That server might be, you know, somewhere in
## [05:30]
Canada, so on and so forth. All of these requests are going to one of many servers all around the internet.
I see my battery is at one percent. Let me quickly put on the charger and continue.
Let me quickly put on the charger.
I'm going to go to the charger and go to the charger.
I'm going to go to the charger.
I'm going to go to the charger.
I'm going to go to the charger and go to the charger.
## [06:00]
I'm going to go to the charger and go to the charger.
I'm going to go to the charger.
I'm going to go to the charger and go to the charger.
I'm going to go to the charger.
I'm going to go to the charger.
All right, we continue to understand that HTTP protocol is what is used.
## [06:30]
When you go to a website and you get the front end of it, you interact with it.
If I type something, press enter. I'm probably talking to a machine
somewhere on the internet that's returning me data.
But the genesis of this came back in 1970s, 1980s, where people had computers,
like Macintosh was released, and people realized that computers are a thing.
You have a RAM, CPU, GPU, so on and so forth.
But they were not supposed to talk to each other.
Back in 1970s, there were some universities in the US, Stanford, Harvard,
that had this concept of a computer.
But no one really experimented with sending data between computers.
## [07:00]
How did we send data back then?
Through sparrows.
Back in the day, like 1800s, how would you send information
from here to here or whatever, here to here?
You would put a shit on a sparrow, and the sparrow knew where to fly,
and then finally reach here, and then back.
Then came walkie-talkies, then came pagers, then came mobile phones, so on and so forth.
But specifically, you know, to make two things talk to each other.
For example, one machine here in Harvard, one machine here in Stanford.
If you want two machines to talk to each other, people realize you can connect them via a wire.
That's what Ethernet cables are, right?
In the end, you're connected to a router in your house, which is through an Ethernet table,
through wires through these seas, eventually reaches another country.
## [07:30]
And that's how information travels today.
Back then, people realized that you can send data here, so you can connect through a wire.
But you need to know, both the parties need to know what is the format of the data.
What is data that goes through wires?
If there is a machine over here, let's say the Harvard machine, and there is a machine over here,
let's say the Stanford machine, and they are connected via a wire,
how do you think data is generally stored here?
Let's say I want to send a high message over from this side to this side.
We know for a fact that this data is actually stored in the forms of zeros and ones, binary.
## [08:00]
So whatever comes over here is also going to be in the form of zeros and ones.
So there was a need to create a protocol.
If machine one wants to talk to machine two,
machine one is going to encode the data that they want to send in a specific format.
So you know, it could be the actual message, preceded by a bunch of headers,
preceded by a bunch of extra information, information like what is the address of this other machine.
Because there could be more than one machine, right?
Right now there could be the Stanford machine, there could be the Princeton machine, so on and so forth.
So all of them are connected via wires. So whenever you want to talk to a specific machine,
you would have to probably specify what is the machine you want to talk to.
## [08:30]
Is it the Harvard machine? Is it the Stanford machine? Is it the Yale machine? So on and so forth.
So this packet that you're sending from one side to the other need to be very specific,
need to follow a protocol. And that's where, you know, the OSI model,
if you have heard of, came into the picture. TCP, UDP as protocols came into the picture.
HTTP, you know, whatever, what's that one called? SMTP, Telnet, a bunch of protocols came.
All of these protocols, you know, follow specific formats, used for specific purposes.
For example, SMTP is simple mail transfer protocol. When mails were introduced or emails were
introduced, this was a protocol that helped you send mails from one point to another.
## [09:00]
FTP, if you want to send files from one machine to another, there was another protocol that people
created, file transfer protocol. What is the purpose of these protocols? It is just that,
if both the machines need to do something, for example, there's a a.jpeg file here that you
want to transfer to the other side, that's what Google Drive does, right? But back in the day,
back in 1970s, the way to do that was, through a protocol that was introduced, FTP. Here,
you will create an FTP server somewhere, and you will have an FTP client that, you know,
knows how an FTP server works, knows what data it can send you, and it will ask it for a file,
a.jpeg, get back the file over here. That is the purpose of the file transfer protocol.
## [09:30]
Amongst these many protocols that were introduced was the HTTP protocol, which is the one that we're
learning about today. Why? Because 99%, if not more, of the communication on the internet right
now, if you go to a website like Facebook, LinkedIn, Instagram, Zeto, happens through the HTTP protocol.
That is what we're learning today. But are there other protocols? Yes, there are many. SMTP,
Telnet, FTP. These are application layer protocols, and then the ones that you see above are also known
as transport layer protocols, but we don't have to get into, deeper into that. This is more
for networking, if you do want to understand what happens inside these wires, how it actually goes
## [10:00]
through this. If you've done computer networks in your school, you will know this, there are routers
actually in the middle that understand where to send the requests on and so forth, but we're not
doing that today. Today, amongst the many things that I've mentioned, we're going to focus on
one protocol, hypertext transfer protocol. That's what we're learning today. One of many protocols
that was introduced to send data from one machine to another, for one machine, here in India, to
request another machine, a Google machine in the US, for a website details. If I go to google.com on my
browser here, press enter, request somehow, which is here, I get back a response from here. That is
what the HTTP protocol facilitates. Back in the day, HTTP was introduced, so machines all over the world
could talk to each other. This would be useful for things like talking via messaging, instant
## [10:30]
messaging or IM, talking via emails, accessing an algorithm that is only available in one big
machine, let's say at the Stanford machine. Let's say the folks at Stanford were able to create,
you know, large language models back then. So the folks at Stanford wouldn't want, you know,
the model code to be exposed to these guys. So HTTP would have been a great protocol for Harvard
machine to ask things like, what is 2+2, via, you know, an LLM request, and the Stanford machine
to run this algorithm on this input, and whatever is the output that came out, let's say 4, return
that output to the Harvard machine. The HTTP protocols, one of the benefits that we're reading
## [11:00]
about is accessing an algorithm that is only available on a very big machine at Stanford, let's say,
and allowing that access to a Harvard machine. Or a better example is, this is Harkirat's laptop.
And this is an open AI machine somewhere, you know, in the US. Now, do you think
open AI open sources its models? It does open source some models. But let's say, you know,
GPT-5 is not open source. When I go to chatgpt.com on my machine,
and I type in a query, for example, what is 2+2. And if I press enter over here,
## [11:30]
I ask the open AI machine through a bunch of hops, what is the response your LLM gives? The GPT-5 code
is still over here in the open AI's machine. This request goes through the transformer. Whatever
response comes out, let's say 4, is the response that comes back to me. So through this process,
I can talk to someone like GPT-5, someone like open AI. And without them sending me their full model,
they can simply send me, they can charge me your fees for it. So, you know, it seems very normal
today for me to go to chatgpt.com, type something like, what is 2+2, press enter and know what it
returns. But back in the day, people were just speculating, internet will be a thing and you know,
## [12:00]
we'll all be ordering food via our phone. But back in 1970s, no one would have predicted this.
If I right click, click on inspect and go to the network tab. As soon as I write, as soon as I
press, what is this question? What is booriness of? And why do people believe in it? As soon as I
press enter, notice the first request, not the first one, the second request that goes out,
chatgpt.com/backend-anon, which means this is probably the code for anonymous backend requests.
If a user is not signed in and they want to have a conversation, this is where the user goes.
I send payload that looks, you know, very complicated, but in the end, I simply send a message
## [12:30]
that says, what is 2+2. I sent this message with a lot of other things to this URL, chatgpt.com/backend-anon/whatever.
And the response that I got back was, you know, slightly complicated response, but in the end,
it was, you know, something like 4 or let's see what I got in the UI here. In the UI, it says 2+2
equal to 4. If you'd like, I can show you quick clicks, why it equals 4, equals 4. And,
or explain why it equals and then 4. Can you see? The question that I asked to a ChatGPT server was,
what is 2+2? If I open messages, this one, this is what I asked. What is 2+2? Again,
## [13:00]
it's a very complicated message, but that's how they've designed their backend. And I got back a
response from there. The response, you know, specifically has things like, you know, it is
4 and also it's a great trick for mental math. Do you want to explain how it works? So on and so forth.
So most websites that you go through today use this very big benefit that came with the HTTP protocol.
What benefit? Okay, today, GBT5 can write a lot of, you know, the engineers at OpenAI can write a
very complicated model and then people can just access the capabilities of the model without cloning the
model locally. Now, if it's an open source model, you can actually run it on your machine. But if it's a closed
source model, then we can just access it by paying them first. I have to first pay them $20 and they will, of course, check if I'm allowed
## [13:30]
to access this or not. That's how the HTTP protocol, you know, brings business on the internet and that's
how we sort of do it today. Here is the high level spec of HTTP. If you want to, you know, write HTTP
servers or clients from scratch, this is where it was formalized. As you can see, June 1999. It's a pretty
old RFC. And here is a, not a mini experiment, but a mini, you know, well, mini experiment to run. Try exploring the network
tab and seeing all the HTTP requests that go out when you go to google.com. I think you already tried it.
If you remember, as I said, you can go to google.com, right click, inspect, click on network and press
## [14:00]
enter. Again, you will see a lot of requests go to either google.com or some other domain name, some of
Google, some not of Google, but this is also google.com. This is also google.com. This one is gstatic.com.
This one is google.com. This one is google.com. So on and so forth. I am sending not one,
but many requests. To make a page like this, it takes sending not just one, but many requests.
You can individually inspect these requests very well also, by which I am in.
This request went to this URL. There is something request method get over here. There is something
## [14:30]
status code 200 over here. There is something remote address with, you know, what looks like a domain
name or sorry, not a domain name, an IP address and a port. We'll understand these things soon enough.
There's something called the referral policy. There's a section with 35 response headers.
There's a section with 35 request headers. That is just the first section, which tells you a bunch
of things. Some of these things we understand, you know, google.com is what I'm trying to hit.
Google.com is where I went and pressed enter. But there are a bunch of other information over here
that we need to slowly understand. Then there is preview and response, which are the same thing.
Okay, what did the server respond back with? In this case, the server responded back with a bunch
of HTML and that HTML previews to something like this, the final Google page. So we know for a fact,
## [15:00]
this specific request returns me the HTML for this google.com page. And then, you know,
there are a bunch of follow-up requests that get the images, that get the, you know,
CSS that get other JavaScript associated to that page. But the very first request we know,
these are some of the request parameters. And this is the final response.
We need to now understand all of these better. That's how we'll understand more about the HTTP
protocol. Okay, what is this? Tell you the domain name. But what is this? Where does this come from?
What is 200K? Where does this come from? What is a GET request? What is a POST request? What are
request methods? What is the referral policy? What are these response headers? What are these
## [15:30]
request headers? Is something we need to understand. If you look at this diagram,
the things that I've mentioned in red over here are the things that the server returns you. I repeat,
what are we doing? I am sending a request to a server. Whatever goes there is marked in green.
The server responds back with a bunch of things. Whatever comes back is marked in red. So everything
that's in red over here is the response payload. I got some HTML response. Status
code. The server responded back with something called the status code, but this came from the server.
I did not request this. I did not send 200 from here. For some reason, the server returned me a 200
## [16:00]
status code. We'll understand what it is. And then I, of course, sent a bunch of request headers, which
should be green and this should be red. Request headers is what I sent to the server. This should
be green. Response headers is what the server returned me. This should be red. These are flipped right now.
We need to understand all of these before we can start to create backend servers. We need to understand
the HTTP protocol in a little more depth. Before that, do we now understand the request response
model. I know I haven't introduced this term. I have not introduced this term, but it should now be
very obvious what the request response model is. The request response model is a fundamental
## [16:30]
communication button. This works for some websites. Actually, it doesn't work for some other websites.
If you go to Zoom, Zoom does not just use HTTP. Zoom uses other protocols also like WebSockets,
also uses WebRTC. So most of your requests, if you go to a website, are HTTP requests,
but sometimes for specific use cases, you do need other protocols as well. Today,
we're learning just this one. The request response model is a fundamental communication
pattern. HTTP has request response model. WebSockets and WebRTC don't have a request
## [17:00]
response model. They have something else. It describes how data is exchanged between a client
and a server or between two systems. So what that means is, if you are in India over here and you go
to google.com and press enter, or if you go to herkiratportfolio.com and press enter, the request
response model states,
whatever request you send, which is again, not just google.com, it is everything that is in green
over here. This thing, the remote address, the request headers, again, these are flipped, so the request
headers, a bunch of things, the request method, all of this bundled together is what goes to a server
in the US, in the UK, in Russia, wherever, and what you get back is the response, everything that was
## [17:30]
mentioned in red. So, whenever you create a website today, herkiratportfolio.com, you will actually
deploy it on a server somewhere. For example, a server in Russia, let's say you used AWS, you deployed your
website here. Now, anyone all around the world, if they go to herkiratportfolio.com, their full request
will go over here, and then the server will try to understand what do they want, the server will
respond back with the response. This is what is known as the request response model. The reason we are
learning about this is because a lot of times, the request response model doesn't work, and for
specific use cases, you need other things. For example, let's say today you create Zoom or a
## [18:00]
chatting application, you know, what do you call it, like a Yahoo Messenger or a Slack clone or a WhatsApp clone.
In those specific applications, this request response model fails a little. Why, we can
discuss later, but the answer is, because the server might have to send you a thousand messages,
right, if you're in a very big group chat, the server might have to initiate messages to the
client. So, that's not request response, that is server side events. You don't have to understand
this if you didn't, but basically, the request response model works for some applications,
for most applications, for 99% of the applications, HTTP, which translates to request
response model works. But for most other, some use cases, other protocols also make sense.
## [18:30]
So, what did we learn in this specific section? We learned HTTP specifically is a request response
model, which basically means, if there is a HTTP server running somewhere, I will have to request
it, only then will it return me the response. It cannot automatically send me the response,
which sometimes happens in protocols like WebSockets and WebRTC. Are there other ways for
machines to communicate? Yes, like WebSockets, WebRTC, GRPC, TRPC is not really a protocol,
but JSON, RPC. There are many ways front-ends and back-ends or clients and servers talk to each other.
This term we will hear a lot, a client and a server, and hopefully, it is obvious what they mean.
## [19:00]
The server is the developer of the website, the place where they deploy their code, the machine
in the US in Russia where the code is deployed. For example, Zepto code might be deployed over here.
Where they have deployed it is called the Zepto server. And us, you and I, when we place an order
on Zepto, we are called the Zepto clients. We are a client talking to a server to place an order on
Zepto. Client is the person who asks for the request, who does the request. Server is the person or
the machine that responds back. Today, we are learning how to create our own websites. So,
we are trying to understand what the server is. The first thing we need to understand is domain
names and IPs. Okay. So, one important detail that I skipped over is if this is, you know,
## [19:30]
the world map, let's say. This is Asia, you know, Africa, and then North America, US, whatever.
And this is Australia and a bunch of others. If I am here in India, and if I type google.com,
and if I press enter, how does my router know, this request needs to go, you know,
somehow, this request needs to, it's not, this request needs to slowly reach
this server in the US. US, this request needs to travel over here.
## [20:00]
Of course, let's make this even simpler. If I have a phone and I call someone 99123-7758,
and if I click on call, how does that request get routed to that other number over there? Because all of
our phones or SIM cards have a unique number. My number, for example, is 7603-1122, let's say. So,
whenever you call this number, the providers of, you know, Telnet or whatever,
the telephone network in India have towers everywhere, and that machine, that voice call
from, you know, here, New Delhi somehow gets routed to me, let's say, in Bombay,
and I'm able to receive the call, we're able to talk to each other. Similarly, whenever you start a
## [20:30]
server in AWS, in GCP, those servers get what's called an IP address. Those servers get what's called
an IP address, which is very close to a phone number. Now, you might say, Kirat, it's so hard
to procure of your phone number. You have to give Adhar card, you have to give, you know,
a bunch of other details. It's not that difficult to get a server with a public IP address. Every
server has an IP address. Your Mac machine also has an IP address, but you and I don't have what
are called static or public IP addresses. These are very hard to get. There is a whole process of
getting, you know, static IP addresses. They are limited in nature. All of these cloud providers,
## [21:00]
of course, have a lot of them. And when you go to a cloud provider, if you go to digitalotion.com,
for example, today, and if you log in, let me click log into my digitalotion.
If I log into my digitalotion, and if I try to create a new machine over here, if I click on
create and click on create a droplet, and I go through a bunch of steps, a machine gets created
for me, which has an IP address. For example, if you look at the machines that I have right now,
machines are also called droplets in digitalotion. I have all of these machines and notice every
machine has a corresponding IP address. So if I take the first machine's IP address, and if I, you know,
## [21:30]
open my terminal and type, ping this, it sort of talks to that machine and it knows,
yeah, this machine exists through a different ICMP protocol. But this is how I know there is a
machine that exists over here. Every machine that I have has a corresponding IP address. I create a new
droplet, a new machine will be created with a new IP address. So you might ask, it's so easy to create
IP addresses. How many IP addresses are there? Not too many. Every IP address, or at least IPv4
addresses, now there's also IPv6, which is slightly better and has more addresses. But generally,
these IP addresses follow a certain format. You can actually, you know, look at it and sort of guess.
You can see every IP address has four parts. First part is a number, second part is a number,
## [22:00]
third part is a number, fourth part is a number. And there's also something, you know, very obvious
about these numbers. There are three-digit numbers, but they don't go beyond 500 as you can see. There
is no number here that is beyond 500. It's less than 100. It's a two-digit number also. It might be
a one-digit number also. But if it's a three-digit number, it will not go beyond 400. It will not go
beyond 300 because the minimum IP that you can have is this. The maximum IP that you can have is this.
All IP addresses lie in this range. So can you do some, you know, mathematics to figure out how
many IPv4 addresses exist? There are 255 options on the first one, 255 on the second one, third one and
fourth one. So this is the total number of IPv4 addresses that can exist, which is a fairly big
## [22:30]
number. But again, there are also a lot of websites. So a common question that comes is,
don't we run out of IP addresses? The answer is yes, we do. That's why, you know,
IPv6 came into the picture. Can you and I procure IPv4 addresses? You can. You have to talk to
ATL. I think ATL sells one for like 50 lakhs or something like that. In our campus,
our college campus, we do have one static public IP because we have like a bigger plan. But generally,
you and I don't really, you know, our internet doesn't provide us a public address. It sort of
does, but let's not do a conversation that let's not go into. What we understood from this point is,
okay, the thing that we're learning about is domain names and IPs. The first thing about
these is IP addresses. And what is an IP address? Whenever you start a machine anywhere in a cloud
## [23:00]
provider, you will get an IP address and anyone can talk to your backend, to your machine by using
that IP address. So does that mean ChatGPT is also running on such a server with an IP address? Yes.
So why do I go to ChatGPT.com? Why don't I simply go to an address like this? The answer is the same as
why do you store your friend's number as a name? Because it's easier to remember. Initially,
there was no concept of domain name services. Right now, you might have heard of GoDaddy.com.
If I want to buy, you know, 100xschool.com. I will go to an IP domain provider like this. This is
## [23:30]
available for one rupee. I can actually buy it from here. The reason I would buy it is because
it's easy for me to tell people, come to Harkirathiscool.com. It's hard for me to tell
people, come to your 143.110.240.179. It's really hard for me to share IP addresses with people.
But it's very easy for me to share domain names with people. That is why
even though technically, when you start a machine, what you get is an IP address. Technically,
when I go to Google.com, the request is going to a specific IP address. But what I put is a domain
name because it was made so that you and I, for humans, it's easy to write Google.com or
## [24:00]
Harkirathiscool.com compared to, you know, some random IP address. That
is where the concept of domain names came. Ideally, IP addresses are what you talk to when you go to
chatgpt.com or when you go to Google.com. What you're really talking to is a specific IP address.
You can also get that IP address by having pinggoogle.com. When you talk to google.com,
you're actually just talking to this IP address. When you talk to chatgpt.com, you're actually just
talking to this IP address. When you talk to Harkirath.classx.co.in, you're actually just
talking to this IP address. This is the famous Vercel IP address because that's where
Harkirath.classx.co.in is hosted. So, what does that tell you? That tells you that originally,
## [24:30]
IP addresses is how a client tells a server or a client tells the routers that request
where to go, but because it's hard for us to remember IP addresses, what we do is we connect
IP addresses to domain names. So, for example, every website that you see, 100xcool.in or 100xdevs.in or,
you know, app.100xdevs.in, they all point to an IP address that I have put on my
Squarespace. So, I have got my domain not from GoDaddy but from Squarespace. And if you look at all the
domains that I have, I have, you know, all of these domain names. And if you look at 100xdevs.com,
you will notice, I have added DNS entries over here, K-R-app.100xdevs.com points to this IP
## [25:00]
address. Q, this IP address is an IP address of a machine I have in DigitalOcean. So, I use DigitalOcean
to deploy my code. If you look at, you know, one of these machines.
Oh, it'll be a load balancer, my bad. Which, I mean, don't, so the reason you don't see this IP
address in one of these machines is because I put a load balancer in front of it.
But if I show you networking and then load balancers, you will see this load balancer
key IP is what I have put over here on my Squarespace account. So, app.100xdevs.com,
## [25:30]
and even, you know, a lot of other websites of mine, for example, quiz.100xdevs.com,
or school.100xdevs.com, all point to a specific load balancer. What is a load balancer?
I typically think of it like a machine only, but basically there are two steps to deploying an
application. Step one, creating a new droplet over here and deploying your application. Step two,
going to GoDaddy or going to Squarespace and actually putting the DNS entry here, this domain name
backend2.100xdevs.com points to this IP address. School.100xdevs.com points
to this IP address, so on and so forth. So, what really happens when you go to google.com is,
subse pehle, your browser actually talks to what's called a DNS server. Your browser talks to a DNS
## [26:00]
server. There are many publicly available DNS servers. In fact, GoDaddy responsibility had to,
you know, put a bunch of these DNS servers out, which simply resolved,
okay, google.com ki toh ip address ye hai. Just like, you know, when I did a ping
google.com. From google.com, the reason I was able to get this so quickly, because there's a DNS server
very close to me, subse pehle, a request goes to this DNS server. The DNS server tells me,
this is where I have to go. Then I actually send a request to an IP address. The whole point of going
from here to here is, because it makes our lives easier, but now you can actually go to this address
also and reach google.com. You won't, because of, you know, some, I said I did, which is like very
surprising, but it might happen a lot of times even if you don't, if you go here, you don't reach the
## [26:30]
right machine. In this case, we did though. I went to this IP address, I pressed enter and notice,
if I go to google.com, if you remember, amongst the many things that were present in the request,
one thing was the remote address. It is going to this machine, this IP address. Is this the same
IP address I saw over here? It is a different one, but that also is possible because there might be
many requests, many IPs this, you know, google.com gets also. And also this is like www.google.com,
so if I do a ping www.google.com, it points here, but now it points here. If I do a hard refresh,
## [27:00]
I'm just curious why the IPs aren't the same. It is also fine, they don't have to be the same.
Because, you know, my browser might have cached it to one place, the key, you know, my Brave browser
might cache it to a different IP. Let's try Brave. Let's go to google.com on Brave, and let's see
they can be different. Google.com might resolve to a different IP address for you, different IP address
for me, because it's a very big application. It, you know, it might have multiple machines on the
internet, you know, showing it. Notice it is 172.217.24.228, the same thing I saw in my terminal,
or it's also something else. It's like a third IP address. So google.com is actually hosted on
## [27:30]
multiple machines. It's a very big application that millions of people hate. So there is, of course,
not one machine, but many machines that host it. Depending on your
browser, depending on the DNS it talks to, depending on its cache, it will show you one
of many IP addresses over here. But if you go to herkira.classes.co.ing, it is hosted on a single
IP only. Because this application doesn't have too much scale, right? So if you go here,
you will notice, this IP address is 76.76.21.21, this IP address is 76.76.21.21.
A bigger website, Zepto ho gaya, Blinkit ho gaya, Amazon ho gaya, Google ho gaya. They might resolve
to multiple IP addresses because they have scaled their backend to their frontend to many servers.
## [28:00]
My website, no one hits this website, so it's only on a single server. Hopefully, that covers what
is a domain name and an IP. To recap, every domain that you use today, google.com, facebook.com,
actually has an underlying IP that it resolves to. You can check what IP it is by running the ping
command. For example, if you run ping google.com, it will return you the IP address of, you know,
where google.com is actually hosted. When you try to visit a website, you're actually
visiting the underlying IP address. The real world analogy for this is, when you call someone, you
just, you know, search for Ramandeep and click on call. But what actually happens is, Ramandeep's
real name is, real number is actually, you know, where the call gets routed to. But this storage,
I do personally on my phone, Ramandeep ka number ye hai, you know, Ramanpreet ka number ye hai.
## [28:30]
But in the real world for websites, the owner of the website will decide where it does
projects.100xdevs.com point to. For example, in my Squarespace, I have written
that projects.100xdevs.com points to this IP address. So when I go to projects.100xdevs.com,
the underlying IP address will be this one. Hopefully, that clears the very first
concept we have learned. Also, hopefully, we understand request URL and the remote address.
Now, there's a second part of this remote address that we need to understand,
colon 443. We will understand what this second part is. But hopefully, we understand the first part.
We understand this domain name that we're trying to hit, IP address that we're trying to hit.
## [29:00]
The next slide covers ports. In networking, this is like another jargon that we need to know of.
In networking, because we're learning about, you know, the internet HTTP networks. So in networking,
ports are logical endpoints. This part is important, we'll understand, you know, how and why.
Our logical endpoints are used by protocols to identify specific processes. Now, this is like,
you know, a very complicated, a lot of jargon, highly jargony, but we'll try to break it down.
Running on a computer or a server, they help direct network traffic to the correct application or
services of an application. So basically, long story short, Google has a lot of services. Google has
## [29:30]
Google.com, Google has, you know, YouTube.com, Google has Google Drive, Google has Google Spreadsheet.
Now, Google is very big, but if it was a small company, for example, I'm a very small company,
I have herkira.classes.co.in, I have 100xdevs.com, I have three websites. Now, do you think
I should rent one $30 a month server for this, another $30 a month server for this, another $30 a month
server for this? Probably not. I can just rent one machine of $30 in AWS and start a Node.js process
for my 100xcool backend, for my herkira.classes.co.in backend, for my 100xdevs backend,
for my dummy project backend, for my poker project backend, so on and so forth.
## [30:00]
I can probably start multiple Node processes here, right? Multiple HTTP servers.
But then, if someone is talking to my server ki IP address, how will they tell me,
do they want the contents of 100xcool.in, or do they want the contents of 100xdevs.in,
or do they want the contents of, you know, herkira.classes.co.in? This is where the concept
of ports come. When you start an HTTP server, you can also associate it to a port.
Kiya, is machine ke 3000 port pe, 100xcool.in is hosted. Isi machine ke 3001 port pe,
100xdevs.com is hosted. Same machine, third process on port 3002 hosts 100x whatever,
## [30:30]
you know, 100xgames.in, so on and so forth. The point of ports is, so that on a single machine,
you can start multiple websites. On a single machine, you can run multiple websites. And
whenever someone is talking to your machine, if you remember, how did they talk to your machine?
Kiya, google.com points to this IP address and this port. Now, you might ask,
Kiya, google.com se hum 443 port pe kaise yaaayi? I never wrote google.com colon 443.
So, how did it resolve to whatever the IP address thi, colon 443? How does it know 443 port pe jaaayi?
## [31:00]
If you notice, google.com resolve to this IP address, colon 443. But how does it know it needs to be 443 and not
3 and not 21 and not 3000 and not 3001? It's because when you write, when you go to a website with HTTPS
HTTPS in the beginning, it means the port by default is 443. So, what is 443 port usually
used for? The answer is, for the HTTPS protocol. So, if you go to a website on HTTPS, colon slash something,
by default, the port it will try to hit would be 443. So, if I go to HTTPS, colon slash google.com
or if I go to HTTPS, colon google.com, colon 443, it's the same thing. Both of them resolve to the same thing.
## [31:30]
I could go to HTTPS, google.com or HTTPS, google.com 443, it's the same thing. But if I write 3000 here,
then I'm trying to access the 3000 port of that specific IP address. Is anything running on port 3000
of that IP address? It isn't. Google.com ki final machine that I'm trying to hit, where an HTTP server
is running, something is listening on port 443. Nothing is listening on port 3000. On this machine,
I'm running 1 node process on 3000, 1 node process on 3001, 1 node process on 3002, 1 on 80, 1 on 443.
But this google machine is running nothing on google.com colon 3000. That is why notice,
## [32:00]
it's still loading. It's trying to talk to the google machine. It's trying to
find a process on port 3000. There is no process on port 3000. Where is the process? It is on 443.
That is why, you know, this specific request is stuck. But if I change this to colon 443,
it will work immediately. Because there is something running on port 443. What is the
reason of running ports? So that Google could actually, you know, host google.com on colon 443,
youtube.com on colon 444. I don't know, google drive on colon 445. Of course,
that doesn't happen. Google drive is actually on drive.google.com, so on and so forth. That doesn't
happen. But that can happen. Of course, Google doesn't do it that way. Even we don't do it that way.
## [32:30]
Every application is, you know, a different, what do you call it? Every application has a different
domain name. But you can do it. Of course, you don't do it. But that is the reason ports were
introduced. Okay. So that if someone wants to hit google.com colon 3000, they reach the first
backend of Google. And if they go to google.com colon 3001, they reach YouTube backend. And 3002,
they reach Google Drive backend. That is the purpose of ports. They are not used that way. How are they
used eventually? We'll come to when we deploy our frontend and backend. When we create our own,
you know, let's say, Google Drive application. In that case, we will, you know, sort of see this in
action. Now we have not reached there. So we just need to know that ports
concept and any website that you're hitting that starts with HTTPS and doesn't have a port defined,
## [33:00]
by default is hitting which port? Port 443. And if you hit a website that starts with HTTPS,
you are hitting port 443. If you hit a website that starts with HTTP, you hit the port 80. Now,
in my case, I have redirect set up. But if I go to a random HTTP website, go to any, you know,
college website, like local T3 college website, even T1 college website, they're hosted on HTTP.
Where the port would be 80. By default, what is port 80 used for? It is used for the hypertext
transfer protocol. Basically, if someone is talking to your machine like this, http
slash slash google.com and they are not specifically mentioning a port. If they are not specifically
## [33:30]
mentioning a port, the default port is 80. I'm trying to watch this movie. I couldn't find it anywhere.
So that's why there's a torrent here. I don't promote PIC on most days. But if I go to
HTTPS google.com and don't mention something, that means port number 443.
So now we understand that there's domain names and IPs. There is a port.
So we understand basically the initial model, domain name, and this remote address. The address
that I'm talking to, what is the machine, what port of the machine is my processor.
Google.com, it's on port 443. Next, we need to understand the rest of the things
## [34:00]
in the request and the response. Methods. Now come, you know, slightly, I wouldn't call it
useless, but I would also call it, this sort of complicates the HTTP protocol a bit for beginners.
It's not necessary, but it is great to have. And it is a practice that you should follow in your HTTP
servers. Methods ke bina bhi aap sabkuch kar seapte ho. But they're, you know, a good thing to sort of,
you know, have. Methods, response, this is good. Cool. Yeah, we should cover all of this in this
specific class. Then we'll be able to create a simple HTTP server. Abh, if you remember that request
## [34:30]
that we were initially seeing, do you remember this section request method? Every HTTP request that you
send needs to have an associated method. The purpose of this method field is you telling the server,
do you want to get some data from the server? Do you want to add some data to the server? Do you want
to delete some data from the server? So on and so forth. So what are we learning about next? We're
learning about methods in HTTP. And let's just start with an example. Let's say this is you as the
client in your browser and you go to facebook.com. When you go to facebook.com, the final, you know,
## [35:00]
it will resolve to a domain name, sorry, an IP address, let's say this IP address. It'll resolve
to a port, let's say this. You will send a request over here. What are you trying to do in this
request? What do you think comes back? It's a lot of HTML, right? It is the final HTML code,
which has, you know, the head which says Facebook, the best social network, so on and so forth.
And then a body which has, you know, input fields if you want to sign in, if you want to sign up,
so on and so forth. There's a lot of HTML that you're trying to get from the Facebook server.
So this is a get request. Whenever you want to get some data from a server,
## [35:30]
whenever you're trying to request data is when you send, technically, a get request.
Well, if I go to facebook.com, I see the sign up page, I see the sign up page, which says,
you know, give me your email, give me your password, and you know, a submit button. When you click on
submit, now what you're doing? When you click on submit, then also you're sending an HTTP request to
a server. But this time, you're actually creating a new user. You're actually telling here, I want to
create a new user with username, and password 123123. When you do that, you're actually creating a new
## [36:00]
user. The second commonly used method is the post method. I'm trying to create something new. What
is get? I'm trying to fetch some data. What is post? I'm trying to create something new on a server.
Similarly, there is a delete request. If I ever go to Facebook, and you know, I'm seeing all of my posts,
and I click on one of my posts, and I try to delete it. The type of request that I should send to the
server should be a delete request. The method of that specific request should be a delete request.
Similarly, there is another request called the put request, which is usually used. Put be
hoti hai, patch be hoti hai. Both of them are usually used whenever you want to update some data.
## [36:30]
For example, if I've tweeted something, hi there, and if I want to change the tweet or change my post,
I will send a patch request, can I want to change something on a put request. Let's see this in
action. If I go to chatgpd.com, what do you think the first request is? If I click on the network
tab and refresh, the first request is to get some data from the backend, specifically the HTML.
Is it a get request? It is a get request. If I try to have a conversation, if I say hi there,
and then if I press enter, what do you think this first conversation request is? It is a post
request. Why? Because I am telling the server, please create this conversation in your database.
## [37:00]
That is why this request is a post request, because I'm telling the server to do something
new to create some more entries in a database. That's why this is a post request. Similarly,
if I try to delete, you know, one of these conversations, I know there's a way to do it,
but I don't see it here. But if there was a way to delete it, it would be a delete type of
request. The method for that one would be delete. It is just a way to tell the server,
KR, I want to delete something, or I want to create something, or I want to update something.
These are the most common methods that you will see. Get, post, delete, put, patch. There are
many more, but these are important ones. Let's do a quick experiment. Let's say I wanted to create
LinkedIn.com. Let's say I want to create LinkedIn.com. So what kind of methods will I have? I will have
## [37:30]
probably a sign up method, which the user hits whenever they want to create a new LinkedIn profile.
That will be a post request. I will probably have a, you know, create post,
what is called a route, but you know, what do you think when the user wants to create posts? Should
it be a get request? Should it be a post request? Should it be a put request? It should be a post
request because they want to create something. Delete posts. Let's say they want to delete their
LinkedIn posts. That should be a delete request. Get all posts on their feed. If a user on LinkedIn.com
refreshes, the request that is fetching me all of these, you know, posts, should,
## [38:00]
should be a get request because I'm trying to get data from a database. I'm not trying to create new
data on the database. I'm trying to create new data here. Hence, it is a post request. I'm trying
to just get data from a server. Hence, it's a get request. So what are methods? Request methods,
which, you know, you see over here are a way for you to signal to the server, to tell the server,
okay, this is what I'm high level trying to do. I'm trying to get some data or I'm trying to put some
data or I'm trying to delete some data, so on and so forth. So do we understand domains? Yes. Do we
understand request methods? Hopefully, throw up. Do we understand remote address? Yes. The only thing that's left in
green now is, again, these were flipped. So it should be request headers. Request headers,
## [38:30]
again, not really needed at this point. We come to them and we come to them. We now understand what
exactly do you send it to a, any server, you know, Zepto server, whenever you are creating, this is your
mobile phone, let's say, and you know, you create a new order to buy something, you've, you know,
whatever, done something, you create order. You know, for a fact, the request that you send to the
Zepto server has a domain name, something like api.zepto.com, has some IP address, something like
this, has a port, something like this, and has an associated method, post method, get method,
create order would ideally be a post method. There is also something called request headers that we
## [39:00]
will come to eventually, that, you know, you can send along in this request. We will come to what
request headers are soon enough. But something like this, you send. It's maybe all the things that
you can send to a server, things like routes, params, query params, and body. This is actually not
enough for me to tell Zepto. Where is the order details? What did the user order? How can you look
at the domain name and tell if he's trying to create a new order? Or if he's trying to, I don't know,
add something to their cart? When I add something to cart, that probably also is an HTTP request.
So ideally, they should probably send request to a specific route, you know, add to cart,
## [39:30]
something like this. Or they should probably send something, the request to something like slash
finalize order. It's not just the domain name. You can after the slash add a bunch of things to tell
the server. Sure, I'm trying to post something. I'm trying to create something. Sure, this is the
final public address. This is the port. Request headers, we don't care about it. But nowhere have
I told, I want to create order. Or do I want to sign up? Or do I want to sign in? Or do I want to
create order? Or do I want to add to cart? Or do I want to cancel order? So on and so forth.
## [40:00]
This is where you can use the route. Whatever comes after the domain name is known as the route.
For example, on DigitalOcean. I am on cloud.digitalocean.com/droplets. So,
droplet is the route. This is not the route. These are what are called query parameters.
Another thing that I've mentioned over here, you know, query params. The route is whatever comes
before question mark and after the first slash. That is the route. If I go to functions,
what route am I on? I am on cloud.digitalocean.com/thefunctions route. If I go to Kubernetes,
cloud.digitalocean.com/cubernities/clusters. So what is my route now? It is /cubernities/clusters.
## [40:30]
This is the front end route of mine. That's what a query param is. We'll come to what a query
param is eventually. So one more thing that we haven't yet, you know,
discussed in the request is what comes after slash, which is also known as the route. That is also
something you will see. As you saw over here, digitalocean, or even if you go to godaddy,
oi.com/englishme/domainsearch/find. Now, again, question mark here
but whatever is before question mark is what is known as the route. ChatGPT me, landing page here.
Google me, slash search route with a bunch of query parameters.
## [41:00]
"/tracks/hdpintro/intro/hdp5". That is the route of this page over here. These are what are called
routes and also something that, you know, you send along with the request. So we understand request
response model, domain name, IP ports, methods, and routes. But routes that hopefully we understand.
There are a lot of other things that come in the request. For example, body, query params,
params. We still are supposed to cover these. These are probably part of HTTP part 2 and not part 1.
But this is also something we have to cover on the request side. But now, we've done some parts of the
## [41:30]
request side. On the request side, we understand domains, we understand IPs, we understand routes,
we understand methods, and we know there is something called request headers, but we also know there is
something called query params, there is something called path params, there is something called body,
but we haven't really covered all of these. We will cover them soon enough. That's on the request side.
On the response side now, we'll try to understand what does the server return us? If you understood what
we request, which were the green things, now we'll understand the red things. What is the status code?
What was this preview section over here, this response section over here, the response payload?
## [42:00]
What are response headers? Next, we'll understand that. What is the format in which the data
returns the server? The server returns the data. Response. The response represents what the server
returns you in response to the request. For example, if you go to zepto.com and place an order,
it should return you a thank you message of sorts. Okay, thank you, your order has been placed.
Something like that. What it can return you, could be simple plain text data, something like that.
It can return you a message that says your order has been placed. But generally, what it returns is
## [42:30]
HTML or JSON data. Now for that, we need to understand what is JSON. If I
go to zepto.com, what do I get back in the very first request? If I go to zepto.com and press enter,
what will I get back?
What I get back is HTML. So we know HTTP requests can return HTML in response to a request.
It went to this IP address, to this port. What I got back was a very big HTML block. But when I finally
## [43:00]
place an order, or if you remember chatgpd.com, if you remember when I was talking to it, for example,
if I go to the network tab, write hello and click on enter, the request that went out conversation,
it returned me, you know, this is a little very complicated, this is like streaming response or,
you know, event stream, this is what I know. But if you look at the prepare request that I sent,
I sent it a request. This was the domain name. This was the route. This was the method. This was the IP address.
This was the port. What I got in response was what does this look like? Does this look like a JavaScript
## [43:30]
object? If I copy this and go to Excel draw and paste it, let user equal to something.
Okay. Let user equal to, there you go. Something is up here. Let me just, you know, paste it in the terminal.
Let user equal to something like. Let user equal to something like this. Does this look like a
## [44:00]
JavaScript object to you? A key and a value, a key and a value. Mested object. User.turnstyle will
point to this. User.turnstyle.dx will point to the string. So if I do a console.log, user.turnstyle.dx.
What it will print is this string. So can you see, that the server can also return you
what's called JSON. If you look at one of these requests, you will find JSON. It can also return
images. This is, as you can tell, again, a JavaScript object. It's a fairly, you know,
unreadable JavaScript object, but it is a JavaScript object, right? F is a key. This is the value. M is
## [44:30]
the key, which is an array. Three comma, another array, so on and so forth. It can return you an image.
It can return you some JSON. It can return you HTML. It can return you plain text. It can return you many
things. So one thing that your response contains is HTML or plain text or what's called JavaScript
object notation. The response that we got back here is technically called JSON or not this.
## [45:00]
This one right here. Whenever you see this, you know, open curly brace and then colon and then
close curly brace, what it means is that you have a JavaScript object. And this is known as JavaScript
object notation. This is not called a JavaScript object. This is called a JavaScript object notation.
Effectively, it's a bunch of key value pairs. It's effectively a bunch of key value pairs. For
example, if I send a request to, you know, zepto.com to place an order, I might give it, you know,
something I want to order whatever chips and chocolate, what it can return me is something
like this. A JSON object that says message, order placed, items, you know, something like this.
## [45:30]
Items is an array. And, you know, name lays chips, amount 20. And then, you know, name coke,
amount 30, so on and so forth. Whatever order I placed, it can probably return me back. My message
order has been placed. And these are the items that are coming and you know where they're coming from,
you know, let's say, ETA, 20 minutes. And then driver name, let's say, you have two orders
in the store. Then it'll be something like this, right? ETA, 30 minutes. And then driver name,
so on and so forth. So, what happened in this case is, the server returned you, your order has been
## [46:00]
placed and these are the items. The JavaScript object notation lets you return a bunch of things to
the front end, to the client. These are all the details of your order. This is where your order is
coming from. This is the driver's name, driver's phone number. This is the other driver's name,
other driver's phone number, so on and so forth. So, what is the response? It represents whatever the
server returns you in lieu of the request that you sent. Now you requested something from it.
I want the HTML of google.com. It returned you the HTML. Or you might be like, I want to create a new
order. It returned you the JSON of the order, so on and so forth. Common things that you will see,
HTML, JSON data. JSON stands for JavaScript object notation. It is a lightweight text-based
format used for data interchange. If two machines want to exchange data between them,
## [46:30]
this is like a common format that is used. What are other formats that are used? There is XML,
there is protobufs. And these are all good interview questions to ask. What is protobufs?
What is XML? What is JSON? What is the difference between them? And which one do you prefer in a big application?
So, the first thing we understood on the response side is, you know, the actual payload that you
get back, which could be HTML plaintext or JSON. Here in the slides, I have written it as response,
but ideally I would like to call it payload and not response. But here in response, I said response,
but ideally response is, you know, the bigger term here, just like request is the bigger term here.
Request has a bunch of components, response has a bunch of components. Payload is specifically the
## [47:00]
one that we have talked about until now, which is the big payload that you get back, which is what you
see in this response section. So if I right-click, inspect and refresh this page again, in the very
first request, what, I sorted this, let me close it and then try it again. If I refresh the very first
request, what payload do I get back? I get back HTML. In the second request, what payload do I get back?
I get some, what's called, you know, font data. In the next request, I get back JavaScript. Like,
this is like real JavaScript. This is not JSON. This is like proper JavaScript. It's a .js file.
So we look at the extension, it looks like JavaScript. The extension over here looks like HTML. The
extension over here looks like a font because these are actual font files. The extension over here looks like
## [47:30]
CSS because I literally got back CSS from the server. And then, you know, nowhere is there
a JSON. Oh yeah, if you look at this, it's a JSON. What does it return me? It returns me my details.
What is my name? What is my email which through which I've logged in? I am an admin to this website,
so admin to this is my ID to the website, so on and so forth. So that is what the response returns you.
The next thing is, very simple thing, status codes.
In the request, you can literally say post request to api.zepto.com on the route create order with,
you know, whatever. We haven't learned body yet, but you know, what else can you add here?
## [48:00]
Post request with HTTPS or whatever, specific 443 port, something like this. In the request,
you can send not just the domain, but also a route, also a method. Similarly, in the response,
it can return you the payload. It can, not can, it will also return you a status code.
Have you heard of memes like 404 not found, or you know, I don't know, 403 not available thing.
You've gone to a random website and you've seen, you know, 404 not found. You've seen memes like
these. This is not the content you're looking for. Or you know, why are you laughing? You wouldn't get it.
## [48:30]
404 here, because here's nothing. So these are, you know, common status code memes you might have seen.
But what is a status code? Whenever you talk to a server, right, it is not necessary,
what it is trying to do. You might try to create an order, but maybe that's store closed by the time
you place the order. In this case, it will return you something like, you know,
message, order not placed, and it can return you a status code that is, you know, something like
this, something in the 400 series. In the 400 series, if someone returns your status code of 403,
or 411, or 405, or 412, it means something bad has happened. If someone returns you a status code in
## [49:00]
the 200 series, 200, 203, 204, it means something good has happened. If someone returns you some status
code in the 300 series, it usually means redirection, it means it takes, it is taking you from one place to
another. Someone returns your status code in the 500 series, that means server crash
karya, something is going wrong with the Zepto servers. Zepto me kuch kami hai, too much load
has come, Zepto is not doing very well. But every HTTP request that you send, every response that you
get back has an associated status code. Now it could be a happy status code, it could be a
redirection status code that I am taking you from Zepto.com to Zepto.in. It could be a bad
## [49:30]
status code that you don't have enough cash in your wallet to pay this order, or this store has already
closed, or this store doesn't have enough pizzas, or it could be a 500 status code,
something went down with the Zepto server. Why were status codes introduced? Why can't you simply
in the body say, message orders placed and you know, failed true, something like this.
Aap message body mein kyun hini bhej jete, failed true, or you know, status bad. Why did they have
to introduce another thing called the status codes? It's because when you are talking to a server,
## [50:00]
you can simply check the status code and see, kya acha hua, what I wanted happened or not.
If I get a 200 status code, that means ho gaya. Then I can read through the message and see what's
up. If I get a 400 status code, I know it did not happen, you know. These status
codes also mean something. For example, 403 status code usually means forbidden client error response
indicates that the server understood the request, but is, but refused to process it. For example,
if I go to admin.facebook.com and try to press enter, it will return me a 403 forbidden. Kya,
you are logged in, but you are Harkirath, you are not Mark Zuckerberg. So, I will return you a 403
status code, you are not authorized to see this specific page. 404 status code is,
a 404 status code indicates that the web client was able to come to the server, but server could not
## [50:30]
provide the requested resource. For example, if I try to hit zepto.com/createorder,
let's say I have a typo. Now, zepto.com doesn't understand this. It's like,
if I send it to create order, then zepto will return me a 200 status code, or if something went bad,
a 400 status code. But if there's a typo, then zepto is like, this resource doesn't exist,
so I get back a 404. That is why the 404 meme is so common. A lot of times you might go to some
random website.com and what you get back is a 404 status code. In this case, this domain
## [51:00]
doesn't resolve, but that's why you might have seen 404 a lot, because if you go to a wrong website,
or if I go to, you know, google.com/some random domain name, what does it say? 404.
Status code is 404. If I inspect, network and refresh, the first request returned me a status code of
404, not found. I sent a get request, but not to google.com, google.com/some random URL. Of course,
that doesn't exist and I got back to 404 status code. That means Google is a good website,
Google has good developers. Google developers actually return you the right status codes.
These specifications of, you know, status codes, request URL, request methods, were created as
## [51:30]
standards. If you are making a website, you should return the right status codes if someone asks you
something. That is really not true. All websites are not written by good developers. For example,
if I go to herkir.class.co.in and a random URL, so this is also written by some good developers.
This also returns a 404 status code. Refresh, and what first response do I get back? I get back a 404.
But if I go to 100xDevs or school.in/randomURL, let's try that.
Did I get a 404? No, I got a 200 status code. What does that mean? That means whoever has written
this website has not written it right, because ideally they should return a 404 status code.
## [52:00]
What are they doing? They are returning 200 status codes. They are saying that everything is right.
But, this is not all. In this case it turned 304 because it was a cache. But if I refresh it again,
then I refresh it again. You will see. I got back a 200 status code, which is wrong. This URL is actually
incorrect. I am telling whoever is asking me that it is all right. Here you go. But I should ideally tell
them that this is an invalid URL. You are not going to see anything useful here. I am returning some HTML,
but it is like empty HTML because nothing exists over here. Which is why whoever is requesting,
feels like it is all right. But it is not all right. So it depends on the website developers. Are they
using status codes correctly or not? Some website developers don't. For example, I remember a story
## [52:30]
from back in the day where a friend of mine had a company and that company was supposed to talk to
Paytm servers. They were using Paytm as something as a provider. So when they used to send a request to
Paytm, Paytm always returned status code of 200. But in their message body, they would send another
field status code, which was actually the right status code. So that means Paytm servers were bad.
They were returning 200 status code even though actually something went wrong on the server. They
should return a 500 status code or 400 status code. No. They always returned 200 status code. And in
## [53:00]
the body they would also put along with the message, you know, something went wrong. They would also put
another field called status code. So this is bad practice. There is also a very famous meme for this.
I'll show you the meme very soon. But this actually one random day, the Paytm developers realized
that they started to remove this and actually send the right status code. But they didn't tell my
friend's company. They were checking this status code field to see if something has gone wrong or
not. One random day they realized that this is a bad practice. So they made it good practice. But my
friend's backend was still checking the status code field and hence their backend broke. There's a very
## [53:30]
famous meme for this. Status code meme. Client asks the server for something. Server returns 200 status
code. But the actual body, they have returned status code 400.
But in actuality, something went wrong. This is exactly what Paytm was doing. Eventually,
they started to return 400 status code here. They removed it from here. But they forgot to inform
everyone they're doing this. And hence, whoever was depending on this old way ended up breaking.
Hopefully, that covers what are status codes. There are again various categories. The 200 series means
everything is good. If you get a 200, if you get a 204, that means things are good. If you get a 300 series,
that means you have redirected or, you know, the browser hit the cache. Rarely will you see this, but you
## [54:00]
might have seen this here. When I was going to 100x school, you might have seen how quickly did
this load, right? Did you see how quickly it loaded? That is because 100x school.in,
let me open it here. Network tab.
Actually, you don't see your 300 status code here. I did see it a while back. Let me refresh again.
Just trying to trigger the… Oh, there you go. Now, if you see, 100x school.in ka kya
status code aya? 304. Why? 304 means kisna ye cache se utha liya. When I tried to hit.
## [54:30]
304 not modified. Matlab ya, I wanted to go to the server and get the HTML, but yeh modify
not huya HTML vaha pe. To meri paas, already html ime cache se hapko return kareeta ho. That is
what the 304 status code means. From time to time, you will see this in the browser when it caches
some of these websites. Here, yeh website to modify nuhi. In the previous request and this request.
So, I'm just going to show you the local copy that I already have. But if I do a hard refresh,
if I do a command shift R, then you will see I get back status 200 because it actually hit the
server and got the response from there. But if I do a soft refresh, I get a 304 status code.
Kya yeh toh meri paas padihi already. It hasn't been modified. To I'll just return you locally.
That is what this status code is telling me now. 304 status code. So, 300 series, redirection,
## [55:00]
things like these. In this case, you know, not modified. The resource has not been modified since
the last request. Client can use the cached version. And lastly, 400 series, something went wrong.
The server is telling you kya kya da thua. The server could not understand the request.
You are not authorized to, you know, visit the specific resource. You have not,
you have authorized, sorry, you have logged in, but you don't have access to the specific resource.
You're trying to access admin.facebook.com when you don't have access to admin.facebook.com.
404 means that it is not available. And then 500 series means that the server itself crashed,
something bad happened with the server. So, don't depend on the server. That is what the 500 series means.
That is what this status code means. So, hopefully, by now, we understand that HTTP spec,
## [55:30]
very complicated, request side, response side. Yes, unfortunately, that is true.
Hopefully, we understand on the request side, domain, IPs, routes,
methods, methods, on the response side, payload, and status codes. The next thing to cover is,
the back-end can return you payload. But we never discussed that the front-end can also send payload.
For example, if you are talking to Zepto.com to create a new order, let's say,
## [56:00]
I am trying to talk to Zepto.com to create a new order.
I will have to send a request to something like API.Zepto.com, let's say Zepto.com,
slash create order. I will have to tell it that orders, you know, item lays,
and, you know, count two, I want two lays, item, you know, whatever, Pepsi, count one,
so on and so forth. Along with the route, along with the domain name, the route, the method,
## [56:30]
let's say it's a post request. Along with all of this, I will also need a payload type thing in
the request. The server can also return back some payload, something like, you know,
message, order placed. And of course, the server will send me back a status code, something like 200.
So, the server can sure respond back with some payload, but the request should also be allowed
to send some payload, right? It makes sense for the frontend to tell the backend. Now,
## [57:00]
it could have also been like this. Create order, slash, you know, Pepsi, slash one, lays, slash two.
But of course, this looks very ugly. If you have 100 items, your URL will become so big. So,
route is not the right place to put what you want from the backend. Route is just,
this is the thing that I want to do, telling the server that I want to create an order. The actual body
is, you know, what you want the server to order in this case. Or, this was a to-do application,
then it would be to-do.com slash, let's say, create. Create to-do, something like this. And here,
I would have the actual contents of my, you know, to-do's. I want to create a new to-do,
which is the title, go to gym. Or, you know, whatever, eat food, whatever your to-do might be.
## [57:30]
So, the body is where you can provide much more rich information about what you want to do. For
example, if you want to sign up to facebook.com, your request will be something like this,
slash sign up, post request, email,
and you know, password, whatever is my password, something like this. That is what, you know,
a sign up request would look like. The payload section will let me describe. No, just tell the
backend, this is my email and this is my password. Now, you can totally, you could have totally done
it over here, slash, sakirat@gmail.com, slash 123123. But of course, it looks so ugly, right?
## [58:00]
Compared to this, we have seen examples of this also. If I go to the body section,
in HTTP communication, the body or the payload refers to the part of an HTTP message that contains the
actual data being sent to the server. For example, in a to-do application, it might be something like
this. And you can actually track this in the payload section. This is the request payload.
This was the response payload. What did the backend return me? Backend can return me JSON,
backend can return me HTML, backend can return me CSS, backend can return me plain text, XML,
whatever. I can also, you know, put whatever I want. But generally, you put JSON or, you know,
the JavaScript object notation to tell the backend what you want. In this case, you know,
## [58:30]
this is a slightly vague request. But if you remember the chat GPT request,
whenever I type, you know, whatever, uh, what is two plus two here. And if I click on send,
if you remember the request that I was sending, this is the payload that I sent to the chat GPT server.
And it's a very complicated object, but somewhere there's that, you know,
message that I wanted to send, which was what is two plus two. Now, of course,
there are a bunch of other things here, but the main part is also here,
what is two plus two in the form of JSON. This is in the request. This is the request payload.
And this is also known as the body of the request. You know, when I requested,
this is the body that I requested from the server. So now our graph changes even more.
## [59:00]
We understood on the request side, we also have body. So now we have request side.
Let's just move this here, make this bigger, make this white. Request side and then response side,
right? Request side, we have domains, we understand IPs, routes, methods and body.
Response side, we understand payload and status code. The payload of the server returned you,
the status code of the server returned you. Routes we have done, we already understand.
Headers, we will understand tomorrow's class when we do HTTP, you know,
## [59:30]
where we will understand a bunch of things. So request headers, we have skipped,
even response headers, we will understand tomorrow. Abhinak, we understand this in the response side,
this in the request side. Let's see this in action. Headers, I may skip here.
Barring the headers, do we now understand everything? Request URL, request method,
response status code, the remote address, the remote port. Preview and responses,
what the server returned me. And payload, if you do send server to the backend,
you will see a payload section here. For example, we saw one here, payload section. If you don't,
of course, you know, send any payload, then you will not see it. That's why we don't see it here.
## [60:00]
Now I'm going to do something new, which is enough theory. This is what are clients. We discussed
that there is this concept of a client and a server. That is exactly what we saw over here.
Client and a server. What we're going to learn next is what are popular clients to talk to a server?
What is the most popular one that we've been seeing since the morning? A browser. A browser,
whoever has written it, has allowed the developer of this website chatgp.com to use the HTTP protocol,
to send requests via the HTTP protocol. So is the browser a client? Yes. A browser is an HTTP client.
And notice how many HTTP requests it sent? A lot. What else? What are other HTTP
## [60:30]
clients that exist? There are many. There is a simplest one is called curl, which is a command
line interface or a CLI. So if I open my terminal, just like ping was a CLI. Similarly, curl is a CLI.
If I go to, if I write curl google.com, it returns me, you know, something because I didn't go to HTTPS
or it just, you know, prevents me or it just redirects me to www.google.com. So if I go here,
notice, I get back the full HTML. So is curl also a client? Yes, it is an HTTP client. You can send
an HTTP request using curl. How will I specify the request body? You can specify, you know,
## [61:00]
everything you want using whatever, you know, curl parameters. You can pass body data by using -d.
So I can write, you know, curl api. I don't know if you guys can see this word, curl api.zepto.com/create-order-d,
you know, whatever is my input, which could be something like orders, type, lays, and you know,
amount to something like this. So this is a curl request. Now, of course, api.zepto.com is not a
server, but that's another way for you to specify the body also. Similarly, you can specify the headers,
## [61:30]
you can specify query parameters, path parameters, the things that you're going to understand. You can
specify the routes, for example, you know, the route over here. Even this thing is considered to be
an HTTP client. Of course, curl is very hard to write. Browser is much easier. But there are also,
this also, every browser you open, it sends an HTTP request to a server. The third one, a nice one,
you can get to actually, Requestly or Postman are also what are called HTTP clients. Postman,
it lets you send post requests, get requests. Requestly is the same. If you open Requestly,
download it, you will see it lets you create a request. For example, if I go to this API section,
## [62:00]
I can actually send a request to https google.com. I can send a get request to google.com. If I click
on Send, I get back the same response I got back over here. You know, this HTML response,
which effectively comes down to something like this. I can send a request to herkira.classx.co.in,
a get request. I can get back whatever response comes over here. I can send a post request. I can
send a put request. I can send a delete request. I can send a patch request. I can send the payload.
If I want to send JSON body, I can send JSON body here. If I want to create an order on Zepto, I can do
## [62:30]
something like, you know, zepto.com/createorder. And I can send something like, you know,
whatever, orders, you know, type, place, amount, 20, something like this. So, the equivalent for
this would be the curl request. In fact, I can actually export this also. I'm sure there's a
button here somewhere that lets me export this as curl. I can send this. Of course, this doesn't
exist. There's no zepto.com/createorder. That's why you've got a 404 status code. I send this request.
I got back a 404 status code, which is expected, because there is no create order, you know,
## [63:00]
route for zepto. But more than that, what I was trying to do was export this code. Get client codes.
There we go. This is the curl request for the same thing. Curl request, using the patch method,
on this URL, with these headers, headers, we'll understand them very soon, with this data, dash
d or dash dash data. So, this curl request is the same as this GUI request. Both let you, you know,
do the same thing. If I send this curl request, you know, in this case, I got back a 302 not found.
In this case, I got back a 404. Maybe because 300 series is usually, you know, cashed. Probably
## [63:30]
that's why. Why would I get a 302 over here? Let me open the normal terminal. Curl request again,
paste. Yeah, maybe I get a 302. For some reason here, I get a 404. Ideally, I should get a 404 here
as well. Somehow, somewhere, it's getting cashed, is my guess, which is why I get a 300 series over
here. 302 found usually probably means case code locally email, right? The response I use for terminal
iterations, the page has moved. No, actually, I have no idea why I got a 302 over here. But ideally, I
should get a 404 and that's exactly what I got over here. So, what is this? HTTP client. What is this?
It's also an HTTP client. What is my browser? Also an HTTP client. These are clients that people use to
## [64:00]
talk to your HTTP servers. But what are we learning? We are learning HTTP servers. We want to create HTTP
servers. What was the initial part of today's class? It was that we want to create backends. We understood
there are something called frontends, there are something called backends and you know,
we wanted to learn, if I go back to, you know, the beginning of today's class. There you go. Full
stack development has two parts, backends and frontends. Today, we understood a few parts of
backends. Hopefully, you guys now remember routes, you remember body, you know, some of these you will
learn tomorrow, the rest of them. We came to know your frontend, you write frontend code in React,
## [64:30]
you have written frontend code in Domini, whatever. We have not really written backend code. We have seen
clients like Postman, like Curl, like the browser, but we have not yet written our own backend server.
We have been using Zepto's backend server. We have been using ChatGPT's backend server. We've been
interacting with them. This is the backend, or the anonymous backend of ChatGPT. Now, we need to
create our own backend, which is what we'll do next. To create your own backends, there's one very
popular library called Express. We will learn that tomorrow, as we dive deeper into some of these,
## [65:00]
you know, concepts that we missed also. What were these concepts that we missed? We have not yet covered.
It will be like hard to find, but let me still find it.
Okay, let's see if we can find it. Yeah, that would be very easy.
There we go. Found it. What have we learned? These things and these things. What is left?
## [65:30]
These things and this thing. This is what we learn tomorrow. And then we'll start to write our own
HTTP servers. The slides for today were over here. Slides for tomorrow will probably be
into HTTP/HTTP/HTTP/DeepDive. Yeah, it'll be here. A quick recap, followed by headers that we have
skipped until now. For HTTP/HTTP servers, yeah, what this doesn't cover is a bunch of these. It covers
headers. It doesn't cover these two, but they're very simple. I'll also, you know, cover them tomorrow,
and then we'll be good to go. Tomorrow, we'll cover query parameters, path parameters, request headers,
response headers. And then we will start to write our code for, you know, whatever is mentioned over
## [66:00]
here. And, you know, create our first HTTP server. Cool. Yeah, this will be pretty interesting.
Hopefully, you understood everything that's mentioned on the screen right now.
Request response model, why is it used, HTTP protocol. We haven't written any code,
which is why it might be a very boring video, which is why tomorrow, let's get into the code,
let's start to write some of the packet code. With that, I will end it. I will see you guys tomorrow.
Bye-bye.
