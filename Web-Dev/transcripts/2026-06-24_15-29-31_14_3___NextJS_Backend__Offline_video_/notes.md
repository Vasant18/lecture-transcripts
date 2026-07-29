# 14.3 | NextJS Backend (Offline video)

## [00:00]
Alrighty. Hi everyone and welcome to another video on Next.js server side. We'll be going
through this track one more time. We'll be understanding how will you write backends
in Next.js. A small prerequisite before this one is probably this one. So make sure you've
gone through 14.1 Next.js client side before you start from this track. We've already covered this
track sort of in the live video 14.2. But I'll be starting from the top and going through all
the slides from 1 to 12. The goal is to understand how Next.js is a full stack framework. It lets
you do both frontends and backends. How Next.js? We'll be recapping data fetching in React.
## [00:30]
So data fetching is a, call it a buzzword, it's the feature of Next.js that's touted a lot,
that the way data fetching is done in Next.js is slightly different from how data fetching
is done in React. So we'll understand both of them, recapping this and then understanding
how would you do data fetching in Next.js if you want to do server side rendering. Next
up, we'll understand how you can add skeletons, loaders in a Next.js application. Next up, we'll
understand API routes, basically how you actually write backends in Next.js. We'll understand
how to create backend in our own application, write some code here, we'll write some frontend
for it, some backend for it. And then we reach the next checkpoint, which is going to be databases,
## [01:00]
understanding how can you connect a database to a Next.js backend. Then we'll understand
a better way to do fetches on the frontend, basically a better way to do data fetching if
you have access to the database. And then finally, we'll understand a small pattern to keep in
mind if you're using Prisma with Next.js. Lastly, we'll understand server actions, basically
another way to write backend routes. We'll reset and reset. Sort of interesting what happens
over here. All right. That's a brief of what we're learning. Let's start from the top. Let's understand,
backends in Next.js. The first thing you need to understand is that Next.js is a full stack
framework. You can not just write frontends in it, you can also write backend routes in it.
## [01:30]
A good example of this is, if you go to app.hadexs.com, this website is written in Next.js. And if you go
to the slash route or you go to the landing page, you see some HTML, CSS, JavaScript return,
you see a website. But if you go to slash API slash user, the URL is still the same. But what you get
back is some JSON. In fact, this does some backend computation, some JWT decoding and finally returns you this data,
which tells you that Next.js lets you write both backends as well as frontends in the same
application. That's one of the features of Next.js. You can maintain a single repository for all your
codebase. So what are the benefits of this? Number one, single codebase for all your codebase. Single
## [02:00]
codebase for all your code, that means frontend and backend code. No course issues. If you remember
course issues a little bit, then you have separate frontends and backends. You have to worry about
course. Here, everything is hosted on the same URL. So course isn't really an issue. And lastly,
ease of deployment. You can deploy your codebase to a single place. Compare this to how did we do
deployment in React. In React, we deployed the, let me open my iPad over here or let me just open
Excel and Drop. How did we do deployment in React? If this was AWS, we deployed the frontend on S3.
We exposed it via CloudFront. This was how people who are hitting our website, for example,
## [02:30]
app.hadex.com would get back their HTML, CSS and JavaScript. And we separately deployed backend on
an EC2 instance. So if anyone visits api.hadex.devs.com, that request would reach an EC2 server.
We had to deploy them independently. When you're using Next.js, you can simply deploy both your
frontend and your backend code directly to an EC2 server or there are other offerings like Vercel
lets you deploy on an edge network, which basically means not a single machine, but multiple machines.
## [03:00]
Netlify lets you do the same. You can deploy it on EC2. You can use something called Amplify
that AWS provides you. The key difference is, can you deploy a single application? You deploy it in
a single place. You don't have to separately deploy it in two different places like we had to do it in
React. That's another benefit of using Next.js over React. Next up, let's recap data fetching in React.
Let's say I asked you to build a website like this, where you see a loader initially. And when you're
seeing a loader, a request is going out to the backend, you get back some response and then you render
it on the screen. A very simple component that does this. How would you write this code? In React.
## [03:30]
Firstly, you'll create an empty React project. Let me do that really quickly.
npm create wheat at the rate of latest. Give it a name, call it week 14.3 offline.
Select React as the framework, TypeScript as the language and open it in Visual Studio Code.
## [04:00]
If I open app.tsx, this is my top level component. Let me also run npm install so that all these
warnings go away, not the red squigglies because I don't have any dependencies right now, which is why
you see them. As soon as I install all the dependencies, these red squigglies should ideally go away.
And there we go. Next up, how would you create an application that looks something like this? How do you
think I created this specific page? Well, there's first a loader and then I see some data on the screen.
## [04:30]
What I did was, how would you write it if you had to write it? I first initialize two state variables,
loading, setLoading and data, setData. And then I would create an effect that would actually hit my
backend route over here, get back the data and put that in this data state variable. How do you do that?
Firstly, what is the backend endpoint? I've already created a backend endpoint that you can use.
So if you copy this over, I can send a axios.get request over here and whatever data I get back,
## [05:00]
I can set loading to true, sorry, false. It means I've gotten the data, the data isn't loading anymore
and set data to rest.data. This is all the code that I had to write. I of course have to install
axios and put it over here. But that's it. I was able to fetch some data from the backend and set
that in a state variable over here. And then finally, I can just, you know, log data.username,
data. whatever fields we have over here, name. You will see some TypeScript errors because it does
not know. It feels like the type of data, as you can see, is an empty object. So it says,
## [05:30]
I cannot find name. I cannot find username. So you can do a few things here. You can either
initialize an empty username and name over here, or if you look at the solution over here,
you'll see a more fancier way to do the same thing. Now the type errors go away.
The only other thing I have to do is if the data is loading, then I have to return a loader,
which in my case, I'm returning a simple loading dot, dot, dot. You can return a more fancy spinner.
That's already done here in this specific GitHub repository. It uses Tailwind to style the
application very well, but ignoring all the styling for a minute. This is how I would quickly write
a code that hits the backend route, does data fetching, which is the goal of the slide,
## [06:00]
understanding how do you do data fetching in React. I would fetch the data, I would set it as a state
variable, and then I would render the state variables over here. If I go to the website,
let me first start the React project, npm run dev, and go to the website. You will see loading,
then it says harkirath. I don't see my email over here because I probably need to render email.
See, what is the backend return? Yeah, there you go. The backend returns name and email. So that's
exactly what I have to render, and I see them here. I first see loading, then I see name and email.
This is how you do data fetching in React. What does the code look like again?
## [06:30]
If you use states at the top, a state variable to store the loading state, which means have we
fetched the data or not, a state variable to store the actual data, which is initialized to empty
objects or empty strings. A use effect that hits the backend, gets back the data and sets loading
to false and sets the data to whatever the backend returns. And then if the data is loading, we
return loading dot dot dot. If not, then we actually render the email and the name of the user.
That's how you do client side data fetching in React. And if you want to look at a more cleaner
code base, you can go through this repository. It renders the same thing, but in a slightly
## [07:00]
cleaner fashion using Tailwind. And here is where I've described all the steps one more time,
defining the state variable, doing the data fetching, rendering a spinner and rendering the
actual card that renders your data on the screen. If you want to understand the flow from a diagram,
what would happen when I go to this page? If I inspect element and click on refresh,
you will see a few requests go out. First is the request to get back the HTML. The HTML looks
something like this. It has an empty div root and it asks the backend for dot slash source slash main dot
## [07:30]
TSX. Then we get back this main dot TSX, which has your actual react code. In production,
this will look a little different, by the way, this is dev mode right now, which is why you see,
you know, main dot TSX in production, you'll see JavaScript files. Excuse me. So let's maybe run
this in production so you don't see all these dev files. The way to run a React project in production
is first build the project. Then you will get a dist folder inside which your HTML and JavaScript files are
there. So let me go to dist and then you can run first install serve npm install dash g serve. This
is a dependency that lets you serve a folder, which means serve all the files of a folder on a specific
## [08:00]
port. So if I run serve over here, it will start to serve the dist folder on localhost code in 3000.
So if I go here, I see the website, but this is the production built website. This is, if I open
this, all of this code, even if I delete all of these things, the production code will still work.
I can actually delete all these files over here. As long as I have this index.html assets,
index.js, index.css, this production build will work. And if you look at the requests that go out,
number one, the request goes out to index.html. We get back a very nice production index.html now,
## [08:30]
which asks for an index.js. So the next thing we get is index.js. After we get index.js is when
we send out a request to the backend to get the user's details. There are a bunch of other
CSS, JavaScript files that you can ignore. We send the backend request to get the data,
and then we render the data. As you can see, there are three sequential steps that happen. Why are they
sequential? Because first you will get index.html. Then your browser will read, okay,
oh, I need to get this JavaScript file. Then it will fetch the JavaScript file. Then it will run all
of this code and realize, oh, I need to send a backend request to this worker endpoint, week 13,
there you go. As you can see, the week 13 endpoint exists in this JavaScript file,
## [09:00]
which basically means the request to this can only go out after this JavaScript file has processed.
So next, this request goes out and then you render the thing. So there are three steps. First,
get the HTML page, then get the JavaScript file, and then hit the backend server, get back the data,
and actually render the three sequential steps, one after the other. This is how React works.
This is how you do data fetching in React. But Next.js makes this better. How? We'll see very soon.
But this is something we discussed in the last video, as in the video that covers Next.js client side,
## [09:30]
that this is an issue of water falling. Step one, step two, step three. Third step depends on two,
two depends on one. Unless this happens, this won't happen. Unless this happens, this won't happen.
We also discussed that this isn't great for SEO optimizations. So let's see how Next.js changes
data fetching. How would you do data fetching in a Next.js application? And why is it better?
How does it get rid of, number one, the water falling issue? And number two, how does it make it
better for SEO? SEO stands for Search Engine Optimization. So here is some reference if you
want to read through how you would do this, if you weren't part of this course, let's say,
you don't want to read it yourself. But data fetching in Next is a little different from React.
## [10:00]
You can still do what we did in the last slide, but if you want to get the benefits of server side
rendering, if you want to not do water falling, you choose, you should use Next.js the way it was
intended. You can still do this in the end, Next.js lets you write some components. You can still do
all of this client side rendering in Next, but we're trying not to do that. We're trying to do server
side rendering in this next slide. Let me maybe at this point, go to Excel at all and share a few
things. Okay, if this is React and in React, we just did something called client side rendering,
which basically means, you know, water falling and then eventually rendering things. You can do the same thing in
## [10:30]
Next and I'll cover this eventually in a video, but you can do client side rendering in Next.js as well,
but we are trying to not do this and we're trying to do server side rendering in Next. That's what we're
trying to do. Can you still do this Akira? Yes, you can. Why would you not do this? Because the two
problems that I stated in the last slide of number one, water falling and number two, SEO optimizations
will go away if you use client side rendering over here and hence we will use server side rendering over
here. All right. Let's move on to data fetching in Next.js. This is the diagram. This is how you'd want to do
## [11:00]
server side rendering or server side data fetching in Next.js. If this is your browser and it asks for
the specific page, if you go to, you know, URL that looks like this in a Next.js application,
you want the Next.js server to hit the backend server, get the details and then render the page
over here, return it to the user, returns HTML page with the user's details. That is how you want to
return data in Next.js. That's how Next.js does data fetching or ideally you should do data fetching like
this in Next.js. What is it one more time? The browser asks, goes to this page, let's say in Next.js.
## [11:30]
When the browser goes to this page, a request goes to a server, server gets the details from the backend
endpoint and renders the page over here, generates the HTML directly over here and returns it back to
the user. Let's try to write this code and then we'll come back to the slide and understand it a little
better. First thing we have to do, initialize an empty Next.js project now. So how do you create a Next.js project?
NPX create next app at the rate of latest. This will bootstrap a simple Next.js application for you.
Give it a name, week 13 or 14, I totally forgot, it's probably week 13 or 14, but so my bad if I'm
## [12:00]
naming it incorrectly, offline three and just select the default options for all the things that come
here. So keep pressing enter again. And then once this installs, open it up in Visual Studio Code.
Now, if you've gone through the client side class of Next.js, the first Next.js class, you should
## [12:30]
understand this folder structure. You should understand that this page.tsx is what renders
when you come to the website for the first time. So if I delete all the default code that's present here
and create a div over here and write hi there. If I run this Next.js application, which as you can see,
doesn't have too many files, but the top level page.tsx, the app/page.tsx is something that should
render when I go to the landing page over here. When I go to the landing page, what gets rendered?
Hi there, which means control reached this component right here. When I went to the landing page. Why?
## [13:00]
Because if you remember the file based router that we discussed in the first Next.js video,
you can create files over here. For example, I can create a user file inside which I can define
a page.tsx. And now if I paste the same code here and write user file over here,
maybe change the name which you don't need but I'm going to. So user/page.tsx now exports a default
function which returns a div that says this. Now, if I open the browser on the right and if I go to
localhost:3000/user, you will see it says user file over here. So app/user/page.tsx renders
## [13:30]
when I go to slash user and if I go to the slash endpoint, then what renders? The top level page.tsx.
That is how routing is done in Next.js using the file based router. The more files and folders you add,
the better you can, you know, do routing in Next.js. All right. What do we have to write?
We have to write, let's say on this user endpoint, the logic to fetch the user's details. As I said
a while back, you can totally do what you did in React. You can totally add a use effect over here
and, you know, do an axios.get. You have to convert this into a client-side component.
But other than that, you can totally do a use effect over here. Let me install axios.
## [14:00]
Let me add a state variable. Email empty, name empty.
Let me get the backend endpoint.
So this is almost the similar code to what we saw in React. And this will work. Let's see if this
## [14:30]
does work. This is the code that I've written. It does not have the spinner. You can easily add
the spinner. It will still work. If I go to the user endpoint over here, when you start npm run dev,
close this, open this on the side. You will see there's no loader, but you get the idea. That's
because I haven't had a loader. If you add a loader, that will still happen. We were able to
convert our React applications, data fetching, into Next.js's data fetching. There is a component
that enters when you go to /user and it does the same thing like our React project. But this isn't
## [15:00]
how you should do data fetching in Next.js. This takes away a lot of benefits of Next.js. If you look
at the requests over here, if I open the network tab and refresh this page, you will notice the
request to /details goes out. There's some accuracy and infinite number of requests. That's because I
don't have a dependency array over here. Let me add a dependency array and refresh. You will notice the
request to /details. The backend request is still going out from my browser. I'm still doing what's
called client side rendering. If I go to the slides, what was the architecture we have decided? Okay,
## [15:30]
browser will send a request to Next.js server. Next.js server will send the request to the main
backend server. But what are we doing? We are sending requests from the browser to the backend server,
which is something that we did in React, but which is something we shouldn't do in Next.js.
Next.js gives you server side rendering. Next.js gives you the benefit of sending this request from
this backend server. So you should use that benefit. You want to make sure that this request does not
go out from the browser. This request to week13offline.kieroptechnology.worker.dev. This
request to this backend server doesn't go from the browser. You want to make sure it goes from this
## [16:00]
Next.js server. And for that, the code changes as follows. Number one, you no longer need for it
to be a client component. Since you are not doing client side rendering, or more specifically, since you
won't be using a use effect. If you use the use effect hook, then you need to do client side rendering. Even if you use the
use state hook, you have to convert this into a client component. This is something we discussed
in the first video of Next.js. We are not going to use use state. We are not going to use use effect.
Hakirath, how will we store this data if you are not storing it in a state variable? I'll share very soon.
## [16:30]
Axios we do need. Here, I will introduce a new kind of component called async components. Hakirath,
asynchronous components. You are saying this function can be asynchronous in itself. Yes. But Hakirath,
I have never seen this before. These components, until now, when we did components in React, we never
created them to be asynchronous. They were simple functions that were synchronous from top to bottom.
Yes. But Next.13, the latest Next.js version, now lets you define asynchronous functions
in server components. If I write use client at the top, it will not work. You cannot have a client
## [17:00]
component that's asynchronous. But server components can be asynchronous. And that's exactly what I've
defined here. When you define an asynchronous component, what you can do is you can get all the data
at the top of this component, something like this. You can call the fetch data function, let's say,
which will do an axios.get to the backend endpoint, which is this thing right here
and return response.data. And we'll render data.name, data.email. Notice how this is slightly
## [17:30]
different from the code we had written until now. The code that we had written in React, first had to
define a state variable, then had to add a useEffect. So it used useState and it also used useEffect.
But notice this code right here. It simply says const.data = fetchData. In fact, you can also do this
right here. You don't have to define a separate function. But just to keep it clean, I've written
this logic in a separate function. You fetch all the data, store it in this variable, and then you render
data.name, data.email. You don't need a useEffect. You don't need a useState. You have a simple
asynchronous function, which does all the data fetching at the top. What were we discussing? We were
## [18:00]
discussing data fetching in React and in Next. In React, I showed you client-side rendering. In Next,
we're looking at server-side rendering and server-side data fetching. What does that mean? That
basically means this fetchData function is running on the server, is running. So if I log something over
here, logconsole.log response is json.stringify response.data, this log will not come in the browser.
This log, as you can see, came on the server. Does that mean we have followed this architecture?
## [18:30]
Request goes here. Next.js server sends a back-end request. As you can see,
this log is happening on the server, which means the Next.js server is sending this back-end request.
We have done data fetching the right way. We are fetching this data in an asynchronous component,
and this fetch is happening on the Next.js server, and what you're sending back to the client is a
HTML, which has this name and email prefilled, which has this returns HTML page with the user's
details. If I go here and refresh this page now,
go to the /user route. If you look at the HTML that comes out, let me refresh.
## [19:00]
The HTML that comes out at the top has my name and has my email in the HTML itself. This is what was
server-side rendering, rendering this page on the server and not deferring this fetch to the client,
following such a pattern. And that's exactly what we found. This is how you would ideally want to do
data fetching next. What is the benefit of this? Benefit number one, no water falling. It's not like
you first get something, then get something, then get something. You send a request, backend gets the
data, you get back the data immediately there. The Next.js server and the backend server can sit very
## [19:30]
closely versus the browser and the backend server can be really far on the internet. So if you go down
the react path, if you do this, then your browser is, you know, will send this request to a far away
backend server versus in this architecture, the Next.js server and the backend server can be very close.
In fact, we will eventually see that they'll be the same server. And hence doing this on the backend
makes much more sense than the browser sending the request to this backend. Notice there are two
backends now. There is the Cloudflare backend right here that we have written. There's our Next.js
server, which is also sort of a backend because it's running on a port and serving back HTML to the
client. Cool. So this is the architecture I would follow when building data fetching in Next.js.
## [20:00]
Let's see if there's something important here. Now that's pretty much it. The next question that you
might have is, Hakirath, what happens if this operation takes a really long time? What if fetch data
takes 20 seconds? This is a backend request, can take a really long time. How can I show a loader
over here when that happens? How can I show a loading page over here when the server is still fetching
the data? When the Next.js server, if let's say this fetch takes 20 seconds, how can I show the browser
some loaders? That is a good question. The answer is by using this file called loading.tsx. Just like
## [20:30]
you can define a page.tsx file. And if you remember a layout.tsx file, you can define a loading.tsx file,
which let's say exports default function, a simple div that says loading. Now, what Next.js will do is,
any time there is an asynchronous function, which is taking a long time for an operation to happen,
it will tell the client, bro, there you go. Render this for now. Render loading for now until this
operation succeeds. And when this operation succeeds, it will return the actual username and password.
## [21:00]
Let's try that out and see if it actually shows me the loader. If I go back here and refresh,
you will see, I see loading for a brief second and then I see my email and password.
So what is happening during the time this fetch data call happens. In fact, if I add
a delay of, let's say five seconds here, if I make this function wait for five seconds,
you will see the loader stays there for five seconds, which means if I stimulate the backend
is taking a long time, this data, before this data gets rendered, this loader gets rendered on the
screen, which is some very basic UX you want to provide to your user. If your user comes to your
## [21:30]
website and if the backend is really slow, you want the user to see loading. And how can you do that
in NextGES when you're doing server side rendering? In NextGES, you can define a loading.tsx in the
folder that's handling that route. If you want a loader on the top level, on the slash endpoint,
then you would define loading.tsx on the slash endpoint. If you want the same thing on the user
endpoint, then you define it on the user endpoint. Whatever you've done from here, whatever this
component renders is what appears during the loading phase of that endpoint. Harkir, does this only
make sense when I'm writing, when I'm writing asynchronous components? Yes. Creating a loader
## [22:00]
only makes sense when you have an asynchronous component that is doing some data fetching,
some asynchronous data fetching at the top of the component. If this was a simple synchronous
function, that's let's say returns Hi there, then there's no point of loading.tsx. There's no
asynchronous operation that's happening. There's nothing to wait for. So there's no point of a loader.
Even if I have loading.tsx with a synchronous function, you will notice I never see the loader.
So there's no point of defining this unless you are writing what? Unless you're writing asynchronous
## [22:30]
components. That's the next thing to learn. Okay. This loading.tsx only makes sense if you have an
asynchronous function that is doing some data fetching before actually rendering so that during this data
fetching state, this loader gets rendered and the user sees some feedback before they actually see the
data. Cool. That's all for slide number five, sorry, four as well, loaders in Next.js.
Next up, we'll understand how can you introduce backend endpoints in Next.js. Until now,
we are using our Cloudflare worker, the worker that I had written in a separate backend.
## [23:00]
How can you write your own backend in the same repository in which you're writing your frontend
code in Next.js is something we'll discuss next. All right. Until this point, we were reliant on
this API endpoint that would give us some dummy user details. Now we will bring this API endpoint into our
Next.js application. Our Next.js application until now looks something like this. It has a top level
app folder, has user loading.tsx and page.tsx and has a landing page that just renders. Hi there.
## [23:30]
If I run npm run dev, I see a basic website which currently only returns me HTML. If I go to this
page or if I go to the slash user page, in both of these cases, I see the backend returns me some HTML.
It took a long time. But the first thing that I get back from the backend is some HTML response.
What I want from the backend is not HTML, but a JSON response similar to this. I want to generate a
real backend endpoint. For that, the way Next.js 13, the one that we're using, lets you create backend
## [24:00]
endpoints. Number one, do file-based routing. So create whatever file route you want. For example,
let's say I want a API slash user details or maybe API slash user endpoint. And inside this, create not
page.tsx, but route.ts. Create a route.ts file in whatever route you want this backend to be exposed
at. And from here, if I export a function called get get with a capital G and capital T, I can return
## [24:30]
what's called a next response dot JSON. The next response is imported from here. And give it whatever
username or email, harkirath@gmail.com and the name harkirath. What I've done here is very similar
to if you remember in express, we used to write app dot get slash API slash user. And I would write
something like this over there. Rest dot JSON. Email and name. Just how you would write this in an
## [25:00]
express application. To do the same thing in an xjs application, to expose a backend route, you first,
rather than writing this route like this, you define it in the file structure, api slash user slash route.ts.
And rather than writing a dot get, you export a function with capital G-E-T, inside which you return
that specific response. You probably want to do, you know, do validation here, hit the database here.
For now, we're just returning some hard coded response. Eventually we'll see how can you actually
hit a database, get the data from there and return that from this backend endpoint. So this much code
## [25:30]
is good enough for you to create your first backend endpoint. How do I get the body? How do I get the
headers? How do I get the query parameters? The first object here is actually of type next request,
which lets you get the headers, the body, whatever you want. We'll be getting all of these very soon.
But for now, I've created a simple hard coded endpoint. If I go to localhost:3000/api/user,
you will see I get back a very basic JSON. And since I have this, since I have this endpoint,
I no longer need to, in my user/page.tsx, hit the workers endpoint that we were hitting. Now I can
## [26:00]
hit this local endpoint. I can start to hit my backend server directly from my next year server. So if you
remember, what was the flow like? Something like this. User sends me details. Until now, I was asking
another backend server for these details. Now, since this endpoint is exposed here, I can hit the same
server and get the response and return them back to the user. This is not something you should do.
Eventually, we will fix this. But for now, what have I done? Whenever the user wants to render this
user component, we first fetch the details from localhost:3000/api/user and then return that to
## [26:30]
the div/html. If I now try to go to the /user endpoint, I will see the email and password,
the username and email that I just wrote in my backend endpoint. So what have we done? We have
exposed a simple backend endpoint that lets you get the user's details. How do I create a signup
endpoint? How do I do a post? Pretty simple, right? Export function post where you get the request of
type next request. And then here you can get the body from the user as const body equal to await
## [27:00]
rec.json. Make this an async function. And then you can, you know, hit the database with username,
password and then return next response dot json message you are signed up. Something like this,
right? So that's how you can create multiple backend endpoints. This is how you can get the body.
If you want to get the headers, you can get them probably like this. For example, if you want to get
the authorization header, you can log it like this. If you want to get the query parameters. So what are
## [27:30]
the three things that the user can send? Body, headers or query parameters. Query parameters can
be done a few ways. One of them is next URL dot, search parameters dot get name, for example.
So this is how you can get the input body from the user. In our case, we just need the json body,
but let's say eventually you need the headers or the query parameters. This is how you can fetch them.
Let's try to see if these actually get logged. Let's try to send a post request with somebody,
## [28:00]
some headers and some query parameters.
So let's send a request to slash API slash user. Let's send somebody, let's send some
authorization header and let's send a query parameter. If I send this request needs to be a
post request, you will see what gets logged. The authorization gets, header gets logged and
let Hakirath gets logged, which is the query parameter name. And lastly, I did not log the body,
but if I do log the body, you will see all three things get logged. The body, the authorization
## [28:30]
header and the query parameter. So that's how you can do inputs, how you can get inputs from the user in
your backend endpoint. Hakirath, why did we not have to use express dot json middleware? Why did we not,
um, you know, tell what specific type of body parameter needs to be extracted? And the answer
is that next just takes care of it. You don't need a express dot json middleware to extract what,
extract the body from the request. Next takes, uh, the extraction, takes care of the extraction itself.
Um, and you're specifying what you want over here, which is why you don't really need the middleware.
## [29:00]
All right. This, this, this, this, all right. Good to go. Given we have a post endpoint,
we also saw that it works. I was able to send a request to it using Postman. Can we now create a
quick frontend that hits this endpoint? This endpoint doesn't do much yet. It should hit the database
with the username and password. We'll get to that eventually. But given this route, which has a post
signup endpoint, can we start to write some code, maybe in users/signup/route, sorry, page.tsx.
That would let the user sign up on the platform, a username field, a password field, and then a button
## [29:30]
signup. And if you remember, we discussed in the last video, it's a good idea to have all of these
components written in a separate components folder. So let me do that. We'll create a components folder
over here inside which I'm going to write signup.tsx. And here I can export either by default or a
function like this that returns this specific HTML or whatever XML. And then I can import this signup
## [30:00]
component in my user/signup/page.tsx. And this is the general way you want to write components in
XS. Basically abstract out all the components in a separate components folder. Let's see if user/signup
gives us something substantial now. As you can see, I see an input box, another input box and a signup
## [30:30]
button. It looks fairly ugly. So let's quickly fix that. Let's write some code that makes this
a slightly cleaner signup page. This line would vertically center it. This line would horizontally
center it. So that we basically have something like this centered horizontally and
h-screen, centered work vertically. Then maybe add some spaces here.
## [31:00]
Maybe wrap them inside. Oh, it's flexed. Let's see.
Add some padding to the classes. Class name group B-2.
And maybe some margin as well. And then maybe centrally align this button.
## [31:30]
And then maybe some
top padding here as well. All right. Let me go to app.css. So global.css, remove all the
black colors from the background. Maybe put this inside a card.
Equal to border. And rounded.
And maybe add some labels. I mean, make it as pretty as possible. You get the idea. Padding bottom of
## [32:00]
four. And then you can just make the button prettier if need be. I have, I think, some CSS
here on slide seven that you can copy as well. If you want to pick your landing page. I'm writing
everything from scratch, which is why it looks like ugly, but works for now. Let me add some padding
here. That's too much. All right. We have a basic signup page. What do we want on the signup page?
We want, when the user comes, put some data here and clicks on signup. We're able to send the
request to the backend. For that, we can create state variables.
## [32:30]
Username and password. And as soon as you begin to start using state variables, it will start to
complain. Okay. Why you need to make this a client component. So let's do that. And now,
anytime the input changes on the first one, set username as e.target.value. And then similarly,
anytime the username changes on the second one, you can set password. All right. Set the username,
set the password. What should happen when you click on the signup button? We should send out a request to
## [33:00]
axios.post/localhost/3000/api/user. That looks right. A post request to
api/user. How did you find that out? If you remember, we have a route.ts in api/user inside
which we have a post handler, which is where we'll be sending the request. So the body over here,
we'll have the username and the password. Let's say we just return the body for now. You know,
the user just gets back the username and password. Nothing else. We don't hit the database.
## [33:30]
We'll be getting here very soon, but just to make sure that the body is reaching the backend correctly,
I'm returning the body as such from the backend. Again, what am I doing? Anytime you click the
button, we send a backend request with the username and the password. What are these? These are eight
variables that are being set on these input boxes. All right. Let me save this. Let me open the network
tab and then let me try to send out a request. And when I do, you will notice it returns back
username and password, which means we're able to send the right things to the backend. We have a basic
## [34:00]
signup page clicking on signup on which sends requests to the backend, which means we're done
with slide number five, which introduces how to create a next.js backend endpoint. Slide number six,
that actually tells you that if you expose a get, a get request handler gets created.
And this is where we start hitting our local endpoint and stop hitting the Cloudflare worker endpoint.
Where was this? This was in user/page.tsx. We started to hit our own local endpoint rather than
## [34:30]
hitting the Cloudflare endpoint. And we're done with step seven, which is introducing a signup page.
Here is a prettier UI. If you want, we've also created a decent UI for our signup page.
Next up, we need to implement this backend endpoint. We have hard coded the values. We're just sending
them back. We're not really putting anything in the database. So we have not really implemented
CRUD operations. In fact, we don't even have a database. For that, let's move on to the next one,
where you create a database and connect your backend application to this database.
All right, next up, let's introduce databases in our applications. Let's basically try to
complete this signup endpoint so that whenever it gets hit, we're able to send some data in a database.
## [35:00]
Specifically, we'll be using a Postgres database and we'll be using Pisma as our ORM. Let's get right
into it. First step, whenever you're introducing a database is to get a test database to put data in.
For this, you can start it locally, or you can get one from NeonTech or Avian, which are all services that
give you free databases to kick things off from. I'm going to create a new project in Neon.Tech.
You can do the same or you can get one from Avian or you can start one locally as well. Doesn't matter.
Once you do, it will give you this URL that you can copy and keep it handy for now. Let me
## [35:30]
paste it over here and eventually we will see how we can use this database connection URL.
Step two is introducing Pisma to our application. The steps remain the same as a standard
express application. So the first thing you can do is npm install Pisma.
Second thing you can do is npx Prisma in it. This would generate a schema or Prisma file
inside which you should introduce your schema. In our case, we're writing a very basic application
where a user can sign up. So I would do something like this. I would create a model called user.
## [36:00]
I would give it an ID, which is let's say an integer, which is the primary key. And by default,
it auto increments. It has a username field or email field, doesn't matter. Both are fine. And then it has a
password field, which is also a string. If you want to make it more complex, feel free to, you can add,
you know, name over here, so on and so forth. In our case, we're going to keep it fairly simple.
Email, password, and ID. We have defined the schema of our database. Next step is usually whatever
database URL you have, which in my case is this dev database that I created, go to .env and replace
## [36:30]
this database URL with your own. Don't replace it with mine. Replace it with your own database URL. If you're
starting locally, that will be the local Postgres URL. If you're starting it on a service, use that service URL,
paste it over here. Next up, npx prisma migrate dev and give it a name. In my case, I'm going to call it
init, which means initializing the schema. And when I run this command, what happens? Let's wait for a few
seconds and then it will happen.
All right. Took a long time, but finally our database has migrated. I hope you understand what that means by now. It means that a
## [37:00]
migration holder was created here, which has the SQL query that actually ran on my database. As you can
see, it says your database is now in sync with your schema. After you generate, after you migrate your database, what is the next command you have to run? npx prisma generate. I don't think you have to run it. I think when you run, migrate it by default.
Oh, seriously, where did it go? When you run migrate, it by default runs generate. But either way, I just ran npx prisma generate. To do what? To generate the dot slash node modules slash add prisma slash client folder, which is my prisma client
## [37:30]
I don't think you have to run it, I think when you run migrate it by default, where did it go?
When you run migrate it by default runs generate but either way I just ran npx prisma generate to
do what? To generate the ./node modules /add prisma/client folder which is my prisma client
which is the library that I can now use to connect to my database. Next step should be fairly obvious
to you. You can go to signup/api/user/route.ts and here is where I need to send the request
## [38:00]
to the database so what can I do? I can first initialize a prisma client const client equal to new prisma
client if you import it by default visual studio code imports it in the wrong place so make sure
you remove /extension a few people were seeing this issue you need to import it from @prisma/client
initialize the client and then I'm assuming this is straightforward client dot user dot create
data username body dot username password body dot password
## [38:30]
sorry it's email my bad and there we go maybe I'll read this this is enough to put entries in your
database now there are a few things missing here you need to make sure that no two users can have the
same email so ideally your schema or prisma should have a unique annotation here which basically means
you cannot have two entries with the same email in the database what do you do next you migrate the
database maybe give it a name unique underscore email and then wait for it to happen again I think this will
take a long time
## [39:00]
all right it says a unique constraint covering the columns email will be applied on this thing
if there are existing duplicates this will fail in our case there are no entries in the database
right now so it shouldn't fail I press yes over here and then the database should migrate very soon
hopefully this takes a long time my database is slow because probably it's a free tier but never mind
seems like it happened it also seems like it automatically generates the client so I don't
need to rerun the client generation command and be pretty much good to go and now I have to make
no changes here this code will make sure that there's a duplicate entry that for email that comes the
## [39:30]
database will throw an error now because we've added a unique constraint here so I don't have to do you
know an if check above it okay if user already exists then return um we do we are doing that check at the
database level one thing you probably should do is wrap this inside a try catch and you know if there is an
error then you should send back a different status code to the end user probably something like this
if everything is good send this if everything is not good the next response dot json message
error while signing up and then maybe send the status like this 411 or something like that
## [40:00]
that covers a decent chunk of the post endpoint that actually hits the database let's see if it works
though if I have an npm run dev again notice single command to run both the front end and the back end
if I go to the slash signup endpoint or whatever the endpoint was what was our endpoint
user slash signup and if I try to put an email here and password here inspect network clear
everything click on sign up it's taking a long time which probably tells me something good is happening
while it gives us a 500 status code let's look at the exception it says you need to return response
## [40:30]
or next response oh my bad it needs to be a new next response oh no never mind that looks right
no response is returned from the handler oh i forgot to return here but the bigger issue that means is
there is an error so let's log that as well log e most probably the error is i'm not sending email as
a field maybe let's see payload has username they should probably send email as the field so i'm going
to go to um signup.tsx and replace username with email set email and then set email and then send email
## [41:00]
over here other than username now if i refresh put something random over here put something random over
here click on sign up as you can see 200 status code which means hopefully probably my entry reach the
database how can i confirm let me send it for the same user again and this time it returns me back
error while signing up which means seems like it's working as expected it's able to send data to my
database how can i confirm it even better i can go to the get endpoint that we had and here rather than
hard coding these details let me get a random user from the database and return that const user equal to
## [41:30]
await client dot user dot find first
and then return email user dot email and name user dot oops oh our user in the database does not have a
name so let me still return a hard-coded value here but the email at least we are getting from the database
you are not passing in where email
## [42:00]
to something or where id equal to something yes we're just getting the first user just to make
sure that things have reached the database we haven't yet fetched any cookie from here any jwt
token we don't have a middleware we don't know the user's id we have no authentication we're simply
making sure okay there is an entry in the database with a certain email let me refresh
the user endpoint now and as you can see loading followed by an email which i just signed up with
which is this random email which means databases are working we were able to put data inside the
## [42:30]
database we were able to use pisma to write very clean queries rather than you know writing an sql query
that's how you can do databases in next chess let me take you two steps one more time
install pisma initialize the pisma client create the schema for the user replace dot env with your own
postgres url migrate your database generate the client and then add whatever you want your actual
prisma logic to the api routes we updated the get to endpoint like this we updated the post endpoint like
this authentication is still missing we don't the user signs up we don't return them a jwt we don't
return them a cookie yet we'll come to that in the next auth section which will come probably after
this video but at least we're able to put data in the database next up better fetches all right next
## [43:00]
up comes something called better fetches if you remember from slide three i shared how we do data
fetching in next.js if you remember the final solution it looked something like this we had an asynchronous
function that we called at the top of an asynchronous component and then we returned to the user the
actual html this was great but if you remember from slide number let's see this one right here i told
you to change the function to now hit our own url we wrote our own backend url and that's what we
## [43:30]
currently have if i go to visual studio code and go to the frontend route you will see um the user
slash page this route is hitting the backend route that we wrote ourselves so at the top of this
specific component there's this fetch data function call that hits the same server apparently you look
at the slide on better fetches what does it say it says okay this is what you're doing the browser
sends you a request at localhost colon 3000 and in this component from the server you are sending a
## [44:00]
request back to the server you are sending a http request from this next server to this next server
which sounds a little weird why would you why would the server talk to itself using an http call why
would you not do a simple function call over here if you know okay this specific code is running on
the server why not simply write the db prisma logic here why should we hit ourselves through an http
endpoint why not just do a simple function call and that's what i mean when i say better fetches you
don't have to unless you're hitting an external endpoint in that case sure you have to send an http request
but if you are just talking to a database you can just write all the logic all the prisma logic here to
## [44:30]
actually talk to the database so this is what the final thing can look like you can rather than
writing all of that logic in an endpoint that looks like this we can simply move this logic remove
the get export from here and move this logic along with the prisma imports and everything over to
this fetch data function
the fetch data function now gets the user object from the database it does the database call here
## [45:00]
directly compared to what we were doing earlier where we were sending an http request to the same server
you can do the database call right here which is exactly what we're doing now the fetch data function
simply hits database a good question to have at this point is okay this file in which you've defined the
component has the prisma client import creates a new client over here doesn't that mean your front end
will get this client your front end can talk to the database why why this feels confusing is because
the file in which you've written the component is the same file in which you've written a bunch of what
## [45:30]
looks like back-end logic a bunch of logic that very clearly should reside on the back-end and not on
the front-end that is why this seems a little confusing but as long as you're using a server component
this code will never reach the front-end this function call will never reach the front-end only the final
render is what will reach the front-end which is why if i save this file and try to go back to the same
point you will see i see loading normally you will see i eventually see the email normally as well
when this becomes problematic is when you add a use client at the top if i add a use client if i make
this a client component and refresh you will see loading and then an error what does the error say it
## [46:00]
says prisma client is unable to run in the browser environment which means now it is trying to run this
and this on the browser so if you're using use client then you should not run any database
logic because you don't want your browser you don't want your browser to directly talk to your
database you want your back into the database and hence you need to make sure this isn't a client but
a server component cool this is a better way to do fetches in fact this is exactly how you will find
a lot of times we have done fetches in the cms code which is the code for this website
## [46:30]
app.hundex.com you can find the code for this website here and if you look at a bunch of components
here for example if i open sources slash app slash let's see courses slash we'll come to what this
is but if you open this and page.esx you will notice we have an asynchronous component which does
a bunch of fetches await get course await check access and if you look at these functions you will
see they're defined at the top and they do something to you know get the purchases of this user they
make sure you actually have access to this specific course so this is like a common pattern
to write asynchronous functions or asynchronous components at the top of which you do a bunch of
## [47:00]
authentication checks you do a bunch of course switching so on and so forth all right great
so we're done with slide number 10 which is better fetches basically don't do an http call here if it's
the same server simply do a user.find one more thing to keep in mind which is not problematic right now
is that if you are using next.js and if you're running it in dev mode which is what we're doing right
now you should probably not initialize client like this you still can and as you can see we face no
issues but as you you know restart the application again and again you will see a very common error
## [47:30]
that will come up which will look something like this there are already 10 instances of prisma
client actively running basically what happens when you're running uh the next year's application
locally in dev mode is as you keep saving as you can see code keeps on recompiling and you keep on
generating new connections to the prisma database and at some point you have a lot of connections
so to make sure you don't have a bunch of connections and you know you're only connecting to the
server once even if your application sort of reloads again and again you can convert it into what's called a
singleton this is again from the uh prisma docs where it says best practices for initializing prisma with
next.js and what do they say they say many users have come across the following warning with when
## [48:00]
using next.js in development so this will not be a problem in production but when you're running it
locally you might face this issue i faced it which is why i reached the specific um
blog post and there are a few discussions and issues that you can read through in the end what is
the problem in development the next dev command clears the node.js cache on run this in turn
initializes a new prisma client instance anytime you try to hot reload what does hot reloading mean
anytime you save a file this prisma client regenerates this can quickly exhaust the number of database
connections as as each prisma client instance holds its own connection pool what does that tell you that
## [48:30]
tells you if you are creating an xjs application if you're running it in dev mode if you keep saving files
again and again this client regenerates and when it regenerates it becomes problematic because you exhaust
the number of connections that you can make to the database what is the solution the solution is that you
instantiate a single instance of prisma client and save it on the global this object so here comes
you know a few new things what is the global this object and like what are they doing here this looks
like a lot of code let's try to read through this code what does it do it says import prisma client
from prisma client ignore this this is just typescript related things const prisma equal to global
## [49:00]
this dot prisma or prisma client singleton which is this function right here when you call this function
it returns you a new prisma client and then it says export default prisma lastly it says if the environment is
not production then global this dot prisma equal to prisma a lot of things are happening let's copy
this over to our codebase and go through it one more time you can store it wherever you want i'm going
to store it in a global db.ts file and if you look at the codebase again ignore everything just focus
on this line what does it say it says if we are not in production which means if you are in dev mode
## [49:30]
then global this dot prisma equal to prisma global this is something that does not change anytime you
hot reload if i save this again and again this global this variable does not change and so what happens is
if i do save files again and again and things hot reload and this file runs from top to bottom it
checks does this exist and if it exists it does not re instant instantiate the prisma client so this
initiation this function call only happens once even though you're saving the file various files again
and again and things are hot reloading let's see that in action let's put a log over here console.log
prisma client instantiated
## [50:00]
and let me add a log here as well that says inside db.ts given i have this log and this log
let's see how many times this new prisma client gets called as we import this prisma from this db.ts file
so the other thing we have to do is replace all of these instantiations with the global
add/db export so i can import client from add/db over here and do the same thing in page.tsx here
## [50:30]
that way i am getting this client from this db.ts file that the prisma docs itself recommend you to
import it from they themselves recommend can you generate this prisma client only once and use that
throughout your application let's see how many times this gets called every time we hot reload our
application let's see how many times this gets called if i run npm run dev if i try to visit
let's say /user you will see it says inside db.ts which means this got rendered and then prisma client
instantiated which means this got rendered let me save a few files you will see inside db.ts gets
## [51:00]
rendered again and again save this i save a different file which means the db.ts file is being imported
again but the prisma client is not instantiated again and again why because on this line we check
does global this dot prisma already exists and for dev environments if environment is not equal to prod
we do set global prisma dot prisma equal to this instantiated prisma variable let's remove this
let's let's say we don't do this global check or we remove the last line of code either one of them
if you remove then you will see both the lines get called again which means anytime this file is
## [51:30]
re-imported prisma gets re-instantiated we don't want that in dev mode which is why we have written
or created a prisma attribute on the global this object this global this object being the thing that
does not change anytime you hot reload so this is a standard file that you have to just copy over
once or write once if you are using prisma in the nextjs application if you go through again
the 100x devs website codebase you will see we have a source slash db slash index.ts file which looks
exactly the same we have a the folder structure is different it's not in a db.ts file it's in a db
## [52:00]
slash index.ts file but you get the idea this file is present in this nextjs codebase as well
that uses prisma that's it for the singleton prisma client why is it called singleton this is a
common pattern you'll see again and again whenever you're creating database connections you only
instantiate them once and if you know there's an instance of it that already exists then you don't
instantiate it this question mark question mark if you're a little confused with it's similar to
doing something like this if not global this dot prisma then do a const prisma equal to this
## [52:30]
so the question mark question marks of course you cannot do this because this const will be you
know limited to the scope but this question mark question mark basically means if this thing
doesn't exist then this it does this thing does exist then you don't need to run the syntax all
right another common thing to do is an or which basically does the same thing there's a slight
difference but for this specific use case both will work if this doesn't exist then re-initialize
the prisma client if it does exist then just store it as such in this prisma variable if you don't
understand this it's mostly fine the thing to know is the thing to understand is whenever you have
## [53:00]
an xjs application this is one thing you have to do to make sure it works well in dev mode whenever you
deploy this in production it's fine you don't need uh like this won't provide you any benefits because
we anyways are not doing any global this logic when you're in production mode lastly last thing
i like to introduce is something called server actions until now we've written a few api endpoints
the common one we wrote was ap look at the api slash user slash route dot yes we have a post
endpoint that a user can hit to actually sign up on our website and then this logic runs over there
## [53:30]
but and this is great this works for most practical purposes but there's one slight
not a problem in this but like a slight call it um inconsistent it's a slight inconvenience in this
post endpoint which is if you ever want to hit this endpoint from the server i repeat if you right
now where do we hit this endpoint from we hit this endpoint from the client whenever you're on slash
user slash sign up on this endpoint and you click on the sign up button a request goes out from the
browser from the client over to the server and that's when this endpoint gets called if i want to call the
## [54:00]
same thing on the back end if i want to let's say theoretically run all of this logic from the back
end then what do i have to do i have to let's say this endpoint let's say i converted this into
an async function and i want to call all of this logic here at the top await all this logic how
will i do that you might be like here i can send a post request something like this you can do that
but as you can see doesn't make too much sense to send an http request from this server over to the server
would it be nice if i could do a function call if i could do something like this function solve then
let's say i can call solve over here of course i need to pass the right parameters and then i can
## [54:30]
call solve over here as well i can import this solve function and just call it over here that would
be nice right how can you do this is this the right way to do it okay i expose the post endpoint and i
call the solve function and then again the solve function i can call here or could we do something
better this is where server actions come into the picture and they let you define a function that you can
call both on the client and on the server i repeat what did we see until now we saw okay this is the
browser and this is the next just server there can be an endpoint that this next just server exposes
## [55:00]
for example slash api slash user and you can hit this endpoint from the browser but if you ever want
to run the same logic directly from the server then you can either do an http call to the same endpoint
or you can abstract out all the logic from here into a separate function and then make that function
call from here and make the same function call from let's say this other server component this is a
server component that can make the function call and the whenever the browser hits the endpoint that
## [55:30]
can also make this function call that is one way to implement you know a generic function that can be
both called by a server component and called from the browser when the user clicks on a button or what you
can do is completely get rid of an http endpoint and define what's called a server action which your server component can hit
and also your browser can sort of call why do i say sort of call because in the end your browser is
## [56:00]
going to send an http request only but you don't expose this as an http endpoint if you've heard of rpc or
remote procedure calls or grpc this server action is very similar to that it is a function that you define
on the next just server and the client can call that function let's say the name of this function is
uh sign up then you can just call you can just import sign up from some file and then you can just call
sign up which under the hood will sort of call this function over here under the hood still send a
request to this backend server do run some logic and then respond back but you don't have to write a
## [56:30]
axios.get or axios.post here you just have to do a simple function call which under the hood will send an http
request and get back a response and the other benefit is in a server component also you can do the same
function call you can call sign up in this server component and that would just call this specific
logic over here directly this won't send an http request this browser will send an http request let's
codify this a bit and understand it a little bit better let's create a fresh folder it doesn't matter
## [57:00]
where but i'll create it inside app called actions since we're going to store all of our server actions
here can you define it outside yes you can find it wherever you want but i'm going to create an
actions folder inside which let's say i write user.ps which is where i'll define all of my user actions
what am i trying to do i'm trying to convert this post endpoint into a server action in the end both
of these things are something your browser can call you can either send an http request here or you
can take all this logic completely delete api slash user slash route.ps not expose the endpoint at all
## [57:30]
and rather expose a server action of course the way a server action receives inputs changes a server
action is just a function call or at least it seems like a function call both to this client and to
this server the browser will still send an http request but when you're calling it here on the browser
you will simply call it with you know a username and a password you don't have to do a axios.post
with an endpoint and somebody you can simply do a function call under the hood it'll send an http
## [58:00]
request and get back a response so the inputs now change to function parameters rather than
being extracted from this request the next thing you have to do is import
client from @/db and then make this an asynchronous function
password and here you can simply return sign up here you can return error or maybe you can just return
## [58:30]
booleans true means the user was able to sign up false means the user wasn't able to sign up
the only other thing to keep in mind is whenever you are creating a server action you need to specify
use server at the top. Akirat we did not have to specify use server at the top in these components
by default a component was server component if we added a use client it became a client component
yes when you're writing components like these whenever you're writing react components in that
case server is default and you have to add use client anytime you're creating a client component
but when you are creating server actions you need to specify at the very top okay this specific thing
## [59:00]
is a server action else what will happen is when a client component calls it it will feel like this
solve function or let's say this sign up function which needs to be exported
if a client component calls it let's say over here the browser will feel like oh this is a client function
the sign up function i've defined here if i copy it from here and paste this in this client component
then it will send the sign up function on to the client right it feels like this is a sign up
client component because it has used client at the top and you're calling a function which it will
feel like it is a client function unless you specify at the top you make this function even though this
## [59:30]
is a native function please don't send it to the client irrespective of which component calls it
irrespective of even if this is being called in a client component this still is a server action and this
needs to be called on the server which is why you need to specify at the top of a server action this is a
this needs to run on the server last thing you have to do now signup.tsx does not need to send
an axios request it can simply do a function call
and you can import sign up from
app slash actions slash users which is basically app slash action slash user.ts
## [60:00]
so we've done a few things here number one i defined a simple function but the only thing is i wrote
use server at the top and number two i called this function from a client component but you will
notice this function gets called on the server let's see how let me open this specific endpoint
user slash signup open the network tab and give random username and password click on sign up
you will see a request is going out even though the button on click does a function call even though
## [60:30]
the button on click is doing a function call over here still a request is going out under the hood
and the response is coming back because we have said this signup function needs to run on the server
so nextjs understands this is a server action that needs to be called it itself sends a request to
slash user slash signup the payload as you can see it sends the first argument and the second argument
as two objects and the response that it gets back is nothing surprisingly i would have hoped it would
have gotten back a username and sorry a boolean which is what we returned from the server
all right someone amongst you guys needs to now figure this out and comment it below the video
## [61:00]
and the first person who does gets a 50 dollar bounty here is the problem statement when you click on the
signup button as i said we are just calling the function over here in fact i can do a constant
result equal to await this signup and then do a console.log of result we are still calling a
function but under the hood since this function is being called on the client
and is being executed on the server a request needs to go out under the hood to the server and that's
exactly what's happening here if you look at it a payload of username and password is sent in some format
## [61:30]
to the backend that react server actions sort of understands that format and it returns you something
back if i resend the request and look at the logs you will see true is getting logged over here but
if you look at the network request i do see a request is going out i do see a few endpoints a few
inputs to to the backend server or like the function i'm not getting back any response and i'm sure
there's a very easy googleable answer to why i don't see a response here there is a response that
comes back from the server for sure i do see true over here what i don't see is that response in this
network tab so figure this out i'm sure there's an easy answer over here and let me know what the
## [62:00]
answer is i didn't spend more than five minutes time to figure out what's up here but what is
happening under the hood you are sending a request you're just calling a signup function but under
the hood a request is going out to the backend and you're getting back a response why is this cool
this is cool because i can do the same function call on a server component like this the server
component is fetching data i can do await signup and pass in some random data here of course you
probably don't want to do this like signup isn't something that your server should ideally be calling signup is
something that is usually initiated by the browser but let's say there's a function that you want to
## [62:30]
create that you want both the client and the server to call then it's a good idea for you to create
that function as a server action rather than defining it as an http endpoint if you go back to the slides
you will see what are the benefits of server actions number one single function can be used in
both the client and server gives you types of the function response on the front end this one's
important and if you've heard of trpc then this might sound obvious as to what this means but
basically when you are sending if i'm in my signup.tsx component whenever you're sending an axios.get
or an axios.post you don't know what the type of this response will be hover over it it says type
## [63:00]
of res is any but if i call signup hover over res it knows it's returning a boolean so i can get the
type on the front end component on the client component of a function that's defined on the server that's the
second benefit of using server actions and if you've heard of trpc that's the mote of trpc as well it gives you very
very nice types on both the front end and the back end lastly the other reason you would use this very
often is in forms and there's a very nice video by uh lee from i think he works at vassal um on how
## [63:30]
you can use server actions to create forms we've also sort of used a form over here this is an input
field and input field and you know a button but you can do forms a different way by using the form tag
basically f-o-r-m and server actions sort of natively let you hook into these forms which is something you can
find in this video if you're interested all right that's what server actions are that completes this
video there's still a lot to cover next yes which will be coming in the upcoming videos things like
next or things like um middle bears things like uh there's a bunch of things i will just so let's go
through them next at this point you don't have enough knowledge to do the assignment for this week but
## [64:00]
after the next video the next video will be on the difference between static side generation blind side
rendering and server side rendering after that video you can attempt the assignments for this week
i'll see you guys in the next one
