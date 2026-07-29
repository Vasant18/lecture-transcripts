# Real time communication, Distributed computing

## [00:00]
all right let's open chat
hope you all are doing good
how's it going week 17 class is not working week 17 week 18 have already been encrypted
so you might have to basically download brave and install the drm extension there so you
## [00:30]
still face issues let me know but generally yeah the video is from week 17 onwards about
drm encrypted which is why there may be some issues not well stuck in dsa in dev yeah i
think popular question right what to do usually the answer is needs basically whatever you
feel is the right thing to do you should do it for example if a company is coming on campus
to do dsa i don't think companies are coming at all i met a few like random i was basically
talking to my juniors in college and even in iit's things are pretty bad right now from
what i know like placements aren't happening companies are not coming even in good colleges
## [01:00]
so i don't know is that true oh that is true yeah abhishek i would urge you to either install
some version of windows like these projects like officially say if you don't support windows
so you know good idea to my maybe move to like a linux space machine
i talked to like like iit rookie folks and over there they said only two companies came
stripe and one more company which was super surprising so what to do for the next few weeks
the long story short is going to be keep your head down and work um paid for the bull or
## [01:30]
basically there are opportunities that are still there um so i don't say the market is blind
if anything um now the ground is like completely level no one is coming on campus so literally
the opportunities that are out there are for everyone i don't know if people still prefer iits
maybe that's the case but i know remote jobs no one does so so yeah that's the high level
of what is happening right now that i could understand and we are the time to be uh graduating
this year uh yeah i'd be i'd be super sad if i was graduating this year there'd be a lot
of pressure on me um and long story short advice during these times is okay keep your head down
## [02:00]
and work wait for the bull run or more importantly um you know um don't be phased by markets and
whatever job you get just just take it don't worry about the 100k offer right now maybe take
the 20k offer uh until you know all the this bloodbath goes away so that'd be my high level
advice um yeah it's it's not great what's happening um and it's also like super unpredictable right
when the other side happens it's also like super unpredictable games oh so many jobs everyone's
jumping from 10 to 20 to 30 to 50 lpa very quickly those dystopian times also come i think we're
on the other side of the dystopian times the good thing is the market is recovering at least
## [02:30]
the public markets which is like facebook stock google stock netflix stock are recovering very
well um crypto is recovering very well and hopefully in the next six months so these things i've
told us before in master classes that um hiring lags six months which means when everything
was going down still for six months for all hiring now that everything is going back six three four
five months okay when companies see their stock is still up has been up for a while seems stable
hopefully things go well only caveat here is if ai really accelerates software development
we don't need 10 engineers we need five then of course the demand will go down i cannot make
a prediction on whether that will happen or when that will happen i hope that doesn't happen um
## [03:00]
but either i think even if that does happen it opens up more options in ai so so we'll see
the point is like there's no point of any of these conversations because you know all of this
is beyond your control what is in your control is to work and gain as many skills as you can
become a one-person rb i keep saying this can become a one-person army you don't know where
opportunity will open will be a full stack will be a front-end role will be a back-end role
a devops role a machine learning role a web3 role you right now just a lot of people here just want
the first job right so keep your options open keep contributing everywhere and you know try to gain
as many skills as you can eventually at some point hopefully if either the marketer was or you
you know are lucky to get a job or i think the luck part is getting an interview right now
## [03:30]
everything else is your skills so right now yeah it's a little tricky um i hate to say that
that is the case right now but it's fairly obvious to everyone that it is um like if you look at
the last name in the coffin for me was talking to folks at it and understanding k even like the
companies that have come for the last 10 years goldman sachs google uh microsoft are not coming
on campus so that's a big you know red alarm for me things are a little weird at the moment
will recover we will see but that's the gist of today's high level thunder class let's come back
to learning let's spend some time learning something new today um so today we're going to learn some
advanced slightly advanced concepts but again we're going to take things slow so don't worry too much
about it we'll learn a little bit about distributed computing the reason for this is k backpack does use
## [04:00]
this for a specific part of their code as well most big companies use distributed computing in like
some form or fashion if you go to a swiggy website uh there isn't like one server that's running on
one backend that's running there isn't a single database instance that's running there are a bunch
of them they all talk to each other through some form or fashion that is what the high level goal
of this week is going to be system design of a distributed chat system why chat system because
backpack uses chat and as you go deep into an organization most companies i wouldn't say most companies
but a lot of companies would have some part of real-time communication that isn't it what is real-time
communication you will get to but the systems we've built until now follow the client server model very heavily
## [04:30]
if you might remember in our case we have ictp server the client hits the ictp server gets back a response
this is different from how uh real-time systems work how we will see today that's what we're going
to spend our time learning more practically we'll learn about web sockets we'll learn about uh
how backend systems can talk to each other we'll learn about redis and something called pubsub
if we get the time we'll dive a little deeper into redis and understand the other things that
redis provides you redis provides you like a mini database it's called an in-memory database it gives you
uh cues it gives you pubsub it gives you 10 different things so we'll try to cover as many things as we can
but more practically we want to be able to look at the chat system of backpack and understand the chat backend which is
significantly different from the backend we've seen until now it's the high level of this week
## [05:00]
system design of a distributed system understanding what are web sockets understanding redis and
contributing to the chat part of an open source code base which is map pack this is the repository
where we have all the checkpoints for today we'll take things slow and slowly uh you know make our way
up just to do a quick check before we start how many of you already know about web sockets distributed
computing redis do you already know this yes or no and then we will start
okay so majorly no which is great so yeah we'll take things slow and let's try to tackle these
slightly advanced backing concepts this week cool why web sockets very important question why do you
## [05:30]
learn web sockets and why were they introduced in the first place so web sockets has a name for this
it's like it is a socket which basically means it is a connection between a client and a server
the way we have done client server connections until now is i apologize for the white screen my bad
is that you have your browser and you have an http server running somewhere these http servers
we have deployed on localhost as well we have deployed them on aws in various regions as well we have seen
k you can hit this http server through an http request which could be either a get request or a post
request so on and so forth you can also send somebody in here this is one way to talk to a
## [06:00]
backend server there's one problem here when the problem is k the server can never push you events
directly you always have to ask the server for something when this is this does become a problem
when is this not a problem this is not a problem for simple websites we have built up
we have a to do application and we just hit the back and get back our tools
but what if you want to build a real-time to do application which means what if our to do application has a website
it also has a mobile app and the person adds a to do in the mobile app the website should
also see that reflected immediately like this happens on notion this happens on google docs
if you go to google docs you type in one tab you will see your changes another tab if someone types
## [06:30]
from the other side of the world you see those changes being typed in real time so to be able
to communicate or like be able to have events being triggered in real time from the server you need
a better way to communicate with the server more specifically you need a persistent connection with
the server so that the server can keep sending you events okay oh someone added a new to do
oh someone added something a specific line in google docs if the server can push you down these events
you don't have to worry about sending http requests to get back the response there is a persistent
connection that persistent connection always always exists and the server can push you things
why is this useful in the chat system if you are in a chat system on on whatever you call messenger
## [07:00]
slash facebook you type a message you click on send what happens is either an http request
or something else communicates this to an http server okay someone sent a message let's say hi there
let's say your friend has in another part of the world has the same chat window open he should receive this
message how will he receive it you might say we can just pull every one second send an http request
and give me the top 50 messages get back the response so after one second we will ask for
the new list and the new message will come here i would say that is true this is what is called
long polling basically means you send an empty http request bro any changes that you have anytime you
## [07:30]
get a change you push it back to me you can use long polling for this you can also use another standard
that was introduced called server side events which pretty much as the name suggests lets you do what
we want which is lets the server side events lets the server push events onto the client so this these might
feel like optimal approaches i'm sure you understand why they're not okay if i'm pulling every one
second i'm getting back 50 messages every one second and what if there was no change made if there
was no change made we don't really want uh to keep asking the server every one second give me all the
same messages again there is a problem here for this web socket as a protocol was introduced how is
## [08:00]
web socket different from http if this is your http server you send it a request it sends back a response
it is a request response model and if you actually go through computer networks a little bit and
understand how this protocol works under the hood you will see there is a handshake that happens if you might have
read this in computer networks if you go one level below in the osi model yeah how does http work under the hood it works on the
it works on the transport layer it creates a tcp connection and after the request is complete it
closes the pc connection there is no persistent connection between you and the server compared to
if you have a web socket server the whole goal is if this is your browser and this is your web socket
server there is a persistent connection between the two which means the browser at any time can send
## [08:30]
you request the server can also send you something not a request but like some data whatever the server
wants to push down that is the difference between a web socket server and an http server they are both
different protocols slash standards there's some sort of interview question here somewhere is
web socket http and the answer to this is k it is not http but the first request that you send out when
you want to create a web socket connection this is your browser if you want to create a web socket
connection from your browser to any open server the first request that goes out to the browser is
actually an http request only and under the hood then it gets what's called upgraded to a web socket
connection and then you have a persistent connection to the backend but this is like a lot of theoretical
## [09:00]
jargon so let's see this in action and understand what are the use cases and how and where websites are
creating these web socket connections http is great but does not cover few use cases the most important use case it doesn't
cover is the server sending events or server side events what if you want to build a real-time system
what is a real-time system the binance usdt if you go to zero if you go to binance if i go to this
specific page this is like the current price of uh binance the current chart which sort of keeps
updating as you can see this number is updating very quickly this list is updating very quickly this
number which is the current price is updating very quickly what do you think is happening do you
think binance every second is sending out http requests the answer is no it has created a single
## [09:30]
web socket connection to a binance server and the binance server is pushing down events the yellow this
thing has changed yellow the price has changed yellow the chart has changed so all those
events binance is pushing down to the client how can we confirm how do we confirm that http request is
made we used to refresh this and we used to see the request goes out the response comes back similarly
you can also track um web socket events between a client and the server also your software connection
so you will usually see this one if you the website connection is made between the browser and
wss which stands for web socket secure once that is binance dot stream dot binance dot com slash stream
## [10:00]
so this is the end point where they've hosted their web socket server and when i send the request
i don't just get a single response but click on messages you will see i am getting a lot of messages in real time
the depth has changed what is the depth this thing right here you have to you know the price has
changed the chart has changed all these are coming back as messages from the binance server to me
which is how this page is being updated there's a single web socket connection there aren't a thousand
http requests that are going out every second to update this page this is very common in real
time systems what is a real time system where after you open website you are getting a bunch of
changes from the back end a chat application is a basic example of it if you've seen multiplayer
games you have whatever multiplayer flappy word or if you play minecraft with your friend or even if that famous
## [10:30]
fortnight game that people play all of them require the server to give you back the location of other
opponents who hit a gun you know you get that gun going right next to your ear or whatever so all of
these things come back as events on the server it is never you keep asking the server okay bro what is
the current state what is the current state they're all pushed down by the back end server how sometimes
web sockets there are other ways to do it web rtc also like a decent use case here you can actually
create a web rtc connection and web rtc also lets you do data there's a significant difference
there's a slight difference between web sockets and uh you know web rtc is like an interview question
okay when should you use web sockets when you should you use web rtc under the hood they are both trying to
## [11:00]
achieve the same thing if from your browser you create a connection to a web socket server it can
send you back let's say we're considering fortnight here so it will send you back the an area of let's
say oh this person moved here this person moved here this person pressed the gun you can do the
same thing with a web rtc server but like the high level difference the biggest difference is
web rtc uses udb and web socket uses tcp which means here you will definitely get back all the events
here some events might get missed so depending on the use case for example in games a lot of times you
don't worry you need you don't need every movement update of the end user you need some movement
updates even if one movement update gets missed it's fine so whenever you're getting back data at like
## [11:30]
30 fps and you don't really care that if one gets missed it's fine you use web rtc if it is something
like chat if a chat event gets missed that really that's really bad i should see every chat message
that everyone else is sending me then you use web sockets or tc this is a basically an interview
question that me or me not get asked when you should you use web sockets versus web rtc this is the
answer you need all the data definitely web sockets if not web rtc http is not enough for something like
this or even something like this what is this is a chat in whatsapp chat in telegram or even chat in
backpack backpack has a chatting section if some of you might have opened it it may not work for you
## [12:00]
because you're not we're not running all the services locally at the moment but if you're
going to backpack the fourth type here is like a chat this chat requires it to be scalable real
time and the goal through today and tomorrow is going to be how this chat is great and how you
can understand the whole thing and start to make changes inside it and the way this was built was
like super scalable so we'll try to understand how it is super scalable and what are the systems
we need to understand to be able to make like a production worthy real-time system not
necessarily chat you can extend this to other use cases as well http is not enough when you need to
need real-time updates on the back end you could either use server-side events i said there's a
technology that was introduced before web sockets which tried to solve this problem but like didn't really catch enough heat then there is long
## [12:30]
polling you still use http but every one second you send the request okay bro anything you have and
the server doesn't have anything the request sort of stays hung if the server doesn't get anything it
returns back some data with it that's called long polling it's like a very ugly way to do this
and then finally web sockets which is like persistent connection between client and server
unlike http who's like a transient connection send request get back response connection closes that's http
what is web socket persistent connection always open until you explicitly close it
all the data keeps rolling in that's what web sockets let you do and what is the ideal solution
here to build a real-time system it is web sockets question is what are web sockets
web socket is like the official definition web socket is a communication protocol that provides a full
## [13:00]
duplex communication that provides full duplex communication channels over a single long lived
connection hopefully that is self-explanatory what does full duplex mean it means client can send
events server can send events they can do their click send whatever they want over a single long lived
connection so you don't have to create multiple connections you don't have they're not shortly
like an http request they're completely open until you close the tab or you know your wi-fi shuts down
or you basically have to close it you move away from the training page let's say now you don't need the
web sockets anymore but while you're on that training page while you're on that chat system you do need a persistent
connection so the server can keep telling you how it is sort of being transmitted the good question to
ask at this point is okay i understand this part okay this is a website connection how what happens
## [13:30]
on the server how does the server know okay there is an event i need to push to or you know that
a game movement has happened how do you is there a single server single web socket server and then
okay let's say there's a fortnite like game so is there if this is person one's browser this is
person two's browser is there a single web socket server but this guy's connection this has a
connection this pushes the data here and this pushes it down to the other person and vice versa is this
how chat is happening are there multiple backend servers if there are multiple backend servers do they need to
communicate with each other what if there is a fortnite game that three people are playing p1 p2 p3
first person sends his data here and has a persistent connection to this one second
person has a persistent connection to the second web socket server third person let's say has
## [14:00]
persistent connection to the third web socket server if i send my data here how will it reach p3 does
web socket server one need to send it to web socket server three which will then forward it to p3
or is there another architecture that is used here to make this a distributed system it is much
easier to do if you just assume that there is a single web socket server all people are connected to
the same web socket server so data goes here this guy does a for loop it already has the connections to everyone else
sends data to all five this is easy what is hard this single network can't really support more than you
know x number of users so how do you distribute it how do you create a swarm of web socket servers that
different users can connect to different servers yet they can receive events that's where redis comes
## [14:30]
into the picture and that's the second part of what we'll discuss most of the redis part we'll discuss
tomorrow today we'll just try to understand how you can create a web socket server create a simple chat
application using it what is the concept of rooms that sort of you need to be able to understand who you
have to forward this message to and we'll also if we get time uh try to do an assignment from last week that i gave
i don't think a lot of you have done it cool web sockets and node.js is web sockets a node.js
specific concept no it's a protocol http servers can be written in golang can be written in rust
web socket servers can be written in golang node.js rust whatever language you want we are going to write
them in node.js there are a bunch of http servers out there express isn't the only one there is one
## [15:00]
called koa slash cow there is another one that we used when we were creating the open api spec file
i think that was using express under the hood but you get the idea there are a bunch of http servers in
node.js similarly there are a bunch of npm libraries that let you create web socket servers it really depends on which one you want to use
and a popular one some of you might have heard of might be socket.io now socket.io is not exactly
web sockets it is some abstraction on top of web sockets it is mostly good in most cases it gives
you a lot of things out of the box specifically like this concept of room creation if you know you
have multiple people p1 who's in game lobby l1 p2 who's in game lobby l2 and p3 who's in game lobby l1
## [15:30]
as well if you use socket.io this specific um npm library it lets you create rooms very easily what
is a room you have this one and this one are in room l1 this person is in room l2 that way anytime an event
comes to room l1 this guy can in a single sort of line of code forward it to everyone who's in l1
which is like this guy and this guy and then there's another person who's l1 send it to this guy so
socket.io abstracts a lot of this for you it is a good library to usually start with but it isn't
used in production for multiple reasons because if you use a socket.io backend server your client also
needs to talk socket.io and socket.io is not the exactly the web socket protocol it's very close you
## [16:00]
can actually somehow tweak the server so that you can create a normal web socket connection to a socket.io
server but your android your ios these or let's say you have to write like a golang application that
connects to your web socket server they don't really understand socket.io they only understand
the socket they only have clients that are in web socket so what i've got became very popular so
someone wrote a c plus plus socket.io client you know and android socket.client but usually it's not
widely used web socket the protocol is very widely used so if given a choice if an interviewer asks
would you use socket.io for this raw web sockets the answer is raw web sockets why because it's a
protocol that's you know proven and out there and everyone has clients someone has written
## [16:30]
website client implementation on android someone has written website implementation in ios so on and so
forth okay we are going to use one of these libraries today are present natively on the front end so
just like fetch is natively present on the front end your browser understands fetch and uses it to
send out http requests your browser also understands web socket you know it's a browser api that's
available to you to create a connection to the web socket server fetch is used to send a request to
an http server this is used to create a this is the client side code for it this is in the server
side code server side code is different similar to express client side code or this web socket object is
similar to this fetch okay let's look at the code now um the code for this week as i said is at 100x devs
## [17:00]
slash uh week 19 dp repo oh no sorry my bad week 19ws so please try to clone this locally i'll give you
guys two minutes and try to open it in vs code i have it open on webstorm um i'm going to keep it open
on webstorm if you guys don't mind because virtual studio code has backpack right now i don't want to
remove backpack from it so it's very simple code so hopefully the editor does not annoy you guys so
two more minutes please open it in vs code and i'm going to wait for two minutes
open chat if anyone has any questions but who does you do start to clone the project locally
## [17:30]
are there no servers that can do peer-to-peer connections like webrtc for messages
are there no servers what do you mean by servers do you mean protocols generally peer-to-peer is never
done like if you're thinking of being peer-to-peer be using webrtc or any other protocol it will not
scale for a thousand reasons so no one has peer-to-peer even webrtc is sort of tweaked to go through a
server eventually in scalable systems like zoom different between websockets and webhooks doesn't
webhooks also keep sending messages they're like very different things webhook is a websocket your
## [18:00]
server your client you sort of own this code you have a connection to your um websocket server
when you use an external service for example some of you might have heard of razer pay which lets you do
um payments to razer pays usually http server razer pays http server will send a request to your http
server and this is called a webhook why is it used if a payment of yours fails so razer pay is the
person who has connection with banks you know sbi hdfc so on and so forth when people come to my
## [18:30]
website for example to buy a course they actually hit razer pays endpoint okay bro uh whatever i'm
paying thousand rupees which under the hood sort of hits a bank api eventually the bank needs to tell
razer pay this transaction is done and then razer pay needs to tell my backend server whatever
paid x rupees so this razer pay server talking to my http server when you talk across companies
that's what's called a webhook okay you go to razor pay dashboard and say bro hit this backend server
request uh endpoint of mine it's called a webhook okay you are sending a hook to my backend so i can
in my database put someone has bought the course and someone gets access to this course so whenever
## [19:00]
sbi needs to talk to razer pay razer pay needs to talk to me they hit my webhook that protocol that
they're using is still http so this is still an http server request only is happening from one complete
another that's what is a webhook what is a websocket it is a real-time like a different protocol
completely different from uh http cool that's why hello defense hopefully you guys have cloned it there are five
parts let's look at it the first and two sort of go together it's the backend code for a websocket
server and the front-end code for a websocket server if you go to package.json you will see
i have express you don't really need express to create websocket servers you can create it without
it but i have used express as like a way to create a websocket servers using express that way you can
## [19:30]
expose one endpoint for example slash ws endpoint on um to be a websocket server and then whatever you
can have a slash health endpoint slash user slash whatever uh create as another endpoint that's only one
endpoint is um a websocket endpoint and others are standard http endpoints you can also not use express
if you want to create a pure websocket server and then there are the types of both express and ws
standard ts config um only difference is um the root there is dot slash src and the outer there is
dot slash disk everything else is like standard that you get and if you look at index.ts yeah let's
## [20:00]
look at the things that i've imported i've done import express from express import http from http now
this is this is like the native http module that node.js provides you um i don't think we need this either
but the way i've created this code is that um after you do a const app equal to express and have the
port we do a server equal to app.trade server app i don't think you really need this uh i guess we
need it yeah so i think the reason for this is websocket server it expects a native http server here
that i go here look at the options uh let's see yeah there you go the server argument that expects is
## [20:30]
a native http server so we can't just say yellow express this doesn't accept express here which is why i
had to create a native http server in my native http server this is just the module that node just
provides you i think inside the box out of the box as you can see this http module isn't really
part of my package.json so this is like node just provides you out of the box we use this to create
an http server by using simply http.create server i think you don't really need express i think you
can create it without express as well and you know there's a different way to create routes here
like http.get or whatever so you can do that as well i don't need it as i said you don't really
need express i have to read it this way because this is how backpack has done it and just basically
## [21:00]
copy pasted it and try to break it down if you want to build it yourself you actually don't need a lot of
these things you can simply this is enough to create i think uh lastly i've said wss dot on
connection oh i said initialize web socket server this has all the logic similar to all i have to
do if i have to create an http server is const app equal to express or basically this line right here
this under the hood creates an http server has all the logic for it similarly this whoever has written
this library has written all the logic to update the request create the persistent connection so on and
so forth we use this library out of the box the only sort of syntax you need to know is yeah
web socket server so wss stands for the web socket server dot on connection anytime a person connects to you
## [21:30]
the control reaches here someone connected that's what i've logged here and then ws dot on message
anytime someone sends you a message you can whatever put a log here put something in a database do
whatever you want with this information for example in the real world someone would send you either
a chat message or someone would send you their movement if they're playing uh minecraft can this
is where i've moved you receive that data here from here you have to run your logic and do whatever
you want with this data we don't do anything we just send back from the server hello you sent this so
just to show duplex communication just to show client can send you some data server can respond back with some data this
is like five lines of code that you have to write this is enough to write your server side logic
## [22:00]
is this what you will write in the real world no in the real world if you user send you a message
you will have to basically look at who all are you connected to forward the message to a few of
those users so you want to have ws.send you will actually do a you know for iterative all the
users you have all the web socket connections you have and send it to them we will see that when
we reach this part for now very simple web socket server on connection which means anytime
someone is created a socket connection control will reach here what do we do here we log we don't have to
log we can remove this we just log to see actually connections are being made and anytime that user now sends
message that you can send a message once twice ten times hundred times the control will reach here and
then i don't have to do anything here what am i doing i'm responding back to yellow i'm going to respond
## [22:30]
back with hello you sent this i could also be something like okay set interval ws.send hello from
server every one second i could i don't really need a trigger i can simply be like you know every one
second now i'm going to send you some data okay so ws.send can be called anywhere now as long as you have
access to this ws which is the socket connection for that specific user once the control reaches here
this ws variable is the socket connection to that user if another user sends a request a new control
will reach here again a new ws will be available from which you can send back it i think it's
## [23:00]
very straightforward stuff here let me know if not we'll do a poll soon but hopefully this is back
in server logic is straightforward if not we'll do a poll let me know i'll try to marinate it ignore
whatever you're seeing here this is just my id being my id so it's actually just async ws comma rec these
are just types that my id shows similar to this listener that's a type that my id shows don't worry
about that if that's what's confusing you and let's try to run this back in server now the way to do that
as always is oh by the end we do server.listen port which is similar to how we used to do it in like
an express application we used to do an app.listen rather than doing an app.listen the server that
we have created we do a server.listen port why is this cool why you use express so that we can do
## [23:30]
like other things like app.get/health expose like a health check endpoint so on and so forth
cool you don't have to write it just when you can eventually if you hit this endpoint when your server
starts you can also get back like health checks and put other logic here the way to run it go into
one dash simple dash ws dash server and run tsc space dash p this is what will you do convert your
typescript code into javascript code if this doesn't work for you npx tsc dash p should work once you've
done it node disk slash index.js should start this one for 3000 i was already running something here
## [24:00]
but if i move that node disk slash index.js should start your web socket server we haven't yet written
any client side logic we will like that very soon but this is a similar to an http server that has started
straightforward shall we proceed into a poll real quick i think it's straightforward hopefully because
it's very similar to http server so like nothing too fancy here just one more extra thing you get to
you send and receive separately take care very good so now this is in the past when we created http
servers we were able to hit them via postman a mobile app or a browser anywhere right similarly web
## [24:30]
sockets also you can hit from anywhere you want if i go to my browser and search for postwoman this
was someone who created like a funny project called postwoman which was an open source version of postman
uh and this has like a real-time part i think postman also has this like now postman also lets you
create a web socket connection but think of this application which is hopscotch.io now used to be
called postwoman back in the day it gives you a section called real-time which lets you create a
web socket connection similar to how we used to go to postman and send http requests this is just another
client if i click on if i put if you put the right address here which is ws:/local 3000 if i open inspect
## [25:00]
click on the network tab and click on connect here you will see a web socket connection has been created
there are no messages that have been exchanged right now but the connection has been made if i
send a message here let's say the way to do that is it sort of lets you put any random body here and
send you will see i send them i sent a message i also received the message hello you sent this from
the back-end server i can also confirm this here so what is this this is just another client uh for
hitting a web socket server eventually you want to own this application this will be your own chat
application your own game but at least this shows you how can you now it's a generic web socket server
that you've created anyone can talk to it using web socket clients we specifically need to talk to
## [25:30]
using a website so either react application next year's application so we will write a
simple client in javascript that's able to talk to it but like anyone can talk to it it's an open
server that understands the web socket protocol as long as someone has written web socket client
they can talk to it they can send messages they can receive messages what we haven't yet written
any logic here in the real world you'll be like message types if message dot type equal to chat
then only you forward chat messages if it is a message the server does not understand it does nothing
you have to do all of that right now but just the communication bit has been hooked up now let's
look at the client that i've written this is a simple index.html file it's present in 2-simple-ws-client
## [26:00]
um ideally you want to like do it in react the logic will basically be the same you just won't need
won't do like a document or get element by id you would put these things in the state variables all
that jazz uh i think you guys want to do it uh but i want to show like a raw example here so this is
a simple raw example you can copy paste this as such remove the document element by id is put in a state
variable and you should be able to you know create a react application that does exactly the same thing
what do i do in the script section here i initialize this as i said this is available to you
in the browser api itself browser exposes this to you similar to how the browser exposes
fetch to you now you can use fancy technologies like axios that under the hood still uses fetch
but we are just using the raw websocket server here sorry websocket client here we initialize the
## [26:30]
variable we give it the url to our backend server i have defined the message here called send message
it doesn't get called right now don't worry about it and then we say websocket.on message which
means anytime the server sends anything to me append it to the server messages section what do i do
document dot get element by id server messages which is this thing right here dot append child
document dot create mode event dot data this is the data that the server provides you which right now is just a text
type gives you that says something like hello from server and then gives you your own message we just
append that to server messages which is this div right here and after the input box you can put
## [27:00]
whatever random data there and then the button on click calls send a message which is this function
right here does a websocket dot send document dot get element by id input box dot value what is this
whatever is written in the input box will get replaced here how do you do this in react this input box
would actually put things in a state variable and then you would simply do websocket.send that state
variables value that's how you would send this if you're using react you're not using react which is why i have to do all this
document dot get element by id mumbo jumbo okay let's try to open this um in one terminal i have
run node this index.js let that keep running in another terminal go to two dash simple dash websocket
dash client and so what can you do you can actually either open this like this this most probably won't
## [27:30]
work because you can't really create a connection to as you can see that's invalid origins slash host
origin you create a website connection from a url that looks something like this it will give you
errors all right just make it like they might not be able to make it work maybe i don't know
the easier way to do it is if you were running react then you would just run npm run dev and see the
website and local school in 3000 that is fine if you run if you go to local school in something this
will work if you if you use the file protocol here it won't work one hack around this is you can use
the serve library so what you can first the thing that you have to do is npm i-g serve what does this
## [28:00]
do it brings an npm module to your machine what does this npm module do it creates an http server
that serves all the files inside that specific folder in my case this specific folder has just a single file
so if i run serve here it will start an http server automatically and whatever are the files available here for
html available here if i go to this url slash index.html it will give me back that file now
luckily for browsers if your final file is present at some url slash index.html you don't have to
write slash index.html you can simply remove it and press enter it's basically the same thing you
still try to find the index.html file there so i was able to serve this index.html file slightly better
## [28:30]
than going to the file slash user slash so on and so forth some of you might see this refreshing uh
indefinitely the people who do see this please disable um backpack that sort of gives you that problem
and once you do that hopefully you see this client working correctly and if i you can see i send a
message server responds back to the message i append that message to server messages if you look at
the code again i'm just hoping this is straightforward okay what do i say create a web socket connection
when you reach this when i reach this page control reaches here i create a persistent web socket connection
how do i know that is happening click on inspect click on network refresh i can see there's a local
## [29:00]
host 3000 this specific connection is actually uh to my ws_localhost_3000 there are no messages that
have been exchanged right now but if i type something here and click on send what function gets called
send messages gets called button on click send messages what does it do web socket.send the data
inside the input box so i click on send you can see what data went out asd asd whatever what data came
back in hello you sent asd so you have a client that's able to talk to your backend server is this
part clear it's just it's like the big boy stuff actually creating rooms creating an application
## [29:30]
that you know like a real chat application this is hopefully pretty straightforward all right um great
so let's move to three dash room dash logic dash ws server this project now expects you to create an
actual http sorry an actual chat system which means two people can join a room and people in the same
room need to get messages from each other people in different rooms don't get messages so this is your
web socket server and if this is browser one after browser one creates a web socket connection it needs
## [30:00]
to tell through a message that bro i am trying to connect to lobby one or room one whatever logic
you want to put there and the website server needs to store this somewhere in memory that this specific
user v1 whatever their web socket connection is is for room one so that if another person comes from
a different browser and says bro i am also in room one any message assuming these are like chat screens
and you know you have a chat input box here in a button any message that this guy sends
needs to go to this person and vice versa if there's a third person that connects to the same room
then this message needs to be routed to this person as well but if there's a fourth person that says
## [30:30]
i am part of room two there is the position connection any message that any three of these
send should not go here should only be shared between them so we need to write some room logic
here and this is how in the real world if you're joining a not omegle is sort of a smaller use
case of this because omegle is literally just two percent chat yeah video one video user one
user that's an easier use case but if you go to uh fortnite and if you join a specific space there
all of you sort of usually even big companies believe it or not are usually just connected to a single
people from room one connect to ws server one people from room two connect to a different
web socket server and you know that's how these companies a lot of times scale but for us and
even for backpack um we need to maintain logic on the back end server this person belongs to room one
## [31:00]
this person belongs to room two and that way we need to relay information right now we have the
constraint there is a single web socket server that needs to handle everything in the real world a lot
of times companies like fortnite one of the companies that i used to work for in fact the 4cr
companies was a real-time game only and there literally they had 200 web socket servers always running and
whenever a new room was created they would put all users from that room on a single web socket server
and they would just relay information to everyone similarly if a new room was created they would
you know do the same thing when almost all the rooms were taken over only 10 of the rooms were left
they would increase capacity and that's how they would you know sort of work a lot of times companies
## [31:30]
do this as well but for us the constraint is there's a single web socket server start maintaining
room logic there person will tell which room i want to join make sure you're relaying data
between the correct sort of rooms so now our backend logic changes a bit if you look at the backend logic now
what does it say itself after the connection is created user can now user is not sending text messages
anymore user will now send you json okay it will still be text which is why you have to do a json dot
parse here that you convert this text over to uh like a javascript object so that you can do a data
dot type but the thing that you get from web socket connection the thing that we can send is either
strings or like binary data it can't really send json the protocol wasn't written that the protocol
## [32:00]
says i can send string i can string uh binary data but you can javascript object is just a string right
json can always be converted to a string and then you know unwrapped back to an object which is why
most of the most of these node.js web socket servers you will see after the message comes in it is
usually you pass it to an object and now what do i say i feel like a certain shape of my data that i
want my browser to send i say browser can only send two types of messages the messages look something
like this the message will either be type join which means this user is telling which room they want to
join and payload which will be whatever this is the room id i want to join this is one type of message that
## [32:30]
the user can send or the user can send another type of message type message and payload the message that
they want to send for example hybrid i see my web socket server only expects slash understands these
two types of data if you send me anything else if you send me an xbrish you send me non-json data i
will ignore ideally it will not ignore ideally this will sort of if you send a text string here right
now this function will error out and your backend server will die so ideally you should put this inside
your tie cache do all those fancy things right now we're assuming user will either send you this kind of data
or this kind of data first one they will send right after they join the room second one they will send as
## [33:00]
they type and press enter look at the code i pass the message i say if data type is joined which means
the users wanting to join a specific room users of ws id which is like a web socket id which is what as
you can see any time a connection is creating i'm implementing an id and this is web socket number
one this is web socket number two any user that connects are getting is getting a unique id anytime
they're creating a connection i'm saying uh if the type is joined users of ws id which means users of
0 users of 1 users of 2 so on and so forth is equal to this is the room that they want to uh they're part
of right now and this is the web socket connection um for this specific user i sort of cache this in
## [33:30]
in memory object right now you might ask you this looks very bad why are we caching this in memory
objects shouldn't this be stored in a database so the short answer there is no these are as i said
real-time systems what happens if the backend server goes down your all your data you're putting
in an object good question what happens when the backend server goes down is everyone on the client
connects to a new backend server this is how resiliency happens in these web socket systems as i said if
there are 50 servers all people in room one let's say are connected to server number one if server
one crashes for whatever reason all the clients say or like you get like a warning that says
disconnected from the server and then everyone connects to a different server and this new server now has the
users they resend the message that says okay i want to join room one and you sort of redo everything
## [34:00]
from scratch from a new website that's how resiliency works in web socket servers it is like pretty big
companies that i've seen the company i'm talking about is like worth a billion dollars almost until the
time i was there this is how resiliency was done and this is how web socket servers were built
uh join is done now any time a message comes in you say okay room id is users at your room okay i
already know this person is part of this room i get that in a variable the message i get from data.p.message
so the shape that i was expecting the user to send if the type is message they will give me some text message with it
again i'm not doing any validations here i can actually check if this is text you can send some
random operation object this will break my server short we're not worried about that yet
## [34:30]
um and we just extract the message and then what do we do we iterate over all the users object.keys
users since users is not an array it is an object if you if you want to iterate over an object there
are a few ways this is sort of the easiest one okay if you want to iterate over an array it's as simple
as let's say let's not do it here if you want to iterate over an array let's say an array looks
something like this the way to do that is add dot for each x console dot log x as simple as that but
if you want to iterate over every key of an object which means if your object looks something like this
## [35:00]
one uh i am first person
so on and so forth i can't really be like okay for whatever obs dot for each it isn't really an
a function what is the function is we saw add dot for each function what if i could get every key
inside it what what happens if i do an object dot keys of object obj where do object which is a global
function variable that we have access to in javascript dot keys of this specific obj variable it will give me all the
## [35:30]
keys for it one and two and then i can just do a for each on this i that way i know okay inside the
for loop i will get access to one i will get access to two and if i want access to this i can simply do
obj of index and that will give me access to i am the first person in case i need it in case i just
need to iterate over all the keys i can simply convert this object to an array by doing object dot keys
and then iterate over all the keys of that specific object that is what object.keys let you do let's
you do hopefully a lot of you already knew this this is like one way to iterate over objects
is also why people say this like you should not create objects you create arrays because i think this is
slower than you know same object.keys is like a slow function or something like
## [36:00]
some interview question i suddenly remembered anyways getting back on track iterate over every
key for users which means what will you get here in the for each variable you will get the websocket id
because websocket id is how we index this variable and object.keys gives you an array of keys not the
thing on the right here the thing on the left here which is the id of that specific websocket user
if now if i want access to the things on the right what do i do i say users of ws id that way i get access to this
then i simply check if this specific user is part of this global room id then i do this user.ws.sign else basically i do nothing
## [36:30]
and that's how sort of any time a message comes to a room you forward it to all the other people who are
present in that room any questions until this point anything that's not here
repeat all right no questions uh so redis will store key value pair of ws id and room id we will
come to how redis does but redis doesn't store anything at least we backpack grid redis uses this
pub sub so we'll get to we'll get there when we get there all right uh let me do a quick recap of
this second part the server the server is not a simple server anymore server will not be how you give me
message i return your message server now needs to support a more concrete use case a real world use case of creating a chat
system how will the server support that server says anytime a message comes to me it will either be of
## [37:00]
one of two types either the client is trying to tell me this is the room i'm part of in which case this
if clause will run and i will be like users of user id equal to this room this web socket this user is
part of this room and this is their web socket variable this variable right here the socket variable
so that i can in the future send them messages if i need to this is where i send the messages i
iterate over all the users anytime a message comes in i iterate over all the users and only if
a specific user is in the same room as this room id of the person who has sent the message i forward the
message else i don't forward the message so this is a high level of the server logic let's look at
## [37:30]
the client logic it might make things slightly easier for people who did not understand let's go to
three dot room server logic server and yeah let's you guys will have to run install first maybe sorry
i forgot to tell this before hopefully you guys are smart enough to know this now first run install
then run tsc dash b and then node dist index.js should start the backend server as long as you're
not running the backend server already in a different terminal which i was
so this in this folder after you've run what tsc dash b i hope i don't have to repeat any of this
now you guys know how to start backend server at least so node destination.js will start your backend
server let's look at the client logic now 4-room-ws client how will the client logic change client
## [38:00]
needs to send more structured data now they need to send json rather than sending a text and client
first needs to send the join message okay bro this is the room i want to be a part of the way we have
written this is if we expect users to come to the website slash uh question mark room id equal to whatever so
the user will put this in the url bar and that is what will define their room if they say room id
equal to one they will see the lobby of room one and that's where they're chatting if they go to
room id equal to two that's where they go so we have to extract this room id variable from the url
and the way to do that is uh this thing right here so let's go from the top we initialize the
## [38:30]
websocket connection to the backend server this is similar to how we were doing it before
the send message function as you can see changed a bit what was it before it was websocket dot send this
this thing this is what it was before now it has been converted into a more structured
input because that's what the backend expects we said json.stringify type message payload this is
the payload that i want to send this is the send message function and then websocket dot on message
which means whenever the server is giving you a message now i actually parse the data that the
server is giving i say if data type equal to message then uh you put it in that dom variable
## [39:00]
else you don't do anything so right now we're expecting this to be the server to give us back a
json data that's the only difference one more difference is sorry one more difference is okay when the
website loads when websocket on open gets called so this if i try to do what did i have to do when the person joins
i need to send the join request right please join to number two in this case i could do it here
websocket dot send but this will give me an error the websocket connection has not yet been created
because it's going through a network connection is actually created only when the connection is created
can you start sending messages which is why uh i say on open which means when the connection is has
been established the website connection is open then extract the room id from this url bar right here
## [39:30]
how do you do it window.location.search gives you an object i mean this is basically stack workflow copy
paste how do i get query param from url and this is what it returned in the end window.location.search
gives you a bunch of things in this case it gives me nothing if i go here it probably gives me nothing
yeah i'm sure under the hood this does something this will i mean this does something concrete only
like if i go to this website in actuality you will get some url params will basically be something like
a map i'm assuming something like this yeah the user has sent you one room id and then i do url
## [40:00]
params.get room id to get this variable in this room id variable and then i forward it to the backend
circle you could also totally do can i want it to be might have said to be slash room slash one and
this is where you get that url from that id from so it depends on you uh you could also be like any
my website if person comes then put box they put i want to join room one two three and press submit
that is how you might extract room id totally depends on you once you get the room id you send the
first message which is i want to join this specific room these are backend handles and they create that
in-memory object if you remember so if you look at the backend what happens when the user sends the
## [40:30]
join event i put this in an in-memory object right here this is what triggers that and when do we
start it when do we send that message after the web software connection is open now if i the code
below is pretty much the same only the on message implementation has changed the send message in
implementation has changed and i've added a on open callback if when the connection opens send to the
server my room id now let's try to in so in one terminal make sure you're running node
/index.js in another terminal go to for room ws client and try to run serve and this will start your
front end now let's open the network tab let's refresh the page and also send a room id here my
## [41:00]
bad question mark room id equal to whatever one two three now if you look at the website connection
it says room id is null i'm missing something i feel a bounty coming guys i can oh no never mind spoke too soon
so if i go to the website question mark room id equal to one two three the first request automatically
goes out the first message automatically goes out which is this message right here where does this go out
from this logic that i've written right here web socket dot on open get the room id if i log this
here i will see one two three i can actually if you want to go little fancy go to sources here click
## [41:30]
on this go to sources click on question mark room id equal to one two three and put a breakpoint maybe here
inside ws dot on open what will this do if you refresh you will see code stopped here now you can
actually inspect what does this thing give you in case you were curious yeah what do i get in url params
what is window location dot search this is what window location dot search is you don't as you
can see window location is question mark room id equal to one two three new url search params gives
you that in a fancy object i'm assuming if i copy this if i paste this variable here it says okay you
have a url params object whose size is one and if i try to do whatever url params dot get
## [42:00]
some random id it gives me nothing if i do room id here it gives me one two three that is how we
extract the room id here and you can see like the control reached here which means this is working as
expected once that's all connection is created control does reach here and you can put more
breakpoints here if you want to explore more complex code basis how like debugging happens
in the real world okay so go through it click on network let's try to send a message send as you
can see i received that message from the backend server but let me go to another person here in
one two three let's this person sends five messages they reach this other person as well i now have two
tabs which are basically two separate clients in the real world and both of them are in the same room
## [42:30]
which is why message from one server goes to the other and vice versa like a basic chat application
but if a third person joins room one two let's say will message from this user reach the other
places and the answer is no these guys are unaffected by what this guy is sending but if another person
joins one two then this person can send messages here so we have separate rooms separate messages
being relayed amongst them no room is clashing with another room two good questions to ask at this
point question number one if a new person is coming to the room they don't see any of the old messages
how do we fix this here the answer is yeah here is where you can put some start to put data in a
## [43:00]
database and usually when you go to a chat website for the first time the first request that goes out
here is an http request to get the existing messages from the database and you populate them here
and the real-time messages they come by websockets so the real-time messages come by websockets and the
the initial set of messages come by an http request that is why that's how you sort of cover that
use case if a new person joins how will you get all the existing messages they will send an http
request to get back all the existing messages first first question second question that you should
have which is i totally forgot but yeah it might come to me is this clear do we understand how to
create websockets servers uh in the real world the only thing that's left now is how do you distribute them
## [43:30]
is where you know things you get complicated is this particular all right great so the only thing
then left is okay what could we do this is good qd project this is how websockets servers are built
for a really long time because your application will not get more than 20 users but when you reach the
scale of my the company that i used to work for as i said their monthly digital bill was 180k
your stores it's my actual half was for video servers the other i would say one third or one
quarter would be these what are called game servers or real time servers why because they did a very
## [44:00]
nice thing they were like hey bro we don't have time right now we have a lot of money so we will
create thousand small small websockets servers that's what they did at all times on digital ocean they had a
what the
sorry all right they had literally had like
sorry guys there you go game one dot whatever xyz dot com game two dot xyz dot com game three they
had hundreds of servers always they did not even have like record like kubernetes
## [44:30]
they had these hundred servers why because they didn't want to write the logic the difficult
logic of key bro if person there is person in browser one connected to room one person in browser two
uh ipad he's not trusting my machine there we go if there is a person one who's connected to room one
person the fuck okay never mind guys i will just share on excel it all
## [45:00]
p1 who wants to connect to room one and then p2 who wants to connect to room two they the way they did
you know um what do you call this what's the right way to put it the way they made sure okay
this is a good problems statement to know as to why what is the right way to do distributed computing
in this way in this specific use case the way they did it was if person one in room one wants to send
a message to all the other people in room one let's say there's a p3 who's also in room one they said
## [45:30]
they will always need to be on the same server they said they basically you know on the client
sent this room one through an http request to a server which was called the discovery server and
this discovery server would tell them that based on your room id you should connect to game1.dev.com
whatever and what would they send us input they would send room one so this was the first request
that would go out you'll get game1.ws this is your web socket server then this guy will connect to
whatever game one same for this guy whenever game one went down all of these had client logic on the
## [46:00]
client to again hit the discovery server okay bro your connection to tour yeah give me what is the new
service connect to and then this would respond back with whatever game two and then this guy will
connect to game two all the people in that room so they constrained their server okay we will only
every person in one room will always be connected to the same game server what is the problem there
not more than 10 000 people can then be on the same in the same room basically because the server has
limits as to how much messages you can relay so for that you need to distribute the system which
basically means okay person one you don't need the discovery server person one should connect to a
random server he doesn't know he doesn't care there will there should actually be a load balancer in front
## [46:30]
for those of you who don't know basically as the name suggests it balances the node load balancer
knows i have three servers pche all three of these web socket servers what are these web socket
servers they basically have the same logic that we wrote a few minutes ago here in this backend server
so this we deploy on multiple servers s1 s2 s3 you put a load balancer in front these guys
should simply connect ask the load balancer like through the load balancer connect to one of them
and they can connect to different servers this one can connect to this if this person sends a message
to s1 whatever hello world it needs to somehow reach s3 because the other person in the room
## [47:00]
is connected to s3 how will they know if it just iterated over all the users here it wouldn't
know right the web socket that is to send this specific message to because that user doesn't
have a website connection here it needs to somehow forward this message to s3 now s3 has to do the
hard work of sending it here i will tell you a very bad interview experience where someone this was
the most popular system design question that used to ask in that company because this was the challenge
that you're facing and people literally said okay you know what if i convert the web socket object
here to a string and you know put that string in a database so that this person can get that string and
forward that message i mean i hope you guys get this key you can't just you know take this web socket
## [47:30]
and connect object and shove it in a database and other person can pick it up this has the net this
is a real connection between this server and this client you can't really you know put that connection
in a database and then forward it here that's an in-memory object here in-memory object here they
have created connection so this needs to be a better way to sort of do relay messages between them
and you have it there are a few approaches the one that backpack takes which i only wrote
because i saw this in my previous company and this is how they do things we could do totally this you could
have multiple servers or just have you know assume that there will be a single server the other thing you
can do is we will always have a single server so for that your logic this logic works this logic you
know we put different people in different rooms and just forward messages the right places but that
## [48:00]
does not work if you have you know a lot of load you need to scale up so when you need to scale up the
way you've affected it the way i think is the right way to do it and you can scale to like a million
messages per second something that some sort of a metric is through something called pub subs what is
the downside of using a pub sub or you know
Thank you.
## [48:30]
...not putting everything on the same server, latency will increase, because as I said,
## [49:00]
this message needs to go through this server, which in our case happened through a pubsub.
Okay, this message will reach here, then get broadcasted to this server, and then this
server will put the data, send the data back to this specific user.
What is the downside of using a pubsub to scale your WebSocket server field?
The downside is the latency of the message will increase, because earlier message went
from here, to here, to here, now it will go from here, to here, to here, to here, and
then back here.
You add three more steps, of course, the latency will increase.
## [49:30]
Okay?
So this is the final approach, the way we use it, what is a pubsub to begin with?
As the name suggests, it says publish, subscribe, basically means, you can think of it as a new
server, new type of server, we've understood HTTP, we've understood WebSocket, pubsub is
a new sort of a server, that gives you one functionality.
Okay, anyone can come and tell me, okay, this is a topic, for example, room one, and I'm
interested in room one, anyone can subscribe to this topic, and then anyone can publish
to this topic, bro, room one me, send, hello world.
And whoever has subscribed to this topic, I will forward this message to them.
## [50:00]
So you could think of, okay, why did we need a WebSocket server?
Remove the WebSocket server, just use a pubsub.
Let the end user put a message in a pubsub.
This user will be like, I'm subscribed to room one.
This will be like, I'm subscribed to room one.
And the pubsub can only do this.
Sure.
But like you, pubsubs is not something one you should expose to the client.
It is usually the thing that is used for your backend servers to talk to each other.
Two, I'm not even sure if you know, you can, this might be wrong, but I don't think you,
the popular pubsubs, for example, Redis or Kafka, you can't, your browser can't really
talk to them directly.
## [50:30]
For example, your browser can't really talk to them directly.
For example, your browser can't really talk to a database directly, right.
Why don't we store directly the data in a database?
The answer is, one authentication, two, your browser doesn't understand SQL.
Somehow you might be able to, for a browser to be able to talk SQL and connect to your
database, but still you need an authentication in the middle, which is why, whenever you have
pubsubs, usually they are used for your backend servers to talk to each other.
Your client never directly talks to a pubsub.
And this is the architecture that is used in Backpack.
And we will go through this code also tomorrow most probably, where we will see how you can
create a fleet of WebSocket servers.
People in the same room can be connected to different WebSocket servers.
But the backend server sort of has logic.
If someone from room one came here, I will subscribe to room one on this pubsub.
Someone from room one came here.
I will subscribe to room one on this pubsub.
And then any message that goes here, it goes to the pubsub, pubsub site goes to the other
websocket servers and gets it relayed back.
This was more system design, less code.
But do you guys understand?
## [51:00]
Yeah.
How do you guys understand that?
How do you know that?
Okay.
Yeah.
Okay.
Question.
Let me answer a bit.
And then we will proceed.
Which part felt overwhelming.
We will like actually code all of this tomorrow.
So don't worry.
Okay.
Repeat pubsub.
So you have never heard of it.
Okay.
So you have never heard of it.
Okay.
So, you have never heard of it.
Okay.
So, you have never heard of it.
Okay.
So, you have never heard of it.
Okay.
So, you have never heard of it.
Okay.
So, you have never heard of it.
Okay.
So, you have never heard of it.
Okay.
So, you have never heard of it.
Okay.
## [51:30]
So, you have never heard of it.
Okay.
Okay.
So, you are never saving anything.
That's why I remember.
So, I would like to introduce a term here.
That will be important.
Stateless versus stateful servers.
What are stateless servers?
HTTP servers we have written until now.
They don't have any memory objects stored.
Whenever they need data, they ask the centralized database.
Give me back data.
And they are just an authentication layer.
They are just a layer in the middle.
If one goes down, your client can simply connect to a different one.
This is what's called a stateless architecture.
## [52:00]
Because it's very easy to scale this architecture.
That is why people keep saying, keep your server stateless.
All your data should be in the database.
If HTTP server goes down, users should just connect to a different one.
And, you know, there shouldn't be any constraint on the user.
Okay.
You should connect to only HTTP server one.
If your backend has 20 HTTP servers, your users should randomly connect to them.
Ideally, you should have a load balancer.
As the name suggests, load balancer should just balance load.
You don't need these connections to be sticky.
What does sticky mean?
Okay.
Person once, all messages will go to this server only.
That's what's called stickiness.
Any message that this person sends goes to the server.
Any person that PA2 sends goes to the server.
This is stickiness.
This is stickiness.
## [52:30]
This is a stateful server.
Why would you want this?
Why would you want to?
Why P2 request should go to this server only?
Because the server does some logic for P2, right?
This has some in-memory object there for P2.
So your HTTP servers should usually always, not usually, always be stateless.
But a WebSocket server cannot be stateless.
Why?
Why cannot a WebSocket server be stateless?
Because the name itself in WebSocket says, if this is your browser, it needs to create
a persistent connection.
This is a load balancer.
Even if you send requests to the load balancer, you have a persistent connection now with
the server as one.
Any messages that you send, we go to this server only, else persistence is lost, right?
You can't be like, message one, go here.
Message two, go here.
It won't go to the other place because you don't have the persistent connection to the
## [53:00]
other place.
What makes our WebSocket connection stateful?
The answer is, we need to iterate over the, we need to have this room logic.
Person in room one, P2 in room two, they sort of need to be sticky.
They need to be stateful.
They all need to connect to the same server.
If they don't, then what will happen?
Person one sent a message.
It reached this server.
Whoever was connected to this server got it back.
Whoever was connected to a different server never got that message.
Which is why WebSocket connections until you are using a pub server, like some advanced
architecture we just discussed, need to be sticky.
This works.
This is what we did in my 4CR company also.
There are five servers.
## [53:30]
All people in room one connect to the same server.
These connections are sticky.
This goes down, the connection goes down, they reconnect to the same server.
These are sticky connections.
Why?
Because this guy has in-memory logic to iterate over the other people and you know, return,
send them information.
How do you make a WebSocket server stateless?
How do I say, we will have five WebSocket servers.
But people in room one, if there's P1 in room one and P2 also in room one, they can connect
to any random server, whatever one they want.
Put it in front of a load by answer, I don't care.
The answer is, if these servers can talk to each other.
Hakirath, why do these servers need to talk to each other?
Because if I send a hello message here, it needs to go back to this user, right?
How will it go back to this user if this server doesn't talk to the server?
## [54:00]
They need to talk.
Hakirath, how do we, the question is, how do you make them talk?
Do we create a WebSocket connection between them?
You could do that.
You could be like, let me send this to all my peers via WebSocket connection.
You could do that.
Probably sounds like an ugly architecture.
Rather, create a centralized place, whose only job is to sort of act like a WebSocket server
for these servers.
These guys, only job is, I get a message here, I forward it to the other servers.
It's sort of acting like a WebSocket server.
## [54:30]
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
## [55:00]
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
It's a great way to get a message.
## [55:30]
It's a great way to get a message.
It's like what this guy used to do for 10 different clients.
This guy is doing for all these servers.
That's sort of what we need here.
A centralized single place where everyone can be like,
"Bro, I have people from room one.
If any other server sends you a message from room one,
please forward it back to me."
Now, the way to get this information could be,
## [56:00]
you can have your own implementation.
You can be like,
"I will write my own WebSocket server here,"
which has this logic that people can come and join rooms
and I will forward messages.
Or you could simply use a Pub/Sub that was designed
for a use case like this.
"I am a publisher subscriber."
People can come to me and be like,
"I am subscribed to room one."
Now, these people could be clients also,
but ideally in the real world,
these are servers.
Server one says,
"I am subscribed to room one,"
because there is a client who is connected to me,
who's part of room one.
And then another server would be like,
"I am also connected to room one,"
because there is a client,
a browser that has a WebSocket connection to me in room one.
## [56:30]
The Pub/Sub will know this.
Now, if any message comes to room one,
it will forward it back to this guy and vice versa.
That is one way to do.
Scalable WebSocket servers.
This is called your WebSocket fleet usually.
This is your fleet of WebSocket servers.
And you have a single Redis server in the past,
in the Redis or whatever Pub/Sub you want to have
in the backend that relays information between these servers.
The question that they'll ask you is,
"Oh, you know what if this goes down?"
And the answer is,
"This is a single point of failure."
If this goes down, you're screwed.
And then you need to have some resiliency here.
Okay, this goes down.
You have another one, so on and so forth.
Okay, that's too deep into the weeds of system design here.
But this is sort of how Backpack does it.
## [57:00]
Now, is this clear?
Can we start diving into the code a little bit?
Let me launch the poll here.
Do you understand how scalable WebSocket servers happen?
Great.
So up,
there are two things that are left.
Thing number one is,
as I said,
the Pub/Sub we are using is Redis.
So you need to run Redis locally,
multiple ways to do it.
We will cover this tomorrow,
the code of actually making it distributed,
and then diving into Backpack code
and seeing how they do it.
Please try to have Redis running locally by then.
This is one way to do it,
which is if you use Docker,
## [57:30]
just run this command that will start
Redis locally for you on this port.
If you don't have Docker,
then just install Redis by tomorrow.
And we will cover tomorrow,
how we can convert this WebSocket server
into a distributed WebSocket server.
Then we will look at the Backpack WebSocket server
and see how they do it.
The Backpack WebSocket server
will look very similar to the code we write tomorrow.
But,
it will have some like
some specific logic
of rooms,
because how rooms are created
is a little complicated.
So that will discuss tomorrow.
Today,
let's take a break of seven minutes.
And then,
I want to just discuss the thing
that I introduced last week,
the assignment that I gave last week,
which was this thing right here.
Did,
let me just ask,
did any one of you do this?
## [58:00]
Pretty sure not all of you have done this,
but like if you,
I gave an assignment last week,
if you go to preferences here,
add an update profile section here.
That should, you know,
let the user update their first name
and last name and click on update.
And that should update their first name
and last name.
This is from last week.
This touches like a few
Redux concepts.
That's the only new thing.
It touches everything else.
You guys have enough knowledge to do it.
But did you do it already?
No.
Oh, 50/50.
That's not bad.
So,
in that case,
we can take this class down two paths.
First,
if there is a break only,
feel free to take a break.
## [58:30]
What should we discuss next?
We can either do,
start looking at backpack chat code.
Ideally,
we should do it tomorrow because,
you know,
I think we've done enough WebSockets today,
or do the assignment,
or simple Q&A slash questions slash answers.
Okay.
We will follow the poll diligently.
Which one of these should we do next?
We will start at 8:30 though.
So there's a five minute break either way.
Yeah.
All right.
Oh, let me close competition here.
Assignment.
Cool.
Assignment makes a lot of sense to me as well.
I think there's a lot to learn in the assignment.
## [59:00]
So we'll try to cover the assignment in 20 minutes
and then we'll leave 10 minutes for questions.
I'm still opening chat.
If anyone has any questions for the next five minutes,
then we will restart.
XMPP protocol,
someone asked.
That also is a real-time protocol only.
I feel did not catch a lot of attention.
I have never used it before.
I just,
when I was starting real-time communication
is when I read through it a little bit.
I can also actually do the same thing as a WebSocket server.
I've never tried it.
So probably not the best person to comment on it.
How would this WebSocket work in the server components?
Can we even do that in a server component?
That is a good question, sir.
Probably not.
Probably not.
Server components are created on the fly, right?
## [59:30]
versus a WebSocket connection is persistent.
The server component,
when you're creating a component on the server,
there's some logic that's running to render it on the server,
then shoving it to the client.
I don't know if there's an easy way to do it
or like if it theoretically makes any sense.
I could totally be wrong here.
Maybe there's a way, you know,
what's next year's exposed.
It exposes a way to do a WebSocket connection on the server.
But yeah, that's a good question to ask.
I have no idea basically.
Long story short.
Any great project idea for hackathon using WebSockets or in general WebD?
That is a beautiful question.
Multiplayer game is like the short answer here.
But what multiplayer game?
Multiplayer chess.
So multiplayer chess.
## [60:00]
That was the first thing I also did to understand WebSockets.
Multiplayer chess is a beautiful sort of game to build.
You can use a single server.
You don't have to make it distribute it.
And you have to like write room logic there.
And then some extra front-end back-end validations you need to do on,
you know, can this piece move here or not?
On the back-end server, you need to maintain like any memory array
of where every piece is.
So that's a good idea.
Multiplayer chess is a good idea.
If you don't want to get in the weeds of a game,
you know, because chess has a very complicated logic.
So then you can do something like a multiplayer snake.
Well, maybe not snake.
Yeah, multiplayer snake works.
Two people start their snakes.
And then, you know, there is a, whatever the snake eats
## [60:30]
comes at a single point and then they need to raise to it.
And then they can cut each other's one and so forth.
Slyther.io, if you've heard of, is a pretty beautiful game to build.
This specific game.
It's like a worm.
Agario, if you've played.
These are all like real-time games.
They all would require something like this.
Yeah, I think those are good ideas.
So in terms of Kafka, will there be a topic for each room?
In terms of Kafka, will there be a topic for each room?
Yeah, probably every room can be a separate topic
that clients can subscribe to.
Pups of communication, consumer.
It's publisher and subscriber.
You can call the subscriber to be consumer.
But basically, yeah.
One person can, one side can publish messages.
## [61:00]
One side can subscribe to messages.
Can't tell me which specific message.
These are the messages that I have.
These are the topics that I have subscribed to.
And then you, any message that comes to the topic.
You can get that.
You can get that message from the, from your top sub.
YouTube relies on HTTP connection for uploaded video payback.
Correct.
But how does the process change for live video?
When video needs to be fetched in the moment
and live chat needs to be managed as well.
So specifically for YouTube.
Chat most probably will be web socket connection I feel.
So if this is a live class.
And this is the chat on the right.
This probably has a web socket connection to the server.
## [61:30]
You send a message, most probably you send it by web sockets.
You get all the messages from whoever is sending by web socket here.
This part most probably is ECT.
Most probably some version of HLS/MPD.
These are video encoding/compressions/the way video is stored.
In not just offline YouTube videos, even in live videos.
In fact, our website also has a live version, right?
If you go to, we use Zoom.
We could also totally use like the website, the CMS that we use.
But it's a live feed there.
There you can actually inspect.
When you, when I go live.
Let's see like HLS components coming in.
## [62:00]
I discussed this completely on Kiriti's channel.
So there's a video concept that's literally titled
the system design of YouTube on Kiriti Puswani's channel.
You can just look at it and answer most of your questions.
Can you have multiple web socket connections on the same port?
Like we have routes.
No.
You can have multiple web socket connections from a browser.
Different machines.
Most probably.
Yeah, I mean, no.
In strata there's no.
Why would you have, what does that even mean?
Like, it's like, can you run two HTTP servers on the same port?
No, right?
You can run only a single HTTP server on the same port.
Routes is a separate thing.
A single port can expect different inputs.
Similar to even our web socket server.
We check if this data type is, but you can write whatever.
## [62:30]
If data.method is post or whatever.
So this is the place where you do filtering based on input.
On express it happens via whatever app.get.
But again, these are just high level functions that express provides, right?
Under the grid, there's just like still matching like this happening.
Well, I guess one happy HTTP in the protocol itself has get post whatever.
Here, there's no such concept.
You just get text or you get binary data.
Then you have to write all this at the application level.
Okay.
This is the sort of data that I expect.
Can you, okay.
Oh, okay.
I think that time here.
Sorry guys.
Let's look at the assignment from last week.
So by last week, we did a few things.
## [63:00]
Now, again, I'm not going to ask you guys to set up the project locally.
Do it in your own time.
I think that takes a lot of time.
I will repeat, however, how I start backpack locally.
So in case you want to, I want to recap from last week.
The feature that I said was last week, we introduced first name and last name during onboarding.
Let's see that first.
Let me remove backpack here.
Let me start from a clean slate.
What is step one?
Step one is starting backpack locally.
For that, you need to open a few terminals.
I would urge you to try to do this before tomorrow, because tomorrow we have to open
three more terminals to start the WebSocket server and the WebSocket database.
So yeah, before tomorrow, make sure you're able to run all of this locally.
## [63:30]
If you want to like literally follow along in tomorrow's class and, you know, look at how
things are happening in the backpack WebSocket server.
Okay.
So first thing you have to start is Reef, which was the database and Hasura.
Docker compose up.
If you look at the Docker file here, you will see Hasura.
You will see the Postgres database.
Second thing you have to do was go to backend slash Reef slash Hasura and run.
Oh, crazy.
Hasura CLI console.
NPX Hasura CLI console.
That would actually open the console of Hasura.
You don't really need this part, but let's keep it.
This way you can visualize the database.
Third thing, start the backend server using yarn start.
Fourth thing, go to packages slash app extension.
## [64:00]
Run yarn start.
Before you run yarn start here, there was one more thing I said.
If I please change the backend URL to localhost:8080, where you're running the back, back.
This thing right here.
Backend API URL, replace with localhost:8080, so that you're connecting to your backend and
not to the production backend backend.
After this, run yarn start here.
## [64:30]
And that will build your extension in like similar to how yarn dev in react starts your react
application.
It will hot reload a few packages.
So if any change that I make here in app extension will open here as well.
But a lot of packages, for example, recoil.
If I go to recoil slash whatever atoms make a change in any atom here that did not automatically
rebuild.
For that, I had to go to the recoil package and run yarn build over there again.
Okay.
These are the steps to start a backpack locally.
You just need four terminals and you need just one code-based change, which is in constants.js.
## [65:00]
Replace this.
After you replace this, since this is present in common, if you look at it here, it says
packages slash common, you have to open another terminal and go to whatever packages slash
common and then read and land build.
In my case, I don't have to because I've already done it.
Cool.
This starts backpack locally.
After that, you have to open this folder, the app extensions folder in your file explorer
and drag dev over to Chrome coolant extensions.
This thing right here, drag over this dev folder here.
And that gives you backpack installed fresh on your machine.
## [65:30]
Now, if you go here, click on backpack, it takes you through onboarding, which is basically
a signup.
The first thing you have to do is put a random UUID here.
Then this was a change that we added.
Put a random username, put a first name, put a last name, click on continue.
We get a new wallet.
Don't worry about any of this.
If I opened my network tab, I would see the final signup request go out to localhost:8080/users,
which means it is hitting my local backend.
I can also confirm that by going here and looking at the users, making sure my users may, there
was an entry made here, which is this last one right here.
Now that I have this, I have gone through onboarding.
Backpack is an extension and not really a website.
## [66:00]
So you see something like this here.
And amongst the many things that are present here, there is the settings section that we
will focus on.
it is hitting my local backend. I can also confirm that by going here and looking at the users,
making sure my users may, there was an entry made here, which is this last one right here,
Akhirat, saying this is the user that I just created, Akhirat 321, this one. Now that I have
this, I've gone through onboarding, backpack is an extension and not really a website. So you see
something like this here. And amongst the many things that are present here, there is the settings
section that we will focus on. Yahapi, I said, there's preferences. I wanted you to add update
profile here and you know, other things already there. Update profile should give you first name
## [66:30]
last name. You should put it here and click on update and that should actually update it. Let me
hard reset my code base. So we can do one of two things here. We either go through this from scratch,
which means I will, you know, target this from scratch. Select yes, if you want that. If you
select no, then I'll just show you the diff of code on GitHub. And then I think you should be able to
figure things out from here. So which one should we go through? Should I reset my code base and from
scratch implement this feature? Yes or no? Should I implement it from scratch?
What the hell? Okay. Yes. Slowly is going towards yes. So cool.
Okay. So 60, 40. I think that's fine. Let me hard reset the code base here to commit to before.
## [67:00]
Now I will have to rebuild a few packages. Bear with me. Recoil.
And that's good enough. Let me restart the back end. All right. So if I was given this issue, the way I
would target it would be, let me open the extension. Where do I have to make this change? In preferences, here.
## [67:30]
There are actually a few things you can learn if we do this from scratch. So let's do it from scratch.
You don't have to do this locally. Try to follow along and then do it yourself after the class locally, if you feel like it.
All right. Have you started it? Now, if I go here, hopefully
settings, preferences, I don't see update profile anymore.
This still has the code for, you know, putting in the username and password in the front and in the back end changes for it.
## [68:00]
This does not have the code for updating the profile here. If you want this exact code for yourself locally, let me push this to a new branch.
Okay. So you guys can just check out to this base branch after the class. If you want to do all of these changes yourself, locally.
Push it to base branch. Now in this base branch, first thing I would do is I want that few types of inputs here, either a toggle or this, these ones, if I click on them, they take me to a new page.
I probably want something like this. I want the user to go to a page.
So that is the first thing that we make. I need to put another thing at the bottom here.
## [68:30]
I would search for trusted sites throughout the code base. I got nothing, trusted sites with a capital S.
There we go. I see it in a few places. What catches my eye is preferences screen.tsx preferences screen sounds right.
This is the preferences screen. This is the preferences screen. I do see auto lock timer right above it.
I see auto lock timer here as well. So if I compare it, it looks like I'm in the right file.
## [69:00]
I see a settings row label equal to auto lock timer. I see an auto lock timer here.
On press does something. We'll see what, and then a detail icon, which basically means most probably this thing right here.
I can actually go to the settings row and see how it is actually rendered, but I understand it here.
The first thing I have to do is this. Just copy, paste update profile here and do navigation.
That is one thing I'm not yet sure of. Where is this code again?
Yeah, that's what I was worried about. This code is in app mobile.
So is this the right place to make the change? Probably not because our code is not in app mobile.
Mobile also has the same settings page, which is why totally possible, you know, you will see this there as well.
## [69:30]
But yes, this is the wrong file. Let me command Z, my changes here.
Let me go through the search again. Where else do I see it?
It's in a few places. Let's start from the top.
First thing I will check is, is this file in app extension?
Yes, it is. Second thing I see, okay, const menu items.
They have created like an object here.
And it looks right. The first key is auto lock timer.
The second key is this. And this object has an object function.
I'm sure at the very end, we are iterating over these menu items somehow and rendering something.
It goes to a settings list component, all these menu items.
And I'm sure this sort of renders this thing, this thing, this thing right here.
## [70:00]
If I need to, I will look at it. Most probably I won't look at it.
I will. For now, my job is to put another box right below it that looks exactly the same and says update profile here.
So I will just be like, okay, amongst the two objects that are already there,
let me add a third object called update profile.
On click, it says nav.push something.
This is something I'm not yet sure of.
And what does nav.push mean?
Something you will not know unless you have done some mobile development.
In mobile, usually when you're on an app, you click on buttons.
You sort of keep pushing screens onto a navigation stack.
Similar to how you do this in extension as well.
Since extensions are almost similar to mobile, what you see here is, you know, there's a navigation stack.
## [70:30]
Click on this.
You reach a stage.
Click on back.
You reach back.
Click on back and you reach back.
This is what's called a navigation stack.
And this is usually common in mobile, but also common here, extensions.
So that is why some nav.push is happening, which I'm assuming most probably means push a specific component
on top here, but I'm not worried about that just yet.
I'm just going to make this change, save it, refresh.
Is yarn start running now?
Redun yarn start.
What change I've added?
Just this.
Most probably clicking on update profile will take me to the same page that clicking on trusted sites would have taken me to.
So I haven't really made the complete change yet, but let me see at least is the UI reflecting my change or not.
## [71:00]
This succeeded.
I'm going to click on refresh.
Going to go through the extension again.
And what do I see?
Update profile.
Click on update profile takes me to trusted sites only.
Which basically means this string is somehow deciding what to push on this navigation stack.
So I will search this string throughout the code base.
And luckily, I only find it in one more place, which is this thing right here.
NavStackScreen.
Name equal to this.
Component equal to this.
Does that mean, okay, if I add another NavStackScreen here, give it a name of my own.
## [71:30]
For example, preferences update user and add a new component of my own here called preferences update profile and push this preferences update user when I'm hitting the update profile button.
Will that be enough?
What is nav.push probably doing?
It is probably what would have been something like this.
Nav.push some react component.
But they don't do this.
What do they do?
What do they do?
They push a string.
And then eventually in some file, they have defined this string maps to this component.
So probably I just need to add a new string here and add a new component.
## [72:00]
Where should I add this new component?
Whichever folder preferences trusted sites is in.
Probably in the same folder, I should add a preferences update user here.
So I'm going to go here.
If I explore it in the file system, it is in some settings folder.
In fact, settings slash preferences slash trusted sites.
Right next to it, I'm going to add another file called update profile dot tss.
And for now, I'm going to just return a simple update profile component, which does nothing.
A basic react component does nothing.
Simply says hide the form update profile.
## [72:30]
I'm going to copy this and import it where, wherever I had my navigation stack screens defined.
This was the one screen that was already defined.
This is a new screen that I just added update profile.
If I use VS Code and press enter, it automatically imports it to the top of my file as well.
Now I've added a new nav stack screen.
I've said this screen should render this component.
I've also said, okay bro, whenever the person clicks that specific button, the update profile button,
this update user screen is showed what should go.
This is how I would ad hoc.
Just somehow push something to the nav stack, or what's called the navigation stack.
## [73:00]
And hope that this works as expected.
This may not.
In which case I will have to dive deeper into how the stack is built.
But this may or may not work.
Let me click on update profile.
It says hide the form update profile.
At least I was able to reach this.
And now wherever I have written this logic is where I can add two input boxes.
Add a submit button at the end here and I'm good to go.
Are we clear how I would navigate the front end or how I would navigate the front end for a project like this and build what's supposed to be built using existing components?
Okay, great.
So, I need two input boxes.
I need a button.
I will look at other things.
How have they created?
I don't know.
## [73:30]
This looks pretty good.
An input box like this and a button at the bottom.
That is almost exactly what I need.
I maybe don't need this.
I just need two input boxes.
These are not input boxes.
They're slightly different.
But here, this might have the code to one, push the buttons to the bottom.
Now, I only need one button.
I don't need two buttons.
But that's fine.
This probably also has the logic to, you know, send the request.
This is how this company does forms.
Let me go to this component.
Try to yoink out some logic from here.
So, for that, I would now go to the auto lock component.
How would I do that?
I know that this thing pushed this to the nav stack.
Look at the page that it enters.
And this is my preferences auto lock page.
## [74:00]
I might just copy the whole thing here.
Or like just literally copy the whole component.
Paste it in.
Update profile.
Replace this name with date profile.
That is where I would start.
Now, I don't need a bunch of these things.
At the very first, first thing that I don't need is probably this lock icon, this typography.
I don't need this.
I just need two input boxes.
I will just focus on those.
Remove these two.
Text input looks right.
But I want a native input.
I don't want anything at the end here.
In minutes thingy.
So, I will remove this end adornment here.
Looking at right minutes here.
I will also add another text input.
Why?
Because, well, the first name and the last name.
I don't need any one of these options or anything else that they have here.
## [74:30]
So, I am going to remove this logic.
And lastly, I don't need two buttons.
I just need one button.
The primary button.
The black button is what I need.
This much change I would make.
And then make sure.
Okay.
I have something there that looks okay.
Now, you should ideally understand.
This has whatever flex section column and justify content space between.
That actually, you know, puts the buttons at the bottom.
Puts the input boxes at the top.
But I am not going to go there.
As you can see.
Very nice.
Very nice.
Beautiful.
Set button.
It automatically put the set button at the bottom.
Input box at the top.
How did it do it?
Of course, because I used display flex, flex section column.
## [75:00]
And just try content space between, which means the first child and second child should
be equally separated.
That is what causes.
Like this very nice space here.
And this is how they've done it throughout.
Now, I just need to make sure the title is right.
This says first name.
This says last name.
So on and so forth.
And of course, on submit.
Remove these options.
On submit.
Save runs.
Which I need to, of course, change and, you know, send my own fetch request here.
That will actually update the user's first name, last name.
That's what this save button will do.
And the title should be what?
It should be update user.
And then remove this, remove this, remove this, remove this, add two state variables.
## [75:30]
I'm sorry.
Yeah, I need to add the fetch request and value here needs to be first name.
This order needs to be first name.
Set value simply needs to do set first name.
Hopefully this is straightforward.
## [76:00]
All right.
That's it's the first name, last name.
And finally, submit button looks something like this.
Yeah.
I think this should be enough.
And if I look at the extension.
References, update profile.
I see first name.
I see last name.
I see set.
Now, two things I have to do.
I have to, on the backend, introduce an endpoint.
That lets me update the user's first name, last name.
I also have to add an endpoint that lets the user get their first name and last name.
So that they see it auto-populated.
It says I keep it saying.
And then I'm just update my changes here.
For that, I first need to add backend endpoints.
## [76:30]
Let me go to the backend.
Let me also push this code into a new branch.
So the base branch is what you should check out.
In case you want to try this out locally.
In case you want to just follow along.
I'm going to do base branch 2.
If you just check out to this branch locally, if you want to reach the same point that I have
locally on my machine.
All right.
Backend routes.
Where were all the backend routes for the user?
## [77:00]
Do you remember from the last class?
The create user request used to happen here.
The app router.post slash is how you would create a new user.
Should this be where we get the user's information?
Should this be where we should update the user's information?
I think yes.
So I would do a router.get slash metadata.
To get back this user's metadata.
Now, where does this come from?
It comes from the database.
Where do we write all our database connection functions?
We write them inside.
So where was this create user function?
It was in db slash users.ts.
So here I need to introduce two new functions.
Function number one.
Get user metadata.
## [77:30]
Given a user ID.
This point also you should check if some other function returns the same thing.
And then finally update user's metadata which will update the user's first name and last name.
Hopefully this is straightforward.
Last I need to add the actual Hasura calls here or the GraphQL calls here.
For that I will try to find one that looks similar.
Let's search for update here.
I see a function called update user avatar.
What does it do?
Await chain mutation.
Update auth users.
## [78:00]
Where id equal to this.
Sets avatar NFT to be something.
Do we want the same thing?
Only we want to set the first name and the last name.
Answer is yes.
Can I just copy this over sir?
Yes sir I can.
Go to update user metadata and paste the code.
That lets you do a mutation.
Updates auth users.
Where id equal to this user ID.
And set.
First name.
Again it gives you auto completion because we are using Zeus.
That's an automatically generated client.
And last name.
This update user metadata function hopefully is clear.
And similarly get user metadata function is to get that user's details.
Again you could do await chain query.
But I'm sure there is something that exists here already.
## [78:30]
That does something similar.
I'm just going to copy paste.
Await chain query.
Auth users where id equal to user id.
Actually the auth users one I think.
Yeah.
All right.
All of the users.
All right.
Get to users.
What do we want in the, when we want the user metadata?
We want their first name.
We want the last name.
Ideally I think this should be merged with the avatar NFT thing because the avatar NFT is also like your profile photo.
## [79:00]
Which sort of consists of metadata.
But let's not go there yet.
What does this do?
It updates the user's metadata.
You don't really need the response here.
Just doing this is enough.
Ideally you probably want to return like, like throw some sort of an error here.
Which I guess this will throw an error if this request fails.
So ideally you probably want to put this inside the try catch.
You know.
Return either success true or false from this function.
We're not going to.
Assuming everything is going to be ideal.
So I have the get user metadata function.
What does this guy return?
It's probably, you could probably write that here.
This guy returns first name, spring, last name, spring.
## [79:30]
I need to make sure I return that here.
Let me put some data.
So make sure the types are working.
Types are working.
Now I need to get the first name and last name from here.
We do need response here.
My bad.
Let response equal to get this.
And then I can do simply response dot.
It gives me types.
So I can just do authusers dot zero dot first name and last name.
Now the thing is, we ask it for all the users, which basically means it'll give you back an array.
And it may happen that, you know, there's no user with this user ID.
## [80:00]
So you should ideally have write types here, which means you should ideally do something like, okay, if user doesn't exist, then return, throw some error, return some false, something like that.
I'm just going to do this default to an empty string.
This is something you should not do.
Ideally, you should check if first name doesn't exist, which means the database did not return a first name.
You should throw an error here that you should catch in your final route.
But I'm just going to assume that the end user is giving you a write user ID, which will actually happen that you won't ever get a wrong user ID here.
Because we actually find the user ID in the router from a function that, the function will only get called, the update user function will only get called.
If the user is actually a legit user, so you can totally assume, like put this default here because this code will never run.
## [80:30]
But ideally, put some if else text here, so on and so forth.
Now let's see where we want to use this get user metadata and where we want to use this update user metadata function.
This returns nothing, it returns void to you because it doesn't matter.
We assume that it'll just update the data.
Going back to our routes, we added two routes here, router.getmetadata and router.putmetadata.getvodu.
Now here's where I need to look at how does authentication happen in Backpack.
Scroll down a bit, router.post slash has no middleware.
So do I need to rewrite the middleware logic?
## [81:00]
Do I need to find it from the cookie, the user ID?
How do they do authentication?
The answer just keeps rolling.
And you will find a function called extract user ID.
This looks like the write function that will actually run the logic of, you know, getting the auth header, finding the JWT, extracting the user, so on and so forth.
So thankfully, I can just reuse this middleware because both of these sort of need to be authenticated.
And it is for this reason that I said, whenever someone sends you a request, if the control reaches here, it means the user actually exists in your database because this function will actually check whether or not the user exists, whether or not the JWT is right, so on and so forth.
So yeah, I can just extract the UUID.
## [81:30]
How will I do that?
However, this function was doing it.
See, rec.id is where the middleware puts it.
I can actually just go into the middleware and see as well.
Okay.
It does a rec.id equal to something, which means, okay, rec.id is where I can find the user ID.
Hopefully, this is clear.
Again, we don't use ZORD here, which is why there's type issues here.
You don't know if rec.id actually exists, so on and so forth, which is why you will see wherever I've done this.
I've done either this, which basically means you tell the script, don't worry, I know what I'm doing.
It does exist.
And then, get needs to do a const metadata equal to get user ID.
## [82:00]
Just send in the user ID, and then do a rest.json.
That's how the get is implemented, the put.
Pretty straightforward.
Hopefully, just get the user ID, get the first name, get the last name.
Update user metadata.
Send in the user ID, send in the first name, send in the last name.
## [82:30]
And you're good to go.
You can just send back whatever, rest.json is empty, make this an existing function, make this an existing function, make sure you're adding them right here.
Are the backend endpoints clear?
Pretty straightforward.
Hopefully, I added two routes, one for getting the metadata, so that I can show the metadata here by default, and one for putting the metadata inside, updating the metadata.
And these are the functions that I wrote, which actually hit the Hasura server to actually update/query database.
This part is also clear, the backend routes haven't yet used them, but actually writing them, or testing them might be a bug here, I don't know, we'll see.
## [83:00]
But if you're writing them, it's clear already.
Thank you.
So the only thing that's left now is connecting this to the front end.
Here is where one small new concept is going to come, which is going to be recoil.
Okay, where should I store this, you know, first name and last name right now, I only need it in this space.
So should I do something like this update profile, I will be like, you know, use effect, do a fetch slash user slash metadata.
And you'll get the data and store it in state variables here, or should I do something else?
So long story short, you should probably store it in a centralized space because first name and last name is something you might need, I don't know, here, you know, some other places.
## [83:30]
So it might be ready to put it in the recoil store rather than putting it, you know, directly inside the variable.
So for this, you have to explore the recoil store a little bit of backpack.
So let's go there next.
Let's look at one more module, explore one more module inside backpack or package, the one called recoil.
And it's pretty straightforward.
We've sort of done similar things in the past.
We have an atoms folder that defines all your atoms.
And then there's hooks that are basically like selectors, you look at many of them.
## [84:00]
What does the avatar hook let you do?
Use avatar URL, find the user, does a bunch of other things.
And then finally returns the user URL.
So custom hooks that lets you sometimes also get to the state.
I feel somewhere here I'll find, I can find someone, some hook that gets the state,
but to avoid too many complications here.
What do we have to do?
We have to introduce a new atom that will store the user's metadata.
And that's it.
We have to introduce a new atom that will store the user's metadata.
And then integrate that to our update profile component.
The first thing I will do is introduce a new file here.
Call it metadata.tsx.
Oh, excuse the wrong folder.
Introduce it in atoms.tsx.
Call it metadata.tsx.
## [84:30]
Export const metadata atom equal to atom,
which the type of, which will be first name, string, last name, string.
There you go.
And what are the keys for an atom?
Again, I will go to another one.
Empire 2.
Copy, paste.
Key.
I'll call it metadata atom.
And then I'll give it a default value.
## [85:00]
Now, here is where you might learn something new.
Usually until now, the way we give you your default value was whatever.
Loading, true, and user, something like this we did.
Because our default values weren't async.
You could do this.
You could totally be like this.
This is my metadata atom.
And I'm going to initialize this atom.
This is the default value.
Loading, true, user, whatever.
First name is empty string.
Last name is empty string.
And then in your update profile component, after the fetch, do like set metadata.
With loading, false, first name, last name.
You could do this.
## [85:30]
This is likely ugly.
Ideally, you can put async logic here.
If you want to, why do I say async logic?
Because you need to send a fetch request.
Get back the data.
And put all the data here.
That should be the first thing that is, atom returns.
If you want to go down that route, which is usually the right route.
Yeah, your default value itself is an async value.
Does the fetch request get it back and then you store it in the atom?
Rather than doing all this mambo jumbo we've been doing here.
For that, the default value needs to be a selector.
And I can just copy code from somewhere.
Give this a name.
And here, do a fetch request.
That'll actually get the metadata.
## [86:00]
I don't need anything else.
That looks right to me.
And then finally, return from here.
First name.
Data dot.
Oh, sorry.
I mean, hopefully this is all pretty straightforward here.
It's not first name, then name.
And this can be an async function.
## [86:30]
This is what will initialize this metadata atom.
Now you use this atom in the update profile.
something like const initial net data equal to use recoil value metadata atom.
But can you just import metadata atom?
Where will you import metadata atom from?
It should ideally be imported from.
From at cool xyz slash recoil.
But this will give you an error.
Why?
Because this metadata atom, I haven't yet exported from the recoil module.
If I go to index dot tsx, which imports exports everything is where I need to add.
## [87:00]
Something like this.
And now I can say, atoms dot or this recoil module, how does it export stuff?
At the top, it has index dot tsx, which has export everything from dot slash atoms.
Dot slash atoms slash atoms slash atoms slash atoms slash atoms slash atoms slash index dot tsx.
It says, export this, or this recoil module, how does it export stuff at the top?
It has index dot tsx, which has export everything from dot slash atoms slash atoms slash index dot tsx.
It says, export this, or this recoil module, how does it export stuff at the top?
## [87:30]
It has index dot tsx, which has export everything from dot slash atoms dot slash atoms slash index dot tsx.
It says, export this, this, this, this, this.
What we need to add there is, this metadata that we just added, the metadata atom,
which does export this thing.
Now I can import this in my update profile function.
The only change I need to make is, as you guys might remember, we need to rebuild recoil.
And fix a few.
Simple errors here.
All right.
Feel like I've done things very fast.
So I smell a bounty coming.
I don't know if this will work in the first go.
## [88:00]
It might just work in the first go.
What have I done?
I have introduced the backend endpoints to get the user's metadata.
Specifically, a get request to slash users slash metadata should get back
this specific user's first name and last name.
Where have I defined this?
In here.
Router.get slash metadata.
Get the user ID from this middleware.
Gets the metadata from here.
Returns.
Okay.
Returns metadata like this.
So I should do something like this.
Really depends on what schema you want to put here.
Just make sure the front end and the backend schema match.
So this is what it returns.
This is what I get here in the JSON and try to return from this pattern.
## [88:30]
And where am I importing this item?
I'm importing this in update profile.
Here.
This is where I get the initial metadata.
And that's what I want to put as the initial values of the input boxes.
So now let's take a pause and see if it's working.
And then go from there.
This was probably the most difficult.
It's like the last big bit to do.
It's very simple.
You know, on the update button, you just have to send out a post request,
which I'm hoping is straightforward.
Let's rebuild the front end.
Let's restart the backend as well.
## [89:00]
Because we just made a few changes in the backend.
And see if we get the initial values populated in our extension.
And then from the updates.
Slightly straightforward.
Just send a post request on the button.
I'm thinking there'll be a bounty here.
I'm thinking I'm going to miss something basic here.
imported things incorrectly from somewhere.
This should say.
## [89:30]
Why this happened was because auto imports in VS code get messed up a little.
If you're using Turbo repo, let's retry this.
And if you want to just look at the diff, I can just point you guys to the final diff
or something like this.
It will be
this commit right here that I made.
So yeah, the field field will look at this diff to actually see
what would have been the changes that I would have made.
These are not the changes I made in the class,
but they're pretty much the same.
You can just look at this commit in case you want to,
you know, just put it in your own time.
## [90:00]
Because there are too many things that happen at the same time here.
All right.
Let's see if the front-end rebuild.
I restarted the backend.
Let me go here.
And if I go to preferences, update profile,
I see an error.
Well, I do see them populated, which is good.
But I also saw an error.
Let me just see what that error was.
Fail to fetch.
Oh, not bad.
Oh, I had that use effect, right?
Sorry.
## [90:30]
I just need to remove this.
That's all.
All right.
But this thing is populating correctly.
So I hope it was clear how I added a new endpoint in the backend.
I exposed the user's metadata.
I get that back now in this specific request and how I populated it into the recoil store.
And then I pulled that data from the recoil store here.
Now I just need to, after I update these, when I click on the set button,
I need to send out the other post request.
I think you guys are smart enough to do it.
So we'll take a pause here.
Pretty heavy class.
Open chat.
How are we doing?
We'll also push the specific code base.
But again, this has all the changes that you need.
All right.
## [91:00]
Good.
Heavy class.
All right.
Cool.
Great.
Wonderful.
Amazing.
Today's class was still easy.
Tomorrow's will be tough.
Yeah.
Pusher, I think, under the hood also uses AppSockets.
Let's see.
Let me give open source companies list.
I can give it just probably right now as well.
There are like 10 companies there.
I can.
Yeah.
So what we're going to do is this week is also going to be Backpack,
which is like this real definition bit.
Next week is going to be autoscaling backends,
how Backpack deploy all that jazz.
And then fourth week is probably going to be one GSOC repo that I've found.
It's pretty vast repo though.
They had like a lot of projects last year.
## [91:30]
That'll be the last thing, I think.
So yes, I think there's no point of me staying away from sharing open source projects now.
You guys are free to contribute to do things.
So let me finalize the list, and a definite answer will be definitely by next week.
I'll get you that list.
I'll probably give you tomorrow as well.
The worst case, end of next week, but hopefully by tomorrow,
I will give you the list of a bunch of open source companies in the stack that we've learned.
All right.
What's that recoil is saying equal to a Redux Thunk?
I have not done enough Redux Thunk to know if they were the same.
I've heard Thunk.
I have probably used it in the past as well,
but I totally forgot what it does right now.
Now I'm getting Mac in a few weeks.
## [92:00]
Okay, great.
Mac is great.
Good UI and everything you need.
Many open source companies use Redux.
Probably.
I haven't found any.
Surprisingly, everyone uses recoil.
I haven't found any.
I'm sure there's one or two there.
I have a WebSocket question.
A little confusing.
If there are thousand WebSocket servers,
then sending all the messages to all the servers won't it make it very useless
when there are just two people talking?
I mean, can we just subscribe to the person with the server he's using?
And letting, I get your question and the answer is yes.
That's how Backpack does it as well.
## [92:30]
When someone from Room 1 connects to Server 1,
is when Server 1 tells the Pub/Sub,
Bro, I need all the data from Room 1.
When everyone from Room 1 leaves,
then the WebSocket server, that's why I said WebSocket server,
tells the Pub/Sub I'm unsubscribing from Room 1.
So yes, you are right.
And that is how it happens.
Mac OS versus Windows.
Mac OS.
All right.
How are you finding open source projects?
Why are you calling not Redux?
How am I finding open source projects?
I've said this many times,
this is a function of this company raising a lot of money,
and then going to the website and then finding GitHub.
And then how I've compiled this list is through Twitter,
through a bunch of companies that I know are open source,
basically through like network and knowing that these are good companies.
I haven't looked at all of their code bases,
if I'm being completely honest.
## [93:00]
I just know these are companies that have raised money
and have a lot of their part of their code bases open source,
do hire via open source.
That's sort of how I've compiled this list.
Why recoil not Redux?
Because so cal.com, Backpack.
These are the two we've discussed.
Use recoil.
All right guys, tomorrow will be heavier, if this was heavy,
because one, we have to understand the whole Pubsub thingy,
we have to understand Redux.
Two, we have to understand how Backpack did it.
And that's a whole big code base on itself.
If you want to explore it yourself, it is this module right here.
So feel free to go through it a little bit and understand as much as you can.
## [93:30]
It is present in
backend/native/backpack or backend ws.
This is the folder.
So if you open the index.js file here,
you will see, we create a similar HTTP WebSocket server.
I expose a few health check-in points.
And then we do a WebSocket server.on connection.
We log that this user ID sort of came in.
And then we send that to a user manager,
which sort of has all the logic of a chat.
This user needs to subscribe to this room, so on and so forth.
## [94:00]
So feel free to look at this if you want to explore it.
Although there's a lot of logic in here.
I'm not sure if you'll just get, you will probably get overwhelmed,
but no harm in looking at it.
I will upload this right after the class.
Max in one hour and a half hour, you should be able to explore it.
My Docker desktop start and a VMM process.
It consumes all RAM.
How to solve it?
Yeah.
Either you don't have the right version of Docker,
or you need a better machine, unfortunately.
A lot of people I saw were struggling with setting a backpack locally,
because the machine wouldn't do great.
Unfortunately, if you want to be in this field,
being like a decent-ish machine,
or you can just rent an AWS machine and work there.
All right.
Cool.
Thank you.
This is, of course, a real background, not virtual at all.
## [94:30]
This is AI generated.
You use Vimapark.
Yes, believe it or not.
I have started completely moved to NVim.
If anyone of you wants the same configuration as mine,
I'm happy to share my files,
but I just use this thing called LazyVim.
That gives you like a lot of these configurations out of the box.
I'm just now learning all the shortcuts,
creating my own shortcuts snippets, all that jazz.
But all of my coding, I'm doing here in using NVim.
I've never used VS Code anyway.
I only used WebStorm, but now I'm slowly going away from WebStorm as well.
Cool head.
Any more questions before we call it, guys?
Two, three.
## [95:00]
All right.
Should we switch to NVM?
Your choice.
I shifted to it after, you know,
nine years of working and five years of working in the industry.
I just shifted to it once and it's much faster.
It'll take a while to be faster for me,
but I want to make that switch.
So I took that decision.
You can or cannot, depends on you.
Is prompt digitizing better or AI developer
to spend time with respect to learning curve and growth?
AI developers, long story short.
I don't even know what prompt digitizing means.
It just seems like a fad word to me at the moment.
Maybe it changes in the future.
Why did backpacks use regular on Redux?
That's what probably the team was comfortable with.
That's what whoever was writing the logic shows and then they just went to it.
Is server action in NextJS 13 an example of a server side event?
What are the pros and cons over WebSocket?
## [95:30]
Server actions in NextJS 13.
Let's see.
I have no idea what this is.
Server actions in 13.
That's a long story.
I don't know what these are.
Create a server action by defining a synchronous code in your server.
Now, this seems like
If your client click a button is clicked,
that request goes out from the server.
Like making sure your,
if your client clicks on button,
that request doesn't go out from their browser,
but goes out from the server is what I can understand.
I could be wrong here.
The first time I'm reading about server actions,
but it seems like this is what they do,
## [96:00]
which seems significantly different from WebSockets.
NextJS indicates the React action provides for server mutations.
It just seems like a way for you to,
you know,
mutate data from the backend.
I don't think it's related to WebSockets.
Am I wrong on that or am I right on that?
Does anyone know this?
Question is,
is server actions in NextJS 13 example of server-side event?
If yes,
what are the pros and cons?
I don't think it's a server-side event.
I think it's...
All right.
Yeah.
Okay.
Cool.
Cool here, guys.
Yeah.
Yeah.
It seems like just a way to send requests from the backend.
All right.
Cool.
I'm happy to open source my NeoWim plugins.
It's just literally the raw NeoWim profile.
## [96:30]
Sorry.
LazyWim configuration.
Plus I had some snippets on top of that for me.
I'm happy to just open source.
And probably literally there's a video on it.
VS Code vs. LeftStone vs. EndWim.
If you are choosing anything.
So you start with whatever you're comfortable with.
Most people, that is VS Code.
It is almost as good as any other thing.
But as you go word more senior.
It makes sense for you to move to NeoWim.
WebStorm goes in Beechmas, Negaldo.
You don't need...
Don't worry about WebStorm.
Stay in VS Code.
Directly move to NeoWim.
Whenever you think you have,
you know, a month or two of slow coding.
But, you know, learning a new editor with you.
For one month, you'll code a little slowly.
But then eventually you'll think...
I mean, I'm in the middle of that month.
So it'll take some while for me to get at the exact number.
## [97:00]
After this point, it became very fast for me.
But yeah, I'm happy to share that.
I'll probably put up as a YouTube video as well.
Cool.
Thank you, everyone.
I will see you guys tomorrow.
When we discuss distribute WebSocket service.
Bye-bye.
Good night.
