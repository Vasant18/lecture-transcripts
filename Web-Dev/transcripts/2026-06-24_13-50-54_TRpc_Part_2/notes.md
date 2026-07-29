# TRpc Part 2

## [00:00]
contributing to GSOC and GSOC is now open to everyone not just college students so if you've
not done GSOC before you can participate this year I would strongly urge to start right now
and not wait for another three four months when the competition increases and you know a lot of
people start contributing and you scramble to you know look at issues find things and at the same
time understand the code base at least start understanding the code base right now and you
have enough javascript knowledge enough typescript knowledge and the good thing is GSOC projects are
much simpler compared to open source repositories of big companies and the reason is they're sometimes
very old written a few years ago sometimes not in typescript just in javascript today I'm releasing
## [00:30]
a video on youtube where I'm contributing to such a project that's written completely in javascript
and I think if you followed all videos until now it should be fairly straightforward for you to
understand because it uses express as the backend it uses mongoose as the ORM it uses mongodb as the
database and plain javascript they've written their code I think their front end I'm not sure if their
front end is in React the issue that I solved is sort of a React issue and their backend is in Node.js so
the project is this one p5.js is maybe specifically the project that I've contributed to is a project
called p5.js web editor so this is one project you can start contributing to processing is an
## [01:00]
organization that has been coming for the past 12 years to google some of course so there's a high
probability they come if not this one their main library is p5.js basically these two projects
most of their GSOC projects are either in this or in this and both of these are javascript projects
this is a fairly small javascript project this is slightly bigger and their p5.js.org the code
of this website as well is in javascript so we found you to start going out of your comfort
zone and looking at code bases and we can also like set up one of these code bases with everything in
the weeks to come cool today's class is about trpc more specifically a continuation of what we did
## [01:30]
yesterday understanding context middleware how to integrate trpc with React how to integrate
trpc with next chess so we'll do these four things today shouldn't be too long hopefully we finish by
8:30 8:45 in your time and then we can discuss more about what projects we want to pick up start to
pick up now because there's just one or two weeks left where we have to cover containerization how to write
tests and GraphQL these are the big things we need to cover then let's just get type right into it and
you know start looking at projects and then learn by doing because uh i think these things uh doing
things yourself we've spent enough time doing things slowly and uh you know taking things slow and
## [02:00]
understanding things on the very basic now is the time where i would start looking at projects
yourself and looking at other uh whatever technology a project is using yourself for
example GraphQL let me just say i would urge you to just open it yourself understand how it happens
under the road or maybe MySQL as a database understand how it works with Prisma how it's different
from Postgres and Mongoose things like these start to do these things yourself because whenever
if we do three open source projects let's say the fourth one you'll open yourself and you'll have
to understand yourself right so for us for us start gaining context yourself um today i'll cover
a lot of the TRPC bits but there might be things that we leave and then would urge you to do them
yourself and i'll also cover them in offline video if you're not able to cover all of this today
although my hope is we should be able to do all this in the next one and a half hours all right
## [02:30]
cool let's get right into it maybe let's do a quick recap of what we did yesterday so
yesterday we understood let me just go back to the slides from yesterday let's go maybe from the top
we said TRPC is a moderating hard concept will require some marination and it is not used
everywhere it's in fact here.com is the only project that i've seen it being used in although
i've also started using this recently only it seems very powerful when you're trying to write
TypeScript code it gives you very nice type safety on the front end and the back end cool why TypeScript
there are two high level reasons automatic types on front end and back end and gives you a generic code
that you can deploy to an express back end and xjs back end or whatever new fancy back end technology
## [03:00]
comes in the future yesterday we deployed it using their standalone adapter today we will deploy it
using the xjs adapter these are the famous sort of adapters fastify is a very nice sort of service that
lets you host back end services lambda is a serverless service by aws and you just have to write your code
once in those routers that we discussed yesterday and then can be converted and deployed in any one of
these back end frameworks the http server we don't write we just write the logic of what our routers look
like which means at what uh function name and what arguments do what on the back end and then the
underlying uh deployment engine can be changed based on whatever fancy technology comes in the future
right now next is the most popular one and then express is the one that we've done until now if a new one
## [03:30]
comes in the future you don't have to rewrite your code you just have to change the adapter that you're using
and you're good to go we discussed some concepts which are basically the things that i discussed
here uh more importantly the concepts here there's a thing called router there are queries and there
are mutations these are the three things you need to know and then you can start writing a basic
backend for an rpc how to write the code if this was the app.get that you've done until now in express
this is how it would look like in the rpc where you have a top level router which has a function
this function is similar to an endpoint here and the function has an input the input needs to be very
well defined and this is the shape of the input using zod and finally if you're doing a get which means
## [04:00]
you're only trying to get it and not update it you use a query here if you're trying to update it on
the server you use a mutation here and then you write your logic which is the same logic you would
write here in the get handler for uh an http server in express on the client side for express you do a
fetch call for this you simply do a what's called a remote procedure call which means you simply call
a function called to do create pass in the right arguments which is title and description and under the
hood there's an http call that happens but you never see it as the application developer the person
who's writing the front-end code you simply see a function call which is a call to do create let's create a basic
to do server and client we created a very basic server which had a to do function a create to do
## [04:30]
function and a very basic client that could call that specific function on it and we saw it was
getting the right response after this we discussed two things that were important one is context and
the other was middleware so we only discussed context yesterday today we want to discuss middleware
what were contexts basically any backend application be it in golang be it in brust or be it in node.js
usually has some very request specific data which is stored in the thing called context so it's just a
commonly used name which is used across languages where you store the users usually authentication
information which means who this user is and a bunch of database variables that let you put data
## [05:00]
in the database the reason you store this in this context variable and not a global mongoose variable
is okay if you store it in context variable when you're writing tests for this your life becomes very
easy because databases are usually mocked during tests you don't actually have a database where you
put data when you're running tests you mock a database and if you define that as a global variable in
your node.js application slightly harder to mock it's easier to mock if it's part of your context so that's
why these are the two sort of things that you keep in your context for any application not just trpc
but trpc lets you very easily define this thing called the context and put data there what is the
data we put there usually the authorization information who this user is who's trying to hit
## [05:30]
this endpoint and a bunch of database variables which is like the global prisma variable global
mongoose variables so on and so forth all right and then we wrote some context variables yesterday
cool let's look at the code from yesterday quickly marinate it and then we'll get into the class
today which is we're going to understand four things context just quick revision middlewares actually
understanding how you create middlewares in trpc integrated with react so we don't do any nice
clients yesterday we wrote a very simple node.js client we should be able to integrate it with
react and understand how trpc works with react and then integrating it with nextjs all right let's
get into it let's get to the first part which is context maybe next not device let's create a
## [06:00]
fresh project and and do things there so we can do one of two things we i have written the whole
thing once which has context which has a react integration and nextjs integration we can slowly
go through that on the video today and then have time for questions later on or we can code it from
sketch as well and then you can code along with me i will do a poll and then based on that we will
proceed how should we code today code from scratch this will take longer might not be able to cover
everything and look at code follow along all right i'm going to do a poll please select whatever option
## [06:30]
you deem fit and then based on that we can proceed all right so look at code follow along one by little
bit which is 60 percent and then i think that makes sense as well because there's a lot to cover today
let's try to cover it slowly and then you have the code you can look at it later on and
maybe write it yourself by doing two things so how did i write this code i have not done too much to
rpc in the past in the past i wrote this course code based on these documentations what were the
things we had to do context so i went to back-end usage here i went to context and i read how you
create context for a trpc application next thing you had to do is middleware what did i do i went here
## [07:00]
i understood how middleware is written trpc is very new even i think i could i did not check
but most probably chat will be able to help you with trpc and write trpc code for you
so you anyways had to go through documentations and i generally when i'm learning something new
go through documentations to solve it so this is how i have created the project that we're going through today
and after i did these two things i went to client usage and i looked at this react query integration
and the next jess integration and one more thing i looked at was hosting arpc adapters the next
jess adapters these are the five sort of blocks that i looked at and based on these i created the
project that we'll be looking at today so i would urge you to when you're done with this class let's
## [07:30]
say you create a different application or the same application go through this and try to write it
yourself rather than you know just looking at mine and be like i know everything because
until you like things you'll not understand it all right this is the repository for today which is
100x devs dash kira slash week 14 as you can see it has a client folder which is just basic client that
we did yesterday a next folder which has a next jess integration a react folder which has a react
integration and the server folder which has our trpc code let's copy this i'm going to paste it in chat
if i have discord open maybe i'll paste it there as well i would urge you to clone it locally i already
have it locally so i don't have to do that please clone this project locally and open it in ps code and then we can go from there
## [08:00]
discord is not opening so you will have to look at the zoom chat hopefully this i'm not sure this zoom
chat is clickable a bunch of times it isn't so if that's the case please go to this 100x devs
and it will be the repository at the top the week 14 repository please bring it locally onto your vs code
i'm going to do the same
so wait for 30 seconds yeah 30 seconds is fine
## [08:30]
20 more seconds if you already opened it feel free to run npm install and get all the dependencies
locally just run it in the root folder for now we'll slowly move to the react next year's folder and
do things there all right 10 more seconds oh discord link is not yeah someone come leash i know that's
the issue we'll fix it today okay wait how to find out okay yeah you can look at organizations
## [09:00]
from 2023 as a reference for finding all questions in gsob 2024 all right cool let's run a top level
npm install just run it in the top level folder right now don't worry about all the other folders
let's let's start to explore the server folder here this is something we wrote yesterday as well
which was the step one to creating a trpc server was if i go to getting started create an empty folder
run npm install at trpc server at trpc client there if you go to the top level folder here and you
look at package.json you will see at trpc server and at trpc client both of these here so these
dependencies i brought to my top level project the top level package.json i initialized this using
## [09:30]
npm init dash y i also initialized ts config.json and then i brought these two then you had to do
two things if you remember from yesterday step one is initializing you go to server index.ts
no sorry trpc.ts initializing of the trpc backend whenever you're creating a trpc app the first thing
you have to do is call init trpc dot create if you ignore this middle part i'm going to remove this
this is what we did yesterday and in the end i also showed how can you create the
context of a global context of a trpc server this is something we did yesterday and then at the end
## [10:00]
we saw if you want to give some user id to the context of every request you pass it as a generic
to the dot context function do we remember this from yesterday let me open chat here so i pull here
never mind let me quickly teach this once and then we can do a pull we did a trpc dot create
maybe ignore this part if you don't understand it right now at least this part hopefully is something
you remember from yesterday then we exported two things yesterday we did not export this middleware
## [10:30]
you can ignore this for now as well export const router equal to t dot router export const public
procedure equal to t dot procedure what was the router it was the top level first router it was
a router variable that you can use throughout your index.ts file or other files that you've created
here and that lets you create a route or like a function for your backend and public procedure was
the thing that lets you create a procedure so let's just look at the usage rather than looking at
what their name is so if you look at the usage the usage from yesterday was slightly simpler than the
usage today so let's maybe look at the usage from yesterday if you look at the project from yesterday
## [11:00]
week 14 checkpoint the server folder had just two files index.ts and trpc.ts today it has too many
files so let's first just look at this if you look at index.ts sorry maybe trpc.ts we should see
first what did it do init trpc.context what is the context just the username dot create and then
exported router and public procedure hopefully this part we remember from yesterday these are the two
things you have to do in trpc the index.ts is where you actually define your http routes are equivalent
in trpc which is like methods how did we do it we said the global app router is
## [11:30]
has a sign up function has a create to do function what does the sign up function look like public
procedure which comes from dot slash drpc dot what is the input for this function an email and a
password it is a mutation because some data is being changed on the server we used to get email and
password from ops dot input dot email ops dot input dot password you have to do some database stuff here
and then return whatever the token after doing the jwt dot verify or jwt dot sign similarly we have a
create to do function which has an input does whatever it's supposed to and then finally return
something and we created the http server the extra thing we did at the very end of the class was this
## [12:00]
create on text function maybe before that where does this create http server come from it comes from
the standalone adapter which means this is logic you only write once the app router this is logic you
write based on where you're deploying your application if you're deploying it using the standalone adapter
you write this when we will deploy it using next just later on we will write something else here we
will use a separate adapter rather than using the standalone adapter so that's the this is the logic
you have to write once this is the logic you write based on where you're deploying for this guy it's you
define the server and you call server addition and this was the type that we exported which we used in various places that's how the
## [12:30]
client got very nice types when first trying to interact with the server is this part a good recap of
everything we did from yesterday we all remember all of this including the context part we will of
course oh sorry this is the wrong poll we will of course uh do this again uh when we understand how
you do context in a to-do application but from yesterday do we understand everything all right very
good okay so let's proceed now today what we're doing is we're creating a full-blown to-do application
which means the user can sign up the user can sign in the user can get their own information from the
slash me endpoint or like the me procedure user can create a to-do user can get all the to-dos that
## [13:00]
they've done user can update it so we have to have six such functions but writing six such functions
in a top level index.ts file looks very ugly this is something that someone pointed out yesterday
and thankfully trpc gives you a solution which was called merge routers so the first thing we are going
to learn today before we learn context and we learn about uh middlewares is how you can merge two three
five how many routers you want together there is one way to do it which is using merge routers we have not
used that today the other way to do it is you can have nested routes which means if this is a global
router it has a user not function exactly but a user which is also router and that's defined in a
## [13:30]
different file and then to-do which is defined in a different file all right rather than doing
user is a public procedure dot something i said user is a router in itself and if i go to the user router
so in the i have a routers holder which has two different routers one is the user router one has
the to-do router if i go to the user router here you can see i said user router is a router which has
a sign up function has a login function and has a me function i will take you through each one of these one by one
but at a high level hopefully this part is clear okay we have just structured our project a little
well and whenever we are calling this on the front end if you go to client slash index.ts this is the
way you call it trpc.user.signup.mutate so rather than doing trpc.signup.mutate since at the very
## [14:00]
top we have the user which is this thing right here which then points to the user router which has
the sign up function the way to call it on the client is trpc.user.signup.mutate if i hover over
this and click here it takes me here to the top level app router on this user key if i hover over sign up
then i click here it takes me to the user router so this is how you can structure your project well
this is how usually routers will be defined in various files is this part straightforward
## [14:30]
all right 80 percent um what's the doubt that the 20 percent have any part that's one simple thing
that i'm missing what part did you not understand just to repeat okay let's post that repeat all
right so yesterday while the part we understand yesterday while the part was this is from yesterday
where we just have two files very simple an index.ts file a trpc.ts file ignore trpc.ts file for now
index.ts file this is how you define all your functions today what we could have done yeah this is a to-do
## [15:00]
application it requires six endpoints create the to-do get all my to-do's and update the to-do
sign up sign in and me endpoint that returns me my information i could simply write all six of these
here or i can say by user go here admin or sorry uh create or to-dos go here so rather than having
six functions defined here or six keys defined here i just defined two keys a user key and a to-do key
user key and a to-do key and i said all the user logic is here in user router and what does user
router look like it looks exactly like this top level router from yesterday yeah this is also router
and this router has a sign up function a login function and a me function that way you've very
## [15:30]
if in the future you're creating a course selling app there will be a separate course router and then
separate user router if there are admins a separate admin router each one these are basically similar to
these files that we had in week eight if you go back to the week eight repository we had all the routes
for to-dos in a different file router.post router.get router.patch and auth router.post router.login so on and so forth
similar to these two files i've created two different files here inside the router's folder so in fact the name also is very
similar router slash to-do router slash user it was route slash auth and route slash to-do so just
## [16:00]
separating it out into different files hopefully this part is clear now we'll do a poll very soon
again let's go back to index.ts let's see what else we have done if you did not understand this part
just put or you can assume that we can put the six functions here that will also work your client will
change a little bit but you can put all the six things here this is slightly better structured
because you can have user routes separate to-do routes separate all right the next thing we did yesterday was
simply create http server we did not have this very complicated create context that i have
simply did and even this we simply did this create http server router app router and then we started our
backend this worked but right now it is complaining why is it complaining it is complaining because
## [16:30]
if you go to trpc.ts i have said ke bhai init trpc.context which means my request every request that comes
in needs to have something extra in there along with the request and the response if you go back to our
express server here whenever request reached a certain endpoint for example router.get/me other than the
request and the response there was actually one more thing i needed which was the user id that you we
would grab in this authenticate jwt middleware we propagated it in a very ugly fashion we have put it
## [17:00]
in the header and propagate it to the next function this is very ugly what is the cleaner way to do it the
cleaner way to put these user id variables in such middlewares is using the context like what is the
context it's just a name that is used which means any time an endpoint is being called give some extra
context along with it in our case what is the context it's this user id this is how we did it here in
express what is the equivalent in trpc the equivalent in trpcs number one define the shape of your context
now here i have written too many things let me remove this for now it can simply be our context
which means any time control reaches here needs to have a user id which is optional if the user is
## [17:30]
logged in user id will exist if they are not logged in user id will be undefined and then if you remember
from yesterday even in trpc documentation and i also told other than user information the other thing
that you store here is usually your global prisma variable or your global mongoose variable or the thing
that i've stored here which is i said there is also a db variable which is an object which has two keys
a todo and a user what are these these are our schemas from mongoose so if you go back to the express
application here in server slash db we have defined the schemas of our mongo db variable and using these
## [18:00]
user and to do models sorry not schemas models you could actually interact with the database and put data
there get data from there all that jazz you can do the same thing in our application today so even in our
application today if you look at the folders ignore middleware folders routers we have understood
index.ts we have understood trpc.ts we have sort of understood there is also a db folder which looks
exactly the same from week eight as well which is it just defines your schemas and it exports your
models now you can use these models globally if i go to routers slash to do.ts i could simply be like
## [18:30]
yeah okay whatever to do rather than doing whatever very long complicated string here that i've written
here i can simply do new to do and i can import this from db that works as well so if i do to do here and i press
enter i can import to do globally from a different file as well but usually you get it from this
context variable how it's propagated here we will see but this is how usually your database if you're
using prisma your prisma variable which will also come from opt.ctx.prisma dot you will do whatever
user by id and why is this done why are these not picked up globally one it is helpful during testing
because you can simply be like to do router dot to do create dot call with some uh with this specific
## [19:00]
context whenever you are testing these routes whenever you write the test for them you can
actually pass the context in by default you can force a specific context so what you can do is you will
force the prisma variable here to basically do nothing yeah this is an empty variable so something
actually doesn't get stored into your database when you are writing tests because when you write tests
you don't actually want to bring up a database whenever you write tests you just test the application
logic you don't actually bring up a database and put real data there so that is one of the biggest
reasons why you pass these in the context rather than importing these as global variables the other
## [19:30]
reason is if you want to ever switch between mongoose to some other oom you just have to make that
change in one place as long as that sort of schema is the same for the different oms and you just
change it one place and everywhere it gets populated versus if it was imported from the top here you
would have to import it in 10 different places so this is the reason these two things which is the
user's information and the mongoose variable or the prisma variable or whatever or m you are using
are usually stored where in the context of every request now where do you define the shape of the
context you define it here in trpc.ts which is why i said that a user id
secondly database stuff which is a to do and a user these two models should also be part of the
## [20:00]
context how we make them part of the context we will see but the shape is defined here and why
because these two are good to have during quest and use out of the box like this ops.ctx.db.todo
so this db variable is this db variable and to do is this and ctx stands for context how we put it in
the context we will see but is this part clear the shape of the uh context i understand database we put
the user id we put there how we put that we will see but why is it this much is this clear very popular
interview question why would you put database information here and the answer is one for
## [20:30]
writing tests it's easier to mock things two you need access to the user id during authorization
authentication all right 83 which is not great but you will still proceed and then take a pause and then
discuss more let's understand now that you've defined the context cut shape or like how the
context looks like how do you actually put context inside each and every request and the answer is
this create context function right here this is different for every adapter so on the next
js adapter there's a slightly different way to write it on this standalone adapter the create http
## [21:00]
server comes from where comes from the standalone adapter here the way to write context or like add
context request is this create context function now what does this guy need to do it needs to put the
database things here uh in it needs to return something basically to return something like this db
to do whatever user and then user id something it needs to return something like this the user id it
needs to get from where from the headers because whoever will send the request we are assuming they
will send the jwt along with the request and this is the first place that the request hits the create
context function we need to extract the jwt from the headers and verify it and only if it is something
## [21:30]
it verifies correctly we put the user id there in the context and then the actual function gets access to
it if not we put something like null here or undefined and the second thing we put here is to do an user which we can
simply get from the global variables here here is where you can get user and to do from global variables
and put it in the context if in the future your orm changes you can make those changes directly here
that's the theoretical reason but uh it won't practically work because every orm has a different uh
schema just because to do dot create works somewhere in one orm doesn't mean the mean the create function
## [22:00]
will work in another orm so this isn't really a good reason to say that's why i'm keeping to do and
user in the context but that's why this is sort of valid all right so this is something again if you
don't want to don't if you don't want to feel like understanding context especially this part
you don't have to put it there you can simply in your router imported globally from at the top
import to do from wherever and then work but this is how usually it is done everywhere even like
i.com code base the prisma variable is part of the context so it's good for you to know why it is
done and hopefully you should actually do it also question is how do you extract jwt here this part
will feel a little tricky especially this promiseified part will seem a little tricky uh i don't want to
## [22:30]
spend too much time explaining it but at the same time um we will try to understand this part which will
i feel is going to uh feel a little difficult to few people so let's take a breather here and remember
what and how uh the middleware worked in our applications until now until now how did middleware
work we had the authenticate jwt function it would get the request it would get the header from it the
header from it it would uh extract the token from it because the header looked something like this
bearer space some random token it would extract this token from this whole string store it in this token
variable and then it would call jwt.verify on the token this function has a callback where it gets
## [23:00]
whether or not the token verification succeeded if it did then error is not null if error does exist
then that means token verification failed and here we would stop the request right here and return 403
we have to do something very similar here in the great context function we get the authorization header
again we assume we assume that the user is sending their header the authorization header along with
whenever they're making the call if the authorization header does exist we have to do some things let's
come to what this that is but if it doesn't exist which means either an else or you don't really
## [23:30]
need an else here because if it succeeds something will be returned and then this will only run if
if did not run which means it's similar to this either of these two work let's put an else here and
return what db to do user where do these come from these i've imported at the very top right here
if the user did not send an author life is simple i simply put to do and user in the context and i call
it a d if the user did send a token i get a auth header i get the token from it now i need to do the jwt
verification what is the way to do it the way to do it is this jwt.verify give it the token give it
the secret and in the callback function you get something the problem is this function needs to
## [24:00]
return immediate not immediate the final thing it needs to return should look something like this user
to do and oh god and uh user item but the problem is jwt.verify runs like this it has a token and a
secret and a callback function so and here is where you sort of get access to the user id the question is how
how do i return over here or get access to user id over here and be able to return it without
even though uh sort of the i get access to the user id here in the callback function i will repeat this
## [24:30]
let's actually make this slightly simpler how many of you already get you need to just promise if i
this and you're good to go somehow basically discord how many of you already understand and how many of
you are stuck return new promise gwt.verify and then if user does exist we call resolve and then if the
verification did fail which means there was an error then we resolve just the db to do user and if it
did not succeed it did succeed then we resolve with not just the db but also the user id this part do
you already understand just want to know how many understand this already give me a yes if you do
## [25:00]
okay very nice 50 50. so yeah this part let's dive a little deeper into the thing we have to do is
to comment this complicated thing if you have access to the token you have to call this jwt.verify
function and you will whenever this finishes it's an async function does its thing does the verification
whenever it succeeds it returns if the control reaches here here i have access to user.user id
i want to return from this create context function this user.user id the problem is
## [25:30]
this user.user id exists in this callback function it does not sort of exist outside it how can i
return this from this create context function when it doesn't how will the control flow be here this
line will run this line will run this line will run and control will reach here the line inside here
will only run after a point where it's a callback function this is how asynchronous javascript works
right this line runs this line runs then jwt.verify runs and you keep moving on the javascript thread
proceeds whenever this verification succeeds whenever it gets pushed to the call stack this callback function
then it gets called the return will happen from whatever is here and if there is nothing here
## [26:00]
that means undefined will get returned but we want to return something the problem is
kjwd.verify doesn't immediately give us the answer the answer comes inside the callback function
how do you fix this problem that is sort of a high level question which is a smaller problem we are
solving forget trpc for now this is probably more important than trpc understanding what exactly is
happening here and how do you solve this problem how does a function it is an async function
let me write async here it has access to let me actually remove everything forget everything just
focus on this part there is a create context function and inside the create context
## [26:30]
yeah inside the create context function there is a it needs to return user id
okay it needs to return user id it could be null could be some string the problem is the how do you
get access to uh user id by calling gw.verify and in this callback function you get the user id
how can i return this user id from this function the problem is this function my control reaches here
and then control reaches this whatever console.log highline and then control reaches here nothing
gets returned create context campaigns i did not get access to user id i should have
## [27:00]
what can we do one answer might feel like here this return use jwd.verify whenever this happens
maybe it returns this we answer this will not work because this at this point you're saying whatever
jwd.verify returns should return here and jwd.verify does not return this it might return null it might
return something else just because there is a function here which returns something does not
mean jwd.verify returns the same thing simple example might be if i write a jwd.verify function
which takes a token which is a string as an input a secret which is a string as an input and a callback
function which is any for now let's say and here i call callback with what whatever uh
## [27:30]
null comma one and if i do const a equal to jwd.verify some random token some random secret
and callback function whatever user user id i get here which if i actually call this it'll be one
this might feel very confusing it should asynchronous programming is a little confusing so bear with
me a little here even if i return user id here what does a have access to a has access to whatever
jwd.verify returns what does jwd.verify returns it returns literally nothing it calls callback
that's a different thing but what does it return it returns nothing so a will have undefined as
## [28:00]
the value here which is why you can't simply be like i return jwd.verify the answer to this problem
how you get access to this user id and make this function return whatever user id comes here
is called promissifying this callback function i repeat what is it called it's called promissifying
this callback function what does that mean how many of us understand promises already this is sort of
important and will confuse you a lot later on if you don't understand this well okay we already
understand promises good jantha 80 to 83 percent we have used promises until now we haven't created
## [28:30]
functions that return promises which is what we will understand now for the next 10 minutes before we
proceed using promises is usually simple um a bunch of times we have done whatever mongoose dot user
dot create dot then and then dot catch the mongoose dot user dot create function returns the promise
which is why you're able to do these things i can also do let x equal to await mongoose dot user dot
create and here also mongoose dot create returns a promise whenever that promise resolves or succeeds is when
you get access to something here in x so there are three ways to write an asynchronous function
## [29:00]
let's say there's a mongoose dot user dot create function you can either call it like this or you
can call it like like x equal whatever sorry mongoose dot user dot create dot then you get access to
whatever this guy is returning x or it is mongoose dot user dot create x these are three ways in which
a mongoose dot user dot create function which let's say writes something into the database so which is an
asynchronous function might take some time these are three ways you can get access to the variable inside it
either you await on it and then you get value x here or you call mongoose dot user dot create dot
## [29:30]
then and you get access to x here or if mongoose dot user dot create does support callbacks it which is
not necessary that is why this does not work here because jwd.verify does not support promises
and if mongoose dot user does not support callbacks then this won't work but if it does this is the
third way to get access to whatever response you get from mongoose dot create if this function is
asynchronous which means it takes some time these are usually interchangeable you can use any one of
these three but it is not necessary a function that supports these two things which means it
returns a promise also supports this thing which is it returns a callback and vice versa if a function
an asynchronous function does support a callback doesn't mean it will support promises and vice
## [30:00]
versa although usually most modern libraries that are written support both this library does not this
library only supports what promise find uh promise find result which sorry callback result which is
a you call verify and you get access to the final thing in this callback the question is how can i
convert this to a promise if i can do that then my life is good if i can write let user id equal to
await jwd.verify token and secret and then simply turn user id then my life is sorted question is how
can i do that considering jwd.verify does not support this natively the answer is you create a new
function called promissified verify which takes the same argument as input take token and secret
## [30:30]
but the first thing it does at the very top is it returns a promise return new promise
resolve maybe just ignore the other thing what does this guy return it does not return integer it does
not return a string it returns something called a promise what is a promise basically it's something
that takes some time to finish the promises it's like a promise this is something that will
eventually succeed right now it does not this is what you get access to if i did let user id equal
to jwd.verify i would get access to the promise variable here if i do the await i will get access to
## [31:00]
whatever is called from resolve whenever in the future i repeat this resolve function ignoring for now
where it comes from whenever it gets called here with whatever arguments that it is called that is
what will come here in the user id variable which means if i do a jwd.verify token secret
comma user id and call resolve user id here this user id will reach here whenever this resolve
gets called and now this function of mine if i call this promissified jwd promissified verify
## [31:30]
i can await on it and return it right from here rather than you know doing all the
doing nothing there is no other way for you to return this other than promissifying gw.verify
so a good term to learn here is how can you promissify any synchronous function that doesn't
support a promise there are also libraries that let you do it in fact there's a library called
promissify that lets you do exactly the same thing it basically writes all of this logic for you but
rather than using it i have written it from scratch and this is sort of an important interview
question k given this function promise right and this is sort of the author for it takes some time to
getting used to it but at a high level this is how the specific part sort of works and this is
## [32:00]
unfortunately the only way to do it if you're using this jwd library there are promissified versions
of jwd library that you can use and then your life will be much easier since we are using our json
web tokens library this is a sort of only way that you can do this so let me press command z a few
times let's revert the file let me just call git reset hard to reset everything and let's look at it
again now from a freshmind index.ts let's look at the context create context function again what does it do
if the auth header does exist get the token from the auth header since the
## [32:30]
we'll be using it in the auth header since we're using it for the auth header since we're using it
we're using it for the auth header since we're using it for the auth header since we're using it
we're using it for the auth header since we're using it for the auth header since we're using it for the auth header
## [33:00]
and we're using it for the auth header since we're using it for the auth header since we're using it for the auth header
and we're using it for the auth header since we're using it for the auth header since we're using it for the auth header
and we're using it for the auth header since we're using it for the auth header since we're using it for the auth header
and we're using it for the auth header if we're using it for the auth header if we're using it for the auth header
and we're using it for the auth header if we're using it for the auth header if we're using it for the auth header
and we're using it for the auth header if we're using it for the auth header if we're using it for the auth header
and we're using it for the auth header if we're using it for the auth header if we're using it for the auth header
## [33:30]
header will look something like this bearer space the actual token we get this actual value here in this token variable
once you get it rather than returning JW.verify or doing some other magic that you might feel
will return the user id we do what we return a new promise you could also like create a new function like we just did
and do the same thing or you can simply return a promise from here i return a promise
if maybe ignore this generic for now but this generic basically tells what
the shape of what this promise would resolve you can remove this for now
yeah maybe just move this now we have it here so life will be fine so returns a new promise
which resolves when which resolves when TW.verify is called
## [34:00]
now is this promissifying an archaic callback function and how it is done is this part clear
pretty good so 84 which is great um the people who did not understand it um if JW.verify was a
synchronous function then your life would have been very simple you could simply write return JW.verify
or whatever let error let user id equal to JW.verify all that jazz and then return user id the problem is
## [34:30]
user id JW.verify is an asynchronous function and it is not promissified which is why you can't simply turn it from here
so we promissify it and this is a common interview question given so promises were introduced
it was very late like 2016 2017 before that a lot of functions like there were no there was no concept
of promises this is how you would write callback function which is like there would always be a
third callback argument which is a function that would get called when promises were introduced
a lot of library sort of ported over to promises by doing this thing that we've done today for this
which is promissifying the thing all right good to know 85 percent understand this which is great um
so let's take a pause and uh let's maybe finish the context bit and then take a pause and move to middleware all right
## [35:00]
what should the concrete context function do again get the auth header get access to the token call
JW.verify if this succeeds then return the user id along with of course db major to do and use the
user over there if it does not succeed this means it does not get access to user then simply resolve
with db to do user which is the same thing you do here in case the author doesn't exist only in this
case do you give the db as well as the user id to where does this go eventually it goes into one
of these routers like any of these routers any function that gets called you will have access to
opts.ctx.db.user or opts.ctx.db.userid oh sorry not user id simply user id so if i press dot here i can
## [35:30]
either get user id which is what it is an optional string string or undefined or db.todo or user which
are the database variables that i can use to create database entries all right so hopefully this context
or the part how to create context is clear until now we've only created the context we get access to
that context here we haven't yet understood middlewares and how we can use middlewares to block
requests reaching here or control reaching here based on certain conditions that is what we will
## [36:00]
discuss next which is middlewares until now what we discuss just a recap of trpc from yesterday
context and most important thing we've learned today is how do you promise if i old archaic callback
functions which is probably the one thing you should practice a lot because it's like a very basic
javascript concept that you need to know all right just a quick vibe check how are we doing are we doing
good are we doing not doing good are we doing good yes or no all right okay 82 is 79 is doing
good to break for 79 percent chat open for 22 percent which part is overwhelming we can talk
through it promise part then we can get a sign initialize user id before gwt.verify
## [36:30]
something like this
then we can get a sign i did not understand the question can you elaborate on it when i open chat again
can we write the return in place of resolve and remove the promise that is the thing you cannot
you cannot write return here and it'll work it won't because as i explained before with an example
here let's say this whoever wrote this jwt.verify function this was the logic that they wrote
## [37:00]
what does it expect a token a secret and a callback function uh function this thing accepts three
things and what does it do does some checks using token and secret there'll be some logic here
eventually when that logic runs could be very long logic uh sorry logic then it calls callback with
let's say some user id one this is the control this is the logic for the this jwt.verify function
assume this is a jwt.verify function you've written on your own which takes three arguments just logs the token
## [37:30]
logs the secret and then returns cv1 if i call jwt.verify and i pass in some string another secret
string and do a callback function which gets access to user id if i return user id here let's say i
return this thing inside a function
what do you think the main function will return will it return this one which is what comes in
the user id variable or will it return undefined what do you think it will return one or undefined
## [38:00]
undefined that is correct okay someone posted something that also may not work but let me get
to that in a second it will return undefined the only way this main function can return this user id is
if you promissify jwt.verify which is what sort of we do here now someone said this thing you can do this
let user id equal to undefined
let user id equal to undefined
jwt.verify and then user id equal to whatever user
## [38:30]
this should work because let user id equal to undefined
and you have a user id index cardia and if i return user id here
shouldn't this work the answer is no why
control will first reach here then it will reach this line
this callback doesn't get called immediately so it will reach this line then it will actually
reach this line it will return undefined and then after one second two seconds 100 milliseconds
will the control reach here and user id will get updated you can write this this works control
will reach here control will not reach here for a while control will go here will go in this line
will go to this line undefined will get returned and then after 100 milliseconds however time
## [39:00]
it might take for jwt.verify to run will control reach here and so this approach is also incorrect
all right can we can we return in place instead of resolve so i think all these questions are
along the lines of promissifying jwt.verify uh so all these sort of solutions which might seem
right may not work because always keep in mind okay control doesn't immediately reach here it doesn't
it's not like it reaches here and then it reaches this line and then it reaches this line
no it goes here it goes here then it goes here and eventually whenever jwt.verify
um resolves it doesn't reach here all right are you assuming that user will send the token
## [39:30]
and if he does then the whole promise thing but if the user doesn't send any token why are we
returning to do and use the return segment shouldn't we return something like unauthorized
good question that is where middleware will come into the picture but the the short answer to
your question is as long as we're sending user id undefined here whoever is using this later on
this is the first place where your uh request reaches your request will reach here uh not here
yeah here or many of these handles here you can always check if not opts dot ctx dot user id then
whatever return and when we use middleware it will not happen here it will happen in a middleware
## [40:00]
but the idea is the context's purpose is to simply extract context its purpose is not to block the
request that is where middleware is coming to the picture but that is a good question so accessing
context shouldn't should be an async call if we are returning a promise from it yes but that is
correct but someone else is calling this we are not calling this trpc is calling this and it knows
this is an asynchronous call so it will await it basically yeah in the promised example we awaited it
where are we awaiting the new promise returned in the create context function where are we awaiting the new
promise that is the thing it is not we who have to await await it whoever calls create context will
## [40:30]
have to await it and who is the person who's calling create context in this case it is the trpc library
whenever a new request comes in control will reach this create context function before it reaches the
actual handler it is trpc who will call this create context function and it knows it needs to whatever
await create context wherever it is calling it but we never call it so we never see this function call
we only define the function whose purpose is it to call this function it is trpc when when a request
comes to the trpc server all right that's why we never have to await it more questions please
## [41:00]
just add an await before jw.verify jw.verify does not support promises the jw.verify function
doesn't return a promise that's what i said jw it is a library that does not yet support jw
promises so this would have been great if jw.verify returned a promise but it always returns a void
which means it returns nothing most modern libraries do this they will give you callback
support they will also give you promise support which means you can either do this or you can do
await jw.verify let user id equal to this whatever but this library does not do that yet so there is
## [41:30]
a promise if i jw.t library out there or you can use a promise if i library to promise if i anything
but this jw.t library does not support this someone else also gave a very nice
seems like chat gpt answer which also i think will fail here so let's look at that
oops it is he cannot copy it copy all right
oh no it's not an answer it seems like
so what this person has done is promise if i'd set time out which is also a very popular question
okay whenever you call like interview question whenever you call it set time out
you've been calling it something like this a good sort of exercise to take from today's we call set
## [42:00]
time out like this this also sort of doesn't support um what do you call it promises this is also a
very heavily callback based api how can you promissify it and the answer is the thing that
the person posted in chat here which is this which you can read about and it's also very popular
interview question okay promise if i set time out the answer is this but yeah let's move to some
actual more questions here all right any more questions basic question does create context
## [42:30]
function not need a key what do you mean by a key you mean what do you mean by a key summary
promissify any function which are written sync for example jwt and doesn't get support promises
token and the other outer function is async once the controller is to jwt it looks some
time to process it but the controller is already moved on to other part and returns undefined that is
just because jw.verify is here returning this will not do anything because jw.verify returns avoid
and if you try to return something whatever here this is what will finally get returned
## [43:00]
this will totally get missed because this is inside a callback which happens after one second
milliseconds whenever you never know whenever jw.verify succeeds though yes your understanding of
this is right um now sneha can you ask that question again and then we sort of proceed
why do you use tsignore is it some sort of a tsr no so tsignore basically means
tell type script ignore this line i know there's an error here but i as the application developer
understand for example whatever let's say the input here is username and password which means
## [43:30]
let's take an easier simpler example um create context needs to return you know what example can
we take let's say there's a number let x colon number equal to one this will type script will complain
okay why you are trying to assign a string to a number whenever you see something like this and
you're like it's fine i want this i know this is incorrect but i still want type script to not fail
you can type tsignore and the error sort of goes away this is very bad practice and you shouldn't do this ever
and any code base where you see this you should sort of fix this and find the actual underlying issue
but a lot of times like we have to complete this tonight and i don't know how to fix this type
error and maybe there's a reason that there's a type error and so people add this and sort of
## [44:00]
works so that's what tsignore does it's very bad practice and shouldn't use it in production
can you explain how to return via promissifying so let's do that one more time
how do you promise my function is a better question if there is a jwt verify function which only
supports takes a token as a string and takes a callback function as a string and what does it do
it does some thing with the token let's say logs it actually does verification but let's say it just
logs it and rather than returning whatever a user id what does it do it calls callback with a user id
## [44:30]
why why does it not simply return a user id the answer is the token verification could take some
time it might be a token verification in itself requires some internal verify function
which again takes an argument as input and it takes a call is a callback function returns you something
and then you finally have to call callback of one here so these asynchronous functions are a little
weird and the one way they work is you tell whoever is calling it a bro ask me a third method as an
argument i will call this method whenever i have access to your data it might not happen immediately
## [45:00]
if it was happening immediately there was no need to do this we could have simply done
let user id equal to gw.verify but gw.verify function takes some time it is an asynchronous
function which is why this function says bro i will give you give me a third function as an argument
whenever i have access to your gwt key i will call your function and you will have access to your
user all right the problem is this was a not the best pattern this did something called uh so call
back uh hell he can call back hell which was this one function which let's say calls another gwt.verify2
function which passes whatever user has an input and then gets another callback function and this cycle
kept on repeating this was slightly ugly which is why promises came into the picture where you would the equivalent of this
## [45:30]
and promises would be jwt.verify let x equal to jw.verify and then let y equal to await sorry await
wait jwt.verify2 so this sort of looks much cleaner than this and the way to achieve this is by if this
function returns a promise now this jw.verify unfortunately does not return a promise so you
have sort of promissify it um question is how do you promissify it and that the short answer here is
whatever this function is that used to call a callback or more specifically maybe whatever is this function that you
## [46:00]
know you will get access to your final thing here in this callback you wrap that around a promise which
means you say by i return a promise which means i will tell you in the future when i have access to
your data and how do you tell it earlier you should tell it by calling the callback function when you're
using promises you do it by calling the resolve function resolve with whatever you want to return
whoever is calling this function will get a promise if they await the promise which means they wait for
it to return or which means they do await and then call the function which is returning the promise
only when this resolve gets called does this await succeed and whatever this promise resolve function has
inside do you get access to here in the x variable all right this is a short explanation of how to
## [46:30]
promissify an archaic callback function what do we mean by archaic basically the way that for
callback functions the asynchronous functions used to be written before uh promises came into the
picture um but let's call it let's do a big pause here and then proceed and understand the things
from today and then i'm happy to discuss promissifying again although if 80 percent of the class
understand it go back to this video you should be able to understand eventually all right let's get back to our
to do application let's go to the server and now let's start to explore our routes we understand
## [47:00]
index.ts file completely now hopefully okay if auth header you do this else you return this and in
case the auth header is correct you get access to the user ideas question is how do you get access to
this context and the answer is if you go to any of these routes for example the user routes let's look
at the sign up function it has expects a username and password as an input gets username and password
what does it do here opts.context.db.user so that is where that user is being used here again you could totally
import user here from whatever dot db this works as well and you can simply call user dot insert money
it will have zero effect on your final logic the reason you do it this way is so that whenever you
## [47:30]
have um whenever you write tests in the future you can simply call this sign up with a mocked
user variable in the context that way you won't create an actual database when you're writing tests
all right but since right now this is a real application we actually insert this into the database you
should ideally have a check here okay if user already exists then returns xyz uh but we have some we
haven't written that logic we simply put the data in the database we get back the user id from this
response we create the token by doing jw.sign now notice jw.sign is not asynchronous signing
happens immediately which is why here you can simply do this and you don't have to do all the callback
## [48:00]
callback qualities um the thing that we did in the last part if this was also an asynchronous
function this also had a callback at the end you would have had to promissify this as well but
luckily jw.sign is already a synchronous function which is why you simply get its value here in return
that's what sign up does here is the sign up procedure clear very similar to the app.post sign up we did in week
eight and the logic at least is the same only where you're getting user forms a little different this
user from everything else hopefully straight forward all right okay 97 percent sign up is done login
straightforward similar user id password requested as the input find by id find this user in the
## [48:30]
database ops.ctx.userid finally here is where we use the user id that we extracted with so much
mahnath but is that correct but is actually incorrect uh you have to actually find by email here so this
is actually the right thing when a person signs in they are not expected to be logged in already
which is why you will do something like this ops.input.username let me push this fix because
this was incorrect you can also make this change on your side but the sign in or the login function
needs to do what it needs to check if this user exists in the database a user with this email
## [49:00]
exists if doesn't exist then say unauthorized i don't know who you are if they do exist then
create the token for them and then return the token lastly the me endpoint is where we will finally
use this user id what does the me endpoint do also notice this we will come to what this is what this
is what the middleware part is public procedure dot no inputs does have an output it returns an email
which is a string you don't have to have outputs but good to have we will see later it gives you some
helps you little when you're writing front end code um so we have explicitly defined this will also give you
what an email as a response now usually the me endpoint returns all your metadata your avatar information
## [49:30]
your uh first name your last name you're not storing any of that here but if you did you would return
all of this from there uh we just returned the email for now uh what does this do context.db.user.findbyid
where does the id come from here is where we use the user id for the very first time
we know whoever is calling this function this is that user's id why because this is what was put
in the context where was this put in the context here in this function how was this specific user id
extracted it was extracted from the user's header so you know for sure this user id is the id for the
user and then you can simply check if the response doesn't exist which means this user does not exist which
basically shouldn't happen if the control has reached up until this point it means this is a user that
## [50:00]
actually exists in your database and has signed it in the past which means the control will never
reach here uh but just for some type safety i added this not response check and finally returned
email which is response.username or string which also should never happen response.username should
always exist these three endpoints the login endpoint the me endpoint and the signup endpoint are these
clear can we proceed to the to do endpoints which also should be straightforward and then we will
understand middleware a little bit to do endpoint again straightforward if you understand this you'll
understand this very well as well to do create endpoint again uses something we will see what
this is and how middleware are created dot mutation because you're trying to create a to do what we
## [50:30]
see we get the same we get the title we get the description we create a new to do and then we save it
this is how we did it in the post call in our express backend to do server as well and then simply
return the id of the specific tool that was created and to do get needs to get all the to do's for
this user so here also we use the user id thing the ops.context.userid when we do await.todo.find
all the to do for this user id and then return we iterate over all the to do's and return just
the title description and done because like the to do's you get here has a bunch of things it's
like a big document object what we want to return is just an array of whatever uh title description
## [51:00]
and string so that the type of this thing is limited to just title description and done and maybe
id if you want it and doesn't have like all the things that this guy has because this guy has like
a bunch of look at the type it's a little more complicated than a simple title description
and done which is why i map this from this to this and convert it to this to this if this map
function feels weird you can also just create a a simple to do
final to do variable here iterate over all the to do's
push to to do you get the idea push to final to do's and then return final to do's you can also
## [51:30]
do this but this is a cleaner way to do it which is iterate over all the to do's and map them to
title description and done rather than uh returning the whole thing that this to do's object is because
this gets it from dot find which gets a bunch of things other than uh just these three keys is this
part clear if it is then we can move to middlewares
cool so lastly very subtle difference between context and middleware interview question if someone
asks what is context it is used to extract a lot of information from the request what is middleware it is
## [52:00]
used to stop a request from reaching here if certain conditions aren't met if i go back to our slides
you will see in middlewares they say the authorization can be done in two ways authorize using the resolver
or authorize using middleware if these come from the trpc docs what does authorize using resolver mean
it means if there is an endpoint if i remove this dot use here this endpoint we know should only be
accessible to people who have been logged in and you can simply do opts dot ctx dot user id if it doesn't
exist return so you can do this but what's the other way to do it authorize using middleware which
## [52:30]
means don't do this here do this in a middleware the syntax to do it is called dot use whatever your
middleware is what is this middleware function it is similar to the middleware function we've done
until in week eight and many times now which is a function how do you give a middleware to a route in
express you give it by calling it here before the final function or like putting it here how do you do it
in trpc in your procedure you call dot use is locked in question is what does this look like
very similar to our middleware here in week eight which is it has access to context as well so first
## [53:00]
the context create context function gets called then your middleware gets called then your final
function gets called if the middleware says it should be called gets access to the context if user
doesn't exist throws a new error which means it stops right here the control stops right here and
then if the user does exist you can either simply call ctx dot next that also works or you can do some
extra things for example oh let me get all the information for this for this user from the database and
you can put that in the context as well if you do let's if you don't want to complete it feel free
to just call ops dot next and you're good to go which is similar to us calling next here in index.ts
## [53:30]
oh sorry middleware slash index.ts we did our verification and simply called next in trpc the
verification and extracting the user id is done in context the blocking is done here in uh middlewares
we have written one middleware we can also write another middleware that let's say only let's admins
getting so what will that do that will first get the user id check these ideas if it doesn't just throw
then hit the database get back whether or not this user is the admin let's say there's an admin table
where we store their their details and only if the user dot admin will it call ops dot next else what
## [54:00]
will it do it will whatever throw anywhere so that's what a middleware is and that is what uh how
it's different from context which is a middleware blocks the request a context number blocks the request you
can do authorization by having authorization here in the final resolver or what is good practice define this
resolution logic separately and then simply uses middleware everywhere for example here we use
in the true to get function we will what other endpoint do you think requires this the me endpoint
me endpoint only works for someone who's logged in if they're not logged in they don't need the
slash me endpoint so this is the other endpoint where we sort of call dot use is looking and things
are good all right is this thing clear can we proceed to react
## [54:30]
84 which is good one percent less than i was hoping for open chat for like just one minute quickly tell
me what's uh oh dot next ctx user someone said okay what had you done before which is this and the
answer is these middlewares are sort of they let you you extracted the user details there if you want to
put more things in the context you can here if i do call this and if i go which means i say by options
## [55:00]
have the existing context plus add this user context there so you have slightly more context or things
to work with than you originally got from the create context function if if you do do this that i have
the thing that i've done here you will have access to this user variable where in all your final
routes so if i go to my final route i can actually do ops dot ctx dot user as you can see the property
user does exist and it is of any type and the reason for that is this sort of has an any type if find
one function gave me good types which prisma does then this user variable over here also would have the right
types and you you can basically decorate your context with more data and if you're calling if you have
## [55:30]
like is logged in as the middleware here you will also get the right types ops dot context dot you
will have access to the user argument here uh the more you decorate this context here the more access
you'll have that so every middleware can put more data in the context if need be you might say okay
then what is the need of create context function why can't we do everything in the middleware i would
say yes you're right um i guess the big reason is if you're defining three different middlewares all
those middlewares have access to the user id variable if you define the user id variable in the
create context function rather than having various middlewares right so this is how you define a
## [56:00]
middleware if you look at just the logic very similar to the middlewares in express um only in express
we used to do the logic to verify the token right now we're doing the verification logic where in um
in the create context function and here we simply do uh the checking to have whether or not the user id
exists if it does not we block else we let through that's the high level let's proceed a little
one second please
okay cool so let's do the react bit and then happy to take questions let's at least try to complete
## [56:30]
react and then most probably feel like next might be an offline video you have your server you can
create a client file you get very nice types and you can do whatever user dot login i can do me i can
do sign up i can do if i do sign up dot mutate and call this function this will actually send the request
this is something we did yesterday if i do a let me just do a hard reset to revert all the changes if i do a
tsc-b if i start the server locally oh this starts the server locally if i also start the client locally
which is node this client index.js it will send the request and now it gets an error because a user
## [57:00]
with this entry already exists in the database i'm assuming so if i call this if i do tsc-b again
and call this again this will get an error unauthorized let's see the sign up function
third many bounty holder bounty 40 50 bounty i'm sure i'm missing something very obvious here
so can you guys tell me what i am missing if you guys already know in the chat
why is the client not able to hit authorization bearer one ah you are right most probably
## [57:30]
uh let's see so have the hard coded header here
probably not but but let's see let's build it again and let's send the request on the client again
yeah that's that's not it uh how do i get this oh sorry i removed it from the wrong file is it
no it's a right file uh any other suggestions as to what might be wrong here does it run for you guys
locally i'm assuming not chat is open if anyone can figure this out which is
no i don't think that's it rerun the server
## [58:00]
i did run the server let's run the client again
save all files oh okay i think let me remove everything let me do a git reset dash dash hard
let me remove list let me do a slash b again server
client nope i do see a jwt being logged somehow week 14 week 14 does it run on your is anyone else
## [58:30]
coding along uh i don't think experimental is it no no don't worry about that warning where does this
jwd log come from uh i got a 401 it could be that the database is down uh that is most probably my uh
guess at this moment okay if you go to index.ts this mongodb database might be down you have to
send a token for to do create oh am i calling to do create no i'm calling oh sorry you might have done
## [59:00]
it uh yeah i think so i just wanted to show this the other one won't work because the
we're not sending any right jwts so yeah it was just that the error was in this line and not in
this line and kalyan i think most of you won the bounty let's see yeah so that was it congratulations
clan um thank you so uh this is how you can call functions in this modejs client that we have written
uh again you can call the other function as well this was throwing another because there is no right
jwt here this is incorrect jwt so it is supposed to throw an error right it's supposed to throw a
401 because the jwt here is incorrect um and this one does not throw an error because this does not
## [59:30]
require a jwt to be there but this one the control finally reaches the is logged in middleware and that
girl turns throws an error which is why sort of uh this thing was failing this thing works but the thing i
want to tell was and this is how you create a client you get very nice types so on and so forth this
is what trpc gives you question is how do you integrate it with react so let's understand that
next um yeah i think you guys have cloned locally and if you have please run it locally as well um
so next steps are react um the way to add react to such a project now is number one initialize
the react project so all i did was i called whatever uh read npm create read at least press enter
## [60:00]
and then went through the whole flow selected react typescript all that jazz and then i had an empty react
project cloned here again this might be a little weird and this gets slightly easier or like cleaner
when you move to a monorepo but at the top we have a package or json which sort of governs the client
folder and the server folder more importantly just the server folder and here inside this we have a react
which has its own package.json so we have like a package inside the package which is a little weird
and it doesn't happen when you have a monorepo will happen right now uh does not happen in next
because next has all the back end and the front end here but for react the back end is outside right
## [60:30]
now and the front end is in this react folder all right now if you want this to work you have to make sure your
type script compiler does not compile the react folder for which you have to go to tsconfig.json
and exclude react and if you later you do next exclude this as well else when you run tsc-b it will
try to compile everything in the react folder and that sort of requires some extra plugins it will
not work with this very basic tsconfig.json which is why i simply excluded react if i let it react
be you can also like have them side by side uh in the end react needs to import the type that
the server exports which is why they need to be close by but they don't have to decide one
inside the other they can be side by side as well for now i just kept one inside the other all right
## [61:00]
what step two update tsconfig to exclude react folder then add dependencies so from here again
i went to the trpc docs and i went to client usage and here the first thing it said is react query
integration so first question is what why react query integration why not react integration the answer
is okay the library that these guys have created the trpc folks have created that let you do basically this
thing this is how we were using the client in a basic node.js backend which is like at trp slash land
## [61:30]
to do the same thing in react and get very nice what are called hooks for your data they use another
library called react query so react query is a very popular library that lets you basically fetch data
from the backend and get that data in very nice hooks what does that mean do you guys remember this
library i told you about swr what does it say react hooks for data fetching what does this mean this is a
library similar to react query what do both of these libraries let you do they let you do one thing okay
how have we been fetching data until now if i go to a react component the way we used to fetch data
## [62:00]
until now was function app let's say we used to write whatever const data comma set data equal to use
state null undefined whatever then we had an effect here which would call the fetch and then whenever you
got the data you would finally call set data with the response from the fetch or the axios do we
remember this how we used to fetch data using a use effect and store it in this data variable this
weird way for us to fetch data and put it here uh whenever we were written front ends until now for
## [62:30]
a to do application course in the application do we understand this part all right great what these
guys said was both use swr and react query this is very ugly simply do this use swr localhost colon 3000
slash whatever to do and then simply use this data so something like this let data equal to use swr
the endpoint you want to hit that gives you the data and i will give you access to the data here
you don't have to do the whole use the use effect and do this the problem is of course this data is
sort of uh asynchronous doesn't come immediately so it usually gives you access to two things here
## [63:00]
if a loading variable if data.loading then you can return whatever div loading or a spinner or
loading dot dot and then if the data.loading is not to then you get access to the actual data from
this endpoint in a this might be weird data or data variable i would rather call this like to do's so
if to do's dot loading then return this else return this this is what as you can see use swr which is
react hooks what is a hook this is a hook use state is a hook use effect is a hook react hooks for data
fetching which means you can fetch your data give it the right where to fetch it from it will give you
a hook for that data and if you might remember we actually wrote a use to do's hook ourselves which
## [63:30]
had like whatever to do's comma set to do's equal to use state here and then had the use effect
and then used to return the tools if you remember this we've done this once although a lot of people
did not understand it just like we wrote a use to do's hook use swr gives you hooks that let you
fetch data so that you don't have to do that ugly logic of calling fetch similar to this is the react
query library which has to do almost the same thing which is get data in a very clean fashion it also
does a bunch of other things this will every five seconds refresh data this will anytime you change tab
## [64:00]
and come back to a tab it will resend the question in the background refresh the data so these do a
bunch of things um if there is the request fails it sends it again three times and only then does
it say that the request has failed otherwise to do short loading sort of keeps on loading until
it keeps on retrying your request so these libraries do a bunch of extra things that make
it very easy for you as the application developer to get access to your final data from these hooks from
a high level do we understand why react query was introduced why what use swr and what it lets you do
all right great on top of this these guys wrote trpc valley they said react integration trpc offers a
## [64:30]
first class integration with react what does first class integration mean it means we've written a
library you can use it as such under the hood this is a simply a wrap around the popular react query
library so they simply took that library wrote some logic on top of it and then now are able to give
you hooks similar to this so that your life is very easy you can simply call some hooks and get access to
your data all right let's see how it does that the trpc react query integration let's say this is your
index page or whatever your landing page your courses page what can you do you can say const whatever
query hello query to do square user query trpc dot wherever you're sort of uh functionalized in the
## [65:00]
router hierarchy trpc dot user dot sign up or trpc dot user dot me dot use query and passing your arguments
and you have access to hello query which has your data similarly for a mutation you get access to the
mutation like trpc dot whatever your mutation is in the hierarchy dot use mutation and then you can
call goodbye mutation dot mutate and when you call this it actually updates the data
is this part clear how given trpc and given your trpc file we'll see how the file is created but
given this file how you can simply call this and have access to the data here in a hook rather than
## [65:30]
you getting data similar to this and then calling use effect and then storing the data in react query
rather than doing all of that it's sort of cool you have access to this data via a hook is this part
clear how you can fetch the data if it is then we can look at the to-do application that i've created
this part is a little weird i agree let's let's look at how i've created a to-do application and
then hopefully this might be a little more clear it might not be let's do that and then we can come
back to this file let's look at the react code go to the slides you also have to enable course for
## [66:00]
this to work because your react will run on one port your back end will run on another port the way to
enable course is basically mentioned here and it's very straightforward it is similar to how we did it in
express which is you go course is always enabled on the back end so if you go to your back end code
which is server slash index.ts you will see i import course here this is the same course library and in
my final this thing the server function i call middleware course this middleware is not similar
to the other middleware we've created for procedures this is a global high level middleware that we
create on the server in next.js it will be slightly different how you added in aws lambda it will be
different in case of the standalone adapter this is how you add the course middleware why do we need it
## [66:30]
because back end and front end are running on different ports and by default course is not enabled on
trpc all right after you've done this high level overview of react query we've done that so let's go
to how you integrate an existing trpc backend to react the answer is you go to the react code
other than the app.tsx file let's look at the app.tsx file let me know this thing that i added
should be another you add first thing you do is you add a utils/trpc.ts file you can add it wherever
you don't have to add it to utils.trpc what does this do it gets access to the type from this server
## [67:00]
again if you remember from yesterday this is the most important type that it exports this is how
our vanilla front end that we wrote here also imports this and this is how it gets the right type
here when i type dot user dot it gives me login me and sign up how does it know okay login me and
sign up are three keys here from this type because this type is inferred from this app router so this
is always used in any client that you introduce now we're introducing a react client now go back to
react slash utils slash trpc.ts it gets access to that app router and simply exports a variable called
trpc which is create trpc react and passes app out as a generic this part is similar to
## [67:30]
this part only we haven't yet mentioned this url and everything which we mentioned where in app.tsx
so if you go to app.tsx you will see at the very top we add another thing so we have two things but
let's not look at them here let's look at them in the trpc docs when you go to react query integration
so i'm a new developer i have a react app i have a trpc backend i want to include my trpc backend in
my react application what will i do i will come to this page what does it say that this is the usage
for it but let's ignore that let's look at how you set this up so if you click on react query integration
## [68:00]
and setup it will give you all the steps to do it what is step one import all of these libraries so
do an npm install of all of these libraries in your react application i've already done it if you have a
fresh vanilla react application let's create a fresh vanilla application so i can show you each and every
step maybe that makes things slightly easier so let me do a wheat npm create wheat at latest let's call it
react 2 let's call it in the react framework in typescript let me go here and let me npm install
all the libraries it has asked us to along with like whatever the default library is here
## [68:30]
everything is installed next thing it says import your app router where in the utils/trpc.ts file so
that's how i got this code in my react 2 folder i create a new utils folder
and in my utils folder i create a trpc.ts file and i paste this these three lines i have to make sure
app router comes from the right folder which in my case is dot dot slash dot dot dot slash dot dot slash
dot dot slash no yeah this looks right three dots and then server which is this trpc server file
## [69:00]
this still gives me an error did i not install oh sorry i did not install all the right dependencies
in the right folder i have to go to the react 2 folder and then install all the right dependencies
once that succeeds this error should go away what is the next step it says add the trpc provider so this
is an important thing you need to understand what does adding a provider mean if you remember the
context class we did a few weeks ago you can create these things called contexts in react which let
you propagate data through components without prop drilling which means you don't have to pass a prop
explicitly to components any prop that's present in some high level context every child component or
## [69:30]
grandchild or grand grandchild will have access to it whenever you introduce these new libraries a lot
of libraries will want you to just like recoil if you might remember at the very top we used to do recoil
root similarly both trpc and this client query client provider which comes from where which comes from
the react query need to wrap your application similar to recoil root which is why which is what this
file sort of suggests okay so whenever you're creating your original comparable react file do two
things add the trpc provider add the query client provider similar to how we used to add recoil root
## [70:00]
when we added recoil as our state management library only all the components that are defined here
would have access to recoil similarly only the components that are defined here will have access to
these hooks that we want to use eventually that's why this is step three in your app you replace
everything with this what extra does it do it gets creates a client create a client function
which is nothing but a new query client it happens inside a used state but it has to make sure there
are re-renders you don't recreate this query client you don't understand this free to ignore
and same thing for trpc client we create a trpc client which actually points to the right url
this is where my backend is hosted and in case you need to send headers which we will need to
## [70:30]
because we're creating a to-do application pass the headers here this headers part and this url part is the same as
in our vanilla client this url this headers part the syntax is slightly different but these lines
this is what they do which is they get give the trpc url uh backend server url and this the set of
headers which in our case will be the local storage token and put them in every request that's going out
is let me just copy this part and let me paste this in react to slash app.tsx now this returns for app by default
which is why when i put it here i'm also going to export it by default everything else is the same
## [71:00]
let me remove this get auth cookie this will actually be something like this bearer space
local storage dot get item token hopefully this part is clear because that is where we'll be
finally storing our jwd
and hopefully everything else seems clear now let me just type hi there here i'm not yet used any hooks
i'm not yet connected to the trpc backend i've only done the steps that they've asked me to do until now
is this part clear how you start to integrate react to your application
i've just followed the docs nothing too fancy hopefully all right great next step is how you
## [71:30]
actually add components and find the data from your backend let's say i want to create a new component
called todos or signup i define a signup component here again i can define it in different file if
need be i'm defining it in the same one let's say this returns whatever div signup all right looks
decent if i run yarn dev here what will i see i will simply see a signup yeah i see signup here it's
a little because of the default style but all i see is a signup texture if i add something here i see the
extra thing here question is how do i mutate data how do i get data and the answer next is
## [72:00]
again i will go through the docs and what do they say okay now i can simply use whatever queries i
want i can simply get whatever mutations i want so let me copy these two things paste them here and
see how we can use it const user query equal to trpc dot what's the key user dot what me dot use query
doesn't need to send anything in this thing will return me the response from the me endpoint like the
me function and let's say i want to create a to do so to do create will be trpc dot again excuse me full
## [72:30]
auto completion here which is sort of their pitch use mutation this is how we can get access to this
query and this mutation how do i use this it's fairly straightforward the user query you can get
access to once you take your user query dot data dot whatever email is the thing that it returns right
now but if you return first name last name whatever this is how you get access to it however this there is some
error data is possibly undefined so data may or may not exist if this endpoint fails then data will not
return anything which is why i said data may or may not exist so question mark dot basically means
it's called optional chaining if it doesn't if it does exist find the email if it doesn't exist
## [73:00]
then return undefined you can also simply do uh let if user query dot data only then do let email equal to
whatever and then you won't get the except like this is how i can access data from the me endpoint
and to create something i can simply call whatever uh button on uh create to do of course there'll be
input boxes above on click equal to to do create dot mutate and then pass the right arguments here which
will be like the title description that's it all right so this is how you call mutations and get queries
## [73:30]
from the back end there's some extra things that we need to discuss but at a high level this is how
you can get access to like interact with your back end why is this cool this is cool because you simply
have to call erpc.user.me.usequery rather than going all the if you were using http server you have
to do a fetch all that jazz here you don't have to do that and erpc gives you like very nice hooks on
the front end you can simply use and create a to-do application of your own how clear is this good
enough bad enough how are we doing it's clear oh wow pretty good okay cool so in that case all you have
## [74:00]
to do is look at the to-do application next i created a very basic to-do application um one
thing you should know is okay uh react query resends requests if they fail um and you can disable
this behavior by doing this thing when i created the query client from react query so this is my
original react application which has my to-do application code you can pass an option here that says
refetch on window focus falls um what this will do is what trpc does is if i ever go back to
a window uh let's say i was here i came back here it resends all the requests i have disabled this
## [74:30]
feature why because the database that we're using is very slow it's the cloud database that i've created
and a bunch of people put data there so it's very slow right now so and what trpc or sorry use query
does is or react does is if the first time the request fails it sends it again if second time it
it sends it again if i go and come here it sends it again and i wanted to disable this behavior
otherwise you will see like loading here for a really long time that's the only reason i are in this part
if you did not get it it's fine if you have a good database it wouldn't even matter all right let's look at the
code top level app has that trpc client creation one thing you'll notice is it is present it points
to what localhost:3000 which is our backend where i'm running my trpc backend uh this server right
## [75:00]
here headers it gets it from local source and then does the provider one provider two index page what
does the index page look like it says user query gets trpc.user.me.use query to do mutate it lets you
mutate a to do query that lets you get all the to-dos from the backend iske baad there is one sort of new
concept which is use swr react query all these libraries as i said these won't immediately return
so they give you access to a dot loading dot is loading key basically means can this data still
coming from the backend an equivalent of this in the fetch world would be if you had an index page
## [75:30]
const data comma set data equal to whatever use date mtra let's call it to-dos
if you had a simple express backend and you were not using any of these fancy libraries
this is how we did things right await axios dot get whatever let response equal to this and then we
did set to-dos response this takes some time this request takes some time to proceed if await works
here it does not but if it did this request takes some time you can't put await at inside a use effect
you have to create any sync function and call it i've discussed this before but assume it did during
## [76:00]
that time that the backend request is succeeding you want to show like a loader or you want to show loading
the way to achieve that is you add another hook another state variable here called do loading
and you do something like this initially loading is true and then whenever this succeeds we make
loading as false and here we put a check if loading is true then we return a loading or a spinner on
our website or whatever else we return our actual sort of iterate over all the tools and tender them
so this is how we did it or how i would create something like this when the data is getting fetched
the user sees a loading loader and when it gets fetched they see the to-do equivalent of this in
## [76:30]
use swr or the react query library that we're using is yeah this will give you a is loading key
when that is true it means load data is being loaded so just show to your user loading whenever
the me endpoint is giving back you giving you back data why do you need this endpoint you need this
because you want to show the app bar pay logout buttons on the top right you want to understand
whether or not take the person to the sign up page so you need this to succeed only then do you want
to render something during that time you show a loader similarly when you're getting to-do's from the
backend you can be like uh sorry you can actually check that you probably don't need to check
to-do's because to-do's only exist for us if the person is logged in this you definitely need to check and like
show a loader on the screen when the user is loading user query dot is error this means if
## [77:00]
this query failed when will this query fail this query will fail in the backend else you are not
logged in the main point expects you to be logged in we have a middleware that will throw an error
anytime uh the right jw does not reach the server if an error is thrown in this world a lot of bad
things would happen so usually you put this inside a try catch you put this inside a try catch yeah if
this request did fail then you either set to do's to whatever an empty array or usually what you do is
you set error and then you have a another variable here called error and if this request did fail for
## [77:30]
whatever reason you set error to be true and then after loading you have another check if is error then
you show to the user okay sorry an internal error appear or whatever okay you are not logged in or whatever
if this request fails you put it inside a try catch what is this try catch um basically if an error is thrown here
control reaches here a few of you might already know this very common concept across languages
if any error is thrown here then control will simply reach here and here you can say set error
to true which would mean this state variable becomes true and then this is what the user sees the
## [78:00]
equivalent of this in this library is user query if it's through an error then is error will be true
and you can show the user the signup page because you know okay the user has not sent the right
token so they need to see the see the signup page however if this does not fail which means it
succeeded correctly you get back the user's email you can simply render the user's email by userquery.data.email
and then you can also render all of their to-dos by to-doquery.data.whatever
you might ask why am i not doing if to-doquery.is error here the answer is if the user is not logged
in then both of these will fail so one check is good enough if the user is logged in then
none of these will fail so one check is all you need falling in love with me but one check is all
## [78:30]
you need now you don't need two checks and similarly uh if you get access to the data you can simply
do to-doquery.data.whatever and then userquery.data.whatever so is this part clear how you render this
let me actually just run this locally and show you what the to-do application looks like you have to
start the backend server as well and start the client and if i go here you see loading initially
you will see it takes a lot of time and that is because my mongodb server is sort of the common
server after so it's like very slow after it does succeed as you can see the user is not logged in
## [79:00]
right now the token they're sending is not correct so i get to the signup page i log this in i click
on signup and then the page refreshes because i reached the to-do page why does the page refresh
if you look at the signup route you will see uh i have two input boxes and then i call user signup
mutate.mutate where does user signup mutate come from here and this is slightly weird of a syntax you
don't do something like this let response equal to await user signup mutate.mutate what you do is
you call this and then when you have defined user signup mutate you pass in on success as a function
if this mutation did succeed ever this control gets logged and what do i do here i store the token in
## [79:30]
the local storage i also called window.location equal to slash which means i refresh the page
this page refreshes the next time the control reaches index page uh sorry index page you have
some right tokens in your local storage which is why this succeed this succeeds and you get back high
i see no email here which does not look right let's see network
i think we have another bounty at our hands unless i figure this out no i can't figure this out
## [80:00]
ah i figured it out unfortunately
uh so the issue was k uh what we're storing in the database is uh if you look at the signup route
what we're showing in the database is well username and password and what are we accessing here we are
accessing username here so what's the issue you guys will tell and win a 50 dollar bounty chat is open
the problem is let me just confirm i'm running the same code as you guys let me hard reset the project
## [80:30]
i'm running react yarn dev i'm running the tr pc backend server psc dash b and then oh make sure
let me just remove react 2
i think react 2 is the error but we'll see
node index.js refresh loading and then i see high even though i should see high email and i get like
an empty email back and i get another email in an array not no that is not it um i should basically get
high my email here i'm getting just high here if you look at the request trpc is not returning me but
## [81:00]
why it's the same code as on the website so it's the same code on as on here that i'm running locally
so you guys should probably see the same thing locally change username to email because so it's
username in the db i check that um because of slash in the server where is or slash what line number
we are not requesting email i think we are because of context or middleware or give me
concrete answer this is like an open source contribution set this up locally find the
same error like try to do it locally and then find an answer and give me i will increase the bounty
## [81:30]
hundred dollars 100 bounty but do it correctly uh no that is incorrect it does not reset the state
hundred dollar bounty what is the error okay i'll tell you what the error is um you have to tell me
the exact solution in a very long message don't write random things the problem is whatever is
the project i've posted here week 14 if i start the react front end if i start the trpc backend um what
happens is ideally i should see high space email here because i am getting access to email here i do a
## [82:00]
trpc.user.me.usequery but userquery.data.email does not exist even though this guy we look at it
gets response from the database and then returns an email here but i'm not getting it in the backend
it is stored as username but you are accessing as email in the client no it but i'm returning as
email here so response.user.response.email where here really i don't think that's it but let me try
because i'm storing it in the database as username
and so if i should oh wait yes username is right it should be username here it shouldn't be email
## [82:30]
because that's how i store it in the database
see this is how i show it in the database this is how i should access it here so think about it
there's like standard debugging techniques here right you have to put logs here and figure it out
maybe check the database you guys all have access to the database figure it out
someone read await in frontend give me like very detailed this line number changes why do you always
send tokens and sign up ideally it should always only be sent in logged in um we send token always uh
## [83:00]
and that happens in express well not exactly uh yeah we globally set a token and we send it when we're
using the appc um you should the user should not reach the sign up page at all if they're already
logged in they should not reach the signing page at all so they should never be able to hit the sign
up the sign endpoints current code is the same as on the web on the repo which is this thing right here
it's in 100x devs dash skideth slash week 14. so here is where the code is i think i'm running the
same code let me confirm this a third time hard reset let me also push in case i'm not do you guys
## [83:30]
also see the same thing locally or do you guys see something else is my setup here locally with
so i have the same code running um same thing locally right okay so everyone sees the same thing so it
shouldn't be too difficult to debug like standard things you have to do put log somewhere and debug it
we have await while our user is saving the database and then get it from database
asynchronous we have an abate await when we are we have an await while our user is saving in the
database that is correct and then get it from the database asynchronous javascript sorry i did not
understand um what you're saying okay only five more minutes and then i'll solve it myself so you
## [84:00]
guys have five minutes to fix it come on here is what i would do i would put log in user yours too
okay someone posted something very big this looks the same as the thing i had
this looks exactly the same oh someone said something which might be right i think in db
slash index dot tx line 17 db slash index dot tx line 17.
## [84:30]
ah you got it sir most probably parent got it uh let's see so this i wrote at the very last second
this should be dmongoose.model.user not although this might not be it because this only runs if you
hot reload this might not fix it this may fix it as well because this is something i wrote at the
very end before the class began so let's see if you're right oh the fuck oh sorry no folder dsc dash b
node this is back and started all right moment of truth nope did not fix it sir
## [85:00]
okay let me just pause that for a bit a few people have
well let's just look let me look at current's message line 17 oh shoot you're right
line 17. current is still right i am the one who messed up here let's do that one more time
actually this might be it this might be it
## [85:30]
unauthorized uh which basically means i should see a sign up page here all right
okay there you go congratulations column this is a change i made at the very end because next js
sort of campaigns unless you do this extra thing this was the original code and when i was making
that change um i had to do here even though it should be user so good one current would you like
to explain your debugging technique just post it in chat i wish i could bring you up here let me check
if i can actually but this is great um this is more or less what open source is only you don't see
## [86:00]
immediate motivation um you have to stick through it but it's just debugging a lot of these weird
issues that and helping the maintenance out for example can help me out today otherwise it would have
taken me some time and the class floor would have broken he helped me out he won hundred dollars that's
usually what happens in open so it's only it's like longer durations you have to do this repeatedly for
10 days i'll tell you a weird fact the day i got a call from like the backpack team is the day i
thought yeah because for 10 days i was contributing very aggressively and like not sleeping and i had a
full-time job i resigned from my job but i had like a notice period on 10 days may i was
contributing there basically not sleeping super sad and last day i was like and he's not reaching out
## [86:30]
so i'll stop now and that day only he stopped so it's not random you just have to stick to it and
you know keep doing things so congrats to then and yes this is your to do application code now if i
create a to do this button if you look at it the code if you cut it it sends uh the mutation to the
backend you can find the code in the magnet as you can see i can keep adding tools here your integration
is sort of complete that's the react integration next integration is slightly harder you have to
change the backend and the frontend both of things so that we will discuss in an offline video
probably if not then next week so that was it for the class and chat is open if any other questions
any other doubts oh sorry uh you have said the react okay so i did react okay so current how did he do
## [87:00]
it he did console.log user query equal to user query.data and saw to do there okay got it nice very nice
ad hoc debugging technique a few questions how to find organizations for gsocks should i always ask
someone to sign with the issue should i create ppr ask for questions you should ask for permission
as long as you're the first one to ask for permission they will give it to you someone else
comes they give it to the next person if they don't reply for two days after you've asked them
hey can i work on this issue then create a pull request so that's probably the easier way to do it
## [87:30]
web3 paid mandatory referral just like your ai friend um web3 paid referral web3 me korn hai i have
a friend he used to be a youtuber pehle i can ask if he's open to it change the user gsoc sorry in the
return promise part in middleware found this on stack of flow you're not handling asynchronous code
correctly the gwt verify method returns a promise if you don't pass in calling method out for the
return promise part in middleware on stack of flow you are not okay so it seems like
kgwt.verify from someone who posted here does return a promise so let's see visual studio code
oh sorry so someone said k we didn't have to promise jwt and it's automatically promissified
## [88:00]
so let's see const todo equal to await trpc.tudo.tudo create dot uh sorry where was it
verify let's see what does this verify function return void void void there are four implementation
of verify both all four of these return a void none of these return a promise uh are you sure that's
the case and then you point me to the exact stack overflow link chat is open again
is there no use of redux rtk what's rtk i redux toolkit okay uh it is used in none of the projects
## [88:30]
i've looked at like open source projects have it uh it does not mean it's not used it is used to be used
very popularly before it's not used as much uh today uh but it's still still fairly popular sometimes
you might get a client who wants you to build it in redux i'm not able to understand anything so an srinam
um did you get to the class yesterday that's sort of important for the sort of prequel for this class
uh uh and yeah if not then you probably have to a lot of catch up to do it if 85 90 of the class
understands then maybe you've not uh you know done all the existing classes before so maybe do that
first okay stack overflow code let's see the link copies what is the use case of callback function in
## [89:00]
use state uh callback function in use state i think you're asking can you give me an example manraj um
that's a little vague of a statement and give me an example of a callback function in use state
stack overflow so these guys are using a different library this is jwksrsa we are using json web
tokens this one might return a promissified response ours does not so that's the difference
you have set the react query to not send request again and again is loading becomes true it won't
show loading forever same for error how does the re-render happen in this case you have said so i've set
## [89:30]
it to not send request again and again not exactly i've said okay what react query does is if i'm on
this page then i go to this page then i come back to this page it will resend all the hooks request and
refresh the data if the data might have changed on the back end i told it specifically don't do this part
i did not tell it to not get data as new components get rendered i simply said don't keep refreshing
data whenever the focus comes back to the window and the reason for that was that database is very
slow and that request sort of uh was taking a lot and then you were seeing loading for a really long
time that was the reason i wanted to sort of not refresh data from the back end all right but next
middleware's can't response is built it is but next middleware's can't response is built on edge
## [90:00]
runtime so how is middleware blocking it can you elaborate um oh callbacks so yeah you can just send a
function in the u state uh whenever you're trying to create the state and whatever this function
returns is what will be set as the first argument to trpc so if you have rather than doing
uh where do you see it let's see
this is the same as doing most probably unless i'm missing something obvious here
## [90:30]
this unless there's some thing i'm missing here and there's these are not the same
uh why would you use this i don't know there's probably there's probably a good reason for it
because i don't know if i'm being honest there's probably a good reason to do this versus doing
this which i'm not sure of but that's a good question if you know the answer let me know google
google put it here why don't you teach up three because let's let's focus on the small things first
and then we always do that uh i'll ask that guy and i'll let you know the assignment for this week
## [91:00]
yes um course selling application in trpc using nextjs so without me telling how to integrate next
chess i would strongly urge you to try it yourself and do an xjs application you can also do kudu
application that works as well if you can do next yes even if you can add authentication uh in next
years using next auth and still use the rpc that's the best thing that we that would be sort of hard
assignment um if this was a hard week the good thing is if you squeeze hard it isn't used very often
um trpc is only used like not used very commonly basically so that's the good thing uh the bad thing
is yes this was a hard class but uh this was like very niche project like only cal.com uses it but
## [91:30]
it does not use it the new project i found it don't use it backpack does not use it so it's not used very
often all right i'm going to pause with that how's the self project idea did not get that
question how do you use next google provider for sign up um have i covered this yeah we've covered this
in the next auth.js class i think i think i've got this next auth.js if not tell me but i think
doing next auth.js i may not have um but it's very simple if you know basic next auth.js using
email and password you have to get the right sort of credentials from google and then you can do
login with google if i've not covered it i'm happy to cry i think i've got that that could be wrong
difference between nft token and web3 they're like significant right the three is a field it's like
## [92:00]
the difference between full stack development and uh middlewares so nft token what specifically is
okay it's like a standard in web3 that you've got to do something which is like have a
a non-fungible token or what does not mean something in the second part of the web3 series it'll come like how you create an
token how's it different from normal token i'll be like the like significantly different things
threads clone with chat gpt plugin uh how exactly does threads and chat gpt sort of
uh like good idea sound like a decent idea uh people are willing to pay you should think
i think will people are willing to pay you you should i think i will i think okay you're saying
## [92:30]
people are willing to pay you for a web3 class so you should have okay so you're meant to understand
it's good if you know it but even if you don't know it it's still fine because it's a very niche technology
it's sort of hard to understand everything all right take care guys uh and i was talking about
difference between logging and signing up right thank you everyone uh i'll see you guys tomorrow
## [93:00]
yeah do it again you look at the docs 50p is pretty good because tfc is hard right right see you guys
see you guys tomorrow tomorrow tomorrow tomorrow tomorrow next week all right
you
