# 23.1 | WebRTC

## [00:00]
now wow it's been six months um or close to that since we started the zero to one journey this is
the last week for zero to one folks um so if you was in zero to one um thank you this was a lot of
fun um the advice will remain the same just keep now complete whatever backlog you have and then you
know um move over to the other side start doing a lot of things in other people's projects on your
own rather than you learning through the cohort um today we'll be doing a bunch of web rtc um
we'll basically try to understand the basics of web rtc um we have already done this fairly well
in a youtube live stream although this is very ad hoc what was done here by ad hoc i mean you
know i was just coding not explaining much um but pretty much what we're doing today it's very
## [00:30]
similar to what has been done in this live stream live um there's the code from this live stream
right here um that you can look at in case you want to take a look at the code and then you know call
it for today um if you want to learn it from scratch slowly slowly slowly understand some more
fundamentals of web rtc in a beginner friendly fashion then feel free to stick around we'll be
doing a bunch of this web rtc stuff from slide one to slide seven ish seven to eight and then slide
nine is an important one which you know you know if you don't want to go through all the basics then
feel free to just watch it during the recordings but this slide will cover the other architectures the
primary architectures of using uh web rtc today what we're learning today peer-to-peer web rtc
isn't really used for a zoom like call or you know anywhere for example we're going to add
## [01:00]
web rtc to chess if two people are playing a game they should be given an option to see each other
we might also add it to ab.xf.com if you want to ever ask a doubt on a video you can let's say for
example you know click a button that says ask doubt um on a specific video you know and a ta pops up
this is not happening i'm just saying this is one use case that might happen um so you know if i had to
build both of these i will not use the architecture we're discussing today the architecture we're discussing today is what we used to be used in 2012 2013 2014
um when you know the more modern architectures weren't a thing but when google meet came zoom came
the new architectures that we are discussing here in ninth the ninth slide are what are used um so you
## [01:30]
know i'll discuss this a little bit but i will create a prr i'm sure someone else will on the chess
repository to add a video communication to it if two people are playing the chess game and then you will
look at that code to see it it's not if you understand today's class if i'm being honest today's class is
what is highly convoluted by convoluted i mean you know number one you will have to learn a lot of
things number two you will you know have to understand a few things that you can completely
ignore if you go to slide nine the modern architectures the model libraries that have
been built on top of those modern architectures sort of hide a lot of webrtc stuff from you but today
since we're doing webrtc from scratch we have to sort of deal with all of that webrtc jargon which
basically is the second slide you know things like a signaling server what is done what is what are
## [02:00]
ice candidates and all of these get hidden if you use an external library like we've mentioned here in the
ninth slide uh a library like you know media super bio so you can choose you know which one you want
to do for me i personally did a little bit of this peer-to-peer webrtc and then directly dive into
other architectures basically the company i was working at the very first company i did webrtc in
they had directly you know used this specific library called media soup so most of my learning
directly happened through this library later down the line when i was you know interviewing at other
companies is when i sort of read about all of this jargon to prepare myself for an interview
## [02:30]
but you don't really need it to build the right thing on day one you can just go through the
documentation of these libraries and understand it that's a brief overview of what we're
covering today um today we'll try to go through this we'll try to build a basic peer-to-peer
application basically an application very similar to this omegle uh thing that we build
built on the live stream uh where you know one person can send video another person can receive
video and vice versa um and tomorrow most probably we'll try to set up the chess repository locally
and integrate this code over there that means you know we'll try to number one understand how to
set up the chess repository number two understand how to start it locally uh and you know integrate
another code base in it um and then you know test it out see if it works things like this
## [03:00]
cool that's it for this week um decent wish of bit of an overview let's get into it let's understand
webrtc um i mean yeah let's get into it why webrtc to begin with um why should you learn it and the
answer is you know you don't need to uh webrtc isn't a hot field anymore as hot it used to be
you know back in 2020 2021 all the hot companies that raise like crazy for example hopping gather
town um airmeet 10 different companies everyone was raising left right and center uh if you built
anything closely related to real-time video um they haven't had any round funding around in the past
three years and you know they're still going on that runway and they're very overvalued so you know
they don't hire as aggressively as they used to but there still are companies out there and you know
## [03:30]
recently i was looking at one of the one of the names that i mentioned one of these companies
this page and you know they had two openings for senior video engineers so webrtc niche knowledge
is still probably you know a good way to get a remote job because number one there is zero competition
there well at least until we discuss it today um because not a lot of people want to do it neither
do people know about it webrtc isn't a thing anymore and number two you know the companies that have
raised millions and millions of dollars they still have run way of a few years at least the next
three four years so they will still invest in webrtc engineers um another good company that comes to mind
is lifekit over here that's probably one of the good companies that have done really well um so you know
life kit is also open source so you can look at their code base and you know if you feel like
contributing contributing that probably that i would do that if you know i wanted a high paying remote
## [04:00]
job today um wasn't getting one anywhere because of competition slash no one is hiring i would you
know find one of these open source projects that have raised um are currently doing well and you know
contribute to them lifekit is just one such repository like it is written in go so you know none of the
code knowledge is going to help there a lot because you know we have not discussed golang which also
means again there might not be a lot of competition cool let's get into it webrtc is the core
slash only protocol that lets you do real-time media communication from inside a browser now
real-time media communication is a nuanced term real-time communication also means a live match
## [04:30]
but specifically the real-time communication we are talking about today is a sub second live call
which means the time it takes for my audio to reach you is less than one second probably a few
milliseconds the reason that is the reason i emphasize on this so much is because there are other
protocols like hls being one where if you know you can have a three to five second delay a lot of
times when you're on a youtube live stream you will receive hls video from the other side you will not
receive webrtc so webrtc is used in live calls that includes things like google meet a zoom call
a lot of times in some games these are the common examples of where webrtc is used where is
webrtc not used even though it is a live thing number one cricket matches number two a twitch stream
## [05:00]
or a youtube live stream because over there a five to seven even ten seven latency is fine if the
game comes a little bit later but webrtc you know is very expensive basically if you have a
million people in india currently um watching a match you probably don't want to do it over
webrtc because even though you get a lot of low latency you also get number one extremely high prices and
number two uh the chops are really high versus if you use something like hls which is a another
protocol um it stands for http like streaming it has http in the name um so you know if you use
h ls then you get some 10 second um delay but it is good for things like cricket matches because
## [05:30]
you get prime quality if you use something like webrtc you get 0.1 second delay something like that
basically you and i currently on webrtc called use for live you know basically gmeet kind of things
for omegle when both the sides need to interact currently if you look at it you and i don't need
to interact we don't have a two-way channel open so we could also use a protocol like hls but since we
want the latency to be low if you ask me a question in chat i should be able to immediately see it
which is why you know even in our call right now we're most probably using my bartc these are the
## [06:00]
common examples this is a live video where we've implemented everything from scratch we're just learning the same
thing in a more toned-down fashion today let's understand some webrtc um you don't need to as
i said a lot of these things if you don't understand it is fine um but if you have an interview if you're
going for an interview for a video engineer then you need to know these terms there is a book
called webrtc for the curious that you know deep dives into all of these so if you want to really
learn it for an interview go here generally though you know if you just want to create a video
application even the most scalable video application you can do it without you know understanding all of
these things number one webrtc is a peer-to-peer protocol this is an important thing when
## [06:30]
webrtc was built it was built like this here two browsers will directly send each other media this
is the person who's producing the video and the other part is receiving it there is no server in
the middle it is going directly from here to here this might sound very confusing because until now we
have learned what we have learned about the client server architecture where if you ever want to send
data to even someone else if this is person one or browser one and this is browser two if you ever
want to send them any data we have sort of created web sockets servers we have created http servers
## [07:00]
never have we done here i am able to directly send data to the other side we are able to connect
in a peer-to-peer fashion but webrtc is that webrtc was built for you to be able to send media
directly to the other side why because video is very expensive um and you know if you're relaying
all the video through a server the cost gets very high very quickly with which is probably one
reason i'm sure there's another reason whoever created webrtc you know thought of peer-to-peer as
as the common architecture here and so if the question ever asked you is is webrtc a peer-to-peer
protocol the answer is yes can you without a server talk to another side can you send your
## [07:30]
video directly from one browser to another yes how do i find the other browser is it also hosted on
you know api.100xdevs.com is there some url i can go to how does browser one know where to send the
video that is a good question we'll be coming to that very soon but the thing to know is okay webrtc is
a peer-to-peer protocol this means that you can directly send media to the other person without the
need of a central server there is a call out here you do need a central server for something else
but not for final media communication this is why you might have heard okay you know ninja who's a
famous youtuber ninja's location got leaked because he was on omegle why because if this was ninja's
## [08:00]
machine browser ninja browser for those of you who don't know he's a streamer on twitch or something
um and you know he was directly sending his video to someone random on omegle so other person
and since the other person was receiving the media directly from here he could sort of figure out
the ip of ninja and since he was able to find the ip of ninja he sort of was able to
find the location so this is why people say it's a little insecure also to do this and you know
whenever you're on omegle people can a lot of times find your location because they can find your
ip why can they find your ip here because you are directly sending them media so they can inspect
where is the media coming from and find the actual ip the same doesn't happen um if you
## [08:30]
have a server in the middle if two people are communicating through a server both the parties
only know the location of the server neither of the party knows each other's location so that is what
peer-to-peer over here means we will eventually see how you can you know see the other side's ip as
well and you know if you ever want to hack basically if you're on omegle and want to fool someone
you can find their ip and how that's very very easy to do let me quick give a quick brief of where you
should go you should go here to do that in case i forget you can go here and find the ip of the
other person now i'm going to contradict myself a little bit you actually do need a server you don't
need it for media communication but you need it to tell the other side hey this is my ip address as i
## [09:00]
said since ninja was sending the since let's ninja needs to send the video to the other side and vice
versa it's a two-way call so both the parties are sending each other video they need to know the
location of the other person it's like knowing their address where do you reside where should i be
sending all of my video packets so before they even create a connection when two people come on a
website and they want to you know talk to each other they first need to exchange their address now
what does address mean here we'll get to very soon but they since they need to both send each other
## [09:30]
something first before they can connect directly to each other we do need a central server if you
don't want a central server you can also you know write your ip on a piece of paper and give it to
your friend and or mail it to your friend your friend will receive it and then you know they can
write their ip and mail it to you doesn't matter the point is both parties first need to exchange
something and a server an http server a web pocket server is just a easy way to do it or the most popular
way to do it here before they're able to connect to each other let's say you want to uh talk to your
friend you need to know their phone number right let's say you don't have their phone number what will
you do you will probably mail them hey what is your phone number and they will revert back with their phone
number and then can you actually call them so this process is just sharing your phone number with
## [10:00]
each other telling each other hey this is my ip 192.191.2.3 let's say and the other party saying
hey this is my ip 191. some random number exchanging this through a server and then you can just kill
the server once this exchange has happened you don't need the server anymore you stop the server
still both the parties will be able to communicate with each other because they have once
exchanged their address each other this server that signals to each the side their address it
actually signals a bunch of other things as well and just keeping it simple here the thing that's
exchange the ip they exchange a bunch of other things this server is called a signaling server
## [10:30]
so is web rtc a p2p protocol yes do people directly talk to each other yes do you need a server in the
middle yes you still need a server by to exchange the ips to let both the parties know okay this is my
address this is my address now let's create a connection let's call each other and you know
we can send each other data directly now we don't need the server but initially we do
so for bootstrapping your web rtc call you need a signaling server that is what a signaling server is
third jargon to learn is something called stun which stands for session transversal utilities for
nat maybe before that you should understand what nat is how many of you have done a computer network
class just to i mean if you want to be diving deep into this but do you know what nat is do you
## [11:00]
understand network address translation 50 50 70 no 65 no yeah so basically there are limited ips in
the world uh and you know um you don't need to know this if you don't know this is fine but basically
whenever you if let's say go to what's my public ip it says your public ip is 1.52.127.90 it is this
but a lot of people might have this public ip if i am currently in a hotel you know all of us in the
hotel will most probably have the same 192. whatever that ip was 1. this is our public ip for a lot of
## [11:30]
people in this hotel and we have a router basically that we're all connected to um so i actually go
through router which probably is the router of the hotel and so does another party and so does another
party and network address translation nat stands for here we publicly told everyone for every person
okay this is the ip but this ip is for this person also this person also this person also so whenever
i try to create a connection this router knows okay the connection that was made on port 55991 was for
## [12:00]
so if someone tries to connect to this ip code 55991 send it to her and similarly if you know
a different connection was made on a different port if there's an incoming connection that comes here
send it over here so basically that lets you drill down ip addresses there are limited ip addresses
in the world and you know there might be a router that a lot of people in this hotel are connected to
that has a public ip and it internally maintains an address table gets at this specific ip uh you
know or this specific port specifically in case of web rtc this specific port is being accessed by this
machine and this specific port is being accessed by this machine if there is any incoming data on
this port send it here send it here send it here that's a brief about knack um and you know why
## [12:30]
web rtc discovery becomes complicated why does web rtc discovery become complicated what does even
the about discovery mean i mean if i am trying to send my video to someone now that other party will
get what they will get my public address whatever this address was when i open the website they will
get this public address when they try to send me media it needs to go to me and not to other people
which is why you know this sort of becomes important uh because a lot of people have the same public
ip stun specifically gives you back your publicly accessible ips it shows how the world sees you
basically i went to this website right now right what's my ip.com and it showed me my ip similarly
## [13:00]
what if i did not have to go to a website what if i could go to some other server
which is usually called a stun server and ask it hey how do you see me i just sent you a small
request can you tell me what ip you received it from and then the stun server can respond back
with hey this is your this is where your request came from from this specific ip and this specific
port that is what a stun server is used for why do we need it in web rtc because before i tell
the signaling server before i tell the signaling server okay hey this is my address i myself need to know it
right i myself need to know hey what is my address and then i can tell the signaling server this is my
## [13:30]
address please discover me here then it can forward it to the other side you might ask why can't the
signaling server itself figure out what my address is that is a good question and the answer is the
signaling servers is not able to get all the addresses of a machine every machine has multiple addresses
as i said this machine probably has a private address as well something like 172.1033.4
and all of these machines inside the hotel can talk to each other with this private address
but if this person outside on the internet somewhere in the us tries to connect this private address
it won't be able to reach me so every machine has multiple addresses it can be addressed from or it
can be reached from my next person room number can reach me on 172.1.33.4 which is like a private
## [14:00]
ip address but someone from the us needs to receive or send me data they need to send me data here
you need all of these candidates these are called ice candidates you need all of these candidates
and a stun server sort of pulls all of these out for you a good way to test your own ice candidates is
go to this website which is a commonly used website for web rtc debugging
the title says trickle ice it basically will trickle all your ice candidates to you it will send you
back all of your ice candidates google has a very famous stun server that they've given out for free
so anyone all around the world can just connect to this stun server this is the address for it
## [14:30]
stun.l.google.com 19302 this is the address of what server the address of a stun server that's
publicly available because it's such a cheap thing to do google gives it out for free you can also
create your own you can also use someone else's this is the one stun server i've put if i click on
gather candidates here it will show me two candidates if you remember this was my public ip it is saying
harkirath 1.52.127.90 this is one address port combination you will receive data from if anyone
sends data to this ip this address you will receive it if anyone sends data to this very weird looking
address and port then also you will receive it these are my two candidates that i can now send to the
## [15:00]
other side that i can now send through the signaling server to the other side okay this is where you can
find me and that is what a stun server does we'll take a pause here because i think i've said a few
things together but let me recap everything how does a web rtc call happen number one you go to
a stun server and ask for your ice candidates what are ice candidates a bunch of ip port combinations
on which you can be discovered on which people can send data to you then you tell a signaling server
a node.js websocket server a node.js http server okay these are my ice candidates other people can find
## [15:30]
me here please send it to my friend over here so that they can directly connect to browser 2 does the
same thing it hits the stun server gets back its ip port combinations and sends it to the
signaling server which sends it here now both the sides know the address of each other both the
sides can find each other on the internet and exchange media that is how the peer-to-peer connection
is made now if you even kill the stun server you kill the signaling server doesn't matter both the
parties have exchanged their ip ports they can directly send each other media that's a brief of
initiation of a call there are a few things that come afterwards as in how do you send video
but do we understand this much do we at least understand stun signaling and peer-to-peer
## [16:00]
thought of 81 let me look at qna for just three more minutes and then we will proceed
let's see what it says can we use web rtc and websockets in a single project yes you can
only people connect to the same public ip and talk to each other it's private ip how are multiple
ice candidates recap that please so there are multiple ice candidates as you can see you know
there are two this one and this one this one is my localized candidate if i go to my terminal and if
i type oh if i type ping this specific address you will see it gets translated to 172.8.2.252 this
## [16:30]
is a private address anything that starts with 172 or 192 is a private address this is for everyone in
my hotel so that they can directly send me media here they don't have to go through the internet this
is a smaller private key that i can share with everyone in the hotel if i try to you know open my
web rtc call on my phone on the same hotel wi-fi as my this thing then this will be the chosen ice
candidate but if this fails then web rtc will fall back to this side yeah this did not work
let me try this ice candidate and since this store is on the internet this will work um that's how you
choose that's how web rtc chooses boost and send all your ice candidates to signaling server or only
## [17:00]
the public ones it sends all the ice candidates but not to the signaling server it sends it back to you
it is your job to forward those ice candidates to the signaling server you don't understand why
signaling server can't identify the ice candidates because that's not a protocol you can actually do
it this is there are discussions here in companies here we should do it directly on the signaling
server stun as a protocol pulls out the ice candidates so you will have to start a stun server here
that's all if you do that yes sure you can you know directly pull out ice candidates here most of the time
signaling servers are http servers or web socket servers so they don't have that protocol running
the stun protocol but if you do run it then sure you can do it in the same place what is stup no
idea recap recap recap recap okay quick recap let's say you want to call a friend let's say you want
## [17:30]
to call a friend how will you call them you will number one ask atl hey what is my number sorry i
forget i forgot i forgot and atl will tell you hey there you go your number was this 7060-33333 then
you will be like okay i need to send my number to my friend so let me post this number via you know
either gmail or physical post to my friend it reaches your friend on the other side now your
friend has your number and then your friend does the same thing your friend asks atl hey what is my
## [18:00]
number and then atl tells him bro you got a sim from us a few days ago your number is 7060-444444
and then this guy says hey i should probably send back my number to my friend as well let me post it
over here and send it here now both the parties have each other's number they can directly call each
other even if the atl service is down now it is fine the number has been exchanged even if the postal
service is down it is fine the number has been exchanged between both the parties that is one way
you would call your friend and similarly in case of web rtc number one you ask a stun server hey can you
tell me where did you receive the request from you i'm sending you a request just tell me if you
## [18:30]
received it from a public ip a public a private ip send me all that information you get that
information back and then you the browser itself forwards that information to forget signaling a
simple web socket server yeah these are my candidates please send it to the other side this is my phone
number please send it to harkirath you might know harkirath's address because he's also connected to
you from a web socket connection you forward it to the other party other party does the same thing
asks for their address forwards it to you now you both have each other's address you can start sending
media to each other that is what stun signaling and peer-to-peer means
hopefully that is clear now this is the finalized candidate that i saw on my side you should try
## [19:00]
to create your own you'll probably see something similar let me go to the rest of them and then
we'll do another poll and if you need it happy to you know because this is a slide that will take
most of the time after this is just coding ice candidates i discussed this a little bit here
these are my candidates for other people to connect to me now they will try from the first one
because you know that's the easiest one over here they also have you know some sort of priority for
example i think here 126 means this has higher priority and i think the higher the priority number
the lower the activity something like this but basically you always attach a number to an ice
candidate as well so the other side will first try to connect with the higher priority ice candidate
## [19:30]
and if that fails it will move over to the lower priority candidate so on and so forth it will try
each and every ice candidate of yours until it is able to create a connection what if it is not able
to create a connection totally possible then it just fails like the web rtc protocol tells you in an
object a connection period or something like that what are ice candidates are potential networking
endpoints that web rtc uses to establish a connection between peers each candidate represents a possible
method for two peers to communicate usually in the context of a real-time application like video call
each candidate represents a possible method for two devices to communicate two devices might
communicate from the first one might from the second one based on you know how close they are
## [20:00]
if i open literally two tabs on my machine then they can connect through a third candidate as well
127.0.1 they can discover each other directly on the local ip as well so you know depends on how
far the other person is from if they're in your same network they'll probably use a closer
ice candidate if they're on a very far network installed you know they'll use your public ip to reach you
if two friends are trying to connect to each other in a hostile wi-fi then they can get to their
private router ice candidates if two people from different countries are trying then they will
most probably connect by this public ip address that is what a ice candidate is sort of discusses
you know in the last point as well two small things after this three may be turn server offer
## [20:30]
answer sdp4 yeah a lot of things okay let's understand turn server even if you don't understand
this this is fine um but a lot of times your network doesn't allow media to come from browser too
even though you guys have changed your numbers with each other if you try to send each other data
it won't happen why there are a lot of reasons one big reason i can already tell you is you know
when you hit the stun server and you're you got back this specific ip port combination your router
expected data to come from this stun server but if you share this candidate with another friend and
they send you data your router blocks it your router is like no this data was supposed to come from the
## [21:00]
stun server this candidate was shared with the stun server why is this data coming from the us this
data was you know should come from wherever the stun server is let's say india so depending on how
restrictive of a nat you have how restricted of a network address translation you have your router
might block incoming requests so you might not be able to directly connect to the other side
which is where a turn server comes into the picture what is a turn server it basically gives you a
bunch of extra candidates if i along with the stun server here add another turn server which how do we
create a turn server we can eventually discuss or you know we don't need to say because you don't need
## [21:30]
turn servers for 95% of the calls for 5% of the calls you have to fall back to a turn server but
basically the way to introduce a turn server is as simple as deploying a turn server and then adding
an address here and then when you click on gather candidates you will see a bunch of turn
server candidates here as well so the other party the other side basically this is your
turn server the name itself says turn because it sort of turns media around and you know two
people that are trying to directly connect to each other they have each other's candidates
let's say you know 1.5.2.3 and then some private address like this they will also have a third
## [22:00]
address which will be you know the address of this turn server let's say this turn server is
deployed on aws and its address is some 5.5.5 they will also get a third address care if none of these
work then here is a third turn candidate just send data to this guy i will receive data from it now
it's no longer peer-to-peer it's getting turned through a server but there is nothing you can do
because your network is very restrictive it is not allowing the other party to send data so what is
a turn server it is a fallback when you are not directly able to talk between machines for 95% of the
## [22:30]
calls it will work for 5% of the calls people are in restrictive networks if everyone you know is in
a college that does not that has a very restricted nat nat also has types like if you really go through
the nat protocol it has like a bunch of types i probably forgot the names but you know strict
nat blues nat something like that and even if you have the most strict version of nat in your college
campus then you know you will most probably fall back to a turn server you will not be able to
directly communicate with the other side that is what a turn server is do we need it today no do we need it
usually yes you should have a turn server and it's as easy as just you know whenever you're
creating a web rtc connection along with this turn server you specify another turn server and you're
## [23:00]
good to go you don't need to do anything fancy everything else just works you just have to
introduce it in one place offer and answer these are terms that you know just web rtc terms it just
means the process of the first browser sending their ice candidates to the other side is called an offer
which basically means if you know two parties are trying to communicate after they have gotten their
ice candidates the party that initiates the connection the party that is the first one to tell
the central server okay i want to create a connection here is my ice candidate creates an offer it is
offering a connection the other side receives the offer and creates an answer and responds back here
## [23:30]
here is my ice candidates so these are just terms um but you know come up will come up eventually so
i introduce them here what are the two terms offer and answer um the party that is initiating the
connection creates an offer the party that is responding back creates an answer how do we know which
party initiates which party responds back the answer is usually the party that is sending the media
which means sending the video or the audio initiates the offer the party that is receiving it initiates
the answer here what if both the parties are sending data then you create two web rtc connections
i repeat if if you have if you have a one side communication which means you know you have a
## [24:00]
cricket match this is a cricket server that is just sending data to the other side data is going from
here to here nothing is coming back from here to here in this case this guy will create an offer
this guy will create the answer but if both the parties have to exchange you have to create two web rtc
connections first one will have the offer over here and answer over here second one will have the offer
over here and the answer over here so what have we learned we learned one very important concept in
web rtc or it is less of a concept you can still do a single web stock web rtc connection and share
data from both the sites but usually you create two web rtc connections if both the sites want to send
## [24:30]
data so there are two people sending each other data there will be two web software connections
sorry web rtc connections and you know this will be the offer for the first one this will be the
offer side for the second one this one probably went over some people's head maybe not for other people
but today the implementation we're doing is one to one one way which means you know one
party sending one party is receiving so we don't have to worry too much about two web rtc connections
the thing that we did in the live stream on youtube we had two web rtc connections there
and you know both the sites pretty much had basically if you opened about colon web rtc you saw a bunch
of boxes here uh not just one because you know there wasn't a single connection there were two
## [25:00]
connections so you saw a bunch of things here if you go to the live stream you'll see but let me not go
there all right feel like this is a lot of theoretical stuff and you know some of it might be going over your head
which is fine i will recap everything from top to bottom before we proceed to the next slide
let's do two more things sdp session description protocol and rtc peer connection and then we're
good to go um then i will summarize everything and go from there sdp session description protocol is
actually the thing that both the parties share i lied to you a little bit i said both parties share the
ice candidates they do share the ice candidates if you look at the sdp in the end it has if you look
at a small one here it has four candidates here here i'm available on this ip this port this ip this
## [25:30]
port this ip this port so on and so forth so it does have the ice candidates it also has a bunch
of other things here i am sending you audio i am using rtp as the protocol uh this is the ip address
it might be coming from so on and so forth sdps are very hard to read and if you're going for a
very senior role then you have to you know understand it top to bottom most of the times it is fine um
but the sections that an sdp has the important ones are the candidates that you're sending to the
other side okay you can discover me here and what media you're sending are you sending audio are you
sending video are you sending two videos because currently i'm as you can see i'm sharing my screen also
i'm sharing my camera also i'm sharing my audio also so for my sdp i will have two video sections
## [26:00]
like this and one audio section like this so very long very complicated sort of a text that you
send to the other side you never send ice candidates i kept on saying you know you share
the ice candidates from the other side between two sides but what you really share is a very long
file called the sdp if this is the signaling server after you've gotten your ice candidates from
the stun server
you get your ice candidates from here then you send what to the signaling server you send an sdp
you do not send your ice candidates you send your sdp the sdp of course has your ice candidates
## [26:30]
the sdp reaches the other side it creates an answer the answer also is an sdp you get it back
and then you know then you can talk to each other so what does sdp stand for session description protocol
it is a description of your session and what does it contain it contains a bunch of things the
important ones being your ice candidates what media you want to send what protocols are you using
to encode the media to decode the media what do you mean by protocols you might have heard of h.264
or av1 maybe you've heard of it maybe not but you know whenever you're sending video to the other side
you don't send 30 frames every one second here there you go this was frame one this was frame two this
## [27:00]
was frame three you send encoded data there are some very nice protocols out there that you know
make video transfer much more compressed by just sharing the diff if there is some diff between
frame one and frame two that diff goes to the other side rather than you know 30 frames one by one
going to the other side so telling what specific protocol you're using is also you know shoved over
here that is what an sdp is do you ever open an sdp you do when you have to do very hardcore debugging
if you you know are not able to see video from the other side then you open this and try to figure out
what's wrong most cases you're fine lastly rtc peer connection this is very similar to how we have
## [27:30]
used fetch in the past we have used web socket in the past this lets you send an http request to the
other side this lets you initiate a web socket connection with a web socket server the thing
that we're learning today is peer connection object or rtc peer connection object this is a class that
lets you you know basically create a bunch of web rtc things create an offer create an answer get your
ice candidates everything this is your variable in the browser that hides a lot of the complexity from you
and you know simply gives you back the offer that you can send to the other side simply gives you back
the answer that you can send to the other side so on and so forth you don't have to worry about
writing the protocol yourself very similar to we never worried about you know writing the web socket
## [28:00]
client ourselves we just got it in a variable here similarly we get this in a variable as well
all right let's do a quick check before we move on to the code um this should be slightly easy to
understand when we reach the code um but yeah how are we doing um so in 45 minutes so we should also
take a break at some point doing pretty good okay 75 that is fine let's answer some questions for 15
minutes and then we will move on to the coding bit the next slide is the yeah next slide onwards we're
just going through the implementation writing some code if you want to directly look at the code right
out locally the code is already deployed not deployed it's present here on this github depository let me
## [28:30]
paste it in chat so if you want to just read through the code understand it yourself feel free to if
you want to do it with me just wait for some time let's do 15 minutes of q a and then we'll go from there i'm
opening the q a section and reading things from there go to the bottom here are turn servers and
stun servers the same if not then how are the browsers allows the turn server the second browser is not
allowed turn servers and stun servers are not the same if not then how does the browser allow turn
server if second browser is not allowed oh great question well great question someone said here you
said this is the turn server and you know this is your browser one and this is your browser two you
## [29:00]
said you need the turn server because browser two stops incoming data from here but then why does it
not stop incoming data from the turn server and the answer is browser one got the candidate itself
from this turn server if you remember i said in this specific website you can put a list of stun servers
you can also put turn servers here which means the ice candidate that you get back is from the turn
server and if the media is also coming from the turn server then it won't be blocked right the reason
for the block happens can you get your ice candidate from the stun server but receive data from the browser
## [29:30]
so your router is like yeah this specific port was opened for the stun server why is the media coming from here
but if you got your ice candidate itself from the turn server and the media is also coming from here
then why would the router stop router was like okay wherever the whatever i created the initial
candidate for i'm receiving the data from the same place so that is that is why turn works and you
know stun doesn't does web rtc only use for peer-to-peer one-on-call then which protocol is for
group call still web rtc but you use a different architecture called sfu which is discussed in the
last slide why is the protocol udp while getting ice candidates from the server because udp is the most popular
protocol to do video communication right if you want to send data to the other side you would want to send it using udp you can force
## [30:00]
tcp as well um this specific website doesn't but you know i can create a turn server that restricts with
just tcp connections you can do web rtc with both udp and tcp but you prefer udp because you know
video may udp makes a lot more sense even if data gets lost it's fine you'll just see a chop
and then you know everything will be fine does turn server become expensive you said media on server
expensive i said media on server is expensive does turn so in what context so to answer your question you
can't do anything about it turns over even if you get expensive there's nothing you can do
uh to answer your second question i said media does become expensive but you know it's only five
percent of the traffic so you should be fine when i said media on server becomes expensive i meant you know if this is an ec2 machine
## [30:30]
the bandwidth that an ec2 machine the bandwidth cost of an ec2 machine is really high you get free
bandwidth for you know 10 gb 100 gb something like that which is okay for websites but if you start
to send media over an ec2 server it is when it gets very expensive um and that will happen there's
nothing you can do about it unfortunately it turns over you know deployed on digital ocean
has cheaper bandwidth costs and you know um it doesn't matter since only five percent of the people
are using it use a cheaper cloud two offers means that two web updates connections over two
eyes two different eyes candidates that is correct so we need two eyes candidates on the way to the
communication yes you will ask for one set of basically assume this i click on this i get my
first ice candidate i create one connection and then when the other side sends me an offer then
## [31:00]
also i click on this i get another fresh ice candidate as you can see the port changed and then i send
the other ice candidate to the other side reshare screen i'm going to catch you reshare screen
uh so that in case of current zoom calls suppose 500 students are live so there are 500 web rtc
connections so when you're using zoom you are most probably using something called an sfu so
if this is harkirath is actually sending his data to a server a zoom sfu and then this sfu is most
probably sending data to another sfu this is what a distributed sfu is and then you know you guys are
## [31:30]
all 500 people are receiving data from these uh three servers basically and if the number becomes a
thousand a thousand people join then they will just add another server that this sfu will forward
my video to which will forward the video further to more people now what is an sfu we'll get to eventually
but for calls where more than five people have joined peer-to-peer does not work in current call
for example 500 people have joined peer-to-peer will not work because then harkirath will have
to send video to 500 people my hotel wi-fi cannot handle that i cannot have 500 my cpu also cannot
handle that you know sending pushing out so much data so in case of a call where there are more than
five people peer-to-peer does not work which is a different architecture which we'll get to in the
last slide but that's the answer question what if one person is connected with vpn the other person
## [32:00]
will see that or the first person they will see vpn is connected how does web rtc work when okay same
question if you have a vpn the world discovers you a different way and you you know get your vpn ip and all
the data also gets routed from there um does zoom use web rtc as well how does it protect the ip
information sfu if you have a server in the middle you will get this address of the server this server
this server you will not get harkirath's direct ip it gets hidden in this central server which is why
i said you know zoom everything other call has a different architecture where this isn't a problem
should we not learn rtc if you don't want to go for rtc in a job should be fine web rtc you mean
## [32:30]
about to see yeah yeah unless yeah probably not um why do you need turn server repeat please sure turn
server says i did sort of try some browser one browser two stun server signaling server
i asked the stun server hey what is my ip stun server says your ip is 1.2.3.4:5555
i tell the other side this is my ip the other side gets my ip the other side tries to send me data
but my router over here blocks it my router says yeah this specific port was open for the stun server
## [33:00]
not for browser 2 i will not let media from browser 2 in and hence you use a turn server you ask the
turn server what's my ip turn server turns you some ip you send it to the other side and this ip is now
the ip of the turn server which means the other side is now going to produce media to the turn server
and this media will come to me from the turn server now the router won't block it because the router is
like okay i opened this specific port for the turn server and this is where the media is coming from
so when you have very restricted networks is when direct peer-to-peer connection will fail and you
will have to send data through a turn server what's that video call my picture depends most probably
## [33:30]
i would assume i don't know i don't know if they have a peer-to-peer we can confirm it if you know
a whatsapp opens over here and then you and i come on a call and i go to about colon web rtc
and if i can see your ip that means they don't uh i don't know if they use if they do peer-to-peer
if they do sfu probably do peer-to-peer um i've thought of this ones i think they do peer-to-peer
i could be wrong which means you know this ip can be fetched um yeah
okay this is a bunch of questions unrelated to web rtc so i'll cover at the end uh let me do a quick
## [34:00]
recap from top and then we'll go from there web rtc is a peer-to-peer protocol what does that mean
if there are two browsers they directly send each other data or video in this case you don't need a
central server after the connection between the two browsers has been made but before the connection is
made both the parties need to exchange their addresses with each other exchange their ice
candidates with each other exchange where can the other party send the media which is what is happening
over here that's what a signaling server lets you do it's not something special signaling server is
just a simple web socket server and http server that you create that takes the sbp from one side and
## [34:30]
send it to the other side takes the sdp from here send it to the original side stun is a server that
you hit to get your ice candidates so that you can tell the other side hey discover me here that is what a
stun protocol lets you do or stun server lets you do you are using the free stun server by google you
can create your own to get you know more set of uh candidates and when i try it locally i get two
candidates one a local candidate and one you know a more publicly available candidate if you and i
currently go on a web rtc call then most probably we'll be hitting this specific other ip that's
where you'll be sending me my media ice candidates basically all of these candidates that the stun server
tells you that you can receive media on are called ice candidates and lastly a turn server which if you
## [35:00]
don't understand the deep details of it the high level is yeah for some reason from time to time a peer-to-peer
connection cannot be made what is that reason short answer is restricted network or restricted in that
but long answer you know it's fine even if you don't understand that it's fine the goal
the goal is to understand why you need a turn server the answer is sometimes peer-to-peer connections
cannot be made when they cannot be made you relay media through a turn server and yes this does get
expensive even though less than two three percent you know five percent at max of your audience comes
through a turn server the bandwidth costs for you know media to go through an ec2 server
are really high the bandwidth costs for the website if you go to app.xf.com you just ask for an html file
## [35:30]
from an ec2 server that is fine but if you make media go through an ec2 server that gets very
expensive which is why you know turn servers are expensive but what will you do there's nothing you
can go over most of the time this is your cost also this is your only cost why because signaling
server you can put on a small machine and all the media communication is happening peer-to-peer
so that's why webrtc is actually a fairly cheap protocol if you're doing it this way you only have to
pay for you know turn servers this remains the only expense if you ever have you know an application
that has peer-to-peer webrtc lastly um we discussed sdp which is you know the actual thing that gets
exchanged between both the parties it's a very long file which if you don't understand it even i don't
## [36:00]
understand it was asked in an interview field this specific file is very hard to understand you know
unless you really want to understand the core of webrtc um i would say you know you can count the number
of people on fingers who understand this very well um and but if you want to understand from high
level what does it have it has all your information this is the media that you want to send these are
the ice candidates for the other side and that's how the both the sides know okay so this data is
coming i have a video coming over here and uh i might have an audio coming from the other side
and this is why i should try to connect to the other side and lastly rtc connection is going to be your
savior because everything that we have learned you can almost ignore if you you know because all of
that complexity gets hidden behind this real-time communication peer connection object it's also
## [36:30]
called pc from time to time or you know pc is the variable that you use for it or peer connection
basically is a class that you know start a webrtc connection from one side gather ice candidates
create an offer send it you send it to the other side by webrtc get back the answer send it to the
peer connection object and you know you get back a video track to some eyes you need a singling server
a stun server to initiate a webrtc connection between the parties you can kill these once the
reaction is made once they are able to discover each other you can kill the stun server and the
signaling server you need to include a turn server in case any other users on a restricted network so
they can fall back to a turn ice candidate as well what is a turn server you can you know there are
## [37:00]
very fairly common open source turn servers available for example coton so this is an open source turn
server you can just deploy this on your ec2 machine you can just put your address of your ec2 machine
here and when you click on gather candidates after that along with these two candidates you will get a third
candidate which is the ip of the aws machine where you deployed and if this fails and this
fails the data gets related to the third candidate which is the turn candidate which will send your
data through a turn server that is a brief of all we have discussed until now next up we are going
to get into the code but let me see how we're doing before we proceed we're at 9 30.
## [37:30]
okay pretty good 91% is great let's get coding guys now this slide summarizes everything that
needs to be done if you want to codify this let's go over this even if you don't understand it it's
fine next slide we will actually code it the things that you have to do the steps that you have to
take include number one browser one creates an rtc peer connection just how you know as i said
you send a fetch request and web socket connection you create you use the web socket construct that
browser provides you similarly you can do something like this const pc equal to new peer sorry rtc
## [38:00]
peer connection when you do this and you run this line of code a p a web rtc object is created the
connection isn't made yet i haven't created an offer i haven't yet gotten my ice candidates but
something has started if i go to about code and web rtc now you will see it says here projects.hundredex.com
has some web rtc connection created it's still in the new state it isn't yet connected but the person
created a peer connection if i create another one const pc2 then you will see two of them so anytime you
create a peer connection object means you have initiated or at least you are going to try to initiate
## [38:30]
a web rtc connection with some other sector you haven't done it yet we haven't done anything yet
but at least you're stopping and that is exactly what these stats are telling you here you have
created two web rtc connections the state for them is still new ice connection state is still new it
doesn't get connected which means both the parties haven't connected yet because we haven't done the
steps that we're supposed to do from here what are the next steps browser one creates an offer
how do you do that it's pretty simple actually the pc that you had created
what had i done const pc equal to new rtc peer connection something like this you can create an
## [39:00]
offer by doing pc.createoffer it actually returns a promise so i can basically do something like this
const offer equal to await pc.createoffer and if i log the offer here you will see it has an sdp v
equal to zero in ip4 127.0.1 a bunch of things this specific thing it doesn't have any ice candidates
yet we'll get to why but that's how you create an offer you create an initial sdp that you will
send to the other side so what is step one and step two create an rtc peer connection object create an
offer set the local description to be offer this is one extra step that needs to happen anytime you
create an offer you do this you also have to do pc.setlocal description to be offer this is you telling
## [39:30]
peer connection hey this is my current state this is what my current local sdp looks like you might
ask here why if offer was created on pc why can't v by default or why doesn't webrtc by default call
setlocal description the answer is it doesn't it expects you here whenever the local offer changes
you should explicitly set it by calling this and whenever the remote answer changes if the other
side sends you an sdp then also you should do a pc.setremote description with whatever the other
parties sent you we haven't other parties haven't sent us anything yet but you know these are two
## [40:00]
common functions that you call on the peer connection object start from the top browser
one creates a rtc peer connection browser one creates an offer browser one sends the local
description to the offer and it sends it to the other side okay this is my offer browser two
receives the offer from the signaling server browser two sets the remote description to the offer so
browser two also creates its own rtc peer connection it sets the remote description to be that offer
it creates an answer how will the other side create an answer it calls pc.createanswer basically
## [40:30]
it won't happen here because you know i already created an offer here but the other side calls
pc.createanswer gets its own sdp returns it back creates an answer sets the local description returns
it back to the other side and then the browser one sets the remote description these are the steps
i feel like there are too actual in nature and not too descriptive in nature so let's go through
a diagram and understand them maybe this is side one browser one this is side two browser two
what does side one have to do first it needs to create a const pc equal to new rtc
peer connection that's the first thing it has to do then it will say
## [41:00]
const offer equal to await pc.createoffer it will create an sdp and it will set its local description
to be that sdp it will be like pc.setlocal description offer this is my local description
this is my local sdp you have to tell that to the peer connection object explicitly then it will send
this offer over to the other side this offer reaches the other side and then the other side also
does the same thing it first creates a peer connection and then it does a pc.set remote
## [41:30]
description set the description on the other side to be the offer it says answer equal to await pc.create
answer it creates a response sdp here you gave me your offer here is my answer to that offer here is
my ice candidates here also you first have to set it locally set local description to be the answer because
my local description is my answer my remote description my other side description is the
offer that came in and then i will send back to the other side my answer and then the other side can
## [42:00]
simply do this pc.set remote description to be the answer these are actually the steps that happen
that's pretty much it um that's how you initiate a connection between two parties um they have to
exchange some data of course the exchange happens through a web socket a web socket server or an http server but
assuming that is a black box assuming somehow this offer reaches this side and somehow this answer
reaches the side these are the steps that need to happen on both the browsers i need to create a new
peer connection i need to initiate an offer set my local description to be that offer tell it to the
## [42:30]
other side other side needs to set the remote description to be the offer create the answer for it
set the local description to be that answer and then return to this side this side will set the remote
description to be the answer how are we feeling i feel like too many things happen too quickly here um
but let's see we can take it slow
yeah
totally fine let me open q a is it just kidding somebody let's do this again or is there some
specific question recap how does the initial offer sent to bowser 2 by bowser 1 offer is sent
## [43:00]
through a web socket server we'll get to that soon enough
uh local description can you please explain why we cannot do peer to peer for more than five people
we will come to that soon enough through a slow recap recap recap recap already how edtech startups
stream live classes in their web apps do you also use webrtc unacademy does no one else does
only an academy has sort of built you know webrtc based calls uh all right let's summarize this one
more time maybe you know one more good thing to look at if you really want to look at an implementation
there is one example here let me paste it in chat as well which shows the same thing without a
## [43:30]
signaling server it pretty much in the same browser creates a web creates two webrtc connections sends data
from here to here in the same browser if you look at the demo i click on start i give my
access and video is going from this local video box to this video box through webrtc might sound very
weird but the reason they have done it is so that you know there is no need for a signaling server here
you can simply have two peer connections in the same browser and you know send data from the same
browser to the same browser if i open my webrtc console if i go to about colon webrtc internals
you will see js fidel has two webrtc connections let me refresh this so they go away it has two
## [44:00]
webrtc connections one for sending data one for receiving data so this is actually a very good
smallest example to look at if you don't want to have a signaling server and just send data from one
browser to the same browser of course this is not a great use case i can just render two video boxes
i don't need to send data from here to the to the same browser but that is what they've done here
look at the set of the events created two peer connections ignore this ignore everything that
is here ignore everything that is here there you go notice this this is probably the best example to look
## [44:30]
at i have shrunk down the example to something smaller what is it doing it is initializing two rtc
peer connections and that is let me just open both of them side by side it is this
then thing that i had written let's compare both the things the thing that they had written and the
thing that i have written already where pc1 equal to new rtc peer connection that is this thing right here
the first thing that i had created in browser one then they say pc2 equal to new rtc peer connection
that is this thing i have done over here let me keep marking them
## [45:00]
so this is done in line number one this is done in line number two for this example then what do they
do pc1 dot create offer where is that happening await pc1 dot create offer i create an offer to send to
the other side that is what happening here that is what happens in this line once that succeeds i set
my local description to be that offer which is what is happening in this line of code then what do they
do they do a pc2 dot set remote description to be this local description they send this offer to the other
side and do a pc2 dot set remote description that is what this line of code does then the other side
## [45:30]
creates an answer they do a pc2 dot create answer which is this right here then the pc2 side sets
local description which is this thing right here then it sends the answer to the other side what is the
last thing that happens here pc1 dot set remote description which is this line right here if you look
at the thing on the left and the thing on the right they're pretty much the same sequential steps
here we have two different browsers here they have done the same thing in the everything in the same
option but you know both the parties are still doing the same thing to achieve a web rtc connection
um which is you know first party creating an rtc connection first party creating an offer offering
## [46:00]
to the other side okay i'm going to send you my ice candidates please receive them and let me know your
ice candidates i will also set my local description to be my ice candidates then i send my offer to the
other side then the other side creates sets the remote description which is this thing right here
creates an answer returns me the answer sets its local description i set there yeah do we understand this
already how is this example um i feel like this is like a lot of things good thing is this is all
there is and you know everything else from here straight forward but now this is a little better
to understand it is slightly better to understand slightly better only 83 84 good not great but good
## [46:30]
so this code as you can see you know initiates a web rtc connection between two parties there were a bunch
of other things that they were doing which we are ignoring for now but to diagrammatically show this one
last time there are two browsers that are trying to connect to each other so what do the two browsers do
the two browsers the first browser creates an sdp basically and gives it to the other side
the other side also creates an answer and gives it to the other side it's this is pretty much what
happens only there are a few extra steps that you have to do you cannot simply create an offer and then
## [47:00]
create an answer you also have to set the local description okay this is my offer and set the remote
description hey this was their offer these are the two extra lines that i have on the left right and what are the
extra signs that i have on the right this has to set the remote description okay this is the offer that
came in and it has to set the local description here this is the answer that i had created that's pretty
much it right both the sides are getting the thing from the other side and setting it locally sending
the thing to the other side and you know the other side is sending it is setting it that is what set
local description and set remote description means i think we'll proceed now either way and you know you
## [47:30]
might understand a bit of this via code um but yeah this is how you establish a connection between two sides
let's get into the code next and you go from there might be a little more understanding we can maybe go
through this code first because you know this does the same thing on a smaller level and then we can
go through the same thing on a bigger level on the uh final code right this just establishes a peer-to-peer
connection when you actually want to send data you have to you know ask for the camera permissions
from the person get their audio video streams somehow and then call something called add track
on the peer connection and then the other side will receive the tracking on track callback what is a
## [48:00]
track pretty much think of it like a video stream basically if you look at the code over here along
with the code that i just shared these many lines of code there is something extra that was being
done by press command z a few times you will see it says pc2 dot on track equal to attach video
function basically the browser one after all the things that we discussed today you know both the
parties exchanging information there is a web rtc connection between both the parties now all you have to
## [48:30]
do is pc2 or pc dot add track somehow send some video in here call a function like this and it automatically
## [49:00]
Thank you.
## [49:30]
Almost automatically reaches the other side and on the other side, all you have to do is PC.ontrack equal to, I will receive a track. I just need to attach it to some video. So video dot somehow, you know, document dot get element by ID video dot change video equal to track. Something like this you have to do. And you know, the video automatically appears here. So once you create the connection, thankfully, this API is very clean. You can just call add track on one side and the data reaches the other side on this specific callback on the peer.
## [50:00]
connection on the other side. That is exactly what is done here as well. Here PC2.ontrack, whenever there is a track that is received, then you just attach video to the specific basically video element. That is what the specific function does. It attaches the track that has just come on to this specific DOM object.
And if you look at the code a little bit more, you will see, you know, somewhere we do a PC.add stream. You can also do PC.add track that actually sends the data from one side. PC1.add stream. The first peer connection calls .add stream. The second peer connection, PC2.ontrack receives the video.
## [50:30]
But if you do not understand it, it's fine. Let's take a pause here. I feel like this will be a two-day class. Take a breather. I think this is a lot to chew. Before we proceed into the code, which will be coming, you know, from here onwards, let's look at Q&A a bit. Let's take a breather before we proceed.
Any questions? Does add track also get turned on browser 2? Well, if browser 2 wants to send you data, then yes. But if browser 2 doesn't, then you don't have to. Only the party that needs to send data needs to do add track. Understood? I wrote this for myself. Here only PC1 sends data, where PC2 is a receiver. The connection is peer-to-peer, but PC1 is sending data because it made an offer and got the response from PC2. And yes, sir, send me the data. Offer is exactly. Offer is what usually sends data. Answer is what receives data. This isn't technically true. An offerer can also receive data. But that leads to something called glaring in WebRTC, which is why you avoid it.
## [51:00]
The party that is sending the data is usually the offerer. Party that is receiving the data is the answer. Just out of curiosity. Let's say we have 10 people. Herkirath can't send media to 9 people. But if you have something like a distributed peer-to-peer architecture, like you send video to two other members and then two members will in turn send media to four members and so on. I understand this might introduce latency. Where HLS could be used, we achieve somewhat minimum latency, 10 to 50 people. So you can. So what you're describing is an architecture where I don't send video to everyone. I send video to some people. Who send it to more people? Who send it to more people? Who send it to more people? That's somehow how Torrent works, right? There are a few seeders and you know, you can get data from multiple seeders. You can implement it.
## [51:30]
I can tell you. The reason you don't want to implement it is reliability. If you're on a Zoom call, there are 50 people. If 1% drops off, 30 people will stop receiving video because they were receiving that video transitively from that person. So you usually have a single source of truth. You want to avoid the architecture that you've just described. What are ICE candidates? They are candidates that other people can, you know, connect you to from. For example, if I go back to slides.
## [52:00]
These are the two candidates that you can connect to me from. You can either connect to me locally or you can connect to me on this public IP. I've made screen share. React app because it's in browser client working fine lagging the video.
When the browser asks for microdip permission, is this for generating the SDP? No, it has nothing to do with generating the SDP. You could have a WebRTC connection between two parties that are just sharing data. They are not sharing video at all. SDP is needed there. SDP is for two parties to connect and tell what are they sharing.
Now, if they're sharing video, then the SDP will have a video section. If they're sharing audio, the SDP will have an audio section. If they're sharing data, they might not share anything also. They might be like, just a simple WebRTC connection you've created for kicks. It's not going to share any video.
## [52:30]
So, SDP is created irrespective of you ask for video or not.
How do browsers catch the offer? How does it know a connection is coming? Is it WebSocket using that? Yes.
As I said, there's a signaling server in the middle, right? That is the WebSocket server that both the parties exchange the data from.
How browser, okay, I'll say that.
What if I don't use turn server in WebRTC project? It's not mandatory. It's not mandatory, but some of your users will face issues.
You will get calls from time to time, you know. Our call is interactive and you'll have to eventually do it. You need a turn server.
## [53:00]
Give an overview of what needs to be done in the chess. Basically, if two people join a room,
they should have a button that says, you know, call, and then
their video should appear, other parties should receive a notification, they join the call.
Then both the people can talk to each other while they're paying chess. That's it.
Recap the jargon on slide 3. A lot of people are asking for slide 3 jargon one more time.
Slide 3. Oh, slide 3 has jargon.
Yeah, so jargon here is offer, local description,
and remote description. These are the three, four jargon.
The answer is the fourth jargon here.
What are these four things? If you go back to Excel and draw here,
you will notice, if you look at just this code, one more time,
## [53:30]
what do we say? We create two peer connections.
Or maybe let's not go here. Let's go to this example right here.
Browser 1 creates a new peer connection.
It then creates an offer. What is an offer?
It is creating an SDP. It is creating a very long file,
which has your IP address. It has what video are you sending,
what audio are you sending, all written in a single file.
It sets its local description to be that,
and it sends it over to the other side. How will it send it?
Most of all we throw WebSocket server. The other side receives it.
The other side sets a remote description to be that offer.
It says, the other side sent me this.
This is my remote description. It generates an answer,
and sets its local description to be that answer.
## [54:00]
Yeah, this is my answer. This is my SDP,
and sends this answer over to the other side,
which the other side sets it as its,
this side's a remote description.
I can totally get why this is confusing,
and you know, why this might take a few iterations to understand.
But yeah, that's a recap of slide 2.
I don't think it gives you anything extra.
A lot of people are interested in how does Zoom do it.
So we can do one of two things here.
We can hold off on the code for today,
and we can do architecture that scale,
## [54:30]
like WebRTC architecture that scale,
which means understand the last slide,
which has how does Zoom do this?
How will a different app do this?
How do they scale?
Yeah, basically the thing that got me into one of my companies,
where I shared an architecture,
this is how I would scale WebRTC,
or we can write the code right now.
So basically, what do you want to write?
What do you want to write?
## [55:00]
What do you want to write?
## [55:30]
Write it today, we'll write it tomorrow.
## [56:00]
How should we proceed?
Let's write the code.
Let's discuss architecture to scale it like Zoom.
All right.
Title poll 7.
Launching it?
Based on the poll, let's do it.
Okay, pretty obvious.
So it's 70%,
or 65%.
Let's discuss how to scale it,
and 30% to the other side.
## [56:30]
So let's write the code tomorrow.
Anyways, we'll give you some breathing rooms.
If you want to, you know,
do this,
like understand it's better tomorrow,
this is the code for today.
You'll find it on slide number 6.
Try to run this project locally.
See if you do see the video on both the sides.
Try to go through the code.
The other code base that you can go through
is the code base I shared in slide 1,
which was, you know,
this one right here.
This also is a slightly more advanced version
of the same code base
that has two-way communication.
I think it makes a lot of sense
for us to discuss the other architectures first,
because number one,
there are a lot of videos
you can implement this yourself.
This is very hard to find.
And, you know,
maybe let's dive a bit into these libraries
## [57:00]
and how they work as well.
Other architectures.
A lot of people are now asking
this is how Zoom does this.
This is how Google Meet do it.
Is there a peer connection
that happens here as well?
And the answer is yes.
If you are on a Google Meet call,
you know,
inside your browser,
and this is a browser
that has Google Meet open,
then you do have a peer connection
over there as well.
If I go to meet.google.com right now
and create a fresh meeting over here
about code and web art
if I open a browser on WebRTC,
you will see a peer connection
has been created.
It has also connected.
You might ask her here,
no one is present on the other side.
How is this,
look at the state,
completed, connected?
## [57:30]
This is a good,
you know,
thought experiment.
I went to meet.google.com.
Let me paste this in chat.
Try coming here,
a few people.
Don't do anything steady.
If I admit a few people here,
let me mute my tabs
so someone's speaking,
I don't hear it.
You will see there is still
a single peer connection.
Even though there are six people
on the call right now,
there is a single peer connection
which means everything
that I've told you until now
has been a lie.
It is not like this is browser two
and then,
you know,
this is browser three
## [58:00]
and then this is browser four.
I have four different peer connections.
That is ideally what you do
in WebRTC.
I just said it's a peer-to-peer call
which means
I should have been directly connected
to all the four parties.
In fact,
I told you I should have been able
to get their IP addresses as well.
Okay, I can go here
and I can find that
this is the other side's IP address
but I'm not able to do it.
Why?
Because I'm not directly connected to them.
I am connected to a Google server.
This 142.250.82.233
is a Google server.
What is this thing on the left?
This is my own IP.
This is the Google server IP.
I am connected to a Google server
## [58:30]
which is doing all this,
you know,
orchestration of what stream
I should receive
and what not.
So, I am going to end
the Google mail call.
The architecture
that we have discussed until now
does not work
for a multi-party call.
It does not work
if more than 5 people come.
Why?
Because if this is Harkirath,
how many people
will Harkirath send the video to?
Okay, so 1%, 2%, 3%.
I cannot send it to 100 people.
If I need 100 people on the call,
we need an architecture
that looks like this.
Okay,
there is a Google server
in the middle.
I send my video.
I send my video
to a single Google server.
I don't have to send it to everyone.
## [59:00]
Someone in India,
Chennai, US, Bangalore.
I just send it to a single server
and it's the job
of this single server
to forward it everywhere.
EC2 machines,
AWS machines
have high bandwidths
up to 10 GVPS.
I don't have that on my browser.
I don't have that on my hotel Wi-Fi.
I can't send everyone a video.
My bandwidth will not be able to handle it.
But can a beefy EC2 machine handle it?
Yes.
It will receive a video from me
and forward it to everyone else.
This specific architecture
is what is called
SFU slash
Selective Forwarding Unit.
It selectively forwards my packets
## [59:30]
based on, you know,
what page you are on.
If you are currently on a Google Meet call,
you might be on,
there might be 100 people here,
but you know,
you might just be on page 1
and everyone who's on page 2,
you don't need to receive their video.
You need to selectively receive video.
Okay?
If there is a person,
you know,
if browser 2 has my video muted
or if browser 2 is not looking at me right now,
they don't need to receive my video.
You can selectively forward
information slash video
slash audio to other people,
which is where the name comes from.
This is the most popular architecture.
Be it Zoom,
I would guess,
assume,
of course their code is an open source,
but guess and assume to use an SFU.
Most other companies I've worked for,
all of them use this specific architecture.
To recap,
## [60:00]
what is the problem with P2P?
It doesn't scale well beyond 3 to 4 people.
You create a mesh like this.
If this is a multi-person call,
I am receiving video from 3 people,
I am sending video to 3 people.
Receiving is,
there is a problem there as well.
If I have 100 people,
I shouldn't be receiving video from 100 people.
I should be receiving video from 10 people
who are on my current page.
If I go to the next page,
Zoom has this concept of pages,
right?
You're on page 1,
and then you click on next,
you reach page 2,
you see the next 30 people.
Then if you click on next,
you see page 3,
so on and so forth.
I should just be receiving video from those 30 people.
But if you have a mesh architecture like this,
you can't say,
you stop sending me video for a while.
And then you know,
whenever you reach that page,
## [60:30]
you tell this other party,
now you send me data.
So,
it's very hard to selectively get video.
Versus,
if you have a server in the middle,
you can do a lot of things.
You can tell the server,
I only need 320p video.
In fact,
come back to the video call.
Let me show you something interesting.
If you join back in this call,
and you know,
have your all's cameras on,
you will see,
can someone turn to another camera?
Okay,
this camera is on.
If I spin this,
pin to the screen,
## [61:00]
how do I pin this?
There we go.
Did you notice a change?
It will be very hard to see,
but did you notice a change?
Look at Akshay Taroah's video,
let me pin it.
Did you see a change from a low quality
to high quality?
And if I unpin him,
you might see,
okay,
it's hard to see.
Let me do that one more time.
Let me pin him.
Did you see the quality was really low?
And suddenly it became really high.
Let me try that one more time on Akshay.
I click on this.
Quality is really low.
Suddenly really high.
What am I doing?
I am telling the server,
okay,
Akshay is small for me.
Please give me his 320p video.
As soon as I pin him,
I can tell the server,
## [61:30]
now you give me his 720p video.
All of these optimizations,
you cannot do in a peer-to-peer architecture.
You cannot,
I mean,
you can do sort of very hard to do.
Basically,
you know,
you have to stop a peer connection,
restart a peer connection,
or I mean,
you can find a weird way to do it.
It's not like you cannot do this in peer-to-peer,
but it becomes very easy in,
you know,
in SFU-like architecture
to trim down the video qualities
that you're receiving.
If I feel like my,
you know,
incoming bandwidth is getting choked,
if I feel like I'm not receiving enough packets,
I can just tell the server,
please turn off everyone's video.
And you know,
the server will just stop sending me videos.
It will only send me audios.
That might,
## [62:00]
you might have seen that on Zoom
from time to time
or Google Meet,
you know,
it says,
you are on a bad connection
and it automatically stops video for everyone.
So that is what an SFU lets you do.
That is why you want to use an SFU
for a multi-person call.
It lets you do optimizations like
stopping people's video,
downscaling people's video,
and then,
you know,
receiving video
in a paginated manner.
So that is what an SFU is.
A popularly available SFU
is MediaSoup.
This is in TypeScript.
## [62:30]
So,
you know,
everything we have done
should be fairly easy for you to understand.
A lot of companies use this.
This was a popular thing in 2021,
2020.
Eventually,
you know,
Pion came.
Now,
I think Pion is a slightly better one,
the one right below it.
This one right here.
So,
what is Pion?
It is,
as it says here,
pure Go implementation of WebRTC.
It is not an SFU.
Pion is not an SFU.
You can create an SFU using Pion,
but Pion itself is not an SFU.
It is just a WebRTC protocol
written in Golang.
So you can run WebRTC on the server.
Just how you can run WebRTC in the browser,
Pion lets you run WebRTC on let's say an EC2 machine.
## [63:00]
If this is an EC2 machine,
and this is your browser,
you can create a peer connection here,
and you can create a peer connection here in a Golang process,
and you can directly send data from here to a Golang process.
That is what Pion lets you do.
Same thing with MediaSoup.
Only in MediaSoup,
the thing that's running here is not Golang.
It's C++.
Let's not go there.
That's architecture number two.
Let me quickly discuss the last architecture,
which is architecture number three,
which sometimes is used,
sometimes is not used.
It's called MCU.
Forgot the full form.
I totally forgot the full form.
It mixes audio and video together on the server before it forwards it.
The problem with this second approach is,
okay, you know,
if you have an SFU,
## [63:30]
and if there are 50 people on a call,
you have to receive everyone's audio.
You can stop a video.
You can do pagination for video.
You cannot do pagination for audio.
If I'm on page one,
I should still hear the person who's on page three.
So the problem,
or the most common problem that you'll see in an SFU architecture is,
okay, I'm receiving too many audios.
If there are 50 people in a call,
I of course have to receive 50 audio tracks,
which is, you know,
a lot of audio tracks to create.
It leads to CPU.
It'll basically lead to audio crackling.
If you do ever have 50 people on a call,
and you know,
you use this architecture,
you will hear audio crackle from time to time,
because your browser has so many incoming tracks.
## [64:00]
So MCU says,
I'm going to receive a lot of audio.
I'm going to mix it on the server.
What does mixing it mean?
Basically means,
you know,
I'm going to merge all of them together,
and send out a single merged audio to the end user.
So the end user only receives a single audio.
I do the heavy lifting of merging all of them together,
and sending it to the end user.
This takes away the problems in SFU.
Another optimization that is done here is,
okay,
only three loudest audios can be chosen.
Here, a lot of people might be speaking,
but you don't really need to hear people beyond three.
Five people are talking at the same time.
There's no point of merging five audios
## [64:30]
and sending it to everyone.
So an optimization that you do on an MCU is,
you take the three loudest audios,
merge them,
and that is what you send to everyone.
That way,
the audio bandwidth that's going out,
the audio,
the number of incoming tracks that are coming,
are very small.
Everyone gets the same merged audio,
and you don't have to worry about,
you know,
50 audio streams going off.
Can you do the same thing for video?
Can you mix video on the server?
Can you create a grid on the server itself
and send out a mixed video to everyone?
You can do that.
Do you do it?
No,
because everyone has a different layout.
Someone might want to pin someone,
someone might want to move someone somewhere else.
So you don't mix video on the server.
What does mixing video mean?
## [65:00]
Basically,
you know,
creating a canvas like this,
which has all the 50 people or 30 people together,
directly on the server,
and you know,
sending that mixed audio to everyone.
Get the idea.
This is what mixing means,
doing this on the server
and sending it to everyone.
Can you do it?
Yes.
Should you do it?
No.
Why?
Because everyone has their own layout.
Someone might want to pin her gear.
Someone else might want to,
you know,
have a different layout on page two.
So you cannot create multiple layout.
That will become extremely expensive.
You will only create a single layout
and you know,
you are then restricted to single layouts
if you mix video on the server.
So usually,
what do you use an MCU for?
For mixing audio.
For everything else,
you use an SFU,
which means video gets transmitted to everyone,
but audio gets merged.
## [65:30]
That too,
in a slightly more optimal fashion of
only top three loudest audios are chosen
and merged and sent to everyone.
Videos are not merged.
That is the third architecture.
This also isn't used anywhere.
I'm being honest.
This is an optimization you think of,
you try to implement and then you see.
But you know,
this is very expensive to begin with.
You know,
if you,
one big difference between an SFU and an MCU is,
SFU only forwards packets,
which means it doesn't need to
decode video.
It doesn't need to understand this is an H.264 video.
## [66:00]
Is it an AV1 video?
And use something like,
you know,
FFmpeg to decode it.
What is an MCU?
It does need to decode the video.
What does decoding the video mean?
As I said,
video is compressed before it's sent over.
And if you want to ever merge two,
three videos together,
merge two,
three audios together,
you need to first decompress them.
You need to convert them into a normal video
before you actually merge them,
which is why you need something like FFmpeg here.
to actually decode the data.
And then you have to merge the data.
Then you have to re-encode the data.
And then you forward it.
So it becomes very expensive.
If there are 50 calls that are going on between,
you know,
100 people,
## [66:30]
let's say,
then you have 50 of these merge servers running.
Servers that are decoding audio,
and then merging audio,
and then encoding audio,
and then sending them forward.
So that gets very expensive,
which is why SFUs are only used everywhere.
You know,
most,
if an ad tech is using a WebRTC,
they are using this thing.
I think Unacademy uses something called Janus,
which is also,
you know,
an open source SFU.
This too,
I guess,
comes in GSOC as well,
right?
So you might have heard of it.
Oh,
this doesn't.
The other one does.
Never mind.
But yeah,
this is another popular WebRTC SFU,
and pretty sure this is the one that Unacademy uses.
But usually,
you know,
it'll be one of these three only.
## [67:00]
It'll be Janus.
It'll be the one that comes in GSOC.
I'm forgetting the name.
Someone tell me.
I'll repeat them to you in just one second.
What's the name of that video thingy
that comes in GSOC every year?
Anyone know?
I've made a video on it in the past.
Oh,
let's see.
GSOC,
there you go.
So GSOC is another one.
MediaSoup,
basically one of these four projects we're using.
If you're creating scalable WebRTC applications.
What do I mean by scalable WebRTC applications?
Applications that need to scale to more than five people.
If you want eight people on the same call,
## [67:30]
if you want 20 people on the same call,
you use one of these four projects,
and most probably the one that we'll be using tomorrow,
or, you know,
in the chess repository would be MediaSoup.
Even though,
in chess,
only two people need to talk at the same time.
Even though we might start from a peer-to-peer architecture there,
we will most probably move to an SFU architecture.
MediaSoup is what we might be using over there.
All right.
Someone said repeat MCU.
Let me do that.
Someone said CodeNinja also uses the same thing.
That sounds pretty good.
Like GDC.
Yeah,
GDC is the most easy one to,
you know,
set up and forget about.
Anyways,
what was I saying?
MCU.
Someone said repeat MCU.
And MCU,
firstly,
in both these architectures,
the user connects to a server.
They don't directly connect to other people.
## [68:00]
They connect in a peer-to-peer fashion only,
but to a server.
The WebRTC protocol doesn't know what's on the other side.
It could be another browser.
It could be another server.
It doesn't care.
Its goal is to forward video.
In case of an SFU or an MCU,
it forwards video to a server.
Whose job,
in case of an MCU is,
KR,
this is browser one.
This is browser two.
Both of them are sending me two audios.
This person is saying hello at some point.
And this person,
let's just say,
how are you?
The job of the MCU is to merge them.
So that two audios sort of get merged together.
And then this merged audio is what goes to,
## [68:30]
let's say,
you know,
the third person who wants to receive the audio here.
And they receive,
hello,
how are you?
Can someone tell me what is the problem in this?
The problem is,
you know,
I cannot send this back to this person.
If I say,
return them hello,
how are you?
They will listen,
they will hear themselves.
Do you get the problem here?
If I merge a single audio here
and send it back to this person,
this person will hear themselves saying hello,
how are you?
I don't want to ever hear myself.
I want to see myself,
sure,
in a video call.
I don't want to hear myself.
And hence,
what happens in an MCU is actually,
you create four audios.
You know,
you take the three loudest noises
and then you create one
that merges everything
and send it to everyone.
And then one that merges the first two,
## [69:00]
for example,
hello in this case
and forward it to this guy.
And then one that merges the rest of the,
you know,
everything but person number two,
how are you?
And then forward it to this guy
and so on and so forth.
So, you know,
that is what an MCU does.
I'm telling you a lot of things that,
you know,
you might be asked in an interview,
but you know,
you don't need to know this early
if I'm being honest,
but yes.
Decoding is quite latency is a problem.
If you have an MCU,
there will be latency
because you're encoding and decoding data,
there will also be syncing issues
because,
you know,
you have two separate servers.
There is one SFU,
there is one MCU,
one might be faster to send video.
MCU will of course be slower
because it needs to encode and decode data,
## [69:30]
which is why you will see syncing issues
which you cannot fix.
If there are,
you know,
audio and video is coming from
two separate services,
then of course you will see a desync
in the audio and the video.
It's not as noticeable,
but yes,
it will happen.
Then how does muting works
if mixing happens?
Muting works locally,
right?
If I mute myself here,
then I stop sending my audio
to the server itself.
I cannot mix it anymore.
So muting happens locally.
So how SFU work in Unacademy?
It's pretty simple,
right?
So if this is the teacher,
who is the teacher
that you want to talk about?
It's fine.
Let's just call them teacher.
They produce the video
to a server,
## [70:00]
which in this case is,
you know,
an SFU
and all the students
are on the other side.
I don't know how many of you
have attended an Unacademy class,
but you know,
I'll share,
you know,
the layout very soon.
But this is how it happens.
You know,
there's an SFU in the middle,
the teacher is sending a video here
that's being forwarded to everyone.
If you have gone through
the layout of Unacademy,
it looks something like this.
There's a video on the top right.
There's a chat over here.
And then you're usually,
you know,
slides over here.
That's what the architecture,
you know,
the UI looks like.
This video specifically
gets distributed like this,
goes from teacher to SFU
and then,
you know,
gets forwarded everywhere.
The chat probably goes
## [70:30]
to a separate WebSocket server.
The slides that currently appear
probably also go through
a separate WebSocket server.
If the teacher ever shares their screen,
then that screen share
also goes through this SFU
and reaches everyone
and appears in everyone's screen.
I have a hunch
that most probably
Unacademy also does something extra,
which is that they have
a distributed SFU.
What do I mean
when I say distributed SFU?
I mean,
you know,
they do this.
Their single SFU
forwards data to another SFU
and, you know,
another SFU,
another SFU.
And, you know,
users eventually get data from
one of these three edge nodes.
The reason for this is
I've seen them support
like 25,000 people,
30,000 people
and a single server
## [71:00]
cannot support
as many video calls,
which is why,
you know,
they most probably have
what's called
a distributed SFU,
which was pretty much my job
in the 4CR company.
They hired me because
they had an architecture
that had a single SFU.
They wanted to scale beyond that
and, you know,
I explained an architecture
similar to this.
This is how I would create
a distributed SFU.
I did not.
Throughout my year,
one year,
three months there,
did not have the time
to even think about this
because there were so many files.
But, you know,
if you know this architecture,
it's a very good,
a very easy hire
because, you know,
you understand
this and this is what
most people
or most companies
are trying to achieve.
I think Unacademy is the only one
who's done it in India though.
They've done it pretty well.
## [71:30]
There's one thing
they're good at is,
you know,
there are videos right there.
Whatever you call it.
This, no?
This thing is very good.
Whatever their LMS thing is.
Real world MCU use case.
Great question.
Can you guess?
Can someone give me
a real world use case
of mixing?
Why would you want to mix
data on the server?
Let me open chat now.
I think.
You can, you know,
yeah,
just make it candid from here.
Why would you want to mix
on the server?
Can anyone tell?
recordings?
The answer is recordings.
Someone say that?
No.
If you do a Zoom recording,
## [72:00]
you know,
if there are 10 people
on the call,
those videos are getting merged.
And you know,
single layout is getting created,
single audio is getting created,
MP4 file is getting created
somewhere on the server.
Cloud recording, basically.
If you've heard of
cloud recording,
this is something
that needs to merge
unless you're doing it locally.
If someone is doing it
on their browser,
then it's a different thing.
But most of the times,
for example,
currently on Zoom,
cloud recording is on,
which means somewhere
Zoom has a server.
If you know,
this is currently Herkirat,
my browser,
this is a Zoom SFU.
These are you guys
that are receiving the video.
## [72:30]
I'm sending my video
and audio here.
And you guys are receiving it.
But also,
there is another server
receiving all this audio video,
most probably from the SFU,
which is a mixer.
Now, if you want to call it an,
you can call it an MCU
since it's mixing video,
but let's just call it a mixer.
Whose job is,
whoever is producing,
if Herkirat is having
his camera on right now
and screen.
And let's say I invite
another student on the call right now.
You know,
someone else might also be,
let's say Raman is also
sending their video.
Take Herkirat's video
and Raman's video,
put them together on a canvas.
You know,
let's just put the screen share here
and then you know,
put both the users here
## [73:00]
and put all of their audios together,
mix it all together
and convert it into
an MP4 file.
This is a use case of a mixer.
It,
cloud recordings basically
is a use case of a mixer.
What is another use case?
RTMP out.
If I currently want,
I can,
you know,
in my Zoom credentials,
put an RTMP URL
and stream my video
out to YouTube or Twitch.
There also,
you know,
the mixed video
is what goes out eventually.
So,
you know,
this process of mixing
is usually,
it is the real world
sort of example
that someone asked
or something like this.
Integration is best example.
What do you mean integration?
Tesla,
Google,
Microsoft are using MCU.
## [73:30]
Probably.
I,
Tesla,
they might,
almost every big company
like this will use
MCU for audio,
but not for video.
I would highly doubt
anyone uses MCUs for videos.
All right,
let's open chat here.
That's it for today guys.
By the way,
I think we're done
with all the architectures.
Tomorrow,
we'll be writing all the code for this,
which basically means
we'll be going through slide
four to eight
and we will try to set up chess.
If not,
I'll put it as an offline video.
If you want to try it out,
best time,
if you've gone through zero to one,
you have a vague idea
of how to create a video call.
You also have some code
of how to create a video call.
## [74:00]
Why not set up
the chess repository locally?
Why not get your hands dirty
and try to add
some version of video call there?
The most learning
will happen there.
Yeah,
tomorrow we'll try to do the same thing.
Let's open chat now.
I'm going to call it
and answer some questions from now.
All right.
How does transcode
from 720 to 360p on the file?
Great fucking question.
I totally forgot.
There is this thing called simulcast.
So as you said,
great question.
I totally forgot this.
But this is Akira's browser
and Akira is sending his video
## [74:30]
to an SFU.
But if you remember
a while back I said,
other people can actually
tell the SFU.
Okay, I only need
360p video.
I don't need 720p from Akira
because, you know,
he's small on my machine.
If I pin him,
then this will say 720p.
Which means
either the video,
either Akira is sending me 720p
and the SFU is converting it
from 720p to 360p.
The SFU is transcoding it.
But if you remember,
I said the server,
at least the SFU,
never decodes video,
never encodes video.
It's just supposed
to forward packets.
Which is why
there's something called simulcast
which basically means this.
Okay, the user itself
sends you sometimes one,
## [75:00]
sometimes two,
sometimes three qualities.
The user's browser itself
is forwarding three qualities
to the SFU.
And then, you know,
when you ask the server
for 360p,
it just gives you
this 360p video.
If you ask the server
for 240p,
it just gives you
the 240p video.
You don't actually
transcode on the server.
The browser itself
sends multiple qualities.
If I go to
meet.google.com,
I can probably
prove this as well.
If I go here,
unless they use,
there's another fancy thing
that comes after this.
SVC,
scalable video coding,
something like this.
Unless they use that,
I can actually show you
that I'm sending two videos
and not one.
Outbound,
so I'm here on Google Meet.
If I look at the WebRTC
peer connection here,
## [75:30]
and if I search
for outbound RTP,
you will see
I'm sending one video
which is 320 by 180
and
if one of you joins,
I would assume,
you know,
and if one of you
joins and pins me,
I would assume
the second video
will also begin to go out.
Can you join and pin me?
Just pin me locally
on your machine
and then,
you know,
we should probably see
another outbound RTP here.
## [76:00]
There you go.
I don't see that.
I just see,
if you notice here,
the frame width
and frame height
increased from 360 to 720.
Now,
can someone make me small
and someone make me big?
Like,
whoever's,
like,
Matty and Zela,
can you make me small?
There you go.
Now,
I have one video going out
that is 500 by,
what about,
320
and I have another video going out
that is 1280 by 720.
So,
you send multiple videos
directly from the client
which leads to
some load,
extra load on the client.
Like,
it is now sending two videos
but that is fine
because,
you know,
## [76:30]
if you're sending 720p,
it's only a little more work
to send 360p.
It's even lesser more work
to send 240p.
So,
yeah,
it's a long answer
to your question.
JSFiddle is not working for me.
I can only see left video
but I don't see the right video.
Then,
you have some console errors here.
You should go to JSFiddle
and,
you know,
look at the console errors.
You'll find something there.
I hope you have the original code there.
I've made some changes.
If you open this specific fiddle,
click on start over here.
As long as you have camera permissions,
this should work.
If it is not working,
then open your console,
find some webarticles here.
You might try on a different browser.
Yeah.
Can we use GetStream.io instead of
direct webarticles again?
Yes,
that's one set of companies that came,
you know,
include GetStream,
Diet,
100ms,
## [77:00]
LiveKit,
20 such companies came during that good run.
And, yes,
that's exactly what they do.
They hide all this complexity for you.
It comes at a cost though.
They're like very expensive at scale.
At least at scale.
They get very expensive.
You can use them.
But, you know,
it's like,
do you want to create your own LLM
or do you want to use chat GPT API?
That's the question you have to answer.
A lot of times the answer is just use the API.
But, you know,
the goal for this one is to learn.
So,
which is why we did.
For chess,
I would just create player to be a,
to avoid all costs
because, you know,
it's just two people talking at a time.
Yeah.
Hi, Akira.
Seems like
so much crowd on CMS and chess.
## [77:30]
Can I contribute to this
or move on to another repos?
How to catch your eyes?
Yeah.
That is a good question.
I'm also not getting the time to review.
How do you catch my eyes?
It's a great question.
It's becoming very,
it's,
there is a big problem that's coming now.
Okay.
You know,
there are people,
there are companies who want to hire.
I'm not able to dislike people.
I don't know how.
I only know five people
and, you know,
all five of them either don't want to move
or have,
we've already referred.
So,
we need to figure out a solution to this
because,
yeah,
I just get busy
and, you know,
we're not referring.
Yeah,
one second.
If you have been contributing,
even if you have created a pull request,
## [78:00]
even if it's not merged,
just send it to Rookie
for this specific role,
at least.
So,
you know,
at least we have a few next roles sorted.
I guess I just need to create a list of people
who have at least created a PR.
You know,
go from there.
Yeah.
Chess,
players,
chess not working.
I don't know.
I haven't tested it.
It should work though.
I think that PR was merged.
SFU.
Google Meet can get very expensive
for Google Zoom to keep it free.
How do they afford it?
Well,
Zoom is not free.
Neither is Google Meet.
Google Meet also,
if you go an hour,
they sort of charge you,
ask you to operate.
So,
yeah,
how is YouTube free?
You're streaming so much video every day.
Pro ads,
right?
Do they find some business model around it?
Stuff like WebRTC seems
much more evolutionary
## [78:30]
than Blockchain tech.
Would you agree?
Debatable.
It's stale though,
right?
Like it's done.
Everything that was supposed to be done
there is done
in WebRTC.
What other use cases will come out?
It's live video.
People can talk to each other.
Good.
Blockchain.
There are a lot of use cases
that are coming.
There might be a lot of use cases
that come in the future.
Currencies might get replaced.
So,
you know.
What is more technically fascinating?
I don't know.
But,
you know,
what might make a lot of,
what might have more 10x,
100x outcomes might be blocks.
Why we need WebSocket to exchange SDK?
Could we send via HTTP
and get HTTP from the response?
Yes, you can.
You don't need a WebSocket connection,
but you know,
## [79:00]
you need to push things from the server.
If this is browser 1
and this is browser 2,
whenever I create an offer
and send it to a server,
the server needs to forward it
to the other side.
So,
if you have HTTP,
this side will have to pull.
This is the most popular use case
of a WebSocket server, right?
If one person sends you data,
you're able to send it directly
from the server
without the other party asking.
So,
that's what server side events are
if you've gone through WebSocket class.
That's why I've used WebSockets.
You can use HTTP.
You can keep pulling.
Why do IP addresses keep changing?
Oh,
this is a pure computer network question.
You mean,
as I move over throughout the world,
my IP address question,
depends on what router I'm connected to,
right?
If I'm connected to a certain Wi-Fi,
that is connected to a specific.
Router,
that router is owned by a specific company like Etel.
## [79:30]
Etel has a bunch of IPs that they own
and then,
you know,
you get assigned one of those.
As you move around,
you change your addresses,
you change your ISP,
internet service provider
and then you get their own addresses.
As we are sending
and receiving media through WebRTC,
there are vulnerabilities inside like Omegle,
which a hacker can,
so the short answer is no.
Most WebRTC calls are encrypted
using something called DELTS,
TLS over UDP.
So long story short,
you know,
everything is over TLS,
so it is encrypted.
Is FTP similar to WebRTC?
No,
they're separate,
completely separate protocols.
Which hacker is used in games like PUBG
where they have a global chat as well?
That has nothing to do with WebRTC,
specifically,
you know,
chat in PUBG,
## [80:00]
simple web sockets,
or even they might use,
a lot of companies,
old games use XMPP,
that's another protocol,
probably use one of them.
Is SFU kind of a turn server?
Great question.
No,
but I totally get why you might feel that.
Yes,
that is a good question.
People are getting a good question.
No,
a lot of times you need a turn server
along with an SFU as well.
The protocol that's running on a turn server
is,
you know,
the turn protocol.
So what project would you run on this server?
You would run a project like Codern here.
An MCU,
sorry,
an SFU,
runs a project like MediaSoup basically.
So they're separate protocols.
It totally,
I totally get why it might feel like
both are the same
because,
## [80:30]
you know,
they're both sort of relaying data
between two clients.
But yeah,
they're different protocols.
This guy is a fallback
for WebRTC.
A lot of times you might use them together.
If you know,
I'm trying to send my data to an SFU,
but I'm not able to,
I might send my data through a turn server as well.
So,
you know,
this also happens from time to time.
You have to use them together.
So yeah,
they're separate things,
but totally understand
why you might feel they're the same.
And you know,
very common interview questions,
what's the difference?
What's the difference?
They run different things.
There's a purpose of different.
This guy's purpose is
to forward video between two clients.
This guy's purpose is
to act as a proxy
between one browser and another
when both of the sites
are not able to directly connect
to each other.
## [81:00]
How YouTube live streaming works
and how go back
in live streaming video
and how does live chat there?
Also in SFU.
No.
So YouTube live stream
is significantly different.
It uses something called HLS,
which stands for HTTP live.
What is the full form of HLS?
HLS full form.
## [81:30]
HTTP live streaming.
There you go.
Streaming.
There are a bunch of reasons
why you might want to use here.
There are two things
you have to decide.
Do you need less than
one second latency?
Are you okay with
lower quality slash chops?
And then on the other side,
you have greater than one second
or you know,
five to ten second latency is fine,
but quality needs to be high.
No chops.
You have to decide
which one of these do you need.
In case of a two-way call,
you need this.
In case of a YouTube live stream,
this is fine.
Even if there's a five to ten second latency,
it's fine.
Quality needs to be high
## [82:00]
and there shouldn't be any chops.
So for a YouTube live stream,
the protocol that is used is HLS.
For a two-way call,
the protocol that is used is WebRTC.
The way they are distributed
is significantly different.
WebRTC gets distributed
from an EC2 machine,
which means you pay the bandwidth
cost of an EC2 machine,
which is extremely high.
This is like an EC2 machine
is from where,
you know,
you receive the video
in case of an SFU.
If this is where you're running your SFU,
everyone is receiving video from here,
which means your EC2 machine
is being billed
for a hundred GB every month.
Versus,
if you use HLS,
this sort of,
you know,
can be distributed
via CloudFront
## [82:30]
and the bandwidth costs
on CloudFront
are significantly lesser
than that on an EC2 machine,
which is why,
you know,
you might want to use,
which is another reason
to use the second side.
It's also much easier to scale
because CloudFront is a CD
and it pretty much scales itself.
You don't have to worry about,
a billion people can come
and you wouldn't care.
But here,
if a billion people come,
it's a problem.
You have to create
a distributed SFU here on the left.
On the right,
CloudFront sort of scales
to a very big number
significantly, basically.
So, yeah,
that's the difference
between YouTube live stream
and normal live stream
or, you know,
WebRTC live stream.
How do you share iPad screens?
Oh, that I don't know.
How does Zoom get my thing?
So, Zoom gives me
some sort of an integration
using AirPlay and Apple
## [83:00]
and, you know,
directly connect it.
That I don't know how happens.
If the,
answer that,
let me,
if the I scan it
for the IP addresses
of one's own server
or one's own browser,
then how does signaling server
where to send the offer
of the first browser?
Look at the code.
If you look at the code
that is written here,
um,
I have created two variables
here called sender socket
and receiver socket.
I have expected
that whoever is the user,
they send me
that I am the sender,
I am the receiver.
So,
your WebSocket server
## [83:30]
of course needs to have logic
to, you know,
store who is the sender,
who is the receiver,
and, you know,
who should create the offer,
who should create the answer.
I have created it
in a very crude way over here.
But generally,
you have rooms
and whenever someone
is trying to send video,
they become the offerer.
Somebody is receiving video,
they become the answerer.
Twitch and Netflix use MCU.
Twitch and Netflix use MCU.
Why does Netflix need this at all?
Does Netflix have live streaming?
But for Twitch,
no, Twitch uses HLS.
Twitch,
so the founder of Pyon
works at Twitch now.
The project I was talking about Pyon,
there's this guy called
Sean Dupo,
this guy,
who worked at Twitch,
then worked at LifeKit,
## [84:00]
and now I think he's back at Twitch.
He's leading the efforts,
I would assume,
for, you know,
WebRTC on Twitch.
Yeah, he's recently joined back.
This was the project I was talking about,
LifeKit,
who's one of the good companies now.
To, you know,
look at the open source code base,
look at the SFU,
try to fix something there.
But yeah,
I have no idea.
Last time I checked,
at least Twitch was not using
WebRTC just yet,
even for live streaming,
which was using HLS.
But I would assume,
if Sean is hired there,
you know,
they are making efforts to,
to at least try to use
WebRTC there.
But yeah.
If you're using P2P
and no server is there,
isn't it too expensive?
Then why is it too expensive?
It's not expensive
if you're using P2P.
## [84:30]
You don't use P2P usually,
you use SFU,
which is why it becomes expensive.
If you use P2P,
it's very cheap.
You said,
initially,
you compared HTTPS
type of calling,
with HTTPS type of calling.
No,
there is no server,
you just have a signaling server,
it's very lightweight.
So if you're doing a P2P call,
it's actually very cheap.
Did you create WebRTC project
or just explain the architecture
to most of your skills?
I was creating project
in my last job,
or you know,
the job I was currently working at.
And in the new company,
I of course explained
this is how I do there
and this is how I would improve
the system.
Web3 cohort will come,
so enough.
## [85:00]
Chess play as guest
won't work why?
Chess play,
oh yeah,
no idea,
I haven't looked at the code.
Okay,
answer that.
Okay,
one more round of questions guys.
All right.
Did you create the,
okay,
answer that,
I did not create
the WebRTC project,
at least in my C2 interview
that's the one that you're talking about.
I just explained the architecture
in the interview.
I had done projects
of course before that.
So I had written code,
but did not have to do that
in the interview.
We are like,
in WebSocket server,
we first create HTTP
that upgrades to WebSockets.
In WebRTC,
we create a WebSocket
that didn't upgrade to WebRTC.
## [85:30]
WebRTC was never meant
to connect to a server.
It was a peer-to-peer protocol
and that two people
will directly connect to each other.
So there is no concept of
an upgrade,
there is no concept of
a WebSocket server also needed.
Two browsers,
browser one and browser two,
can directly connect to each other.
You don't need an HTTP server anywhere.
So the answer to your question is no,
there is no way that happens.
Do we have low cost of hosting sites
for this thing?
How do we have low cost host,
do we have low cost hosting sites?
No,
I don't think for WebSockets.
I don't think of WebRTC either.
You have to host it yourself
on some cloud.
There is no browser like free,
I mean,
## [86:00]
I guess you can host it on your,
what's that?
Keep forgetting.
Render,
which lets you host free,
yeah,
you can host your signaling server
anywhere basically.
If you're using an SFU,
you have to self-host.
You have to host on an EC2 machine.
You cannot use any free renderer
because you need access
to the ports on the machine.
And you know,
you won't get them
on a free shared instance basically.
So you need your own machine basically.
If ICE candidates are shared,
can files sharing be done
through public IP?
Do we have a different protocol
to share the files?
If ICE candidates are shared,
can file sharing be done
using public IP?
## [86:30]
You can share data
directly by WebRTC
that you need some protocol
to send data to the other side,
right?
And if your use case
is you want to send files,
you can do that.
You can send,
I'm sure you'll find an example
to send a file from 0.1 to 0.2
using WebRTC.
As long as the connection is made,
you can share files with each other.
Can we create a small application
using WebRTC?
Create a video sharing
in two systems
in the same network.
That's exactly what we'll do tomorrow.
That's exactly what's present
in the slides here.
A simple, you know,
WebRTC called
sort of a thingy.
Yeah.
Welcome to Coding Playgrounds.
All right.
Let's see what that is.
## [87:00]
Isn't it better to resize the server
instead of sending multiple packets?
Do you mean instead of scaling it
in a more distributed way?
You can resize the server,
but there are bandwidth limits, right?
Any server at some point
can have 10 Gbps, 20 Gbps,
can't go beyond that.
So you have to at some point
scale with multiple servers.
You can't keep vertically scaling forever.
What is the difference
between live streaming
and video streaming?
I'm pretty,
I would use them pretty.
Oh, this looks like Replit.
Love it.
Did you use the
## [87:30]
architecture we talked about?
Is this from inspired?
Has it been created by the Replit?
Video architecture has been created.
You know, architecture is open.
So I guess I can just read it from there.
Sorry, it's answering a good question.
A few topics are reading 0 to 1.
Oh, boy.
Testing we're doing in 1 to 100.
Merced in tab using WebSocket
is pending.
React query, yeah,
I can do it probably somewhere later.
ESLintop is probably pending, yes.
I have to do it like
probably in two weeks or so.
Just post it as an offline video.
What is the difference
between live streaming
and video streaming?
I guess video streaming
can be done for an offline video as well.
Like, you,
okay, that's,
## [88:00]
there are like,
excellent.
There is something called
live streaming
or live video streaming,
I guess.
And then there is simply
video streaming
or what you can call
recorded video streaming.
When you go to
app.hundredxf.com
and watch a video,
what you're getting back
is recorded video streaming.
The reason the word
streaming is used here
is because you don't get
the whole file together,
big MP4 file,
you get, you know,
in chunks.
So that's what
offline video streaming means.
What does live video streaming mean?
The person on the other side
is currently live
and you're, you know,
receiving the video
from a live source,
I guess.
You did some deep down
WebRTC.
What did you do?
Did you create something
from scratch?
## [88:30]
Not really.
I contributed a little bit
to MediaSoup,
if at all.
Why do I feel
higher than PR?
Then maybe I did not.
I did contribute
to Pion a little bit.
Other than that,
no real deep work.
I think, you know,
we were like a two-person team,
video team,
but eventually
became five people.
There was like a lot
of things to do.
All day left and center
we were just fixing fires
because, you know,
the biggest problem
in any such company
would be,
oh, video quality is bad,
oh, there was choppiness,
oh, people are complaining
calls and half things,
so you have to just debug
rather than implement anything.
I did not,
deep work is a little
too bit of a stretch cave.
I didn't do any deep work.
I just implemented
all of these things,
you know,
very heavily
in whatever companies were there.
And, you know,
when you're doing that,
of course,
from time to time,
you have to get
a little bit deep
## [89:00]
into why there is a problem.
And then, you know,
go from there.
How did you learn
about this architecture
stuff back then,
considering like a good resources?
Great question,
on the job.
I was introduced to,
so my first specific client
was wanting me to just
do something like Agora,
which is an API.
Someone mentioned,
you know,
get stream,
which pretty much
does the same thing.
Then, eventually,
I realized,
I joined a company
and I was just given the task,
okay, use MediaSoup.
Now, that was a new MediaSoup
and I don't know how,
but he said,
you know,
use MediaSoup
and they had P2P
and they wanted to move
from P2P
over to MediaSoup.
This was my first task,
is how I learned.
So, I learned on the job.
Then, after a year
of working there
and learning MediaSoup
from there,
I went to one of their competitors
and then, you know,
told them,
I've been doing MediaSoup
here for a while.
## [89:30]
I know it very well.
from first principles,
because we had,
when you're working
in a company for a year
and you're the one
who's built MediaSoup,
you discuss architecture
sometimes,
how do we scale beyond this?
Other people get hired,
you know,
video team here
in the original company
also became like
two people,
I guess,
two people working
on MediaSoup stuff.
So, you know,
you understand,
you read a lot of MediaSoup
blogs,
a lot of doubts
you get and you reach
the discourse.
MediaSoup has like
a fairly active discourse
where, you know,
a support form basically
where you can read through
some,
it had a job opportunity section,
I don't know if it's still active,
but yeah,
a lot of people
would pay a lot of money,
you know,
but this still seems fairly active,
you know,
18 days ago,
actually,
19 days ago.
So, if you know MediaSoup
well, you know,
we find some sort
of an opportunity here.
That's a brief.
## [90:00]
We need a discourse like this too.
We need like one,
this is like a very nice place
to answer questions
and, you know,
I think they get lost on Discord.
Excuse me.
HLS versus MPEG dash.
Depends.
HLS is good enough.
I don't think you need MPD
almost at all.
Vice versa is not true.
If you use just MPD,
it will not work on iOS,
which is why you need HLS.
Generally just HLS works.
I've built a system
where we, you know,
we're doing both
but eventually realized
HLS is good enough
and you know,
just use HLS
and got rid of the MPD pipeline.
Is video streaming
overlaps with WebRTC?
Sort of.
It does, right?
If you're sending video
to other people via WebRTC,
then yes,
## [90:30]
video streaming overlaps
with WebRTC.
Can you send video
to other people
without WebRTC?
Yes, you can use HLS
in that case.
It does not overlap
with WebRTC.
WebSockets
is the new
or WebRTC.
Please tell the difference
about losing packets
which you explained
by also.
WebRTC came in 2012.
I think I would assume
WebSockets came much before
so I would assume,
you know,
Google this but
I would assume
WebRTC came later.
What I was saying was
since WebRTC
sends data over UDP,
you can force it to BTCP
but most of the times,
you know,
if this is your SFU,
you are sending data
over the UDP protocol
which means if data gets lost,
## [91:00]
it gets lost.
If there is a video frame
that did not come through,
it is fine.
And the same thing
happens on the other side.
The SFU might receive it
but the other side
might not be able to get it
because again,
it happens via UDP.
So if this side
is not receiving a few frames,
is it fine?
It is fine.
If currently my video
chops out for a second,
it's fine, right?
What you focus on is
the live stream
should keep on continuing.
If we use TCP over here,
what would happen?
If a frame gets lost,
it will re-ask for the frame
and then, you know,
it will re-send the frame
but that frame is very stale by now.
It is a frame
from one second over.
What will I do with that frame?
So whenever you have live streaming,
UDP is good enough.
## [91:30]
Even if some data gets lost,
you will see a small chop
in the video
or, you know,
hear a small chop in the audio
and that is fine.
Same happens on a phone, right?
If you want to call with someone,
if there is a chop
that happens for a second,
you don't re-get that chop
later on and, you know,
fast forward the other side
is this audio.
You forget about the chop
and you continue
with the current stream.
So, you prefer using UDP
for most live streaming use cases.
Took this.
I know Tanmay.
I did not look at the PR
but I know you've done it.
I need to take out time
to look at it.
But yeah, good work, dude.
Are you looking out?
Are you in college?
You're probably in college, right?
I don't know.
But if you're looking out,
I think okay.
I can get a job.
## [92:00]
How do you learn?
Okay, answer that.
What's the difference between?
Okay, answer that.
Creation and setting
of local description
and remote description
is fine
but which API sends
offer to the other end?
Oh, there is no API.
If you look at it,
look at the code from me today.
There is no WebRTC API
that lets you send data.
If you look at the front-end code
in the next slide,
you will know this.
I send it via a WebSocket connection.
I do a socket.send type sender.
I do a socket.send create answer.
A socket.send create offer
should be somewhere here.
Why do I not see create offer?
## [92:30]
There you go.
Socket.send create offer.
So, that logic is owned by us.
The signaling logic depends on you.
I am using WebSockets.
I had a WebSocket server
that I had created in the last slide
where I say
if the incoming message is create offer,
then forward it to the other side.
If the incoming message is create answer,
then forward it to the sender socket.
So, since I have written the logic this way,
I own the sending logic.
That specific transfer depends on me.
So, WebRTC doesn't give you an API
to actually forward data
from one side to the other.
That you need to write yourself.
Rust book till chapter 9 done.
Macro skipped a few steps
was interested in metaprogramming
because I was
## [93:00]
skipped a few steps
just because
was interested in metaprogramming.
Generic lifetime practices
much has made
it's actually easy trades
difficult to revise.
Looked at Async Tokyo
here as video done.
Rust link
54.2% done.
Block check basics
smart contracts done.
Understood gas
optimizations
signing transactions
rollups
layer 1, layer 2 chain.
Extending functionality
of the chain
to using oracles.
Looked into
Move and Zoe
feel similar to Rust.
Okay, bro.
Nice.
In the Google Meetup
Microsoft Teams
## [93:30]
there is a filter feature
that we can add to our videos.
How does that work?
That's usually local.
If I do a filter
I have a filter added locally
the video that I'm sending
to the server now
has my filter applied on top of it.
You don't do filter on the server
they get very expensive
if you have to decode videos
usually they're locally done.
And you know
the video that you're sending
from your browser itself
is filtered.
Or it has like a filter on top of it.
Does the filter
okay I answered that
your question.
Does the filter apply on the server
then we receive it back
you see the filter version
same for every participant
filter applied on the browser
yeah on the browser
because you know
if you don't do it on the browser
then the server needs to
decode the video
add the filter on top
re-encode the video
and send it
it gets very expensive.
## [94:00]
What is the difference
I can answer that
answer that
How are you able to build
these projects like
Omegle, Replit
how to approach
what is the process
for a beginner to build projects
let's pick a random website
let's pick
I'm assuming you need
some ambitious use case
just for example right
yeah I think I've just
built a few of these ones
so you know
building it the second time
seems straightforward
but also you know
I'm also not right all the time
maybe it doesn't do
what I think it does
it's just one way to build it
as long as it scales
it's resilient
it is able to cover
all the functional requirements
whatever architecture
build is fine
you should just be able
to prove
if a spike comes
you should be able
## [94:30]
to handle it
you are able to monitor
the right things
at the right time
you know
everything else is
first principles
by first principles
I mean you know
you think
considering I know
that HTTP is a protocol
WebSockets are a protocol
Kubernetes is a thing
pods are a thing
there is containers
which one of these
do I need to use
which are the mode
of the specific application
for something like
Graphite it's containers
for something like
chess it's WebSockets
servers
or real-time communication
for something like
what's the other
the opposite
Omegle it's
you know
WebRTC
and you know
considering you have
enough knowledge
now of SFUs
and
the fact that
WebRTC is a peer-to-peer
protocol
you can decide
which is an Omegle
like use case
so probably need to do
peer-to-peer
## [95:00]
so yeah
that's how you decide
alrighty guys
we'll call it here
oh god
we're a long class
tomorrow we will do
the implementation
of what we've learned
today
we'll try to
first go through
this implementation
from slide 3 to 8
then we'll try to
integrate it into chess
and if you want to do it
yourself
you should
before tomorrow
alright
try to do it
create a PR
create a video
and show what you've done
that's the easiest way
for me to look
I really have to do the code
but yeah
that'll be a great assignment
if you want to try it yourself
with that
let's end it
a few more questions
so last like our questions
then I'll call it
Rookie seems too busy these days
can you do a DM on Twitter
DM Ankur if that's the case
## [95:30]
but if Rookie is busy
that's a problem
we probably need another mod
if that's the case
people will bring you
with
GitHub issues
please create
all right
but yeah let me know
if that's the case
tag me
let me know
he doesn't respond
happy to you know
get another mod
I think we need another person
there's a lot of people to handle
what are the open source projects
using SFU we can contribute
using an SFU
go to MediaSoup
search for MediaSoup on GitHub
## [96:00]
you'll find a bunch of them
but you know
as I said
rather contribute to LifeGit
contribute to MediaSoup
the founders of MediaSoup
work at Miro right now
I'm assuming
because they created
their own Zoom like product
called Around
didn't do very well
so they got acquired by Miro
Miro's also a big company
getting to their eyes
one of the core managers
of MediaSoup
now has his own
Web3 company called Subspace
he's a founder
there is like 20 mil
or something like that
if you show him
you can contribute to MediaSoup
in Rust
I'm sure you know
he'll be open to conversation
at least
what else
yeah so MediaSoup in Rust
is one place you can contribute
but you need to know a lot
of web artists to do that
MediaSoup has like a Rust binding
as well
just like you can
do an NPM install
## [96:30]
MediaSoup
you can do a cargo ad MediaSoup
as well
so that might be one place
to look at
other than that
as I said
LifeGit is in Golang
but LifeGit is a
I guess a be hiring company
at least from you know
my knowledge
so you know
that might be one place
because most people
most companies I used to work at
are now all moving to LifeGit
so I would assume they're doing well
back in the old days
in the 2G
I used to play video games
and then pause it
after 5-10 minutes
the whole video gets loaded
to avoid all the buffering
this doesn't work with FI
like if you pause
and load 2-3 minutes
then it stops
what changed
in the protocol
any idea
no idea what used to happen
what do you think
used to happen
I used to play video
and then pause it
after 5-10 minutes
the whole video
ah
## [97:00]
got it got it got it
yeah
yeah
so HLS
will not fetch
all of your packets
I'm assuming
what you're saying
is you used to pause
wait for the whole video to load
and then you know
play the whole thing
but now it doesn't happen
because now everyone uses HLS
and HLS
the way the protocol is written
it asks for the next few chunks
never really asks for the whole
set of chunks together
I'm sure there's a way to change it
but yeah
that's why it's not happening right now
maybe there was a different protocol
I mean
there was a different protocol
being used before
and maybe that protocol was like
you know
whatever I can get
I will keep fetching
suggestion by building on Rust
which makes sense in Rust
that is a good question
try to
## [97:30]
connect to
Zerotha APIs
or you know
some training mode APIs
speed Zerotha
grow
in Node.js
and then try to do the same thing in Rust
and try to see
what has more
what has lesser latency
and how can you make it even lesser
what do you have to do
you have to let's say
place trades
you have to create a simple bot
that
checks the
no
not that
keep forgetting
that
so maybe create a trading bot
between Binance and Kraken
forget anything
everything I said about Zerotha
create a trading bot
that tries to you know
find any arbitrages
## [98:00]
if they exist
if the price is a little mismatched
on Kraken and Binance
let's say
then no
tries to trade
that's what most
traders do
they do a bunch of other things
but this is one thing they can do
is you know
find a price difference
and try to capitalize on it
and their speed matters
too much
Rust is just one way
to increase speed
that you know
you have your application
deployed in a bunch of
machines all around the world
that all try to replace
your relevant order
but yeah
that's a decent-ish idea
because you try to create it
in Node.js first
try to create it in Rust
then see
are you able to get prices
from Binance faster
in Rust
are you able to
send trade requests
## [98:30]
to Binance faster
that's one decent
okay
all right
we'll call it here guys
there's an e-commerce website
I'll look at
and then we'll call it
looks pretty decent
looks pretty
yeah
looks pretty good
is the UI like
kind of retro by choice
probably is
yeah man
looks pretty good
all right guys
let's call it here
I will see you guys tomorrow
have a good night
