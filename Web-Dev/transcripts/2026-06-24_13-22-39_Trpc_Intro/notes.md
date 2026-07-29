# Trpc Intro

## [00:00]
so hi everyone uh might feel a little low my tone today that's mostly because it's a little late
right now i'm slowly moving my sleeping pattern up a bit so by next week basically we should be
fine uh this week so this is now the time where it would be good for you guys to start to become
slightly more independent especially the people who have been following the classes i know a bunch
of you are lagging behind and still at anywhere between week three to week 12 and if that's the
case it's fine um but this is a week around which i was obviously urge everyone to um look at projects
a little ahead look at topics a little ahead and start to look at open source projects as well
## [00:30]
the thing that we're discussing today is probably the biggest blocker you would have if you try to
go through the cal.com code base um the cal.com code base uses trpc it is something we haven't
discussed until now if you open that project one of the places you'll get overwhelmed at is the back
end because the back end uses trpc that's what we're going to cover today and maybe tomorrow i'll take
you through a bunch of cal.com um files and sort of their code base and we'll understand how easy
it is to understand the back end if you know this thing but if you do not know trpc then of course it
will be a little harder um it is a moderately hard concept although this is something uh that can
very well pattern match if you've done back in before if you have written express servers it should
## [01:00]
be able to throw a pattern match and understand okay this is what is happening this is how we're
creating a back end um but it is slightly advanced um not too advanced because backends are usually
easier to understand than front ends if you go from vanilla html cc javascript to react if you go from
react to next those are slightly harder back end systems are generally easier to understand so even
though the thing that we're discussing today is new and is sort of hard i feel that most of the people
should be able to get through it uh again as always we will keep taking polls and uh we'll try to sort
of maintain the 85 percent percentage because uh this is a hard concept um and we'll do a very big
## [01:30]
checkpoint in the middle so we'll understand the basics very well first we'll do a checkpoint and
then only after 85 percent proceed do we move to the advanced stuff this week completely is for trpc so
there are some basic things to cover today and maybe some advanced concepts and tomorrow we'll cover
basically the rest of the things that will be the general flow of this week um yeah let's get into it
uh so trpc is not using any um codebase especially the codebase that we'll be looking at but cal.com does
use it so this you could say the new technology is a new technology but the goal of this week is okay
hunting one you can go through cal.com codebase uh without this you won't be able to start to uh
getting out of our comfort zone a little bit because this is that one technology that might differentiate
## [02:00]
you from other engineers or that might filter out a good crowd uh when it comes to some open source
projects every open source project might have one or two technology like this um for example if you look at
back back back back to this graph if you look at cal.com they use trpc um if you look at dub.sh they
use an analytics engine which i guess is not won't be too difficult to understand but every project
other than the basics of mern which is front end in nextjs back end in nodejs and pisma as the orm and
maybe sql or postgres as the database other than all of this there are usually some small niche
technologies niche libraries that they're using our goal is to now be able to understand can we learn these
## [02:30]
either on our own right not to take a we i am here to guide you and we're doing this together but at some
point you have to start to learn technologies yourself and that's sort of the inflection point that we're trying to
each again if you've not followed along the course until now then don't worry about any of this advice
but if you've been working well and if you've followed along completely until week 13 that we're
at that would you know if you followed along until week 13 then at this point i would urge you to
create a lot of projects and start to type people into technologies new technologies the things that
we're going to learn the next few weeks try to understand them yourself and see if you're able to
all right let's get right into trpc big question is what is trpc and why trpc so focus on the last three
## [03:00]
letters here rpc it's a very common term used it stands for remote procedure calls what does that
mean in our back-end systems generally when you're writing even lead code problems you define functions
right these are also called procedures and remote procedure call basically means if i can call a
function remotely that's called a remote procedure call let's try to understand that on a diagram
until now this is how our back-end systems have worked there has been a back-end http server
and you had let's say a front-end in react or nextjs your front-end sends what kind of requests it sends
## [03:30]
http requests or what are called arrest requests which have the type of the request some body uh sometimes
some headers and the server responds back with some response this is the communication that we've done
until now in a very basic full stack system where you have the front-end internet react back in let's
say node.js you send an http request you get back a response this is what's called rest or http
but there are some nuances to learning this technology you need to know what's what is get what is post you
## [04:00]
need to understand the http protocol well wouldn't it be nice if there was a back-end system it had a
bunch of functions for example create to do function and create user function and delete to do function
and you could in your react front-end code simply call create to do and send arguments there title
description without understanding the http protocol wouldn't that be nice arguable whether this is nice or not
because most websites still use http and as a back-end engineer you need to understand the http protocol
## [04:30]
but let's say you do not want to in that case is where remote procedure calls come into the picture
what are remote procedure calls basically means you're calling a function on another server and getting
response from it under the hood it still uses http it still uses maybe some other communication protocol
there is no way for you to you know call a function here natively if i if i'm on this server and i
called create to do then you sort of if you look at the assembly code you're making a function called to that
specific uh function for example create to do function and your call stack is going there and
then the function is getting executed you can't really do that remotely you are effectively sending
## [05:00]
an http request only your client or like the library that you're using on the front end in your react
application has very nice functions for example create to do function you just call the create to do
function it does an underlying http call which you as the application developer don't have to worry about
that is what remote procedure calls stand for you have under the hood still using http but you as the
application developer you as the front end developer only call create to do which does what's called a remote
procedure call and you don't have to understand okay what is get what is post what is body use call
the function name you send the right set of arguments under the hood everything happens and that is
what is done by the rpc library in our case the library that we're discussing is called trpc but there
## [05:30]
are various libraries that do the same thing another very famous one is called grpc which i think is
written by google which lets you do almost the same thing which is on your server you define
functions on your client you simply call a function and you don't really understand the underlying
communication protocol and how the request is actually going out how you are receiving the response all right
that is what rpc is trpc is a library written in typescript that lets you do remote procedure calls
which means you write your back end code in a way where your functions are sort of exposed rather
than http endpoints being exposed again under the hood http endpoints are being exposed but you
## [06:00]
will never worry about that you as the application developer write some functions and then on your
client side you simply call those functions under the whole the request happen this might feel very
similar to if you remember from the nevermind i was giving the open api class example but let's not do that
remote procedure calls what is it you write your backend you write a bunch of functions you go to your front
end you can call those functions but to facilitate this you need a library that sort of creates auto
generates this front-end uh code where you can call these functions and also gives you as the backend
developer the all the tools to write these backend uh functions and that's what trpc lets you do all
right let's look at some features of trpc and then we'll try to uh just start coding and get right into
## [06:30]
it trpc switches can we have automatic types on front end and back end what does that mean uh if until now
you might remember we've written express backends and we've written next year frontends whenever we
write a route similar to this let's say app dot get slash to do we get some input from the user if
you might remember we have used zod in the past for input validation here this is how we write front
end code sorry backend code and here we can do backend checks and make sure that the user has sent us the
right schema by using zod but on the front end we never did validations on the front end we sometimes
if you might remember were able to infer the type from zod and then use that type on the front end but we
## [07:00]
never really had very strict type checking on the front end we only had strict type checking on the
backend front end would simply do the fetch request and send the title and the description that's not
great it would be good if the library that you're using in the front end gives you very nice types
and trpc does that you write your backend server and on your front end you get very nice types
how we will see very soon secondly it writes generic you have as the application developer when you're
writing trpc backend let's say a to do application you write very generic code that can be converted
into an express backend using a command or like a simple auto generate tool it can also be converted
## [07:30]
into an xjs backend so these frameworks keep changing express was the primary backend framework and you know
people used to deploy it on aws then suddenly next just came and xs lets you deploy on the cloud
for free and also deploys your servers on the edge so people are like now we'll write application back
in the next the problem is a lot of big applications were written in express it's very high hard to
migrate from an express backend to an xjs backend and hence wouldn't it be nice if you just write your
code once in trpc and then you tell trpc bro please convert this code and serve it as an express
backend or please convert this code and serve it as an xjs backend so that's another big uh sort of feature of
## [08:00]
trpc that you write your code once and then you can decide whether you want to serve it as an express
server whether you want to serve it on an aws lambda whether you want to serve it on an xjs backend
and like a bunch of these adapters it under the hood takes the pain of converting the generic code
that you've written into express or into nextjs all right why trpc for us cal.com uses it it'll be very
hard to understand the backend code of cal.com if you don't understand trpc so that's our goal
for why we're trying to learn trpc during this course all right let's dive deeper into the second point
let's say there's a to-do application you have this is the backend code of the to-do application
## [08:30]
if you're writing it in express app.get slash to-do let's say there's a get endpoint
probably a post endpoint where you get the title and description so assume this is post what does
this endpoint do it lets you create a to-do you get the title you get the description you do some
database stuff mongoose.insert the to-do and then you return to the user some response this is how you
write a basic http endpoint in node.js specifically in express index.js this is how you do it in your
source slash pages slash api whatever you define here hello.ts a.ts api.ts user.ts can expose
## [09:00]
endpoints and this is the way to do it which is that you export a default handler or default function
where you run all of your logic get the request parameters do all the database logic here and then
return the response this is how things are written in express and this is how things are written in
nextjs as i said when nextjs did not exist people wrote all their code like this now people are like oh
nextjs backend are superior so they have to convert all this code to this code which is very hard
that's where trpc helps you a lot you write your code once and then you can be like go use this back
and use it back and if in the future new backend comes someone will write an adapter for it and
you'll be able to convert your generic code into that new fancy stack how does trpc does it it does
## [09:30]
this by using something called as adapters which is let's say you are a company like express.js or
library like express.js or library like next or there are a bunch of many other popular libraries that
written here you can write an adapter and any existing trpc application can be converted to your
backend so that's how they sort of created a base layer of writing apis if this is how you write
not exactly apis rpc functions and whoever in the world wants to create their own http servers can
use existing trpcs and integrate with that so you as the application developer simply write some
## [10:00]
trpc code which basically means some types of code only but you define very nice this is my function
this is the input this is the output and when you're serving it you can decide i want to serve it by express
or i want to serve it via next or there's fancy technology you can serve it via that so this is
code that never runs on a server this is code that runs on a server this is code that runs on a server
and this auto conversion is done by the trpc compiler or more specifically the adapters your end user in
your browser interacts with either this or this based on how you have deployed your backend and you can
## [10:30]
basically use uh one of these many famous http servers to deploy it each has their own benefits
express is easy to understand lets you deploy very easily to um bare metal aws all that jazz uh fastify
is a famous uh auto scaling solution and lets you sort of pay only based on your pricing aws lambdizer
what's called a serverless solution where you pay very less only pay based on per function usage things
like these trpc gives you the benefit of writing code once and then being able to deploy any one of
these stacks and how does that we'll see all right these are the two benefits what are the two benefits of
## [11:00]
trpc if someone asks you this interview question automatic types on front end and back end which
means you write your back in code once you get very nice types on front end what that means you
will see very soon secondly you can write generic code just once and it can be auto converted into
whatever back end you want so that if there's a new fancy backend technology in the future a fancy
backend http server a fancy way to deploy http servers in a serverless fashion in a auto scaling
fashion in a new cloud trpc will take care of it someone in the community will write such an adapter
for it and you can simply migrate your application very easily all right these are the two benefits of
trpc this is like very popular not very popular very nichely popular but is used in big
good projects all good projects sort of starting starting to adopt it so it's good for you to
## [11:30]
understand all right now let's dive deeper into some concepts by going into the trpc official
documentation so this is the concept space which gives you a very high level abstract idea of what
trpc is and why it's used let's start reading it so as i said trpc may into focus on is rpc which
stands for remote procedure call what is rpc what mindset should i adopt when i'm trying to use
the rpc and writing my back into it rpc it's just a function rpc is short for a remote procedure call
it is a way of calling functions on one computer from another computer again under the hood uses http
## [12:00]
or whatever but you as the application developer it feels like you're simply calling a function on your
machine only but under the hood it is making a call somehow to a server somewhere else communicating
with it getting back a response and showing it to you with the traditional http rest api the things
that we've used until now you call a url you get a body you give a body you get headers you get back
response with rpc you call a function and you get a response that's the high level difference
between both these things so this is how we have done things until now where on our react code this
is how we send fetch requests to get data this is how we'll be doing things now that we have a
trpc you'll simply be calling some how you get this api function or like some high level variable
## [12:30]
and you can simply do api.users.get user by id or get by id send your arguments and then go to go
versus writing this code understanding what is fetch what is the kind of uh request that you need to
send so on and so forth all right don't think about http rest implementation details whenever you're
using trpc or any rpc library don't worry about how is the communication happening you can
still open the network tab and look whenever you do an rpc call you can still see requests going out
you don't have to look at them you just have to feel how this function is being called on my machine
even though it has been called remotely hence the word remote procedure call all right now there's
## [13:00]
some vocabulary um this is specific to trpc every library has its own you have to understand maybe
just three things for now and maybe also four things and then we will get to context and middleware
later on let's start with the first one procedure a procedure is an api endpoint basically
it tells me how this is one function that my end users can run so get user by id create to do delete
to do each one of these is a procedure procedures can be of two types either a query or a mutation
it is in their head created two they could have created five they could have created one you can
just suffice with query you can just suffice with mutation but just like in http servers it is a good
## [13:30]
practice if you're changing data you send a post request if you're updating data so if you're adding
data you send a post request if you're updating data you send a put request if you're getting data you send a
get request similarly in trpc it is a good practice if you want to get data from the server a procedure
that gets some data you create what's called a query we will see how you create that but from
an extractive level if you want if your end user wants to get some data for example they want to
get all of their tools in a tool application they will you will create a query on the back end if they
want to update data which means they want to add new to do you will create a mutation on the back end
what these mean we will come very soon but these are two terms that you need to know you either
## [14:00]
just like in http servers you create either a get request or a post request or a put request
in rpc specifically trpc you either could create a query or you create a mutation these are the two
high level procedures that you can create either a query or a procedure or a mutation what does that
mean if you want to get data you create a query if you want to delete data update data add data then
you use mutations all right lastly there's this thing called router which is a collection of procedures
this is similar to uh the app variable in express so if i go back a slide this app variable is like a
router where you say app.get on this endpoint do this app.post on this endpoint do this similarly trpc has a router okay
## [14:30]
there are five procedures combine them together and put them in the top level router variable so that's
what a router is what are the three things four things we understood specifically just three
things a query a mutation and a router what is a router it is similar to the app variable in express
what is a query anytime you're writing app.get in express you will create a similar corresponding
query in trpc what is a mutation anytime you're writing app.put app.post in express you will
create a corresponding mutation in trpc that's a high level and if you look at the code difference
## [15:00]
between the two it's something like this don't worry about this syntax too much right now just at a
high level try to understand what's happening app.get slash to do let's say there's a get endpoint that
you've created ideally it should be post because you're getting the title and description from the
end user you're putting it in the database and you're returning back some data to the user okay
the title the description and let's say a dummy id for now the equivalent of this in trpc looks something
like this now don't worry too much about the syntax from a very high level right now you get a router
variable from somewhere just like you get an app variable here you define it above we will get this
## [15:30]
router variable somewhere from above from trpc inside the router if you remember from these docs it says
a router is a collection of procedures i have defined one procedure here the to do create procedure which
is similar to in the http world a post endpoint that lets you create a to do the to do create procedure
expects what kind of input so you have to be very strict in trpc and give the input up front
you can use zord for it again if you don't know zord yet don't worry about it uh we will sort of
understand this a little bit better when we start to code but you have to define the input very
strictly versus here if you look at it we never really said uh you know the input needs to be
## [16:00]
strictly this you can do a zord check here which is the same as what trpc does for you here okay
how many the input for this it needs to be idle which is a string and description which is a string
and then finally dot query which is similar to dot get here because we're sending a get in point uh
get it's like trying to get data from the server while we're trying to post it here so ideally this
should be dot post and this should be dot mutation but assuming this was the endpoint to get data
then this would be dot get and this would be dot query since this is an endpoint to actually put
data on the server this should be dot post and this should be dot mutation that's the only difference
and then here you define all of your logic to do all these things and this is how you can extract
## [16:30]
the input from the user and this is how you get you used to get it in the http server so just look at
this for maybe a minute both the code on the left and the right look at the differences let me do a
quick recap and then we will proceed and starting to code what's the recap we are learning about a new
library called trpc it gives us a bunch of benefits what don't worry about it it gives you benefits
it's a new way to write back-end systems how do you write a back-end system in trpc and how is it
different from how we've been writing it writing it in express if this is an express endpoint to
assume this was posted here so this is an express endpoint to post a to-do on the server you get
## [17:00]
the input from the user like this you do some database stuff which is you put the specific to-do
in mongo in using prisma in sql so on and so forth and you return to the user the title the
description done false and some id you can also get the id from the database here what is the equivalent in
trpc it is create a router so this router variable is similar to the app variable
the dot get is similar to the dot query here if this was a dot post this would be a dot mutation
and uh the to-do create name is similar to an identifier for this specific route so
whatever you name this is the function that the end user will call on the client client
## [17:30]
if you don't understand this that's fine don't worry about it we will see this very soon
inputs need to be very well defined here in trpc this is the input that this function expects
which in this case is an object which has a title and description both of these are strings
and then the body is basically the same this is how you extract the input for from uh in a trpc
backend this is how we've been extracting uh inputs in our archaic express backups all right
so go through look at both of these things take 30 more seconds and then we will do a pull and
based on the results we will proceed one thing that we've not covered yet is how these functions
## [18:00]
get called on the front end for this you just do a fetch call we will see how a client is
designated for this and you can do remote procedure calls on the client but we will come to that once
we start coding
all right let's do a poll
## [18:30]
80 i was very strict okay we will only proceed at 85 so we'd love to know from the 20 what's up
and which part seems a little weird what is public procedure this thing i will explain very soon when
we get into the coding a bit um this is basically as you remember here yeah you have to create procedures
and this is one way to sort of create it how you get this public procedures we will get to very soon
that is a good question um where does the z come from in trpc so z is the zord library that we've
been using until now so this is an external library that lets you do input validation we have
## [19:00]
done this in the past when we were discussing zord a few weeks ago and you don't necessarily
have to just use zord you can use a different input validation library trpc supports a bunch of
these the one that we used uh or the one that we're using the specific tutorial is zord but this is an
independent library that's where the z variable comes from when we start to code you will sort of
bring it locally on your machine and see what library it is and what it does uh is a python
wrapper to any api example of rpc i don't understand what a python wrapper is so i wouldn't comment on
that let me open sat again is any 20 the main idea of htp protocol was to maintain a standard doesn't
this deviate from it this is also standard right rpcs are also a standard you do remote procedure calls
## [19:30]
you define functions somewhere and then another person calls it so this does deviate from it but there
are benefits to it it gives you automatic types on the client which is something you will see very soon
some people like it some people hate it uh but uh but this is something that's been used so but i do
agree i should be is a standard but like you could argue that pc is also standard so under the hood
this converts the code into required express or nexus equivalent sort of yes you write this code and
then you tell it you convert it to express or you can whatever um nexus and this yes this converts it
into that code and then you start that specific backend server or nexus server uh based on what
## [20:00]
conversion i will use or what adapter you use the thing that we discussed here there are a few
adapters that they have based on which adapter you finally end up choosing uh this gets
somebody into that sort of code you have it what is the dot input equivalent in express repeat the
dot input thing yes so in express there is no need for you to very strictly defined kha bhai this needs
to be my input type you can and when you do that you use something called zod so if you might remember
from if i try to go a few weeks ago i don't remember which week exactly so i'll try to keep this short
if i can find it great if not okay never mind so there is no exact equivalent expressed in express you
## [20:30]
don't have to do information but it is a good idea to do it because your end user can send you any data
the title could be very long this could be uh have some let's say real terms that you don't want
this could be 500 letters and you don't want an end user to be able to send 500 letters this could
be a number this could be an object you need to do what's called input validation the library that we
have used in the past to do information is called zod and over here is where we would do a check if
you would do z dot save pass or like the zod type dot save pass and make sure you have
this record body follows a certain pattern this is the equivalent over here this z dot object we
## [21:00]
have created in the past in express and we have done validations here this z library is the same
as the z library we have used here and here we had to do a manual check here kha z dot save pass make
sure that the record body follows this specific pattern it is a title and description and both are
strings in trpc this is how we do it that's the equivalent of input validation here and why you
need it in trpc is because you need to very strictly say kha this is my input for this specific
procedure or the specific to do create function so that whenever you automatically generate the client
the client knows kha these are the inputs i need to send whenever you're trying to do
## [21:30]
this remote procedure call so whenever you're trying to call a function on the other side you know the
arguments that you need to send because they have been clearly defined here versus if you look at
express we never really clearly defined kha this to do expects these inputs when we converted into the
open api spec we sort of little bit saw how you can tell the end user what inputs they need to send
but generally when you're creating an express backend your end user can send you anything right
unless you do an actual validation here azord dot pass make sure that the title is a string description
is a string the end user can send you anomalous data which could sort of mess up with your database
## [22:00]
if they send a very big object here that will create issues in your database but if you use drpc it
will validate kha hi title should be string description should be string only then will the control reach
here else the control is sort of the project itself will won't compile and we'll see that very soon
and that's because this creates a client for you automatically if you send the wrong data there
the front-end client will sort of complain and not compile your code will not compile and you won't be able to send that
earnest call if you are able to somehow send that earnest call zord will make sure the control does
not reach here trpc will make sure the control does not feature all the validations will be done
but there is no equivalent of this in express unless you're doing explicit zord validation
## [22:30]
at this point somewhere all right good question let's do a quick poll again
all right good to go
91 which is great let's start to write a code some code let's create a basic to do application server
and client and we won't really be writing the client uh in a browser so we won't be writing a react
application we will sort of be writing a node.js backend only that is able to make remote procedure
calls you can use that backend as such in your uh react application your next application the next
application will also be able to make the same calls but today for today's uh plus just to make sure uh
## [23:00]
we're not getting into front-end code too much today we'll write our front-end in what it's sort of in
node.js only which might sound weird how are we writing front-end in uh node.js and the answer is we're writing a client a client a client could be a node.js client it could be a postman it could be a client.
it could be a postman it could be uh what do you call it uh react app it could be a next app a client is
just someone who either sends an http call to a backend server or in our case does a remote procedure
call a client could be anything it could be postman it won't be postman in case of rpc but it is postman
## [23:30]
when you're sending http requests it could be a mobile app
it could be a native app it could be not just it could be whatever in our case today it is going
to be not just so backend is going to send rtc calls to another backend all right even though it is a
backend it is still called a client because it's what's calling the thing on the other side all right
cool the way we're going to do this is initialize an empty project and we'll go through their quick
start and sort of build upon it and create our own use case which is creating a to-do application
what are the endpoints that we need uh create a to-do and then maybe update a to-do two endpoints we
need and we'll do authentication later on so don't worry about users yet just let anyone do a remote
## [24:00]
procedure call and put a to-do in a database then let them update the to-do by sending an id these are the two
procedures we need to create what was the equivalent express we would have to create two endpoints
today we're creating two procedures all right please initialize an empty repo i'm going to do the same
would urge you to run this locally or you can just follow along so i'm going to create a new directory
call it uh week 14 1. i'm going to open it in visual studio code
## [24:30]
all right i have an empty project open here going to give you guys 10 seconds to do it yourself in
case you're wanting to follow along cool let's initialize an empty package.json here so npm
init-y will create a package.json file here let's create a tsconfig file which is tsc-init or npx tsc-init
this will create a typescript tsconfig.json file package.json is this thing right here maybe one
thing you can do is create an out there here and make it dot slash dist so that your javascript
## [25:00]
code that's finally created from your uh typescript code is put in a new folder the disk folder and
sort of cleaner and separate from the typescript code so i would urge you to do three things thing
number one npm init-y make sure you're running it in this folder tsc-init or npx tsc-init to
create tsconfig and number three change this out there to be dot slash list all right cool
let's look at what's the next thing it tells you it says install these two libraries so trpc exposes
## [25:30]
two high-level libraries that you are using right now it exposes a bunch of others but these are the
two important ones at trpc slash server at trpc slash client right now we're putting all the code in
the same call it monorepo it's not exactly a monorepo but yes a single folder which is going to have a
server folder and a client folder is what we're is how we're sort of uh doing things today you can
convert this very simply very simply to a monorepo the al.com does that you can create a package for
the server package for the back and so on and so forth for now we're keeping things simple we have
a single folder in the single folder i'm going to create a server folder and i'm going to create
a client folder so this is what my folder structure looks like finally i have an empty client folder an
## [26:00]
empty server folder and a top level package.json a top level tsconfig.json all right i have installed
these two libraries hopefully you have as well now let's look at the things that i've written here in the
slides there are three steps usually two writing a backend in trpc step one initializing trpc step
two defining your router step three using the adapter to serve the api this is the smallest
basic boilerplate code you need to write let's start with step one and then we move to step two where you
actually write application specific logic which in our case is going to be to do a specific logic
## [26:30]
before we do that let's initialize trpc the way to do that is they've already told you this in
server-trpc.ts put all of this code we'll try to go through each one of these very soon so in your
server folder create a new trpc.ts file and paste all of this code let's try to look at what the code
does we call init trpc.create this returns a t object or whatever you want to call it you can call
it trpc just general practice is to use it call it t similar to how general practice in zod is to
call it global variable z then we export two things from here this is again general practice you don't
## [27:00]
have to create a new trpc.ts file but the general practice is as it says first let's initialize
trpc backend it is a good convention to do this in a separate file which is trp.ts and export
reusable helper functions instead of the complete trpc object which means you could have simply
exported t from here export const t equal to init trpc.create but generally you don't want to
export the full object you want to expose just two things a few more things later on but right now
just two things a router and what's called a procedure so someone who was asking what is the
public procedure where does this public procedure comes from the answer is this file the router
## [27:30]
variable the public procedure variable both come from this file the trpc.ts file where you define
these global variables and export them the router which is similar to the app variable if you were
using express and public procedure which is a top level procedure not really a procedure it lets you
create other procedures it is a variable that lets you create other procedures for example here is a
to do create procedure that we had created it was a query could be a mutation but the public procedure
variable this variable right here lets you create a bunch of these queries and mutations so these are the
## [28:00]
two objects that we export right now router which is similar to app public procedure which is similar to
uh not really similar to anything but maybe similar to nothing not at all similar to anything in the
express world but this is what lets you create procedures these are the two variables that you need
to worry about right now it's not clear and also are you able to reach here i'm going very slow at
least until the first one or two endpoints and then we can increase the speed all right 86 pretty
good hopefully you guys are able to follow along let me remove these comments so it looks slightly
cleaner initialize export these two now what's the next thing it asks you to do it says create an
## [28:30]
index.ts file which is where we will define all of our procedures so let's create index.ts file
import router from dot slash trpc then write all of your code which we had written in the last slide
and then do one more thing at the very bottom export type app router equal to something
let's look at all these three things one by one the first thing it does is imports the router variable
from this trpc.ts file again in the express world this would have been exposed const app equal to
express and then in index.ts we would have imported it and done an app.get here
## [29:00]
since this is trpc what is the variable that is export the variable that exported is router how do
you use it on the other side you create a top level app router inside is where you define your
procedures the first procedure we want to define is let's call it create to do and how do you
define a procedure let's scroll down a little create to do is public procedure where does public
procedure come from again comes from trpc dot input what should the input for a public procedure be
specifically a create to do app be it should have a title and a description that's what the end user
## [29:30]
should send you that is what you will define here before you do that you need to add an input
validation library to your code there are many and trpc also supports many the one that we have been
using and we will use today is zod so in your terminal before you proceed from here please run npm
install zod so you can get zod the library into your code base and this is where the z variable
comes from for whoever was asking so these guys basically have no input here but we want input
so let's move to the third point here and see what it says import z from zod so this is how
we've imported zod in the past and this is how we've created types in the past for example const
## [30:00]
to do input type equal to z dot object title z dot string description z dot string
we have done this in the past when we were doing input validation express to do the same thing in
trpc you can either define this object outside and pass this in as an input or you can just take this
whole object and paste it here this looks slightly cleaner so i'm going to keep it like this and we
have defined what is the input that's expected for this procedure finally we have to define the
body the way to do that is is this a query or is this the mutation the answer is since the user
wants to update some data post some data this will be a mutation again you could totally just write
## [30:30]
query here it will just work for similar to how you can simply send post requests and do everything but
what's the general practice given you want to put some data you send a post request when you want
to get some data you send to get requests and so forth this is a standard practice for you to
use the right thing between mutation and query in this case we're using mutation because
mutation is what is standard practice to follow if you're trying to mutate data on the server
which in this case we are trying to create a tool on the server all right here you define a variable
uh sorry function let's see
yeah function uh this might feel a little weird to people who have not done callback function in the past
## [31:00]
which is you send a function as an input to a function we've done this many times now hopefully
this isn't too difficult and this is where you get access to everything if you want to know the title
you do const title equal to ops dot input dot notice i get a very nice type safety here i press dot
it tells me there's a description variable there's a title variable this is one of the benefits of using
trpc and we see this very soon on the front end client as well but right now it gives you very nice
sort of code completion which is something you don't get in this world in the express world you never
## [31:30]
know record body dot does not give you auto completed title or description trpc does because it's able to figure out
okay huh input type looks something like this hence ops.input.title should exist similarly description
should exist as well we get the title we get the description do db stuff here we're not doing
that yet but we can and finally uh return so rather than doing res.json or whatever you can
simply return in this case let's just return id one and maybe that's it maybe let's just return
the id of the new tool that was created maybe let's make it a string because we'll be using
mongodb eventually mongodb does return a string id so let's return that here and let's try to go
## [32:00]
through the whole thing again one more time and i would urge you to maybe uh go first so we reach
this point and then we proceed a quick recap is this is how you create an equivalent of an http
endpoint in trpc you get the router variable from where from the file that we defined and here you
see at the first endpoint of mine or the first function of mine is has this input it's all created to do
the input that it expects is this a title and description it is a mutation and this is the
logic that should run whenever someone does an rpc call whenever a browser does an rpc call another server does an rpc call
a mobile app does an rpc call this is the code that should run and this is how you create a very
## [32:30]
first sort of function and not endpoint but equivalent of an endpoint in an express server
we have not yet exposed it by express we have not yet used adapters we have just defined a router
this is the one thing you need to define always and then converting it into an http server creating
an http server out of it using expressness is the third step that we cover before that is this
part clear as to how you can create an endpoint of your own very good okay cool so let's proceed um
lastly one important thing to know is this thing that's been exported the only thing that this
## [33:00]
index or ts file exports is this type called app router which is uses the type of variable and
app router so type of basically lets you for example if i write let x equal to one two three
what would type of x be
if i hover over it it will be a string it gets the type of the specific object if i make let x equal to
to title one two three now if i hover over it what is the type of this x variable let me just make this
y it is an object which has a title which is string that's what type of does what are we getting the
## [33:30]
type of we're getting a type of app router how is it created trpc creates it however over it what does
it look like some bunch of things you see here important thing is this create to do somehow this
app router type has this create to do procedure why is this useful it is useful on the client so let's
quickly create the client which again for now even though it is not just application it could the client
could be a react app could be a nextjshap so on and so forth for now it's just a another backend server
or another sort of index.js file before we do that serving the api now that we have defined a router
we can serve it this is where adapters come into the picture do you want to use express do you want
## [34:00]
to use the standalone which i think is their own implementation of an http server or do you want
to use express or nextjs on and so forth this is the third part in this slide right here we have
initialized trpc in the trpc.ts file we have defined one router which has one procedure the
created procedure step three is serving it using whatever adapter you want since we're not using express
right now not using anything else we will use the standard standalone router so copy the first line
paste it here and lastly copy last two lines and then paste them either above the export or below it
and you're good to go your backend server is done your backend server will run on a port 3000 again
## [34:30]
it is an rpc call under the hood is using http but you have one think of it as an rpc call which means a
function being called remotely on a server our backend is complete now let's look at what the front
end code would look like this is the complete backend code if you want to look at it there is a well this is too much
this is the server db.ts file let's not get there this is the code in case you want to follow along
and reach here it's a little too much for one page but let me try to put in one page as much as i can
this is all the code for our backend server if you take a screenshot marinate whatever from here it's
## [35:00]
just creating more and more functions the only thing that's left is how can you call this on the client
so let's do that next and then we'll take a break setting up the trpc client again the term that's
used is client but the client can be in a node.js application one node.js application
can call another node.js application just like one mobile app can call something on a backend server
how will we do it we created a client folder inside we're going to create an index.ts file so let
me do that would urge you to do the same create an index.ts file here maybe copy the whole thing and
then we'll try to understand what's happening here so at the top it says import create trpc proxy client
and http batch link from this library the at trpc slash client library this is the library that you
## [35:30]
will use in react in next es it will work everywhere we are using on a backend server it exposes two
variables what these do we will see very soon finally it says import type app router from dot
slash server so firstly make sure you change this to dot dot slash server because our client and
server folders are separate so from this index.ts if you want to reach this index.ts file you will have
to go one folder above and then go into server then you can also write server slash index or you can
simply write server both are the same thing where is this app router defined we just exported it from
## [36:00]
the index.ts file this export type app router is what we're trying to import and this has all the
structure of your procedures it is this variable that generates the client here automatically this
you can assume is similar to the open api file this has all the types for your router so it on the
client lets you sort of do things like this trpc dot it automatically gives you the create to do
procedure because it knows that trpc object has a create to do method on the server how does it
know through this app router variable because this is exported from where is exported from here export
## [36:30]
type app router equal to type of app router and this small a app router is which has one procedure
right now if i add another procedure here i will see that here so this is the high level pitch of
trpc it gives you automatic types on backend and frontend you just define your backend route like
this you export the app router variable you import it on the other side you pass it to the create
trpc proxy client method and then if you do a trpc dot something it will automatically give you
type completion in fact if i go create to do if i type title here maybe it's something else let's
## [37:00]
see oh dot mute correct if i do trpc dot create to do dot it gives me a mutate function if i do call
this it also tells me what is the input title string description string if i go here and if i change
this and add a done variable which is z dot boolean i just made this one change i have not compiled
anything i did nothing else i go back here i hover over it i see what i see title description i also see a
done variable if i make the done variable optional using zord dot optionally i make no compilation
## [37:30]
changes nothing i change i hover over it i see done becomes optional i see a question mark here so
this is the high level picture of trpc automatic types on frontend and backend so your application
never breaks because a lot of times what happens in the real world is you create a backend server
the shape of the backend server changes a bit your client never breaks and then you're sending the
wrong api calls let's say in express server you had a post call to slash to do which changed to whatever
slash to do slash create your client would never know this they need to make this change trpc will change the
types everywhere throughout your code base in your frontend in your various kinds that you've written
in your monorepo and your compilation will begin to fail unless you actually fix the thing which in
our case let's say is add title go to jim add a description hit the jim and then done was
## [38:00]
optional let me just remove it let me go back here and remove done let's just accept title and description
as an input and you can do a trpc dot create you dot mutate all right this is an asynchronous
function so i would urge you to put this inside an async function let's create an async function call it mean
and put this logic inside here then simply call await on this and call name you can also let response
equal to await of this thing and then if i have a response what do you think i should get id string
## [38:30]
trpc was able to figure this out as well what is this guy returning it is returning an id which is
the string if i add some new thing here let's say description something random if i go here and
hover over response i see description as well as id so that's how automatic type generation happens in
trpc both for the inputs these things and the outputs and i can just log this one here maybe
again right now this is a backend application or like an index.ts file you can put this in a react
application it will just work all right now lastly you need to run this so let's see how you can
start your backend and start this client that can interact with the backend firstly tsc-b which is
## [39:00]
compile the code and you have a dist field folder which has a client and a server folder node
dist slash server slash index.js to start the backend or start your rpc server and then in another terminal
node dist slash client slash index.js which ignore these warnings sends the rpc call which under the
hood as you can see from the warning does send a fetch colony and then returns you id one from the
server i go back to the server if i add some logs here let's say console.log hi there you will see
## [39:30]
that thing logged here if i recompile the code on the client again and i see hi there every time the
client does a call i see hi there logged which means control is indeed reaching here and all you had to
do was this rather than doing okay let response equal to fetch localhost:3000 or what was the method
the method was post what does the body look like uh oh let me go here and figure out the body here you
could get automatic types here you would have to go there and the response you would get would have
and any type so you don't really know the types of the response if you're sending a fetch request
## [40:00]
versus if you're using trpc there are types everywhere this guy has a type this mutate
function has a type everything is the auto completion that's the high level pitch of my trpc is good
all right let's do a poll and understand where we are before we proceed further
eighty percent is great not bad uh we still take a pause here so break for
eighty percent people twenty percent people create no break uh we'll be back in
ten minutes so i'll see you guys at eight fifteen the ten percent folks people still facing down
## [40:30]
so 20 percent what's up okay let's do a pause what if a client is about not in a monorepo uh if your
clients are not in a monorepo they will need to be the monorepo uh because this router type needs to
be pulled from somewhere if they're not in a monorepo you could still have the backend publish this app
router type on like an npm registry and you can get it from there usually front ends and backends are uh
if you're using trp frontend backends they will reside in the same repo uh and you won't really have the
backend in a separate repo frontend in separate repo it can work there as well but probably a lot of
benefits go away because the biggest benefit of this is i made a change in the server i immediately
## [41:00]
see an error in the front end that is the benefit and this time only comes if they reside right next
to each other so usually you'll see trpc being used in monorepo i don't think there's any use
what trpc being used in like a non-monorepo environment what does that answer does all the
functions will be defined in a single page no you can i'm assuming you mean uh do i have to
define all the functions here no you can actually like create different routers you can finally merge the
routers you can do very nice uh project file structure uh we're not doing that right now but yes you can create one router
another router and then you can finally merge routers and then most things from two different files so
on and so forth so how to write endpoint like get to do update so get to do will simply be we'll get
## [41:30]
to this very soon but something like this get to do does the get to end point need to have any
arguments no it doesn't need to have any input is it a mutation or query it is a query we're trying to
get data and here you will just you know send your database call and then return an area of whatever id
description title so on and so forth so that's how you do a get to do although we will discuss this very soon
as we proceed um erpc nested routes uh i will have to check what that is i'm assuming that is
something that lets you uh merge routes together i could be wrong probably something else google this
really quickly that's not something we wanted to cover today do you mean merging routers only or do
## [42:00]
you mean something else um is notion labyrinth python which basically sends calls to notion http
api so this example of our pc call no so that is a http call and there is as you said a python
library which is also called a client that gives you functions that's not technically an rpc call
that's what's called a client a python client that has been created under the hood also sends an http
call but rpc is a protocol itself and not exactly what it is using http but the thing that you're
mentioning is the thing that we have done in the past when we discussed open api which is you are
## [42:30]
back in as an http server you create an open api you generate clients for it which in your case is a
python client in our case we generate a node just kind and you're still under the hood doing an http
call you can still call it a remote procedure call but technically the the function isn't
defined as such on the python server so you may or may not call it an rpc call most probably
not call it an rpc call it it was an interview question where is the adapter which is converting
it this thing right here sir the create http server comes from at dlp server adapter standalone similarly
there's a next adapter there is an express adapter each have their own sort of syntax this is the one
that we use which is their standalone uh adapter which i think is the native adapter they've written
## [43:00]
themselves could be wrong maybe it uses some other http server how is authentication on a
trpc header information good question uh something we'll discuss very soon uh so back in this
vanilla node uh yeah it is not just in type script main idea okay i think i answered that any more questions
what is codium ai in your listing so it is an alternate to uh this thing i haven't yet started
it uh i installed it and it broke my vs code for some reason but yeah i saw it somewhere it's
pretty good i installed it haven't you to get what is the difference between graphql and trpc like can
we get specific data in trpc like graphql uh so you cannot get specific data in trpc like you can
## [43:30]
graphql even though the terms seem very similar and trpc is sort of defined uh not defined uh inspired
from graphql when it comes to these terms query and mutation but i don't think i'm pretty sure you
cannot do selective uh it is an rpc which is different from the graphql protocol what is an
rpc there is a function you call it and you get back data and you get back all the data you send
all the arguments but it's in graphql you can selectively select data uh graphql is better than
trpc except for the code gen can be specific information is graphql better better of trpc except
of the code gen uh i don't know which one's better both do almost a similar thing graphql is slightly
## [44:00]
better can let you selectively get data from the backing um but again it depends on the project
right whatever the maintenance of the project use you use um if i were to do a project today i am pretty
fascinated by trpc i would probably use it um but yeah which it really depends on the maintainer
please show how to run run the client in the server again sure so first thing you have to do is compile
your types of code into javascript code so you might not be seeing this dist folder locally if you run
tsc space dash b assuming you have the we have done npm i dash e tsc in the past which means you have
tsc as a global variable the typescript compiler then if you run tsc dash b a dist folder is created
## [44:30]
which has your typescript files converted to javascript then the way to start the server is node
dist server index.js this will start your rpc server and then in another terminal you can
send node dist uh client slash index.js which will send your rpc call so basically to run
the back end on our front end we just need a router type so basically okay okay we're not running the
back end on our front end the back end is still running somewhere else this is the back end it is
still running on some aws server somewhere this is the if this is the front end it is running here it
## [45:00]
feels like you're doing a procedure call here and the back end is sort of being called on the front end but that
is not happening it is still sending request a network request there is some competition that's
happening here you're getting back a response it's very well abstracted from you so it feels like
you are doing where is it it feels like you are doing uh it feels like you're doing a
it feels like you're doing a simple function calling or a procedure call but as the name suggests it
is a remote procedure call which means there is a request going somewhere and that backer is
coming back dot dot server is the same address of index.js is this behavior of javascript yeah you can
## [45:30]
dot or slash server if there is no server.js file here then it'll just look at the server folder and try to find the
index file there um only there's an index file here that they work if it has an app file here it won't
work but if server.js does not exist then it will look for the server folder and find index.js file here
uh does it handle course that is a good question i don't know that's a good question probably you'll
need some sort of adapter here to handle course that's a good question um the good thing is we'll be
learning this in next and uh calico runs in next in which case the front end and back end are on the same
port and the same URLs you don't have to worry about course okay i think i showed this
## [46:00]
i was talking about margin routes right yeah yeah exactly how do we do dynamic routing in prpc uh
so why do you need a dynamic route it is when you expect that you have to give some arguments app.get
in express we used to do app.get slash users slash i don't know colon id and this was the
dynamic argument in prpc you would create a query
which or like the input would be a z dot string which is this id right here so you don't need to
do dynamic routes uh you can the dynamic route in express can simply be an argument here basically
## [46:30]
and the you create a user's procedure and then the input is the dynamic that you were talking about
uh so basically you can do dynamic boxing uh this thing only it's like a static route which has one
more argument which is the dynamic route that you were sending express can we add client code in react
code or is it page specific or do we have to create another folder for this in the react directory
in your react code in any file you can at the top import basically write function like this ideally you
would create this in your react application create a new file called whatever client.ts and from there
just export this trpc variable and then use this all across in whatever um what you call it component
## [47:00]
of yours so if you're using this in react just use this much code export this trpc variable and then
use this trpc variable wherever you want all right uh 815 let me do a quick poll here
right dot 85 um which is date um so another thing don't as i said this is advanced uh sort of uh class
you need to know this especially if you want to go to the cal.com code base even if you don't know
this your mongex monstack journey still like technically fine you still know the monster whatever
## [47:30]
but i would urge you to come back to this video after the class and you know choose from us but
85 is great so let's proceed now we have we understood how to write one endpoint let's quickly cover
how can you do authentication basically how can you send headers things like these are going to be a little
different in next chess when we'll be using next author so on and so forth today we'll be doing
the standard authentication using headers like we've done in the past let's see how you can do that
and then we will move on to some advanced concepts like so this is a big checkpoint you can create
your own trpc server you understand the server you understand the client 85 is great um from now
there are some things uh these are like very small things you can do on your own but let's maybe cover
## [48:00]
them this this and then context which is the advanced thing i want to cover
there's a good chance this probably will happen tomorrow uh today at least we will cover how can you do
authentication and what are these output validators and this is something simple all right let's begin
with how can you do authentication in your to-do application so firstly for that you will need to
create a user stable let's do that let's create a user's procedure here there's a create to-do procedure
what should a user's procedure look like let's create a signup procedure let's say you sign up
## [48:30]
public procedure dot input what should input be for a sign up endpoint or sign up this thing it should be
an object which has two keys a username or whatever an email which is a z dot string and a password
which is a z dot string will this be a query or a mutation it will be a mutation
ops which stands for options let email equal to ops dot input dot email password equal to ops dot input dot
## [49:00]
password two database stuff here what will you do next you will create the token for the end user so
gwt dot sign let's see first you have to install the gwt library uh let's say you already have that
defined somewhere let's also take that as a black box let token equal to let's create a random token one
two three one two three and then return token all right again actually you have to sign using jwt signs
on and so forth and then return the right thing i'm just going to return a random token here for now
so we have created a signup endpoint where the user will send an email and a password you will do
validations here okay this user already exists or not maybe this email is already taken so on and so
## [49:30]
forth after you do the validations you will put their entry in the database after you've done that
you create a token using jwd that library and then finally return the token the user gets that token
let's try to quickly say this signup endpoint works or not go back to client slash index.ts
trpc.signup.mutate email
and then password as you can see very nice red squiggies it gives me if i'm sending the wrong
inputs i get the response let's log the response let's rebuild the application let's restart the
backend server let's restart the let's send the client request again and i get back to token one
## [50:00]
two three one two three what are the changes that i made i created a new procedure called signup
public procedure dot what is the input expects an email and a password it is a mutation gets the email
and the password you do whatever you want with it your database manipulations you get the token and then you
finally return the token to the end user how do you get this using jwd library that we've used in the past
now that you have the token here how can you send it in every request that you're sending out that is
the question and how do you do validation here the user has sent a header how do you validate whether
or not they've uh sent the right header this is where two things come into the picture
## [50:30]
contexts and middleware yeah simple i will cover this nothing too difficult here context and middleware
is very important very important for many languages middleware we've done many times
yeah context is also very popular very important thing to know use across languages
and will overwhelm you okay how did this happen where did this come from there's something you need to
do let's spend some time on context today we can do middleware if we get to them today great all right
what have we done until now ignore the to do point endpoint completely i'm going to remove it i have
a signup endpoint that returns a token to the end user now that the user has a token in this response dot
## [51:00]
token variable one how can they send it in the header two how do you do authentication here so that if
i have another endpoint here which is let's say i don't know create to do only how can i make sure
create to do only runs for people who uh have signed up or who are sending the right header in every rpc
code that they're making all right for this you need two things middleware and uh context for
specifically this you just need context and you'll be good to go let's understand what that is
what the fuck is context very important very popular using months of languages advanced usage when
you initialize your router trpc allows you to set up request context what is that assign metadata
to procedures format and handle errors transform data is needed customize your runtime confirmation too many
## [51:30]
things the one thing that we need to focus on is you can use method this slide doesn't look very nice
two procedures setup request contexts okay yeah the first one setup request context so this is some
advanced user of trpc a bunch of things you can do the one that we're focusing on is this setup request
context what does request context even mean whenever the user sends you a backend request you will see
this across languages in golang rust okay whenever your control reaches here your final handler you get
access to a context variable it's called context because it is context for that specific request
## [52:00]
what is context it is usually the id of the user or the session of the user who's calling this
in express the way we used to do it is we had app dot get in express the way we used to do it is app dot
get whatever slash to do comma auth middleware and then rec comma s and here i was able to access
rec dot user id because the auth middleware would get the user's token and then put them in the request
object and then you had access to record user id this was slightly ugly because the type of rec is the
request object and we're putting some random key there called user id this is why contexts are very
## [52:30]
important context means any time a request comes it has some extra context along with the standard
request parameters it has a standard request parameters but it also has something called the
context usually this context is what is the specific user what is the user's id email if you want to
know all of that just basically whatever happened here in the auth middleware is usually put in the
context on the request another very important thing that usually put in the context of the request
is like the global mongoose variable or the db variable or the prisma variable
if you actually have to do database calls here you can have const whatever import mongoose from mongoose
## [53:00]
do a mongoose dot connect whatever and then finally use this global variable here insert or whatever
or a lot of time it is standard procedure to send this mongoose variable also in the context of this
request this is you the biggest use case of this is you can even you're writing tests you can mock
the mongoose variable because when you're writing tests you don't have to actually create the database
and you want to mock the database call for that reason it's good it's a good idea to always not have
mongoose or your database variable as a global variable rather have it in what's called the
context of the request full so that's a high level of what context is let's see how you can create
## [53:30]
context in uh this specific thing which is erpc and then how we get the user's information here and
provide it to this function handler in ops.ctx this variable where ctx stands for context all right so
whenever the request comes here just how just like in uh express you would get access to two things the
rec and the rest and then using these two things you have to pull out all the things from it you
wanted to in trpc and generally in other http servers even express it has a way to do it you
get access to this context label which holds your user's information maybe let's just focus on that
## [54:00]
for now how can you put users information here in case the user is logged in then we'll see how can
you also like make sure this function only gets called if the user is logged in else it does not
get called all right so the question to answer is how do you create a context in a trpc server what is
the context it is basically request specific information things like whether the user is logged in or not
and a bunch of other things the important thing is what is the idea of this user who's calling this
somewhere else this should be handled and should be put in the context variable let's see how you do
that so let's let's read through this what does it say your context holds the data of your trpc
## [54:30]
procedure will have access to and it's a great place to put things like the database connections
or authentication information so the two things that they also said that you put there one database
connection which is like the mongoose variable the prisma variable and authentication information
which means the id of the specific user setting up the context is done in two steps defining the
type during initialization and then creating the runtime context for each request
it is a two-step process to create a context sorry it is a two-step process to create a context step one
is during initialization define the type of the context step two during the runtime create like
the runtime context so let's focus on step one here what should our context be our context if i have a
## [55:00]
ops dot ctx label here what access do i need here i need access to the user id or the username one of
these two things let's say i need access to the username so my context type should look like what it should
have a username key which is a spring what does it say in the slides it says defining the type during
initialization so what where does initialization happen in server slash trpc.ts during initialization
whenever you're doing unit trpc.k it is where you have to define just the type this is what my context
will look like you don't have to actually write the logic to extract the context you just have to
define the type which is what my context will look like which in our case is
## [55:30]
something like this username string now i wrote too many things too many very quickly so let's make this
down and maybe make this slightly simpler const t equal to init trpc dot create this was the
original thing that was written i said it should also have a context so it's called dot context
here it will have a context as well what is the shape of the context go back to our class from
generics where you can define a generic on this which will contain the type of your context which
in our case is a username which is a string ideally it will be something like a username which is a
## [56:00]
string and then mongoose which is like a mongodb or like prisma which is
a global prisma for now just username is all we need okay whenever a request comes
expect whether or not this user has a username or not which means the user is logged in or not
and maybe let's make it optional because let's say we want the context to have the username if the
user is logged in which means they've sent the right header if they've not sent the right header
if they've not sent any header at all then username will be empty that's what we're going to uh
that's why we're going to make this optional and this much is the syntax for step one that it told
you what was the step one it said during initialization define the type of uh your context which in our case
## [56:30]
is the context has the username information question is how do you actually extract it and this is
different for every adapter it is different for the next.js adapter different for the express adapter
in our case we're using their standalone adapter and the answer here is i think something like
write a create context function here which will sort of have access to now here's where i will take
help of uh the code that i wrote before the class let's see server index.ts there you go ah this is what
## [57:00]
i was looking for yep so as you can see i whatever i done i had the create http server this was how we
were doing things until now now we want what was the step two in the slides there were two things that were
written define the type of initialization we have done that creating the runtime context for each request so
any time a request comes the controls should first reach here that's what create context does for the
create http server which comes from the standard library if you use next there will be a different
## [57:30]
way to create context if you use express there will be a different way to create context the way to
create context in the standalone adapter is a create context function as you can see if i have over
it it is already giving me errors okay bye you're not returning anything you should return a username
spring but you're returning a void so that is why it is giving me an error if i return a username
something here that will go away but of course we don't want this we actually want to
do a jwt.verify here make sure that this auth header is correct and then only if the auth header is correct
should we return username one two three else you should return username undefined because the user
does not exist all right let's do two things let's one log the header here just so that we know that
## [58:00]
the header is reaching here and let's return a dummy username here one two three ideally what you
should do is you should do a jwt.verify here on the auth header to make sure that the auth header is
correct only if the auth header is correct you should return the right username else you should return
undefined and what we'll see next is how the control first reaches here how the context of the request is
created once it is created we have access to the same thing here so now if i do const username equal
to ops dot ctx if i press dot as you can see it has access to this key right here it knows a public
procedure comes from this router and what does this router have as the context this that is why it
## [58:30]
simply be like ops dot ctx dot username and let's log username here ideally in the real world what would
you do you would check if username exists only if the username exists would you uh create the to do if
let's say this is a to do endpoint this is probably the wrong endpoint to do it let's create a new endpoint
a to do or create to do endpoint which is public procedure dot what should the input look like
title
maybe just the string mutation
## [59:00]
and here let's try to log ops dot context dot username so i wrote too many things together let
me take a pause here we had the sign up out i have not touched this this is as it used to be let me
remove this logic here i have created a new create to do route or procedure and here i said it is a
mutation it returns something random let's say id1
and here i log the ops dot context dot username i don't log the header i don't have access to the
header here i have access to the context variable where was the context created it was created here
## [59:30]
in the create http server i said any incoming request should first go here this might sound like a
middleware even though it's not it's what's called the context middleware is something else we'll get
there as well this is something that runs before any request actually reaches uh the handler for it
and here is where we create the context for it usually the thing that you put in the context variable is
one the authentication information two things like the prisma variable which even if you don't for
now it's fine you can use them as global variables defined at the top but the authentication information
is usually extracted here you have access to the author you can do your gw.verify you can if the
verification succeeds return the right user name else uh complete uh or like return undefined here and
## [60:00]
if undefined is returned here you can do your if else x here if the user does exist then create a
tool for them else throw an error all right hopefully this part is clear let's quickly see how you
connect it to the front end how you can actually send a header from the front end and then happy to do a
poll and take questions this would complete at least context and the middleware we can do tomorrow
uh let's go to the front end code now client index.ts question is how do you send a header the answer is
there is a headers variable here i will also again cheat here and look at the syntax from
the thing that i wrote before the class
there you go we have to define a function called headers
## [60:30]
right in the wrong place here right next to the url key in this http batch link you can define a
function called headers which returns whatever headers you want to send to the backend ideally this
would be whatever jwd that you have i'm sending a random one two three variable for now uh ideally in
the real world you would store your token in the local storage and then you would get this thing
from local storage dot get item token and send that to the backend for now i just hard coded to bearer
## [61:00]
space one two three and this is good enough for you to start sending headers to the backend how are you
extracting back in headers in the backend let me quickly repeat subsequently the control reaches where it
reaches this create context function it gets the auth header it does the verifications whatever
it needs to do if it does succeed returns right username else returns username undefined then the control
reaches your specific procedure which in our case is let's say the creative procedure and here i'm just
logging ops dot content for username you might ask why not do this here just practice okay context holds
your user information and your database information bunch of other things you may also not have access
## [61:30]
to headers here i could be wrong but most probably you will not have access to maybe there's a way to do it
i don't know but even if there's a way to get headers here it's a good idea to extract that out into
usually middleware the thing that we've done until now was yeah we had an auth middleware
that would extract this information the way to do this in trpc and generally also even express in
the future like the way to do it is actually put it in a context variable rather than the way we
used to do it in express was we would override the rect variable which is not great it parts of the
types it makes typing very hard and you have to use a bunch of psm notes to get around it if you
did not understand this last time don't worry about it but this is the right way to get the
## [62:00]
authentication information and have the handlers have access to it which in this case is this
create to do handler now let's try to quickly build the code one thing you will notice is this is
extremely type safe which means every time i'm compiling literally there are no errors because if there was an error
somewhere it just complains very bad and you just fix it so this is the benefit of trpck
as the application developer there's very little room for you to leave mistakes like these because
it will throw it all the types are propagated everywhere the context type that i defined here
is propagated there here in ops.ctx.user.me if i access whatever email here by mistake if i'm a
## [62:30]
lousy developer it will start to throw us at me and we will fix you can fix them you get very nice
auto competition every time when i'm using trpc which i very tried to do it very recently every time i compile
it just complies because it leaves no room for error which is usually something that happens when you're writing
mbc express backend and so on and so forth all right compiled let's start the backend and send the
frontend request oh let's update the frontend request sorry rather than sending a sign up let's
send a create to do and rather than using email a title and a description maybe just the title sorry
the schema right now is just the title and then let's just log the response and then recompile
## [63:00]
restart the server and send the request from the client
oh sorry client you did get back a response this does log the important thing to know is did the
control ever reach this guy right here and did the control ever reach here and did it log the username
let's go back here i see bearer one two three which means the control did indeed reach here that's how
the author got logged and then i also see one two three which means whatever username the context
the context created i had access to that where here in the ops.ctx.username variable all right this is a high
## [63:30]
level of context in trpc let's do a quick poll and see how we're doing happy to repeat and maybe this is
all we'll do today we'll do middleware tomorrow oh not bad not create either 68 percent though
question time uh going to open chat should i just push the code repeat repeat recap recap let me first
just push this code up so you can just look at it locally in case you haven't already uh and then we can
do a quickly recap okay the code has been pushed to
## [64:00]
this repo right here uh you can go to 100x-harkirath and just go to week 14 checkpoint and you can
## [64:30]
clone this code locally uh let's repeat the context part from a high level let's start with how we
used to do authentication in the express world in the express world the way to do authentication was
let's look at week 8 repo let's go to the server there was a middleware here what would this middleware
do it would get the auth headers if the auth existed get the token do a jw.verify if everything was
correct it would modify the request object and do a record headers of user id equal to whatever
in this this was just to keep the types happy before this when we did this in week three or four
## [65:00]
we would simply do rec dot user id equal to payload dot id and we would modify this request object this
was a very big problem if you see all of these if checks that i have here the reason i had them
was because the rec object does not have a user id key so typescript would complain why are you doing
rec dot user id and so as a hack i put it in the headers my record user id headers of user id equal to this
because a request object does have headers now user id is no header that the end user sent you we
explicitly put it here in the back end in the middleware so this was the reason you need a context
where you need another third thing along with the request and response a third thing you need
where you can put all of this data in our case the thing that we need is the user id so this is how
## [65:30]
we did authentication before trpc if i go to server routes to do.ts if i look at the period to do how
we first call this authenticate gwt middleware only does if it succeeds does it call the next function
and the control reaches here and this is how i would extract the user id rec dot headers dot user id and
where had we put this in the headers we put it here in authenticate gwt middleware a similar stance here
in trpcs you need to extract this from the header the way to do it is add create a context now how
do you create context and what is context just adding any third set of keys along with the request
## [66:00]
and response any extra thing that you need for a request you put in the context how do you do it step
one is you define the type of your context the shape of it what does it look like in our case it
looks something else it needs to have a username which is a string which is optional which means it may
exist it may not exist if it doesn't exist means the user isn't logged in if it does exist that means
the user is locked in a similar equivalent here in express was if it did not exist our middleware
would basically return if it does exist it would call the next function the control would reach next
in our case control will always reach the procedure but the username key will be either null or defined
## [66:30]
or some string based on whether or not the user is logged in you might ask why because this is what
context does the this is a middleware we will get to that tomorrow how you can block the request up front
and how can request never reach here only that will be done using middleware what we have done we are
doing today is uh this logic of extracting the user id which is done in this global context variable how
do you create context context is just a placeholder you call it context it's a standard practice
for content you can call it whatever state information you could call it uh user information
whatever you want context is a standard what you usually use and any if you write a golang server right
you will see along with the request and response object similar to here when you go to write an express
## [67:00]
backend you get a request and response object here you get a third object called context it's very
common practice to have like a context variable which contains the context of this request how do
you build this specific object in our case if you're using this stand alone adapter this is how you
would do it if you're using the next adapter there's different way to do it if you're using the next
adapter you will most all using next auth for authentication so you have to get the authentication
information from there for us since we're doing it uh using the stand alone adapter not the express
adapter or the next adapter this is how you create context then you add a create context function
## [67:30]
you have the ops here this ops has a request variable which has access to the headers you
get the header you do all this logic that we were doing in this middleware uh the jwt.verify logic
so ideally you should do all of this logic here check whether or not the jwt succeeds if the jwt
verification does succeed you should return username with the username that it succeeded with if it does
not succeed you can just do undefined you cannot block the request right here similar to middleware
that is done by middleware this guy's job is just to extract information get the user id or undefined
whatever you got it it returns it and then you have access to that in all procedures of this public
## [68:00]
procedure which means if you have this mutation you have access to ops dot ctx dot username and where
did this come from it got extracted from the headers verified and then returned here and that's how
it reached here that was a quick recap of how you create context on the backend how do you what
does the frontend need to do it needs to send the header how do you do it in our um existing web2
world or like on web2 world our express days we used to send the fetch request the url
and here we had like somewhere we had the headers key where we would do uh authorization bearer space
## [68:30]
local storage dot get item so this is how we did authorization using fetch in when you do not have
trpc only external function is how do you send the header and the answer is in trpc the way to do it
is in trpc frontend the way to do it is when you're creating this trpc proxy client you have to define an
async headers function here which returns your set of headers or like could also be just headers
function what does it return in our case it just returns authorization bearer space one two three
## [69:00]
you could also when you have this in your frontend application your next test application on your
react application you can do something like this all right authorization bearer space local storage
right this is how you do authentication and grabbing the context in trpc is this part clear
okay sometimes the recap is all you need 88 that is great lastly let me discuss some auxiliary
things and i would urge you to consider maybe look at middle-rise and try to implement them yourself
basically try to create an endpoint which the control only doesn't reach here if the user is not
## [69:30]
locked in all right right now the control doesn't reach here you can do checks like if not
ops dot ctx dot username return something uh but this is not great this is like in middle-rise
but do where you do all the authentication logic and the user does not exist you sort of
stop them right there we'll discuss this number how you do it let's look at a few small things before
we call it today um one thing is you don't have to use zod zod is an input validation library there
are a bunch of others and these guys support many of these so you can use send a different object here
and you can create a validation library of your own you can write validation functions yourself as well
## [70:00]
zod is the popular one that's being used in cal.com and other open source code bases output validators
just like you have like input validators you also have like output validators which basically
give you the benefit of if i have dot output whatever uh z dot object id z dot string
something like this here as you can see they start to complain okay by id string is what i expect
so it gives you even like nicer types if you can upfront define this is what your output looks like
so there's no room for uh error as an application developer you send the wrong set of keys here
uh if you define your type of friend these two things i want to discuss it's coach okay there
## [70:30]
are a bunch of small things for example one thing we discussed was merging routers which means how
this looks very early how will you write will you have a global router and like sign up behind
to do is also here everything will be here and the answer is no you can create routers separately
and you can finally merge them so let's look at a quick example merging with t dot merge routers so
let's say you created a post router that has like a post create post is like facebook post twitter
post and a post list these two functions it has and you get a users router which has a user list you
can add like a signup signing all of these things here finally what you can do is const app router
equal to merge routers this and this and this you can define in a different file for example they
## [71:00]
have defined it in router slash post.ts this you can define it in router.users.ts so you can structure
a project well and then finally just merge all the routers rather than defining everything in a single
router all right someone also pointed this out so we have done this we have done this we have done this
we have done this context also we have done middleware is the last thing we need to do before we
can say yeah we know well we also done authorizations with a side of a sort of a step ahead
there are a bunch of other things data transformer is something you should probably do as well
because cal.com uses like a data transformer and the other big thing we need to do so the big thing
we do tomorrow is one middleware so urge you to try this yourself to nextjs how does this happen next
yes because cal.com is next yes that's what they use um and lastly data transformers and what they
## [71:30]
do and so there are a bunch of other things you can if you want to look at it they're like a next
yes integration how do you integrate land with the next yes it might be a little different from
how we have done it here so i might have been uh said this before okay this might just work out of the
boxing react it may not uh you might have to follow this setup procedure for it to actually work and this
i saw in the morning cal.com code base as well then vanilla client is something we created um
which is simply like this http batch link and trpc client and then yeah bunch of other things they
also have a course and cookie section for whoever was asking i'm like if we're using nextjs we'll be
fine we don't have to worry about course cool that is today's class opening the chat for any questions
## [72:00]
later to the class or otherwise there we go pause seems like the create context looks similar to middleware
it looks very similar to middleware very thin line but there is a very big difference which is okay
its job is to fill the context of the application which is username database prisma mongoose things
like these its job is not to stop the request at some point middleware's job is to stop the request
in case it does not follow certain uh criterias but this guy's job is to fill everything rather than
stopping the request at all so there's a very subtle difference but there's a big difference right
this is not supposed to and cannot prevent requests from going further middleware's can and you
## [72:30]
could argue how i will do all of this in the middleware and i would say yes but like usually context
is sort of created in a single place and and social and cal.com as well so we need to
really follow that so that our journey is even starting to contribute different grpc and trpc very
big difference the in grpc there's like a very long file that you define very similar to the open api
spike where you write all of your types and what your inputs and outputs look like grpc is very
opinionated in how you send data to the server using something called protobufs here in if you're
using trpc you can actually use these transformers uh yeah data transformers to describe how you want
## [73:00]
your data to go from your client to the server be it json be it uh what do you call it um grpc or
or sorry not grpc uh protobufs or whatever your format you can define other uh it's highly uh
just excited to make it but grpc works with any language trpc types it isn't the name only works
with types it so that's why grpc is a little more favorable i'm able to understand every library
pretty well it's just that we are creating our code in a certain way which differs from how it's
structured in the real world code this is can you make class training best structure in libraries
yeah so that's the thing right uh we're doing because we tried this one skip and i was creating a big
project i already had to do application and then we started to integrate it there
becomes a little overwhelming so we are doing it slow slow and then when we open the open source
## [73:30]
project is when all this should hopefully come together and you should be able to understand
and i feel that's where a big goal will come to we went from such a small project to such a big project
but to answer your question that that is when we will cover this is how the same thing is done
in a bigger uh sort of code base all right how to send status codes so there is a way to send
status codes uh even though status codes sort of sounds weird for rpc call but you can actually send
a list of a few status codes if you go to the week 14 class where i had a bunch of extra things
other than what we discussed today which is like actually connected connected to a mongodb server
all that jazz um here you will see uh rpc error i think i created a middleware so we'll discuss
## [74:00]
this tomorrow basically when we create a middleware if the request sort of fails in the middleware
uh we return our trpc error but you can define like a status code uh trp.js middleware
there you go this is the way to um return like an unauthorized code base but if you go through
the types of this thing you will see there are only like six seven status codes that it
sort of supports but if you use this it'll get like a 403 on the client sign up api shouldn't be
authorized but created should be authorized can we create context for api yes you can uh you can
create separate routers and do what you're asking to do um and the same so if you go here in basically
## [74:30]
yes you can do this uh here in middleware you'll find a way to do this as well define procedures
separately extending middleware i'll cover this tomorrow like you're supposed to cover this
tomorrow anyways but yes you can specify this middleware should well you can specify that for
middleware actually i'm not sure if you can do that for context here is where a concept might
come of inner and outer contexts which maybe does what you're asking uh but that is a good point
## [75:00]
um okay you will never have the sign up uh sign up information will never have an author so why
you can do this and you're good that is a good point um and i don't know if that you can do that
separately for uh contexts but i feel okay you can if you use this inner and outer context but i could
be wrong we'll discuss this tomorrow good question give an overview of how trpc works when the backend
is in nextjs and the client is all in nextjs yeah so um the code looks exactly the same which means
this whole part you can just repeat but the adapter that you're using looks different also you have
## [75:30]
a full-blown nextjs application here on the left in the nextjs application you have pages slash api
slash trpc slash trpc dot ps basically you give erpc access to a certain backend route and that's
where all your trpc sort of uh calls happen you can actually go through uh which we'll go through
this tomorrow but if you can go to hosting trpc with adapters and go to nextjs here it'll basically
tell you the steps of how you can do the same thing next how to determine post or patch or delete
so that's the thing it's either get it or put or like modify it there's no post delete puts are
## [76:00]
all a mutation get is a get so you don't have to create a distinction between these three in this
or in graphql also so context seems comes with inside header or is it something completely different
so context doesn't come inside header exactly um the header only has a token you extract from the header
the user information basically do a database call here or do a jwd.verify here you get the user's id
and then you return it here and that's how the context is created you don't get the context in
the header you only get get the authorization token that the user got when they signed up or signed in
then using that you get the information of the user can you explain what information not what it is
## [76:30]
can you explain public procedure clear on implementation not clear what it is okay it is
just a variable p.procedure returns you a variable so what will happen in the future is you might have
as someone said okay some endpoints need to be let's say admin gated other endpoints need to be
gated just for uh users and maybe there's an endpoint that's completely open you don't need to be
logged in so what you can do is create different procedures uh public procedure and then admin
procedures that's why you can define them separately and you can be like how like this one uh has a
specific middleware whatever the same takes to do it can admin procedures have a specific middleware
## [77:00]
public procedure have a different middleware and then maybe maybe have no middleware and then there's
a user procedure which has a separate us which has its own uh middleware and this is all the routes
that you define here all the procedures that you define here go through the middlewares for the user
which basically means extracts the token information and make sure that this is an actual user on the website
similarly for admins you extract the information and make sure they're an admin and this is a public
procedure so that's the high level use case of this procedure where you can create different ones
and provide different middlewares to each one of these and whenever you're creating your functions
## [77:30]
this guy runs no middleware this guy runs the user authentication middleware this guy runs the
admin authentication middleware this is something you can read about here only somewhere
somewhere here i can read this in the morning but yeah that's a high level difference of why you need
t dot procedure for today's class you just need to understand and this is what lets you
define and create procedures of your own ah it was used the syntax i'm going to remember so it can be
like t dot procedure dot use middleware admin or whatever middleware user and then middleware admin
## [78:00]
so on and so forth and then this whatever calls you create for the user procedure whatever uh
functions you get for user procedure go through the user middleware and then public procedure go to
normal where that's why you have like separate procedure handlers for space specific functions
that's the high level need for this t dot procedure variable can you do five minutes through cal.com's
that's a good point so this is i went to this this morning only so cal.cal.com/cal.com if you
go to packages slash trpc you will see a few things here the important thing the first thing is the
index.ts file and not this server index.ts trpc.ts so this file as you can see has merge routers
## [78:30]
nothing that we discussed middleware stick forget t dot procedures trpc context is in it trpc.context
what is the context that these guys use so let's look at their context type create context inner
so this is one very nice thing they do how did we do this thing the username string many handle
i put in the type should be username string i could have simply written type of whatever this function
returns right which is my create context function if i'm able to put this in a separate function and i can
## [79:00]
simply write type of whatever this thing returns it's much cleaner than me writing this because then i have to
this object here if in the future this thing changes to whatever uh age 12 then i have to make that
change here as well that's what they do they say type of create context inner is the context that
they've created dot create and they also have a transformer basically transformer when you're sending
data from the client to the backend lets you transform data in this case they're using this thing called
super json the idea is that there are like very complex objects in javascript for example there's
this date object and it looks it's an object itself right it has functions associated with
## [79:30]
get get date or whatever so you can't really send a javascript object over the network right um you can
send um numbers you can send strings you can send simple objects as well you can't really send an
object which has methods inside that sphere you can't really send that over how would you serialize
it how do you deserialize it super json basically lets you send things like these and like the way
they do it is you can read through that we'll discuss this tomorrow you need to get documentation but
let's say there's a date complex date object this is what they send json date looks something like
this and meta this is a global date variable in javascript so rather than you can basically uh whenever you're calling on the client
## [80:00]
whatever title you can also send like the date as a native date object versus if you were doing this
in the express world you would actually convert this into like a unix timestamp which is like a number
and send the number to the backend but if you use super json which is a transformer then you can
send like these native javascript objects over the wire effectively what's going over the wire is a
string like this but it gets deserialized on the other side as a date object so that's what this
transformer is what you want to cover about like basically what you want to cover this is how they've created
their trpc context this is how they've created their router they do one very weird thing here which is
this unstable handler cache i don't know why they do it but if you look at it
## [80:30]
uh what's the bigger file that has it basically import handle let's see this function is like
they don't import all the routes immediately they sort of load them okay they've probably written
why they do it this function will import the module defined in the border just once and then cache it
for default exposure like some sort of caching they do here and i think they do do it for like
routes or do something else i don't know okay but anyways what did we important to know here
create a router have the merge router function export that with this will be discussed over
export the middlewares this is what's present in trpc.ts similar to how rtrpc.ts exports
## [81:00]
the router and the procedure their trpc.ts exports const procedure and the router is this part
clear hopefully it is there let's look at how they create a context and then there's a create context
method here that they use to create context and as you can see in the create context they do return
prisma thing that i was talking about okay usually whenever you're creating your context go to
here you return db or mongoose or your prisma variable here so that you can mock them in tests
that's what they're doing here as well okay they return prisma along with a bunch of other options
now here is where they use sort of inner and outer context which is something we haven't
## [81:30]
discussed right now and we can discuss tomorrow um and yeah it's also useful for testing inner
context will always be available in your procedures in contrast to outer uh context and then what is
outer context so whoever asked the question of how you can have different data for uh context or
like for route different context per route this might be your answer yeah that's what outer con
x might be for i don't know for sure but reading at this line i feel like what it might be all right
so this context create context variable what does it do gets the locale from request what is locale
whether this user is using english hindi all that jazz this is also something it is good to have access to
here in your handler because let's say the user has a to do if you have access to
## [82:00]
ops.ctx.locale and you know it is whatever hindi then you can convert whatever strings you are
returning to hindi before sending that's another very common thing for you to put in the context of
the application finally there is session which is the user information session get the function
that somehow using request and response gets the uh information of the user and finally what does it
return the con it returns everything from the context inner function which is prisma and what are
the other things we're sending here locale and session which are the two things we find here that's the
context here it also returns rec and rest also so it basically returns the whole objects in the
in the context has access to request response and the complete context here which is prisma as well
## [82:30]
as localization how they are creating context and how they have prisma also there and then locales
also there and then the user information and how their trpc initialization is happening
cool it will be good to do this in a more structured fashion i'm like looking at the code very
ad hoc here but let's quickly let me show you how they use it in next chess so this is how
where they've defined demo and they've also defined a bunch of routers here uh procedures
authed procedure uses probably some is admin middleware so there is authed procedure which is
again just a t dot procedure but the thing that i was discussing here which was
## [83:00]
user procedure can be t dot procedure dot use the middleware for the user and then admin procedure can
be t dot procedure dot use the middleware for the admin and if you look at the authed procedure
here it has public procedure dot use ignore this dot use is admin middleware that's where they
define their two sets of procedures a user procedure and an admin procedure finally where do they have
their routers so here you'll see a bunch of routers basically a bunch of handlers public viewers let's
look at what a country code.handler.ps what does it look like get the request object from the context
as you might remember the context had the request the response the locale the session information get
the request the whole thing here and then from this request you can actually get the users whatever
## [83:30]
country code request.headers.xversal whenever you're sending you a request and they're hosted on
versal they must probably send you this sort of country in their header and you get access to it and
then you can just return it to the user so country code handler is something that user can call when they call it what do they get back
their country information similarly let's look at a better one uh routes logged in viewer let's look
at what things logged in user can do they probably want their avatar information want to update their
avatar so this just returns the user's avatar so one thing you can do uh the avatar handle so again
they're just defining the functions here which is like this thing on the right uh maybe not even that
## [84:00]
just the handler they're defining and then all of this dot input dot mutation is probably
none where actually i have no idea i'll just have to google it anyways good question and uh this is
something we will cover eventually let me just quickly show you one thing here which is how trpc is
used this is the final web application if you go here pages api trpc ah here is where all the router
certifying there you go so let's look at bookings trpc.ts create next handler booking router
so this is how you use uh do trpc like basically this thing create http server similarly how you do
## [84:30]
this next year is create next api handler and for this specific slash bookings endpoint the router
where the control will go to is this bookings router let's look at the booking router it looks
something like this bookings router is router which has a get function which is the auth procedure dot
input the input schema dot query then does a bunch of logic to get the bookings for this user so this
probably is a very important um uh what do you call it procedure for cal.com get and this may or may not
## [85:00]
be that from what i can get right now this is that get all the bookings for a user how do you get it
there is a booking router which has a get function which checks whether or not the user is logged in
that's why the auth procedure which has a middleware associated with it dot input makes sure that the
user is sending the right input to you which is let's look at what is the schema that they expect
get.schema.ts filters yeah what all the things that you need for what team ids do you need the
most of all this is the admin that's sending the request to get all the uh bookings for a bunch of
users with the user ideas of this limit and cursor like pagination inputs if you understand that a
little bit so i'm going a little ad hoc here um and finally look at the handler um sorry the router
## [85:30]
you will see it what does it do unstable handler cache dot get so here here like i've seen i see
this a few times in the code base i'm not exactly sure what it does but from what i can get it sort
of caches a bunch of for example the get.handler it caches yeah so this is the thing that actually
handles most probably getting it from prisma so if you look at the get handler take skip if you might
remember these from the the class of prisma and prisma dot okay yeah i mean somewhere here maybe
## [86:00]
it has the not maybe like most probably it has the filter where do you do the call there you go
prisma dot bookings dot find many again it's a very complex object that they're searching and complex
select that they're doing the things that they're trying to set from the database but this is where
they're finally sending the prisma dot bookings dot find the many query yeah find all the queries for this
user so they've like broken down the thing into three parts the handler the schema and the router
but whoever asked this question good question but like we will get to it when i'm a little more
prepared and we don't go this ad hoc but yeah this is how this is these are the two folders you're
## [86:30]
going to look at if you want to look at um how cal.com uses trpc which is the
slash packages slash trpc folder and then if you go to their web folder here
apps slash web is where you will see how they're exposed uh via next year which is something we'll
cover tomorrow yeah pages api trpc so these are the two folders i would look at if you want to
understand a little bit of what you've learned and can i understand that in a big code base
one is this folder other is the packages slash uh trpc folder cool all right what resources you used to
learn golang uh i just wrote servers in this uh framework some gorilla framework in golang and then
## [87:00]
there's a very nice 30 day golang 30 days ago no it's not this but like one of these sort of things
that i used to learn from learn go go by doing i don't know um cool chat open again
first uh golang rushed mini series when yeah we'll watch youtube whenever we get the time can you use
axios react query with trpc you can use react query but again under the hood it is still sending
## [87:30]
doing rpc calls you can mostly not use axios react query also i'm saying you can use what i saw an
adapter here somewhere in the clients client usage react query integration so you can use react query
um you cannot use uh axios that's a for sure because like that's an http you can use axios in
the sense you want your end client to send requests using axios and not fetch maybe there's a way to
put it there but you're not really worried about that as the application but you're just doing rpc calls
post patch deed will be required for different mongos will command so in mutation function
## [88:00]
to me you need to know no right so it will be required in sql call but you as the application
developer know okay this is a create to do endpoint even though it is a mutation you know it is supposed
to create a to do a similarly defined delete to do endpoint even though it says mutation you know
it is supposed to delete from the database right so you send the delete request of database so even
though there are no high level uh like route types defined it is a get or post route um you know based
on the name what this thing is doing and then you can do the right mysql or whatever you call
context wasn't that much clear i can cover context again before we start middleware although i feel
like 85 percent clear toh i would urge you to go through the recording again before and then we can
access this tomorrow if need be okay there's a some uh this thing here about okay cool can we define
## [88:30]
the context inside the middleware rather than route and use for specific routes hmm i don't think so
might be possible but i don't think so i don't think you can change slash modify the context to it
because it has very heavy types right if you try to change the context like add context in a middleware i i
i don't i don't think you can do it or if you try to do a little campaign or if you are able to do it
somehow and it's not good practice for you to update the context variable in a middleware it is here
that you should create the context is what you feel um so trpc is types and everything compile time
## [89:00]
still there can be runtime errors if we send the data right yeah but the thing is your client won't
compile if you send the data if i try to send see if i try to send this here and if i if i try to
compile my code it'll just complete it it'll fail at compilation okay how my data doesn't exist
it will make me send data now you might be like i'll send and whatever very long string or something else
that comes the database or whatever i agree um but a lot of errors will catch at uh compile time
for you for example if i try to send an object here it'll be like no you're not even on the client
even though these types are defined on the server is calicom going to be one of the repos that we
## [89:30]
contribute to the code most probably no there are a few reasons for it uh but i'm covering everything
that's needed there uh we can also do a class or two but we want to go very deep in one repository or two
whatever and one catalog has a lot of people contributing already and two um it's very complex of a project
but i'm happy to i'm like for sure not people get over there versus if we pick a slightly smaller project
uh and break it down into various positions might be easy to understand so i'm it's up in the air
i'll leave it to you guys i'll put out like four or five objects whatever you want me to
uh we can go through it get over the last five minutes last five minutes is good enough
## [90:00]
i hope that either means um so if you got all over under the cal.com code base don't worry
about it that was just an exercise we did you don't have to know understand that yet um
but if you got overwhelmed in the context part please try to go to the video again yeah
is the localhost url and client.ts the one where trp server is running yes that is correct so it's
running on port 3000 if you go to server slash index.ts or this thing right here several listen 3000
all right cool any more questions before we call it probably last set of questions here
## [90:30]
how to deploy trpc you just start the backend server right um i just ran what node
this slash server whatever.ts that's what you run on awr server if you're using next then it just
deploys for yourself um cal.com part ignore just a very ad hoc session of and just seeing how
what you learn today is used there even i was trying to understand this as time went by so
it will be very hard for you to understand it considering it's very hard for you to understand
it as well right uh so we get there and we get there since text changing rapidly you will learn
new technology would you feel it's good to go with new text just like here um totally depends um
again it depends on the project that you're using right um if you're leading the project then you do
## [91:00]
whatever you're comfortable with if someone else is leading the project whatever they're doing you have to
understand it so go by example yes sir thank you very much uh go by example was the library indeed that i was sort of
uh thinking uh thinking about sorry the place i learned bolang from initially is this go by example
uh website that lets you learn through various examples for example how do you do pointers how do you do
file reading rate limiting so on and so forth so very nicely so to learn colang
uh cool i think we'll have to call it here 920 and battery and we have battery any more questions
## [91:30]
i think we learned so much from now on what should be the path to at least to get a job uh so at least
start contributing now i think you have enough context to struggle through a code base and start
to solve things especially if this or dub.sh like you have literally we have used almost at least step
one can be at least setting this up locally making some changes and then from there you do whatever um
like start contributing but dub.sh tag.com are two code bases we have covered a lot of it
and at this point um i would urge you to start to clone projects make changes in them and put out open source
contributions and then job has 10 different factors that could lead to a job um but at least you know
## [92:00]
you're on the right path you can start to contribute on if not that means it's a long way to go if you
want to get hired into one of the open source for how that does um all right is it going to have six
to nine months gap in resume after that okay that's fine uh and should i leave my job
if i can do both the things right um there's no downside all right thank you everyone thank you
for joining and i will see you guys tomorrow when we covered middle bells and how to do this in next
yes right bye bye you
