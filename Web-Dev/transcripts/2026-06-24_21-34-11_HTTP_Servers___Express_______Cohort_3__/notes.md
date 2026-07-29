# HTTP Servers ( Express ) | [ Cohort 3 ]

## [00:00]
Whether it'll be in Delhi or Bangalore right now, I don't have the answer.
Alrighty, with that, I will share the context for today.
Let me put the slides in the chat.
And I will do a poll before we start, as always.
Today's class is mildly difficult.
There is a video from cohort 2 that hopefully Rookie has added.
Let's see, if I go to app.hundredexpress.com and go to cohort 3 over here.
Do we have week 4 offline already?
Let's see, we do.
And here there's a video on Express and HTTP servers and Postman.
Though this is a good video from cohort 2, it's very slow-paced.
## [00:30]
For the people who get overwhelmed today at some point, you can go to this video and first go through this.
Then maybe come back to, you know, this specific video.
Feel free to drop off from the live class if you get overwhelmed.
This is the context.
A lot of theory today and all that theory hopefully applied to a simple Node.js project by the end.
The Node.js process would use a library called Express.
Now tell me how many of you already know Express, know HTTP servers.
Is this already familiar to you, the things that are written on screen?
Do you already understand this?
Oh wow.
Same only, I guess every class is 60% don't know the thing and 40% do know the thing.
## [01:00]
So why 40% I would strongly suggest.
No time-basting, unless you think there's something here that you, you know, don't understand.
You can directly hop on to this specific assignment.
Which also I would assume, amongst the 40%, the people who have already created full stack applications.
This is a piece of cake should take you less than, you know, 5 minutes to code, maybe 10 minutes.
So feel free to code this and drop off.
For everyone else, for the 60% and maybe a little bit more who have some doubts over here.
Today's class, we will understand about HTTP servers.
Why are we doing this?
Because complete full stack development, whether you're doing back-end development or front-end development, well not front-end exactly, but very close.
## [01:30]
Depends on HTTP servers.
So we need to understand what these are.
Little bit we'll look at, you know, what the protocol looks like.
But more specifically, we are going to look at what are the various requests, various, you know, jargon that you need to know of, if you want to create your own HTTP server.
You might have heard of Express in the Mernstack, I repeat.
The Mernstack has an E in there.
The E stands for Express.
That is something you will be learning today.
You might have also heard of Spring Boot.
If you are from the Java ecosystem, that also does something very similar.
You might have heard of Actix Web.
In the Rust ecosystem does something similar.
## [02:00]
Go has a bunch of them.
I'm forgetting the name now.
I think there is one called the Gorilla Framework.
These are what are called libraries that let you create HTTP servers.
Specifically, the one that we are focusing on is Express because we are writing our code in Node.js.
But, you know, it is a more language agnostic concept.
You can have an HTTP server in Java, in Rust, or in Golang, all right?
Before we start, we'll have some introduction to the HTTP protocol.
Understand what it is.
If you want to understand the protocol from the very basics, then as I said, the video on app.100xf.com covers it fairly well, you know, with real-world examples.
I'm going to cover it in a very, you know, technical fashion.
## [02:30]
Okay, what are HTTP servers?
If you want a more toned-down, child-like, extremely like I'm a five-approach, then you can go to app.100xf.com.
Once we understand this, okay, what are HTTP servers, why you need them?
We'll understand some, you know, jargon you need to know of if you want to build your own HTTP servers or if you want to, you know, use other people's HTTP servers.
You need to understand about domain names and IPs.
Some of you might already know domain names.
This thing over here is what's the domain name of this website.
Here, xladraw.com is the domain name of the website.
We'll understand about IPs, okay?
In the end, every domain name points to an underlying IP.
If tomorrow you want to buy, you know, haqiratsingh.com or, you know, mywebsite.com or,
## [03:00]
myname is push.com, pushportfolio.com.
You will have to buy a domain name.
You will also have to point the domain name to an IP, so we'll understand what these differences are.
We'll understand this thing called the port, which is something you don't worry about when you deploy to production,
but something you should know about.
Methods in HTTP, there are various things that HTTP servers can do.
Methods sort of become important when you want to do different types of things.
The kind of response that an HTTP server returns, status codes, body header, and routes.
These are some, you know, jargon we'll go to.
We'll probably spend an hour doing just this, which means, you know, very theoretical.
Unfortunately, this class is theoretical.
## [03:30]
Maybe next week we can be, you know, completely practical and try to code a mini project,
because this much knowledge is good enough to create, you know, one simple project at the very least.
We'll understand how to install Postman locally.
What is Postman?
Try to code.
Now, these two are assignments.
Let's get to them when we get to them.
Are we clear?
Let's focus on this much without any further ado.
Let's get into the first slide and understand.
Why do you need the HTTP protocol?
What exactly is the HTTP protocol?
Which also goes back to, you know, some 1960s, 1970s, when people had computers.
Computers were invented.
So, you know, let's say there's a computer over here, a big computer over here, a small computer over here.
Some big universities had computers.
Some, you know, government offices had computers.
But no one else, you know, had a computer at their home.
## [04:00]
Most people, you know, started to get computers.
You might have gotten one after 2000s.
But computers sort of became a thing.
You can calculate the sum from 1 to 100 on this thing called a machine.
Universities started to, you know, invent them and keep them.
But there was no way for machines to communicate.
How did we communicate back in the day when there were no mobile phones, when there were no computers?
The booter, to begin with.
We used to send messages via birds.
Then there was, you know, the whole postal system in which you could go post some message or money to your friend.
And your money, your friend would receive it.
So, this is what HTTP servers sort of sought.
Even before HTTP servers, there were a bunch of communication protocols that came into the picture.
## [04:30]
HTTP is just one of them.
But the goal was, okay, making these machines talk to each other.
Right now, you and I are talking.
Video from my webcam is reaching your machine.
So, somehow through some wires, this video on my machine is reaching your machine.
Now, this is not using HTTP protocol.
This is using a different protocol.
But, you know, you visiting Google.com, you going to a website like, let's see.
Sorry about that.
You going to a different website like, you know, Google.com, you going to a website like Facebook.com, if you still go there, you are still communicating with a server.
## [05:00]
You are still sending a request to a server.
The server is responding back with some data.
It doesn't feel like it.
You know, when I go to Facebook.com, it feels like it was my browser.
You know, I'm sure most technical people know this.
What are the complete beginners?
When you go to Facebook.com, when you go to Google.com, you are actually sending a request via the wires that you have, via the router that you have in your house to some machine.
That machine is responding back with some HTML, CSS, and JavaScript, which your browser is rendering over here.
I repeat, whenever you go to any website, you are doing communication.
Your machine, your laptop is communicating.
## [05:30]
What does communicating mean?
It is asking.
When you go to my Facebook.com landing page, I am on Facebook.com slash, and the Facebook server somewhere in the US is returning back.
Yellow, this is the HTML that you need.
How can you confirm this?
How can, how do you know?
Okay, you know, when you are hitting Google.com or Facebook.com, you are hitting an HTTP server.
The answer is by exploring the network tab.
What are we going to do now?
We are going to explore the network tab in our browser.
So, try opening any website, for example, maybe go to Google.com, and with me do a small experiment.
We will discuss this in a little more detail when we go to DevTools.
## [06:00]
Chrome DevTools will probably be an offline video.
Before we go there, go to a website, right-click, click on inspect, click on network, and then refresh the page.
If you are on Chrome, this will work.
If you are on a different browser, then also, most probably.
If you are on Brave or in Edge, you should be fine.
If you are on Safari or something, it should be a little different.
What did I do?
Right-click, inspect, go to the network tab.
Maybe one more time, click on this, you know, clear network log button.
As you can see, it says, clear network log.
What does that mean?
Okay, what are all of these?
These are network requests.
What does a network request mean?
You sending out a network request to a server, server responding back with something.
All of these things that you see over here, some of them that are red,
## [06:30]
some of them that are, you know, not red, are all requests to an HTTP server.
The very first one, if you look at it, the very first one, where am I sending the request?
I am sending it to HTTPS, colon, slash, slash, www.google.com.
And what is the response that I'm getting?
What does the server respond back with?
Server gives me some very big HTML.
And this HTML is what renders this page over here.
So, how is this page rendered?
You send out a request to a Google server.
You ask, if this is you in India, or here, you will send out a request to a server.
The server will respond back with our HTML.
That is the HTML that you see over here and over here.
## [07:00]
The Chrome developer tools, this network tab, as the name suggests, Chrome developer tools.
It is for developers like you and me.
And we can inspect this website.
We can, if you remember from the week one and week two, we can actually read through the
source code of google.com.
We can read through their front-end code.
This is not a security vulnerability.
This is just any website out there.
Any website that you open, you can read through their front-end code.
There are ways to ugly fire it if you're worried about security.
But, long story short, whenever you are seeing a website, this website's code is on your laptop.
That is what is rendering this website.
And hence, you can inspect this code over here.
This code actually came from this very first request.
## [07:30]
And then, there were a bunch of other requests below it, which don't worry about them just
yet.
But, high-level, these are, you know, the other things that this website needs.
For example, this website might need this Google logo.
It might need some extra JavaScript file.
It might need, you know, this image right here, whatever that is.
It might need some fonts from a different server.
So, all of these are requests that go out.
Some of them go out to google.com.
This request went out, ignore this one, this is just a Chrome extension request, but this
one went to google.com, slash something else.
This one went to google.com, slash some very big URL, and so on and so forth.
You send multiple requests when you visit any website.
Let me again post the slides.
I think I forgot to do that.
I did, but let me do that for the people who just joined.
## [08:00]
You will see a bunch of things in the network app.
I'm going to overwhelm you a little bit, but then slowly we will be going through each
and every one of these things that you see in this Chrome developer tool.
Let's do this one more time.
Right-click.
Click on Inspect.
Click on Network over here.
Refresh the page.
And once you refresh the page, you see a bunch of requests.
Go to any one of these requests and try to explore the network app.
Try to explore all of these things you see on the right.
Until now, we discussed just one thing, which is the URL where the request is going out.
But there are a bunch of other things written over here for the developer.
## [08:30]
Chrome developer tools, it helps the developer debug requests.
What is the request that we are debugging?
The request URL.
Where did the request go out to?
The request method.
This is something new.
You might not have heard of it.
We will discuss this today.
The status code.
This is also something new.
The remote address.
As I told you in the beginning of the class, every website actually points to an IP address.
This is what that IP address is for google.com.
The port over here, 443.
Ignore this referrer policy.
Request headers, response headers.
These are all the things that you need to understand before you can start to write some code.
## [09:00]
Let's get on with the slides.
Again, to recap, there are a few extra things here which feel free to ignore for now.
I mean, if you go to the network tab here, you will notice, you know, you're sending out a request.
There's a preview tab also.
There's a response tab also.
Bunch of other tabs.
Ignore all of these.
High level, this preview tab or this response tab is just telling you what the HTTP server responded with.
In our case, the HTTP server responded with some HTML.
So, you can see that response here.
If you want to preview that HTML, you can click on this preview tab.
It will show you, you know, a website very similar to this.
So, you can preview the website here or there's a button over here called preview that you can use to preview it here as well.
## [09:30]
And response is the raw response that the server gave you.
Do we understand high level?
What is an HTTP server?
Why does the, what was the HTTP protocol?
Why was it introduced?
It was introduced so servers can talk to each other.
Any website that you go to today, be it google.com, facebook.com, you are sending a request to an HTTP server.
You can actually confirm that by opening the network tab, clicking on refresh and you will see a bunch of requests that go out.
Some give you HTML data, some give you an SVG which is like an image.
Some will give you some CSS, some will give you some other JavaScript.
But these are all requests that go out to an HTTP server.
Some of them go to facebook.com, some go to facebook.com slash security slash something, so on and so forth.
## [10:00]
There are various requests that are going out.
Every request has a bunch of request parameters.
Shows you the response that the server, you know, responded back with, let's say in this case is some JavaScript.
I know it's very ugly looking JavaScript, but it is still JavaScript.
It lets you see where did you send the request and a bunch of other things that we're going to learn about very soon.
This method of somewhere, someone, which is called the client, a client talking to a server is what's called the request,
response model, another jargon to know of, okay, the request response model is a fundamental communication pattern.
What does communication pattern mean?
You are communicating with the server.
## [10:30]
You are not communicating on your phone.
You are communicating, you know, one machine is communicating to another machine.
It looks something like this.
The machine that is asking for content is called the client.
The machine that is responding back with some content is called the server.
This is one communication pattern.
As I said, HTTP is one way for machines to talk to each other.
But there are various other communication protocols.
For example, WebSockets is a communication protocol.
WebRTC, GRPC are all communication protocols that exist.
That, you know, let machines talk to each other.
You might have heard of this and this.
We'll come to later, you know, what these protocols do, why do they work, how are they different from HTTP.
But in case of HTTP, you send a request, server processes your request, server response back with some response.
## [11:00]
So, let's look at a poll and then we'll proceed to, you know, all the jargon now.
So, it's a lot of theory until, you know, we're able to play with requests a little bit and write some code.
So, do we understand what are request response models and, you know, let's see.
HTTP servers, all right.
90%.
90% is good.
For the 10%, there is a very explain me like I'm 5 approach on app.100xf.com.
You should go there and try to understand this.
## [11:30]
So, for everyone else, let's go to the jargon now.
You saw a bunch of things throughout all the upcoming slides.
We will just try to decode everything that is written over here and what exactly it does in case of HTTP.
If you want to read through the HTTP spec, you know, by spec, I mean, you know, how should someone write HTTP servers from scratch?
How does the HTTP protocol work under the hood?
Then you can go to this, you know, RFC 2616.
It's basically a place where everything is documented.
If you ever join a trading company, you know, this is a common assignment that is given.
Given the spec, create an HTTP server from scratch in C as, you know, an internship project, let's say.
So, if you want to understand the protocol in depth, you can go here.
In our case, we're going to understand the best parts of it, or most specifically, the parts that are needed if you want to create a backend application or a frontend application.
## [12:00]
Domain name and IP being the first one.
Okay, the way to reach a server is through its domain name.
For example, google.com, app.100xf.com, x.com are all domain names that, you know, let you reach a backend server.
And as I said, every domain name under the hood points to an IP.
So, if you're ever visiting google.com, you're not visiting google.com, you're actually visiting some IP address.
Now, what is an IP address is a different question, which we'll get to very soon.
But just to reaffirm, whenever you go to google.com, the way to find the Google server, the way to find where exactly does this Google server exist, is not by, you know, finding google.com.
## [12:30]
It's by finding a specific IP, specifically, this IP right here.
This IP, 142.250.193.228, is sort of an address of this machine that exists over here in Russia, you know, let's say in Canada.
This machine has an address, it's like you have an address, or you have a phone number, right?
If I want to call you, I will call your phone, I will write 9973, whatever, the whole number and call you.
Similarly, the way to reach a machine over here is via its IP address.
And whenever you go to google.com, facebook.com, any website, you're actually visiting the underlying IP address.
## [13:00]
How can you find the IP address of a specific, you know, website?
You can use this ping command that will work in bash, it will most probably not work in a command prompt in Windows.
So if you're in Windows, then you will have to, you can go to replete and run it over there, probably don't do that.
You can run it locally if you have git bash.
So again, I'm repeating Windows people, please install git bash locally, for everyone else, just run ping google.com, let's say, locally.
And it will tell you, you know, an IP address.
Now, this might be different for you.
This has a word which I'm forgetting.
Multicasting, I think this is what's called multicasting, I could be wrong, don't quote me on this.
## [13:30]
Google.com could resolve two different IP addresses for different people based on their location.
So, let's say I'm in Bangalore, it might resolve to a server in Bangalore right now.
For you, it might resolve to a server in, you know, let's say, wherever you are, let's say, in the US.
So it's not necessary you see the same thing and don't be, you know, overwhelmed slash worried if you see a different URL.
That is just a URL that you are getting the Google data from.
This is the URL where I am getting the Google data from.
If you ping a different website, let's say, abut.xf.com, here the most probably all of you should see the same thing because, you know, this runs on a single machine, most probably.
You will see one of two IPs here, most probably you'll just see one.
The same one that I see over here.
In fact, if you go to projects.xf.com, then you will also see the same thing, which tells you, okay, you know, this and this are probably hosted on the same machine.
## [14:00]
As you can see, this IP and this IP is the same, which means, okay, this website and this website are both hosted on the same machine.
Can you do that?
Yes, you can do that.
We will eventually be learning it.
But, you know, our landing page, 100xdevs.com, that points to something else because that is not hosted by us.
That is hosted by Framer, which is, you know, no code tool, which is why this IP is different, but this and this are hosted on the same machine, which is why the IP here and here is the same.
Feel free to ping any website.
This is the easiest check that you can do if you ever want to, you know, see if your internet is working or not or see if your website is up or down.
## [14:30]
If you ping the specific website, if Google doesn't work for you, the first thing you can check is this, okay, is it resolving to an underlying IP?
And if it does resolve to an underlying IP, then, you know, that means your internet is fine, something is probably up with the server over there on the other side.
Cool.
All right.
Sorry, I'm getting distracted with this.
How can I, can you guys not raise your hands, please?
Thank you.
Every two seconds is happening.
And there we go.
You did it again.
And you did it again.
All right.
Just give me one second.
## [15:00]
All right.
Well,
Please don't raise your hands, guys.
Oh, maybe there's a problem.
I could be wrong.
One second, small detour.
Can you guys hear me?
See me well.
Is there a problem?
Are we good to go?
We good to go?
We good to go?
All right.
Cool.
Please stop raising hands, guys.
If anyone raises hands, I have to keep you out.
I do apologize.
It just pops up on the screen and, you know, becomes very hard for me to focus.
## [15:30]
Let me move a few people.
I do apologize.
I will apologize after the class in person as well.
But stop raising your hands.
I'll just kick you out.
Which, oh God, I've turned into a cranky teacher.
But it's just very hard to focus.
All right.
Good to go.
Moving on.
Domain names and IPs is what we were discussing.
Oh God, I lost my train of thought.
Domain names, if you go to google.com, app.xs.com, x.com, every website that you
go to, in the end, under the hood, that request goes to an IP address.
How can you find the IP address of a machine?
You can just ping google.com.
That specific website will give you the IP address.
If you want to play with your friend ever.
If you ever want to be notorious with a friend, there is a place in your machine, specifically
## [16:00]
a file called, slash etc slash hosts.
I repeat, there is a file in your machine, in your friend's machine, if they have Linux.
This will most likely not work on a Windows machine.
Called slash etc slash hosts.
If you go here, you can actually change what google.com points to.
For example, you will see a few entries that I have over here.
If I add a random entry here, 127.0.0.0.0, some random IP address I will put, let's say,
1.2.3.4.
And I put google.com here.
And if I save this file, now if I ping google.com, it points to 1.2.3.4 on my machine.
So basically, this DNS resolution, this domain name resolution happens on your local machine.
## [16:30]
Somewhere, this gets cached, this IP, this domain name gets converted to this IP.
And if you change this locally, I repeat, if you change this,
then you know, on that specific machine, google.com now points to 1.2.3.4,
which basically means if I go to google.com,
I would have expected to see nothing, but I still see google.com.
Why does it still say this?
Let's try a different website.
One, maybe let's give it a better IP to 44 dot, something like this, app.indexdevs.com.
## [17:00]
If I ping app.indexdevs.com, it gives me this random IP.
If I go to app.indexdevs.com, it is now not responding.
But Google has done something that it still points to the right IP.
For me now, this website is down, right?
App.indexdevs.com is down.
Why?
Because I pointed on my local machine, app.indexdevs.com, to a different IP address.
And now when I go to app.indexdevs.com, I am not visiting,
where did it go?
I am not visiting the right server.
I am visiting some random server, which, you know, doesn't know what to do with my request.
## [17:30]
So if you ever want to locally,
if you ever want to locally change the specific domain name points for your friend's machine,
to, you know, let's just, let's say just mess with them.
In fact, you can do more notorious things.
I could actually point this person's app.indexdevs.com to my own server.
I can also buy a server, right?
We will eventually learn about AWS.
I can buy my own server.
And on that person's machine, I can say,
they are for you.
For you, let's say, facebook.com points to the IP address of my machine.
The one that I've, you know, entered in AWS.
## [18:00]
And then when they go to facebook.com,
when they go to facebook.com,
again, here it's not working.
Why is it not working?
Maybe someone knows already.
Why does this not work in a very big website?
Let's see.
It does work on app.indexdevs.com.
Brave.
You think it is cached?
A lot of people are saying cache.
Might be the reason.
Let's try this in postman and go from there.
A lot of people are saying cache.
I don't think it's cloudflare.
I don't think it's cloudflare.
Cache might be the reason.
Let's go to,
actually, it might be the reason 100%.
Let's see.
If I go to postman over here.
## [18:30]
Never mind.
This was a side experiment that I shouldn't have run.
Here works as well.
Does anyone know the answer why that happens?
I have no idea.
And, you know,
happy to discuss this after the class.
But let's see if someone already knows.
Incognito.
I don't think that will change anything.
But let's see.
Oh, you are right.
It was cached.
If I go to facebook.com now,
it stops to work.
Because,
or google.com.
Because I have pointed them to some random IP.
If I point them to my server,
I can rent a server on AWS.
I can point this to my server.
Then when that person goes to facebook.com,
they will see my code.
Whenever they put their email and password,
## [19:00]
I can just steal their email and password.
Just a side experiment.
Don't worry about this.
If you did not, you know.
Learn this.
You will eventually understand this.
When we reach.
Okay, I have another.
This thing to create.
Bounty to create.
Sorry.
Small detour.
I think we need to bring live streaming in-house.
## [19:30]
A lot of people are raising hands.
I don't know.
It's not.
You can't disable that in Zoom.
But you can disable that if you own the whole thing.
All right.
Cool.
That just gets a little expensive.
Cool.
Side track I took.
What did we try to understand?
We tried to understand the difference between domain names and IPs.
Hopefully we understand it.
Okay, every website that you go to under the hood points to an IP address.
For example, here it points to 142.250.182.46.
And this is similar to you storing your friend's number in, you know, your phone.
And whenever your friend.
Whenever you call your friend.
Under the hood, the call goes to, you know, this actual number.
## [20:00]
Don't call this number.
This is my friend.
But whenever I go to my phone.
How do I send out a request?
The way I send out a request when I go to my phone.
Is by calling Raman.
But I don't have to, oh god.
Okay.
Time for a, oh, why is that open?
Close the chat.
How to delete cache memory?
Close the chat.
Sorry about that.
Chat is disabled.
What I was saying was, just like on my phone, I don't, I don't remember my friend's number,
right?
I do remember their name.
So I just go to, I go over here, I search for Ramandeep.
I see Ramandeep.
I call Ramandeep.
But when I call, where does the call go?
The call goes to his exact number, right?
Right?
98722133, whatever that is.
## [20:30]
Similarly, whenever you want to visit a website, it's just more convenient for you to write the
domain name.
Hence, domain names were introduced.
You can simply go to google.com or datatacker.com and under the hood, it still points to an
IP address that looks something like this.
You might have heard of IP addresses.
Generally, if you've gone through a computer networks class, they look something like this.
There are IPv4 addresses, IPv6 addresses.
And whenever you create a server in the future, when we reach the DevOps section and you will
create your own server like this, you will get an IP address and whenever you buy a
domain, I'll show you, you know, we'll learn slash you can Google.
How can you point that IP address, that domain name over to that IP address?
If you ever in the future buy xlator.com and want to deploy it, even today if you
## [21:00]
want to deploy a website, you have to do two things.
Number one, you have to rent a server, let's say from AWS.
This will give you an IP address.
Whenever you start a server on AWS, it will give you an IP address that looks, you know,
let's say something like this.
And once you've done that, then you have to buy a domain.
Let's say from, you know, GoDaddy.
And then let's say the domain name is imkirath.com.
Then you have to point this domain name to this address.
That is how if people all around the world go to imkirath.com, they will reach your server
and, you know, they will see your portfolio website.
So we understand domain names, IP addresses, the difference between them.
How, you know, this analogy hopefully relates well to domain names and IP addresses and how
## [21:30]
can you use them, how they are used currently in a website.
In the future, when we deploy our own website, we will do both of these things.
We will buy a domain name.
We will rent a server which has an IP.
We'll point that to that.
All right.
We understand this well.
Cool.
Next up, we need to understand about ports.
I repeat, we need to understand about ports.
This is, again, a slightly new concept.
And this gets a little confusing.
As I showed you a while back, you know, I was running app.hendex.com and projects.hendex.com
both on the same machine.
I ran this and this.
These two websites are running on the same machine.
Even though they are completely different code bases.
If I go to app.hendex.com right now, if I go to the network tab over here, and I go
## [22:00]
to projects.hendex.com, I go to the network tab over here.
If I look at the very first request on app.hendex.com, what is the server it is pointing to?
212.2.242.58.
This is the server it is pointing to.
If I go to the other website, projects.hendex.com, it points to the same server.
And right next to this, there is something called colon 443.
The same thing appears over here.
This is what is called a port.
A port, even though it sounds like, you know, a physical port on your machine, it isn't
## [22:30]
a physical port.
It is actually a logical port.
What does logical port mean here?
It means it doesn't physically exist.
In networking, ports are logical endpoints used by protocols to identify specific
processes running on a computer, on a server.
I have a single server, which has five processes running right now.
I repeat, I have a single, I have a single server, which runs one, two, three, four, five
processes, let's say.
And I want, here, if you go to google.com colon 3000, you reach this specific, you know,
react server of mine, express server of mine, HTML, CSS server of mine, that gives you the
contents of projects.hendex.com.
## [23:00]
If you go here, you get back the contents of app.hendex.com.
That is the point of this port over here.
So that, on the same domain, you can have multiple processes that it points to.
Now you might say, here, Kirat, you just showed me, that projects.hendex.com goes to port
443.
Projects.hendex.com points to this server, colon 443.
And even app.hendex.com, whenever it opens, points to the same port over here, 443.
So, this diagram is a little wrong.
This diagram says, if you want to run app.hendex.com and projects.hendex.com in the same server,
## [23:30]
they will have different ports, but we just saw, okay, when you go to projects.hendex.com,
it is running on 443.
And whenever this runs, we have, this isn't working right now, but whenever, there you go.
If you go over here, here also you see the same IP address and the same port over here,
which basically tells you, okay, this diagram is not how we have deployed this website and
this website.
This diagram is a little different and that is true.
For projects.hendex.com and app.hendex.com, both of them, something is running on port 443
that catches both of these requests and returns you the appropriate HTML.
## [24:00]
I repeat, agarap projects.hendex.com, if you go, or if you go to app.hendex.com, in both
the cases, you point to this port right here, 443, which points to a single process.
It is not different process.
It points to a single process.
Under the hood, it realizes, kya chha, aap yahan se aaye ho, you have come from app.hendex.com.
So, it takes you to that website.
If it realizes you have come from this domain name, projects.hendex.com, it takes you to
a different website.
That is the whole point of reverse proxies that we eventually get to what are reverse proxies.
But hopefully, you get the idea.
If I want, I could have run app.hendex.com, colon 3000, and have that run one specific website.
## [24:30]
And I could have had app.hendex.com, colon 3001, that runs a different website, colon 3002,
that shows a different website.
How does it work under the hood?
If you go to 3000, it takes you to one Node.js process, or one Next.js server, or one React
application.
If you go to google.com, colon 3002, that goes to a different one.
If you go to google.com 3003, then it goes to a different one, so on and so forth.
So that's the whole point of ports.
Again, projects.hendex.com and ab.hendex.com, either of these don't use this.
They are both running on the same port, specifically port 443.
And, you know, don't confuse that with what is here.
## [25:00]
Here is, you know, when you're running, multiple processes on multiple ports, and each port
wants to a different process.
How can I create multiple processes?
How can I start it on a specific port?
It's a different question.
We'll get to that, you know, in the last link.
But do we understand a single server can run multiple React projects, multiple Node.js process?
Why do you want to do that?
So that you can save on compute, right?
You don't have to buy two servers.
You can just rent a single server on AWS, and, you know, that is enough
for you to, you know, run two websites, three websites, four websites.
How does projects.hendex.com work?
How do ab.hendex.com, that's a different question.
All right.
Ports in the code equal to it.
So we will do small Q&A.
## [25:30]
I don't think I explained this very well either.
Got a little distracted.
So let's look at Q&A for five minutes.
We will go from there.
Recap.
In Java Spring Boot, I'm going.
Am I getting the MAC address?
IP address?
No, that is not the MAC address.
That is still the IP address.
MAC address is a totally different thing, and something you shouldn't share with the world.
Are the Node.js scripts of ab.hendex.com and project.hendex.com run the same port as port 443?
No.
So for ab.hendex.com and project.hendex.com, there is something running on port 443, specifically.
There is something called Nginx that runs on port 443, that forwards the request to the
specific port, or the specific process, based on where the request came from.
## [26:00]
So for that specific website, you know, we are doing something else.
This is called a reverse proxy.
And in that case, the request is not going to either of these processes.
It is going to a first process, which, you know, is running this thing called Nginx,
which forwards the request to the right underlying process.
Recap, recap, recap.
What the assignments for today is, is the last two slides over here.
So if you go to these two slides, these are the assignments.
I'll just recap the port part.
Aaj nahi toh kal, tomorrow you might create multiple websites.
One website might be, you know, projects.hendex.com or, you know, your projects website.
## [26:30]
One might be this, and one might be your landing page.
So on and so forth.
You might create 100 websites.
Ab what do you want?
Will you have to rent one machine over here?
Put the first website here.
Rent one machine over here.
Put the second website here.
Rent one machine over here.
Put the third website here.
No.
That is one thing you can do.
But the better thing to do is,
rent a single machine, which has a single IP.
Let's say, 22.11.44.33.
This is the IP of your single machine.
And whenever someone wants to visit your websites,
## [27:00]
they can go to something like this.
Projects.hendex.com colon 3001.
That will take them to this first process.
Because this first process you can start on port 3001.
Does that mean that there is a physical port?
No.
It is just a logical port.
By logical port we mean.
Okay.
It is just, it isn't a physical thing.
It is just, you know, well, a logical thing.
Which basically means, it has no, there is no physical port on the machine.
You are just starting this process on port 3001.
You are just starting this process, let's say, on port 3002.
You are starting the third process on port 3003.
## [27:30]
So that, people can directly do this.
Forget domain names.
Let's say, you don't have enough money to afford a domain name.
So you can do something like this.
Okay, you know, give your friend a URL like this.
You will start to get this website's code or this website's HTML.
If you give your friend this or your friend goes here,
then they will start to visit this process.
If your friend goes here, then they will start to visit the third process.
Of course, this is very ugly.
And, you know, you shouldn't give your friend this.
You should give your friend something like this.
But, you know, let's say, you don't have a domain name right now.
You can't afford a domain name right now.
So, in that case, you can give your friend this.
Your friend can actually just go to 22.11.44.33.3001.
## [28:00]
That will show your friend the specific website.
What is the purpose of a port?
The purpose of a port is,
that single machine, you did not have to rent multiple machines.
You will run on port this thing.
You will run on port this thing.
You will run on port this thing.
All right.
That is a brief of what ports are.
In the real world, if you ever go to google.com,
if you go to ab.friendxels.com,
you will notice every website runs on the same port,
which is the port 443.
If it doesn't, that means it is bad.
Most websites that you go to today will run on port 443.
When you deploy a website,
## [28:30]
you deploy it on port 443.
If you are not deploying it on port 443,
that's, you know, an ugly pattern or an anti-pattern.
So, generally, when your websites are deployed,
they are all deployed on port 443.
When you are running them locally,
when you are just testing your HTTP server locally,
then you can run it on whatever port you want,
be it 3000, 3001, 3002.
We will get to this again,
when we start to write our final code specifically,
when we start to write our express code,
or we start to write our HTTP server,
we, you know,
get to what these ports are
and how can you start a process on a specific port.
Cool.
Hopefully, that is clear now.
Let me do another poll.
Even though I'm hoping this is clear.
What are ports?
And in the end,
## [29:00]
it's just a single line of code
in your, you know, final listening.
Okay, wait.
90%, 91% is good.
Let's move on to another jargon.
Again, we have a lot to go through
before we can start to code.
The next one is methods.
Now, this is also something very weird.
You don't really need methods.
You don't really need, you know,
ports either.
You will be like,
I am very rich.
I can run everything on a single port.
Or, you can be like,
you know,
I can run everything on a single method.
But methods are good way
to structure your HTTP server.
Ye joe chees are methods.
You use them to structure your requests.
Whenever a user comes to google.com,
what all can he do?
First, though, he's visiting the page.
Then he can search for something random.
## [29:30]
Click on enter.
He sends another request.
Kya iska result kya hai?
He can ask for some data.
Or, he can also change some data.
If I go to twitter.com.
And if I was logged in here,
I could write a post.
What are the general things
that you do on a website?
Jaba website pe jathe toh,
kya chaar cheezen katthe ho.
Have you heard of this term called
crud?
Create, read, update, delete.
These are usually
the four things you do on a website.
If you go to twitter,
you will create a post.
You will delete a post.
You will update a post.
Or you will get all the posts
on your feed, right?
Can we say these are the four set of things
that you do?
## [30:00]
What do you do on gmail?
On gmail, you will
either send an email
that is similar to creating something.
Or you will fetch all the emails.
Or you will delete an email
in your, what do you call it?
Inbox.
Or you will,
well, updating an email
doesn't really make sense.
So you will just do
sending, that is create.
You will do fetching,
that is reading.
You will do deleting,
that is reading.
You will not do an update.
Any other website,
if you think of,
or to-do website,
if you create,
you can either create a to-do.
You can delete a to-do.
You can update a to-do.
## [30:30]
Create a to-do, delete a to-do,
and you can read all your to-dos.
If I open,
you know,
a to-doist-like application,
I have this application locally,
update to-doist,
update to-dos.
What are the general things
I would do on this website,
or in this local application?
I would create a new to-do,
add a task,
you know,
take a class.
I would edit an existing to-do,
update it.
I would delete an existing to-do,
delete it.
I can do other things,
like assign priority to it.
That is also creating something,
right?
I am creating a priority,
or it can also be counted
as updating it.
I am updating this to-do,
to have very high priority,
or very middle priority.
Everything can,
## [31:00]
high level be,
put into these four buckets.
So HTTP server says,
here,
whenever you are hitting my server,
right?
Whenever you are sending a request to,
let's say you create a to-do website,
so to-do.com,
you need to tell me,
are you trying to create something?
Which means,
are you creating a post request?
Whenever you are sending a request
to create something,
you say I am creating a post request.
Whenever you are sending a request
to read something,
you say you are sending a get request.
Whenever you send a request to,
you know,
update something,
then you send a put request.
And whenever you send a request
to create an update,
## [31:30]
delete something,
then you send a delete request.
These are the four methods
that exist in an HTTP protocol.
There are many other methods
that exist.
These are the four popular ones
that you will deal with.
Post request,
get request,
put request,
and delete request
are the four common methods
that we use.
What does a method mean?
When you are sending a request,
please tell me along with it,
is this a get request
or is this a post request
or is this a put request?
Let's try to inspect x.com.
If I go to x.com,
refresh,
and look at the very first request.
Does it say,
request method get?
That is the first thing
## [32:00]
we are trying to understand here.
When you send a request
from your browser,
by default,
you send a get request.
If I look at the second one,
it is a get request.
Third one,
get request,
so on and so forth.
Most of these requests
that you see over here
will be get requests.
But as you saw,
there was a post request
here as well.
Why was this a post request?
Because it is posting
some events of mine.
It is going to
api.x.com
slash,
you know,
client events.json
trying to post some data
on the backend,
trying to put some data
on the backend,
which is why it is a post request.
How can I specify?
Can I write here?
You are a post request.
If I am going to a website,
## [32:30]
how can,
while I am going to that website,
I specify,
is it a post request
or is it a get request?
If I go to x.com,
I cannot.
If you go to a specific website
on a browser,
the very first request
that goes out,
x.com go to requests
that will by default
be a get request.
You cannot write something
like this here,
you know,
post banja
or ya phil you know,
post banja.
And that makes sense
because you are trying
to visit a website,
you are trying to get
some HTML from that website,
which is why
it makes sense
ki ya haan se
jo pahli request sa hai.
The very first request
that goes out from here
or if I go to,
you know,
google.com,
then the very first request
that goes from here,
## [33:00]
the one that went to,
google.com is a get request
because I am trying to get
the HTML from the page.
So ito browser ke kod me lekha haan.
Whenever,
whoever has written
the code of Google Chrome,
they have written
ki when you paste something
here and press enter,
a get request
goes out to a server.
But what are the other
methods that I shared?
Post, put and delete up.
And here maybe
it is a good idea
for you to install
something called postman.
I already have it
but you should install it,
you know,
it will come back
eventually in the slides.
But if you ever want
to send post requests
to a server,
if you ever want
to send put requests
to a server,
there are various ways
to send it.
One of those ways
is using something
like postman.
## [33:30]
Whenever you download
postman eventually,
you will see
it is almost like a browser
but it lets you tweak
everything in the HTTP request.
If you remember,
HTTP requests
have tons of things.
It has, you know,
URL, method,
status code,
remote address,
so on and so forth.
You can tweak all of this
if you go to postman.
And here if you try to
send a request from here,
if I can write
facebook.com here
and I can change
the method from here.
That is the whole point
of postman.
What is postman?
As the name suggests,
it is an application
and why would you need
an application like this?
For testing purposes.
## [34:00]
If you tomorrow
create your own HTTP server,
so for testing purposes,
having an application
like this is useful.
I want to send a post request
to facebook.com,
let me send it.
And that might return you
something,
might not return you something
depending on what logic
is written over here.
A lot of this
will become more clear
when we create
our first HTTP server.
Until this point,
we are just using
HTTP servers
but eventually
we will be creating
our own HTTP servers.
Whenever we do that,
then it will become
a little more clear.
Let me look at Q&A
because I feel
this also is a
slightly harder concept
to digest
before we move on
to responses.
## [34:30]
how does it recognize
I'm coming from
app.xf.com.
You send a referral
in the headers.
We'll come to headers
and you'll understand.
Maybe it's a little bit clearer.
Why don't you increase
the poll time
before I'm submitting
and voting?
Oh, okay.
Because I get an idea
from the first few
there's no point.
Rica, rica, rica, rica.
Can we deploy two websites
on one port?
The answer is no.
Whenever you start,
you cannot run
two processes
on the same port.
You can still deploy
## [35:00]
two websites
on the same port
through various ways
as you saw.
Abhi, if you go to
projects.100xf.com
and app.100xf.com
both of these
actually point
to the same port
on the same machine.
Yet you can see
different code.
So there are ways
to run or return
different websites
but there is still
a single process
running over there.
It's not like
Node.js,
HTTP server Nadia,
HTTP server Nadia
and Java
and I run both of them
on the same port.
They will start
to port conflict.
Only the first one
will be able
to grab the port
but if you want
that single process
can return different things
based on where
the request is coming from.
We'll get there
when we get there.
Alright.
Let me do a quick recap
of methods now.
Until now,
## [35:30]
we have discussed
these things.
After this,
we're supposed
to discuss these things
before we can create
our first HTTP server.
To recap,
we gave some context
initially.
Today we're going
to learn about HTTP servers.
We understood
why HTTP servers,
why do you need them
for communication.
If you want to ever
talk to a different machine
you use HTTP servers.
The request response model,
this is one way
for machines to talk.
There are other ways
like WebSockets,
WebRTC
that we will eventually get to.
We understood about
domain names and IP.
If you ever go to google.com
under the hood
you are going to a specific IP.
Ports.
What were ports?
Here on a single machine
you can run various processes
and ports let you,
whoever is visiting your machine,
whoever is sending a request
to google.com
let's see,
they can visit different processes
based on what port
## [36:00]
they are hitting.
If they are hitting the port 3000
they will go here.
Now this request
is actually hitting the port 443
even though I haven't
explicitly written over here.
But if your request
ever starts with HTTPS
it by default
goes to port 443
which is why
I haven't explicitly written
colon 443.
If I go to google.com
or if I go to google.com
colon 443
it's the same thing
because whenever your URL
starts with HTTPS
the port by default
becomes 443.
whenever your server
receives the request
it will default to
colon 443 as the port
because you started
your URL with HTTPS.
## [36:30]
What does S stand for?
It stands for secure
and similarly if you go to
let's not go there
but you know
the default port of
I'm just writing this
you know
feel free to google this
slash bug me for this later on
but these are some
you know default ports
for various things.
More specifically
if you go to any website
that starts with HTTPS
by default
that goes to port 443
if you go to any website
that starts with HTTP
not HTTPS
HTTP
you're going to
that website
colon 80
now specifically
in case of google
if you go to
HTTP
colon slash
google.com
## [37:00]
it redirects you to
HTTP
s
colon slash
google.com
which is why
even if I'm going to
HTTP over here
you will see
it gets converted
automatically to HTTPS
if that was not happening
if they did not
automatically redirect you
then if I would have
gone to HTTP
the port that it would have
hit would have been
port 80
so these are three
default ports
don't worry about SSH
HTTP
port 3000
if I don't put anything
here it will start to hit
the process on port 80
and why do we need ports
## [37:30]
so that you can run
multiple processes
and on the same machine
the user can hit
different ports
and hit different processes
then we understood
about methods
methods
are used to specify
the type of action
you want to do
KCB website if you go to
any website if you go to
you will either
create something
delete something
update something
or read something
that is what CRUD
stands for
create
read
update
and delete
and if you are
creating something
you should send
a GET request
you don't have to
if you are
a bad developer
of an HTTP server
you can have
very weird routes
where you know
if someone sends
a GET request
you actually update
data
but ideally
if you are trying
## [38:00]
to make a good
HTTP server
whenever a user
is sending a request
to create something
you should expect
that to be a
post request
whenever the user
is sending a request
to read something
you should expect
that to be a GET request
and similarly
update kille put request
and delete kille
delete request
how can I send
a delete request
to facebook.com
as I said
you cannot do it
from the browser
from the browser
if I go to facebook.com
it will by default
send a GET request
but you can download
this software
called postman
and this software
you can pretty much
send a put request
to facebook.com
you can send
a delete request
## [38:30]
to facebook.com
now the facebook code
is written in a way
get, post, put
it doesn't matter
we will still return
you this html
which is why
in case of facebook.com
it doesn't matter
if you go to facebook.com
they are handling
every method
they say
get request
we will still
return you this html
even if you send
us a post request
we will not be
changing any data
on our server
I repeat
facebook.com says
wherever you send
the request
we will return you
this html
even though
you are not
putting any data
or passing any data
or not posting any data
facebook servers
still return you
the html as such
that probably does not
## [39:00]
happen if you go to
app.100xdevs.com
if you send a post request
here
this also turns it
let's go to
100xdevs.com
that probably doesn't
there you go
if you go to
100xdevs.com
and if you try to send
a GET request
over here
you will see
it returns the website
if I go to
100xdevs.com
and send a GET request
I get back
this website
but if I send
a post request
it says
message not found
it says
you are trying
to send a post request
and there is no
post request handler
on this website
which is why
it returns you
some random
that is the purpose
## [39:30]
of methods
methods are used
so that's
in this case
as I said
100xdevs.com
is actually written
by the developers
at framer
and they said
we only handle
GET requests
if you send us
a GET request
we will respond
back with
Hakeel's landing page
if you send us
a post request
we will not
respond back
with anything
we will return
some random
JSON data
cool
do we understand
methods now
and why developers
should use them
again as the developer
it is your responsibility
to make sure
you are putting
the right set of
methods in your
backend code
alright
and of course
we will be writing
this very soon
as well
cool
methods are done
## [40:00]
response
this one is
fairly straightforward
if you go to
any website
as you saw
if I went to
100xdevs.com
what did it respond
back with
it looks like a
javascript object
even though this
is plain text only
but it looks like
a javascript object
it has a key
called error
and a value
which is a very
big object
which has a key
called message
and a value
which is a string
a key called status
a value which is a number
so on and so forth
so it can respond
back with what is
called JSON
JSON is another
jargon that I am
introducing
it stands for
javascript object
notation
it basically means
if this is an
HTTP server
and you are a client
## [40:30]
sending it a request
by a client I mean
you are browser
or you are postman
you send a request
to the server
now it might
respond back
with html
that is exactly
what happens
when you go to
google.com
if you go to
google.com
if I refresh this
what is the response
that I got from
google.com
if I go to
response tag
and go to the top
you will see it
returns me some
html code
now it's a very
long file
which has a bunch
of javascript
but it is still
html that the
server returns you
that is the
response that you
get back
but what is the
response that we
got from the
framer when we
were sending
the wrong method
we got back
JSON data
why do I say
this is JSON
data
because this is
## [41:00]
very similar to
a javascript
object
right
I can be like
where obj
equal to this
and I can say
obj.error
obj.error
is this
object over here
obj.error.message
is this object
over here
so on and so forth
so since this
is plain text
but it looks
like javascript
it is called
javascript object
notation
because if you
take this notation
put it in a
variable
you can just
use that variable
very similar to
a javascript
object
why do servers
usually return this
let's say you
are trying to
fetch all the
to-dos
let's say
you are on
a website
the to-do
website
and you scroll
up a bit
if I go to
linkedin.com
## [41:30]
not locked in
if I go to
linkedin.com
and start
scrolling
as I scroll
more and more
things start to
come up
so as I am
scrolling
I am sending
more http
requests
I am asking
the server
please give me
the next 3
posts
the server
returns the
next 3
posts
then I
solve it
I ask for
the next 3
posts
so on and
so forth
how do you
think these
posts should
be returned
to me
you might
say html
sort of
too
I get why
you might
more html
is coming
so it should
probably return
you html
that is true
but you know
for most websites
what gets
returned is
something like
this
you ask for
## [42:00]
the next 3
to-dos
the next 3
posts
let's say
these are
the next 3
posts
the first
post is
by the
creator
and you know
the description
of the post
is whatever
since this is
linkedin
I got into
google
this is how
and you know
reactions
which is how
many likes
that the user
has
which might
look something
like this
likes
200
so on
and so forth
this is what
the to-do
server responds
back with
it is a
very big
javascript
object that
it returns
it does not
return you
html
and of course
it will have
you know
multiple posts
## [42:30]
in here
so the server
usually responds
back with either
json
or html
it can return
you back
you know
other data
as well
once you get
this json
you know
you can render
it on the
front end
using html
easily
you can convert
this json
over to html
and render
it on the screen
the server
only needs to
return you
this very big
json object
so do we
understand the
responses that
the server
returns
you know
this responses
comes up in
this tag right
here
if you go to
let's say
google.com
and if I click
on inspect
click on the
network tab
and refresh
the responses
tab over here
or even the
preview tab
both of these
will show you
the response
that the server
## [43:00]
gave
if you go to
postman
and try to
send a request
from here
you know
this preview
tab over here
or this raw
tab over here
will also show
you the same
thing
in this case
we are getting
back json
data
if I send
a get request
to 100xf.com
then I get back
html data
if I send a post
request
then I get back
json data
so do we
understand responses
I'm assuming
responses are
thankfully straightforward
more simpler
than the other
things we have
learned today
we'll do a
quick poll
and then we
will proceed
over to status
codes
90%
is good
happy to stay
back after the
call
and as I said
## [43:30]
it's an easier
video that discuss
this as well
already in the
offline section
responses
are done
status codes
are the next
thing
so here
HTTP
protocoling
gives you
a lot of
extra things
and this one
has memes as
well in case
you're interested
in case you
understand these
the HTTP
protocol is
fairly dense
by dense
I mean
they give you
so many
things
you have
methods
where you
can send
get
post
put
delete
patch
options
a lot
of types
of requests
if you think
of it
you don't
really need
this
I can send
a request
to google.com
## [44:00]
from here
and if I want
to send
a post request
I can send
something like
this
if I want
to send
a create
to do
request
I can
simply say
slash
create
to do
and
to do
even
though
this
gives
the HTTP
protocol
some
structure
it makes
it a little
more structured
they can
clearly say
get request
will only
handle
requests
that
put some
data
that
update
some
data
you don't
really need
it
by which I
mean
get request
vop
this did not
exist
only
then also
you can
create a
crud app
the only
thing you
will keep
in mind
when you're
creating a
crud app
then is
when I want
to create
a to do
I will send
the request
here
when I want
to update
a to do
I will
send
the request
here
so
even though
## [44:30]
the HTTP
protocol
gives you
a lot
of these
constructs
it is very
dense
some of
these
constructs
are good
to follow
but not
needed
that is
exactly
what the
meme
at the
end
is
but we
will get
to
what the
meme
is
the status
code
basically
you know
is our
three digit
numbers
returned by
a server
to indicate
the outcome
of a
client's
request
when the user
is sending
the request
to google.com
the request
might break
google.com
might be down
you know
they might be
having an
outage
right now
there might
be a hacker
that brought
the website
down
whatever
the reason
might be
if something
bad has
happened
then it
will not
respond back
with status
code 200
right now
as you can
see what
status code
## [45:00]
do I see
over here
I see
status code
200
over here
this is
something extra
that the server
returns
server is
returning you
all the
HTML
but
it gives
you a
status
code
which
tells you
the request
succeeded
correctly
you are
good to
go
if you
might
remember
as you
can
see
here
there
are
some
requests
that
are
red
now
specifically
in this
case
the server
itself
is
down
I wanted
to find
a request
that returned
a separate
status code
I won't
be able
to
this one
also
the server
is
down
200
200
204
which is
also
good
only
I am
trying
to find
a request
that is
a bad
status
code
over here
I can
## [45:30]
think of
one in
amp.x.com
but before
that let
me take
you through
the slides
the status
code
that a
server
returns
is
whoever
is calling
before
they look
whoever
is calling
your website
whoever wants
some data
whoever is
requesting
some data
they first
look at
this
if everything
is good
then they
render this
but if
something bad
happened
that can
be represented
in this
status code
right here
status code
404
you might
have heard
of 404
error not
## [46:00]
found
404
error on
t-shirts
or something
else
404
is again
a status
code
I have
a list
of them
here
you can
either
have
a 200
series
status
code
which
means
200
which
means
the request
was
successful
204
which
means
the request
was still
successful
let's say
you send
a delete
request
if you're
sending
a request
you don't
want any
data in return
so 204
says
the request
was successful
but there is
no content
to send
back in this
response
you wanted
me to
delete
I have
deleted
that is
what the
200 series
there are
many status
codes
you can
read through
all of them
these are
the important
status
codes
you'll be
dealing with
what is
the goal
of a status
## [46:30]
code
whoever is
sending
the request
this is
the status
code
if you want
to read
100xdevs.com
over to
herkira.classics.co.in
because we wanted
whoever goes to
100xdevs.com
comes over here
so whenever you
were going to
100xdevs.com
in that case
you were getting
back a 300 status
code
and that was
redirecting you
to herkira.classics.co.in
that is what
the 300 series
is usually for
the 400 series
you might have
heard of
you know
404 not found
is usually
you send
## [47:00]
something wrong
to the server
the 400 series
is for
client error
if I try to
go to
app.100xdevs.com
slash admin
let's say
and I don't have
admin access
I should get
back you know
something in the
400 series
you are trying
to access
a route
or you know
a page
that you don't
have access to
so whenever
the client
is sending
some bad data
let's say
I send a request
to create
to do
I send a request
slash create
to do
but you know
with some
errorless data
rather than
giving
I probably
should not
I need to
explain body
first before
I can go here
let's say
I go to
create to do
A by mistake
I have a
typo over here
so in this
## [47:30]
case also
the server
should respond
back with a
400 series
that is not
found
404
not found
if I try
to hit
a route
that does
not exist
let's say
create to do
A by mistake
I have
a typo over here
then the server
should respond
back with
404
again there is
a should
over here
developer
depend
the developer
might send
you 200
only
they might
be like
this is a
typo
I am not
doing
anything
with it
they might
not respond
back with
any data
but they
will give
you a
200
status
code
so this
depends
on the
developer
ideally
the developer
should return
the right
status
codes
if you
have a
typo
you get
back
a 404
if you
got everything
right
you get
a 200
status
code
but you
## [48:00]
know
depends
on the
developer
of the
company
that is
exactly
what
the meme
over here
is
sometimes
the client
asks the
server
for some
data
the server
responds
back with
200
status
code
it says
but the
message
body
has
a field
called
status
code
400
detail
bad
request
this was
actually
there is
a blog post
I couldn't
find out
to link it
someone said
paytm in
the past
used to do
this
whenever you
would hit
paytm apis
for something
they would
always return
back the
200 status
code
even if you
are sending
a bad
request
they would
return
your
status
code
200
and
this
response
right
here
they
would
write
you know
error
true
## [48:30]
or
error
false
they
would
return
back
with
200
status
code
always
even
if
you
went
to
you
know
api.paytm.com
create transaction
let's say
some
thing you try
to do
using the
paytm
API
it
would
return
back
status
200
but
you
have
to
return
you
a
key
that
says
you
know
status
code
400
and
one
day
they
removed
the
error
key
from
here
they
started
to
return
the
right
status
code
whoever
was
using
them
their
APIs
broke
because
you
know
this
wasn't
backward
compatible
what
do
bad
companies
do
they
don't
use
## [49:00]
status
codes
correctly
if
it's
a good
request
or bad
I'm
going to
return
you
200
you
hit
an
endpoint
that
is
api.xyz.com
slash
create
dash
to do
a
ideally
the server
should
respond
back
with
some
bad
code
404
but
the
server
responds
back
with
200
status
code
the
body
that
it
returns
you
has
error
true
message
wrong
endpoint
so
some
companies
do
this
you
## [49:30]
should
use
status
codes
correctly
they
have
sent
the
wrong
request
send
them
the
wrong
status
code
404
you
are
sending
error
should
not
be
specified
in
the
status
code
do
we
understand
status
codes
maybe
one more
thing
I missed
was the
500 series
which basically
means the
server blew
up
if you send
a request
the request
is right
but the
server
wasn't
able to
process
it
the
server
crashed
for some
reason
then you
get a
response
in the
500 series
that is
exactly
what
this
a
meme
it
basically
says
if
you
get
an
error
code
that
starts
with
in
400
## [50:00]
series
it
means
it
is
your
fault
you
have
sent
the
request
to
a
typo
you
are
sending
some
wrong
data
and
if
it
returns
a
500
series
that
means
it's
our
fault
which
means
the
server's
fault
the
server
crashed
for some
reason
do we
understand
what are
status
codes
and
why
you
need
them
can
you
do
without
them
sure
a
company
has
BTM
but it's
a good
idea
to send
the right
status
codes
from
time
all
right
you
understand
status
codes
as
well
lastly
not
last
there's
still
a lot
to
go
body
body
state
forward
whenever
you
are
sending
a
request
to
a
server
you
might
have
to
give
some
data
until
now
we
## [50:30]
were
just
going
to
app.xf.com
or google.com
and inspecting
it
when you go
you are
sending a get
request
you don't
need to
send
some extra
data
you
just
want
Google
please
return
me
everything
but
sometimes
you
might
have
to
send
a
request
which
with
some
data
for
example
whenever
you
create
your
to-do
application
let's
say this
is your
to-do
application
that you
will
create
today
you
will
have
an input
field
here
you
will
have
a
button
over here
that says
create
to-do
and
when
you
click
on
this
button
a
request
will
go
out
to
your
server
whenever
we
create
this
full
stack
application
where
there's
some
front-end
code
and
there's
some
back-end
code
## [51:00]
whenever
we
will
be
writing
this
you
will
send
out
a
request
from
here
from
your
front-end
code
to
your
back-end
code
let's
say
your
back-end
is
hosted
on
api.tudo.com
let's
say
you own
to-do.com
and
you need
to send
it
some
data
along
with
it
right
okay
the
user
wants
to
create
this
to-do
let's
say
the
to-do
was
this
is
the
input
box
let's
say
the
user
wrote
go to
gym
over
here
you
need
to
send
this
data
along
that
is
what
this
body
or
payload
means
in
HTTP
communications
the
body
or
payload
refers
to
the
part
of
HTTP
message
that
contains
the
actual
data
being
sent
to
the
server
sometimes
you
don't
need
to
send
any
data
when
you're
going
to
## [51:30]
google
Google.com
but
if
you're
sending
a
request
put
something
on
the
server
what
will
this
request
look like
it'll
be
a
put
request
to
api.100xf.com
or more
specifically
a post
request
actually
then you need
to also
give it
the
data
this
also
needs
to
go to
the
server
on
postman
the way
to do
this
and this
is
very hard
to
do
inside
the
browser
but
in
postman
as
you can
see
there
is
a
body
section
here
you
send
a
post
request
to
api.
to
do
dot
com
and
in
the
body
you
can
write
description
go to
gym
and why does
## [52:00]
the server
need it
so that
the server
knows
if they want
to delete
a specific
to do
they might
do
something
like
this
if
they
want
to
send
a
delete
request
to
delete
this
specific
to
do
with
id
let's
say
1
what
is
an
id
you
get
to
eventually
and
similarly
if
you
will
send
a
put
request
but
the
body
is
the
important
part
that
I
want
to
tell
the
server
to
do
something
and
this
is
the
data
that
it
needs
to
do
it
how will
it
know
add
this
to
do
or
update
this
## [52:30]
to
do
this
is
the
updated
description
so on
and so forth
that is
what
body
is
whenever you are
inspecting
these
requests
there is a
payload section
that comes
if you are
sending
some
data
if
I
go
to
google.com
you will
not
see
this
payload
section
because
again
I cannot
send
any
payload
I cannot
be
right here
method
post
payload
some
JSON
browser
doesn't let
you do that
at least
here
there are ways
to send
requests
which send
method
and body
but at least
when you are sending
this first
request
you cannot
specify
it
which is why
if you go
over here
you will
see
there is no
payload section
here
but if I
go to
some
request
over here
you can
## [53:00]
see a
payload
section
you can
actually send
a payload
to a
backend
sometimes
you don't
sometimes
you do
based on
what kind
of request
this is
this specific
request
is sending
some data
along with it
this isn't
JSON data
this is
something else
but you can
send basic
JSON data
like this
for a
to-do
like
application
hoping that's
fairly
straightforward
and we don't
need a
poll for
but happy
to do
it
I will
still
move
on
to
the
next
slide
I'm
assuming
this
is
simple
here
just
like
you get
data
from
the
backend
you can
send
some
data
to the
backend
can you
send
HTML
you can
but you
don't
you send
JSON only
or at max
you might send
a string
you might
send something
else
that is what
## [53:30]
this body
over here
is
this is what
the client
sends
and then the
server responds
with a
different body
routes is the
one last thing
we should do
headers let's
ignore for now
and start to
write some code
we can come
back to headers
routes is the
one last thing
we should do
then we should
start some code
can you guess
what route
is
again you don't
need a route
these are all
extra things
very well
structured
what is the
kind of thing
you want to do
what server
you want to do
on
what body
you want to
send along
this is the
status code
that it returns
after it is done
and routes
specifically
what exactly
do you want
## [54:00]
to do
for example
if you go to
abahundixers.com
slash my dash
courses
this is the
route that you
hit to get
your courses
slash is the
route that you
hit to see
the landing page
in the future
there might be
a calendar
route that you
hit to go to
the calendar
so this route
over here tells
you
you want to
visit this
website
I get it
you want
to let's say
visit this
port I get
that but
what do you
want to do
on this
website
and I say
I want to
go to the
calendar route
which hopefully
they return
the calendar
to me
whenever I
go to the
calendar route
over here
when we
create our
to do
application
we will
have you
know
one end
point
that is
## [54:30]
create-to-do
that will
send a post
request
now here is
where I
said
this is
why it's
very
comprehensive
the HTTP
protocol
it says
for example
create-to-do
and method
which in our
case is post
the reason
related to
a to-do
will go to
the slash
to-do
end point
now
if you want
to create
a to-do
you send
a post
request
if you want
to update
a to-do
you send
a put
request
if you want
to delete
a to-do
you send
a delete
request
but the route
remains the
same
that is the
purpose of
this specific
route
variable
over here
in the future
## [55:00]
your to-do
application
might also
have reminders
let's say
if I
don't do
a to-do
until
for 5 minutes
then I
should send
an email
then there
can be
a reminder
this will
handle
all the
reminders
I want
to create
a reminder
for 5 minutes
after a to-do
is due
I want to
delete a reminder
I want to
update a reminder
in the future
your to-do app
might have
user related
information
you can
sign up
you can
sign in
all of that
will happen
on this
user end point
slash user
slash sign in
might let the user
sign in
slash user
sign up
might let the user
sign up
and you know
this route
lets the user
specify
exactly
the method
specifies
the thing that
you're trying
to do
is it
## [55:30]
creating something
is it
updating
something
is it
headers
let's give
that
I think
we've done
too much
theory now
let's write
some code
do we understand
this a little
better now
when you're
sending a request
you give the
URL to the
server
you give the
request method
what kind of
thing you're
doing
you get back
a response
the things
in red
over here
are things
that the
server
returns
you
the things
in green
over here
are the
things
that you
send
to the
server
the remote
address
that gets
resolved
the port
that you're
hitting
headers
we haven't
discussed
feel free to
ignore this
section
completely
with just
this much
information
let's create
## [56:00]
our own
HTTP server
let's
implement
the HTTP
protocol
let's use
a famous
library called
Express
to create
an HTTP
server for
us
can we
create one
from scratch
yes we can
but do we
99.9% of the
times no
we rely on
some very
smart people
who have
written the
Express
repository
and we
use their
code
to create
an HTTP
server
very similar
to yesterday
yesterday we
were using
an external
library called
Commander
to create
CLIs
today we
are going
to use
an external
library called
Express
to create
a simple
HTTP
server
by the
end you
will be
able to
create a
to-do
delete a
to-do
do all
of this
## [56:30]
on your
own
HTTP
server we
are going
to write
the
back-end
for an
HTTP
sorry
to-do
app
we are going
to write
the back-end
of a
to-do
app
today and
you know
once this
is written
there should
be a
video on
fetch
after this
I repeat
there should
be a
video on
fetch
and calls
after this
after which
you can
write the
front-end
for this
as well
so
these
two
will come
as offline
videos
this week
this is
what we are
doing right
now and
if you are
ambitious you
should do
the heavy
assignment as
well which
is you know
the one
right after
oh where it
go I kept
on saying
this did I
forget to
put the
assignments
I did
## [57:00]
could have
sworn there
were assignments
somewhere
there you go
these are the
two assignments
creating an
n-memory to-do
application
creating a
to-do
application that
actually saves
things to a
file system
this is what
we are doing
right now
specifically
we are writing
the back-end
let's
initialize
an empty
node.js
project
we did
this
yesterday
do you
remember
how to
do that
step one
is create
an empty
folder
you can
create it
from your
machine like
this
right click
click on
new folder
click on
right you know
whatever week
for
to-do app
## [57:30]
and go to
this folder
in your
terminal
I am going
to go to
this week
for to-do
app
folder in
my terminal
and I am
going to run
npm
init-y
we discussed
this yesterday
how do you
initialize
a node.js
project locally
you create an
empty folder
you go to
package.json
now let's
open this
in visual
studio code
and go
from there
I open this
in visual
studio code
I am going
to take you
like
maybe a minute
take a minute
and you know
do all the
steps again
what are the
## [58:00]
steps
I created
an empty
folder
I ran
npm
init-y
inside that
empty
folder
to create
an empty
package.json
I opened
that folder
in my
visual
studio
code
45 more
seconds
until then
let me look
at Q&A
if there are
any specific
questions
can we
call it
a day
I want
to
but let's
just finish
this
very simple
less than
10 minutes
it will take
for us to
think of
this
in express
similar to
creating
routes
exactly the
same
flask in
python
is express
in react
it's a
framework
that lets
you create
HTTP
servers
ok we'll
give a
longer
break
3 minute
## [58:30]
break
someone
wants to
go to
the
washroom
can we
do it
replete
you can
for the
people
who don't
have
node.js
locally
go to
replete
even though
by now
you should
hopefully
not
do it
yourself
click on
create
apple
select
node.js
here
and you
know
try to
follow along
from here
once you
open node.js
whatever commands
are run next
whatever commands
are run next
you should run
them in the shell
over here
patch is used
to update
data as well
put and patch
have a very
small difference
which is
patch is just
to update
data
put usually
or technically
is like
create or
update data
if it's not
there then you
create it
and patch
is to
actually patch
the data
or update
the data
alternate
## [59:00]
of post 1
is thunder
client extension
in vs
code
how do I
clear the cache
on my mac
to do IP
experiment
somewhere in
your browser
you can clear
your DNS
it isn't a
mac thing
it is a
browser thing
so you need
to clear it
on your browser
as the name
suggests
http
secure
what is
http
it secures
your application
basically the way
the http
protocol was
written
was this
you send
a request
to a server
it responds
back
but you send
the request
in plain text
if you are
ever sending
## [59:30]
your email
and your
password
to a server
then this
email password
goes in
plain text
so people
can actually
sniff these
packets
I don't know
if you've
tried this
experiment
back in
college
but all
of our
college
websites
were not
on
https
you know
whatever
acad.itr.ac.in
they were
not on this
they were
on http
acad.itr.ac.in
so whenever
users would
go here
and log in
their username
and password
everyone in
the hostel
would sniff
it
and you know
people reuse
passwords
so you know
someone's
password was
I love
what was her
name
Anjali
then you know
and if
they repeated
their password
then you can
go to
## [60:00]
Facebook
and log
into their
Facebook
my friend
used to do
this a lot
his name
was
and you know
he had
everyone's
password
how did
he have
them
because the
academic
website of
ITR was
hosted on
http and
not https
which is why
you should
always make
sure you're
on https
website
whenever you're
putting in
your card
details
whenever you're
putting in
your password
else don't use
that website
and today
thankfully
every website
is on https
only a
dumbo's
website will be
on http
alright
next step is
to bring
in a
external
dependency
yesterday
we used
commander
we have
also used
let's create
an index.js file
we have
also used
you know
this fs
library from
time to
time
yesterday
we used
the commander
library
something like
## [60:30]
this
to require
commander
today we are
going to use
the express
library
and express
is also an
external library
and hence
what do you
need to do
npm install
express
we discussed
yesterday how can
you bring
external dependencies
to your code base
by running the
command npm
install the name
of the dependency
in our case
the dependency
that we're using
is express
and hence
npm install
express
when I run
this what
happens
node modules
folder gets
created
and this
folder has
you know
a bunch
of dependencies
including
express
over here
so it brings
in express
but express
also depends
on a bunch
of packages
## [61:00]
you know
all of these
right here
so all of
them come as
well and you
know you
have a very
bloated
node modules
folder
that is what
the npm
install express
command does
let's go to
their docs
and see
what do they
say when I
go to the
docs of
express
it gives
us a very
basic boilerplate
what does
boilerplate mean
means starter
code to begin
with
let's copy this
code and bring
it to our
code base
let's try to
understand what
this code base
says
now again
in the past
have we used
the fslibrary
yes
## [61:30]
did we use a
function in the
fslibrary
yes we use the
read file function
that would read a
specific file
a.txt
utf8
and the third
argument was a
function
you would you
know log the
data
this code we
understand
we have done
this many times
now we understood
callbacks
whenever the
file is read
this callback
function gets
called
and similarly
in case of
express this
other dependency
that we're using
today it says
create a fresh
app instance of
## [62:00]
express
you can't simply
do things here
on this
express variable
require express
and create a
fresh app variable
on it
define all of
your route
handlers
I repeat
express says
create all of
your route
handlers
if a request
comes on the
slash
end point
that is a
get request
what should
happen
I repeat
what does
this code
do
it reads
the
a.txt file
and whenever
it is read
control reaches
here
you log it
express says
give me all
your routes
and you say
when a request
comes to
slash
whenever a
get request
comes to
the slash
## [62:30]
end point
please run
this code
just how
fs runs
this code
or whatever
is written
inside
this
whenever
this file
is read
app.get
or more
specifically
express
we'll run
this code
whenever an
http request
comes to
the slash
end point
that is a
get request
lastly
we do a
app.listen
port
which port
do you want
to listen on
do you remember
we said you can
run applications
on various ports
you can have
multiple applications
running on the
same machine
we will try
to do that
very soon
we will create
another file
called you know
let's say
index2.js
and here we will
try to listen
on a different
port
we will also
try to listen
## [63:00]
on the same
port and see
if it works
or not
let's try to
run this
locally
let's see
when I run
this code
specifically
if I remove
this
just the
boilerplate code
that I got
from express
what happens
when I run it
how can I run it
node index.js
when I run
node index.js
notice
it does not
exit
this specific
line of code
makes sure
the process
runs
infinitely
why does
the process
need to run
infinitely
because
this is an
http server
when you go
to google.com
or you know
any website
it is hitting
## [63:30]
a process
on a server
what is it
hitting
where does
this request
go
this request
goes to
a process
a node.js
process
that is
infinitely
running over
there
that is
constantly
listening to
co-request
i
co-request
i
if any
request
comes over
here
the node.js
process
needs to
be alive
to be
listening
to it
and that
is exactly
what happens
here
if I go
to postman
and if I
send a request
to
now here
comes another
concept of
localhost
localhost
is another
## [64:00]
domain name
very similar
to google.com
if you ping
localhost
it returns
you this
ip
127.0.0.1
this is just
the ip
of your own
machine
if you ever
want to access
your own
machine
from your
own machine
when I'm
sending a request
from postman
and I want to
send it to
my own
machine
so I can
either write
localhost
or write
the underline
ip
either is fine
when I write
this
and if I
send a get
request
to the
slash
endpoint
what does it
return
it returns
me hello
world over here
so have I
created a website
similar to google
sort of right
I've been able to
create a website
which is an
## [64:30]
http server
if I go to
localhost
colon 3000
in my browser
I also see
hello world
almost have
created a website
right of course
it isn't a very
pretty looking
website
and I've been
able to create
a website
that is running
on port 3000
and when I
send
and I inspect
this
click on the
network tab
refresh
let me do a
hard refresh
let me do a
hard refresh
what does it
say
here you sent
a get request
to localhost
colon 3000
which you know
this is the
ip for it
this is just
another way
to you know
another loopback
ip
127.0.1
or you know
this
## [65:00]
I got back
hello world
over there
so have
we been able
to create
our own
http server
yes sir
how many
routes does
it have
it only has
one route
handler
if I go to
localhost
colon 3000
slash asd
it says
cannot get
asd
it says
there is no
route handler
for asd
but if I add
a route handler
for asd
below it
from the
asd
and run it
then you will
see the asd
endpoint also
returns something
so slowly
## [65:30]
I can start
to create
a more
complex
application
right now
I have to
create a
very simple
application
that does
two things
it has a
route handler
on the
slash route
I repeat
slash route
for the
get method
only if someone
sends you a
get method
on slash
will this
code run
if I send
a post
request
on the same
method
on the same
URL
then of course
it returns
some html
that says
cannot post
slash
if I want
that to run
I can you know
add another
endpoint here
app.post
slash
now if I run
the same code
with a post
handler as well
then I can send
a post request
from here
as well
it returns
hello world
if I want
## [66:00]
I can make
this text a
little bit
more
you know
fancy
hello world
from the
post
endpoint
question is
what is
rec
what is
res
and how
does
calling
res.send
hello world
send it
to the
front end
the front end
we see
hello world
but how
does
calling
res.send
hello world
send it
over here
the answer
is
what were
these
these were
route
handlers
express side
just like
the fs
library
whenever it
is able
to
if I do
const
fs
and do
a fs.read
file
a.txt
function
## [66:30]
error
data
whenever this
file is read
the control
will reach here
and the fs
library will
give you
error and
data
the fs
library will
tell you
was there
an error
while reading
the contents
or was there
no error
and you got
back the
data
these arguments
are provided
to you
by the fs
library
we have used
the fs
library a few
times now
it will
read the
file
and whenever
it is able
to read
the file
let's say
in 2
minutes
it will
call this
function
with some
arguments
and similarly
whenever a
request comes
on the
slash
end point
that is
## [67:00]
a get
request
I'm going
to send
the back
hello world
I'm going
to give
you access
to this
request
and response
object
just like
this library
gives you
access to
error
and data
object
express
gives you
access to
request
and response
object
request
object
as the
name
suggests
will give
you
all
things
related
to the
request
if you
ever
want
to
extract
the
body
let's
say
I was
sending
some
body
along
with it
if
you
want
to
extract
this
body
you
will
find
this
find
that
body
in
this
request
object
over here
if you
ever want
to send
something
back
as a
response
you have
to use
the
functions
on this
REST
object
so what
is this
REST
object used
for
response
object
it is
used
for
responding
back
## [67:30]
if I
want
to
send
some
plain text
data
I
want
to
send
back
hello
world
to
the
client
if
I
the
bold
tag
it
will
make
the
hyder
text
bold
if
I
run
this
now
and
if
I
go
to
the
slash
end
point
you see
hyder
becomes
bold
over here
why
because
the
server
responded
back
with
this
thing
right
here
so
whatever
you
send
in
rest
send
reaches
the
client
what
## [68:00]
if I
I
send it twice
first request
will reach
to the
client
the second
one
will
give
you
cannot
set
the
headers
after
they
send
to
the
client
it
says
you
can
only
send
it
once
so
if
you
do
this
you
try
to
send
to
the
client
more
than
once
it
will
give
you
an
error
so
do
we
understand
this
very
basic boilerplate code of express
how can you create your own HTTP route handlers
that is listening on a specific port you have created an HTTP server
that is listening on this 3000 port
and whenever a request comes to the slash end point
you send back the user
hi there with some bold text in there
## [68:30]
so we understand how can you create your own HTTP
server if you do
the assignment for this week is how can you create a to do application of your own
where the user
you will have four endpoints basically
one for creating to do
deleting to do
updating to do
the fourth one
all the operations
and you will be storing the data
I repeat you will be storing the data in memory
basically
today's
this week's assignment is going to look something like this
let to do's
equal to an mt array
and you know
whenever the user sends a post request to slash
you have to
extract the
to do title from the body
and then you know
do a to do's dot push
whatever that title was
whatever you extracted over here
which I'm not sharing
## [69:00]
you have to figure out
how can you get that from the request
object
you can push it over here
and then you will have another endpoint for you know
deleting it
whenever the user sends a delete endpoint
extract the to do id
and do a
whatever to do's dot splice
now what is splice here
remove it from the to do
remove the to do from here
one more thing you need to do here
is create a random id for the to do
and then don't just push the title
also push the id over here
then you will need a get endpoint that
simply returns the users all the to do's
so basically does something like this
rest.json to do's
is you know just this global object that you have over here
## [69:30]
and you know another endpoint for updating it
all right
that's high level assignment for this week
this is the easy way to do the assignment
is store data in memory
the hard way to do the assignment is
store the data in a file
that will create a foundation for databases
the hard thing to do
the hard assignment to do this week is
okay whenever the request comes here
don't store it in this variable
dump it into a file
maybe call a file called
to do.json
and dump other users to do's
in this to do.json file
and whenever the delete request comes
you delete it from the to do.json file
create your own you know
file-based database
and you know
store all the data in there
for persistence
what do I mean by persistence?
even if the application crashes
## [70:00]
and you start it back
you know to do.json is still there
your data is still persisted
and the third assignment might be
you know
add user logic
to do's is not a global
array anymore
it will look something like this
let users equal to an empty array
and whenever a user comes
you know
they get added over here
and they have their own set of to do's
and another user with id2 comes
they have their own set of to do's
so on and so forth
that's you know
maybe a third thing
that you can try this week
I'll formalize all of this
and put it in a github repo as well
but that's it
that's all we have for today
the only thing we didn't discuss
is headers
I'll put it in the offline video
sort of important
headers are also important
but thankfully
you know we understand
all the other things
which are
I'm surprised 90% understand this
## [70:30]
because this usually is a challenge
but thankfully
this was a challenge
in the last cohort
and we created a bunch of offline videos
which I think most of you won't need
if you understood all of this
you know
that will be a very simple video
but I'll still post them
for reference in case they help you
all right
cool
so we can do some question answering now
let's do question answering
related to the class first
and then you know
and then we can discuss
other random things
at least for the next year
12 minutes
anything related to the class
you did not understand
all right
lots of questions
how to submit assignment
there is no way
to submit an assignment
you don't have to submit an assignment
we actually have a project now
that might let you do it
but for now
just test it locally
run npm and test it locally
## [71:00]
if it works
you know you're good to go
how about implementing a recording feature
that encrypts the video
reducing the upload time
to the platform
upload time is not as much
it's like 3 hours
it's just me being here
having a bad internet right now
which is why
we're not able to upload it
but upload time is already
not very fast
what is the significance
of 443
what is 443 status code
but 443 also
I'm hearing for the first time
you might encounter
if you're blocking
oh sorry
different thing
of course
I was like
why was this familiar
## [71:30]
but doesn't feel familiar
like a status code
the significance of 443 is
some ports are reserved
I repeat
some ports are
reserved is a bad word
it basically means
there are some default ports
the default ports
are something like this
if you are running
an HTTP server
on your machine
you will be running it
by default on port AP
if you're running
an HTTPS server
you will be running it
by default on 443
if you're running an FTP server
if you're running an SSH server
you'll run it by default on 22
you can run it on a different port as well
the problem will be
## [72:00]
you create a very nice website
you deploy it on AWS
you said
it uses HTTP
it uses HTTPS
but I will deploy it on port 3000
I'm a rebel
I don't care if HTTPS is 443 by default
I will deploy it on 3000
the problem is
browsers by default
if you are in a browser
and you send the request
to HTTPS
slash accelerator.com
it will by default
hit your 443 port
I did not give it 443 here explicitly
browser mei khudi bhez diya
kya chha
you did not give me an explicit port
so I will pick up
the default HTTPS port
that is why
if you are ever deploying
## [72:30]
an application on AWS
or wherever in the future
by default
you should deploy it on 443
using HTTPS
so that
they don't have to do this ugly thing
this is your URL
no
you say your URL is this
by default
the port 443 gets hit
that is what the significance
of 443 is
this is hard
good thing is
well I keep saying this
but you know
the next hard thing
would be middle wires
but you know
the best thing is
just 6 lines of code
if you look at it
so we are creating
a more complex application
which you know
you can create as complex
an application as you want
but you know
## [73:00]
this is just 10 lines of code
if you look at it
there's some theory we covered
this 10 lines of code
actually implement that theory
and create your own HTTP server
in the future
you can deploy this somewhere
so that people can hit it
you know
on production
on your website
which is you know
whatever
todo.com
but yeah
alright
I made a Spotify clone
using DOM manipulation
but when I am trying to deploy it
my songs are not loading
because they are not getting fetched
can you please help me sir
where have you deployed it
over here
when you go over here
and right click and inspect
network tab if I refresh
can you see
you are sending a
this is another very common meme
by the way
which is
you know
## [73:30]
someone
someone asks you
where have you deployed your website
and you tell them
hey I have deployed my website here
127.0.0.1.5500
I am assuming
locally when you were testing this
you had deployed this on port
5500
so what did this person do
this person
is running ahead of the class
he said I am very smart
I will run ahead of you
I will create my own Spotify app
they created it
they created an HTTP server
like this
they said I have a route
slash songs
slash
liked space songs
they created a route like this
and you have it
they were returning something
now when they were locally
testing it in the front end
## [74:00]
when they were sending requests locally
they would send it to
127.0.0.1
colon
5500
slash
you know
whatever
like
videos
it would work for them
but when they deployed it on the internet
you have deployed it here
spotify-clone-5
that base.versal.app
you are sending requests to
127.0.0.1
so how will this return you anything
this backend also needs to be deployed somewhere
right
once you deploy this backend
you will return the data
hopefully you get it
hopefully this was the only issue
and you know
how did I debug it
I went over here
you said sir
backend is not returning data
so what did I do
I opened the network tab
refreshed
and saw
## [74:30]
indeed it is not returning the data
but the reason is
okay you are hitting this
what should you hit
you should hit like
api.spotify.clone.com
right
all right
hopefully that's straightforward
I have done the assignment
and made a notion
okay
any questions
I'm not going to type
npx unmesh 10
in my terminal
I know what it does
so I'm not going to
run it locally
I will read through your code first
what is it
what is it called
unmesh 0
I'll read through the code first
before I run anything
from you guys
I don't trust in most of you
you have some very weird code in there
that posts my credentials somewhere
so I can't run an untrusted code
## [75:00]
on my machine
a port is a numerical identifier
you should differentiate
various services or applications
running on a single server
yes
basically
this notion document
accessible http server
in text files
as I said
I have an http server
running on port 3000
I can have another process
in index 2.js
that is running on port 3001
let's say
then I have another process
index 3.js
that is running on port 3002
I can start node index.js
in one terminal
I will open another terminal
and start node index 2.js
I will open another terminal
and start node index 3.js
now on my mac machine
I repeat
on my mac machine
I am running something
on port 3000 also
## [75:30]
I am running something
on port 3001 also
I am running something
on port 3002 also
and why is this good
because you know
on a single url
I can go to
localhost
colon 3000
and you know
I can hit these
three different services
if I go to 3001
it turns me a different service
3002
it turns me a different service
3003
I am not running anything
which is why you know
the server says
I can't find anything
if I go to 3001
or 3002
it says error
why it says
error it says
cannot post slash
because there are no
post endpoints
if I send a get request
it says cannot get slash
## [76:00]
because the code
doesn't do anything
the code looks
something like this
it has a get handle
for slash songs
slash liked songs
so if I go to
slash songs
slash liked songs
cannot get
because this is a
slash songs
slash liked
percentage
20 songs
cannot get
this thing still
what is index 3.js
doing
slash songs
slash liked songs
node index 3.js
locals
on 3000
slash songs
slash liked songs
who is going to
help out your friend
here
what am I missing
mostly it's the space
that I'm missing
if I type like
## [76:30]
dash songs here
then it does work
it says
to this is not defined
which is you know
fine I can send
rest.js on data
empty
if I go
now as you can see
data empty comes
when I had a space
here
it was causing troubles
I'm sure there's an easy
way to fix that as well
if I have a dash here
I can have three different
processes
one running on 3002
one running on 3001
one running on 3000
that's the significance
of force
you have a pretty right
all right
thank you
yeah we'll try our best
to record classes
from super 30
no promises yet
Madina we'll try
how is this approach
## [77:00]
different from CLI
JSON express
JSON
by the way
how's the vadappa
you had today
I do not have a vadappa
where does that come from
and how is this approach
different from CLI
okay
I guess your question is
how is
the CLI that we created
yesterday
different from
the express
that we created today
the answer is CLI
only runs on my machine
but my express code
I can deploy on AWS machine
and anyone can use it
my express code
creates an HTTP server
which anyone in the world
can hit if I deploy it
on an AWS machine
my CLI only
I can run locally
I can share it with
RPV and they can run it
as well
different protocols
CLI is for running it
on your local machine
HTTP server is for
deploying it on the internet
so anyone can run it
## [77:30]
a lot of notion docs
now so
I asked people to create
notion docs
because chat was very
hard to read
and now there are
so many notion docs
you know
we have come full circle
and now I think
chats are more easier to read
because like notion docs
are so hard to
how to practice
JavaScript more
so you can get
solve a lot of
DSA problems
one thing you can do
if you're not comfortable
with the syntax yet
solve a lot of
basic DSA problems
and you know
if you're preparing
for DSA generally
then you know
maybe solve
hard DSA problems
all right
cool
lot of notion docs
let's get to them
really quickly
building a testimonial clone
## [78:00]
for soul hackathon
user can create a space
while doing so
they will provide
a toggle button
and ask if they can
enable support
create a space
what do you mean
create a space
if this toggle is checked
then someone sends
a viewer support button
appears
anyone who wishes
to support
can click on
soul
this idea
can have
certain percentage
of soul
sent to my address
sounds great
this is doable
sounds great
as well
I have completed
about 80%
of web 2 version
but I have a question
regarding implementing
the wall of love
I'm confusing
okay
wall of love
would be
if you know react
it should be
straightforward
I say
okay great
how do you
integrate it
in your own
website
the wall of love
## [78:30]
you can use
an iframe
you can also
create a react
component
and deploy it
to an npm
so other people
see how
testimonials
I'm sure
they have
react component
that you can use
but if that
seems too complicated
for the demo
iframe sounds
like
ask the user
to put an iframe
that will just
show the thing
post methods
can be used
if I go over here
and in the
get request handler
I write
todos.push
something
the developer
can make a get
route to do
post things
ideally
the developer
should make sure
when they have
a post handler
they do a
todos.push
when they have
a get handler
## [79:00]
they only do
a todos.get
or you know
they simply return
the todos
but the developer
can do whatever
they want
they can just say
we don't support
post endpoints
if you want to
create a todo
send a get request
to slash get todo
if you want to
delete a todo
send a get request
to slash get todo
so it depends
on the developer
ideally they should
follow the right
method functionality
does specifying a
port hit another
process in the
same port website
but if you specify
port less than 3000
then respond with
something else
on the same HTML
nothing is running
on 3000
on app.hendexes.com
so if you go to
app.hendexes.com
slash 3000
it will not return
you anything
but yes you can do
## [79:30]
that you know
you can have
something like this
your final server
will have on 3000
running the code
for app.hendexes.com
on 3001
running the code
for projects.hendexes.com
and on 443
run the code
for you know
what something
run the code
for something
that will you know
route the request
to either this guy
or this guy
based on where the
request comes from
so yes you can have
something running on 443
while simultaneously
have the other two
processes running on
## [80:00]
you know
some other ports
over here
let's talk for you
on
off topic
okay these questions
have become
very repetitive
I still try my best
to answer
it will not take
ages
it will just take
a lot of hard work
most people
have lost motivation
it's the perfect
time to sprint
and you know
during high cycles
this is not the best
time to learn
it's the best time
to earn
during this time
it's the best time
to learn
no one
not really
I don't know
if you don't have
a lot of time
then maybe
enough time
you know
you can easily
become the best
developer in any technology
in maybe 3 to 4 months
if you have the time
if you can give
whatever full time
## [80:30]
or part time
20 hours a week
something like that
alright
assignments
I realized
when I run the CLI refresh
and restart my elements
and destroy
that is why you need databases
then it is FS module
correct
you can use FS module
to store it
I've added this thing
and perfect
that looks very good
amazing
let's start this
okay
answer that one
I think this thing
made the CLI
perfect
answer that one
cause shake
I'm currently
developing a website
for my housing society
so you're clicking
the link below
I've included a drone
## [81:00]
video site
to automatically
please
however
I can't the issue
access the website
however the video
takes some time
to load
negatively impact
the experience
okay
so you cannot
one thing you can
do is
have various
qualities of video
and whenever
the users are mobile
start the smaller
quality video
but generally
mobile has
lower quality
networks
which is why
this video
probably isn't
loading for you
so just do
something along
the lines of
if you're
screenishly small
or if you detect
if it's a mobile
there are many
libraries that
lets you do it
there's this
library called
is-mobile
in NPM
that'll return
true if you're
on a mobile
device
then you know
just load
the smaller
video
else load
the high
quality video
the video
that you're
loading right
now
might be
## [81:30]
extremely heavy
for a mobile
device
and mobile
devices don't
need 720p
video
and the video
that you
have is
you know
most probably
have to zoom
with 720p
so create a
smaller version
of it
load that
on the website
go from there
how to answer
that
answer that
it is
possible to
communicate
over the internet
not without
the internet
you need
like a whole
network of
machines
towers
which these guys
have cracked
there's an
network effect
in a product
like this
you need towers
all around
the country
so it's not
an easy problem
to solve
and you know
most probably
a very monopolizing
business
## [82:00]
which it already
is
cool
we'll do it
one more time
please don't
repeat the notion
docs
just put it
once
it'll come
on my
you know
I'll open it
this is the
number of
messages
more than
there should
be
all right
let's start
from the top
I might have
got it wrong
but you said
something
on the length
of a server
and it'll be
22
not 22
could you delve
a bit deeper
into these things
and how
they're
different
from HTTP
also seems
like REPL
is limiting
the number
of free REPLs
probably
so yeah
SSH
stands for
secure shell
if you ever
buy a server
in the future
right
## [82:30]
if tomorrow
you rent a
server on AWS
that server
will have some
public IP
you know
33.44.1102
let's say
and you can
visit
this specific
you know
let's say
you deploy some
website there
then you can
visit that website
by going to
this IP
or you can
attach it to
a domain name
but sometimes
you want to
you know
if this is
your local
Mac machine
IP
this is your
local Mac
machine
you might
want to
secure shell
into the AWS
server
you might
need shell
access on this
AWS server
you might
need to
connect to
the server
so that you
can run
some commands
like ls
pwd
mkdir
node index.js
over here
## [83:00]
not on your
local machine
on this machine
this is where
SSH
the name itself
says secure
shell
you want shell
access to this
machine
you want to
run commands
like ls
pwd
on that machine
this machine
right here
from your
local machine
that is what
SSH
lets you do
and by default
you know
if a machine
has SSH
open
by default
the port 22
on any
AWS machine
is running
the secure shell
protocol
that is different
from the
HTTP protocol
secure shell
protocol
lets you
run commands
on an AWS
machine
like ls
HTTP protocol
is something
completely
it lets
browsers
talk to
the back end
## [83:30]
server
so if you
want a browser
to talk to
this back end
server
this back end
server
will need
to run
an HTTP
process
if you want
a local
Mac machine
cut terminal
to be able
to secure
shell into
the AWS
machine
connect to
the AWS
machine
is when
you will
use
SSH
alrighty
bunch of
docs
some
picture website
twitter page
that says
tech leads
and graphic
designers
remote jobs
and leads
cause the
eldest really
needs a
remote job
for graphic
designer
please help
oh some
platform
for tech
leads
in the
graphic
designer
I have
no idea
never
I mean I'm sure
## [84:00]
designer roles
but no platform
that I know of
to flush
cache on the
machine
someone give
a command
feel free
run it
flush
looks
right
assignment
solution
please upload
week 2
vs code
assignment
questions
are still
unresolved
please
make them
available
also
assignment
sounds
vs code
probably won't
build that
but whatever
the hard
javascript
async
problems
I can
probably
do
we can
also upload
the solution
for the
whole website
if you want
the complete
clone code
I'm assuming
that's what
you mean
building this
for the
hackathon
please refer
this at the
## [84:30]
end of the
class
not part
of web 2
or web 3
upload faster
I know
I want to
do it
I'm just
not bad
intent right
now but I
will go home
tomorrow
so
can we do
slash create
task
in code
you can
do
slash create
task
and so
but while
deploying
what route
should we
give to
the
argument
in code
you can
directly do
this
and so
so
which one
## [85:00]
you can
do that
if you want
you don't
usually do
that
yes
you can
do that
eventually
you'll
reach next
yes
you'll
understand
a little bit
more
but you
can do
that
all right
all right
a bunch of
notion
talks
open
let's
start
from the
top
someone
created
this
looks
decent
whatever
this is
yeah as you can see it's an HTTP right
this is some
whatever
AICTE affiliated
whatever this is
whenever an employee logs in here
soon logs in here
you can sniff
these packets
since this is not secure
## [85:30]
it clearly says over here
and you know the passwords
want to share these please review
wallet with devnets and transactions
custom promises with functionalities
what is that
generate wallet looks good
add a sole wallet
add an ETH wallet
and
what the hell
how does it have
sole in there
a lot of people have told me the same thing
I'm assuming it's devnet
and you know your hardware
this thing
let's see
devnet
## [86:00]
hardcoded the
seed phrase
that makes sense
but why were there transactions
on the mainnet
on this specific
account
sorry
slight detour
have you hardcoded the
no you haven't
see there are a lot of devnet
you know addresses have
like sole in them
what the affinity flag is that
why is this happening
so
what is the owner of this
oh it's a nonse account
## [86:30]
never mind
this is an account
but yeah
it does not exist
that looks right
but why does it
have a transaction
three two years ago
where is this
address being used here
if at all
owner is this
for the token program
close account
alright
where was this
where was I
there you go
there are a lot of devnet
addresses
every one that you create
has some devnet
solnet
maybe they just
I don't know
I have no idea
what that is
devnet sol generally
## [87:00]
had a lot of problems
people just
you know pull out
all the
sol that was in the faucet
so maybe this is a way
to solve it
I never followed
alright let's see this
created your own promise
I like it
that looks much more robust
than the one that I wrote
and yeah it looks good
UI also pretty cool
yeah very cool
so the things that
started to impress me
now is you know
people who can also
design in code
this is like one such
person
Keshav also like
was a similar person
you know
it's a good thing
good skill to have
I think
air coming
## [87:30]
if anyone can code
not everyone can
design
that is where the
novelty comes out
so yeah
what is this
equi sol
empower investment
decentralized secure
trading
alright
how does it work
it looks like a
landing page at the
moment
it does nothing
but yeah
fix it and let me
know
a little unclear
what this does
looks good
bitcoin blockchain
referred towards
the end of the
class
CLI tool
published on
NPM also
on github
the CLI tool
have added
delete
okay cool
back end
these look like
no
are these questions
what is the
back end
these are questions
okay lot of
## [88:00]
questions
okay cool
what is the
back end
that's the first
question
have you heard of
back end development
front end development
whenever you are
back end basically
means you know
in the beginning of
the slides today
what did we say
some very smart
questions here
let me bring this
on the right
in the beginning of
the class
what did we say
to make machines
talk to each
other
HTTP was
introduced
I repeat
in the beginning
of the class
we said
this is how
give me a second
still loading
there you go
this is how
machines are
## [88:30]
talking to each
other and
when you use
this client
server model
which I
discussed in
the next slide
one of these
machines is the
server
one of the
machines is the
client
the server is
what you know
we call the
back end over
here because
this thing is
asking for some
code and the
back end is
responding
this person is
asking for
something the
back end is
responding
one way to
think of a
back end
it means
something else
in real terms
eventually we
will write some
back end codes
you might
understand this
a little bit
better but
what is a
back end
whenever you
are talking
to someone
in the
request response
model then
one of the
people is the
client the
other person
is the
server the
server we
say is
running back
end code
## [89:00]
we say this
server is
running back
end code
whatever you
are running
over here
whatever code
is running
over here
is called
back end
why back
end
well if you
do not
have any
back end
code running
over here
how will
the client
get any
data
the why
back end
answer is
you know
someone has
back end
running
somewhere
you send
them a
request
it responds
back with
some data
that is why
back end
otherwise
machines can't
talk to each
other there are
other ways
for machines
to talk
back ends
or specifically
HTTP back ends
isn't the only
way for machines
to talk
but in this
context
why back end
answer is
whenever you
have any
website
specifically
if you
go to
facebook.com
then this
website
now of course
it doesn't
open because
I have
twitter.com
## [89:30]
I am
fetching all
my data from
somewhere
on the
back end
I am
sending a
request
to the
back end
which responds
back with
some data
all of
these
you know
things that
you see
over here
these posts
come from
a back end
and hence
you know
you need to
create a
back end
server
why not
front end
alone
if you
have
front end
alone
then you
cannot
have
dynamic
data
there are
static
websites
which is
what
you're
saying
front end
alone
if you create
front end
alone
then not
every user
will see
their own
posts
everyone
will see
the same
set
of posts
on twitter
that is
what a
static
website
is
that
does
not
have
a
back end
but if
you want
user
specific
functionality
then you
need to
have
a
back end
that
handles
requests
and
returns
every user
their own
posts
what do we need
## [90:00]
what do we do to hit the big companies
what do you mean hit the big companies
send request to big companies
you can use postman
this is a little bit
if you need to update this
I will refresh
node versus express
what's the real deal
node is a runtime
express is an HTTP server
node is a runtime
express is an HTTP server
similar to
Java is a language
and spring boot
is an HTTP framework
similar to python is a language
and
flask is an HTTP server
rust is a language
actix web is a
## [90:30]
HTTP server
a library that lets you create
HTTP server most specifically
so
this is the equivalent in other languages
a language can do 100 things
an HTTP server can do something specific
these libraries let you create HTTP server
what is express chat
express chat is a framework
it is just a library
very similar to command library
that we saw yesterday
that you know
lets you create an HTTP server
in the beginning of the class
you understood what HTTP servers are
express lets you create them
why express yes
because it just written all of that code for you
why spring boot
why flask
why actix web
because these people have written that code
that you can just bring into your code base
and in less than
five lines of code
## [91:00]
create your own HTTP server
that is the
reason you want to use express
that is why express
this external library
has written a lot of code
that you can use
to you know
be able to
well you know
create HTTP servers in node
static files
files that do not change
that's what static means
right
static files are
files that do not change
if on my server
I create you know
a folder called public
inside which I create
let's say an image
I put an image
inside this folder
that I have created
let's say
this image right here
## [91:30]
and let me name this to
index.png
then I can have my
HTTP server
how do you set
static files in express
serving static
I'm assuming this is what
you want to know about
and it says express.static
alright
static
and you know
I think this should do it
if I write this one line of code
and I create this public folder
now if I run
node index.js
I can
## [92:00]
go to localhost
colon 3000
slash you know
index.png
oh I haven't written
I have
express.static.slash
public
let's do a
cost path
equal to require
path
path.join
domain
public
let's see if that does it
that didn't do it either
let's see
## [92:30]
app.usexpress.static
my bad
if I run this
now here you need to
understand what app.usexpress
feel free to know it for now
but static basically
as you can see now
lets me serve static images
it lets me serve this folder
statically
what is this single line of code
which if you don't understand
it's fine
but the single line of code says
here is your .slash
public folder
all the files in there
serve them statically
that is what
static serving means
basically means
constant files
that is what
static files means
templating engines
you know there are
back in the day
when react was a thing
there are frameworks like
ejs that will let you do
front-end and back-end
directly in express
don't use them
## [93:00]
no one uses them
back in the day
think you can use
a templating engine
to do dynamic front-end
inside express
http method get and post
what is the question there
go to the method slide
google methods in http
get data
post data
error handling is
a whole different thing
in express
very fast to do it
we will discuss eventually
there's something called
global catch
that catches all the errors
generally you can add
try catches through your
code base
go from there
what exactly does this line mean
this is an extra line in express
they did not have to
introduce it
but the developers did
they said
can I play library use
so first thing
you have to do is
initialize an app instance
first thing you have to do
is initialize an app instance
## [93:30]
by calling the express function
this library will return
this library will return
your function by default
you need to call that function
to initialize the instance
of an app
do whatever you want with this
fs library is different
fs said
I am giving you the fs variable
directly
use it as you want
but express library says
I am going to return you a function
then you will call
then you will get access to app
do whatever you want
what is the use case
of middleware
let's reach middleware
I do have a very slow video
on middlewares
from code 2
that will probably explain
what middleware is
## [94:00]
and why you need it
what about this
what exactly this
line of code means
oh what is it
I thought I explained this
but let me go over it
one more time
you sound like the perfect
candidate for super 30
I must say
so this basically means
just like
again it's easier to learn
understand if you
draw a parallel
with this fs library
just like this fs library
lets you run a function
like read file
this express library
lets you create this app instance
and you can run various functions
on it
the one that we are running
is app.get
and this function what it does is
you have a function called
kia with a specific route
I repeat
when you call this function
## [94:30]
with a specific route
any time a request
goes to localhost colon 3000
the control will reach over here
and you will do something
in this case
we are returning back
let's say an empty list
of to the user
but this line of code
basically says
whenever a request
comes via postman
to this http server
on let's say
the specific end point
control will reach over
here
what does control
will reach over here
these lines of code
will start to run
8 will run
line will run
10 will run
and what does
rest.json do
rest stands for response
which means
what are you going to
respond back to
what are you going to
send back to the user
which in our cases
an empty array
that we send back
rec stands for request
log this request variable
## [95:00]
and see what does it
give you anymore
how you can play with
the things that are
present together
all right
oh boy
cool
day 7
node.js
this module was
oh these are notes
these are notes
look good
done
done
pour something
like your home
in the different
rooms that you can
visit
yeah you can see
that
same book
because of the
validation server
which checks
domain
that is perfect
you are right
more specifically
you know the thing
that is running on
the process that is
running is called
reverse proxy
that does this
but yes
you're almost
exactly right here
you know
there's a validation
server
which is usually
## [95:30]
called a reverse
proxy that is doing
you know
what you think
it is doing
done
done
done
with last
week's
DOM project
sounds great
very cool
all right
questions
can we say
changes
or is this
a good starting
point
there is no
what is this
yeah
that looks
decent
I think you
update the design
so it looks
pretty rudimentary
pretty confusing
also
let's see
exam results
score time
warnings
great questions
not too bad
actually
yeah
why is the UI
so
what's the right
word for it
vanilla
you know
## [96:00]
and the answer
could be
I don't know
basically
if you use
any library
today
like style
libraries
like
shatcm
it'll make
the UI
pop much
more than
what you
have right
now
I'm just
curious
for example
you know
why is there
there's an extra
space here
but yeah
you get the idea
it's fine
it's good
now it looks
much better
if I'm being
honest
yeah
this looks
good
same person
or same
person
yeah
this looks
decent
now this is
impressive
maybe it looks
better in light
but it looks
good
I think
who's handling
Apple U
test
anything anyone
is
so I can
do that
oh perfect
love it
you have a
test link
as well
all right
yeah we don't
## [96:30]
need any cohort
branding there
but this is good
start an exam
let's log in
all right
start an exam
oh
yeah it's pretty
good man
take the test
start the exam
oh wow
this is like
pretty good
this looks
pretty weird
slightly weird
when you're
doing this
but it looks
good
wow
animations and
shit
there you go
sir
I think
that calls
for a
fat bounty
## [97:00]
but a good
bounty
I should review
the back end
though
do you have
a back end
hopefully you
do let's
see
if this is
in tell me
this is in
next yes
please
prisma
public source
actions
yeah this is
in next yes
dot n
dot sample
why does it
have
did you just
copy a bunch
of this
why does it
have
oh okay
never mind
you did
not
my bad
it
one log
file
docker
file
package
dot json
and you
are using
at least
radix
maybe you're
using
shad cn
as well
let's see
no you're
## [97:30]
not
oh you
have a
component
dot json
but you
don't have
any
component
do you
no you
don't
so initialize
shad cn
you don't use
it anyway
in the end
that's fine
just curious
all right
this looks
good
so it's
pretty good
yeah let's
do it
let's
merge this
i think this
deserves a
what do you
guys say
i think this
deserves a
$20 bounty
i would say
it deserves a
$20 bounty
let's merge this
it's a good
starting point
for this repository
i should deploy
it though
here the docker
files which
shouldn't be
too difficult
## [98:00]
to do
let's look
at your schema
really quickly
schema
prisma
what happened
here my
hands are
off
what is
happening
here
github has
a bug
refresh
where is it
what was i
looking at
schema
prisma
has a
user
has a
role
worth account
verification
email session
password reset
token exam
question
exam submission
so one good
## [98:30]
thing to add
and you know
maybe you should
if you have
the time is
questions picked
up randomly
like every
question has
a difficulty
level
and you know
these questions
get picked up
randomly by
the exam
model
but this is
cool either
way and it's
a great
starting point
hopefully someone
else can add
that or if
you want
feel free to
i don't think
this holiday
does that
let me add
add a
add a new
table
add a
question
bank
add a new
table
i don't know
if you need
a new table
or even the
questions table
is enough
let the user
## [99:00]
create a
question bank
the
for a test
or for
an exam
then every
exam should
pick
then
when a
user gives
this is like
complicated
schema
wait
they should
get a
random pick
of a few
problems
so the exam
is randomized
we don't want
when the
other person
kills the
exam
tomorrow
they see
the same
set of
problems
right
so like
question
bank
where we
can add
1000
problems
and then
30
30
randomly
come
for
everyone
so there
is less
repetition
over there
## [99:30]
alright
hopefully that was
an interesting
class
congratulations
to one of
that bounty
nice
iterations
it's a very
rudimentary
UI the first
time i saw
it
so it looks
much better
now
and hopefully
we can
there's not
too much
needed from
here
we need to
add
razor
and then we
can go
from there
bunch
of more
docs
all right
guys
assignment
HTTP
server
okay most
of you have
done the
assignment
which is
cool
great you
don't have
to just put
on a github
make it even
better share it
on twitter
and if it is
really good
that will
reach my eye
you have to
share it over
here
let's come
get different
IP address
for different
countries
yes they do
they have
multiple
servers
and you can
have you
## [100:00]
know
various IPs
and various
servers
sorry various
countries
so that you
know you reach
the closest
server in your
own country
if you're in
US you get
to reach
the US server
if you're in
India
you reach the
Singapore server
or the India
server
and go from
there
cool guys
you'll be quiet
I will see you guys
in the next one
bye bye
next week basically
bye bye
