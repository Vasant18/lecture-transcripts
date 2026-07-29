# 14.2 | Next Backend

## [00:00]
but you know I met a team that's doing pretty well like you know a lot of traditional companies
are being not replaced but you know AI is a lot of startups are able to venture into
I'll see this later on this looks pretty good the UI looks pretty good I don't know what it does
but I'm liking book markets so I'll try to see it later on what I was saying was yeah I see a lot
of AI companies doing something like there's finally a path to become like replace or at least
you know compete with a big tech by building something give Ethereum nice I have a lot of
Ethereum let's see let's see how to prevent slip disk is standing disk enough I think just
activity is better standing doesn't really help I think they're a little bit of a fad yeah all right
## [00:30]
face is not visible for the people who for whom face is not visible it's something on your side
that you have to fix I think if I share screen now it should be visible but I don't know we'll start
at 704 by the way but yeah I've seen this before you know a few people are able to see my face a few
people aren't so you know all right day oh rectangle there you go I did ask that day 17 of asking
to use rectangle let's see I don't have the time today but so here's the thing rectangle app
I am very cautious of you know what apps I'm installing natively on my machine because I
## [01:00]
have a few old stored not old on my machine we have a bunch of private keys in this machine
and an application like this requires a lot of access on your machine so I'm very finicky
in installing machines which is I know I haven't that's the only thing that's stopping me I will
though seems pretty obvious it seems like an audited library I'm thinking it will steal my private
keys but that's why I tend to not install you know libraries that you know projects that require a lot of
access on the machine all right projects.100xdevs.com everyone I have a new track called
next.js server side which is something we'll be going through today let me paste a link in the
chat as well and someone said we can pin messages so let's see can you pin messages I don't have
## [01:30]
access to pin anything here uh yeah sorry sorry I cannot pin it but it's at the top of the chat
right now um please open this yeah you'll be copying over code snippets today so if you have this
open it'll be easy for you to copy them it's 7 of 4 so we can start welcome everyone today is the
backend of next.js um what we did yesterday was a bunch of frontend stuff basically how can you create
components and routing in next.js if you missed yesterday's class today's class will be a little
bit of an uphill battle for you so feel free to drop off and you know first go to yesterday's class
and then come here um if you were in the yesterday's class in today's class would be fine um the goal
## [02:00]
for today is to do some backend stuff in next.js as I said next.js is a full stack framework and that
means you can do both frontend and backend stuff there basically you can create http routes that
return you json connect to a database um and that's what we'll discuss today after today
I think there are just two important things that are left number one middle beds number two
authentication which I'll try to cover in an offline video
if possible if not then we'll do it live next week but my goal or the hope is okay
this way we take out two videos one on middlewares and one on next off and then we should be good to
go um that's enough for next but we should practice a bit more so there are two things that you can
look at after we've done these four lectures that's frontend backend authentication and middleware
## [02:30]
you can look at the code base of app.xs.com this website this is written purely in next.js and
prisma and postgres the stack that we're using so you can start to understand a lot of things
here can think of contributing try to at least understand how the website is built
of course the schema is a little complicated there are 10 different things but effectively
all the code here or most of the code here can be 95% is in the stack that we're learning this week
so I would urge you to actually look at some production code after everything is learned
all right let's get right into it let's kick things off with the first slide and understand about
backends in next.js. next.js is a full stack framework I've said this many times I'm going to say it
again it lets you do both frontend and backend unlike react react you only write frontend
## [03:00]
and then you separately define your backend we discussed this yesterday as well let me
oopsie daisy whenever you're writing react code or the way we have written code until now you have
one separate repository in which you have the react code you have another repository in which you
have your node.js code or your golang code this sort of sends http requests to this guy this is
usually deployed separately this is deployed on you know an ec2 server or a gcp server where is this
deployed this is deployed on a cdn usually that's the standard stack that was followed for years
until server side rendering next.js came into the picture and now next.js is very aggressively
## [03:30]
trying to become your complete framework for doing everything which is why they provide you
backend as well so next.js has both frontend and backend in the same code base you deploy it
together they exist on the same machine and you know you don't have to worry about separate
repositories or separate deployments this means that the same process can handle both frontends
and backends if you look at app.100xrefs.com if you go to the slashed out it gives you a bunch
of frontend but if you go to app.100xrefs.com slash api slash user it returns you json just like
a backend out us you might not see anything here if you're not logged in but if you are logged
in on app.100xrefs.com the same url and in fact the same process in the backend when you
## [04:00]
go to app.100xrefs.com irrespective of what route you are going on if you go to app.100xrefs.com
slash or app.100xrefs.com slash api slash user both of these requests go to the same aws machine
in one case it's returning html in another case it is returning json in fact it is also hitting
the database in this specific second case getting back the data from the database and returning
it to the user so single code base single deployment yet it is able to serve both frontend
backend that's the benefit slash feature of next chess but what are the benefits single
## [04:30]
code base for your frontend and backend no course issues if you remember a little bit
of course now both frontend and backend exist on the same url and when they do you don't
have course issues you don't understand this point ignore ease of deployment deployed to
a single code base you don't have to independently maintain aws i am deploying my ec2 i am deploying
my backend and cloudflare and s3 i am deploying my frontend and if frontend changes it redeploys
there if backend change it redeploys there single code base deploys together if you change
frontend redeployment happens change backend redeployment happens that's the benefit of having
the code base in a single repository before we proceed to backend before we write any
backend code let's first discuss how can you hit an existing backend if you already have
## [05:00]
a backend out there on the internet how would your next server talk to it before getting
to next let's recap how does react talk to a backend server we've discussed this a few
times so hopefully this isn't too difficult but let's do a quick recap of how data fetching
works in react we're not building the backend we're assuming the backend is already out
there there is a url over here if you go to this url it returns you json that looks
like this name hakirath email gives you an email and gives you an address so there's already
a backend server deployed on the internet we just want to see how can you hit this backend
server how can we write some react code today inside this react code we will have a component
## [05:30]
how does that component hit a backend server get back the response and render it on the screen
that is what we're trying to build in this slide just trying to recap how react hits a backend
server effectively what we're building is this link right here if you open this link you'll
see it renders a user card it renders a card which says name hakirath and my email if i
refresh you first see a loader for some time and then once the data comes back you see this
card where is this data coming from hakirath it is coming from this specific endpoint this
data is completely hard coded so it's not like you will see your name over here if you hit
## [06:00]
this specific endpoint you will also see hakirath i will also see hakirath this is just a dummy
backend endpoint how would you write the code for this the complete code is present here on
github but if you've written this already or you know done all the assignments
until now i'm hoping this is very simple to understand okay how can you hit the backend from react
again get back the data and render it like this the answer would be a component like this go
to this component for a second and look at all the things that are happening and then i'll
explain it as well but i'm hoping this is easy enough to look at what's happening here take
30 seconds to look at yourself and then i will explain notice we've gone an extra mile and
## [06:30]
you know added a loader upfront you don't need to add the loader but we've made our website
a little bit college snazzy and you know first you see a loader only when the data comes to
you actually see the data all right 15 more seconds then i will explain but if you understand
use effect if you understand components then this would be pretty easy to understand if
you understand the state variable as well i guess if you understand use state and use
effect this probably is a very simple component to understand spinner is a black box so don't
worry about where this component is there is a component in our code base that creates a
small spinner at the middle of the screen 10 more seconds and then i'll proceed
all right the way i've written this code is again what is this component supposed to do build something
## [07:00]
like this if i refresh i see a loader and whenever the data comes back if i inspect you will see a
network request goes out whenever the network request succeeds this specific slash details request
and i get back the response i want to render it here on the screen the way i've written it is i've
defined a state variable called user data and another state variable called loading user data is of type
user capital u s e r which i defined above if you go through the complete code base on github you'll
## [07:30]
find it over here so if i open the code base on github source components user card.tsx i've defined an
interface at the top okay the user data looks something like this here there was address also i don't see
address here yes we don't need address we're not rendering it so we don't have to put it in the
type just the name and the email are enough which is what the backend route has
i say user data as a state variable loading as a state variable and then i add a effect at the top
what did use effect do if there was an empty dependency array here it would run this code
once it would run this code on mount whenever the component mounts this code runs does axios.get
## [08:00]
gets the user's data and sets it on this specific object akirat the type of user was just name and
email but the backend is returning you so many things it's returning name email and also address
why is this not causing a compilation error why is typescript not complaining if it's not obvious
that means you don't understand typescript very well these checks you give to typescript
user ki shape looks like this only at runtime if something else comes typescript cannot complain
about it typescript doesn't even run at runtime it's javascript which is why the type here
is a smaller type and it still works if you don't understand it it's fine you can peel data
convert this into an any the goal for this slide is to understand even in javascript how would
## [08:30]
you write this component how would you write a website that looks something like this for people
who just joined first a loader then a card you send out a request on mount and whenever
data comes back you set them on these state variables so loading gets set to false which
means the page isn't loading anymore and user data gets set to whatever response you get back
and then if loading is true which means initially initially loading is true you see the spinner
whenever loading becomes false whenever this line of code runs the component re-renders and the actual
card renders this is how data fetching works in react this is how we have built components many times
in react even the blogging website that we had created when you go to the slash blogs page it does
## [09:00]
something similar there's a loader initially and then eventually you see a bunch of blogs the backend is
down right now which is why you don't but you get the idea is this clear if you don't understand this
then things from here are going to be very hard but i'm assuming if you know react this is pretty
straightforward how would you create a card component like this
93% is great so let's proceed just to quickly recap one more time the data flow goes like this you
first hit this url is incorrect you hit whatever week for the specific url you get back index.html
then you ask for the javascript file you get back the javascript file then you hit not api v1 blocks
## [09:30]
you hit the user endpoint and then you get back the data and then you actually enter it that's the
three sort of waterfall steps that happen let's go to the next slide how would you do the same thing
in next.js you might be like i'll do the same thing next.js is what next.js is react only in the
end so i will just define a component similar to this and then i will fetch the data like this just
like react is doing it you can do that but what do you miss out on when you do that you miss out on
the server side rendering parts of next.js the reason to use next.js is okay when you hit the
server for the first time when you ask for the index.html this is your next server and this is the
## [10:00]
user's browser when you send the request you want the thing that's coming back from the server
specifically the html that's coming back to be hydrated to have herkirat and you know herkirat
at gmail.com in the html itself you don't want your first html request once comes back then i send
another request then i send another request and then i put it on the dom you want the initial request
itself to give you back the data you want something like this you want the browser sends the request
give me index.html data give me the user's card page and the server talks to the backend the next.js
server again this we are doing assuming there is a separate backend that already exists so when the
## [10:30]
request comes the next.js server talks to the other backend gets the data puts it in the html and
returns it to the user this is how we want to do data fetching we want to do data fetching on the
server we want the next.js server to talk to the backend server next.js is a framework that does
server side rendering that is exactly what we are doing here when the user asks for this page we want
okay first we will get the data from the backend on the next server put the data in html return it to
the user question is how can you do that how can you do data fetching on the server itself so that
you don't have to worry about doing this on the client you don't have the water falling problem
## [11:00]
you should fetch the user's details on the server side and pre-render the page before sending it to
the user you should pre-render the page here before you send it to the user let's try to build this
together let's see how you would build something like this in next how do you do data fetching in
next first thing you have to do is initialize the next application so i would urge you to try it locally
with me if not that's fine because this is fairly simple but slowly we will be building this into a
complex application so if you want to follow along now is the time if you want to just look at it
that's fine as well um if you want to follow along though initialize and empty next js application
npx create next app at the rate of latest i'm going to call it week 14 to live and then just keep
## [11:30]
pressing enter you can select the default options for all of them this took a lot of time for some
people yesterday so i'll wait two minutes before i proceed but after it happens open this specific
folder wherever you have cloned it in visual studio code
we'll wait for five and a half minutes before i proceed i know a few people i'll take some time to
## [12:00]
clone so time to chill any questions i'll open chat we'll restart in like a minute or so
will this lead to more merge conflicts for devs you could not really the back end code is very
separate it's written in separate files it doesn't matter it's equal amount of merge conflicts
um so if you have credit is not being assigned on cms then just proceed with it the rule of thumb is
if you don't get assigned for two days then you do it oh wow i will have to look at this um after the
class but last question comes to this we're doing bangalore probably middle of this month
## [12:30]
i'm uh trying to stick to questions related to the class for now we'll do an ama at the end or like
whatever faqs all right 30 more seconds and then we proceed guys um just try to initialize an md
nextjs application on your machine and then maybe do the next step as well if it just worked for you
all right for the people for whom it's not yet tuned it will happen initially and then just follow all
## [13:00]
the steps from here to here i'm just going to you know do the same here is nothing you can just copy
and paste them so it shouldn't take you too long whenever it happens if you've done that you should
see an empty nextjs application here the first thing to do always is to clean it up what do i mean by
clean it up go to app.tsx oh sorry page.tsx the app slash page.tsx the first route that renders
when you go to the landing page and clean it up just like in react we used to clean it up here also
remove all the default code that they give you in page.tsx or specifically app slash page.tsx remove
## [13:30]
it all and replace it with a simple div that says hi there and the same for global.css so go to
global.css and remove everything below tailwind keep these tailwind glasses everything else removed from
the code base take 30 more seconds what do you have to do global.css remove all the extra css page.tsx remove
everything here maybe start the process and also make sure you see hi there on your screen
so npm run dev to start the process then make sure it actually works let me quickly recap the steps
## [14:00]
number one clone the repository locally command to run is
Thank you.
## [14:30]
Thank you.
## [15:00]
Thank you.
## [15:30]
Thank you.
Cool.
So, what do we want to do?
We want to build a similar website, but in NextGES, we want a similar card website, but
we want to follow this pattern.
Whenever the request comes, from the backend, we want to send a request and get back the
response by backend, I mean, from the NextGES server.
So, the way to do that is if you go to the next step right here, you don't need to clear
## [16:00]
layout.tsx, just add.tsx and the CSS file.
Next up, install Axios, the library that we're using to hit a backend server, so npm install
Axios is the next step.
And then, define a function that actually hits the backend.
We wrote this function in the last slide as well, but we wrote it in the component.
In the component, we were writing an Axios.get inside a useEffect.
Now, write the same thing here, but in a function, in page.tsx, I repeat, in page.tsx itself,
## [16:30]
in the top level page handler that we have here, either paste this function or write it yourself.
It doesn't matter.
It just does an Axios.get, gets all the data from here and returns it to whoever is calling
it.
Very simple function.
If you want to write it yourself, you can.
If you want me to write it, I can write it myself as well.
You can write Axios from Axios.
So, import this library.
Async function.getUserData.
## [17:00]
Alright.
Just write a function like this.
That actually hits the backend.
We are not calling the function yet, just describing the function.
And make sure the URL is correct.
Breathe in for the next 10 seconds, because something new, interesting, and very mind-boggling
is coming in the next 10 seconds.
After you have written all of this code, breathe for a second, and then, you are going to
see something very counterintuitive on the screen.
It felt very counterintuitive to me also, the first time I saw it.
Make this component async.
This is a component, which means a function that returns a div or some HTML.
## [17:30]
You are saying make this an async function.
Yes.
Make this an async function.
You are saying create an async component.
Yes.
Create an async component with me.
Do they even work?
Is there a concept of an async component?
Not in React.
Not in next also for the longest time, but now very recently next supports asynchronous
components, which basically means you can actually do asynchronous operations at the top of your
component.
I can write something like const user details equal to await get user data.
I can write code like this and it will not complain.
Can you do the same in react?
No, you cannot.
## [18:00]
React does not have, unless something recently was introduced recently.
React has no concept of an asynchronous component, but next.js lets you now at least define asynchronous
components only in server components.
I repeat, if this was a client component, then you cannot do this.
If this is running on the server, which means the default component, then you can write code
like this.
And then you can simply be like user details dot email, you know, user details dot name.
This looks very counterintuitive to look at the first time, especially if you've done react
for years.
If you've done react for years, this might feel very weird.
If you have not done it, then you know, you might not find it as weird, but asynchronous
components are a thing.
## [18:30]
And this is the, believe it or not, the standard way to now create components and do data
fetching in next.js.
If you want to ever fetch data and then use that data in a component, you fetch it at
the top of your component like this.
Do you understand the syntax?
It would not wait.
Let's try to run it.
Let's experiment with it a bit.
And then we'll recap it again.
Let's try to run it locally.
NPM run lab.
If I open this.
I see.
Hi there.
Harkirath@gmail.com.
Harkirath.
Notice one thing.
If I click on inspect and open the network tab and refresh the very first index.html that
## [19:00]
comes back.
It has harkirath@gmail.com.
It has Harkirath.
I have server side rendered the component.
I have followed this specific architecture.
My browser sent a request and my server got the data.
Put it in the HTML and returned it back to the user.
If you look at the code again.
What does the code do?
It says anytime a request comes to this page.esx.
Anytime the home function wants to be called.
## [19:30]
I will first fetch all the user details on the server.
This is a server component.
Which means these details are being fetched from here on the server.
And then being rendered which means being put here and then being returned to the end client.
This is how we are doing.
Server side rendering.
We are not going through the whole water falling process.
And if you look at it.
This component is a hundred times cleaner than all the code we have written for React.
This was the React code.
That does the same thing.
This is the Next.js code now.
That does the same thing.
You get the user's details.
You render them.
You look at the website.
It does work like you would expect it to work.
Do we understand asynchronous functions?
## [20:00]
But more specifically asynchronous components in React.
So in Next.js.
88%.
Good not great.
Let's see what else this slide has to offer.
Prettify the UI.
So let's quickly prettify the UI.
So basically means I have already written a bunch of CSS.
Copy it and paste it here.
And then let me open chat for just a minute.
And try to answer some questions.
Or maybe just post your question in Q&A if you are stuck.
Or everyone else.
Just prettify the UI a bit to make sure it looks very similar to your UI.
You know, the original UI.
For the people who have some specific questions.
Shouldn't we fetch data in recoil selector for editing feature?
Yes.
That's the whole point, right?
Should you put this in recoil?
You cannot do that very well on the server.
Which is why if you want to use recoil, then this might not be the best architecture.
So, if you want to use recoil, then this might not be the best architecture.
So, if you want to use recoil, then this might not be the best architecture.
So, if you want to use recoil, then this might not be the best architecture.
So, if you want to use recoil, then this might not be the best architecture.
## [20:30]
So, if you want to use recoil, then this might not be the best architecture.
So, if you want to use recoil, then this might not be the best architecture.
But if you want to use recoil, then this might not be the best architecture.
But if you don't need recoil very well.
You probably don't need it here because it's a simple component.
When you do, then it will be a little bit harder for you to do these things on the server.
That's a good question.
Why can't we do ASIC in React?
React does not support.
It does not return to do things like this.
This is just a new pattern, a new architecture that Next.js thought that this is a great way
to do, you know, entering.
Instead of ASIC components, can't we use get server search?
It looks very similar to the original UI.
It looks very similar to, you know, the original UI.
For the people who have some specific questions, shouldn't we fetch data in recoil selector
So why can't we do ASIC in React?
React does not support.
It does not return to do things like this.
This is just a new pattern, a new architecture that Next.js thought that this is a great way
## [21:00]
to do, you know, entering.
Instead of ASIC components, can't we use get server side props?
That was how things were done before next 13.
You used get server side props and put the data into these props.
This is the fresh way to do it.
You can do that as well.
We have covered that in the last cohort.
I'm happy to put videos already there.
But this is the fresh new brand new next 14 right out of the oven way to do it.
How do we do state management is something we'll cover this week.
Not too difficult, basically.
You have to convert it into a client component, I feel, if you want to, you know, take this
and put it into a state variable.
It's a little delete earlier how you use state management, but we'll cover it.
How to show loading in Next.js?
Very good question.
That's exactly what we will cover next.
So let's try to move to the next slide and try to cover.
## [21:30]
We didn't put the original React website, first had a loader, then had this.
But your localhost 3000, the next application that we have created, there is no loader.
In fact, you should have had a question over here.
What happens if this takes a long time?
This is a back-end request.
What if this back-end request takes 20 seconds?
What if, let me add an artificial delay here.
So this line adds an artificial delay.
How it does, some of you might not already understand, we discussed this.
This is like a making, not making the thread sleep, but pausing execution for 5 seconds,
## [22:00]
and then proceeding here.
So what if, what am I trying to do?
I'm trying to simulate, okay, what if this function took a really long time?
Let's say 5 seconds or more.
How would this next year's application change?
If I go here and press enter, 1, 2, 3, 4, 5, 6, now the actual question, and then you see it.
So what's the problem here?
The problem is, okay, during this time that the request is going out, the user sees nothing.
Ideally, the user should see a loader, which is something that someone asked in the chat as well.
So how do you add a loader here?
How do you make sure?
Okay, the user at least gets back the loader.
And you know, you don't make them wait for such a long time and keep them stuck.
## [22:30]
And the answer is something that next now provides you out of the box, which again is an opinionated thing.
Just how layout.tsx is opinionated.
Page.tsx is opinionated.
Another thing that next.js team has an opinion on, whatever route you think is going to get stuck, add a loading.tsx there.
If you know, there are operations at the top of the component that are going to take a long time.
While they are rendering, while they are being fetched, layout, sorry, loading.tsx is what will render.
I repeat.
During the time that this await call is happening, loading.tsx will get, whatever is rendered here is what will get called.
## [23:00]
So if I export default function, something like this.
If I create a fresh file, call it loading.tsx and export a function over here that says loading.
Next.js will render this until this page actually loads, until this await operation executes.
So if this is stuck for 10 seconds, you will see a loader for 10 seconds.
Let's see if that actually happens though.
If I go back here and refresh for a very brief second, you see loading over here.
## [23:30]
If I add back the artificial delay, so if I go back here and add back the artificial delay that was here.
Now for the first 1, 2, 3, 4, 5, 4, however many seconds, you see loading.
And then you see the actual cut.
So this is something you probably want.
When you know an operation is going to take a long time specifically, you have an asynchronous operation at the top.
There's also some code to rectify the loader.
It's like feel free to copy that so that you have a slightly cleaner loader.
But do we understand the significance?
There you go.
Loading dot, dot, dot.
And then the actual page.
Do we understand the significance of loading.tsx?
## [24:00]
It also provides you a bunch of other files.
So this is just loading.tsx, layout.tsx and page.tsx are just 3 files.
There are other files that you can put here that have some significance.
But these are the sort of the packed ones that you should know of or slash you will use most often when you're creating a website.
Do we understand the significance of loading.tsx?
Can you create it in every sublout?
Yes.
If you have a different route slash blog slash something, and that has an operation that will be asynchronous at the top of the file, then over there you will do it, so on and so forth.
All right.
Cool.
88%.
Good, not great.
We will proceed either way.
But I will take questions at the end.
## [24:30]
So we need to defer questions at the end.
88% is good for us to proceed.
Loaders in next is done.
Let me quickly recap everything we have discussed in today's class.
Number one.
Next.js is not just for frontend, but also for backends.
We haven't reached backends yet, but you can use Next.js for writing a backend of your own.
Number two.
Recap of data fetching.
We understood how data fetching happens in Vyac.
And this was the answer.
Then we understood how data fetching happens in Next.
Specifically, if you want to defer all the server side rendering.
If you want to make sure, okay, all the backend calls happen here on the next.js server.
And then you finally return something to the user.
Then finally we'll learn about loaders or skeletons in next.js.
How you can use them to render some basic data on the screen until the actual data comes back.
## [25:00]
Step five.
Introducing API routes in next.js.
Now is when we actually write some backend code.
How we'll understand why you do not need Express anymore.
Why do you do not need Cloudflare workers anymore.
How can you write real backends in next.js?
Next.js lets you write backend routes just like Express does.
This is why next.js is considered to be a full stack framework and not just, you know, a frontend framework.
The benefits of using next for backend include code in a single repository.
Both frontend and backend exist in the same repository.
All standard things that you get in backend framework.
Yeah, I don't know if this is a benefit, but like, yeah, basically you can create HTTP routes,
## [25:30]
get the headers, get the body, return the response, connect to the database, all that jazz.
Server components can directly talk to the backends.
This is a point that will eventually completely ignore for now, but the component that we had written here,
as you saw right here, it directly was able to hit another backend.
Similarly, if you write your own backend code, you can sort of talk to it directly over here,
but we'll get there when we get there.
So that's what we'll understand next.
We'll understand how can you write backend in an next.js application.
Let's move the backend into our own application.
Right now we had a Cloudflare backend that we were using this specific route right here,
week13offline.kelettechnologies.worker.dev.
This code was deployed on Cloudflare workers written as a specific,
## [26:00]
not specific, written as an independent backend project.
Now we will try to write the same thing in our next.js application.
We want to introduce a route that returns a hardcoded user value for now.
We're basically creating the same thing.
This specific endpoint that returns a hardcoded name and email.
Eventually we'll see how you can connect to the database to 10 different things.
For now, just creating a simple route that returns, email harkira.gmail.com and name,
whatever your name might be or my name, doesn't matter.
Introduce a new folder called API.
So here comes a convention to follow.
If you want to return JSON from your backend, if you want to, or even text from your backend,
## [26:30]
if you want to create a backend route handler, you will create it inside the API folder.
Again, an opinion that the next.js team has.
If you want to write backend routes in next 13, again, all of this is next 13.
Even in the old pages router, you have to create an API folder.
Today also the most modern thing that next.js advertises is if you want to write backend code,
first create an API folder.
So that's the thing we have to do next.
Inside app, create an API folder.
Again, these are all opinions that you have to follow.
If you are using next.js, you have to follow what opinions they have.
That is why it's considered to be a highly opinionated framework.
## [27:00]
If you want to write backend code, you write it over here, right?
Inside API is when you start to create a folder structure.
If I want to create a user route, then I will have to create a user folder over here.
And then inside this user folder, rather than adding page.fm,
I will add a route.ts.
I repeat, do not add page.tsx.
This is no longer a page.
This is what?
This is a route handler.
And hence we have to write route.ts, or the name of the file needs to be route.ts.
Akir, this is the standard folder structure.
Yes.
Akir, can you show me a different repository?
Yes.
If you go to code 100x/cms, you go to source app, you will see there's an API folder.
## [27:30]
If you go to API, you will see all the backend routes that we have.
If you remember in the beginning of the class, I showed you this specific route.
app.100x.com/api/user.
The code of this resides where?
It resides in app/api/user/route.ts.
So this is the folder structure to follow when you are creating your backend of your application.
Alright.
Cool.
Let's try to complete the assignment.
The assignment was, return a simple username password.
And again, the convention to follow or the opinion to follow here is, okay, they say, if you want to create a get handler for /api/user, you have to export a function called get, which does all your database logic.
## [28:00]
And then eventually returns a response, which can be JSON, can be stream.
We need response.
Which will have username, herkirath.
And sorry, email herkirath.
And name, I'm missing something here, response.chson.
This is how you would write a route handler.
How do I get the headers?
How do I get the body?
You get a request object over here.
## [28:30]
You can use this request object to get the body, the headers, the query parameters.
We don't need any of them, which is why I haven't written them.
Eventually we will need them.
And then we use the request object as well.
This is how to write a route handler in next.
How do you write it in express?
You write app.get/api/user.
Something like this.
This is how you would have written the same thing in express.
And this is how you will write the same thing in express.
And this is how you will write the same thing in next.js.
You will, rather than defining this as a string, you will create an API folder inside which
you will create a user folder inside which you will write route.js.
And then here you will export a get or a post or a put or a release.
And then you will export a get or a post or a leave.
You will create an API folder inside which you will create a user folder inside which
you will write route.js.
And then here you will export a get or a post or a put or a leave.
And then you will export a get or a post.
And then you will create an API folder inside which you will create a user folder.
So this is how you will write the same thing in next.js.
You will, rather than defining this as a string, you will create an API folder inside which
## [29:00]
you will create a user folder inside which you will write route.js.
And then here you will export a get or a post or a put or a delete based on what method
the specific function hat is.
Let's try to run it.
Let's see if it works.
And then I'll open the poll one more time.
So save this and then we run npm run dev.
And if I go to /api/user, I see some hard-coated data.
Eventually we'll do 10 different things.
But do we understand this much?
Do we understand the thing that I showed you initially?
Okay, the back-end cannot just serve front-end.
It can also serve back-end routes as well.
Return JSON data, text data and you know, connect to a database all that jazz.
## [29:30]
Let me open the code one more time.
This is the code that I have written.
api/user/route.js exports a get function.
If I want to write a post handler, I can write post over here.
And now if I go to post 1 and quickly try to send a post request to localhost:3000/api/user.
It returns me the same thing.
If I try to send a put request, it will say a route doesn't exist.
4 or 5 method not found.
But if I export a put over here, and then send it, then it does work.
So this is how you create your route handles.
## [30:00]
10 different things we need to understand.
How do you create a middleware?
How do you do authentication?
How do you get body?
How do you get headers?
We'll get there.
But do we understand how to write back-end routes for now?
There we go.
Great.
So 91% is great.
Let's proceed to slide number 6.
Let's move the back-end to our own website.
This is done.
Let's proceed to...
Oh yeah.
The one thing we've missed is, now let's make the front-end talk to it.
Let's say, we want the front-end to now talk to our own back-end.
We don't want it to talk to the cloudflare worker.
We don't want it to talk to the cloudflare worker.
So what change do you have to make?
Go to page.tsx and just replace this with your own route, which is http colon slash slash
localhost colon 3000 slash API slash user.
This is wrong.
This is not the right pattern.
We'll eventually fix this.
But for now, just send a get request.
And then you refresh.
## [30:30]
It should just work.
Happens very quickly.
There's no loader as well.
Do we understand this?
Can we just made the client-side code change?
I'm assuming it's straight forward.
So I'm not going to go deep into it.
This is wrong for a few reasons.
I can give you a gist of what I want to do.
If you want the front-end talk to it.
The front-end talk to it.
Let's say, we want the front-end to now talk to our own back-end.
We don't want it to talk to the cloudflare worker.
So what change do you have to make?
Go to page.tsx and just replace this with your own route,
which is http colon slash localhost colon 3000 slash API slash user.
The user sends me a request and I send another http request to get the data.
And then I respond back to the user.
I could have simply returned username and password here.
But we'll eventually fix this.
So don't worry if you don't understand why this is bad.
So don't worry if you don't understand why this is bad.
So don't worry if you don't understand why this is bad.
And eventually there's no loader as well.
Do we understand this?
Do we understand this?
## [31:00]
Do we understand this?
Can we just made the client-side code change?
I'm assuming it's straight forward.
So I'm not going to go deep into it.
This is wrong for a few reasons.
I can give you a gist of why this is wrong.
But we'll eventually fix it.
It is wrong because you're sending a request.
The user sends me a request and I send another http request to get the data.
And then I respond back to the user.
I could have simply returned username and password here.
But we'll eventually fix this.
So don't worry if you don't understand why this is bad.
This is great.
We have a basic full stack application working in Next.js.
Next up, we'll understand and create a real front-end for a sign-up page.
What have we done?
We have created this page right here, the card page.
## [31:30]
But the user is hard-coded.
We need the user to be actually signed up.
We need a database where all the data needs to be stored.
So next thing is that we're going to create a sign-up page.
But it's 7:47 and I want to make sure.
It seems like a free class to me at least.
So should we take a break?
Yes or no?
If we take one, we'll take it until 8:00 p.m.
Should we take a break?
Yes or no?
I'll open chat and get a break.
Pretty mediocre result, but let's restart at 7:55.
So that's a seven minute break.
I'm going to open chat until then.
If you want to drop off, don't want to take a break.
The things that we'll discuss after this, we'll be writing some more code.
The important thing we'll discuss is how do you introduce databases to Prisma
## [32:00]
and then server actions.
These are the two big things you will miss if you don't want to attend the rest of the class.
You can come back to the video if it feels slow.
Databases and server actions, everything else is just practice.
So if you want to drop off, you'll need to.
If you want to just take a break, that's fine as well.
I'm going to open chat.
All right, a lot of questions.
Okay.
How do we know if website is using Next.js?
That is a good question.
Yeah.
So this is how I try to reverse engineer websites.
Let's say I have a competitor.
I want to look at their website.
Let's say, what's a good full stack website?
LinkedIn.com.
If I want to see what are they doing?
I'll go here, click on inspire, click on network.
The way to usually reverse engineering websites is, okay.
## [32:30]
You know, what are their API routes?
Where do they get all these posts from?
Is there an API slash, you know, API slash posts endpoint here that they're hitting?
And if I can find no such endpoint, it means they're doing server side rendering,
which means they're either using Next or some other server side rendering framework.
That's how you would figure out if a website is using React or not.
If they're using React, then you will find a post request here to slash API slash posts
that returns all of this in a JSON format.
If you cannot find it, that means they're doing server side rendering.
Motion doc.
To write back in code, we only need to create a .js file.
And a folder is not necessary to recreate it API.
## [33:00]
The only condition is it is convention for this to be slash API.
But even if I create this over here, let's say I do a app slash random slash user route.ts.
And inside which this, if I write the same thing, if I restart.
Now, if I go to the slash random route, it does return this.
So it is just convention for it to be API slash user.
You can define it in a separate folder as well.
As long as it is route.ts.
If it is page.tsx, then it's a front end.
It will be interpreted as a front end.
If it is random.
## [33:30]
If it is route.ts, then it will be interpreted as a back end.
Good call out.
Off topic.
If we work remotely, then should we invest fully in crypto and make our investment independent?
Pretty off topic here.
I don't know.
No, I mean, depends on you.
If you want to do.
I don't have a good answer.
No financial advice here.
So what's the difference between actual server backend where our node.js code is written.
And server for SSR in next.js.
They're going to be on the different hosts.
Like we node.js run this thing.
And React is on this thing.
CDN.
Can you please explain it once with the help of a diagram?
How does it work?
So what's the difference between actually?
Okay.
How does a React application get deployed?
## [34:00]
Number one.
If this is your GitHub code over here, you will have two folders.
One called front end.
Another called back end.
This will have your node.js code.
This will have your React code.
You will take this React code.
You will put it.
You will run npm run build on it.
It will give you.
You will take the React code.
Let's say on your local machine for now.
You will run npm run build on it.
## [34:30]
And it will give you some HTML, CSS and JavaScript files.
You will take these final files, not this.
You will take these final files and put them on let's say S3.
This is how we've discussed to do deployment in the AWS class.
Once you've put this code on S3, you will create a CDN,
which means in case of AWS, a cloud front distribution.
You will get back a URL that looks like abc.cloudfront.net.
And you will tell the distribution.
This is the place where you will find your HTML, CSS files.
Now, if anyone comes to this URL, they will hit the CDN.
## [35:00]
If the CDN has that file cached, it will return it as such.
If not, it will go to S3, find the file and return it to the user.
So the front-end is independently deployed.
If this is the world map, the front-end is deployed in a bunch of,
or it's deployed in a single S3 store.
But there are a bunch of cloud fronts or a bunch of CDNs
that actually serve the front-end.
This is just the front-end.
The back-end, go back up a bit.
I said GitHub has two things, front-end and back-end.
How do you deploy back-end?
It's a simple, let's say node.js application.
You can deploy it on a single machine, let's say here in the US,
by running node index.js, let's say.
## [35:30]
So your back-end runs over here independently.
Front-end is sort of deployed all over the world.
Can you scale back-end?
Yes, you can put back-end in 10 different places, auto-scale it, all that just.
To kick things off simply, you have it in a single place.
Whenever user comes to your front-end, they get it from a CDN.
When they get the front-end, they send a bunch of back-end requests to this server over here.
What are the posts that exist on LinkedIn?
What is my user details?
So on and so forth.
This is how back-end deployment happens and front-end deployment happens.
Next.js, the deployment is very similar to the back-end part of a react plus node application.
Just how you had deployed the back-end over there, you would almost similarly deploy Next.
## [36:00]
Because Next is effectively running an HTTP server only.
This is why I keep saying you cannot really distribute this via a CDN.
Because Next.js, even though you can think of it as an HTTP server, only it has a special property.
It doesn't just return JSON.
It also returns HTML.
So it's effectively an HTTP server.
You deploy it just like you deploy any other back-end application.
Which means you can either deploy it on an EC2 machine here.
But what is the popular way?
You deploy it on what are called edge networks.
Which means very similar to CDNs, only these don't cache a lot of requests.
Because, you know, every user might have a different set of posts they see.
If I go to LinkedIn, and you know, I get back all of these posts.
## [36:30]
I don't want someone else to get the same posts.
Which is why, you know, you don't really cache data in case of Next.js.
That's the longest answer to your question.
How is server client-side?
How is it server client-side?
How do you describe that?
What 100x devs front-end back-end are the same machine at EC2?
What about databases?
Good question.
How did I discuss this week?
Databases are not on the same machine.
For most applications, you should...
Not most, like, almost always, however.
If this is the world map, one more time.
## [37:00]
If this is the world map, you can deploy your application over here.
If it goes down, it's fine.
If the server itself destroys, it's fine.
You bring it back up in an hour.
If your database is deployed over here, right?
In case the server goes down, the file system gets lost, you're pretty much screwed.
So, usually, almost 99%, you will never self-host your database.
You will use either me on something called RDS that AWS gives you, or you will use, you know,
AVN or whatever.
You will use a third-party service who's having a lot of replication to make sure your data doesn't get lost.
So, 400x also, and generally also.
You try your best.
Firstly, the database will be deployed completely separately.
Secondly, you don't necessarily, usually deploy it yourself.
## [37:30]
You go to someone and deploy it.
That's how you deploy it.
All right.
Let's have our time here.
So, let's proceed.
We will happily take questions at the end.
We have a lot to cover, but let's try to cover as much as we can by 45, and then I'll open it for questions.
All right.
Cool.
We have written a get endpoint, and we have hit that endpoint from the front-end as well, or the component as well.
We have some version of full stack right now.
Let me go over the code one more time.
What does the code look like?
A top-level page.tsx.
What does it do?
It returns a simple card, which renders the name and the email of the user.
## [38:00]
And it fetches all the user's details from the same server by hitting an API endpoint, api/user.
Where is the handler for this?
It's currently in api/user/route.ts.
It's a simple get handler that returns some hard-coded value.
What do we see by the end?
We see a card like this on the screen.
First we see loading, then we see the card.
Next up, let's create the front-end for something that actually goes to a database.
Let's write a simple application that gives you a sign-up page where you put your details,
and they finally reach a database.
That's what we need to do next.
So first thing you have to do, create a front-end for your sign-up page.
So simple card that, you know, gives you a username field, a password field and a button.
## [38:30]
For that, discuss this yesterday.
Try to code it yourself if you're coding along.
What do you have to do?
Create a folder called sign-up, inside which you had a page.psx file, which exports a default function.
That returns, you know, 2 input boxes.
This is a very ugly basic sign-up page.
Take your time and write it.
I'm going to give you guys a minute to do it.
You can also copy it from the slides.
## [39:00]
There's a very pretty one that I've already written here.
So if you want, you can copy this.
If not, you can write it yourself.
I would just copy it.
Take 30 seconds to copy, to write it, but then let's structure it a bit better.
So, so yeah, take 20 seconds to write it like this maybe.
And then we'll structure it a little bit better.
We'll create a separate components folder.
There are a few reasons for it.
That's why what I've written here in slides.
Let's follow the slides.
You can write it here as well completely.
But eventually we have to, if you might remember, convert this into a client component.
## [39:30]
And you can convert this into a client component.
But let's not do that.
Let's create a separate component where we write all of this.
So after you've written an ugly version like this.
Take 10 more seconds.
Write this ugly version.
Then we'll try to structure it a little better.
If you've written the ugly version already, try to open it in the browser and make sure it works.
Username field, password field and a sign up button.
Alright.
Now, what you can do is create a separate components folder inside which you can have signup.tsx.
## [40:00]
This is just help you structure better.
This is something we discussed yesterday.
It's generally a decent idea to, you know, put your signup component or generally all components in a separate components folder.
I've already written a very pretty version.
So you can copy it from the slides.
If you go to the seventh slide, you will find a toggle that says code, create component/signup.tsx and then code.
You can just copy this code and paste it here.
This is a very simple component for a signup card.
I need to wait for five seconds, maybe 10 seconds and then I'll proceed.
Alright.
Now that you've created this signup.tsx component, use it directly over here rather than, you know,
## [40:30]
writing all the logic over here.
Import signup from @/component/signup and use it over here.
Just structure your project a little bit better.
Give you guys 10 seconds.
If you chose the default import, it's fine.
Just, you know, use dot dot slash.
That's fine.
If you want to fix it, you can fix it by adding this in tsconfig.json, but it's fine.
Don't worry about it.
Alright.
Step one, create the component.
Step two, convert this signup.tsx into a client component.
## [41:00]
Why?
Because it will have a button on click handler.
So you need to make sure this is a client component, else you will see an error.
Step three, add the on click handler.
Let me take a pause here.
Feels like I said a lot of things too quickly in this specific slide.
Are we doing good or shall we pause?
We can take it slow.
We can just do less.
We can do offline.
We're not doing good, right?
Yeah.
That's what I felt as well.
So let's take a breather here.
I think too many things happen too quickly.
I think too many things happen too quickly.
Are we doing good?
Or shall we pause?
We can take it slow.
We can just do less.
We can do offline.
We're not doing good, right?
Yeah.
That's what I felt as well.
So let's take a breather here.
## [41:30]
I think too many things happen too quickly.
Okay.
Okay.
So let's take a breather here.
Okay.
Try to breathe for a second.
We'll re-initialize the whole project and do everything again.
Take a pause over here.
It's okay.
We have another hour.
We also have more, you know, offline videos covered in more structured fashion.
All right.
Bunch of questions.
Repeat.
Yes, we will repeat.
We'll go from the top.
But let's talk for five minutes.
Again, if this feels a little too casual, then people will drop off.
You will have the recording also.
Cover everything from here in an offline video.
So whatever we're covering from here, I will recover in offline video.
I think the class is going a little dilly dally.
All right.
Let me answer some random questions.
Some basic questions.
Check Q&A.
That's a good point.
Okay.
## [42:00]
in an offline video, I think the class is going a little daily, all right. Let me answer some random
questions, some basic questions. Check Q&A, that's a good point, let's check Q&A. Design versus
development, great question. I'm going to answer these until 8:05 and then we will restart from the top.
We'll write everything from the top, all right. Development versus design, the answer is, you
probably want to do only development. It's a decent job opening though, if you don't design well.
## [42:30]
So then development is not the worst thing in the world if you want to, you know, be had as a
niche engineer, all right. Cool. One more question let me take. I'm checking Q&A by the way. Explain
the current file structure. I will write the current file structure from the top next, so you know,
you can follow along one more time. One post it doubts. How microservices architecture is done in
Next? It is a monolith unfortunately. Everything is in the single repository, deployed together,
there is no microservice. Yeah, Nexus is not the most microservice friendly framework. How will you
deploy Next.js application to Kubernetes in a pod to compete, to complete pod to front-end and
back-end? How is it? You would deploy a Next.js application just like you would deploy any
## [43:00]
Node.js application on Kubernetes. There's nothing extra you have to do. It's just a server that's
running, right? Only it's returning you some HTML CSS from time to time. All right. We took a breather.
Let me, what did we discuss today? We are learning about Next.js and forget everything I told from the
beginning. We are just trying to create a simple signup page for now, so we can understand databases. We can
understand how you can create a signup page that takes some data from the user, puts it in a database.
For that, let's re-initialize the next repository. Let's go from the top and try to create a fresh
repository. Step number one is npx create next app at the rate of latest, which means create a fresh
## [43:30]
Next.js application. Press enter. I'm going to call it week 14 one more time and then select the default
options for the person who hadn't selected imports. This is your time to select. You know, this is over here.
We're going to open it in Visual Studio Code as well.
## [44:00]
All right. Fresh empty Next.js project has nothing right now. Global.css clean everything up.
App.page.tsx clean everything up. That's step two.
Oh, yup. I wasn't sharing my screen, was I? Sorry about that. Cool. People were telling me.
People were telling me. Sorry about that. All right. What did I do? Step number one,
## [44:30]
created a empty Next.js application. npx create next app at the rate of latest. A fresh empty
application. Do this number one. Number two, clean up page.tsx and global.css. Make sure you have a
very basic application running which you have high there. Okay. 30 seconds. Do this quickly and then
we'll proceed. What are we supposed to do? We're supposed to create a sign up page that's able to
put data in a database. 20 more seconds. All right. If you did everything right, you should see a sign
## [45:00]
up page that looks something like this. Sorry. You should see a empty header page. Next up, we want to
create a sign up page that the user can come to. For that, first you have to create a sign up folder
inside which you have to create a page.tsx file. So this sign up folder slash page.tsx file are
the next steps. Creating a very basic sign up page. And this should export a default function
## [45:30]
which will return a sign up component that we will define very soon. All right. Step number two,
creating app slash sign up slash page.tsx and exporting a default function over there
That returns a sign up component that we will render very soon.
Next up, create a global components folder inside which you create signup.tsx. And over here,
copy the code from the notion slide. So you have a very basic sign up page. If you want to create it
## [46:00]
yourself, you can do that as well. You can export function sign up, which returns a div, which has an
input box, a bunch of buttons and a few state variables like username and password. So you can
create this yourself or there's a very pretty one already available in week seven point number one.
This one right here, the code over here. So you can just copy this over and paste it here.
Going to wait for five seconds. Oh, not five seconds. Wait for 30 seconds until you write this component
## [46:30]
and import it in page.tsx. All right. Take 30 seconds. Have a basic signup page on your site.
So if you go to localhost.com 3000 slash signup.
One more thing you have to do is make this use client. I forgot that. There you go. Make sure
you have a use client at the top of signup.tsx else it will give you the same error that we saw
yesterday. This needs to be a client component because we're using use state over here. All right.
20 more seconds and then I'll proceed. I'll take you through this component, how it is written,
## [47:00]
what it is doing and then eventually we'll try to build up to how you can take this data and put
it in a database. 10 more seconds and then we'll proceed. All right. Let's look at this signup
component. What does it do? Number one, it defines two state variables, username and password. Then it
has a bunch of styling to make it very pretty. Then it has two inputs, a username input and a password
input. Anytime they change, we set the username state variable or the password state variable. So
## [47:30]
these two get populated based on what is being put in this labeled input. If I go over here and type
ASDSG or something here, these values reach these state variables. Finally, on the button click,
what do we want? We want a request to go out to a backend server. We want to send a HTTP request.
So here is where you have to number one, import axios. So run npm install axios and number two,
send a post request over here, axios.post http colon slash localhost colon 3000 slash api slash user,
## [48:00]
let's say. Make sure you're importing axios on the top of your file as well. After use client,
make sure you have use client over here. When we are sending the request, we need to send the user name
and password in the body as well. The server needs to get the username and password and actually, you know,
put them in the database. So make sure you're sending this data along. Cool. Write this much code and then we'll
proceed. What have I done written a basic component, which has a user name and password field that are
being populated by these inputs. And then when you click the button request goes out. If I save this,
## [48:30]
if I go here, refresh, make sure it's running and then refresh.
If I go to the network tab, put some data here. I click on sign in, it should say sign up. I see a
request that goes out to slash api slash user. There's no handler there, which is why we see
404. But if you look at the payload, I am sending the writings to the backend. What do we have to do
next? We have to define the backend route handler. So api slash user should have a post handler next.
How can we do that? App slash api slash user slash route.ts. If you want to write any backend route,
## [49:00]
you have to create a route.ts file. And where do I want this route to exist? On slash api slash user.
So I created an api folder inside which I created a user folder inside which I created a route.ts file.
Here I export a function called post, which now we need the request object for this. And the type of
this is next request, which comes from next slash server. And here I need to somehow extract the
body. And then finally store the body in the database and then return to the user response.json
## [49:30]
message. You are logged in. This is what we want, right? For now, since we don't have a database,
let's just extract the body. The way to do that here is body equal to await vec.json.
Make sure this is an async function. And then let's just log the body to make sure it is reaching
the server. Eventually we will put this data in the database, but let's try to just log the body and
make sure it actually reaches the server. Cool. Try to write this code. Take 30 seconds. Let me paste it in
## [50:00]
chat as well. Although it's very hard to copy from chat from what I know. Where is this code hosted?
It's in api/user/route.ts. Use router is giving an error. So if you are importing it from the wrong
place, you need to import it from next slash navigation. You're importing it from next slash
whatever. But we did not reach there. Give me 10 seconds. We'll reach there very soon. All right.
10 more seconds, then we proceed. Let's make sure this actually works. When you send a request,
you get back this message. You see the body being logged on the server. So open this on the right.
## [50:30]
Open the signup page on the left. And let's try to send the sign-in request, whatever sign-up request
with some dummy data in there. When I click on sign-in, I do see a log on the server that says username
and password. And if I look at the network tab over here, you will see the request that went out.
It does get back a response that says you are logged in. So do we understand how you can merge the route on
this button handler. Is this part straightforward? How to create a sign-in page where at least the data
## [51:00]
from here reaches this handler and you get that in the body. We need to put it in the database.
But do we understand creating backend routes and attaching them to on-click handlers?
So it's not great. It's 80%. Repeat, repeat. Okay. Let me repeat one more time.
Let me just go through the slides on the left. What did the slide say? The slide said,
SubsepLA, first of all, create app/signup/page.tsx. I created a
## [51:30]
file over here in app/signup/page.tsx. What does this file do? It exports a default function,
which renders a sign-up component. That is what the slide said as well. Create a simple page
that imports sign-up and then renders it. Question is, we haven't created this yet. That's exactly what
the next point says. The next point says create components/signup.tsx. So I created the
components folder inside which I added the signup.tsx file. If you look at the signup.tsx file,
I said paste all of this code over there. This is a very simple, pretty looking sign-up card,
## [52:00]
which stores in username and password, whatever you put in these inputs. If you go over here and type
something, this value gets stored in this username and password from this on change handler. If you
don't understand this part, go to the blogging website code where we actually wrote the specific
signup page. And lastly, I have a button whose on click handler I defined in the next one and said
button on click, send a backend request to /api/user and then created a route handler.
In the next slide, if you go to the next slide, I said go to api/user/route.ts and create a simple
## [52:30]
backend handler, which is something I did over here. App api/route.ts created a simple post handler.
Okay, whenever the request comes, just log it over here and return this message back to the user.
Don't do anything extra, don't put anything in the database. A very simple backend route handler.
Is the recap making it a little more clearer?
Okay, good. 88% is good. Again, not great, but it will take questions at the end.
We only have two more slides until databases. I guess one more slide, which is a long slide.
Let's finish that and then I'll open it up for questions. Let's try to put this data into a real
## [53:00]
database and everything else I covered in an offline video. Databases, the most important part.
Given you have a backend route, forget how we hit the backend route, forget the frontend.
Given we have this backend route, how can you put data from here into a database?
For that, number one, we have a bunch of dummy routes. Number one, you need to get a Postgres database.
Now here also, if you don't already have one, this will be problematic. Take two minutes,
go to either avn.io, a-i-v-e-n.io or go to neon.tech and create a simple Postgres database.
## [53:30]
I already have one running over here. If you don't, the way to do that is click on create service,
select Postgres, select free over here and then create one. It doesn't let me because I already
have one, but create a simple Postgres database. If you need a database where you will actually put
the data, right? So get one really quickly. I'll open chat until then. Get a database,
only then we can proceed from here. Chat is open if you have any questions.
Here we have async component. Then do we really need API routes? We don't. We don't need API routes.
We do need API routes for things like sign up. For example, when you click on this button,
then there's no async component, cannot do anything. Async component is for initial data,
but for actual mutations, for actually putting data, what you really use is something called
## [54:00]
server actions. The thing we'll discuss eventually, but it's good to know, you know,
a lot of times you will create routes and it's simply HTTP routes as well. So yeah.
Should you prefer ORMs or just Postgres? Depends really, you know, ORMs, personal preference,
just easier. One more minute guys and we'll proceed. Why did you not write use client in the
button is an interactive element? I probably did write. If I did forgot, then I forgot I should write.
I did write use client. Signup.tsx. That's how use client at the top. Any more questions?
Use router. Okay. One more thing I did not discuss very well in the last slide. Let's
quickly discuss it for people who are interested. Over here, I said, where did I say this? Yeah.
## [54:30]
So I said, okay, you can, you know, what will happen usually when you're on the signup page?
You are on the signup page. And when you click on this button, your signup happens and then you get
redirected back to whatever the landing page that happens, right? If I go to facebook.com, if I'm able to log in,
click on login, I get redirected somewhere else. If I'm, if this was a successful login,
I get redirected to my feed. How can you do the same thing in Nextess? And the answer is
over here. Generally, the answer is using the use router hook. What you can do
is import use router from next slash navigation. This is important. There is another use router that
## [55:00]
exists in, I don't know, next.history or something. Make sure you're importing it from next slash
navigation. Then do a const router. So this is the hook that you can use to navigate the user on a
button click. You create a router object using the use router hook. And then you can simply do
router.push/getse. Make sure you're awaiting the specific function so that when the user does sign
up, you just send them to the landing page. That's all that the user router hook did. So if I go back
here now to the signup page, click on sign in. As you can see, the user reached the landing page.
I was able to take the user from the sign in page to the landing page. How? By using the use router hook.
## [55:30]
That's just something extra that's present on slide 7. All right. How many of us have a database URL?
Because if we don't, then it will be problematic. Do we have a database URL? Yes or no? 75.
Yeah, I can wait for another minute, but then let's proceed. It's not too difficult. Go to Neontech,
sign up or sign in and just create a fresh database. As you can see, I have many. It's called a new
project. Create a database or go to Avian and create a database. Just wait for one more minute and then we'll
proceed. How do crawlers will make sure website index if the application... Ah, that's a beautiful question. If the
## [56:00]
website has a loader initially, how will the crawler know, okay, this is, you know, uh, uh, this is a page and
this is where static site generation comes into the picture. When you are, so if I go to ab.100xdevs.com,
the question is great. If you have a loader over here, how will the website know, okay, you know,
the user has these five courses or six courses. That is true. And so there's a better way to do it, but static site
generation is one such thing, okay? For pages like these, if you know, okay, if you're going to only have
six courses for a long time, you can generate them statically. You can generate them when you're building the
website so that ab.100xdevs.com when the user comes or whatever after their login, uh, or the crawler
## [56:30]
comes, they buy it. They never even get the loader because the next server doesn't need to hit the
backend. It already has this page statically generated. That's one way to get rid of it. I've
pretty much thought of the same issue. How is that? What exactly do you, how, what do you compromise?
Either a loader or, you know, uh, a crawler being able to understand it. And the answer is, you know,
for these pages, for this page, the crawler needs to really understand it. And also I don't add courses
as often. So you can statically generate this page. That does happen on this website by the way. So if you go to
daily code website, if I, let me quickly show you, it has, you know, let's say 12 pages, right? But
## [57:00]
if I go to Firebase and let's say I hide one of these tracks, if I go to the console and actually
hide one of these, yeah, one of these tracks, the way to do that, you know, this is the Firebase
database. If I go here and hide a track, let's say the next jest track, the way to do that is, you know,
just set visible to false. Even though I've set visible to false, you will notice the website still
has 12 tracks. Why? Because this page is statically generated. This page shouldn't have a loader.
## [57:30]
This page needs to have these 12 values so Google can index them. Anything inside can have loaders,
as you can see, this has a loader. That's the short answer to your question. It's a very good question,
you know, that I thought when I was creating this website. All right. Irrespective of whether or not
you have a database now, we will have to proceed. Let's go through this and then we'll open it up.
This is the last slide we'll go through today. All right. Prisma installation is fairly straightforward.
It's the same as a node.js application. Step number one, install Prisma, npm install Prisma.
Step number two, npx Prisma init, which again, if you've done Prisma with me before,
## [58:00]
this is just the standard way to generate. Prisma/schema.prisma5, this file right here.
Step number three, define your model. Let me open them side by side.
Again, step number one, npm install Prisma. Step number two, npx Prisma init,
then you should have a schema.prisma5 in your code base. Now define your model. Define how your data
would look like, which in our case is a simple user's model, who has a username and password. That's it.
No addresses, no fancy first name, last name. You can make it fancy, but to kick things off, a simple
## [58:30]
schema, ID, which is an integer, which is the primary key, which by default auto increments, username,
which is a string, password, which is a string. Cool. Very basic schema. You can also copy and paste it,
or you can write it yourself. This is how you define schema in Prisma. I'm hoping this is straightforward.
Next up, the most important thing here, replace .env with your own database. So,
if you remember in Prisma, it gets the URL from the .env file. You can hard code the URL,
you can paste it here. Or generally, what should you do? You should see a .env file in your code base,
## [59:00]
this one right here. You should open this .env file and replace your database URL over here.
Now, here is where you need to put your database URL that you got from Avian or from NeonTech. I will
put mine. You should put yours. So, I'm going to copy my database URL and paste it over here.
The way to copy it is this specific URL. You'll find a similar one on Neon.Tech. If you are on Neon.Tech,
make sure you're unhiding the password and then copying it. So, let's say this is your database.
Don't copy the whole thing like this. Just click on the copy button. As you can see,
## [59:30]
it has stars over here. So, make sure you either click on this I button and then see the password
and copy or just use this copy button right here. If you're on Avian, then just copy by clicking this
button right here. Once you've done that, replace it in this .env file. And what's the next step?
It is to migrate your database, actually create the tables in your database. You can run this command
and you can replace the message with whatever you want. Or you can, you know, just stick with what I
have here. NPX Prisma Migrate Dev will actually migrate your database, actually create tables in your
Postgres database. It is asking me should I delete your data because I already had migrated a different
## [60:00]
database. I'm going to say yes. If it asks you the same thing, do it. It will most probably not
ask you this question if this is the first time you have created a database. And if it works fine,
you should see something like this. Generated Prisma Client, Zero Vulnerabilities,
create your migration folder. If you do see some error, then you'll see it right here.
Alright.
Finish the signup out. Oh, for that you probably should. So after you have migrated your database,
what is the next thing you do? These are standard things that are done in a Prisma application. You
migrate your database and you generate the client. And then it's as simple as any other node.js
## [60:30]
application. There is nothing new here. There are some optimizations that you make that we'll see
here in step 11. But before we reach step 11, it's as simple as going to your route handler,
which in our case is this user route and where is the import over here? We don't have an import over
here. This is a little incorrect. Import Prisma Client from @prisma/client and then
const client equal to new Prisma Client. Just like you initialize Prisma usually, you can pretty much
## [61:00]
initialize it and you're good to go. You can do like a user client.user.create data, username,
body.username, password, body.password. So basically, it's exactly the same as any node.js application,
nothing new. Every step of the way was the same. Installing Prisma, initializing using npxprisma
install, sorry npxprisma init, then defining your model, then replacing your database url,
then generating, sorry migrating the database, generating your client and then just using your
client. The only thing that's missing here is how the client is initialized, which is like this,
just how we did it in the node.js application, nothing new. Is this straightforward? We haven't yet
## [61:30]
checked if it works. But is the post endpoint straightforward? Feel free to ignore the
endpoint for now. But do we understand how to initialize Prisma? I'm assuming this is something
like this is nothing new and something we've done many times now in the node.js application.
And the steps are exactly the same. All right, beautiful. Beautiful-ish 85%. Cool. Let's test
if this works and then I'll open it up. There are three more slides to go through. I'll probably recap
everything from here in an offline video and cover a few more things this week. But let me just make
make sure this runs. So if you write npm run dev, if you go to the signup page, if you try to log in the first
## [62:00]
time, it will let you. That probably means I should have an await over here. Let me try that one more time.
It happened very quickly, which is why I realized I need to have an await over here. Let me create an account
for herkirath@gmail.com and some password. Sign up. No errors, which basically means it worked. If I try to do
the same thing again, the same email again, oh, it'll still work, right? I forgot one thing. When I was
defining my schema, I need to make sure the username is unique. I need to make sure no two people can
## [62:30]
exist with the same username. Let me re-migrate my Prisma database. Just making this unique, making sure no two
people can have the same username. And then you don't need to regenerate the client because this change
changes nothing. It's still fine. And now if I sign up, it says error. If I change the email and sign up,
still did not happen. Let's see what's up. Oh, it's not running. My bad. npm run dev.
## [63:00]
Just making sure the signup process works and the data is reaching the database. So if I try to create a
user with this email, it fails because this user already exists. But if I try to the random email,
it does work. So now we have the unique constraint as well, which is something I forgot, but it was
in the slides, I think, as you can see, username was unique. And now the signup works, which means
that things are reaching our database. Everything else we will cover in an offline video. If you want a
preview of what's coming. Yeah, it's just something that someone asked in chat as well, a better way to
fetch data. You don't need to create a bunch of these doubts. How do you do that? Signal an extra thing to
## [63:30]
know if you're using Prisma with Next.js. And then finally something called server actions. This we'll
discuss maybe from here in an offline video. But let me take a pause over here and open chat. How are
we doing? Let me just do a poll first. And then it's only going to be Q and A from here. There are
a few slides I missed. You can go through these slides, a lot of, it is like really self-explanatory.
Yeah, I'm going to open chat for now and you'll answer a few questions. All right. Good, good, good,
good, great. 86% is great. But I'm going to open chat and answer questions now. And again, feel free to drop
off if you don't have any questions. That's all for this week. I'll see you guys next week. And let's see if we can cover all of next in offline
videos so we can move to the Paytm project in Next.js very soon. All right. Lots of questions. Keep them
## [64:00]
coming. All right. Getting this error. Let's see. Component definition is missing display name. Just add a name
over here. Export default function. Put a name after that. You're probably using a version of Node.js that's
enforcing you to give it a name. So try giving it a name over here. And then I think it should work. So
replace this with export default function and then add a name over here. Call it like sign up or
something. All right. Lot to digest in learning React. Is it? I thought this is pretty. I thought
## [64:30]
yesterday was a lot to digest. I thought today would have been straightforward. But I don't know.
Maybe it is. So today we have not done much. We only understood loaders. Yesterday we did a lot of
things. I don't know. Either way, we took a pause and then you know, I'll cover all of it in offline
videos. Notion doc, Notion doc. Can we use SQLite instead of it? You can use SQLite. You can use
MongoDB. You can use Brizzle, whatever you want. Okay. Now we can answer this four more questions. No Mumbai meetup.
They'll be in Bangalore. Any tips for becoming library? Framework independent dev. I used React
in the past, but not for my company. I couldn't get a chance to. I'm not a framework independent dev.
As in, you know, if I had to move to Angular today, my life would be a miserable, like Java
## [65:00]
today would be very hard. So I think it's very hard for everyone to do it. So don't feel pressured
into being like, you will always start from the bottom if you use Angular, for example. What do you
think about Angular? Don't ask me bad. I only think bad things about Angular, basically. Whenever I
say code base, I just tell the company, no. I'm working in Angular developer with basic understanding of
backend development. Okay, that's a very long question to answer. Let me move on to other questions for now. General
doubts. How much a developer is capable of getting as a fresher according to... Okay, so these are
little generic questions. Let me answer some class-based questions. How to write a protected
route so if a user is not logged in, he/she is not allowed. You will... This is exactly what you
## [65:30]
will get in the middleware section. In fact, this is exactly... So if you want to read about it yourself
and choose some glass and learn better, if you go to app.hundex.com now and you try to log in,
let's say I log in, I create two sessions, basically. What you're asking is pretty similar to what I'm
going to do now, which is, you know, if I, let's say, log in here in another session. Now, I want to make sure the
original person that was logged in gets logged out. What do you want? You want... If a route is
protected, a page is protected, the user should get redirected. Let me open a course over here.
When I open a course, you will see I got redirected to /sign in. So, a very similar use case is
already implemented in the code. In fact, even this is already implemented in the code. If I go to...
## [66:00]
If I'm logged in, logged out and go to /courses/3, it takes me back to the sign in page.
So, you can read about it over there, but I'll also discuss this over here. Yeah.
They're both separate implementations. The way that you get redirected here versus like on /courses/1
is a little different from how you get redirected on the other one, but yes, pretty straightforward.
How do I... Okay, answer that.
Please check out this notion. Okay, we'll come to this. How to fix this? Database,
ProSQL, Default DB. It seems like you cannot reach your database, which does happen. So,
## [66:30]
it happened for me as well. When I was in a specific hotel, I was not able to look at my database.
And the reason usually is the port that you're hitting, right? As you can see, the port you're
hitting is 17208. I'm talking to you through. And usually, a lot of these hotel Wi-Fi, or sometimes
your phone Wi-Fi might not allow you to connect to a port like this. So, what you can do is either run
Postgres locally or try it from a different Wi-Fi. It's not your fault. It's just, you know, the database
that you have is... Your network is not able to connect to it. And it happens with me as well. So, yeah.
Alright, the last quick recap. Let me take it through slide 1 to slide 9.
Slide 1. I introduced, you can do backends in Next.js also. Slide 2. I recap. How can you do data
fixing in React? How does an Axios request go out and React? The water falling problem was there.
## [67:00]
Step 3. I showed the same thing in Next.js. How can you send data from your Next.js server?
How can your Next.js server talk to another backend server and return completely rendered page to the
frontend? Number 4. How do you add skeletons and loaders in Next.js? Step 5. Introducing API routes in
Next.js. Introducing how you can start to write backends in Next.js. Then we moved on to
writing a backend route of our own. Then we created a simple frontend for a signup page. Then we wrote the signup for a
same way that was very rudimentary. Then finally we introduced databases so we can
actually put some data in the database. That's the recap for today. Still have to do a few more
things and then a bunch of other offline videos. Socket.io then. Never. We probably will do
## [67:30]
raw websocket. We'll probably not do Socket.io but lately. That's part of 1.8. So first we need to
cover Next.js and then Docker and then the PTM project and then after that. But yeah, do you know
square X? I don't. From first principles I understand it's just a simple referable
Docker. I don't know what square X is. Do you mean this? Do you mean this? Now you have to link me to it too.
In client side rendering, can we lazily load components where component is dependent on fast
## [68:00]
API is not blocked because the component is dependent on slow API? How do we handle this in the server side
rendering? Uh, oh, oh, that's a good question. Yeah, that's a really good question. I think, oh,
so I did see this somewhere in Next.js. It's a good question. Okay. How can you partially return?
Next.js does provide you this, like I mean, I saw a diagram which makes me think
this is possible, but let's see. Loading UI and streaming. The special file, instant loading states
Streaming. This is probably what you need. I could be wrong. Let me read about this. Purely based on
## [68:30]
this UI. I saw that I realized, yeah, this might be what you want. In addition, you can manually create
suspense boundaries for your UI components and about to support streaming with suspense. So what
you basically want is you want to stream your data from the backend. Okay. Here comes the first data
and then here comes some more data. Here comes some more data. So most probably this is what we'll
let you do what you're asking to do. Let me read through it or I will also cover this in the
offline video. Good question. Please show me how to make authenticated routes in front end as well.
Let me show you quickly how, so you can go, as I showed it happens on the website. So if you go to source
## [69:00]
slash course, sorry app, slash courses, slash page.tsx, uh, no, not this course id slash page.tsx. You
will see on the top. There you go. We check if the user has access and if they don't, we call this a
redirect function that takes them to the sign-in page. So create your async course function, check
over here, does the user have access? And if they don't, then just redirect them to whatever route you
think the user should be redirected to. And this redirect comes from next slash navigation.
## [69:30]
Um, I'm thinking of creating a library as I caught up with the cohort, the library will convert notion
record map to PDF, which I'm using in the daily code website, which
it's easy to go through typescript or next days or not. Cloudflare pages allow next days, oh,
sorry. It's a long question. I'm thinking of creating a library as I caught up with the cohort,
the library will convert notion record map to PDF, which I, oh, that's a good library. Okay. I get what you're
building. Um, it'll basically just convert notion pages to react, sorry, a PDF or whatever you're
saying. Um, a PDF. Yeah. So what tech should I use basic? So here, I don't think you need any of the
## [70:00]
typescript or the reactor next days. You actually need, you know, whatever is the easiest way to create
PDF files, which, you know, might be, might be C++. Um, unless you want to first convert it to a website
and then PDF, PDFify the website. Um, if you want to ideally what you should do, you should have a PDF
render, renderer. You need to create a PDF render. So, you know, if you had to do this, if I had to do this,
I would do this in whatever is the easiest language to create a PDF in, which might just be, you know,
C++, Python, I don't know. Cloudflare have pages, which allow next year and react. So instead of
virtual, should we go, yeah, you can use cloudflare pages, whatever is the cheapest. Is it cheap?
I'll look at the pricing. If it's cheap, you should go with it. It doesn't really matter.
## [70:30]
Can't we use hooks same as react for loading? You can, you can still use hooks for loading and,
you know, have suspense boundaries on the client. The reason we did all of this was since we wanted
to make sure the HTML is coming from the backend actually has, you know, the data hydrated. Um,
do we not use data fetching library like react query next year? I don't know. Probably can. Uh, so the thing is,
most of the data you get directly in the async route, right? So for example, as you can see,
if you go to ab.handex.com and if you're logged in, the courses that you see, we actually get them
directly over here. We don't, in this get courses function, which is a function that exists on the
server. Um, we don't need to send any API routes. So you might not need, you know, any library that
## [71:00]
gives you fancy patches. Um, yeah, all the data that you need, basically this project does not use
any query library. Um, you might, basically you don't, you can do everything here. Is there any case in
which I feel you need a query library if you're using next 13 the way we are? Can't think of it.
Uh, yeah, I think you're good without it. Uh, you can add it. You know, if you want to do some
certain practice, you want to defer to the client, then you can add it. But if you want to do everything
on the server, like we're doing here, or you know, like you did in the class today, then you don't
need a fancy library. Um, does a singleton make sense for cloudware workers? What does that mean?
## [71:30]
Does a singleton make sense for cloudware workers? Does creating a singleton for what makes sense for
cloudware workers? Will repeat the question elaborate a bit. Issue in use router. Yeah. If you're seeing this issue,
most probably, this is what you've done. When you were importing the use router hook, you pressed enter
and it imported for you by default from next slash router. You need to import it from next slash
navigation and use that. That's probably the other thing. Uh, I have contributed to an open source
project for around two months and I've made around 25 plus PRs. Message the founder with a humble number.
He had a good feedback on my country because I didn't want to hire the time zone. What should I do?
## [72:00]
I tried to find out. Okay. You can do a few things. You can move to different country. Probably a little
bit of a first slash. You can try to convince them. GMT plus four is not too far from India. You can
try to convince them to stay up late. I mean, that's the only thing you can do, right? But if they really
want it, they really want it. There's not much you can do. But I would, if you have so much value
of 25 yards, I would still push up between. I do work US hours and considering you're open to working
US hours. Uh, how to create multiple post routes in the same file? How do we not use pooled connection next?
You don't need the... So yeah, good question. Great question. For the pooled connection, um,
## [72:30]
you don't need Prisma Accelerate for pooled connections anymore because you're not deploying
this on. Okay. There are two types of pooled connections. Um, the one pooled connection that
we saw until now, which was, okay, we were deploying on a cloud flare worker. We were deploying on a
cloud flare worker. And if you're deploying it here, then you need a pooled connection from Prisma
Accelerate. This service, you need to use their pooled connection. But if you're deploying a NextJS
application on let's say Vercel or on another edge network, like Netlify, then also it is a good
idea for you to create a pooled connection, but this pooled connection you can get from here,
## [73:00]
or you can directly get from Neon as well. If you go to neon.tech, you will notice when you log in
and open a database, it says pooled connection over here. If you select this, it gives you a pooled
connection URL. You can use this directly. In NextJS, this is actually a good idea to use. If you're
deploying your application on Vercel or on Netlify, which are called edge networks, which you don't
start multiple instances. In that case, you do need it. Um, if you're deploying it on EC2, then you don't need it.
Because you don't have multiple instances, you don't have multiple things trying to connect to that
database. Um, everything seems to fit in the place and understood, but struggling with design,
## [73:30]
CSS and styling of the website, like how to structure the code ways and components, how to approach it
better. Uh, so basically try to, so there are only five, six things you need to know very well,
which is how to center something, how to, uh, create a responsive website by which I mean, you know,
if it's like this, then they go one below the other. These are the important things to know.
Other than that, a bunch of designers, you know, just copy. For example, you want to create something like this,
you copy the CSS from here into your website, or, you know, whenever you're creating designs,
you have a Figma file to work out of, you can yank those CSS from here. Though there are only like five
things that you need to know very well, which is, you know, how to create an app bar, which is a common
thing that happens. How to make sure the app bar is fixed at the top. How do you create a sidebar?
And you know, have the sidebar sort of a thing. How do you, if you make it small, how does the sidebar
## [74:00]
go away? How do you create a hamburger icon? These are logics you have to sort of revise, you know,
memorize all of it. Everything else is just, you know, if you know these five things, how to place things,
how to create grids, how to change grids as the width changes, everything else is just CSS you copy.
The style, the actual style is something you copy. The second question is, after next, can we consider
two stacks that we can work with react plus express and nexias? Yeah, you can see that you have,
you can create apps in react plus express. You can create app in nexias, you know two stacks,
well, you can see that. I'm thinking of creating a library as I caught up with the cohort and the
library will convert. Okay, I answered that. Can't we? Okay, I answered that. There are two dots, let's see.
## [74:30]
Push code, uh, let me push the code here. Let me first push. Is it already present? Let's see.
## [75:00]
Okay. It's present on the hundred stacks for two organization. I'm pasting a link as well. All
right. Uh, yeah. Okay. There you go. Doubt. Okay. There you go. But you have deployed the kudos back in
application and Azure and VM and run the code VM2 and gives you HTTP. How do you secure this? Great
question. You use something called cert bot, which is something I think we discussed. Maybe we missed
## [75:30]
this during the EC2 class at the end. But if you go to project100xf.com, deploying to EC2 servers at the
end, you will find a slide on certificate management. Oh, there's nothing here. I think I forgot to cover
this, but I'll cover it in an offline video. Uh, here you can select, how are you deploying your
application? What's your proxy? Is it NGINX? That's what we discussed. I hope that's what you're using.
I don't know. Then where are you running this? Let's say Ubuntu. And then we give you all the instructions
to run a few commands that will basically generate a certificate for you and put it in your NGINX file.
Yeah. So basically go through this, but I'll cover it in an offline video as well. Um,
## [76:00]
all right, what's the other note? Uh, how do I answer that?
So yeah, you're right over here. Uh, you just have to create a certificate, which you have not created
right now. And why does this ever come always zip tag? This is a warning. Unable to resolve dependencies.
No idea. I'll have to Google it. Let's see. Maybe try updating your node version. I don't see it,
which basically means, you know, you have to resolve with deleting dot next and then running on. Can you try doing this?
Try deleting the dot next folder. And that's how you Google and answer questions. I'll figure out
things like this, by the way. All right. Let's open that one more time.
## [76:30]
Will folks get discounted price for a 1 to 100 lectures? Yeah. You can just ping Loki. He'll give
you something. Uh, if you already want 0 to 1, it's easy to upgrade to 1 to 100. Uh,
let's see. Notion docs. Notion docs are the easiest way to get your question answered, by the way. Uh,
Can we use auth in a way that makes lol.tsx for multiple files? I would assume so. Uh, try it out.
I, I, yeah, just try it out. I don't know the answer from the top of my head, but I would assume so.
## [77:00]
npm run build, permission denied. When you run build, let's see. Permission denied ish.
sudo npm run build, password, permission denied. Seems like you're on a Mac machine, sir. You can try
doing something with someone such as, if you are on a Mac machine running the command prompt, try downloading
git bash for Windows. This will give you a terminal. Try running the commands there. Let me Google
this error for you really quickly. Ubuntu, permission denied. Next, npm run. So what I can tell is K,
npm run build creates a folder and Windows is probably not letting node create that folder. Um,
but this looks like you're on a Windows machine, not on a Windows machine. Um, dot slash, uh, okay, no way.
## [77:30]
Permission denied.
This is what react.
Potentially your next one under a different user than next start. Huh? Nah, this isn't it. Oh, there you go.
Okay, there you go. You probably want to change the permissions on your folder.
That's what I obviously guess as well. Just try to change permissions on the folder that you're in.
Uh, you probably just don't have permissions to create another folder there. That's why the build command
## [78:00]
is failing. That's my guess. In our local next folder, there is no source folder, but in your GitHub,
there is source folder. What's the difference? There's just a better way to structure. When you're creating
an application and you run create next app, it asks you at the it asks, I'll create the next application.
It asks you, would you like to use the SSC directory? Would you like to put all the code in an SSC directory,
the source directory from where you want to, you know, where you have your code? I selected yes over here.
That's why the GitHub has a source directory. Uh, will you be using next yes only in one? No, not really.
## [78:30]
We use simple packets. We use not yes. I prefer using React. I do prefer using React Express. I share the feeling.
I'm more comfortable with them as well. Uh, you should like, you need to want React if you want to get
full stack applications. If you want to, you know, dive into eventually Kafka or whatever things we
are going to, we don't need. Next. We'll probably stick to Express plus, um, uh, React. Um, yeah,
please read this motion doc. Okay. Let me, let me open the, read the motion docs now. So I answered
these three questions. Let me answer this one now. I am an Angular developer with basic,
basic backend knowledge. I haven't been able to attend any sessions 0 to 1. While I
reading glasses, I sometimes find myself getting bored because I already know some of these details.
Makes sense. In such cases, I prefer to learn the projects videos like the one for the medium
to the inverse cell clone. However, I also feel I might be missing out on important
## [79:00]
permission. Yeah, I think your approach is fine. Um, if you can build projects, that's all you need to
know. Uh, and if you want to skim through videos, you can, all videos have like segments, just skim
through the things you don't know. Um, I think I answered the rest of them already. Uh, let's see.
So something's wrong question. In the case of MongoDB, I get URLs from MongoDB Atlas. I use that
MongoDB compass and I create multiple databases on different projects. URLDB1, URLDB2. Okay.
How do I do the same with Postgres? A single URL, but multiple databases to work with different
pages instead of rewriting it for every new project. It seems like what you want is to create multiple
## [79:30]
databases, um, on the same URL. That's what you want, right? Um, you cannot do that on neon tech or,
you know, some service like this. You now need to own your whole, you need to own the server on which
you're running it. You basically want to get multiple databases. I don't know if there's an
easy way to do it here. Let's see if you can create a different database over here, but when you're
running it locally, you can, um, you can create multiple databases. If you deploy your own Postgres
server, if you want to use a service like this, you know, uh, neon, then I'm not sure if it's very
easy to do. Does anyone know there's an easy way to create multiple databases in like when you're
getting it as, as a managed service from Avian or from, there's not right here. So, so yeah,
you either deploy your own thing. If you, why do you want this? Why are you so strict? I want multiple
## [80:00]
databases. Um, usually what companies do is they have multiple tables. So the same database will have
hundred tables, some for one application, some for another application. That is one pattern I've seen.
I'm not seeing, you know, companies being very sneaky, you know, database one for one application.
And then the other database needs to have, you know, run on the same host. This is never really a
requirement. Why do you have this requirement on this QA? All right. FOMO, FOMO, FOMO, no.
So, so X is a Chrome extension that makes disposable file viewers and browsers, which allow you to,
Oh, is it like, okay, got it. From first principle, I think, okay, so I'm not going to install an extension,
## [80:30]
but let me see what they've written. That seems similar to wrapper on Docker, which also, you know,
sandbox environment. So pretty sure they don't run Docker. You can't really run Docker in a browser. Um,
so they're not running, they are sandboxing somehow. They're not using Docker. There's no way for you to run
Docker inside a browser. What they might be doing is running. So this is what I get from, this is like,
uh, what's the browser called? The Tor browser, if you know, creates a browser session, but it's
not running locally, it's running someplace else. It's probably running someplace else. Which means
there might be a Docker container, but that Docker container might be running someplace else,
or, you know, whatever, a different, isolated environment. That's what my thoughts are. It does
not run Docker in my browser is, I guess what I'm saying, if that's your question. Um,
## [81:00]
Next request and next response. Good question. If you would Google, it will tell you,
but there's just abstraction on top of the default, you know, request that you get. So by default,
you get this request object that's present, you know, in the, probably not in the,
um, like ECMAScripts, a spec, but you find it in the console as a web API and also, uh, in Node.js.
Next request and next responses are just, you know, written on top of it, it's basically extended,
basically add a few functions on top. Um, so you can use this request object directly as the type,
## [81:30]
or you can use next request as just, you know, an extension of this, by which I mean, you would
extend this class and add some more things on top. Uh, having four years of experience as a system
design engineer, non-coding side and wanting to transition into developer role. Um, okay,
system engineer. I'm unsure if my experience is, it'll probably not be considered,
but I can tell you, I mean, you, so here it says the thing, the, your experience is not going to help
you in the sense that you haven't learned much. So you will not, you know, be a real senior engineer
when you get to coding, but you can twist your experience, at least in the resume. On paper,
you have four years of experience. So, you know, that benchmark goes away. If a company is looking
## [82:00]
for a senior engineer, an experience engineer, you want that, but make sure your skills match that
of a person who's been working for four years. I am usually, I am unsure if my experience will be
considered, okay, answer that. Um, how to answer that. So the only advice is, okay, make sure you
actually have experience of four years when it comes to coding, which basically means, you know,
right out of code, like a senior engineer, you already have the experience that will make it easy
for you to get shortlisted that, you know, a lot of people might not be able to. How can you use
open source projects with MIT license to build businesses around them ethically and legally?
What's up here, something is on my machine, MIT license. I mean, so if, I guess your question
## [82:30]
is, if an open source project has a very restrictive license, how do I make a business on top of it?
The answer is you cannot. That's how law works. If someone has a shop, how can I go in there and
steal their stuff? You cannot, right? So, um, you cannot, you can inspire your code from it,
we probably can't even do that. Um, but yeah, you, you, if they have a restrictive license,
they do and you can't do anything on it, you shouldn't even try. Um, does create next app
use Veeet under the hood? No. So Veeet, create React app are all bundlers people had created
for React. React, they do the conversion of React to JavaScript. Next has its own compiler,
## [83:00]
its own thing, does not depend on Veeet, they return their own, you know, uh, compiler that,
you know, converts actually the TSX to JavaScript. Um, everything's, okay, I answered that. Uh,
can't we use hooks the same as React? Okay, I answered that. Okay, let's open one more time, guys.
All right. Joke of the day for winning bounty. Okay, I see. Teacher,
what is what happens with everything? I don't know if it's worth the bounty, but it's funny,
made me laugh. This notion doc is closed. Keep sending more. You send more, might give a bounty.
## [83:30]
I'm not today, but like some other class. Okay, the notion doc is, uh, closed. How to delete
contents, Rose, from a table in neonDB database? How to delete? Oh, yeah. So you can do this, um,
neon.tech. I mean, you can run it locally, but they give you a very fancy SQL editor. So just go here,
click on SQL editor and write here, you know, delete star from, delete from whatever your table name is.
Click on run. It will delete everything from that table. Uh, chat. Uh,
## [84:00]
Is it a good time to start a link with three? If yes, you need to learn Rust,
what type of suffice? Are the resources that you said in the notion doc enough? The resources I
should have enough, I'm not, I don't know if they're enough, but like, therefore Solana,
which is, you know, one specific blockchain. And the question really is like, how many blockchains do
you want to target? Do you want to, so ETH has the most opportunities. Maybe ETH and Solana have the most
opportunities today. Um, but so I said that path, ETH path is pretty straightforward as in, you know,
do a lot of solidity. Do you need solidity and Rust? Maybe not. You can get a good job or decent job
by being just a TypeScript engineer. You might do a lot of Rust, a lot of, uh, solidity and still
might not be able to get in. So it's a lot on, you know, being very focused on helping a company,
## [84:30]
and if a company needs TypeScript, create TypeScript. Um, what if you want to deploy around Postgres,
which server could be, service could be. If you want to deploy around Postgres and you need,
don't do it. If you're thinking of doing it, um, you know, just deploy it on whatever cloud
provider, get a bunch of servers on AWS, make sure you have an application, make sure you have, you know,
more than two machines. If one machine goes down, you have it in a different place. Ideally, if you're
doing it, do it in a multi-cloud fashion, which means you have one server in GCP, one server in AWS,
AWS goes down, your data is posted because, you know, something to keep in mind if you're getting
a database or like hosting, self-hosting database. Generally, don't self-host a database. Um,
for fresher learners like me, decision to choose tech to do practice is getting a little confusing.
## [85:00]
Like if we learned Mongo, then Postgres, React, then XJS, and so on. I mean,
how much do I need to learn to move to next tech? So do we need to? Yeah. So I guess your question is,
when do I know if I can move from XJS to, I don't know, HTMX or, I guess, 2.3 or AI? The answer is
when you can build most products. If there's a website that you see and you can build it just
by looking at it, then is when, you know, you, uh, can move to the most, more fancy technology.
Don't hop from one technology to another, unless you've, uh, you can look at any website and create,
create that effect. Could I send you a link to, I mean, not like Google, you have a build Google,
## [85:30]
you know, basically you should be able to build in whatever stack you're comfortable with,
be it React plus Node, be it NextS. Uh, if you're, if you're getting this error, uh, this error right
here, um, you are most probably doing this. You, when you wrote Prisma Client, you got the default
import, which came from @prisma/client/extensions. You want to import from @prisma/client, which is
why I'm missing that error. Where do tables exist in AVN? Well, they exist in your database. Um,
if you go to, and this is a small mini database that they've created, they've created for you,
right? Um, so in that database, we have tables, and where do tables exist? I'm confused by a question,
## [86:00]
sir. Um, all right. Let's do it one more time, and then we'll call it. Oh, I have an open chat,
sorry. All right. I remember you saying once it's not feasible for you to accept course payment in
crypto and can sole pay. I mean, we do accept, I mean, we can, can accept it. I just say it's not,
it's very hard to do. If you don't, there's no good payment gateway is what I said, but you can't
always accept. Like laptop giveaway, I don't know about that. Um, can you, what are we doing in the
next class? If we cover all of Next in offline videos, then we'll do Docker. If not, then we'll do
some more next. I was at an ST intern in a good MNC, type in 30K, compensation 21, 30K. Sorry,
## [86:30]
eventual compensation 21 lakh base and 13 CTC. Okay. Still, sorry, I didn't understand the comp
very well. I'm a little confused, doesn't matter. Still, they haven't converted me to full-time
because of budget issues. Okay. So you're saying your full-time compensation would have been higher,
but they're keeping you as an intern because as an intern, they have to pay you less. I was
working on UI after lay off. Many QA people, I started at Java automation, currently learning
back in here in DSA, practicing both after job hours. How much should I put on job there? As in, how many hours
should you put in your job enough to not get laid off? Seems like they're not converting you to a full-time
## [87:00]
job and they never will unless you ask, ask or try to ask in a humble fashion, is it happening?
Or if, if I'm staying an intern, can you bump up my salary a bit? Considering there's some
dependency on you in the end. It matters how much dependency, uh, you know, they have on you,
how much, um, you are needed in the company, I guess. Uh, but generally if a company is not,
you know, um, converting you from, uh, in turn to a full-time employee, they will not,
they will defer this conversation as much as possible. So make sure you're, you're starting
that conversation. The signup parent page does not need to be client side. The signup component
being a child, how does it work and not cash? The signup parent page does not need to be client side,
## [87:30]
but the signup component being a child is client. How does it work and not cash?
So server and client side components. If you remember, this is what the chart was, right? The
clients are at the end. The parents can be server. The client, the final thing that needs to use a
use effect or needs to use a button handler needs to be a client. That is the right pattern. The parent
can be server. The parent do not need to be client side. Exactly. The parent can be a server,
but the actual child component needs to be a client component. I ran Postgres to Docker. It
already has some tables, but using the command drop says the table does not exist. Why? Let's see.
## [88:00]
Oh, wrap them in double quotes. That's 99% issue. You, if you have a capital U8,
you have to wrap it in double quotes when you're running prop queries, a bunch of other queries.
Hi Akira, I am working on working remotely for USPACE startups and my company is asking me to
come on a B1 visa. They will sponsor, but I have to apply for my side. Research and talk to agents a bit.
Is it common to come on B1 visa? How do you get there? You need some guidance. So
number one, B1 is a business visa. So you cannot work there technically. I don't know if they're asking you
to come to work. If they're asking you to come for a vacation, yes. B1 is the standard visa. A lot of people get a B1 visa and go and work there as well. I did as well.
Whenever I'm in the US, I'm sort of working. Even though I want a B1 visa, it's not technically legal.
## [88:30]
If you're not supposed to work on a, I guess on a business visa, it's fine. But B1, B2 is business and tourism.
If you're just getting a B1, make sure you're declaring you're here for business and then you can work.
But there's some restrictions. You can only share for six months. All that jazz. I think the line for B1 is really long.
You'll have to pay like some agent 50,000 rupees or something. They'll get you in the line.
And yeah, B1 is right. Yeah, that's what I have as well. Cool.
Just, I think I answered that notion.
AI versus Web3 in one word, Web3. Personal preference when I pick your pick, but Web3 for me.
## [89:00]
Okay, I guess that's it. Can you walk us through the code for CMS and Delicode website? Sure.
Delicode uses Firebase, so maybe not Delicode, but we can do CMS.
How does the React front-end authenticate to the back-end to fetch the user's details?
What if you want to build API auth and how will Axios send credentials?
So, maybe you've not gone through the classes, but the way the back-end authenticates the front-end
is the front-end sends a token in every request, especially a request when it's trying to
access a privileged endpoint. So if you're hitting an endpoint that gives you your posts,
## [89:30]
you need to send in a token and that token is what authenticates your server.
Look at the Paytm project, look at the Medium project, we've done the same thing in both the places.
Alrighty guys, let's call it here. Thank you for joining next week. We will try to start Docker.
I'll try to finish next JS this week in offline videos. If not, we'll do some more next next week.
With that, let's end it. Thank you for sticking for a long time today,
and I'll see you guys in the next one. Bye-bye. See you next week.
