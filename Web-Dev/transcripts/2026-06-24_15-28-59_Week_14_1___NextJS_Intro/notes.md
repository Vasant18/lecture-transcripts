# Week 14.1 | NextJS Intro

## [00:00]
and of course if during the class connection goes down something bad happens just spam Q&A and I'll
try to look at it or like raise your hand with it aggressively and then I'll know that something's
wrong but hopefully should be fine we're in a better setup today good internet connection all
that jazz all right 7:03 so let's breathe for 30 more seconds and then we will start
would urge you to go to project.hundex.com/ I'll just open the nextjs track or go to /tracks/nextjs-1
## [00:30]
and that should open the track for today these are the slides for today this is where we'll follow
along if you feel like we're going slow feel free to jump ahead the goal is to well try to finish as
much of this as we can I'm unsure this is a little too much this is just front end of next um it could
be a lot to cover in two hours so we will see the things we're not able to cover today we'll cover
tomorrow and then if we're able to cover everything today then tomorrow we'll cover the server side
aspects of nextjs all right um 7:04 so I think we can begin welcome welcome welcome everyone especially
the new folks from zero to sorry from one to hundred uh today's class is going to be on nextjs uh nextjs
## [01:00]
is a front-end framework that's suddenly popped not suddenly popped up has been popping off for a
while now the market leader for a few reasons number one Vercel owns it number two provides you a few
things that react wasn't able to provide for the longest time the react project was started at
facebook it had a few inconsistencies nextjs came into the picture solved those inconsistencies
moved very fast created a company around it called Vercel and now a lot of the react team has moved to
Vercel so you know they're sort of leading the charts on front-end frameworks which is why good thing to
know another reason it's good to know is a lot of projects we will see open source projects are being
built in next and generally if you want to build your project if the industry is building using this
you should be using this will this change in the future probably every two years front-end frameworks
## [01:30]
change but the thing about Vercel is they move really fast they're very aggressive and hence I feel
this will be the popular front-end framework for a while prerequisite for today's class is you need to
understand react nothing more if you don't understand react this class is going to be very difficult so
make sure you understand the basics of react and create components and yeah that's it basics of
front-end front-end understanding what a website is html says javascript all that jazz if you understand that
you're good to go you don't understand that yet maybe top of this class will become very difficult
very quickly let's kick things off by introducing next.js what is this framework why it's so popular
next.js was a framework that was introduced because of some minor inconveniences in react it's not like
## [02:00]
you cannot create websites in react you can create the most beautiful websites in react but react has
inconsistencies some minor inconveniences to name a few in a react project you have to separately
maintain the back-end and your front-end your back-end is not part of your front-end code react is only
used to create the front-end and back-end is written usually in express however you want to write your back-end doesn't matter
oh ok no it's happening so when you're in a react project your react project exists separately your
back-end project exists separately this is written usually in node.js you can write it in golang you
can write it in rust but the front-end is written in react which eventually gets compiled down to
## [02:30]
html css js which is what your project serves this is a brief distinction between react and your
back-end code they always live separately either in different repositories or even if they're in the same
repository they're present in different folders they're deployed independently react does not
provide out of the box routing you have to use react router dom if you've gone through the routing
class in react you might remember that you had to import a library called react router dom and then
actually do routing react this is not a very big inconvenience uh it's a very simple library to bring
into your codebase but next.js provides you this out of the box you don't need any external library to do
## [03:00]
routing what is routing having various pages on your website for example this website has a
slash tracks slash next.js slash next one page front-end applications have multiple pages react
does not provide this thing routing out of the box next.js does react is not seo optimized this is
one of the biggest reason next.js came and the biggest problem with react was it's gotten better
over time but when it was introduced was okay whoever would build a react website their website wouldn't
get seo picked up by seo google would not recognize their website google wasn't able to rank their
website very well we'll see why that happens with time the crawlers of google have become much
## [03:30]
better so it's not as big a problem today but initially if you created a react website google would not
remember google would not know you google would not rank you on their page because of how react works
and lastly there's something called the waterfall problem which is also we'll discuss something we'll
discuss very soon so these are the four reasons there are many more of why you should use next.js um
let's discuss point three and point four in a little more detail all right let's move to the second
slide seo optimization let's understand what this is there's a lot of text here ignore that for a bit
do you have you ever figured or like thought of how google works like how does google rank pages how what
happens when you actually go to google and search something how does it find the top 10 results of that
## [04:00]
thing and the answer is google has crawlers all around the world that are constantly running they
are constantly crawling the web if this is the world map they have a bunch of machines everywhere that
are hitting websites and more websites and more websites and you know trying to figure out what
they do so that is how a crawler of google works they are constantly hitting websites and trying to
understand what is this website doing and then ranking them based on relevance the problem with a
react application is okay let's say this is your you know cdn if you've gone to the cdn class the place
where your react website is being served from and this is the crawler of google the crawler will go to
## [04:30]
the website probably will hit let's say https colon slash slash app dot 100x devs dot com it will figure
out there is a website that exists like this it will try to visit that website and it will get back
something from the cdn or wherever this website is served whatever it gets back which is what html files
css files and js files it needs to figure out based on this html okay what exactly does this website do
so if the html it is getting back if it has things like course because this is my own website that you
know has the course over there 100x devs full stack if the html has things like these in there then the
## [05:00]
crawler will be able to figure out yeah this is a core selling website called 100x devs so whenever
someone searches 100x devs on google it will understand this is a core selling website 100x devs
let me point the person to this specific link but what if the initial html doesn't contain any of this
what if the initial html has no reference to 100x devs no reference to course no reference to full stack
then it will not be able to figure out very well this is a course selling application of course the
javascript can eventually run and put things on the dom but crawlers aren't really browsers when
you're crawling the web you aren't really rendering the thing you aren't really running the javascript
## [05:30]
today crawlers have become much smarter and they do run the javascript but initially or even today
they're not really you know waiting for the whole website to render and you know then actually trying
to figure out what the website is they just hit the website get back the html and try to figure out
oh okay this is a course selling application and react doesn't give you all the content in the initial html file
let's see that very soon but how do crawlers work if there are a bunch of crawlers all around the world
and whenever they hit your react server they get back some content they try to figure out what this
website is and when you visit a react application for example here is a react application that we
## [06:00]
built last week a blogging application if you look at its sign up page it clearly has a lot of text it is
seo optimized it has some text that says the customer support received yada yada ideally when a crawler
hits this website it should figure out this is some customer related website but if i click on inspect
and refresh this page and look at the html that comes back the very first html that comes back it has no
reference to this code this code does not exist anywhere eventually this this code gets put in
this root content which is how react works if you might remember the way we wrote react projects was
we had a top level html file like this and then we wrote code in a bunch of bunch of jsx files
## [06:30]
all that code is in this second file index.js but the html file has nothing it only has the
titles that will be the title here is has no reference to a blogging website it's a random title even if it
was a good title a lot of text on the website is not present in the initial html so the way react is
written unfortunately you don't get back all the contents immediately you of course eventually
get back the javascript which updates the dom and then you see all of this content on the screen
so eventually it becomes seo optimized but you know the initial render doesn't give you the initial
html doesn't give you a lot of this content which is why react isn't seo optimized um and that's one
## [07:00]
of the problems that nextjs tried to fix all you know what not right does fix what was the second
problem that nextjs react has and nextjs solves this is called the waterfalling problem this also you
will hear very popularly even outside react okay what is waterfalling and when does it happen in a
front-end project let's say you're building a blogging website in react what steps do you think
the request cycle takes let's say you're building a website like this which is again something we
built last week a medium website when you visit this page what all requests do you think go out
if i go to here slash blogs and the backing is down right now oh it is up so what all requests do you
think go out when i go to this page slash blogs number one a request goes out that says please
## [07:30]
give me the html file here and it gets back gets back the html that's the first request that goes out
if i right click here sorry about that click on inspect and open the network tab refresh the
first request goes to slash blogs which gets me the html and then in the html since there is a
reference to a javascript file the second request goes out to get the javascript files after the
javascript file comes we send a back-end api call to the back-end route which in this case is you know
week3offline.kiratechnologies.worker.app/api/v1/blog it gives us the actual blogs
## [08:00]
and then we put them on the screen can you see so many steps happening one after the other there are first this
happens then this happens and then this happens they don't happen parallely they happen one after
the other they waterfall because this depends on this this javascript depends on this blogs html page
if i had built this website right right now i don't have a bunch of routes on this website simply just
hits the blogs and gets back but in the real world you should also check when the user comes to this
website you should check if they're logged in and if they're not logged in you should send them back
to the signup page this is something we haven't added but you should ideally send the user back to the
## [08:30]
signup page if they're not logged in so the real request cycle looks like this first get index.html then since
index.html has a reference to script get script.js then the script actually runs this javascript
script actually runs then you send a request to the slash me endpoint just to check is the user logged
in get back their username maybe put their username here in the top right of the screen and then
if they're not logged in send them to the signup page if they are logged in is when you send the
request to get the blogs four things happening one after the other this is what's called
waterfalling okay you built a framework like react which is very cool but it's so slow it doesn't
feel like it's slow it feels like things are happening very snappily but if you look at it realistically
## [09:00]
first this takes 100 milliseconds 100 milliseconds 20 milliseconds 30 milliseconds one after the other
wouldn't it be nice if in a single request you got back everything you sent a request and in
the html itself you got back all the blogs right now what do you get in the html let's see it one
more time if i refresh this i see a bunch of html i don't see any of my blogs here these come
eventually through the javascript the initial html is completely empty which is why this is not
se optimized this also has the waterfalling problem of you know one request after another after another
what if you could do something like this you send the request and you get back the index.html that
## [09:30]
has all the blogs you do a bunch of things afterwards as well but the initial html that you get back
has all the blogs this is great because now if this was a crawler it can get back all the blogs if
this was a user in a single request they get everything they don't have to waterfall one after the
other this is what next just provides you these are just two important things that have covered that
next just provides you a bunch of other you know low hanging fruits but the biggest not the biggest
but a bunch of big things that it provides is it makes your project SEO optimized google can now
discover you and figure out your blogging website and it takes away the water falling problem so you
know you don't send four sequential requests you send a single request get back the response
## [10:00]
done with the first three slides quick recap next yes is a great project why for a few reasons do we
care not really when you're developer the only one you really care about is SEO optimized if you want
your website to be SEO optimized use next if not feel free to use react because next is expensive while
hosting but for example this website daily code is on uh next yes why because i want people to
let's say discover this on google.com i eventually want this website to be indexed on google which is why this is
the next if that was not the case i would probably write it in react all right now let's go through
some official offerings of next yes i've introduced next yes as you know a comparator that took away
all the problems from react but they also have some official no they did not come as a react comparator
## [10:30]
well they did but they have a bunch of you know their official offerings this is what we provide
let's go over them really quickly next yes provides you the following upsides over react number one
something called server side rendering this whole thing that i showed in the last slide right the
thing that happens in the end okay you send a request to index.html and you get back all the blogs
the fact that you're able to get back all the blogs means your server was able to render some jsx
whatever components you wrote they got rendered on the server and put in the html and it returned
back to you this is what server side rendering means but we'll see this more in the in the slides when
we reach like slide 14 or something api routes another big benefit of next.js is it's not just a
## [11:00]
front-end framework it is a full stack framework if you use next you don't need a separate express
application all the code you can store directly in um all the code you can store directly in a single
project since react that makes you maintain two separate projects next.js simply says grow single
code base in this single next.js code base you can have both your front-end code and you can have a
bunch of back-end routes i will handle everything so it's not a front-end framework per se anymore
it's a full stack framework file-based routing another downside i told of react was that you have to use
## [11:30]
react router dom next.js offers something called file-based routing we'll see what this is soon
bundle size optimization static side generation um bundle size optimization basically means they have
sort of owned how to make your bundle really small bundle means your html css and javascript code so
you know very compressed code reaches the end user you can do the same thing in react but you have to
put in a lot of that work or in our case we use vite very heavily right vite does a lot of that work
next.js does that out of the box something called static side generation that we'll eventually get to
feel free to take it as a password ssg and ssr server side rendering static side generation are two you know
popular concepts that next.js provides you we'll see what this is very soon this is a little bit
explained we'll explain it later later in the slides as well maintained by the virtual team very ambitious team
## [12:00]
have a lot of incentive vc funded independently does this versus react is just a side project for
facebook which is why you know this might have a lot of updates in the future that eases frontend
framework so go to bed to pick downsides cannot be distributed by a cdn if you have gone through the
well zero to one folks who've gone through the front end deployments in aws section deploying a react
project is very easy next project is very hard um because it uses something about server side
anything because it also has your back end code as i said it's a full stack framework so it's not as easy
as you know putting it on a cdn so deployment is hard deployment is also very expensive so these are
## [12:30]
downsides to keep in mind if you know just want a quick project for your client or yourself probably
don't use next it'll be hard to deploy and number two very expensive at scale very opinion
very opinion basically means you know they expect you to do things a certain way and it's very hard
for you to move back to react if you use next you can move sort of easily from react to next once you
move to next you will do a few things in your code base that will be make it very hard to move back to
react so they've built it in a way okay if one time you move to next you're probably sticking to next you can
never go back to another front-end framework all right let's kick things off let's write some code
let's bootstrap a simple next.js application by bootstrap i mean bring the code of a simple next.js
## [13:00]
application locally and then let's try to figure out what they're giving what are the routes what are
the files how does next let you create a front-end website so the first thing i'm going to do and
would urge you to do as well npx create next app at the rate of latest this will create a very simple
next.js application for you it will ask you for a few things i'm keeping them on screen so you can select
the same options if you want you can select other options as well but you know there are a few things that will
change if you select other options for example if you don't use tailwind then you'll have to do styling
your own way if you don't use this thing called the app router which as you can see is recommended
then again you won't be able to follow in the class basically so try to follow these steps i'm
## [13:30]
going to do the same and then let's create a fresh react next project
after you're done doing this open it in visual studio code as well let's take a good 30 second
## [14:00]
breather and do this and then we proceed
10 more seconds
## [14:30]
right hope that wasn't too difficult just running a command and you know getting the project locally
and opening it in visual studio code or whatever your id is you should have something like this if
you've opened it the right place um let's look at the folders a bit let's try to explore what all they
give a few things here are familiar a few things here are new let's try to understand all the files and
folders that come here the first file as always is i can just make sure everyone's on the up and up
shall i proceed are we good to go guys uh let me relaunch the poll here
oh
## [15:00]
70 percent let me wait i'm assuming it's just that you're not able to run the project locally
or is there something else
our statement will work we'll get there we'll see how to react um please share the snapshot of the chat
when in doubt session some independent questions is there anything specific that you guys are facing
issues with setting up the project locally wait okay i'll just wait i'll just wait you can wait
install steps it's on the slides we'll wait for two more minutes and then we'll proceed guys take a
breather there on the fifth slide here on projects.netx steps.com just go to the website
## [15:30]
go to uh the next js track here next js client site and then on slide five you'll find the command to run or you can just
copy the command as well and wait for another minute and a half and then we proceed
opening chat in case there's any questions specific to installation
## [16:00]
downloading the package still net is low all right we can wait it's fine we will anyways just go over
theory right now so it's fine if it takes you another 10 minutes
discord for one to hundred is on
harkiri.classes.co.in classes will be two hours i think you should have received a zoom invite i think so
that's probably why you're here does server-side entering not slow down overall performance
uh not really it requires a lot of compute that is the problem you have a lot of servers running but it
doesn't necessarily affect performance but it probably makes it better uh because you know people could
## [16:30]
be on bad browsers on cheap machines if you use a react project a lot of computation happens on their
cheap machines if you use next js a lot of this computation can happen on a very heavy aws server so
performance isn't really an issue all right one more minute guys
this is the command for the people who are still trying to figure it out
40 more seconds i'm sorry if i'm running like a clock on your head
## [17:00]
we'll not use mono repos with next just yet but like very soon um after we do next
next uses seo is the main reason for it too expensive no um so next does server-side
rendering is it but is why it becomes expensive because it requires you to have a server um versus
a website like react does not um that's what makes it expensive has nothing to do with seo
optimizations um and what is server-side rendering we'll see very soon when we reach some slide where
## [17:30]
i show you all the problems of react went away there i'll probably introduce it in a better fashion
as to what ssr is all right cool now if you're not able to bring the project locally in vs code
it's fine for the next 10 minutes we're just going through the folder structure um but if you were
that's great either way i'll have to proceed now because we're at 7:30 let's try to look at the
folder structure let's see all the files that it gave you the three important ones not really
important ones the three you know new files that you might see is tailwind.config.ts this is actually
not new if you've used tailwind in the past this is the same tailwind configuration files that comes
with it only it's already bootstrapped it already has the paths from which it should find your tailwind
## [18:00]
classes or like the places where it should look for tailwind classes it has some extra thing here
which we can remove also because we won't be using their default code so feel free to remove this if you
want to keep it you can keep it as well the important thing is when you bootstrap the project the config
already has okay my tailwind classes will either be present here or be present here all be present
here this basically means if you're writing any components any front-end code write it in either
the top level pages folder or the top level components folder which doesn't get exist we'll add them
and then all the top level app folder this also you can remove because we are now using the app router
we are not using the pages router if you remember in the initial questions it asked you something it
## [18:30]
said would you like to use the app router and we selected yes and hence all our code is in this app folder if you
selected the if you selected no over there then you would have needed this feel free to keep it feel free to remove it
you can basically create a very lean tailwind file if need be something like this or if you want to
keep a default one that's fine as well the other important file not important file put to no file
is this next config file which right now returns nothing but eventually when we will reach monorepos
we'll see why this becomes important in a few cases like transpiling but let's wait for when we reach
monorepos to understand how like what you can pass in here and how it changes your project for now
## [19:00]
your next.js config is completely empty does not return everything which means by default whatever next
just provides you we lose package.json has all of your all of your dependencies react react dom and next
harkirath why do we have react if we're using next next is a framework written on top of react next is
not a separate framework like view.js and hence if you're using next.js you have to use react as well
a bunch of dev dependencies because we're using typescript we're using tailwind you're having
we're using eslint what is eslint we can get to eventually just makes it very easy to structure your
project uh and you know get rid of what are called linting issues if you ignore for now this came
because we selected yes over here on eslint if you wouldn't have selected it it wouldn't have come and that's a brief
## [19:30]
of you know the important dependencies that come into your code base the third and the most important
place to look at is this app folder this is where you'll be spending 99 of your time this is where
you'll be writing all of your code there will be another folder right next to it called components
that we will introduce but most of the time will be present in this app folder this is where you
need to understand what the structure of this app folder needs to be what is this page.tsx that
it has what is this layout.tsx that it has i'm assuming global.css is a little self-explanatory
this has all of your default css but what is this layout.tsx what is this page.tsx why do they exist in
## [20:00]
this app folder is something we'll discuss next to recap after you bring a empty nexus project
locally it has a bunch of files the important ones the ones that we might tinker with in the future
package.json as we bring more dependencies probably not tilbit.config.js probably not
next.config.js we won't be touching them for a long time this is where we'll be spending most of
our time this is where you'll write components write your structure so let's focus on this app folder next
a few things you should do if you've cloned the project locally by now is remove everything in page.tsx and by
remove everything i mean i'll show what i mean but don't clear out the file the app slash page.tsx file
## [20:30]
has a bunch of code if i open app slash page.tsx it basically exports a component a home component
when i say clear it i mean just return an empty div from here and don't you know return all the default
code that they give you so i have a very basic application running right now by default next gives
you like a very fancy page to deal with but i would just urge you to clear it out completely and return
like a simple hello world from this component
something like this we'll wait for 10 seconds what do you have to do completely in page.tsx
## [21:00]
make this component very simple so we don't have any complications in our code base initially let's
have a simple website to begin with where is the website we will see very soon first let's bootstrap
the code and now make it very simple to understand so what do you have to do app slash page.tsx just
return a simple diff from this component this is a normal react component we've written many times
now that's step one five more seconds and then i'll proceed
the other thing you want to do is go to globals.css and remove everything other than these payment
uh imports at the top so remove everything like the default black color a bunch of other things it
## [21:30]
provides you by default very similar to the react project right if you remember when we created a react
project we cleared the app.tsx file we cleared the css file we're doing the same thing here eventually
i have a very basic global.css file have a very basic page.tsx file we'll understand what these do
very soon 15 more seconds
just relaunch the poll all right very good let's proceed
## [22:00]
moving on to the next slide understanding routing in next if you remember i told you routing in react was
not complicated but required a framework like react router dom this is how we did routing back in
react if you remember we added a browser router inside which we added routes and here we said the
sign up page please render the sign up component the slash sign in route please render the sign in
component and if there's a slash blog slash one or slash blog slash two please render the blog
component this is how we wrote react in fact this is actually the code for this website that we created in week
## [22:30]
13 so if i open this as you see if i go to the slash sign up page the sign up component gets rendered if
i go to the slash sign in page the sign in component gets rendered if i go to slash blog slash one there
is no blog with an id one but if there was one you would have seen it here that's how we did routing
in react not too difficult but you have to bring in another external dependency which is also fine
but next has its own opinion on how to do routing as i said next js is a highly opinionated framework
react router dom is one library to do routing you can find other libraries anyone can create a library
does not happen next next has an opinion you have to follow that opinion now this is how routing will
## [23:00]
happen in next let's see how you do routing next next has something called file based router this is
again a new concept you might have never heard of file based routing we'll see what that is very soon
but this has suddenly become a very popular way to create routes again what are routes slash blogs
slash sign up the current page you are in this thing is called route and the way to do routing in next is
using a file based router there is a detailed doc over here that introduces file based routing in next
if you want to go through it i've left links like these from time to time so you can go through them
and read through them these are the official docs but let's try to understand what this means what is
## [23:30]
file based routing this means that the way you create your files describes what renders on the route i
repeat what renders on slash sign up will be determined on what files you have created if you remember
we had the top level app folder and i said this this is where you'll spend most of your time so you can
actually create files here which will translate to routes i repeat as you create more and more
files and folders here they will translate to routes over here that's a high level but let's
understand what that means let's first try to run npm run dev locally so with me in the project
## [24:00]
whatever project you created go to the terminal of the project and run npm run dev if this fails for
you you might have to run npm install first but if it doesn't then run npm run dev or if you're
using yarn then run yarn run dev or if you're using different package manager doesn't matter
start the next test project locally what does dev mean it means development which basically means we're
running next.js locally for development purposes this isn't very optimized when it comes to the bundle
that you get if i open localhost:3000 now you will see a website here on your project as well on your
terminal as well when you're on npm run dev make sure you're in the right folder make sure you're not
in the root folder if you're new to terminals then you probably need to figure this out if you open this
## [24:30]
you should hopefully see hi there at the top left as you can see i see hi there in the top left of my
screen where does this hi there come from do you remember we added a hi there in page.tsx now you might have
added something else you might have forgotten to clear this file as well which means you might see a bunch of code here and that's
and that rendered here but if you do clear page.tsx if you just add hi there there that is what you will
see over there does that make sense akhiyat how did this thing get rendered on slash where is the routing
i'll show very soon try to go to a different route try to go to slash signup and it says this page
## [25:00]
cannot be found so it's not like you know this code or this component is getting rendered for every
route it is not like this code is getting rendered for every route it is only getting rendered for the
slash route or you know the root route which means if you add any different route after this signup
blogs it does not work why because we haven't yet added file based routes that is something we need to
introduce let's see why does hi there come why does this app slash page.tsx get surrendered when you go to
the slash route or more specifically let's do this run an experiment with me if you go to sign up you see
## [25:30]
nothing right create a folder in app i repeat create a folder in app and call it s-i-g-n-u-p call it signup
make sure the spellings are right go to your root level app folder and create a signup folder over there
i'm going to wait for seven seconds hopefully this isn't too difficult what am i saying in your
initial project just add a signup folder at the top inside app and then inside the signup folder
add another file called page.tsx what have i done created a signup folder inside which i added page.tsx
## [26:00]
and copy over the contents of this file the root page.tsx over here to quickly recap what did i do
i told you to create a signup folder inside which we create a page.tsx file and i said you could write
this code yourself or just copy it over for now if you want you can change this name to you know signup
or something else does not matter because i've written export default function which means the name does not
matter this function will get exported by default in fact i can also remove the name from here
does not matter by default this function will get exported from this file and maybe over here write
signup okay so in the signup slash page.tsx folder write signup in the global page.tsx in the root
## [26:30]
page.tsx write something like hi there if you want to change this to root route you can change that
right whatever you want here by the end you should have the original file you should have a signup slash
page.tsx which also exports a function which returns the signup make sure you save everything and now try
visiting the slash signup route i repeat let me open this on the right let me open the code
on the left sorry browser on the left if i now go to slash signup i see signup over here what did it
say before before it was saying if i go to random route it was saying this page could not be found
## [27:00]
what does it say now it says signup does it seem like you were able to do routing were we able to do
file based routing i created a folder inside which i created a file and react automatically created
routes form it figured out the root folder has signup which has this page which means on this signup
route this page needs to be rendered akir is this why on the slash route this page was rendered yes the
slash route is the root route it means nothing at at the end of the slash which means find the file
here if i write anything else over here asd asd next just will try to find a folder here and from that
## [27:30]
folder find the page.tsx inside and render that specific component do we understand file based routing
were we able to do this locally take 20 more seconds take a breather let me recap everything i did in the past
five minutes um i introduced file based routing i said react may sorry next you don't do things like
these you don't have a react router dom kind of a library next just gives you highly opinionated
file file based router which means if you want to let's add a sign up page and a sign in page like
we did for our blogging website our blogging website that we created last week had a sign up page and
a sign in page if you want to create something similar this is what your final folder structure will need
## [28:00]
to look like your final folder structure needs to have a sign in page sorry sign in folder which has a page.tsx
sign up folder which has a page.tsx and the global page.tsx and if you go to localhost.3000/signin
this is the component that renders this is the component that renders on the root folder this
is the component that renders do we understand this because if you understand this then it is a smoother
ride from here
pretty good 93% i think that's pretty good which means now can you do a simple assignment for me and add
## [28:30]
the sign in route as well i already added the sign up route can you add the sign in route really quickly
let me do that locally as well i'm just going to copy paste the folder and rename this to
sign in that's it now we have two routes a sign up route and a sign in route
believe it or not this is how routing is done in next year that looks very ugly i know but this
is how code is written if you go to our the code base of app.xf.com also you will see the source
folder has an app directory which has all of your routes the course is out the top level slash
now this has all your code this is a little complicated i'm just telling you this is how code is written
## [29:00]
unfortunately go to any next year's repository it will have an app folder inside which you have all of your
all right now we have a sign in route a sign up route and a page.tsx if you want to quickly make sure
back my machine stuff for a second um one second let me just make sure this is good just spam q a oh
let me do a poll guys sorry about that um are you good to go am i visible audible everything is cool
right so what i was saying was um every project will have file based routing like this so don't feel
like okay this is very ugly you don't know this probably isn't how it's done this is exactly how
it's done this app folder has all of your routes all right now we have a sign in route a sign up
## [29:30]
route and a page.tsx if you want to quickly make sure everything is on the up and up run it locally go to slash and you should see
the root route or whatever you put there go to sign up you should see sign up go to sign in you should
see sign cool very ugly website right now we will slowly prettify it but basic routing is setup we
understand how routing happens hakirath what if i want to add a page here slash sign in slash
sign in to let's say or what if i wanted this to be at slash auth slash sign in hakirath
then you just create two folders right you create first an auth folder inside which you create
a sign in folder inside which you add page.tsx so if you want your application to get deeper and deeper
## [30:00]
which is what everyone wants then you need to just add deeper routes which isn't too difficult we'll
see this very soon as well all right done with slide number six we understand routing cool next up
we need to understand um to prettify the sign page so you can prettify it yourself we don't have a lot
of time which is why i would urge you to just copy this code this is the code from week 13 it's basically
the code for this sort of pretty sign up component trimmed down a bit so feel free to replace your
signing folder with this or if you want to quickly write something you can but we don't have a lot of time
so i would urge you to just pop you over this component this component we wrote in yesterday's
## [30:30]
class of the offline video for this specific thing on the left so if you want your sign in page to look
a little pretty i would just copy this it still export default function it still returns a react
component but it returns a slightly prettier react component that gives you something like this like
a sign in page all right by the end you should see this on slash sign in if you have copied this
correctly if you want i mean do this because this will come later as well so don't skip this step
just copy this component and paste it in sign in slash page.tsx and then your sign in page should
become slightly prettier through tailwind classes if i save this and now open slash sign in you should
## [31:00]
see something like this there's not a lot of functionality doesn't do anything but a prettier
sign in page how does this work how are you able to create go to yesterday's class where we understood
all of these tailwind classes and how to you know create a sign in page like this all right for now
just simple html return if you think this is too much you can also just you know create your own
very quick sign in component put an input box here put another input box here and you're good to go
you don't have to necessarily build my page but i would urge you to you know just copy paste and have a
prettier page to be all right 15 more seconds and then we proceed make sure you see this on the
sign in page ignore the sign up page ignore the root page for now let's just focus on one page if
you understand this you'll be able to understand everything else so paste component in chat the link
## [31:30]
of the code so you should okay let me paste this in chat go to projects i've placed the exact slide
in the chat so you can copy it from there 10 more seconds and we'll proceed for the people who did not
have access to this but generally keep this handy projects.com all the code is here so it's easier to copy
five more seconds
all right server-side rendering what did i share initially with you initially i said okay my react
## [32:00]
is not optimized when it comes to server-side rendering this is the code that you would get
back at least the initial html that you get back is very minimal has nothing has no vajood of your
website doesn't say this is a blogging website doesn't say this is a sign up page simply says div id
equal to root and then eventually you put things here using react but not very optimized for server-side
rendering however if you go to slide 8 here what does it say it says let's try to explore the
response from the server on the slash sign up route or the slash sign in route doesn't matter
let's go here click on inspect click on network let me go to the sign in route
## [32:30]
let me open the initial html page and if i open this initial html page
and search for password notice i see password here i see username here i see all the text that you see over
here this global sign in this username this password comes in the initial html it does not come
eventually via a javascript file the initial html is very well populated as you can see it's a very big
html file and it has password the string password written here directly if i had a quote over here about
my website welcome to the blogging website called medium where we share a lot of blogs then the bot would
## [33:00]
understand this is a blogging website the bot would hit the specific url and figure out this is a blogging
website let me rank it on google the right way so that's the benefit of server side rendering this
is what server side rendering means okay the render what does rendering mean putting something on the
dom actually rendering something in html not exactly technically it means putting something on the
dom but what does server side rendering means it means why i created your html on the server itself
your server has username password input box all that html you get from the server the server is
generating your html file and giving it back to you you are not generating these dom elements on the
client and what is the benefit your crawler your google crawler will hit this specific sign
## [33:30]
page and be able to understand this says sign in over here this says username over here this is
probably the sign in page for medium and then when someone goes to medium sign up page it will
be able to figure out that i remember this medium sign pages right there and it will be able to
take the user here so do we understand server side rendering this was the original screenshot that
added for a simple page like this if you hit a simple page like this you will notice in the
body it's not an empty body anymore it has hide there from the sign up page which is very
discoverable for an seo bot now if google bot tries to scrape your page it will understand that this
## [34:00]
is a sign up page without running any javascript this is key the initial html itself is returning this
all this javascript comes later you don't need to run this javascript the initial html itself has all
the details this is what server side rendering means your page rendered on the server your page put things
in the html on the server and then returned the final file to you do you understand this
so let's take a six minute break uh we'll oh time for break anyways so let me open chat six minute break
## [34:30]
anyways what's left we're on slide eight layouts should be yeah i think we'll be able to complete this today
but let's take a six minute break once um all the mess people time for your mess for everyone else
specifically this only 88 understood so is there anything specific that i can help answer when it comes to
everything we've discussed today a lot of questions in the chat so let me take them one really quickly
how can we have a dynamic route example routing id we'll get to that very soon but i mean we'll
not get to that today but let me share a quick if you want to you know do it uh back to back close
dot dot course id if you add something like this then all the routes in slash time in slash anything
## [35:00]
will get caught here in fact if you want to go through you know the code of 100x devs because
if you when you go to app.100xdev.com and you open a course as you can see the route says slash
courses slash one and then if you go to a different one it'll say slash courses slash three so you can
basically look at this code and figure this out if you've got the code of 100x devs you go to app
you go to course you can see it says dot dot dot course id so this is how you catch everything
catch a dynamic route and we'll discuss this later on as well is this spa a good question this is uh
this is technically an spa it's a single page application you're routing everything here you're
not reloading this i don't know if this is technically wrong but for all if i had to guess i don't
## [35:30]
i haven't technically learned for an interview question this is an spa but as you can see it's a
single it is a single page as you click on buttons that page over here reloads and you don't have a
hard reload on the on the website i would assume google is next yes there you go next is enable
starting starting single page applications absolutely yeah basically yes um how can you
handle dynamic okay everyone had this question so yeah hopefully that answered the question of
dynamic slugs um is that simpler similar to egs templating easiest templating is similar to
ssr when you have templates on egs you're generating html on the server and returning it to
the client so that is very similar to you know it's probably a foundation for what server-side
rendering means you're generating a dynamic html file on the server and returning to the client so you
## [36:00]
could say that easiest is similar to server-side rendering how next just manages back-end and front-end
in the same box doesn't need separate concern separation of concern gets compromised it does
this is a never-ending debate okay you know is next something reduced for your back-end or not
i get it it doesn't it does it's a little ugly for back-end to the same people
there are a lot of like unoptimal things in the world you know 100 people argue over it's just how
it happens it does make such a concern a bit but it still works um it takes 13.18 seconds to load
and it sends a lot of requests to the server compared to react it's only 13.18 seconds to load
## [36:30]
especially when you're running it locally but generally it will take longer compared to a
react application because as we mentioned before react applications can be scaled via cdns
and next application cannot be scaled by a cdn there's no concept of caching of files there
um there's concept of edge networks but but the speed that you'll get in a cdn which is you know
what you use for videos which need to come really fast is something you will not get here unfortunately
how can we okay answer that is there a command like rough k for next just like default boilerplate
uh yeah that's the command that we run right next
## [37:00]
npx create next app at latest this will give you a very basic boilerplate code to
to kick things off from this is the command it's present in the slides um how can we handle okay
answer that oh that 404 page looks tiled where is that folder present there is no it gives you a
default 404 page you can override it i forgot how you probably can do it is some file you can
put somewhere 404.tsx something i don't know google it uh and you can default to a 404 page it gives
you a default 404 page uh you don't have to create that page like specifically uh must the file name
always be part page.tsx won't it cause confusion when writing the code must the file name always be
## [37:30]
page.tsx yes it will cause confusion but what we do unfortunately this is how they expect you to write
code that's how you write the code i know file based routing is unoptimal counter-intuitive
feels like why are we doing this we are doing this because that's why that's how the next people feel like
routing should happen why do we feel like that because the project becomes very you know
opinionated and that's beneficial for next because then people it's very hard for people to move
off next so i think that's the reason why they do it i could be wrong um
is it my internet problem so there is no internet if you're running the project locally there is no
internet you have the project locally it's running locally it's definitely not an internet problem um
## [38:00]
that the project is coming slowly it does happen okay nexus is you know computing a few things on the
server which is why it might feel slower but shouldn't take 14 seconds for whoever it took 14 seconds
if it is you know something's up on your machine nexus is not able to compile nexus is very
compute intensive so the a simple website like ours ab or hendex devs.com which may be like
not a lot of people hit every day maybe a thousand people i'm going to use maybe like 30 40.
this also runs on a very expensive aws box i ran it on like a 30 machine did not work right now
it runs on a 200 machine so next is an expensive framework when it comes to compute generating this
html on the server is very expensive when it comes to compute which is i might have a smaller machine
## [38:30]
which is why you might be facing this issue eventually when you deploy you deploy on a bigger machine
fine all right we are at 8 pm hopefully a few people had their dinner uh let me do a quick poll and then let's
proceed to the next section are we good to go guys now comes the some again some more opinionated
things which are going to be like why are we doing things like this unfortunately this is how next
does this um and that's what we have to do um and it's not bad you get used to it eventually then
eventually this writing code then another framework will come you'll have some teething pains
trying to understand that framework and eventually you'll be like okay this is how things are done here
all right layouts there is one file that i missed i told you what page.tsx does we created our
own folders sign in slash page.tsx sign up slash page.tsx but this layout.tsx file i completely ignored
## [39:00]
what is this layout file why do you need it let's look at that next again there's a doc that gives you
more detail on what this is if you want to read through it what are layouts layouts let you wrap
all your child pages inside some logic so there are a few buzzwords here wrap and child pages what
does that mean let's look at the layout.tsx file if you open the layout.tsx file locally you'll see
this is how it looks
it has some imports on the top it has something called inter god knows what that is some metadata and then it
## [39:30]
exports a root uh a component called root layout again the name does not matter but it exports a
component which has these all you don't understand these are react types um and this children is
something important if you remember from a few weeks ago what does this root layout return it says
html can there inside html i'm going to have a body tag inside which i will render all the children
very complicated too many things here a lot of syntax let's try to understand it a little bit then let's
write some code and try to figure out what this does let me obviously state what these things do i hope you
## [40:00]
understand what import dot slash global dot css does it imports all the styles what does this do it
creates a metadata object more specifically exports a metadata object and then next js knows if i
whatever metadata is coming from here i need to put somewhere for example this create next app that
you see here in the title it comes from this title if you change the title this thing changes as well
this is just the metadata of your page that you're exporting from the root layout.tsx i repeat the
root layout.tsx do you mean you can create layouts inside these folders as well yes but we'll get there
right now we have a single root layout.tsx this file imports the css imports a bunch of other things
## [40:30]
this is just a type this is a font that it imports from next slash font slash google so this is where
these guys export a bunch of fonts you can get those fonts into your project by importing it from here
exports the metadata initializes the font and then most importantly exports a component by default which
returns first an html tag then a body tag with class name equal to enter dot class name which basically
means whatever object we created here it has a dot class name attribute which probably brings all the
styles for this font so body class name equal to inter dot class name wraps all the children with this
## [41:00]
font that's why you need that's why this is done here can i remove this here you can if you don't
need that specific font this is a very nice font which is probably something you need so don't remove
it but you can totally remove this html you need body you need you need to wrap your whole project
inside html and body and then we say render all the children this part seems a little weird how does
children come here what exactly is children that is being accepted as an argument and why are we rendering it here
great question to understand this better let's write some code let's structure this project a little
bit better let's write hi there right above children so in layout.tsx right above where children are
## [41:30]
entered put hi there and save your project and then go to any route i'm going to give you guys 10 seconds
what have i done in the root level layout.tsx i added hi there as text at the top and save the file
that's all i did okay take 10 seconds write this code take a breather what are we doing we're trying to explore
the layout.tsx file in the root folder trying to understand what it does
can you already guess if you already tried this locally when i put a hi there over here i now see
## [42:00]
it at the top of every page if i go to the root page i see hi there at the top if i go to the slash sign
up page i see hi there at the top if i go to the slash sign in page i see hi there at the top so what
here does it mean okay this file is creating a layout for all the pages yes this file is like by every
page that you render be it this page or this page or this page wrap that page inside this first render
html then render body then put hi there then the children should be rendered irrespective
## [42:30]
what page is being rendered next js makes sure that it will render then everything else will render this
creates a layout for all the pages that exist after this be it this global page be it the sign in page
be it this sign up page that is what layout.tsx does it creates a layout for this page and all the
other pages why do we do this we'll see this very soon but do we understand the layout file
the root layout.tsx file
## [43:00]
87 88 okay so people don't understand write some more code with me let's say i ask you okay i want
you to create this i want you to create a top bar for all the pages if you go to the blogging website
from yesterday if you go to the slash blogs page you will see a top bar if i actually open a blog as
well you will see a top bar this is a very common pattern you'll see a top bar that's always present
on websites if i ask you to create the same top bar can you create one if in my root level layout.tsx
rather than writing hi there if i add a div over here can i create a top bar for every page of mine
## [43:30]
probably can if i create a div and say this is going to be an empty div but it will have padding of four
all around and it will uh not an empty div give it a title medium website padding of four and a bottom
border border dash b does what gives a bottom border to your div if i write this much code
it will apply a nav bar an app bar to every page of mine this layout.tsx will be like this page
this page this page of this page first i will render this then i will render the actual content
## [44:00]
of the page so if i save this and go back here you will notice i have a very clean app bar at the top
if i go to the root page i see the app bar as well if i go to the sign in page slash sign up page
wherever you go you will see the app bar so this is why having a layout is cool i did not have to
rewrite this app bar in three different pages i can also do the ugly thing and go to page.tsx and
then you know paste this here and then paste this in two other places but since you know this thing
is going to present in every page you can paste it in the layout you can say every page this is your
layout this is the layout of your page you will have an html inside a body inside a div and then your
## [44:30]
actual component will get rendered that's how sign up and sign in and every page gets this do we understand this
now okay so you understand app bars you understand layouts next up i'm going to ask you to do one
more thing i'm going to say oh what if you want all the routes that start with slash sign in to have
a banner that says login now and get 20 off i repeat right now we only have a sign in slash page.tsx in the
## [45:00]
future we might have a sign in slash admin slash page.tsx there could be multiple pages that start
with sign in if i tell you all these pages need to have a banner that says login now to get 20
percent you'll see banners very popularly right if i go to binance i probably see a banner at the top
okay 20 off for the next three days if you sign up right now oh binance is banned now you get the idea
now i want along with this top bar we have a small banner below this but only for the pages that start with
slash sign in so if the slash sign in page and in the future if we add more pages like slash sign in
slash admin they should also have a nav bar below or a banner below how can you add that akira what
## [45:30]
i will do is i'll go to sign in page.tsx and i will write code here at the top k add a banner over here
you can add that but what am i saying i'm saying every page that starts with signing needs to have it
so what can you do you can introduce another layout.tsx file for all the pages that start with
slash sign in this is the global layout.tsx this is the layout.tsx for all pages that start with
slash sign in so if i in this sign in folder create layout.tsx and here export default function
## [46:00]
return div that says you know 20 off for the next three days and then give it a border bottom and
text center align the center text in the center if i write this much code then every page in that
starts with slash sign in has this banner at the top very common use case you'll see from time to time
like add a banner to the website write this code and then we'll see if it actually works probably should
so take 15 seconds create a sign in slash layout.tsx file inside this layout export a function by
default that returns div and then open the slash sign in route and make sure you see the other banner
## [46:30]
open the other routes as well and make sure you don't see it there five more seconds and then i'll write myself
all right and i go to slash sign in i see the banner where did all the code go though
uh huh i messed something up i don't know if you guys see this so this is what i see locally right
## [47:00]
now i see the banner i don't see all the contents i don't see my sign in page anymore i'm sure some of
you already know the answer let me try to figure this out myself and then i'll ask jack if i change if i
remove oh i know what it is do you know what it is is the question okay let me command z uh this is
how you know i don't create layouts at all if you go to the i could go to any good days of mine i don't
create layouts but what did i miss can you guys let me read the code export default function return div which
has a div with the class name border bottom and a padding 4 maybe padding 1 and it says 20 off for the next
## [47:30]
few days what did i miss i forgot to get the children as props and then render the children afterwards
it was like i said you want to enter this layout cool i never told it to render the actual component
after it as well which is why you saw the error you have to give it a type react
there you go this was the thing that you actually have to add render the actual children as well
## [48:00]
which is something i missed now if i save the file and run it it should work but would urge you to try
to write yourself on your machine and you know fix this um if you want to just copy it you can also
copy from layout.tsx and then you know basically copy this function and then remove this remove this
and just render the children and add bar above it if you don't want to figure out this you know react
react.react node type um this is the final code this should probably work i'll open this in a second
but take 30 seconds to write this um and then we'll proceed
oh that was close that would have taken a long time for me to debug if i'm being honest maybe not long
## [48:30]
but this happened i i'm proud of myself for debugging it that quickly because i don't i mean you don't
usually create layout you just have the root layout but it's good to know for use cases like these
you know banners that are restricted to a specific page um cool so maybe 10 more seconds then we
proceed i think it should work now um so what did i do i created layout.tsx and sign in and now every
page that i create inside also slash sign in slash admin slash sign in slash worker all of them will have a banner on top
this page will not and the root page will not because i created the layout inside the sign in
folder hopefully that's clear now if i save this and try to refresh you will see i see the banner here
## [49:00]
if i go to the root page i don't see the banner if i go to slash sign up i don't see that banner
on the sign in page i do see the banner it's not centrally aligned so let me quickly do that
text dash center and now i see it centrally aligned as well are we good to go do we understand how
layouts work how you can put layouts in multiple folders as well
um 89 uh good not great good not great but have you proceed so if you don't understand this then
## [49:30]
you can come back to layouts and layouts and subouts later slide 9 and slide 10. let's move to slide 11
uh because we don't need layouts anymore as i said i don't use them often or at all uh so you can
come back to it understand later on please forget about layout for the next few like the rest of the
class let's understand uh a little bit oh well this will this will use layout as well but but let me okay
so let me write this code for people already understand it try to solve it yourself for the people who don't
understand it solve it with me what does it say it says what if i want you to put that banner
on both the signup page and the sign-in page now i want if this banner that you created comes not
just on the sign-in page but also on the sign-up page it should not come on the root page though
## [50:00]
i repeat it should not come on the root page it should come on the sign-up page it should come
on the sign-in page how would you change your code to make sure this comes on sign-up and sign-in and
not on root assignment maybe take 30 seconds to think of it yourself and then look at these solutions
but there are two approaches i've already mentioned then we'll go through these approaches very soon
but maybe take some time and you know try to figure it out yourself how would you build this if i asked you
to 15 more seconds and we'll proceed
## [50:30]
all right so what is the problem statement you want the banner both on the sign-up page and the
sign-in page what did we do until now we added sign-in slash layout.dsx which means this banner
exists on the sign-in page does not exist on the sign-up page akirat i can just copy the layout paste it
here no then you have code repetition you have same code in two different cases akirat i can put this
into a separate component and then have two different layout files you could do that you
could you know extract this into a component and then layout.dsx here layout.dsx here both of them use the
component that is a decent approach but a better approach is why not put all the authentication routes
## [51:00]
inside an auth folder so in your app folder create another folder called a uth auth and move sign-in to
the auth folder it'll ask you update imports for sign-in select yes
and move sign-up also to the auth folder make sure you're copying it correctly because it's very
VS code makes it a little hard so make sure you copy it correctly app slash auth slash sign-in app
slash auth slash sign-up this should be your final folder structure take 15 seconds make sure you're
copying it in the right place as you'll face issues um but yeah move the sign-in page and sign-up
## [51:30]
page here and now i mean we'll see what happens but first for now do this take 10 more seconds
i hope you can get an intuition of for why i did this right because we want some specific layout
for both of these pages so might be good to you know have them under a single folder
all right make sure the folder structure now looks like this you have an app folder inside which you
have an auth folder inside which you have the sign-in and sign-up folder both of them have pages
sign-in has layout as well right now we'll see how that changes but this should be your final
## [52:00]
folder structure look at this file folder on the left for the people who have done it try to explore it in
the browser try to go to slash auth slash sign-in and make sure you see the right things i'm going
to do the same in five more seconds make sure you hold it if it's right all right if i go to
slash sign-in now it says page is not found if i go to slash auth slash sign-in i see the sign-in page
i also see the banner if i go to slash auth slash sign-up i see the sign-up page i do not see the banner
at least my routing works i understand routing now if i open this on the left and open visual studio code
## [52:30]
on the right since i have auth slash sign-in slash page.tsx i have to go to auth slash sign-in and
not sign in anymore and similarly similarly auth slash sign-up the problem is this banner only comes
on the second page how can we fix that can you guess i can just move this layout over here i can be like
the layout is going to be present in auth so that both of these folders have this specific banner
anything that's inside auth now anything that starts with slash auth will have this layout which you know
has a specific div inside which it wraps the children now if i go to slash sign-up
## [53:00]
i see the banner if i go to slash sign-in i see the banner hopefully that's clear the first approach
of having this banner in both the sign-in page and the sign-up page what did i do i created a top
level auth page inside which i put the layout.tsx and now i have a sign-in and a sign-up folder
which have the respective pages do we understand this i'll be good to go try it out locally take a breather
let's see how difficult this was
pretty good 91 percent 91 is great cool in that case i think we can proceed if you're facing issues
## [53:30]
all still i would ask you to come back to the video later on this was the first approach what is the
problem in this approach the pages look like this what if i give you this constraint okay this should
this should be slash sign-up this should be slash sign-in and both should have the same layout how would
you do it then right now you hack the system of it you created the top level auth folder and here you
put the layout what's the problem that came with it your routes changed what if i enforce okay the route needs
to be slash sign-up slash sign-in how would you do it then the answer is here if you when you're creating
your folder if you create it like this then this path is ignored by nextjs i repeat whenever you're
## [54:00]
creating your folder structure if you put a specific folder inside brackets like this then nextjs will
ignore this folder in the routes you can still have a layout that will be applied to both sign-up and
sign-in but this will be ignored by the routes which is why now if i go to slash sign-in sign-up i see the
banner i see the page if i go to slash sign-in i see the banner i see the page are we good to go is
this straightforward just replace the folder with braces whenever you do and this is the classic
example of why you need that right you need a layout that needs to be applied to both of them but you
don't need this specific thing to come in the route so just put it inside round bases and then this
## [54:30]
will be ignored by nextjs in the routes do you understand this this straightforward
90 percent right it has a decent amount of rate but i will have to proceed i think i mean happy
to take doubts at this best that's the best thing i have to take out 10 is like you know 60 70 people
so i can take the doubts if you have any doubts store them till the end um and ignore layouts for
now if you're having doubts let's build a bunch of more things than you know understand a few more
## [55:00]
concepts that are purely disjoint from layouts so if you don't understand them that's fine the components
directory generally you should put all of your components all of your sign-in components sign-up
component blog component in a components folder and use them in the app routes rather than shoving
everything in the route handler right now what have we done we have shoved everything
in here all the html is present here and this is this works you can do this but generally
you want to structure your components better you want to create a top level folder called components
and put your real components here can i call it something else you can you can call it whatever
you want you can call it utils you can call it i don't know nothing but you can name this whatever
## [55:30]
you want just make sure whatever name you're putting here that name is present in tailwind.config.ts
over here tailwind needs to know where you're writing your react code and hence whatever folder you're
creating we're creating components it's already present here by default you create something else
make sure you add an entry over here tailwind.config.ts
in this folder we should write a component so let me write a sign-in.tsx component which will
actually contain my component code and the route handler if i go to pages slash sign-in.tsx this should
be as simple as you know div followed by a sign-in component that it imports from somewhere it shouldn't
## [56:00]
have all of this logic this should be in another folder another ui folder components folder so that you
have you know better routing is separate from your actual component logic so what have i done i've
i've created a top level components folder i introduced a sign-in.tsx here i can export as a
constant as well so export const sign-in component you can call it sign-in component you can call it
sign-in as well it might create some issues for you which is why i'm calling it sign-in component
and return you know all the logic that was present in that file what am i doing i'm just moving all the
component logic from this page so this and this over to a different folder take your time do it no rush
## [56:30]
and then importing this sign-up component here so just cleaning up my logic nothing else just adding
some more structure to the project hopefully that's really straightforward um so take your time take
a minute and do it um what did i do copy over all the component logic from this route handler
from sign-in slash page.tsx over to component slash sign-in.tsx this file right here gives me a
let's quickly oh it needs a type why does it need to type oh sorry my bad syntax was incorrect there
## [57:00]
you go let's write syntax export const this thing equal to function or if you want to keep things simple
you can do this as well doesn't matter doesn't matter how you export it or define it uh the key idea is to
move all your component logic to a different folder or a different file more specifically so your route handle is
clean and you know we'll see other benefits of it take around cool take 30 more seconds to do it just copy
pasting code from one piece to another a few questions you might have here why are we not exporting by
default you can totally export by default if you're exporting by default you have to import it like
## [57:30]
this if you're exporting as a constant like this export function signup component or sign-in component
then you have to import it like this why did you name it sign-in component why did you not name it
just sign-in you can name it sign-in if you name it sign-in you have to import it as sign-in and this
function is also called sign-in so you can either remove this function or you can be like sign-in as
sign-in component so just to you know not have conflicts with this name i renamed this to sign-in
component this can also be sign-in you have this as sign-in make sure you're importing it as a
different variable because this default function also has a sign-in name right import export the way
## [58:00]
you want take 15 more seconds and then we proceed also make sure this actually works so once you do
this make sure you're able to go to the sign-in page and it still works as expected right
hoping that's it out but i'll still do a pool it's just moving files around and nothing too extra the only key
thing to learn here is okay you have a top level components folder where you have all your components
and if you want to rename it to something else make sure that things present in tailwind as well
80% i'll take a pause 83% is it just time or is that some specific issue just let me know in chat
is it just time just need more time time all right take your time it's fine
## [58:30]
uh so three more minutes guys let me answer some questions we don't have a lot of slides left let me
could you share what's left 12 yeah there's not a lot left um oh one important thing that's left is
client and server components so stick through this if you're you know if you think the class is going
slow maybe just wait for 20 minutes and then you can do a drop off something important is coming um
all right 90 is decent but 90 is great function was not mentioned in auth/layout.tsxy oh
let's go to auth/layout.tsx you're saying export default function was mentioned here what are you
saying so you're saying something else can you repeat the question explain again what if you create two page.tsx in a
## [59:00]
folder then how can you create two page.tsx in a folder how can you create two files in the same
folder you cannot have if i go new file page.tsx it doesn't let me a single folder in the windows or
linux or mac file system cannot have two different files so um and what's the other question someone
asked a good question explaining it huh so the only thing that i did in this slide was rather than
having all of my html over here for example sign up page i said don't have it here have it in a
separate folder only called components inside this components folder put all of your logic here hi there
## [59:30]
but yet what is all of this type script i don't know something i created in yesterday's blog class
so this feels a little more complicated you can remove this and have a simple sign up page sign in
page input box type equal to text if you don't want all the styles that's fine you can have a simple
sign in page like this as well the key thing to do is extract all the component objects separately
and then import it here in your sign in slash page.tsx very fresh as you can see i see simple sign
page i don't see input boxes i don't know why something obvious i'm missing input placeholder
equal to user name there you go i see an input box and you know placeholder you can create an ugly
## [60:00]
page as well you don't need the fanciest page the key thing is to have some code here have a button
here this button is very important so if you're creating this component on your own make sure you
have a button over here that says submit or whatever right so you can create it yourself i just copied
all the logic from there which is i have a fancier sign in page all right three minutes have passed let me do
the poll one more time are we good to go guys something important is coming server and client
components and then they're good to go i'm glad you're able to sort of complete this class
i thought we'll not be able to okay right 93% let's proceed 90% is great just like someone said in
## [60:30]
chat all right um now let's do one more thing if you look at the button over here right the button in
signing.tsx calm yeah there you go this button right here there's a lot of noise above and below
so let me make it like easily viewable if you look at this button right here it doesn't have an on
click handler right now ideally something should happen when you click on it so add on click equal
to either define a function here or define it separately doesn't matter but try to log something
like this console.log hi there you can do this this is one way to add a on click handler or you can
## [61:00]
define it separately over here function handler and then use this handler over here doesn't matter
either way on the button add a handler we did not have a handler right now we did not have a
on click listener let's add that on click listener and put hi there over here take 15 more seconds
do it and then let's see what happens okay why did you not have it already this seems very simple
it does feel very simple but will give us troubles we see what those troubles are what our client and
server components very soon all right what did i do in my signing.tsx the button that i had or if you
## [61:30]
created your own the button that you had add a on click handler here common questions that come is
why are we not calling it here that's because you don't call functions in react whenever you're adding
a on click handler you just give the signature of the function you don't have to actually call it
here is the signature of my function here is where i've defined it here is where i'm using it if i save
this and if i go back to the website you will see an error that says event handlers cannot be passed
to the client component props if you need interactivity consider converting part of this to client
component it is giving us a hint but generally it's giving us a very big error a single line of code
changing just me adding an on click handler here if i remove it everything is fine if i add it back
## [62:00]
everything goes bonkers why something changed here something is present in this on click handler
that is making next jess very angry what is that thing let's look at it in the next slide
so what have we done in this slide i just added an on click handler to the button
and then next just started to give us a very big error let's see why is it giving this error what does
it expect us to do to fix this client and server components this is a very important concept in
next jess today even react has server components but next jess very importantly you need to know what
these things are so last set of slides please pay attention very nice reference here if you want to go
## [62:30]
through it yourself official docs but let me explain in my own terms next jess expects you to identify all
your components as either client or server identify means whenever you're creating a component whenever
you are writing you know this logic in a signin.tsx file or even if in your route handler page.tsx
this component that you have created next jess says there are two types of components either a
client component or a server component and you have to tell me what each and every component is
next jess expects you to identify or describe or tell is this client component is this a server component
we'll see what those are very soon as the name suggests server components are rendered on the server server
## [63:00]
components are put on the html on the server itself what next jess is supposed to do but client components
are post to the client to be rendered if you create a server component it means you want it to be rendered
on the server if you create a client component you're like this probably has something which doesn't
make sense on the server and hence i will push it to the client if you look at it when did we get
troubles we got troubles when we created a on click handler why because you cannot really click anything
on a server there's no concept of no clicking a button on a server which is why next jess began to
campaign and told you okay you have something that doesn't make sense to render on a server so probably
## [63:30]
make sign in a client component what is the downside of making sign in a client component why can't we
make everything client component then you lose all of your seo capabilities so if you need seo the
thing needs to be a server component if you need client side things if you need an on click handler
then you need a client side component okay that seems a little confusing yes it does we'll see very
soon how you can optimize your app so that it both has seo and has on click handles but what is the ugly
thing we need to do for now we need to tell next jess okay this thing has something that doesn't make sense
on a server an on click handler and hence please convert this into a client component we need to
explicitly tell this next jess why did we not have to explicitly tell it is a server component because
## [64:00]
every component by default is a server component if you feel something needs to be a client component
you need to explicitly tell that to next jess how do you do that by writing use client at the top of
the file this looks very ugly yes it does this has a lot of debate on twitter okay you know this is how
we write react today but unfortunately it is this is how you have to describe okay this component is a
client component write use client this ugly string at the top of your file yes this is how you have to tell
next jess this is a client component and you don't have to do it in every file but the files that
have an on click handler or other things we'll see what those other things are you have to describe
## [64:30]
them as server side components sorry client components and then write this at the top of the file cool
now if you go to the page you should be fine these things work now if i remove use client from here
things break if i add use client here things work so you will also see this very popularly and you
know if you want to go through the cms page like the website abradx.com if you go through the code of that
you'll see i have used client in a bunch of pages so all the pages that use use state need also
use client this state needs to represent on the client right use effect if you want to use needs
to be a client as you can see i have 20 different components in this as well repository as well
that have explicitly been mentioned as client components all right let's see how we're doing
## [65:00]
okay let me let me go through the slides a little bit more let me explain this a little bit more
by default all components are server components let me recap what i've done first what did i do
the only thing i did was since i need to add an on click handler here i added use client at the top of
the file that's all the code change i made and if i save this file and run it it works if i save this file
remove this and save this file it breaks if i add this back it works so this is how you can identify
a component as a client component and by default everything is a server component why did i have
to make it a client component because i have a on click handler here which needs to run on a client
doesn't make any sense to run a server all right if you want to make mark a component as a client you
## [65:30]
need to add the following line to the top of the component very ugly but unfortunately how things are
done when should you create a client component whenever you get the error that tells you that you need to
get a kind of component so if you want to you know if you want a rule of thumb as to when you should
create a client component react will complain very bad scream at you and you can understand that
this component i need to change into client component or generally whenever you're doing
something that needs to be done on the client for example you know use state when you're creating
state this state needs to be stored on the client right there's no point of storing it on the server
then you should defer that to the client on click handler whenever your button cannot be clicked on the
server so all these components that use these hooks or use on click or generally next will scream at
## [66:00]
you okay please you've added something here that needs to be run on the client then you convert it into
a client component rule of thumb is to defer the client as much as possible rule of thumb is okay
if this guy needs an on click handler to chalo you convert this into a client module you shouldn't convert
everything to a client module then it takes away uh you know the benefits of server side renting takes
with the benefits of react uh of next so you should not just you know be like top level component
client and then everything else below it will also become client um you should be like whatever as
far as i can go i will go and then eventually last thing i'll convert into a client component
assignment try abating this to market as a client component we've done that you will notice that
## [66:30]
the error goes away some nice readings so you know if you want to go so eventually when you create
applications you'll create a client side component and you might want another server side component to be a
children of a client side component next doesn't support this so i reached this specific issue when i was creating this
website apple 100xf.com i realized this is very hard to do server has a client as a server as a client
so this issue explains how you can do it in case you want to see it but you don't need it just
yet um it's a nice video cool how are we doing do we understand okay there is something
called a client component there is something called a server component both are a little
different and whenever you want to do client side stuff you add use client to the top of the file
all righty great uh
## [67:00]
oh cool okay okay let me share one more thing you might want to do you might have this thought in your head
okay the sign in page is no longer seo optimized the sign in and sign up are suddenly became client
side components so how will seo know okay you know you have this is a sign in page great question
for things like these you should do this you should create another component here called button.tsx
inside which you know export const button equal to function or you know let's keep things in export
function button which actually renders your button so that only your button is rendered client side
## [67:30]
the thing that needs to make this a client component this very small button which doesn't
matter doesn't need to be se optimized and run on the client but your main code where your sign in
username password these remain seo optimized they still run on the server so you can do something like
this so that this is a client component as i can as i said you defer the client as much as possible you
defer the component that needs to be client as much as possible so that you get all the seo properties
on all of this content which is why you can just extract that into a separate component and mark that
component as a land component and all the major chunk of your code and remain server-side optimized
## [68:00]
all right good to go this was pretty much lasting for today there's another slide after this that
i'll defer to tomorrow because it's slightly backend heavy we don't have enough time to do it
tomorrow we'll be doing backend next um speed seems pretty good better than i was hoping for
uh great so 96 percent i think this is the first class and considering this is such a sort of
sort of advanced class 91 percent is great or whatever the work i don't know 90 percent um i will open for
questions now there's another slide after this if you want to go through it but we'll go through this
tomorrow and then we'll do some backend stuff tomorrow as well it's great class but great i mean great for me not a lot of
people dropped off and percentages are good as well let me open the chat let's do some since we have
## [68:30]
more time let's do 15 minutes and more of first let's do technical questions if you understand
everything feel free to drop off or if you have any questions feel free to stick back um that's all
we have for today i'm opening up for doubts and questions and whoa the chat is heavy today let's
begin from the top maybe from the bottom client is also feel free to drop off as i said if you know
everything if you understand everything uh no need to stick around if you want to keep in the background
52. Client-side rendering can be made se optimized using meta attack industry hml then why ssr
client-side rendering can be made oh i'm going to give you a bombastic side eye client-side rendering
can be made seo optimized by using meta tags in index.html yes sir you can add a meta tag so this
## [69:00]
person is saying yeah q why do you want to do this for seo go to wherever your index.html file is
add a bunch of meta tags there and then you'll be like what are meta tags basically what the first
thing that uh google looks for or a bot looks for you know what is the meta data of your application
you can make add as much metadata as you want but you know your metadata can only have 10 things 20
things you put we are a blogging website your real website for example daily code has you know so
many tags it has a custom text type script code along track whatever all of these google needs to i
want google to know everything so either i'm doing this anytime i add a blog post here i add another
meta tag called custom hooks or i make my website server-side rendered or the html returns this how
## [69:30]
many meta tags will you add how much will you tell as your application grows all of this code is being
stored in the backend this code along track this sql track is stored on a backend somewhere how will
you take all that backend code and put it in a meta tag in your index.html right so you can have
meta tags there will be one percent of you know what seo looks for so looking at your website so
10 different things you need to optimize what is the dot next folder what is the dot next folder it is
the folder that has your final code so it's a good question if you remember
if you remember in react when we used to do npm run build it would create what it would create a
## [70:00]
dist folder for us similarly if you run npm run dev or eventually when you start your application this
next folder has your actual server side code this is your actual javascript code that you know is running
the server rendering your components all that jazz so you know this is similar to the dist folder in react only
in react you have this has a server this has 10 different things that's what the dot next folder
is um please quickly explain how do we add component folder by and remove the layout.tsx how do we add
a component folder we did not remove layout.tsx i never removed layout.tsx i simply added a component
folder i added a sign in route inside so you sign in component inside i went to app slash auth slash
## [70:30]
whatever sign in or sign up and here i rendered this component rather than writing all of my code here that's
the only thing i did not remove layout layout is still here maybe you ask a question if your question
is something else let's see repeat from the error will occur we've put the on click handler i don't
understand okay good question this will happen many times in your next chess code writing
if i ask you to create a project today you have enough constructs to at least create a front-end project
when you are creating a front-end project what will happen is you're writing code and then suddenly
next chess begins to scream at you it tells you something like this
## [71:00]
okay event handlers cannot be passed on a client company some error will give you like this and it
will give you a warning that says if you need interactivity consider converting your part this
part to a client component it is clearly telling you whenever you have written this code
which you can search through your project and reach that code it's saying this needs to be a
client component you are adding interactivity here you are adding an on click handler this cannot run
on the server so please convert this to a client component which basically means it is asking you
to put this string at the top telling next yes it is a client component now if you refresh the error
## [71:30]
goes away so what is the tldr of the learning when you see these errors put use your client at the pub
what is the real learning here this becomes a client component gets ended on the client and hence you
need to you know whenever it throws screen that you like this you need to convert that
specific component to a client component only static data can be used inside server component dynamic things
add dynamic things should be done on client component not exactly um if you go tomorrow we convert this into
blogging website which has a backing and everything so you will tomorrow we create like a slash blog
slash one slash blog slash something like this and you know here as you can see the router dynamic
## [72:00]
and a lot of the these routes will be rendered on the server uh so it's not necessary if you have
dynamic data you need to do it on the client um
let me start off the top here
there you go we converted sign-in component as client component but the network tab i still see
renders the first render let's see that's a good point uh let me convert sign-in to be this might totally
happen okay it still you know renders it on the server client component might not necessarily
mean okay it you know only renders on the client but let's see uh look up in 2000 that is a good
## [72:30]
point if that is true i don't know yet sign-in inspect network refresh if i go to the sign-in page
do i see sign-in here i do sign-in here as you can see i do i see username here i do see username here
but here i converted this to be a client component i still see them here yes let's see why i don't know
i think my guess here i've read this once okay if you create a client component it gets rendered
both the places on the server and the client also but let's google uh client side component still
renders on server next
## [73:00]
components in client component module graph are primarily rendered on the client but with next yes
they can also be pre-rendered on the server and hydrated on the client the use kind directive
must be defined at the top file someone has the same question client component rendering on the
client or the server side i'm confused by the docs how describe component its state client components
are pre-rendered on the server and hydrated on the client but it also says that components are in the
client module graph are finally rendered on the client my question is that what context client
component will be pre-rendered question client are rendered during any form of server side rendering
not just during pre-rendering so basically they are in it on the server this document is pretty good
## [73:30]
on eliminating any doubts let's see why do client components get ssr to html this is exactly your
question so like this is a good place to look at the answer i can read through it if you want
oh awesome one if you're familiar with react mental model
not changing the model but it adds a new layer before that is in quotas i see server layer might
be remind you of remix loaders this is why client components get ssr into the html so they have
a reason here which looks a little too complicated to me happy to dive deep into it if you want
but yes they do get rendered on the server is what day is the end what happens good point and good
call out probably deserves a bounty because i said they don't get rendered on the server so 50 dollars to
## [74:00]
you sir um get a getting a hydration error any idea on it can you paste the error in a notion doc and
and and send the notion doc if we waste wanted to customize the function parameters like react like
this now how do we do it on the server side if you want to customize the function with parameters uh
so firstly if you have an on click handler you cannot do it on the server side you can only do it on the
client and to to answer your question again if you want to pass in parameters you can still do it like
this one two three whatever so i'm not sure if i understand your question you can do pass in parameters
like this only these this function is being called on the client with these specific arguments
## [74:30]
by making the button as a different component how does it access the state of the component username
and password i mean you can pass it down over here you can um make it accept an on click oh will this
work hmm i probably pass in uh you know the username and password i guess good question one way you can
do it is you know passing the username and password from here i'm thinking can i do this i probably cannot
do this but let's see probably not do it maybe can do that but yeah to answer your question you can pass
username and password as props um why nextjs built on top of react why not top of angular uh why react
## [75:00]
written in javascript why react not written in java the what you know framework next is a framework written
on top of react similarly you know someone else can create a framework on top of angular just this
person saw an inefficiency in react and wanted to fix it this person did not want to create their own
framework so that's the answer um if we are if we want to use props we can use server components yeah
you can pass props down the props in in server component may if we somehow make this react
## [75:30]
crawler friendly then why would we use what would the virtual of next week yeah you can make react
seo friendly by the way because there are a lot of libraries that came that you just import that
library in your react project and then you know when you start your website if a bot hits it it would
return a different response if a real human hits it it would return a different response so
there were a lot of um you know um attempts at doing this outside of next as well so that you can
have seo in your react application but um as i said react gives you 10 different it gives you back in
in the same place it gives you routing file based routing this static side generation something we haven't
discussed so so that's it still has um and you know so i said running has other benefits like
water falling if you even if you add seo optimize to react you don't get rid of water falling so yeah
## [76:00]
repeat the part from okay answer that operation not permitted the rename this to this seems like a
windows error seems like you're not able to rename oh it seems like in windows you cannot name the file to
curly braces auth sorry ground braces auth let's see windows can't name file to i mean yes this is
a yeah i don't know it's a windows error it seems like your file directory is not letting you you
don't create a folder you can not create a folder it's fine you don't have the auth over there obviously
i'm sure there's a way to it vs code is letting me do it letting me do it okay let's see a question there
## [76:30]
how do you prevent caching in nexus during development sometimes it can be painful how do you prevent
caching in nexus during development i don't see any caching what do you mean caching um it it just
works it hot it loads there's no caching during development unless you saw something specific
what is import aliases basically you know when you're importing things at the top you have
aliases from where it is imported if i search through add slash as you can see here rather than
importing from dot or slash dot or something i have add the rate of as an alias to this so that
## [77:00]
anytime add slash something is written that is the same as the root folder slash something that's what
import aliases um client side okay answer that
what if what is the more preferred way to use nexus or front end or back end or both
so most big repositories i'm saying that today use it for both i did not love using it for both um
which is why i'm thinking of migrating it to you know the back into something else i personally did
not love it doesn't mean the industry doesn't love it most not more like all the open source projects i
open use next for both hundred and back end unfortunately i don't personally love it you said next is
expensive to the deployment then why are we using it why are companies using they don't care about the
## [77:30]
expenses they care about seo optimization so that's the answer something expensive doesn't necessarily
mean it's bad right um is socket io supported in front end back end next no socket io in next
back end is a bad idea um front end you can but don't have your web socket server index just don't
if you're getting a web socket server first of all you know this is it won't let you it doesn't make
it very when we reach back end you'll see this let's see that http router doesn't let you create
web sockets um so basically you cannot do it even if you find a weird way to do it don't do it um
yeah next is not next is meant for http back end it's not meant for web socket backing so don't use it
## [78:00]
um in the back end can you explain the water flow thing in react again sure so the water flow thing
in react was basically this okay i said
if i go back to the slides
like read about this like pretty not just a react concept generally even so this is a popular interview
question why was graphical introduced same answer to prevent water falling what is water falling when you
ask the server for something get back a response and only when you get back the response can you ask
for the next thing is what water falling is water falling one after the other after when one thing
## [78:30]
comes a waterfall happens another thing comes then waterfall happens so on and so forth when you have
to send a request that you can only send when another request is sent to before is when you know
waterfalling happens and in our case it's happening because you first need to get index.html inside
which javascript is written like this script tag is added so you get the javascript file then you run
the javascript file then you figure out a chai you need to get the blogs and then you get the blogs and
render them ignore this slash me endpoint so three round tips you have to take to render the blogs versus
the next yes you asked for the blogs you get the blogs directly yes you know so that's the benefit
## [79:00]
what if i want a banner to be above the header of the auth pages only if banner to be above the header
i'm guessing i'm assuming you mean this you want this to be above medium website then you're screwed then
you need to you know you cannot have a root layout that has a medium website then you are maybe there's
a way to figure it out actually i don't know but if i had to guess i mean you can do this this is a weird
hack that i've seen being used um something like this um if props dot you can basically get the
current route here if a route dot starts with if not route dot starts with slash auth only then render
## [79:30]
this else don't end this and you can get the route from i'm sure there's an easy way to get the current
route here so yeah this is how i've actually seen it happen in a place um so you can use this if you
want this is the hack that was done in a company of me um but looks pretty ugly so maybe there's a more
standard way of doing this google it you'll find it um or like the worst case is you don't have
app bar here you have app bar as a separate component that you know you put in your layout.tsx you put it
whatever below here and everywhere else you put it above so that's how you can do it all right good
question these are like you face this issue in production one day and then you know figure out
## [80:00]
hacks like this all right um okay recap layout.tsx what is the analogy of layout.tsx in react unfortunately
there's no analogy i mean you can create layouts in react as well you just have to create them
yourself there is no analogy there's no easy analogy of layouts here in react um the reason they are
introduced or like why you use them is to add some code that wraps the rest of your components for
example a good example here might be let's see if you go to linkedin.com if i go to linkedin.com you
see a top bar that's present on most pages even if i go to the jobs page i see this top bar if i go to
## [80:30]
the my network page i see this top bar it's part of my layout so if you don't want to rewrite the code
of having this app bar in 10 different places is when you wrap everything inside the app bar you say
my app bar on top and everything else will be inside that's exactly what's happening in this
layout.tsx okay you know app bar on top and then anything else gets rendered inside and then
it might happen that this had a bunch of tabs you know it has this network thingy on the left
and then there are a few pages here that you can go to which all render different things
so there you can have a separate layout which has just this part which is shared between
multiple pages that's the analogy of the best way i can explain layouts um all right let me open
## [81:00]
chat one more time because there are too many questions i missed a few
please check your sign-in component since you are using use client there mistakenly there's a button
component not throwing error please check your sign-in component since you're using use client
there mistakenly thus button component is not throwing error
uh i'm not using use i mean remove it from there okay i'm going to remove this
okay removing use client from here oh sorry button should be there sign-in should not be there
## [81:30]
all right let's see now i still don't see another problem but like i'm sorry you i don't understand
the question can you repeat the question sujit what about serverless deployment for nextjs on aws
lambda what about it we haven't reached deployment but yeah you can whatever you can deploy next
applications on in a very in a serverless fashion on lambda on uh maybe not on lambda i'm not sure about
that problem i know nextjs uses lambda code i'm unsure if you can directly deploy next application
lambda i don't think you can do that could be wrong you can deploy on something on aws and like most
## [82:00]
services that you get were cell network deployed in a serverless fashion on the edge try it and show
your speed oh my god give me answer questions on the side one more time we will start we know
okay 30 second break guys
## [82:30]
98 okay it's more exhausting than hearing okay uh not from 404 where did you see there how then how do
websockets on my whole front end nextjs microsoft yeah you have to get a separate service for websockets
if you want to do socket or anything don't put it in your next code try this and show cancel that
page is rendering but this error is in the console there was an error hydrating can you oh you are
doing something extra that i'm not doing in my code can you push your code to github put it in a notion
doc and and paste that next oh yes i have used ejs backend templating jalao okay
## [83:00]
something extra uh seems like you have ejs in your next application which i don't know why you have that
and i'm not surprised it's throwing an error but show me your code i don't know but this is a very
weird pattern basically why do you have ejs in your next application no reason to have it i don't know
why you're trying it but still if you want to try it paste the code this probably is a use case no one
has even tried so i don't know if you'll find an answer for this on google but but you can use
get static props and get subside props in app-based routing uh these were originally present in
nextjs right i don't think you use them anymore i don't i haven't seen them being used in next 14.
um these were used in the pages router back in the not back in the day like six months ago before next 13 was
## [83:30]
introduced so can you use them here do you need to use them here is the question now that you have
this concept of service i mean there might be a way to use them you don't need to use them whatever
they provided you already have like so we'll see this tomorrow but like you can get props on the
server if you go to the slide you you'll see this the last slide uh you don't need them anymore uh
although they might be you know you might still be able to use them you don't need them anymore in next 13.
if you go to the last slide you'll see how you can get
