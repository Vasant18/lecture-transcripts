# Week 8 - Web Development | HTTP Part 2 - Headers, Params and Express — Writing your first HTTP server | 06/03/2026

## [00:00]
All right. We begin in a bit. How are we doing? Are you guys giving the super devs contest?
I'm excited about the super devs contest. I, of course, cannot share anything, but you
know, if you've been doing so long, you should be fine. There aren't enough applications
this time. We have 200 people who select. So probabilistically, you know, a lot of people
who apply also don't show up for the test because they're busy, whatever. So yes, it was ready
## [00:30]
last night, but then Mikey slept. So I would blame Mikey a little bit on that. I hope you've
done, three videos were uploaded. So hopefully you've done it from there. My offline video
was uploaded this morning only, but hopefully you've covered it because that is a prerequisite
for today's video before understanding what we're covering today, which is, you know,
team diving to HTTP. There is a prerequisite of, you know, the last offline video or the
cohort three videos that were put. So hopefully you've seen that before you come to today's
video. Dual video assignments. Sure. Okay. Let me think about this. What's the best way
to do it? I probably do want to do an offline video only and not a live video.
But yeah, let me, Mikey, can you as persistently remind me of this as you did for last week's
## [01:00]
offline video? For your video, I'll just pick three, four random hard problems and I'll just
try to solve them and show you how I solve them. Hopefully, you know, that's better than
me hand-holding you through easier assignments. Projects are starting. Hmm. I think after we
finish backend, that is like this weekend, not finish backend, but you know, no, actually
it'll be a while, honestly, like two more weeks before we understand databases. Probably
two more weeks of that, basically three weeks from now is when you can expect the
very first project to start. Yeah, we'll try to very basic HTTP server today, unless everyone
knows that, but let's, you know, basically we'll take it to very basic express. So if you've
done that before, yeah, we'll do a small express project today. Nothing crazy, but yeah, I'll
## [01:30]
cover three, four things in the first half an hour and then we'll do a project. Like a
to-do application project, it's like a simplest project. TypeScript after backend at React is
a good question. Probably after backend. After backend, we'll, you know, do TypeScript. After
backend, we'll do a project, DOM manipulation and backend. Probably, you know, MongoDB to begin with. And
then we can do TextScript, then we can do Postgres Prisma, then we can do frontend. All right. Any
other questions? What can people have a contest for Super30 scholarships if you're looking for
it? It'll happen around 15th of March. We'll not probably cover TRPC, but I can, you know,
there's an offline video from one of the existing cohorts, or I can do another offline video,
## [02:00]
but TRPC isn't obviously part of the curriculum, but TRPC and Elysius or, you know, general type,
end-to-end type safety frameworks are a good thing for me to, you know, probably share in
one class, but you can also go to my YouTube video where I made open router, where I did something
similar. I use Elysius, yes, not TRPC, but both of them, you know, provide you end-to-end type
safety, which is probably what you're looking for. I like Elysius, yes, actually, a little bit more
than TRPC, but, you know, pick your poison. All right. We begin today's class. As I said,
last class is the prerequisite for this class. Today's class will be very basic HTTP. How many
of you can already, oh boy, we also have middlewares today, but before we reach middlewares,
## [02:30]
how many of you can already understand, you know, the code that's written on the screen a little
bit and what you're supposed to do over here? How many of us can already understand the
code that's written on the screen a little bit, express it along with it? Wow, that's like a fair
majority, so I'll just, you know, sprint through this really quickly, the slides, and then we start
writing a basic application. We can make it more advanced, but good to know most people already
know this. We'll kick things off with a very quick recap. We understood that there is this concept
of HTTP servers. HTTP servers were introduced, so people all around the world could talk to each
other, so you should remember the slides from last week, which was, you know, HTTP, simple
oriented HTTP. We saw in this offline video, okay, whenever you go to google.com, if I'm here in
India, what is happening is a request, an HTTP request is originating from here and through a bunch
## [03:00]
of wires, reaching a server in the US. The server in the US is then responding back to whatever I want.
For example, in case of google.com, I want HTML that looks like this. If I go to google.com
and, you know, press enter over here, the very first request that you see over here is an HTTP
request, and an HTTP request to google.com resolves to this IP address over here, to this port over
here. It is a GET request. The server and all which is what gets rendered inside my browser, so
even getting the front-end HTML is an HTTP request, and other than that, there are, you know,
## [03:30]
backing requests that happen as well that we today learn about, okay, what are these backing
requests? High-level, that's what HTTP is, there were a little more, you know, nuances. In fact,
if you remember, or if you've gone through the offline video, I have covered these things in
the offline video. I have covered these things in the offline video. What is left on the request
side is this, what is left on the response side is response headers. But one quick thing we need to
understand is, what are request headers, what are response headers? What are query parameters and
path parameters? We can probably learn that on the go. But other than these four things,
hopefully, everything else you understand, and you can digest everything else by now.
On my Mac machine, I can start multiple HTTP servers. I might start an HTTP server in Node.js,
## [04:00]
but HTTP is a more generic protocol. You can start an HTTP server in Golang also. You can start one in
Rust also, you can start one in Java also. You might have heard of Springboot or Java Springboot
stack. What is Springboot? It is a framework that lets you create HTTP servers in Java. What is
Express? Express is a framework that lets you create one in Node.js. What is Axum? A framework that lets
you create HTTP servers in Rust. What is Gorilla? A framework that lets you create HTTP servers in
Golang. All languages, or, you know, most backends, if you look at a random company, it's Razorpay.
Razorpay has their backend in Golang, but they are also creating HTTP servers only.
Backends in Golang or Python, but they are also creating HTTP servers only. Another random company, you know,
that you can think of. Irrespective of the stack, most probably they have a backend server running
## [04:30]
somewhere in Node.js, Golang, whatever. That's what we're trying to learn today. All of this,
hopefully, you remember. This, we will try to understand today. Plus, a few things that we
skipped, but these skipped things we can, you know, cover on the go. All right. The package is headers,
which is something I did not cover until now. You might feel at this point, you might feel very
overwhelmed at this point if you're a beginner. Because, unfortunately, an HTTP request
constitutes a lot of things. If I refresh this page again, request that goes out, you will notice there
is a domain name. I went to google.com. That's what's over here. It is a get request. For this,
## [05:00]
you have to go to the last class and understand what are request methods. This is the remote
address that I'm talking to. Every domain name resolves to an IP address. This is that IP address.
And by default, HTTPS resolves to 443 port. That is what we see over here. This is the response
that the server gave me. This is the status code that the server gave me. One more section that you
might see over here is response headers and request headers. These are some extra metadata
that you send from the client to the server. And the server can also respond back with some such
metadata. And this metadata is usually request independent. When I say request independent,
I mean, if you go to google.com, or if I search something, or if I sign into Google,
## [05:30]
or if I open Google Drive, in all of these Google services, most probably the request headers are going
to be the same. And response headers also, most of them are going to be the same. Let's look at some
request headers. Authority, google.com. Method, get. Accept what kind of, you know,
things I can accept from the server. Cookie, which is like an authentication related thing that we'll
learn about eventually. All of these key value pairs that you see, are the key value pairs that my
browser sent. Now you might ask, where in the browser? I simply went to google.com. How did just
pressing enter over here send these request headers? The authority is google.com. The method is get.
## [06:00]
The path is, what I accept is things like these. And the answer is, most of these are a slightly more
complicated way of, you know, getting things like cookies sent on the browser that we'll come to eventually.
But the request headers are usually some extra metadata about the request. For example,
you know, what is the content type that the server returned? What is the server return in this case?
It returned HTML. So the response header is telling me that I am sending you HTML back.
Which again is, you know, a very biggest thing for us to know. I don't really need to know that. But it
is there. So what do headers let you do? They let you send and receive. You can send headers while
sending the request. You can receive headers while the server responds back. What else can you send in the
## [06:30]
request? You might remember you can send body. You can specify the request method. Two more things that we're supposed to learn are
query parameters and path parameters. All of these things are part of the request that you originated to an HTTP server.
All of these things are part of the response that the server sends back to you.
HTTP headers are key value pairs. As you can tell, or see over here, there are a bunch of key value pairs.
Accept ch, yeah. This is basically an array. Accept ch has many values.
Downline RTT, so on and so forth. Cache control is a key. Private is the value.
Content encoding is a key. BCP is a value. Content type is a key. This is the value. Date is the key. This is the value. So on and so forth.
## [07:00]
A bunch of these key value pairs sent between a client and a server and HTTP request or response.
They convey metadata information about the request, such as the content type. Authentication
information. Who am I? If I go to google.com and you know, whatever cookie I have over here in the
request will be different from your cookie. My cookie represents Harkirath. In fact, if I copy this
cookie and send it to you, you will be able to log in as me. Not on Google, but on most websites.
That's how people share our course also, right? If you go to app.handex.com and you right click,
inspect and copy your cookie, paste it to your friend, both of you will be logged in as us. Versus if you go and log in here,
## [07:30]
then both of you will not be logged in. When a new person logs in, the old person gets logged out.
But if you start to share this cookie, you can actually share the course, you know,
multiple people can watch videos and there's no way for us to know if you have Harkirath or you know,
it's someone else. So cookies are something related to authentication, which basically means
it lets you tell the server that you have Harkirath whom it passes course to access, let me see it.
Or, you know, on LinkedIn, it lets the LinkedIn servers know this is Harkirath, return him the posts
that are relevant to Harkirath. So there are some common headers that are written over here.
We'll see them later when we reach authorization, when we understand how sign-in and sign-up
happens in websites. We're not worried about that just yet. But that's what headers let you specify to,
during your request also and response with the server also data. Something you can fairly ignore
## [08:00]
for a while until we reach the authorization section. So we understand there are these things
in a request and amongst these things, now we've also covered request headers. We understand there
are these things in a response, amongst these we've also covered the response headers. Query parameters
and path parameters are left. We'll come to these very soon. They should be very obvious to digest
as soon as they come. But that's another thing that you can send to a server. When do you send a
query parameter? When do you send a path parameter? When do you send a header? And when do you send,
you know, a body? It's a question, a very common question that we need the answer to. When do I
know? Do I want to send data in the body? Or do I want to send data as a request header? Or do I
## [08:30]
want to send data as query parameters? Is a good question to ask that we'll try to answer soon enough.
Now comes, again, this is something we, oh, that's like a lot of code to throw at you. So I will
ignore this slide for now. But maybe let's not, let's not ignore it. Let's, let's ignore it. We'll come
back to the slide. Let's start coding. Let's create our first HTTP server. Let's create our first
backend. And then we'll interact with this backend using Postman, using curl. And then eventually we'll
understand what is this fetch API and what does it let us do? Be clear, we're going to skip slide
number four. We're going to jump to slide number, skip slide number three, jump to slide number four.
Create an HTTP server, just like google.com is effectively an HTTP server that is serving HTML to
## [09:00]
me. ChatGPT.com is effectively, or chat.com is effectively an HTTP server that is serving what?
It is serving again HTML to me. If I press enter here, if you notice the very first request,
which is chatGPT.com, what does it respond back with? It responds back with HTML. This is an HTTP server,
but the purpose of this HTTP server is to return me HTML. So somewhere on the world map,
if this is the world, and this is, you know, Asia, and this is Australia, and this is Africa,
and this is the US. Somewhere in this world, there is an HTTP server that is, you know,
## [09:30]
serving chat.com. And this is me in India, trying to access chat.com. When I go to chat.com,
what happens? A get request goes over here, and it returns me a bunch of HTML. It returns me a bunch of
HTML. But that's not the only thing that a backend can return. Hopefully remember this,
hopefully remember that there are various payloads that a backend can return me including HTML,
but also plaintext or JSON. If I go to chat.com, and try to send a message like what is 2+2,
## [10:00]
and then click on send, the request that goes, the data that I send with this request is, you know,
the actual message, which is, it's a very big JSON blog, but somewhere there is the actual message that
says, what is 2+2, the response that I get back is actually very complicated. It's not even JSON,
it's something called event streams that we can understand later. In fact, you know, if you,
there's actually a fourth category here that we should talk about event streams, they weren't very
popular until you know, LLMs came into the picture. But now all LLMs use event streams, something we can
cover eventually. But if it was not streaming me back data, if it was not, you know, returning data,
## [10:30]
all of it, then it would have been simple, a JSON message that it returned. So if I send a request,
the follow-up request to chatgpt.com/backend-anon/f/conversation, when I'm sending a request here,
that request is also going to some chatgpt server, could be the same one, could be a different one,
and this second request, the response that I get back is event streams, but to keep things simple,
let's assume the response is JSON object, that looks like this, message, 2+2=4. Let's assume,
is a JavaScript object like this, or JavaScript object notation, it is not streamed. Let's assume that,
## [11:00]
even though that is technically not what happens, what really happens is that this is an event stream
that returns. So there is a server that can serve HTML, that can serve, you know, things like these.
Let's say, chatgpt is a very complicated statement, right? But let's say, we today build something
like chatgpt, we also have a server over here, but unfortunately, you know, transformers chatgpt
is really hard to write. So what we are going to do is, we are also going to create an HTTP server,
and the goal of this HTTP server is to expose four functionalities, add, subtract, divide,
## [11:30]
and multiply. The goal of our HTTP server is this, what is the goal of chatgpt, HTTP server? It is to,
you know, simply do a conversation, let the user do a conversation, that's the high level goal.
There is of course, you know, a get endpoint at slash that returns you HTML, and then a post endpoint
at conversations that returns you, you know, some JSON object or event streams. We don't want to do
something so complicated, we do want to create our own HTTP server, but it's a simple calculator,
HTTP server, it is not a chatgpt HTTP server. In the end, chatgpt is offering a service in the world,
that is very valuable. LMs are very valuable, and you know, very hard for us to replicate, but
calculators have all of us. So no one would come to our website, but let's say, we want to create the
## [12:00]
front-end and the back-end of a calculator website, how would that look like? How do you create our
first HTTP server, where we expose four functions, similar to how chatgpt has a server, where they
expose two functions, one that returns some HTML, the other that returns, you know, the conversation
endpoint that actually lets you interact with the LLM, and you know, get a response from it.
So now come, you know, a bunch of steps after this. What is the question? You need to create an
HTTP server, which has four routes, multiply, add, divide, subtract, and iske aage kuch acheeb sa hai,
slash multiply, question mark a equal to one, and b equal to two. This is basically you telling the
## [12:30]
server, that you are a or b in those two, and the server needs to turn you back three. But what is
this thing that comes after question mark? This we saw in the offline video also, when we were where,
we were on some website where we saw it, but I'm sure if I open a random website, we'll see it as well.
If I open, I think LinkedIn. Let's see. Not really, what was the website I was showing yesterday where
there were query parameters? I forgot. But this is a common pattern. Let me just try to see if I can
somehow show it to you. Okay, there you go. ab.chatgpt.com, it's probably the AB testing service,
## [13:00]
slash version one slash register, question mark, k equal to some very long thing, and st equal to a
very long thing, and t equal to a very long thing, and sid equal to a very long thing. This is another
way, a client can send data to a server. And this way is known as query parameters, query parameters,
the things that a request can send. So we did not, we did not yet learn about query parameters. But
hopefully now, we understand that when you are interacting with the backend, let's say, api.chatgpt.com,
## [13:30]
or today, api.calculator.com, slash some question mark, a equal to one, and b equal to two, and c
equal to three, whatever, how many, as many query parameters as you want to send, whatever comes
after question mark are a bunch of what are called query parameters, another way for you to send data to
a backend. That is exactly how we expect our end users to interact with our backend. And hence, you know,
we need to understand backend meaning. For this, again, we are now trying to create a
calculator HTTP server, that's sort of the assignment. Create a calculator HTTP server,
## [14:00]
where we're supposed to, you know, expose these four functionalities via query parameters, or at
least the request that is coming. The request is giving us a and b through the query parameters.
Hakhirath, why is it a and b and not, you know, c and d? That's what the developer decided. If you go to
chatgpt.com, it's the developers who can decide, here we have RGSTR. He could have written register,
but you know, it's the developer who decided, I want my backend route to be RGSTR. And hence,
it is RGSTR. It is the developer who decided that the first query parameter needs to be K.
And that's what he wrote in the backend. The same we're going to do today. We're supposed to expose
these four functionalities. For this, we will now for the very first time, initialize a node.js
project locally, the right way. Abhi tak, we have done node.js slightly wrong, the wrong way. I'll show
## [14:30]
what I mean by that. Abhi tak, what we have done is, we have gone to a projects folder. We have
created a new folder here called, you know, calculator HTTP server. And we have just opened it in
cursor. Hopefully all of you have node.js set up locally. Hopefully all of you can, you know,
start a node.js project locally. But one small detail that we have missed is, abhi tak, we have
simply created an index.js file here, and started to code. We did a bunch of examples like this,
## [15:00]
const fsql requirefs, fs.read file, whatever, whatever, which is fine. But this is generally not
how backends are written in node.js. The first thing you do is, you create an empty, not exactly empty,
but you create a configuration file for your project, which is in case of TypeScript, also known
as a package.json file. In case of Rust is also known as a cargo.tomble file. In case of Go is known
as go.mod file. In case of Java is known as a Mevin file, I think. In case of node.js, you have to,
well, it's a good practice to create a top level package.json file that you can initialize to some
defaults by running npm init dash file. What does this package.json mean? What is this name field?
## [15:30]
What is the scripts field? What is this author field? Something we'll come to. Abhi tak,
we can, you know, close it. But something you should do when you initialize a JavaScript project is,
first run this to create an empty package.json, then create an index.js, then start to write your code.
What code are we supposed to write today? We're supposed to create an HTTP server that supports
four routes, slash sum, slash sub, slash divide, slash multiply, something like this.
Now, this is where we can use many frameworks to be able to do this. We can use Express,
## [16:00]
which is the most common framework. We can use Hono, that is also fairly common now. We can use Elysia.js,
which is something we were discussing a while back. I was telling you there's another framework called Elysia.js.
We can use, someone mentioned TRPC, but there's a nuance to using TRPC here, so on and so forth.
There are many HTTP frameworks in JavaScript. Express is the simplest one, but not necessarily
the best one. It's like the simplest one for now, which is why we're learning this. Eventually,
it's very easy to move from here to here or here to here, because the syntax is very similar for
all of them. But for now, we're using Express. Express is an external dependency.
## [16:30]
So, what is an internal dependency?
What is a dependency? Anything that you require on the top before you can actually use it. For example,
FS file system is a dependency. Now, why is it an internal dependency? It comes shipped with
Node.js. You only have to import it and then you can start to use, you know, whatever functions it
exports. Express is very similar. Only thing is, it is not an internal Node.js dependency. It is some
framework that came a few years after Node.js came into the picture to make it easy to create HTTP servers.
It's an external dependency. What that means is, someone who's not part of the Node.js ecosystem has
## [17:00]
made this. FS was created by someone who's part of the Node.js ecosystem. It's actually part of the
Node.js bundle. Express isn't. Express is a dependency that you have to fetch from the internet. Someone on
the internet actually wrote the code of this very cool Express library and posted it somewhere. The
same is true for Hono. The same is true for ELISA.js, TRPC. A bunch of other dependencies we're going to
use today. They are not part of the Node.js bundle. They're hosted somewhere else. More technically,
they're hosted here. NPM.js.com/packages/express. NPM stands for Node Package Manager. Node Package
## [17:30]
Manager. Express is a package of Node.js. It is code that someone wrote to make our lives easier
and to get that package to my local machine. What does it mean to get that package? It basically means
to get this code to my local machine so that I can use it. I have to run the command in my terminal.
NPM install that specific dependency. The dependency that we're using today is Express.
But we could have used a different HTTP server like Hono like ELISA. But the one that we're using today
is Express. This is the command that you run, which does what? It actually creates a folder called
## [18:00]
NodeModules over here. And in this NodeModules folder, it adds or copies the code of Express over
here. So whatever was the code of Express that we were seeing on this website,
lib license, readme.nd, index.js, package.json comes over here. What did NPM install Express do?
Express code base, here, NPM registry. What is the registry? It's like GitHub. GitHub is sort
of a source code registry. People put their source code there. NPM.js is a Node package registry,
where people put their Node packages. We got that package from here to our local machine. And now,
in this local machine, I have the code of Express in this folder. I can import Express now,
## [18:30]
because I have it locally. I did not have Express locally, now I do. A very common
question you might ask Akirat, I only got Express. Why did NPM install
NPM install Express? I did not do NPM install accepts. So why did accepts come over here?
Why did body parser come over here? Why did bytes come over here? And the answer is a very famous meme
of NodeModules that some of you might have seen, which is this one. Heaviest object in the universe
is sun, neutron stars, black hole, and then NodeModules. What this meme states is that I just installed
## [19:00]
Express. But unfortunately, Express actually depends on five different things. So I had to install those
also. Those five things depend on 50 more things. I had to install those also. This one command not
just gets you Express codebase, but it gets you all of its 28 dependencies codebase. So it installed
accepts also. Which, by open accepts, might have more dependencies. So it installed this also. Which
might have more dependencies, most probably won't. It has one dependency.
Because unfortunately, Express depends on the first one, the first one depends on the second one. And
hence, I see a very bloated NodeModules folder here. Is that necessary? Unfortunately, it is
necessary. Whoever wrote Express, depended on other libraries. And hence, if you want to use Express,
## [19:30]
you also want to use those other libraries. External dependencies, NodeModules, NPM
registry, getting a package locally. Is this package like FS? Like FS is like this. No.
What was the job? To read files, to write files, to do file system operations. What was the job?
It lets us create an HTTP server. Do we understand everything that's been covered until now?
What are we doing? We're dealing with our first external dependency today, which is Express.
And the goal of Express, beautiful, I can speed up, I think 95% is good. Now comes,
you know, some very basic boilerplate code that you will see in Express always, which is,
## [20:00]
in Express is that you create a new app. It basically means I want to create the first HTTP server,
or one HTTP server, where I want to have a get endpoint for /sum, where I want to have a get endpoint for
/sub, where I want to have a get endpoint for /mul, and one for dividing. This is the most basic
boilerplate code. If you want to support these four endpoints, you will write code that looks like
this. You will initialize a new Express app. You will tell the Express app, run on port 3000.
Port, remember? We discussed it in the last class. Ports are on a single machine. You can have multiple
## [20:30]
HTTP servers, each running on a separate port. Port is a logical sort of a port and not a physical
port on your machine. To reach a specific process on your machine, rather than reaching a machine.
IP address leads you to the machine. Port leads you to the actual process on the machine.
What happens if someone sends a request to my IP? What is my machine's IP? It is
this 127.0.0.1. Even your machine's local IPs, 127.0.1. You will see memes that a friend comes and
tells you, I have made a first website. You ask your friend, what is your website? Where is it
deployed? And he says, localhost. And then you laugh at him because, you know, this localhost address is
your machine's address. This is like a domain name, just like, you know, google.com. It doesn't have
## [21:00]
a dot something at the end, but it's still a valid domain name. And this is the IP address of your own
machine. As long as you are accessing this IP address on your own machine. If you write it on
your machine, the request is going back to your machine. It's called a loopback address because
the request is originating from your machine and then coming back to your machine. It is originating.
This is your Mac machine. Inside your Mac machine, you've opened a browser. Inside the browser,
you wrote localhost:3000. The request initiated from here and came back to your machine. It initiated from
here and it came back to your machine on whatever is running on port 3000. What is running on port 3000?
## [21:30]
It is my node.js code. The one that we're writing right now, const express equal to acquire express,
whatever app equal to express and then app dot listen 3000. What is happening is on my machine,
when I go to 127.0.0.1:3000, I'm actually looping back to my node.js process. My browser is talking to
my node.js process. On your machine, it will talk to your node.js process. That is why if you send
this link to a friend, it's an invalid link. Seems like I'm already running something on port 3000.
## [22:00]
So let me change the port to 3002. At least for me, I am hosting my application on port 3002,
not on 3000, not on 440. This is some valid code. This is the most basic code that you will write
whenever you're creating an HTTP server. If I run this code, node index.js, what do you expect to happen?
Am I reading from a file? No. Am I writing to a file? No. Am I running the for loop? No. What am I doing?
I am running an HTTP server. An HTTP server is long lived. So this process will not exit until I
explicitly exited by pressing command C. This will run because HTTP server has started. Now anyone who
## [22:30]
comes to localhost:3002 will sort of reach this node.js process. As you can see, as soon as I hit
this, what does it say? It says, cannot get slash. Because there is no get endpoint listening to the
slash route. If I go to a random endpoint, it will say, cannot get this. Because there is no handler
for this specific route. We are supposed to create handlers for sum, divide, multiply, so on and so
forth. Let's create the first one, app.get. Now, why is it get? Because the question says that. The
question says, you have to get four endpoints, one for add, divide, multiply, subtract, and all of
## [23:00]
these are get requests. There you go. I mean, it isn't explicitly written, but assume it's a get request.
App.get/sum, jab b/sumpeko request i, call this function. Now, this might be very hard to read.
But do we remember this, fs.read file, a.ext, udf8, and then a function,
r, data. Do we remember this code? What does this code say?
Then the control should reach this function. Isn't this the same? Any incoming request to slash sum,
## [23:30]
should get redirected to this function. Anything related to the request will be present in the first
argument. Anything related to the response will be present in the second argument.
If you read a file, if there is an error, it will be the first argument. If there is no error,
then the actual contents of the file will be in the second argument. And similarly here,
app.get/sumpe says, jab biko incoming requests are here, route it to this function. Everything related
to the request, everything related to the request, things like the domain name, the IP, the route,
the method, the body, the request headers, query parameters, path parameters, all of them will be
## [24:00]
accessible from this guy. Everything in the response, whatever we're supposed to send back, the payload,
the status code, and the response headers will be sent from this response object. Specifically,
we know that the request that is coming is going to come to localhost:3002 in my case,
slash sum, with two query parameters. Question mark a equal to one and b equal to two.
Question is, from this request object, how do you extract the a query parameter?
How do you extract the b query parameter? The answer is thankfully very simple.
const a equal to rec dot query dot a. What if the user doesn't send an a? Then we'll get undefined,
## [24:30]
the user did not send us an a, but then the user sent us the wrong request. We expect the user to
send us the right request, we expect the user to send us a equal to one, we expect the user to
send us b equal to whatever two, and we expect to find the sum for them a plus b and return them the
sum. Question is, how do you send them back the sum? How do you send them back the sum of two numbers?
It's as simple as res dot json. If you want to send them the data in the json format,
like a javascript object, answer is sum. Case query of answer is a, which is just, you know,
## [25:00]
drop the a or b page. There's a small nuance here. Rec dot query dot a will be a string,
even though you have my number page, by default string here, because I could have also given,
you know, and name equal to her keywords. So by default, it thinks like, even if this is a number,
a is going to be a string. Even if this is a number, b is going to be a string. Unfortunately,
if you add two sections, you're going to be a string, you're going to be a string, you're going to be a
## [25:30]
Thank you.
## [26:00]
1 plus 1.
It's actually not 2, it's 11.
If you add 2 strings,
even if they're numbers, it becomes 11.
They get concatenated. And hence, we should ideally
## [26:30]
convert the very first string
into a number, which you can do by using a global
function called parseInt. Basically means
parse this string into an integer. Same for the second one.
Now, even though rec.query.a
is a string, something like this,
when you parse it, it will become a number 1. This will become
a number 2. The sum will be 3, you return 3 to the front end.
Let's see, does that happen or not? Does the slash sum
end point work correctly or not? If I run it again,
if I go to localhost colon 3002,
slash sum?a equal to 1 and b equal to
2, what do I expect to see back?
I expect to see back JSON that has
answer equal to 3.
## [27:00]
What if I send 100 as b?
Whatever I expect to get back, I get back that.
Harkirat, what if I don't want to send JSON?
You can also send plain text. So, you can simply do
press.send, you know, whatever.
Sum,
but I think you should convert it to a string.
So, I would do a sum dot to string.
Maybe it will get a little complicated.
Let's not send a sum, and now if I refresh,
if I ask 101, what do I get back?
I get back a normal string that says 101.
Harkirat, what if I want to see HTML?
You can also send back HTML.
You can write something like this.
You know, bold tag,
and then underline tag,
## [27:30]
and then some,
then slash bold tag,
or you know, slash underline tag,
then slash bold tag,
something like this.
What this will do is,
it will return the user proper HTML.
That will render in the browser very well.
So, if I go over here,
notice what I get back from the server now,
is not a string,
not JSON,
but you know,
actual HTML that gets rendered over here.
So, an HTTP server can serve HTML,
can serve plain text,
can serve JSON,
can serve XML,
can serve protobufs,
can serve binary,
there is no end to what it can serve.
But mostly,
you would send data back like this.
Mostly,
you would send data back in the JSON format.
Can I send data twice?
Can I send, you know,
## [28:00]
this as well as this?
No.
A single request can only get one response.
If you do want to send multiple responses,
you will use event streams,
which is what ChatGPT uses,
which is not what we're learning today.
You can only send one,
if you send two,
it will give you an error.
Hakirat,
what if the request is like this?
Slash sum,
slash one,
slash two.
Let's say the numbers,
the user is sending you like this.
And not like this.
Question mark A equal to one,
and B equal to two.
That is also fine.
This is what is known as,
path parameters.
The last thing that we were supposed to learn.
We understood query parameters.
Path parameters simply mean,
## [28:30]
there are some dynamic parameters in the route.
The next thing that we're going to do is,
we're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit.
## [29:00]
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
## [29:30]
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
We're going to do a little bit on the route.
The first path parameter is fixed.
The second one is dynamic.
Can be one, can be two, can be Harkeerat also.
Next one is, can be one, can be two, can be three, Harkeerat, can be Donald Trump.
So, I need to make sure that any request that comes to /sum/anything/anything else should get handled by this function.
Now, I am handling all requests that are coming to /sum/anything/anything.
That could be /sum/100/200/sum/1/2/sum/12000/2, so on and so forth.
## [30:00]
The question is, how do I get this path parameter over here?
If the request was question mark a equal to 12 and b equal to 2, then this code is correct.
Of course, this code was correct.
Rec.query contains query parameter a and query parameter b.
But, what should I write over here?
To extract the first dynamic argument over here, to extract the second dynamic argument over here.
The answer is params.
Rec.params.a will give you the first argument over here.
Now, if I wrote, you know, first number over here, I'll have to write the same thing over here.
## [30:30]
Whatever the name of dynamic route is, the same name is how you will get access to rec.params.
That's specific key.
So, if the user does send me requests like this, /sum/something/something, I can extract the
A argument, the B argument to the sum.
Let's see, does it work or not?
If I go back to localhost:3002/sum/1/2, I get back answer 3.
If I go to /sum/1/20, I get back 20,001, so on and so forth.
So, hopefully, that makes it clear that path params or query params are what are they?
And how can you create your very first HTTP server?
The problem statement was a little different.
## [31:00]
Problem statement was create an HTTP server, which had these four endpoints, where the inputs
were query params.
I changed the problem statement a little.
Query params all I have done.
Whatever it was, I created the other one, which was using path parameters.
Just like I created the sum endpoint, can I now also create the multiply endpoint?
What will change?
Nothing will change, right?
The route will change here, /multiply if I request I.
Then whatever A and B the user has sent, just multiply them and return them back to the user.
I would change this to, you know, answer only.
The answer is going to A into B and then return the user the answer.
So on and so forth.
So, can we now create the sum endpoint, multiply, divide, so on and so forth.
Do you understand a very simple HTTP?
## [31:30]
Now we have a multiply endpoint.
Where if I send 1, 1 and 2, what I get back is 2 because 1 to 2 is 2.
But if I add 5, 2, what I get back is 10.
So, we have a calculator back.
So, we have a calculator back.
So, we have a calculator back.
Do we have a calculator frontend?
No.
We have a frontend.
We understand frontend when we reach the fetch API section.
## [32:00]
But do we understand back end?
Do we understand back end?
No.
Do we understand back end?
Do we understand how you can create your first back end?
Do we understand back end?
Do we understand back end?
Do we understand back end?
Do we understand back end?
Do we understand how you can create your first back end?
Where we have used path parameters rather than using query parameters, which is what this
guy suggested.
So, now we have a multiplier endpoint.
Now we have a multiplier endpoint.
Where if I send 1, 1 and 2, what I get back is 2.
Because 1 to 2 is 2.
But if I write 5, 2, what I get back is 10.
So, we have a calculator back end.
Do we have a calculator frontend?
No.
We have a frontend.
We will understand frontend when we reach the fetch API section.
But do we understand back ends?
## [32:30]
Do we understand how you can create your first back end?
Where we have used path parameters rather than using query parameters, which is what this
guy suggested over here.
Let me do a poll.
Do we understand the back end?
If we do, then we will start to write the frontend now.
We complete our calculator application.
Good enough.
Very simple.
93% is good.
So, how do we write the frontend?
Hakirath, you just showed that you can also return HTML from an HTTP server.
So, I will do something like this.
App.get slash.
I have a landing page.
So, what they get back is, rest.send some HTML.
## [33:00]
Something like this.
HTML slash HTML.
Hi, welcome to the calculator app, so on and so forth.
You can do this.
This is just a little hard to write HTML like this and then CSS also and then client side
JavaScript also maybe.
You can do this.
It will still work.
Now, if I go to localhost:3002, it says hi, welcome to the calculator app.
If I go to the back end routes, it will return me, you know, whatever.
Slash some, slash one, slash two.
It returns me this thing all.
So, I have the back end also running on the same HTTP server as the frontend.
Frontend be server here.
ChatGP does the same thing.
If I go to chatgpt.com, the landing page simply returns me HTML.
## [33:30]
But if I ask it something, if I ask it something and click on a button, it sends a request to
the same URL, but this time on a back end route.
ChatGP.com is an HTTP server.
On the landing page, it returns HTML.
On this specific endpoint, it returns you, not exactly JSON, but event streams, but assume
it's JSON.
Now we have to do the same thing.
What we have to do is create an HTTP server.
When the user, on their browser, sends a request to the HTTP server on the slash endpoint,
## [34:00]
you're supposed to return them all the HTML for their page.
They will see that HTML here.
What would the calculator application HTML look like?
Something like this, you know, some text for A, an input text for A, an input text for
B, and four buttons.
One button that says sum, one button that says subtract, one button that says divide, one
button that says multiply.
The interesting thing is what happens when the user now writes 20 over here, 30 over here
and clicks on some.
When the user clicks on some, what should we do?
The simplest thing we can do is, actually, this is a very simple application.
You don't really need a back end.
## [34:30]
Calculator is something that happens in JavaScript.
So you don't really need to do this talking to a server, but we are trying to simulate
something like ChatGPT.
We come to chatgpt.com and request goes to a server where, you know, actually the conversation
converted your input, you know, spits out some output to simulate something like that.
When the user clicks on this button, we want to, in the background, send a request to this
HTTP server on the /sum/1/20/30 this endpoint.
Get the response from the server and then probably show the response, which will be, you know,
whatever 50, somewhere over here.
We want to create a full stack application.
In the end, everything, think of any website, LinkedIn, Instagram, ChatGPT.
## [35:00]
The architecture of how front ends talk to back end is the same.
Of course, our back end does something very simple, which is, adds two numbers that it
got as inputs.
ChatGPT, what is the back end?
It gets one text as an input, runs it through a transformer.
Whatever response it gets back, it returns to you.
So the purpose of our calculator app is very different from the ChatGPT app.
But the architecture of how front ends and back ends are talking to each other is exactly this.
So the next thing we have to do is, return such HTML to the user.
I will create a separate file called index.html, where I'll quickly write this code.
What would the HTML file look like for a calculator app?
We just saw an input type equal to text, placeholder equal to username.
## [35:30]
Oh, sorry.
No, first number, another input, second number, and then four buttons.
Button, add, button, subtract, button, divide, button, multiply, something like this.
UI is not functional right now.
And then maybe, you know, a div at the end, id equal to response.
Eventually the response will be, you know, rendered.
If the user wrote three and four over here clicked on add.
What should render over here is, you know, three plus four, which is seven.
Let's see how can I serve this HTML file through my HTTP server.
## [36:00]
On the landing endpoint, I don't, I can just copy this HTML.
That's one thing I can do.
And you know, paste it over here.
But it'll get really hard to maintain it.
What I can do is, .send file index.html.
Now this will be a little tricky for Windows people.
You will have to do the full path.
For Windows people, you'll have to do something like, you know, this.
There are better ways of doing it using path.join, but I'm not going there yet.
The most ideal way of doing it is this.
Path.join, dirname, index.html.
That's the most right way to do it.
For all Linux people, this will work for all Windows people.
Paste the absolute path for now.
And we'll get to later how you can make it better.
## [36:30]
Okay.
Let's see, does it work or not?
When the user comes to the landing page, send them the index.html file from this folder.
The sibling index.html file.
If I go to localhost:3002, let me restart my server, which is one common thing that people forget initially.
Whenever you change the code, make sure you stop the existing server and restart the server.
When I restart the server, if I go to localhost:3002, on the landing page, I get an error.
I also have to give the full absolute path to let me quickly paste the full absolute path.
Again, there are better ways of doing this.
The reason this is bad is because if I share my code with you, it will not work on your machine.
Because on your machine /users/hashtml file is not a valid path.
Hence, there are better ways of doing this.
I am just pasting the absolute path.
## [37:00]
And then running nodeindex.js again, refreshing.
And beautiful, you go to chatgpd.com, you get an interface like this with an input box and a button.
You come to our website, you get two input boxes and four buttons.
You can write something here, something here.
When the user clicks on add, you're supposed to find the sum of these two.
Put it over here.
Now here is one very common misconception that you might get in your head.
Why can't I write code like this?
OnClick equal to add function ko call karo.
And then I can quickly describe, you know, an add function somewhere in the head tag.
Which will do what?
## [37:30]
It will pick whatever input is present over here.
So let me give it an ID of, you know, first, let me give it an ID of, second.
If you have done the DOM manipulation class, then you understand this.
If not, then you don't understand this.
Whenever the user clicks on this button, I want the add function to get called.
I will grab the first input.
So const a equal to document.getElementById first.
I will grab the second input document.getElementById second.
And then, can't I simply do this document.getElementById?
Sorry, it's key, dot value, dot value.
Response, dot inner HTML equal to A plus B.
## [38:00]
Also, I think I will have to, you know, parse int over here and then parse int over here.
Can I talk about backend?
Technically, no.
This is a very simple application, which, you know, is a frontend only application.
You might have seen, you know, create your own calculator, react app.
Because this is not a very hard use case.
You know, a multi-player calculator needs a backend.
A single-player calculator, what we're building right now, is a client-side application.
By which I means that backend is not necessary.
We're just creating it in a way.
We're not going to make, even though this code works.
If I refresh and write 10 over here and 20 over here, click on Add.
Notice the sum appears over here.
So we already have a calculator.
## [38:30]
The problem is, this is a client-side only calculator.
The problem is, I never talk to these endpoints.
I never talk to the backend.
But ChatGPT can't do that.
ChatGPT's logic can't be client-side JavaScript.
Because if they do that, then I can just read through it and I can understand how GPT-4 works.
So they will always gate their thing on the backend.
Also ChatGPT, you know, GPT-5 cannot run on my Mac machine.
So this request-response model is, you know, what we're trying to simulate here.
You will get A, you will get B.
And then you don't have to simply do this.
You have to send a request to the backend.
The backend is supposed to process the sum.
Return you the response, which is what you dump over here.
Do we understand this code, which is a client-side-only calculator?
## [39:00]
Yes or no?
If we do, then we'll move to, you know, a full-stack calculator.
Where the frontend talks to the backend.
But do you understand the DOM manipulation class?
Great.
Now comes, how does a frontend talk to the backend in the background?
The same thing that happens on ChatGPT.
If you press a button, the request gets initiated.
How do you do that?
The answer is, back in the slides, the one slide that we skipped, which is the Fetch API.
There are high-level two ways a browser can send a request to an HTTP server.
From the browser URL.
When you go to chat.com and press enter, what happens?
My HTTP request goes to chat.com.
## [39:30]
It returns the HTML.
That is one way.
But every other request that you see over here are what are called background requests.
The first request was initiated because I went to the browser and press enter.
So the HTTP request went, the response came back.
But the HTML file that came, had a bunch of CSS files.
Which is why there were a bunch of follow-up CSS requests.
It had a bunch of script tags with JS files.
Script SRC.
I'll say front-end JavaScript.
You know, somewhere there were, you know, that the files, not the script tags, but you know.
## [40:00]
To some other way.
This might be a next-chase application.
These look like React or next-chase bundles.
Whatever.
Kuch HTML, kuch CSS, kuch JavaScript, all of them came in the background.
Along with that, there are some very specific back-end requests that I can send.
When I type something and click on enter.
As soon as I click on enter, a very specific HTTP request I initiate to back-end.
This is also a background request.
Button.
How do you do that in the browser?
We understand how do you send the first request.
The front-end request.
How do you do the back-end requests using the fetch API?
Actually, there are two ways to do it, but this is the more popular one that you will use.
## [40:30]
JavaScript running in the browser can make HTTP requests to a server using the fetch API.
API is an overly used term, but think of it like a function.
Fetch function.
JavaScript, whoever wrote browser JavaScript, gave you access to a fetch function,
which you can use to send a request to a back-end.
Back-end will respond back with some data.
For example, the code that you see over here is the code where you know, a fetch posts function
is called, which will send a HTTP request to json placeholder dot type code dot com slash
post slash one.
This is like a dummy HTTP back-end.
It returns you, you know, random posts from a back-end.
## [41:00]
So we have to call it a random dummy API.
This is like a random dummy API.
That random dummy API, you can call from a browser in the background by using this fetch function.
The fetch function returns you a promise.
How do you wait for the response of a promise by using await?
Async await syntax.
There are two ways you can return or get the response of a promise.
Either the async await syntax or the dot then syntax.
One very weird thing about fetch is that the first request that you send or whatever this fetch function returns,
whatever you get from here doesn't have your actual response to the back-end.
## [41:30]
To get that actual JSON response, you need to again await rest dot JSON.
I know it's a little complicated.
There are libraries like Axios that make it a little easier.
But unfortunately, it's a two-step process to actually read the final JSON that came from the back-end.
And once you have the JSON, you can put it on the front-end.
So rather than doing this, simply front-end to add, what we want to do is fetch localhost:3002 slash sum slash the first number that the user wants to add slash the second number that the user wants to add.
Send this request.
And this request returns a promise.
This function returns a promise.
So either make this async and then do something like this.
## [42:00]
const response equal to this thing.
const JSON equal to await rest dot JSON.
And then this JSON object has whatever the back-end return to you.
If the back-end return JSON.
Is our back-end return JSON?
Yes.
It returns answer and then the key.
Here it returns answer and then the final answer.
So this, you know, I can just alert this or I'm pretty sure that JSON dot answer here.
I heard a very loud noise.
Something broke.
Alright.
What I was saying was, fetch the data from the back-end.
It's called fetch.
But what you're actually doing is, you're talking to the back-end to do something.
It should be called, you know, do something.
It should be called, you know, do something.
Yeah, you know.
It should be called initiate HTTP requests.
## [42:30]
But you know, unfortunately the name that it chose was fetch.
What fetch lets you do is, talk to a back-end server.
In our case, we simply want to send a get request here.
By default, it's not only the same thing.
It's not only the same thing.
It's not only the same thing.
It's not only the same thing, but it's not only the same thing.
It's not only the same thing.
It's not only the same thing, but it's not only the same thing.
It's not only the same thing.
It's not only the same thing.
It's not only the same thing.
It's not only the same thing.
It's not only the same thing.
It's not only the same thing.
It's not only the same thing.
It's not only the same thing.
It's not only the same thing.
It's not only the same thing.
It's called fetch.
But what you're actually doing is, you're talking to the backend to do something.
It should be called do something.
It should be called initiate HTTP request.
But unfortunately, the name that it chose was fetch.
What fetch lets you do is, talk to a back-end server.
In our case, we simply want to send a get request here.
## [43:00]
By default, it sends a get request.
You can change the method to be post if you want.
But we don't want that.
It is a get request.
You get back the response.
On this response, there's a key called JSON.
You have to await that also.
Call that function.
If you know the back-end server, which indeed it is.
And then I think JSON.answer will contain your final thing.
I think it's JSON.answer.
So what I want to do now is.
Final response.
Now I'm not doing any calculator math over here.
I am offloading it to my back-end.
Even though it is very dumb.
Ideally, I should just do it like this.
Because it's a very simple calculation.
ChatGPT on the other hand is slightly hard.
## [43:30]
You should probably not do this.
But you should probably do something like this.
You will have to talk to a back-end that will be a very big machine.
That is running the model.
It will return you the response.
That you can show to the user on the front-end.
So now.
I don't need to restart.
But I will still restart.
The reason I don't need to restart is because.
Indexed HTML you can change.
And that change will reflect immediately.
Back-end change is not reflect.
If I write 10 over here.
If I write 20 over here.
If I click on add.
I see 30 over here.
If I write 20 over here.
If I click on add.
I see this thing.
And the interesting bit is.
If I write-click.
Click on inspect.
And look at the network tab.
Now.
## [44:00]
When I'm clicking on add.
Add.
Add.
Add.
Add.
Add.
Add.
Add.
on this specific route, and the server responds back with answer 2010. Just like on chatgpt,
I sent a request to chatgpt.com/backendmanon/conversation with certain inputs. In my case,
the inputs were part of the URL only, and then the response I get back is what I dump on the UI over
here. Just like I completed the add function, should be wise to complete the subtract, divide,
and multiply function. That's how you create a end-to-end full stack application with the front
end, with the backend, both being served by the same HTTP server. A key HTTP server is serving our
## [44:30]
backend routes also, these return JSON, serving our frontend routes also, which is returning my
data. Generally, that doesn't happen. If you will have a React app, which will be served by a separate
server or a CDN, your normal primary backend will be separate. But, you know, let's say we're in the
pre-react era, you know, this is how things were done back then. Do we understand calculator app,
path parameters, query parameters, and most importantly, the fetch API, you know, that we
used over here. If you understand this much, then, you know,
what if I said, you know, the calculator app doesn't, the methods need to be post and not get.
So you replace these with post. What if I said, you know, the data will not come in the path
## [45:00]
parameters or the query parameters. The data will come in the payload section. Do you remember
the payload inputs? There was domain IP route methods, body. What if we change the question
and we say, body may input A and B, and not the request headers, not the query parameters,
not the path parameters. How would my backend code change? It would change like this.
The data is now coming in, rec.body.a, rec.body.b. If you've seen postman request.ly,
video. Path parameters are over here. Query parameters are over here. A equal to 1 and B equal
## [45:30]
to 2. Payload or body is over here. Many ways to send data to the backend. Query parameters,
path parameters or payload. That is sent via payload. What if we want,
A10, B20. What if we want, it should be a post request, not a get request to localhost:3000. So,
how will the backend change? Number one, it's a post handler now, not a get handler. Number two,
data is coming from body and not from, you know, query, not from balance. One small thing you have to do,
which we'll understand eventually. I'll quickly take it as a black boxes. You have to add this one
## [46:00]
line of code, app.usexpress.json. What does it do? It's a very good question. We will answer that
question once we reach the middleware section, which is the next section only. But before we reach the
middleware section, one thing to know is, if in your backend, you do want to use JSON body as input,
you do have to write this one line of code, app.usexpress.json. What it does is something we'll see.
That's good enough. Now, if I restart my backend and if I send this request from request.ly,
it says cannot post/sum. Oh, URL is 3002. My bad. Send. It returns me answer 30. If I change this
to a very big number, does it return me the response? It returns me the correct response.
## [46:30]
I want to do this from my front-end. So, how will my front-end code change? I don't want to send a
get request now. I want to send a post request. I don't want to send A and B in the URL now. I want
to send it in the body. That's the third argument here. A is going to be whatever A was above and B is
going to be whatever B was above. That's how you send a post request with JSON body to the specific URL.
Let's see, does it work or not? If I restart, even though I didn't need to restart, if I go back to
localhost:3002, write 1 over here, 2 over here, click on add. Something broke. Let's see what broke.
Right-click, inspect, network, add. Oh.
## [47:00]
500 status codes, we discussed status codes. 500 back-end crashed. Something bad happened at the back-end.
What is it saying? What happened? Cannot read properties of undefined reading A. It is saying
"rec.body.a.a.a.a." Why does this happen? This happens because this is the first time we see headers.
Because when you are sending JSON data to the back-end, you have to specify a header
called content type. You see, value will be application slash JSON. You remember what headers
## [47:30]
were? Headers are a way to tell back-end some meta-data. What this header tells the back-end is,
I send you JSON data to decode. Because I did not send this. It did not know that it is JSON data.
But it was in requestly. How did it work over here? Because requestly, when you select JSON
over here, by default adds that header. If you go to headers, even though I don't see any custom
headers here, notice there is auto-generated headers content type application JSON. Why? Because in the
body, I selected JSON, so it realized that back-end data has JSON data. Let me automatically add
this header. Requestly automatically added this header. I have to manually add this header. And that also
shares or tells us how do you add headers in the Fetch API. So now we understand how can you add
## [48:00]
path parameters? How can you add query parameters? How can you add body or payload? How can you add
the method? How can you add the headers? If I go back now, refresh and write 2 and 3 over here.
Notice, if I click on add, the request goes out. It returns me. Answer null for some reason.
Oh, because I think it's something like this body.
## [48:30]
It's not the third argument. The body is the second argument. I think this is correct. This is the
headers. This is the body. Let's try now. How did I confirm? I never sent anything to the back-end,
otherwise there would have been a payload section over here that I don't see. If I can refresh,
write 3 over here and you know, 5 over here, click on add. Now I get a 400. Bad request.
Oh, yeah, a very small nuance about fetch. This will become very easy when we use a different library
called Axios. But a very small nuance about the fetch API is, you have to convert the JSON that
## [49:00]
you're sending into a string. JSON.string if I let you do that, it lets you convert this JavaScript
object into a string. So it will become something like this. You know, string, then A may show B
value here, let's say 1. And then B may show B value here, let's say 2. Something like this.
That's what JSON.string if I let you do. And unfortunately, when you're using the fetch API,
you have to convert this object to a string. That will not happen when we reach the Axios
section and we understand what Axios does. Let's try it again. Refresh, put 10 over here, put 20 over
here. And this time, I see 30 over here. I see the request go out. I see the payload section. I see
## [49:30]
I'm sending it A and B. I see the header section. I see I'm sending the content type equal to this,
the correct header over here. I see the response answer 30. That's what it's coming over here.
So hopefully we now understand all types of inputs that you can send using the fetch API.
There is a better way to do this called Axios. There's an offline video for it. I will post.
Even though you guys look like very smart, so I think you just fill it out. Do we understand this one?
Can we move to middlewares? Can we move to middlewares next? I will also look at Q&A for a bit.
But are we good to go until this point? Seems simple enough.
Next question, JSON parser is a built-in middleware that helps in parsing data. Correct. Sort of.
## [50:00]
Is it compulsory to know fetch? If you know Axios, you don't need to know fetch. But yeah,
if you know Axios, then maybe not. This is an offline video. But they can probably,
you know, ask you this in an interview. How does Axios work under the hood? You might have to,
at least I would ask that question, you know. Are Axios and fetch the same? The answer is no.
Access to the library. Access to the native API that you get. To understand methods,
you have to go to the HTTP class that we have done, the offline video that was put on this morning.
Go to that video, you will understand. We are probably not on schedule for six months.
Full stack will probably take four months and another month for projects. And then we start off like,
full stack will probably go for longer. But the good thing is that we will probably end earlier,
## [50:30]
so we can just merge the classes later. How possible...
Oh yeah, take a five minute break and write the code. Here is the... Let me also post this code somewhere.
There is a repo, right? An org. What's it called? Can someone post the org for cohort 4? Sorry,
Bootcamp 1 over here. I'll just post it there. Hint about how Express making writing back-end
so easy compared to Node. It doesn't make it too easy, honestly. Like, it actually uses another
native library called HTTP. So const HTTP could require HTTP. This is provided to you natively by
Node.js like FS. This is a very thin wrapper on it. You can go through the code of Express.
## [51:00]
And see, it's not a lot of lines of code. And it's five, six files. It just gives you helper functions
like these, you know, these callback functions. But get it.post. Express.json. But in the end,
if you see, Express.json is nothing but, you know, a wrapper on bodypasser.json. Express.or is
nothing but a wrapper on bodypasser.json. So on and so forth. It's like an amalgamation of a bunch of
libraries that people wrote. There we go. HardX devs bootcamp 1. Let me copy. Let me paste. Let me
hopefully create a new repo. I hope I have access. And I do. Let me quickly write. 6th March,
## [51:30]
you know, whatever. Fetch HTTP, a public repo. And let me just post the code here.
I will tell you, because either you guys have been through previous cohorts or
you guys are generally faster or smarter or learning before the class, because I remember how much we
struggled through this during cohort 2. But that's not being the case right now, which is good.
I am assuming you all knew this. This is good. Very good. You should be planning. All right. Code
## [52:00]
has been posted here. You can copy it locally if you want. What if you don't know what parameters
user will put or something? What are the multiple parameters? The good thing is, whoever owns the
front end, who also owns the backend, right? They're all OpenAI engineers. The backend team of OpenAI will
talk to the front end team of OpenAI. The front end team of OpenAI will ask the backend team of OpenAI,
what should I pass here? A or B. The backend team will tell, "Are, I have to check A here. So please send A".
This is what end-to-end type safety or TRPC gives you, you know, slightly faster. But mostly there's the same
developer that's writing both the things, right? The developer's code is written. He'll just make
sure. He'll look at the backend and be like, "Okay, it expects any. So let me just pass any over here."
What are the content besides JSON? There is, you know, HTML that we saw. There's something called
## [52:30]
URL encoded. There is form data. There is binary data. You know, various formats you can, you know,
send to a backend. JSON is the one that you'll most probably use like 99.9% of the times.
All right. What does Swagger do? It gives you a very nice page where you can see all of your HTTP requests
## [53:00]
to simulate them, or simulate them, or anything like that.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [53:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [54:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [54:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [55:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
But I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [55:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [56:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [56:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [57:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [57:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [58:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [58:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [59:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [59:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [60:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [60:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [61:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [61:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [62:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [62:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [63:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [63:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [64:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [64:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [65:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [65:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [66:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [66:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [67:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [67:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [68:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [68:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [69:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [69:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [70:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [70:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [71:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [71:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [72:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [72:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [73:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [73:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [74:00]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
## [74:30]
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
I don't know if that's what I'm doing.
Whatever.
Code has been posted here.
You can copy it locally if you want.
What if you don't know what parameter user will put or something?
What are the multiple parameters?
The good thing is whoever owns the front-end,
who also owns the back-end,
they're all OpenAI engineers.
The back-end team of OpenAI will talk to the front-end team of OpenAI.
The front-end team of OpenAI will ask the back-end team of OpenAI,
"What should I pass here?" A or B, the back-end team will tell,
## [75:00]
"Are, I have to check the A here, so please send A."
This is what end-to-end type safety or TRPC gives you slightly faster,
but mostly there's the same level of writing both the things.
He'll just make sure, he'll look at the back-end and be like,
"Okay, it expects an A, so let me just pass an A over here."
What are the content besides JSON?
There's HTML that we saw, there's something called URL encoded,
there is form data, there is binary data,
there are various formats you can send to a back-end.
JSON is the one that you'll most probably use like 99.9% of the times.
All right, what does Swagger do?
It's like, you know, detour, but it gives you a very nice page,
where you can see all of your HTTP requests and simulate them.
## [75:30]
So I think it's very easy to add in Express, if you want, I can add it.
But it'll just give you a very simple interface, Swagger UI Express.
So if I add a few lines of code by, you know, bringing this locally,
NPM installs Swagger UI Express.
If I add this, you know, whatever, Swagger UI, Swagger document, and then this.
If I add these three lines of code, what will happen is,
that's good.
## [76:00]
No, but how do you create it?
I don't know if that's it, let's see.
I don't think that is it.
NodeIndex.js, yeah.
Exactly.
How do I generate the Swagger.js one though?
Yeah, Swagger.js talk.
Oh.
How do you auto-generate Swagger routes in JavaScript is a better question.
Sorry.
What I've done right now is not enough.
What I've done right now would have worked,
if Swagger.json was automatically generated using Express.
I don't know if it's even possible in JavaScript to generate,
you know, the Swagger spec automatically.
## [76:30]
In TypeScript, there might be.
In JavaScript, it probably isn't.
But yeah.
Someone posted a sample.
I mean, one thing you can do is something like this.
Swagger.js talk.
Which basically means, you know,
I'll just have to add comments like this.
Above every route.
Yeah, this route is a post request, which does this thing.
And the responses you can expect at 200 or 400.
And then it'll generate a JSON file for me.
That I can use to create a Swagger UI.
But it's a very big detail that we don't need to go into.
In case of uploading files to the server, how they send to the server.
Binary format, yes and no.
Long story short, you generally don't send data to this backend.
But yes, if you had to, you would send it, you know,
## [77:00]
in chunks of binary.
An MP4 file is nothing but, you know,
it's basically a 1GB binary.
The same is true for JSON, technically.
Even this JSON is just, you know,
text that gets converted to binary.
In the end, the data that transmits to our wires
is not JSON data.
There's actually just zeros and ones that are going through the wires.
Not a very big object like this.
These zeros and ones get deserialized eventually in your language.
And that's what you see over here.
The same is true for MP4 files.
If there's a very big MP4 file, you know,
it's just a bunch of zeros and ones that get chunked and you know,
sent progressively.
How rest.json is also returning a promise in fetch?
Oh.
Well, okay.
That's a good question.
## [77:30]
Oh, okay.
How rest.json here?
Oh, thank God.
Okay, good.
So that is a very good question.
If you don't use fetch, right?
If you use another library, there's a library called axios.
Then the code becomes this simple.
const response equal to await axios.post wherever we have to send the post request.
And you know, whatever the body is, which was AABB.
Notice, and you know, then finally response.data.whatever, answer contains your key.
So, it's not so clear compared to this.
Fetch API.
So complicated.
I have to specify the header here, access it automatically.
It understands the JSON data.
It sends the header automatically, just like requestly was doing.
## [78:00]
I had to stringify it.
I don't have to do any stringification over here.
I specified the method like this.
The method is specified like this.
This is so much cleaner.
You'd think that it's better.
But actually, fetch is slightly better.
Why?
Even though the syntax is ugly.
What fetch does is,
even if you've only received the status code,
you'll have to rest.
Because rest is what contains the status code.
And as the backend is pushing you data,
the first promise will resolve as soon as the status code and some metadata.
But if you want the full JSON to come,
then you'll have to wait a little bit more.
That's why there are two awaits over here.
## [78:30]
The first response that you get,
get some metadata, get some status code,
and then eventually the full JSON that you want is still coming.
So it gives you the option.
If you just want some data early,
you can get it early.
But if you want to wait for the full data,
then wait for the JSON data from the whole backend.
That is why there are two awaits over here.
Compared to here,
where it just hides the complexity from you,
and when it doesn't come,
this promise doesn't resolve.
Here, this promise is solved as soon as the status code comes,
a few other things come.
The second promise will resolve
only when all the JSON data also gets received.
We have to add comments above the,
explaining the endpoint in a specific format.
Yes.
So that's when you're generating Swagger files using,
you know, documentation,
which is okay.
But wouldn't it be better,
## [79:00]
if there is a program that can just infer the types,
and you know,
spit out the open API file for you,
the Swagger file for you.
The answer is yes,
that would be nice.
That is doable in languages which have types.
So most of the things that's not doable in JavaScript,
that might be doable in TypeScript,
that is definitely doable in Hono and Elysia JS.
But that's,
Express may I'm unsure if,
just using TypeScript is enough to generate an open API spec.
All right.
Sorry.
In the questions.
How does Express execute middleware in order
and how does not just make sure
async operations don't block other requests?
Beautiful question.
I'll try to answer that one by one.
Unfortunately,
we're not doing any async operations here,
## [79:30]
or here.
So you know,
it is a good question.
I don't have a good example to show over here.
But you know,
let's say this was a DB request,
which we'll eventually do.
This was a database request,
you know,
MongoDB request.
In that case, yes,
there might be multiple requests
that are getting handled competently.
As soon as the first request comes over here,
it is stuck in this database called the second request
will come over here and get handled.
That's why you might see
concurrency issues,
if you're creating a BookMyShow like application
where a lot of people are trying to book the same seat.
You know,
as they try to book the same seat,
the first person might be stuck over here
just trying to get is the seat available
and the second request might also reach here.
Both of them might get assigned the same seat.
This is a very common question.
How do you optimize BookMyShow?
Do you need to optimize BookMyShow
## [80:00]
because JavaScript is single-threaded?
And the answer is yes,
because even though JavaScript is single-threaded,
it's not necessary
to make a request handle already.
That is necessary here
because here,
this is like pure synchronous code.
In the synchronous code,
the first request will come over here
until the first request starts from here
and goes over here.
If a hundred thousand people bombard this HTTP server,
only one request is getting handled every time
because the JavaScript thread is busy doing the first request.
Once it is done,
then it will start with the second request.
Once it is done,
it will start with the third request.
But if there was an async call here,
for example a database call,
then things change
and then this becomes a more complicated question.
Top-down execution order in Express?
What is that question?
I gave a 10-minute break.
Already, you know,
you're talking for a bit, right?
That was for hostile people only.
What is left?
One second, let me see.
## [80:30]
What's left is middlewares.
Yeah, this is good.
There is a very beginner-friendly explanation of this in Code 2.
But if there was an async call here,
for example, a database call,
then things change
and then, you know,
this becomes a more complicated question.
Top-down execution order in Express?
What is that question?
I gave a 10-minute break.
Already, you know,
there is a very beginner-friendly explanation of this in Code 2.
But, you know, you tell me.
Do you guys just want to talk?
I mean, some people have concurrency,
questions, book my show questions,
other questions.
You guys have 400, 500.
Why doesn't I reject the promise
when you get 400 or 500?
I'll come to it.
But what do you guys want to do?
Select yes if you want to continue to middlewares.
## [81:00]
Select no if you want to do Q&A.
There are questions that I know.
This is like enough for a day.
Let me know.
Select no if it is enough.
Select yes if you want to continue to middlewares.
Should we do middlewares next?
Yes or no?
Should we do middlewares next?
Yes or no?
And we started with a start yes.
And now it's at bang 50-50.
And you know,
54-45.
55-45.
So, 55-45.
Which is 55 being towards yes.
So, let's do middlewares.
Even though you had interesting questions guys.
But majority means always.
Let's try to wrap up middlewares today as well.
## [81:30]
Amongst this backend code,
hopefully you guys understand this backend code.
Let me make this a little cleaner.
Hopefully.
Everyone understands whatever is written on the screen right now.
But one line.
I sort of hid from you.
Use this as a black box.
Everything else we hopefully understand.
This black box we don't.
So, let's understand.
What exactly is this black box?
Let me start with a small hint.
Let me write this.
App.use.
A function.
Which has three arguments.
Request next.
And let me do a console.log.
Hi there here.
Then let me call next.
I wrote a weird looking function here.
App.use.
Takes one argument.
Which itself is a function.
Very common thing.
## [82:00]
Functional arguments we have seen.
App.get is a function.
Pill argument is a string.
Second argument is a function.
Similarly.
App.use.
Just one argument.
Which is a function.
The function takes three arguments.
Request.
Response.
And next.
Let's do a console.log.
Hi there.
And I call next.
Let's look at backend.
When I start this.
And I go to localhost:3002/sum.
Oh.
These were post requests now.
Right.
Let's go to localhost:3002.
I went over here.
And we see a clear log of Hi there.
Let me write three and four over here.
Let me click on add.
Nothing is happening when I click on add.
Let me get it off this Axios code.
## [82:30]
That's just breaking the front end right now.
Let me try it again.
If I refresh.
Every time I refresh.
I see a Hi there here.
Every time I'm refreshing.
I'm seeing a Hi there here.
And every time.
I click on add button.
An error is coming.
Why?
Cannot read properties of undefined.
Reading A.
What's wrong with us?
Network tab.
If I click on add.
Am I sending body?
I am sending body.
A, B.
Oh.
My bad.
App.use express.json.
We need this line of code for sure.
## [83:00]
But to understand this line of code.
What I did was.
I wrote another one over here.
App.use.
Let me learn it again.
Every time I refresh.
I see a Hi there.
In fact I see more than one Hi there.
But that's not great why that is happening.
The bigger thing is.
When I write 2 and 34 here.
Click on add.
A request went here.
And again I saw Hi there.
Every time I send this post request.
I see Hi there.
What does that mean?
That is what app.use does.
Let's see you define what is called a middleware.
Middleware.
A function.
That sort of sits between.
The initial request.
And maybe the next middleware.
Or the next function.
A middleware is.
When request comes.
First goes to this middleware.
## [83:30]
Then goes to this middleware.
Then goes to this middleware.
Then goes to the final route handle.
App.use.
If you have a function pass.
Then anytime a request is coming.
Before it reaches the handler.
It will go through this middleware.
And then this middleware.
And then this middleware.
And then this middleware.
And then this middleware.
Then goes to the final route handler.
App.use.
If you have a function pass.
Then anytime a request is coming.
Before it reaches the actual route.
It first goes to the first middleware.
Then the second middleware.
I can write the third middleware.
Then the fourth middleware.
And then it actually reaches this route.
What is the purpose of middleware?
We will come to.
But what does app.use let you do?
It lets you.
Put a middleware in the request response chain.
## [84:00]
Before it reaches the handler.
It will go through this middleware.
And then this middleware.
And then reach over here.
Now one very common question.
You might ask.
Sakirath.
Ye toh function hai.
This toh is a function.
So when the request comes.
Sure.
It first reaches this function.
Then probably next call.
The next handler reaches here.
But ye toh function nahi hai.
Ye toh function call hai.
This doesn't look like.
What does express.json return?
It's a very common interview question I ask.
Express.json function.
Do you think it returns a string?
Do you think it returns a number?
## [84:30]
No.
It actually returns another function.
You can call a function.
That can return another function.
I can define function x.
That can return another function.
That does something.
Right.
Similarly.
Express.json function call actually returns another function.
So here.
This actually returns another function only.
Similarly.
You have to use.
Written by someone else.
It is written for a specific purpose.
It is written for you know.
Extracting json payloads from a request.
It is written for you know.
Extracting json payloads from a request.
This one.
What does rec rest and next let me do?
## [85:00]
Should be obvious.
That would be obvious.
Which request.
I have.
The response object.
And.
There is a next function.
The purpose.
Can you guys see me?
I think you can.
The purpose of the next function is.
If middleware.
Next function call.
This request will reach the next middleware.
Or the next handler.
Of that specific request.
Let's look at the official definition of middleware.
Middleware.
In express.
Yes.
Middleware is referred to a function.
That has.
That have access to the request object.
Response object.
And the next function.
In the application's request response cycle.
## [85:30]
Application ki jo request ai hai.
Or usko jo response ja raha hai hai.
Okay.
Someone is going crazy here.
Uh.
One second.
Sorry.
Alright.
Application ki jo request ai hai.
In express.
Whatever.
Let's just look at this.
App dot use.
There is a console dot log.
Whenever a request comes.
To any end point.
It will first go to this middleware.
And because the next function is called over here.
It will reach the next now.
Har ki rat.
Next me.
Many request and response to bhi jay nahi.
Toh yaha pe request and response kaise aay aay.
## [86:00]
This next function is not this.
It is a random function.
That will make sure.
Kis ke baad.
Request handle actually wala.
Call ho.
With the right inputs of request and response.
So.
What does app dot use.
Middleware do.
Whenever request comes.
It first reaches this function.
If next is called.
It reaches the next middleware.
The next middleware.
The next middleware.
And then maybe the final.
Middleware kata hai.
Why would you need middleware?
Because.
Express by default for example.
Does not understand.
JSON body.
Rec dot body us ko samaj nahi aata by default.
There is a middleware that someone wrote.
That you have to apply to all requests.
And tabhi ja ke wo rec dot body ko actually parse kata hai.
## [86:30]
Express dot JSON is a middleware.
Specifically what this middleware does.
Is it checks ke kya header me content type is application slash JSON.
If it is.
Then it actually reads the body and parses this body and puts it into request dot body.
Express dot JSON ko chaisa dikhta ho ga.
Function express dot JSON.
Might look something like this.
If there is a request.
There is a response.
Or you know whatever.
Const.
You get the idea right.
The syntax isn't correct.
But you get the idea.
The express JSON function might look something like.
This.
Const content type equal to rec dot headers dot content type.
Or you know.
Something like this.
If content type equal to application slash JSON.
## [87:00]
Matlab request me kahi pe jo body hai hai.
That is real JSON body.
So it extracts that wherever that is.
Actually I don't know what that is.
We can read through the code of body parser or you know express dot JSON to see.
But somewhere it extracts data equal to rec dot data.
It is a string.
It converts it to JSON.
Const JSON equal to json dot parse rec dot data.
It attaches it to the request.
Rec dot body equal to JSON.
It calls the next function after that.
To.
Ye joh middleware kisih nai likha hai.
The express dot JSON middleware.
Whoever wrote.
Solves a specific purpose.
For all the handlers that come after it.
## [87:30]
Iske baad jitne bhi handlers hai.
Unh sam mein rec dot body will exist.
If the user sent application JSON.
If the header was sent.
As well as you know.
Whatever data they sent was valid.
You could track actually.
A few more things over here.
But you get the idea.
By default your body parse ho ke nahi aati.
If you remove this middleware.
And run this http server.
Rec dot body will be undefined.
Even though.
I am sending rec dot body from here.
Why?
Because express is not opinionated by default.
Ke kya body aari hai.
Usko nai pata ke json aari hai.
Ke xml aari hai.
Ke text aari hai.
Ke url form encoded aari hai.
Ke multipart form data aari hai.
It doesn't care.
## [88:00]
It says jo bhi aari hai.
Uska specific middleware use karlo.
If you feel like.
Json data is coming.
Use the json middleware.
If you feel like url encoded is coming.
Use the url encoded middleware.
So on and so forth.
Toh.
What is the purpose of middleware?
Some logic that runs before.
The actual handler comes.
These are express defined middleware.
There will be a few more that we use.
Library defined middleware.
You can also define your own middleware.
How do you define your own middleware?
Your own middleware will be a function.
Which will have the request object.
Just like the final handler.
Have the response object.
Just like the final handler.
And have access to a next function.
In your middleware.
You will do whatever you want to do.
In our case you know.
We are logging high there.
## [88:30]
But that is not very useful middleware.
We will create a useful one very soon.
And then you can call the next function.
What that will do is.
This request to the respective.
Right handler.
Or.
Hellow.
Toh.
This next will forward the request here.
Then hello will get printed.
It will forward the request to the.
Final handler after.
Let's make this a little simpler.
Let's just have you know.
A very simple multiply end point.
And you know.
This express.json middleware.
We just experiment with middleware for a bit.
What if.
I ask you to create another end point.
There is a multiply end point.
Let's say I ask you to create a simple you know.
## [89:00]
Status end point.
That simply returns you know.
Up.
Rest.send.
Up.
Server is up.
Something like that.
Yeh 2 end points hai.
And then.
I ask you to.
Create a third end point.
Request count.
Whose job is.
Can you guess.
Its job is to return.
How will you solve this.
Rest.send.
You know.
Request count.
A variable.
Right.
Let request count equal to 0.
Initially 0 hai.
And as more and more requests come.
Let's say a request came to slash multiply.
## [89:30]
You will do a.
Request count plus plus.
Request came to.
Slash status.
You will do a.
Request count plus plus.
Request comes to.
Let's say even this guy.
Request count.
Request count plus plus.
And then you return it to the user.
Let's say I ask you to.
Create a website which has a multiply end point.
A status end point.
And then a request count end point.
It will look something like this.
Let's see.
Does it work or not.
It is a get request which takes query parameters.
A status.
And a request count end point.
If I run this.
And if I go to you know.
Loculus colon 3002 slash.
Status.
Returns me up.
## [90:00]
And then I go to request count.
Request count.
It returns me.
Request count.
Refresh again.
Seems to be working as expected.
Let me go back to you know.
The other status end point.
And go to it a few more times.
Request count again.
Request count is 24.
So it sort of seems to work.
Now the question is.
Where does middleware come into the picture here?
One thing that we have done.
Which is slightly bad over here.
Not very bad.
Very slightly bad.
There is some code duplication here.
The request count plus plus.
And also it's a little ugly.
Yeah.
Multiply key.
Request count plus plus.
Multiply key.
Real business logic is coming much later.
## [90:30]
The first thing we have done is.
Request count plus plus.
To the developer that comes.
That joins the team.
It's very hard to read for them.
Every route.
So what is the solution to this?
One thing might be clear.
First the business logic.
Then the request count plus plus.
Maybe that works.
But what if.
This logic was very big.
It was five lines of code.
It was ten lines of code.
It was twenty lines of code.
Then you have twenty lines of code here.
Twenty lines of code here.
Same code in three cases.
So it sort of makes sense to extract it out.
Into a different function.
Right.
Whatever is the logic that you have to run.
Which is.
Increase count.
It's not a function.
Request count plus plus.
And here.
Increase count.
That might be another solution.
## [91:00]
If this is twenty lines of code.
Put it in a separate function.
Call it piece count again and again.
You can do that.
But.
How you would actually do that.
Would be.
Something like this.
App.use.
This function.
Okay.
Whenever a request comes.
Say request count plus plus.
Then call next.
Introduce a new middleware.
App.use.
Increase count middleware.
You don't have to give it a name.
Anonymous function.
But now what will happen is.
Any time a request comes.
Sub se pehle it goes to this middleware.
Request count plus plus hota hai.
Uske baad it reaches multiply.
Because the next function is called over here.
Functionally it does the same thing.
But it is cleaner.
Because we have defined our own you know.
Request count increase a middleware.
## [91:30]
You can define it separately also.
You know.
Function middleware.
And then you can do an app.use middleware.
Or you can describe it inside.
But either way.
What would this.
App.use middleware do.
It will make sure every request that comes.
First goes over here.
Increases the count.
And then next gets called at you know.
Then the request goes to the final.
Next thing.
Functionally.
It actually doesn't do the same thing.
It does something slightly different.
But the request count is saying.
It is increasing every time.
If I go to slash status.
A few times.
And then I come back to request count.
The request count has increased.
19 to 21.
So and so forth.
Works.
What have I done.
I have created my own.
Request count middleware.
## [92:00]
I just call app.use middleware.
Every request that comes.
First goes to the middleware.
Then goes over here.
But now.
What if I say.
It shouldn't increase.
When this endpoint is called.
Hopefully that's fair.
Request counts are called.
User is trying to get.
He doesn't care about this endpoint.
He cares about other endpoints.
So how will you make sure.
This global middleware.
That you have applied to.
Every route.
Doesn't get applied to this one.
Middleware should run for this guy.
Should run for this guy.
Should not run for this guy.
What you can do is.
You can move this route.
Above the middleware.
Middleware.
Middleware.
This middleware will not be applicable to it.
## [92:30]
Middleware's are only applicable to the routes.
That come afterwards.
Not the routes that come before.
He middleware is only applicable.
To all the routes that come later.
Not applicable to the routes that come before.
So request count to he middleware apply.
Now if I do this.
If I keep refreshing this page.
Request count doesn't go up.
But if I go to status.
Request count does go up.
Now if I go back here.
It has become 3.
But it will remain 3.
And not increase.
Because.
The middleware only applies to all the routes.
That come afterwards.
And not the routes that come before.
There is another way to apply middleware's.
Which is.
## [93:00]
Don't use the.
App.use method.
App.use middleware will apply that middleware to everything.
What you can do is.
You can put middleware's here.
I don't want it on the 3rd route.
That's another way.
To provide.
Handler specific middleware.
This middleware.
Now will work for this end point.
Not work for this end point.
You can also add a chain of middleware's like this.
App.use will apply to everything below.
So basically.
App.use express.json is the same as doing this.
Express.json is here.
Express.json is here.
Express.json is here.
## [93:30]
You can do that.
Or you can simply write.
App.use express.json.
Both will do the same thing.
This will apply to every route that comes after.
Let's see.
Does it work or not?
If I go back here.
Refresh.
Notice.
Request count doesn't increase.
Why?
Because I have not applied the middleware.
To the 3rd.
Request count endpoint.
What will happen?
It increase the request count.
Call the next function.
This will get called.
Same as 2 over here.
Same as 2 over here.
That is what middleware's.
Let you do.
If you go back to the slides.
## [94:00]
There is actually a few purposes of a middleware.
It can modify the request.
Which is something we haven't seen yet.
It can end the request response cycle.
Which is something we have not seen yet.
It can call the next middleware in the stack.
Which is something we have seen.
If the next function is called.
Then the request will reach the next handler.
But the middleware can also decide to end the request early.
The middleware.
If it doesn't call next over here.
The control will not reach the next one.
It will end the request response cycle early.
We will see this more clearly.
When we reach authentication.
When this is actually used.
But middleware also has the power to do that.
It can actually stop a request early if it wants.
## [94:30]
Now.
Even if you hit /sum.
Control will never reach here.
Why?
Because control will first reach the middleware.
And middleware next is not called anywhere.
Middleware simply rest.json is done.
You are not allowed.
Because next is not called.
Control will never reach here.
Because rest.json is done.
It ended the request response cycle early.
It will come when we reach authentication.
Third thing is modifying the request.
One more thing middleware can do is.
It can update this original request object.
For example.
It can write rec.name equal to hirath.
And now.
In the /sum endpoint.
You will have access to rec.name.
That is exactly how express.json works.
It does rec.body equal to something.
## [95:00]
And that is how you have access to rec.body over here.
Because it is a code that puts something in rec.body.
Even though that body is coming from request.ly.
By default rec.body is undefined.
Only if you add this middleware.
This middleware actually updates the request object.
Puts the body there.
And that is why you access rec.body.a and rec.body.b over here.
Hopefully that is clear.
Hopefully you guys understand the three purposes of a middleware.
If you understand it, it is not beautiful.
There is a very detailed examples of video in cohort 2.
That I am happy to share.
But did we understand middlewares?
Yes or no?
See what the next slide is.
Allowed specific middlewares.
We have done that assignment on middlewares.
That is something you guys should do.
## [95:30]
It is something you guys should do.
80% who knows.
Which is like fine.
Sort of expected.
You guys should try this assignment later.
I will take a bunch of questions now.
And we will see these middlewares later.
But express.json hopefully we understand.
That you know we have used today.
But there will be more middlewares that we see.
And what they use is.
What this purpose is eventually.
Like course.
Or you know.
JSON.URL encoded.
Let me look at Q&A now.
And try to help the people who were not able to understand middlewares.
For the people who were.
Please take a break.
Or try to do the assignments.
Fairly simple assignments.
You will get harder ones during the week.
All right.
## [96:00]
How does express identify next in the middleware?
Great question.
It doesn't actually identify anything.
When you call next.
It just continues the request.
The next call over here.
It comes over here.
So it goes to the middleware routes.
Middleware chain.
And then.
If it finds something great.
If it doesn't find something.
Then it's sort of a dead request.
And you know.
You will get the default.
Cannot find status.
Or something like that.
Cannot get slash.
Or cannot get slash.
Or whatever.
What happens if for slash.
What error should go to the user?
Great question.
You know.
If you have a.
App.get.
Slash.
Divide.
Function.
Rec over s.
You should.
## [96:30]
You should.
You know.
Basically get a and b.
And you should yourself.
Only put some checks here.
If b equal to 0.
Return the user a bad status code.
Return.
End the request early.
And send them rest.status code.
411.
.json message.
Denominator.
Can't be 0.
So the user does send you bad things.
They could also send you a string over here.
Even though they were supposed to send you a number.
So you should do input validation over here.
We'll understand that a little bit more.
When we understand zod.
But a bit clear.
We're not going there.
A bit clear.
What you can do is put a simple check.
A bit clear.
Then you know.
Return them a bad message.
Else.
Send them you know.
Answer.
## [97:00]
Something like that.
Um.
Slash.
Par bhi increase ho ga.
Ya request count.
Uh.
Yes.
I think.
Let me confirm.
Ye middleware ab toh humne route specific apply kiya.
Toh abhi toh nahi ho ga right.
This middleware is only applied here.
This middleware is only applied here.
But if I apply this middleware globally.
Does it get applied to requests.
That don't have a final handler.
Yehi question hai aap ka.
Middleware.
For example.
Now there is no final handler for the slash endpoint.
There is only multiply, divide, status and request count.
So if a request comes to slash.
Does this increase happen?
## [97:30]
I think it does.
But I could be wrong.
Let's try it.
Localhost: 3002.
Slash.
Let's see.
Slash request count.
Seven.
There you go.
It does happen.
The request does reach over here.
Request count plus plus it does happen.
Next it does get called.
But.
Then it continues its whole journey ki.
Slash ka handler kaha hai.
Slash ka handler kaha hai.
And hence you ho.
Since there is no slash handler.
There is nothing that happens after that.
The default handler comes.
Jo.
User ko ye dikha dita hai.
Cannot get slashed.
So there is some default response that you know.
Express returns by default.
With like a bad status code.
I get back like a 404 status code with this data.
Play text data that says cannot get slashed or cannot post whatever.
## [98:00]
But the middleware does get called.
Because app dot use middleware.
Yehaan pe laga hai.
And the end point.
Is not present before it.
If it happens before this app dot get slashed.
Then.
The request would have ended early.
The request would have just ended over here.
It would have never reached the middleware.
But if it does reach the middleware.
Then that middleware call ho.
And if it does not get the middleware.
Then also the middleware is called.
Real time examples of middleware.
We will see them.
If you want to see them early.
You should look at.
I mean logging is a very simple one.
You know.
If you go through the.
Oh not this.
## [98:30]
But if you go through the.
Assignments on middleware.
This is a very simple one.
This one you can sort of.
You know.
Assume to be.
If you want to do monitoring.
Which basically means.
You want to monitor how many requests.
Get requests have you gotten over the last two hours.
How many post requests have you gotten over the last two hours.
How many requests have you gotten over the last two hours.
How many requests have you gotten over the last two hours.
How many requests have you gotten over the last two hours.
How many requests have come to the slash sign up end point.
How many new users do you have.
So middleware is very useful.
Because you can use middleware to capture all of these requests.
In a single place.
You will create a single app dot.
I mean that's exactly what this assignment is.
App dot use.
Request.
Next.
So what will happen is.
Every time a request comes.
Its method will get logged.
And then you know.
You can look at this log file.
And see how many get requests have come.
## [99:00]
Maybe with a timestamp.
You know.
Date dot now.
Plus.
Method dash something like this.
So what that will do is.
Any time a request comes.
It will log.
And you know.
Maybe even the route.
So this way.
Every time a request comes.
It will first log the method of the request.
And then out of the request.
And then over time.
Based on this log file.
You can you know.
Figure out how many get requests are coming over the last one hour.
That's one example.
The other very big example is going to come.
When we reach authentication.
Which means you know.
Sign up.
Sign up.
Sign up.
Section and so forth.
Other than that you know.
Express.json that you saw.
Course is another common you know.
## [99:30]
Middleware that we will see.
When we understand what course is.
That will probably you know.
That will probably explain.
What is the purpose of you know.
Middleware.
Or where are they actually used.
If a middleware runs.
But never calls next.
How will it affect the request.
It's the same as doing this.
App dot.
Get.
You know.
Slash.
Let's say.
Let's say.
I don't write.
Any.
Rest.send here.
What will happen.
If I.
Go to the.
End point.
What do you think happens.
It's like stuck.
Loading.
Because it's waiting for response.
It's not responding.
## [100:00]
The same thing will happen.
If you know.
If in your middleware.
You don't call next.
Let's say I do this.
Middleware is applied to every route.
And I don't call next.
What will happen is.
Request.
Count++.
But.
Notice.
It's not getting back any data.
Why.
Because.
Control is reaching here.
Count++ is happening.
Next is never getting called.
It can happen here.
Or it can happen in the route handler.
Or the second middleware.
Or it can happen in the route handler.
Until this is called.
Nothing will be returned to the frontend.
So if you don't.
Put next.
What will happen is.
Rest.net send is not called.
And hence the frontend will not see anything.
Same as what happens.
## [100:30]
You know.
If you create an empty.
Where you are not doing something like this.
If you don't send send to the frontend.
Frontend will just remain stuck.
Same thing will happen.
If you define a middleware.
That doesn't call next.
Because if you don't call next.
You also did not.
Early end the request.
You also did not send a rest.send.
Yes.
But you can also create.
You know.
There is also a.
Global error middleware handler.
That we can understand.
But yes.
You can also put that catch.
Can one route make call to another router.
I am assuming you mean router.
And the answer is yes.
That is part of backend to backend communication.
What we are learning right now.
Is frontend to backend communication.
But you know.
Let's.
Push that.
Discussion for later.
## [101:00]
Rate limiter is also a great example.
Of you know.
Where you might want to use.
A middleware.
Projects I have not decided yet.
But we will see.
You know.
I will see.
I am still contemplating.
What projects to put over here.
They are always very ad hoc.
I agree.
I agree.
Any other questions?
Middleware.
There is a very simple video on middleware.
From cohort 2.
That I will try to post.
If you look at that.
If you do not understand anything middleware.
You can probably go through it.
But it is very cartoony.
Some people get works.
But most people have to suggest.
Start writing a few quotes.
What is it used.
And you know.
What is the specific purpose.
Where it is good to use.
A middleware versus not.
## [101:30]
Cool.
Yeah.
I will end it here as well.
Thank you everyone for joining.
I will see you guys on Sunday.
When we continue our discussions on PDAs.
Or program type analysis.
Have a good night.
