# 19.0.1 | Middlewares in Next.js

## [00:00]
Then we look at some code, some more code, and then understanding how you selectively
run middlewares in Next.js.
The way to do middlewares in Next.js is super weird, which is the reason that you don't use
them very often in Next.
I think this will improve over time, but right now, it's a little messed up how you do middlewares
in Next.js.
Thankfully, the biggest use case of middlewares is actually just authentication, which Next.Auth
takes care of, and you don't have to worry about writing authentication middlewares,
thankfully.
But yeah, you'll see throughout these slides, the way to do middlewares in Next.js is a
little immature, I would say, and I think it will get better over time.
With that context, let's get into it.
## [00:30]
What are middlewares?
Quick refresher.
Middlewares are code that runs before or after your request handler.
The request handler is the final code that runs, that handles your request.
If you're running some code before or after it, you can do that in middlewares.
It is commonly used for things like analytics, we'll see that example over here, but if you
want to track how many people are hitting your servers, middlewares are usually the right
place to put that logic.
Authentication.
We have seen this many times.
We'll also be seeing this when we reach the second part right here.
And lastly, a lot of times you want to redirect the user from one page to another.
And it makes sense to do that in middlewares for Next.js.
## [01:00]
It doesn't really make sense to do that for express what we're discussing in the first
slide.
But in Next.js, middleware redirects are a very popular use case.
With that context, let's get into it.
Let's look at the first code.
This is some very basic express code.
And what does it do?
It says import the express library, initialize the HTTP server.
It maintains a request count variable, initializes it to zero, and then we add an app.use function.
So basically means this will be our middleware.
You can also extract this function out and pass just the function name over here.
Either way, what this app.use is doing is adding something to request plus plus.
## [01:30]
It's increasing the value of request count by one, and then calling Next.
If you remember, what does this do?
This makes sure, this logic will make sure, any time a person sends a request either here
or here.
There are two endpoints that have exposed.
A get endpoint that just sends back the user hello world, and another endpoint that sends
back the user this global request count variable.
Any time either of these are hit, first the control will reach the middleware.
We will do request count plus plus, and then we will call Next, which will basically take
the control to the respective request handler.
That's what I wrote, right?
## [02:00]
What was the definition of a middleware?
Middleware is code that runs before your request handler, and that's exactly what happens
here.
This line of code runs before the exact request handler.
Let's try to look at this code really quickly.
This code has been sort of put it here in a copyable sort of code thingy.
Let me quickly open a terminal and add a new project here.
Call it, I don't even remember, are we at 19 now, very close to 19, offline 1, npx, npminit-y,
npxdsc-init, open it in Visual Studio code.
## [02:30]
I'm assuming these are like very straightforward steps now.
I open an empty project in Visual Studio code.
I will go to tsconfig and change the rootdir to be what, dot slash source, change the outdir
to be what, dot slash dist, and I will create a folder called src, inside which I will add
index.ts where I'm going to paste all of the code.
Let me move this to the right, let me move the browser to the left, let me copy this code,
and paste it over here.
I also need to install the dependencies, so npm install express, and add type slash express.
## [03:00]
Now if you look at it, the code is the same, let's see, is this logic running?
I have said app dot use function middleware, I can also do this if this sounds jarring, the
reason I did not do this is because you know you have to put some good types over here which
are very hard to find from express, you can find them easily, but you know if you put the
code directly over here the types are inferred and hence I don't see you know a type error
here, but if I pull it out, pull it out as a function, I have to explicitly give it types
here, otherwise it will complain that you know this has an implicit any type, so you can
do this, just give it any types explicitly, or find the real type, it doesn't matter,
either way this code probably is a little more easy to digest, that I have written a middleware
## [03:30]
function, and I am calling app dot use middleware, this line, what does app dot use do?
make sure this middleware will run before any of the following calls, which is why if I run
tsc-b to compile my code and then node /index.cs, and if I go to localhost:3000 in my browser,
you will see I do get back hello world, so this endpoint is working correctly, request count is
increasing and then the endpoint is running, let me run that a few times, now let me go to the
/request count endpoint, and it says 17, 18, 19, it's increasing, why is it increasing by 2?
## [04:00]
I'm sure there's a reason, I'll look at it later, I would assume it'll increase by 1, but it is
increasing by 2, can you guess why? I don't know why, live debugging, let me restart, 1, 3,
if I refresh this once, the middleware gets called twice, oh why do I know, do you know?
I know the answer, but do you know the answer, why is it if I'm refreshing the page, request is going
up by 2 and not 1, the answer is the browser by default sends another request, if I refresh this,
## [04:30]
you will see, there's a request that goes to the original thing, there is another request that
goes to the /favicon.iso, there's nothing over there, there's no 5icon that I have on this website,
5icon basically means 0, the thing that you see over here, the thing that you see over here,
the browser by default, whenever you visit something, it's favicon.ico, it's sending this request and
you know, the control is reaching the middleware for that second request, and then of course there's
no handler, which is why you know, there's a 404 over here, but that's why the request count is
going up by 2, if you want to fix this, you can either try this request via Postman, so if I send the same
request in Postman, then it will work, it will just go up by 1, or you know, you can ignore if request
## [05:00]
dot, you know, whatever, yeah, there you go, url equal to /favicon.ico,
only then do the request count plus plus, but you get the idea, this is what middlewares can be used
for, why did we use this middleware? For authentication, what were the other use cases of middlewares?
sorry, not authentication, this was for analytics, making sure you can track how many requests are
coming, what else can you use it for? You can use it for authentication, for example, if you look at
this code, we have written this auth middleware many times, import express from express, import JWT
## [05:30]
from JSON web tokens, initialize the express server, and then on any protected route of yours,
pass in the middleware, and what does the middleware do? It extracts the user's authorization header,
it checks how this user's token is valid, if it is valid, then it calls next and the control
does reach here, if it is invalid, then you send back a 401 status code to the end user, this is a
very commonly used middleware we have discussed many times in, you know, week 4, week 5, we're not
going to go through and try this out locally, if you've built any project like the ptm project
the first time we built it, or many projects like to do project that we've built, you've used
## [06:00]
middlewares in express, and this is how they work. The question is, middlewares in next.js,
how can I write a function that runs before or after your request handler? Let's see how to do that in next.js.
Very nice doc if you want to, try it out yourself. This is just the official definition that you'll
see here as well, middlewares allow you to run code before a request is completed,
then based on the incoming request, you can modify the response by rewriting, change the response
itself, redirecting the user becomes very important in next.js, is not really important in express,
because you know, in express, the backend requests are going from here, and you know,
## [06:30]
there's no point of a redirect on a backend request, if I'm sending you a bunch of backend requests
here, I can't really redirect the person's page by using backend requests, but you can do that in next.js,
because even the frontend request is being handled by next.js. If you did not understand this part,
it's fine, but that's what redirecting means here. We will eventually see this in action as well very
soon. Modifying the request or response headers, or modifying the complete response directly,
that's what middlewares let you do, and use cases, again, there is a very long list of use cases here,
the ones that we'll probably discuss today, we won't even discuss authentication, we'll do a very
simple analytics and logging, but if you want to build something like next auth yourself, then you will
## [07:00]
need to understand middlewares that most probably, the code that you will write will look something like
this, so if you go to the doc that's mentioned here at the top, and if you scroll down a bit,
you'll reach a section that shows you how can you manually set cookies, if you were not using next
auth, we have used next auth now for authentication, but if we were not using next auth, then this was
the way to go to actually, you know, set the cookies and do authentication. Cool, that's a brief of
middlewares next, let's look at some code, let's initialize an empty react app.
## [07:30]
My project will be called week 19 offline 2, going to select the defaults and open this in Visual Studio Code.
Going to wait for npm install to finish, open this on the left, there you go, npm install finished.
Next up, let me do npm run dev, make sure we have something running over here, if I run npm run dev,
## [08:00]
and open localhost code in 3000, I see the standard Vercel boilerplate frontend, all of this code
resides there in app/page.tsx, in app/page.tsx right here, if I change all of this to, you know,
whatever, hi there, and then hi there is what I see over here as well. Given that we have this,
let's create a middleware.ts in the root folder. Now the thing about nextts is that the reason I said it's
very weird the way they do middlewares is because they expect you to have a single file, I repeat,
they expect you to have a single file in your root folder called middleware.ts, where they expect you
## [08:30]
to put all of your code. Now they mention on their website, while only one middleware.ts file is
supported per project, you can still organize your middleware logic modularly, which means you can
still, you know, put your code in various files, but there will just be one global middleware.ts file
that will eventually export everything. So, the reason this is different from Express,
excuse me, the reason this is a little weird is because most projects won't really restrict you.
Most frameworks React or Express never says you will only create a single folder or single file called
middleware.ts, where you will put all of your code. But these guys too, they say bro, all the middleware
## [09:00]
logic will be extracted from here. If you want to write it modularly, you create other files, you know,
whatever middleware 1.ts, and then whatever is being exported from here, you can just import here.
So that's what they sort of suggest. We won't do any of that. We'll just have a single global
root middleware.ts, this file right here. But yeah, that's one of many reasons why middlewares are
very weird in next chess, or at least next 13. Add code to drag the number of requests. So the way
## [09:30]
middlewares work is you create this root file, and here you export a function called middleware,
where you get the request object, which I think is your next request.
And here you can sort of, you know, write all the logic you want to write before any of your endpoints
is hit, I repeat, before any of your frontend endpoints, or if you have a backend endpoint,
let's say api/user/route.ts export function get return next response.json message, you are locked in.
## [10:00]
So your backend request or your frontend request, irrespective of where the request is coming,
this middleware will run, and here you can put whatever logic you want. So in my case,
let's say I want to create a let request count equal to zero, and then do a request count plus
plus over here. Now in the real world, you would put this in a database, and you know, you won't be
storing it in memory, we're just showing how you can do analytics. Of course, real world analytics
are done a different way. Given this, how do you call next is the next question. How do you call next?
## [10:30]
Where do you tell my next function should run? And the answer is, you can call it by doing next
request dot next or next response dot next. You can get the response from here and return
this final response to the end user. So what are we doing? We are running some logic before the actual
handler. We can of course run some logic after the actual handler as well. And that is the exact
definition of a middleware, right? It lets you run some logic before your main logic and then run some
logic after it as well. That's what middleware let you do. Let's see if this actually does what it says,
though. Let's put a log after it. Console dot log. Request count is this much. If I go back here
## [11:00]
and refresh, you will see request count is 123456. There are a lot of requests coming. If I open this,
there are requests, you know, JS files as well and a bunch of other files, which is why, you know,
it's going up by a lot. We will see how you can restrict that. But right now, as you can see,
even if I go to a front end page, request count goes up, which means the middleware gets called.
And even if I go to a backend page, API slash user, and then press enter, refresh,
refresh, refresh. As you can see, as I refresh this, the request count goes up.
Akira, where have you done app.use middleware? Excuse me. We're not using express. You don't
## [11:30]
have to do app.use anything. We are using next.js. Next.js does file based routing. So it understands
all of your files, including it understands that you have a global middleware.ts where you've put some
logic. So that's how you do very basic middlewares in next.js. Now, what is the problem in this?
The biggest problem is it runs on all routes. I might want, I only want the middleware to run on,
you know, some API routes. I might want, I want this middleware to run only on, you know,
slash API slash user routes. So if you want this, if you want to restrict where the middleware runs
## [12:00]
is when, you know, next.js becomes even weirder. Let's see how, let's see how you can run or
restrict this logic to run on certain endpoints. This one just shows how you can, you know,
run the same thing on a backend route as well. So create a API slash user slash route.ts that we've
created already in my visual studio code, API user route.ts and then middleware logic over here.
Lastly, selectively running middlewares. How can you say you might only run this logic for these endpoints?
And this is where it gets very weird. As you can see, it doesn't give you a very easy way to restrict,
## [12:30]
okay, this function will run on a certain middleware. There is one thing you can do,
you can export a config over here, which I don't remember the exact thing that you need to export.
Let's see. Where was the reference code? There you go. Yeah, you can export a const called config,
where you can say, if it matches this pattern, only then the middleware should run. So you can do some
selective middleware running. Okay, this middleware only runs. When the request comes to, let's say,
slash API, slash, any path star, which means it doesn't matter what comes after API. If an API
## [13:00]
endpoint is being called, then the middleware should run. If a frontend route is being called,
then the middleware should not run. That is what this matcher lets you match on. So now if I save this
and, you know, open it in Google Chrome, you will see request count goes up if I go to the backend route,
does not go up if I go to the frontend route. So you can do some filtering, but you can only put one
thing here. What if you want some logic to run on slash API slash user slash star,
and then another logic to run on slash page slash a dot HTML, whatever. So you might want to run
logic selectively. And this is this matcher logic is in the best. It'll help you do some filtering,
## [13:30]
but not a lot. So if you really want to do filtering, the way you do that is like this,
which is, you know, a little weird if you ask me, but yeah, you just extract the current path name,
you do a request dot next URL dot path name, and then you do all your text. If the path starts with
slash admin, then maybe I should do something like this. I should redirect the user somewhere.
If it starts with something like dashboard, then I should actually run the logic, so on and so forth.
So you selectively run logic by writing a bunch of if statements, that looks very weird. Yes,
that is very weird. But like, you know, that's how things are, unfortunately, in next right now,
I'm sure they will make changes and you know, make it cleaner. But right now, if you want to use
## [14:00]
Middlewise, for, you know, either doing something before a request is called, you know,
console dot log or whatever request count plus plus or doing something after request is called or
redirecting the user to some other page. For example, if someone comes to your slash admin page,
you might want to send them to, you know, a slash sign in page. That's how you're trying to log in.
You don't have access. Let's say, you know, if the user is coming to slash admin, you do some checks
over here. If request dot whatever, you know, user dot is or, you know, whatever your admin
checking logic is, if that is not true, if this is not true, then you can send the user back to the
## [14:30]
slash sign in page. If I first log in and only if you are or, you know, someone specific will be
let you access the specific resource. Let's see if that works though. Let's see if the user is getting
redirected when they go to the slash admin page and when they go to the slash dashboard page,
then nothing should happen. They should still reach the final dashboard page. You open this on the
right. Let me go to localhost.com/admin and you will see it takes me to the slash sign in page. Now,
there is no sign in page over here, which is why, you know, you see a 404, but if there was a sign
in page, sign in slash page.tsx export default function, return div sign in page. If I save this,
## [15:00]
refresh. Even though I'm trying to go to the slash admin page, I am being redirected to the slash sign in
page. A lot of people asked this during the PTM project. When you were doing the PTM project in express,
people were like, how can I protect routes? How can I, if someone is trying to access the slash
admin route and they're not logged in, how do I take them to slash sign in? That's a little hard
to do in react, not hard to do. It's just, we'll get to this when we go to the next video, which is
going to be on client side rendering and server side rendering. But basically what happens in a react
application is if you hit a slash admin endpoint, you still get back the front end for the slash admin
endpoint. And then somewhere in your JavaScript logic, do you actually redirect the user to, you know,
## [15:30]
whatever slash sign in. So for one minute millisecond, you still get back the admin page.
That's a security vulnerability. You get back the admin page. You just get the UI of it. You get
maybe if the admin page has, you know, an input box over here, an input box over here and some button
over here, you get that UI for a flash of a second. And then you can just redirect the user to
slash sign in. You can also write client side logic so that the user never sees this. But the first
request that goes out to slash admin will return the user an index.html. In that index.html,
there might be an index.js which redirects the user, but the first request will get back an
## [16:00]
html. Versus in the next.js, our very first request, if I go to slash admin and if I open the
network tab, you will see if I go to slash admin, the very first request gets back a 307 status
code. It says 307 temporary, temporary redirect it. The first request itself redirects the user.
Versus if you try the same thing in a react application, the very first request won't redirect
the user. The very first request will return them some HTML CSS and JavaScript. JavaScript will run.
It will probably hit some backend endpoint. Check if the user is logged in. If the user is not logged in,
then it will refresh the user. So that's where you know server side rendering, collides side
## [16:30]
rendering comes into the picture. But we'll understand that in the next video. What have
we learned in this video? How to do global middlewares in next because that's the only way you can do
middlewares. Now, if you look at the middlewares.ts file of app.netx.com, you will see here we have
put the logic that if the user is trying to access a page that starts with slash courses. So if the
person goes to you know app.netx.com/courses/3 or something like that, we ignore what this is.
We get their token, some token we get. If the token doesn't exist, we redirect the user. If the token does
exist, we still check, is this the most latest token? And if that's not the case, we also redirect
## [17:00]
the user again to invalid session. Okay, I don't understand this. Yeah, you don't need to, but I'll
tell you where this is used. This is used in to maintain, to make sure two people are not logged
in at the same time. If I'm already logged in here with an ID, if I go to Brave now, and if I log in
with the same ID, I don't know how I'm logged in here. Let me log in both of them.
So I am logged in in my Brave browser and I can, you know, freely visit the course. Now, let's say I
share my credentials with a friend of mine and they log in here in their Chrome browser. Now,
## [17:30]
this Chrome browser session is the most active session. This person has access to the course.
The original person, the Brave browser person, if I now go to any page, you will see it says slash,
I went to slash invalid session and then that redirected to slash sign in. But the logic that ran,
that took me to slash invalid session is right here. Okay. Yeah, the user has a token,
but if this is not their latest token, if someone else has overridden their token,
then you redirect them to slash invalid session. That is where we use middlewares currently in
ab.redx.com. As you can see, it's not a lot of logic because yeah, you don't want to put a lot
of logic in a single file, which is, you know, very weird pattern that they have. Thankfully,
## [18:00]
authentication is taken care of by next auth, so you don't ever worry about, you know,
middlewares in next, if I'm being honest. That's all for this one. I'll see you guys in the next one. Bye-bye.
