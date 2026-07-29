# 16.4 | NextAuth

## [00:00]
Alright, welcome to a video on nextAuth. If you haven't already gone through the last
video on authentication, might be a good idea. This introduces cookies. This one will introduce
how can you use cookies for authentication, but delegate a lot of things to this library
called nextAuth. Akhirath, can I do things without nextAuth? Yes, nextAuth is just one library
## [00:30]
that lets you do authentication. It's very popular, it's very modular, it lets you connect
to various data sources. By data sources, I mean logging with Google, logging with Facebook
and a bunch of other providers. So, it's pretty extensible, it's good enough, it's mostly used
everywhere, no one rolls their own authentication in Next.js. Many people do want to know. But
generally, this is good enough, you know, a great abstracted library that takes away a lot
of pain for authentication in Next.js. What is nextAuth? NextAuth is a library that lets you
do authentication in Next.js. Can you do it without NextAuth? Yes. Should you? Probably
not. At least in a Next.js project. Does it work outside of Next.js? The name itself
## [01:00]
has NextAuth? Probably does not. Popular choices to do auth include external providers. These
are websites you might have heard of, autho.com and clerk.com, this one is where you become very
famous initially, suddenly. These websites let you do authentication fairly easily, like
one-click authentication, even if you don't know cookies, even if you don't know, you know,
a library like NextAuth, if you want to really get off the ground very quickly, you can use
an external provider. What is the downside? They're very, very, very, very, very expensive. Keep
that in mind. FirebaseAuth isn't expensive, but, you know, clerk can author on another level.
And the problem with FirebaseAuth is it's very hard to move out of Firebase if you're using
## [01:30]
FirebaseAuth. So that's the reason I wouldn't use these. It's very hard to move out of them,
and since they get expensive over time, they've, of course, made it in a way, it's very hard
to move out. But it's a good idea to just, you know, keep things in-house, but at the same
time use a library that extracts a lot of things, so you don't have to write a lot of code. In-house
using cookies, you can still do something very similar to what we did in the last class. What
was the last class? This authentication class right here. You can do something similar in
Next.js API server as well, like the API route as well. But again, probably shouldn't
do it, just use NextAuth. Amazing library abstract a lot of things for you. Before that,
## [02:00]
why not use JWT plus local storage? Why do you even need cookies? Why does NextAuth
rely on cookies compared to local storage? And we already answered this in this authentication
video, but let me again take you through a brief of it. The problem is, if you have a
React application, then the first request that goes out to, let's say, facebook.com, the response
that you get back has the index.html index.js. This response does not have any user-specific
things. This is the reason you can distribute this via a CDN, a content delivery network. This
## [02:30]
is the reason. These can be cached. But when the second request goes out, when you get
back the HTML just here on the front end, in the browser, then whatever request you send
out, you can use the local storage program, send it along with it. That's how React
works. You cannot do the same thing in Next.js. The first request that goes out in Next.js
goes out to your next server, and this one needs to have some authentication information. If
you are storing everything in local storage, you cannot send that over in the very first request.
If you remember from the last video, the example that I showed you was, if you go to app.headxdevs.com,
the very first request, if I refresh this again, sends this cookie over here. But it does not
## [03:00]
send an authorization header. I cannot do. Please go here and set authorization header as local storage.getitem token.
You cannot do that. Whenever you go to a website, either the browser is by default sending a header,
which cookie is the best example for. Cookies are sent by default. Or you have to go down the
React cloud and do client-side rendering. You have to do something like this. Okay, by the
first request, we'll have no authentication information. So first, just give me the JavaScript
## [03:30]
bundle. And eventually, in the follow-up requests, I will send over the token. Why is this
bad? Because this has client-side rendering. And Next.js isn't a client-side rendered server. If
people come to this website, I want them to see this immediately pre-rendered from the server,
which means they need to send me authentication information in the first request itself. This
is why you need to use cookies. In Next.js, you cannot use local storage, unless you're doing
client-side rendering in Next.js, which you shouldn't, which means you're doing all of this
insider use effect on the client, which takes away the benefit of using Next.js, right?
## [04:00]
Next.js gives you the benefit of SEO optimization. It gives you the benefit of, whenever the first
request goes out, the response that you get back will have all of these courses rendered,
so that, you know, when Google comes to this page, you can see all these courses, and SEO
optimize your page. It understands that these all courses are part of this specific
App.js.js cohort. If I refresh this again, the first request that goes out, if you look
at the response, in all the HTML, there is, you know, courses, all this information here,
0 to 100. You get the idea. It's right here in the HTML. There's an image tag and everything.
## [04:30]
So it's able to index it. Google is able to index it pretty well. For that, you need to make sure
the first request is carrying some authentication information, which cookies let you do.
Cookies, by default, will send whatever cookies were set in every request.
That's why you cannot roll your own, you know, local storage authentication in Next.js.
It will still work if you do client-side rendering, but then it takes away the benefits of using
Next.js, which is server-side rendering. We discussed the same thing in a little more detail
in the last video as well. Okay, so Next.js is the framework. It uses cookies for authentication.
## [05:00]
Let's see how it works. Next.js. What is Next.auth? Next.auth.
It should be Next.auth. Let's you add authentication to your next app. It supports the following
providers. As I said, it lets you, you know, do login with Google, login with GitHub, login with Facebook,
login with Facebook in very simple, you know, one line of code. This is the default code that you see
on the website. Don't worry about it if you don't understand it. If you go to Next.auth and search for this,
you'll see it gives you, you know, a basic code of how this will work. We'll eventually write this
slowly and slowly and try to understand this slightly better. If you look at the live demo, you'll see
## [05:30]
this is a random website and if I click on sign in, it takes me to this page where I can sign
in with GitHub. If I click on this, it will take me to an authorization page. I can authorize
Next.auth and you'll go back to the page and have me login. That's why you want to use Next.auth.
Is there something else here? No. Okay. Let's move on to the fourth slide.
Alright. Next up, let's understand catch all routes. They'll probably call it dynamic routes as well.
Basically, if you're building a Next.js application and you want to catch all the requests that are going
out to, let's say, /api/auth/user/api/auth/random/api/auth/123, so on and so forth.
## [06:00]
Basically, any request that starts from /api/auth. How would you write this code?
We discussed this a little bit during our Next.js class, but let me do a refresher/explain
this one more time. Let's go step by step and try to create a simple Next.js application.
npx create next at the rate of latest. This is the command that you run that lets you bootstrap
a simple Next.js application. I hope it's right. I think create next is the right package.
And after that happens, you just have to open it in Visual Studio Code. Let me do that.
## [06:30]
This might not be the wrong. Create next. Create next app. So npx create next app.
I'm going to call it week 16, yes, yes, yes, yes, yes. Basically, keep pressing enter.
And I'm going to open this folder in Visual Studio Code.
I'm going to go back to the terminal and make sure everything is up and up. Seems like it's
still installing. I'll wait.
There you go. Installation complete. Now, I want to add a route that catches all requests
## [07:00]
on /api/auth/anything. A, B, C, D, E, doesn't matter. Any request that's going on to /api/auth/ whatever.
It could literally be this as well. It could be /api/auth// another route/ another route/ another route/ another route/ another route/ another route/ another route/ so on and so forth.
Doesn't necessarily mean you can only put a single thing. You can have like multiple, you know, some routes afterwards.
I want to catch all of these requests. What does catch mean? It means I want to write a handler that will handle all of these requests, irrespective of what the route is.
## [07:30]
How can I write that in next yes, specifically next 30? The answer is you can do something like this.
Whenever you're adding the next folder, add it like this. Square braces dot dot dot and then give this a name.
The name here doesn't really matter. It will come later on, but you know, it won't be a part of the route handler.
I can name it auth routes. Yes, sounds good. And then inside add route dot ts.
## [08:00]
Now, any request that's coming to /api/auth/ whatever. Doesn't matter how many subroutes or subroutes you call.
The request will be handled by this guy export function get return next response dot json message.
This is what every get request that's coming here will catch. This is a global catch or more specifically, you know, what was it called?
What did I put in the slides? A catch all handler. Any request that's coming to /api/auth/ whatever will reach here.
## [08:30]
Let's see if that's true. Let me run npm run dev. Go back to the browser and open this and go to /api/auth/random.
I get back message asd. I can do something else. Still get back the same thing. I could do something else. Doesn't matter how many I add.
Says message asd. What if I remove? If I just go to API, it says page not found. But anything at api/auth/ whatever will be caught by this specific endpoint.
Here, why did API/auth not get caught? The answer is the handler for that will be here, right?
## [09:00]
API/auth/route.ts. If I add one here, api/auth/route.ts. Then this one will handle /api/auth/route.ts.
But if you want /api/auth/ anything, then it will be this route handler. If I add a post here, then every post request to /api/auth/ anything will be caught by this post handler. So on and so forth.
Hopefully, that's clear. Not too difficult. The only question you might have is, how do I know the exact route? Where this request is coming from?
## [09:30]
How can I extract this domain over here somehow so that I know where this request is coming?
Because in the end, you'll have, you know, when you're writing something like this, you probably need access to this dynamic parameter.
A place where this is used in app.100x.com is when you go to a course. As you can see, it says /courses/3. If I go to a different course, it will say /courses/2.
So this is also a global catch somewhere in this website. That's handling all requests to /courses/ . courseid/page.tsx.
So you can basically do the same thing on the front-end as well. This is an API route, but I can also have a global catch or global page that handles all the front-ends
## [10:00]
at a specific endpoint like /courses/1, /courses/2. If I, you know, add something like this over here. If I add, you know, courses.
I guess we can try to build the same thing. /courses/ anything, which means dot, dot, dot, courseid. Save the wrong thing.
And then index dot, no, page dot tsx, export default function, return, dip, course page.
## [10:30]
What did I do? I created a front-end page that handles all requests on /courses/ anything.
So if I go to localhost/3000/courses/1, you will see it says course page. If I go to /courses/2, course page.
Question is, how do I extract this 2, 1 over here? Or how do I extract the same thing over here?
Because if you look at the website, you can go deeper and deeper. /2/169/170. All of these are probably being handled by a global catch.
How do I get all of these dynamic routes somewhere, let's say, you know, here? How do I access these dynamic routes?
## [11:00]
And the answer is, if you remember, the first argument you got here was the request argument.
Next, request.
From which, you know, you can access the body, the cookies, things like these, or the headers.
The second argument that you have has this thing called panels.
I'm not sure if it's inside or outside, but let's see.
Let's try to, let's make this any, let's try to log these panels.
So what exactly is this second argument over here?
Let me refresh the page.
## [11:30]
Let me go to this end point.
And what do you see?
You see the params that got logged.
That makes sense.
Supposed to be like this.
Has a key called params, which has auth routes, which is the same thing I had here.
And it has the current page I'm on, /asd/ads/asd, so on and so forth.
So if I log, firstly, if I make sure I destructure params from the second argument.
Then the type of params would be something like this, auth routes, string id.
## [12:00]
Now this might be very complicated to you, if you've not done TypeScript specifically.
So you can totally do this also.
You know, arg, any arg means argument.
And the thing that you need access to is basically, console.log, arg.params.authoroutes.
Is that it?
Is that it?
That's it.
Now if I go back to this page, let's see.
It renders asd, ads, asd, ds, which is exactly the four routes after /api/auth.
Asd, ads, asd, ds, asd, ds, asd, ds.
## [12:30]
So arg.params.authoroutes, or if you want to get fancy, from this arg, you can destructure
params over here.
If you want to get really fancy, you can actually also destructure auth routes over here.
This is some fancy maths, not maths, fancy way to extract keys from an object.
You don't have to.
You can always totally do this.
Or you can get a little fancy like this.
If I'm going to try it, let's see.
There you go.
## [13:00]
If you look at the log, I refresh this page.
It gives me the same thing.
If I want to give, generally a good idea to not use any, you know, give it a type.
But again, if you don't understand this part, it's mostly fine.
But you should, you know, brush up your TypeScript skills a bit.
I don't want to confuse you with TypeScript in an XTS class.
But if I had to write the right type for it, it'll look something like this.
All right.
Spend some time here.
If you know, this seems very complicated.
And if it takes you more than 20 minutes to figure it out, then you know, just use arg,
and do an arg.params.authoroutes.
It's the same thing.
## [13:30]
And you know, feel free to give it in any type for now.
The good thing is, we don't have to do any of this.
This is just to understand these catch-out routes or dynamic routes.
As you know, what this syntax even does, we don't have to write any code here.
The library next-auth that we're using will write most of the code.
We just need to understand if a request looks something like this.
It means it's a catch-all handler.
And any request that's coming out to /api/auth/ whatever can be handled by this guy.
And this guy can access what the current route is.
What do I mean by the current route?
I mean, in this case it is asd/asd, asd/ds, we get the idea.
## [14:00]
It could totally be, you know.
api/auth/user/1, here you see user 1.
Oh, do you see it?
You don't see it, right?
I don't know how long I've been doing this.
Let me move them to the other side.
User and one get logged if you are at /user/1.
If I go to /user/2/3, I see user 2, 3.
That's the idea.
That's how you get the set of routes.
You don't need this for next auth.
You'll eventually see how you know.
We just add a bunch of next auth code over here and it just works.
Let's get to that probably in the next slide.
Let's see.
Yeah, there you go.
Let's get to that in the next slide.
## [14:30]
Alright guys, my mic is back.
My audio might be suddenly much better than yesterday.
Now we're going to understand how you can actually integrate the next auth library.
Why did I teach about these catch-all routes?
Because they're needed when you use the next auth library.
The next auth library says,
Any request that starts from this, please let me handle it.
In fact, if I go to app.netxdevs.com, click on login over here.
And put a random email and password.
When I click on the login button, you will notice the request goes out where?
To /api/auth/something.
## [15:00]
/api/auth/something.
The third one starts with /api/auth/something.
What does that tell you?
All the requests that start with /api/auth, this library says,
Kibaro, we will handle.
So just give me a catch-all on this specific folder.
So what's the first thing you have to do?
I've cleaned up my project a little bit.
Feel free to do that on your side as well.
The first thing you have to do is, add a catch-all on API, auth, dot, dot, dot, next auth, and then route.ts.
## [15:30]
And here, export const get equal to some function.
Export const post is also going to be some function.
Question is, what exactly all the get requests that are coming to /api/auth/anything?
And what exactly should all the post requests be handled by?
Should it be a function you write yourself?
Or should it be something that comes from the next auth library?
So the first thing you have to do is install next auth, npm install next slash auth.
And then generally you would look at the docs, right?
So look at the next auth docs, or, you know, I've summarized all the steps here.
## [16:00]
After you've done an npm install of next auth, you will add the handler.
Thing to notice is, it should be /api/auth.
And this should also be small next small auth.
Don't write a random name here because whenever the request is being handled,
the next auth library is accessing it in, you know, params dot next auth variable.
So this next auth and this folder name should be right.
Shouldn't be next auth, this shouldn't be next capital A-U-D-S.
Given that, the question is, what should this handler be?
And the answer is, this handler is, this function that comes from next auth.
So, const handler equal to next auth, call this.
## [16:30]
You have to pass in some arguments which we haven't right now.
We will very soon.
But this is how the catch all route at /api/auth/anything looks like.
It says, bro, any request that's coming to get, any get or post request that starts with /api/auth/anything.
will be handled by this next auth library.
Inside the next auth library, somewhere there is some code that is able to, you know, do session management.
That's how, you know, that's why the first thing that you have to do is this.
And that's how next auth handles authentication.
Question is, what do you pass in here?
How do you tell it, okay, you have to do a login with password, email, or you have to do a login with Google, so on and so forth.
## [17:00]
And the answer is by adding something called providers.
Next auth lets you add high level three types of providers.
If I go to next, auth, get started.
You will see there's a section called providers here.
A bunch of providers, auth O, GitHub, email, discord, so on and so forth.
And if you look at configuration, it will tell you we have broadly three types of providers.
Auth providers, which means login with Google, login with Facebook, login with GitHub, Twitter.
## [17:30]
Email without a password, which means, you know, password less login.
The user comes to your website, and there's a single input box for them, for their email.
They put their email here, they press a button below it called submit, and an email goes out to them.
Whatever their email is, email.com.
And then they click on a link here, and that actually, you know, verifies their identity, and they log into this website.
We won't be discussing this today, but you know, password less email login is fairly common.
Fairly common, at least if not passwordless email, you might have definitely seen passwordless OTP, like phone numbers.
## [18:00]
You might have gone to a mobile app, well, common mobile apps.
Okay, they don't ask you for a password.
They say just give me your phone number.
I'll send you an OTP to your phone number.
Put that OTP here.
So this is what the second type is.
And the third type is credentials.
This basically says, do whatever you want.
Here you have to, it's opinionated.
Log in with Google, login with Facebook, opinionated.
Log in with email, passwordless.
Here it is like, build it however you want.
The credentials for it allows you to handle signing with arbitrary credentials.
Such as username, password, or two-factor authentication, or hardware devices.
Or even if you want to do login with MetaMask.
If you know MetaMask or you know Web3 a little bit.
## [18:30]
Web3 authentication next auth.
Look at this link.
This website, as soon as I opened it, it opened this wallet of name.
So even when you want to do this, you will use the credentials provider.
So that's what this third type does.
We are going to implement today, login with email and password.
So we'll use the credentials provider.
We'll also understand auth and login with Google.
Right.
Let's understand how can we add our very first provider.
The provider that uses email plus password.
Let's see how we can create an authentication strategy.
As I said, this specific strategy.
If you are using the credentials provider, you can use it for username, password.
## [19:00]
But you can use it for phone number based password.
You can use it for any specific strategy you might have.
You might have a website where there is a single input box that says admin password.
And whoever has the admin password and writes it over here and clicks on submit.
Gets access to your website.
So it purely depends on how you want to architect.
What the login input fields look like.
But most commonly, what are the input fields?
It's email and password, right?
So that's what we try to implement in this section.
Steps to follow.
There are a few steps here.
So, you know, one by one, let's try to understand all of them.
Step number one is if you remember Visual Studio code before this.
This is what we did.
We wrote a handler inside which we passed in a config.
## [19:30]
The question is what should we pass in the config?
How do you tell it?
You have to use login with email and password.
And the answer is by giving it a provider's array.
Okay, bro, you are going to have these providers.
Google, Facebook.
And right now, we are going to do credentials provider.
And where does this come from?
It comes from import from, let's see.
I have to open them side by side here.
Even I don't know where it comes from.
From next dot slash providers slash credentials.
Okay, they are going to be multiple providers.
Eventually, we'll add login with Google and login with Facebook here.
So, you know, we'll have something like Google provider and Facebook provider so on and so forth.
## [20:00]
Right now, we have a single credentials provider.
Okay, what does credentials mean?
Okay, we decide what the credentials are going to look like.
We decide what the input fields are going to look like.
If you look here, it says username and password.
So, we'll see what that is very soon.
Credential providers accepts an object as an argument where you give it a name.
We'll see where this name comes in handy later on.
Let me write email over here.
We'll see what that means.
Credentials.
Okay, what all input boxes do I have?
Do I have a simple admin password?
No.
So, we have two input fields.
A username field.
## [20:30]
And a password field.
So, that is what we have to share over here.
Okay, we will have two input fields.
We expect the user to give us two things.
And if you look at it, we don't simply say username string.
It is an object where you have to specify.
Okay, what is the label of this?
We'll see what label means.
What is the type of this?
Is it of type x or password?
We'll see where this comes in handy later on.
And what is the place holder of this?
Let me change this to email and password as well.
If I open these side by side again.
Now, one thing that's left is this authorize function at the end.
Let me add it.
## [21:00]
But I'll share later what this specific guy does.
For now, I've just given it some basic arguments.
You will have a username field.
You will have a password field.
And your name is email.
I still see a red squiggly over here.
Cannot see credential provider because it's credentials provider.
And this will be small c.
This is all the code that I have to write.
To add login with email and password.
I still need to fill in this third thing over here called authorize.
We'll see what that is very soon.
But even just writing this much code will give you something.
Let's see what that something is.
If I type npm run dev.
And go to localhost:3000/api/auth/signin.
## [21:30]
Can you see my website has a very nice HTML page.
Where there is an email field.
This looks similar to the label over here.
If I change this to username.
That is what I see here as well.
So that is what this label means.
Type text.
If I am typing inside.
I see the text over here.
And placeholder email.
If I remove this.
There is a placeholder here called email.
Similarly, password.
Label is password.
I see password here.
Type is password.
Which means if I type something.
I see stars over here.
And placeholder is also password.
If you have a fancy website.
## [22:00]
If my user needs to have username also.
Password also.
And let's say an OTP also.
Then you can add a third argument here.
And if I refresh.
I see username, password and OTP.
Of course if I replace these.
So depends on how you want to roll your authentication.
But most websites will do what.
They will just do email and password.
So that's what we are going to stick with as well.
This is good because it lets you be very flexible.
And by flexible I mean you know.
As you saw a while back.
We saw a web 3 page like this.
A web 3 authentication next auth.
If I go here.
This page is also a website.
It's written in next.js plus next auth.
And as soon as you visit this page.
Your wallet opens up.
And if you look at the code a little bit.
## [22:30]
They also have a credentials provider that they are using.
And if you look at it.
They have a single credential called address.
Which is your public address.
So this is very flexible.
You only see a simple use case right now.
Because your email password is the most simple use case.
But you can extend this to 10 different things.
Which is why this credentials provider is super powerful.
Given that now.
The question is what happens when you give it an email and password.
And click on the sign in with email button.
Maybe even before that.
You might ask Akira where is signing up.
I need a sign up page as well.
Should I go to slash auth slash user slash sign up.
And the answer is no.
Next auth is not a user management library.
Next auth says bro you need a sign up page.
## [23:00]
Create your own sign up page.
I don't care.
Go to create a sign up folder.
Create a page.psx.
Export default function.
Return div.
Sign up page.
Have input fields here whatever.
Whenever you want to send the user to the sign up page.
You send them to your own created sign up page.
When they click on you know.
Add an input field here.
Text.
Button.
Submit.
If I have like a.
I can add placeholders here.
But you get the idea.
We could add them.
So the username field.
Password field.
And submit button.
You create this yourself.
You write the logic.
## [23:30]
You know.
Put the user in your database.
So the username field.
Password field.
And submit.
You create this yourself.
You write the logic.
You know.
Put the user in your database.
So the username field.
Password field.
And submit.
You create this yourself.
You write the logic.
Put the user in your database.
Next auth is a session management library.
Next auth says right.
Given you have a user in your database.
Whatever.
I will create cookies for you.
When the user comes to this page.
After you sign them up.
Send them to this page.
I will create cookies for them.
I will manage the session.
I don't know how you store your users.
Or where you store your users.
That purely depends on you.
That is why.
## [24:00]
Next auth will never give you a sign up page.
That you have to build yourself.
And you know.
User creation yourself.
What this guy will let you do is.
Do session management.
Which means it will let you.
Create cookies.
Create JWTs.
And you know.
Send them to the browser.
That is where this third authorize option comes into the picture.
Ok.
Whenever the user writes an email and password.
Control will reach here.
When they click on sign in with email.
When they click on sign in with email.
Control will reach here.
You.
As in the developer.
Has to write the logic.
Const username equal to credentials dot username.
And then password equal to credentials dot.
Password.
And then I have to do a prisma dot user.
Dot.
Find one.
## [24:30]
You get the idea.
Where.
Email.
Is username.
Password.
Is whatever the password is.
And then if you find it.
Of course you don't have prisma right now.
Which is why you see the right quickly.
But if you do find it.
If you did have prisma.
Then you can return the credentials of that user.
By credentials I mean.
Whatever you want.
Is stored in the.
Stored in the jwt.
I want the id stored.
Which will be user dot id.
I maybe want the email stored.
Which will be user dot email.
So on and so forth.
And in case there is an error over here.
This will throw an error.
The error will show up on this website.
So.
The way you do authorization.
The way you do authentication.
The way you make sure.
When the user clicks here.
## [25:00]
Some logic runs.
That tells the next dot likely.
This is the user.
If things are fine.
And if things are not fine.
If there is ever an error thrown here.
You know.
Or if user doesn't exist.
If you have.
If there is no user with this username and password.
If you have.
You can simply return null.
Next dot will understand.
The credentials were incorrect.
And it will let the front end know.
So if I do return null over here.
Let me remove everything else over here.
Let me log username and password.
Just to show you.
And you know just credentials.
Console.log credentials.
If I log credentials.
And return null.
Then you will notice.
If I refresh.
And save.
It says sign in field.
Check the details you have provided.
But.
If I return.
## [25:30]
A real user's id.
And maybe their name.
Of course this will come from.
The database eventually.
If I return.
A real user's id.
And maybe their name.
Of course this will come from.
The database eventually.
And then you know.
Email.
If I sign in with email.
Now.
It logged in.
As you can see.
I reached the front end page.
We haven't written any logic.
That shows the user.
Their name.
Their feed.
Their whatever.
But at least the login succeeded.
If I refresh this page.
One more time.
Let me remove this error.
At the top.
And you know.
Put some random credentials.
And click on.
Sign in with email.
## [26:00]
As you can see.
User name and password.
Reached the authorize function.
We didn't do any validation here.
But eventually.
You should do validation.
And then we returned.
With this user detail.
These are the.
Details of this user.
So that is how.
You add a credentials provider.
That lets you do.
Log in with.
Email and password.
What have we not written.
We haven't written.
Any database logic yet.
Which we can eventually write.
Whenever we are creating.
A full fledged project.
The other question.
You might have now.
Where do I see the user's detail.
You are telling me.
I will say sure.
If you.
Put some user name and password.
Go to the network tab.
Click on sign with email.
## [26:30]
You will see.
The response that you get back.
Has a.
Set cookie header.
Which tells you.
The server returned you a cookie.
That looks like this.
Next auth session token.
And hence you know.
You know.
That the server has returned you some token.
Now if I refresh.
Any page.
Including local score in 3000.
You will see the same cookie.
Going out in the request.
Request headers.
If I go.
There you go.
Next auth session token.
Okay.
By the cookie though.
Has been set.
And nowhere did I have to write.
You know.
Rest.cookie.
Token.
Something.
Next auth library.
Took care of it.
## [27:00]
All you have to do was.
Tell the next auth library.
Like this is my validation logic.
If the user is logged in.
I will return you the user's details.
If the user is logged in.
Or if the credentials are right.
If not.
I will return you.
Null.
And then you can tell the user.
If the credentials are incorrect.
This is the starting point.
Of creating.
Sign in.
Or basic sign in page.
In NextJS.
Using next auth.
But there are a few more things to do right.
What you want to do is.
As I said.
Maybe show a sign in button over here.
Yeah.
That's probably a good idea right.
When the user comes to your landing page.
You want to show them a sign in button.
When they click on the sign in button.
They should be redirected to.
Slash API slash auth slash sign in right.
How do you do that.
## [27:30]
Because I can just write a button.
And add redirect to slash API.
You can do that.
But.
Why not do something like this.
Let's go back to.
The top level page.
App slash page dot ESX.
And let me add an app bar here.
What does an app bar mean.
Go to any website.
You'll see you know.
A top bar over there.
It doesn't have it.
If you go to app.xf.com.
This thing is called the app bar.
And this usually has the login button over here.
So let's try to add a login button to our website.
I've added an app bar.
Let me go to.
Components.
Slash.
App bar dot ESX.
Let me export.
Export.
## [28:00]
An app bar over here.
What do I need.
I need a button called sign in.
Where does.
This redirect.
Where should this redirect.
On click equal to.
Where should it go.
It should go to.
Remember.
Const.
Use router.
From.
Next.
Slash.
Navigation.
Port.
Const router.
Equal to use router.
And then.
You can do a.
Router dot push.
Slash API slash.
Auth slash.
Sign in.
This totally works.
If I go back to my website.
You will see it says.
App bar is not defined.
Because.
## [28:30]
I need to.
Go to.
Page dot ESX.
It says.
Use router is only allowed.
In client components.
So if I go back here.
I should probably make this.
A client component.
And now.
If you look at it.
I have a sign in button.
In the app bar.
Of course.
It's the ugliest app bar.
That you've seen.
But you get the idea.
But click on it.
It takes me to the login page.
This is great.
You know.
And you know.
This totally works.
But.
One thing that.
Next.
Provides you.
It provides you.
These functions.
Out of the box.
## [29:00]
Sign out from.
Next dash.
Auth slash react.
And you can call.
This here directly.
You don't have to do.
Any of the router logic.
Just call sign in over here.
It will automatically.
Take you to the sign in page.
And.
This also gives us.
The benefit of adding.
Like a log out button.
Where all I have to do is.
Call.
Sign out.
From.
This library.
And it will sign the user out.
Now if I go here.
I see two buttons.
Sign in and log out.
If I click on sign in.
It takes me to this page.
If I click on log out.
It will actually log me out.
We'll see that eventually.
As you can see.
These are things that.
You know.
## [29:30]
Next.
Off provides you out of the box.
You can just call these functions.
You don't have to.
Worry about writing your own.
Navigation logic.
Great.
One more thing that you should do.
Before you proceed.
Is.
Add these two.
Secrets.
To.
Your top level ENV.
You might not have this.
Top level ENV.
So go.
To the root folder.
And creator.
And over there.
Paste the next.
Auth URL.
Which means.
Where are you doing.
Authentication right now.
We're doing it at.
But when you deploy this.
To you know.
Wherever your website is.
Then you have to.
## [30:00]
Replace this with.
My website.
Make sure to replace this.
Next.
Auth URL.
And this secret is.
The secret that's used to.
You know.
Encode your tokens.
Whenever you know.
Whenever you're logging in.
Stayed.
JW.
Token.
This is the password for them.
Very similar to how we've.
Used passwords in the past.
For.
Doing.
If you remember.
JWT.
Sign.
Whenever we did a JWT.
Sign.
The second argument was a password.
This password.
We're storing over here.
In this.
Top level.
Env file.
This is something you should.
Never share with anyone.
## [30:30]
This is an open thing.
It doesn't have to be.
You know.
The .env file isn't really a secret.
But still you know.
Good place to show it.
The next.auth secret.
As you can see.
I'm already using.
In.
You know.
The credentials provider.
At least here.
I did not add that logic here.
So let me do that.
If I go to.
What is it called?
Next.auth.
Yes.
Here I can add a secret.
Which in my case.
Is going to be.
Process.env.
Next.auth.
Secret.
Whenever you're.
Encoding or decoding.
Using a JWT.
Use this secret.
Next up.
## [31:00]
We need to wrap.
Our application inside.
A session provider.
That comes from.
Next.auth.
React.
Very similar to.
How we've used.
Recoil.
Route.
What if I make it.
A client component.
You shouldn't follow.
Thousand patients.
But even if you do.
It will tell you.
You cannot export.
This metadata from.
Client component.
You need it in a.
Server component.
Server component.
So generally.
Good practice is.
Whatever.
Context.
Providers.
That you need.
Be it.
Recoil.
Route.
Or be it.
## [31:30]
The session provider.
You put them all.
In a separate file.
Called.
Whatever you want.
But you know.
I usually call it.
Providers.psx.
And here.
Number one.
You make this a client component.
Number two.
You export.
Const.
Providers.
Which you know.
Or export function.
Provider.
Doesn't matter.
Which.
Wraps everything inside.
A session provider.
You can give it.
Any type for now.
If you want to get fancy.
You can also give it.
Children.
React.
React.
No.
Here I wrote a bunch of things.
## [32:00]
Let me explain.
What this.
Provider.
TSX does.
It does.
You put them all.
In a separate file.
You put them all.
In a separate file.
Called.
You can call it.
Whatever you want.
But you know.
I usually call it.
Providers.psx.
And here.
Number one.
You make this a client component.
Says.
Whoever wants to use me.
Please use me.
Like this.
And pass me.
Some children.
How do I pass.
Providers.
If I import this correctly.
How do I pass.
Providers.
A prop called children.
Should I do this.
Children equal to something.
No.
## [32:30]
If you remember from the past.
Anything that you pass.
Inside a component.
Automatically reaches this.
Children prop over here.
The question is.
Where does this.
Root layout.
Get children from.
The answer remains the same.
Even root layout is a component.
And someone.
Whoever calls this.
Passes it some children.
Get rendered at the very end.
Inside.
HTML and body.
That's what root layout does.
And now.
Along with HTML and body.
We wrap it inside.
All of our providers.
Which exist in a.
Land component.
Specifically.
We only have session provider.
100x devs.
Code base.
You'll see we have.
Theme provider.
## [33:00]
Session provider.
Recoil root.
In this.
Top level providers.
TSX.
And you know.
We've wrapped.
Everything inside.
These three providers.
So whenever you have.
Client side providers.
That you need.
Usually a good idea.
To put them in this.
Top level providers.
We'll see.
Why we need this.
Later on as well.
Given that.
We have this provider.
And we've wrapped.
Everything inside.
This provider.
Next step is.
How can you now.
Begin to see.
The user's details.
Present in the.
Token.
The answer is.
## [33:30]
Ab.
TSX.
If I go to.
Ab bar.
You can simply use.
A hook called.
Use session.
That comes from.
Next.
Auth.
React.
And you can.
Render.
Session over here.
Because session is an object.
And you can't query.
Put an object here.
If you do.
It says objects are not valid children.
Which is why you have to.
Wrap it.
Inside.
JSON.
Stringify.
Refresh this.
Somewhere.
Where is this coming from?
It's coming from the.
Next auth configuration.
Where currently.
## [34:00]
I return this user.
For everyone.
Doesn't matter who is logging in.
Doesn't matter what the credentials are.
I completely ignore the credentials.
Over here.
I just log them.
And return.
A hard coded user.
And you can get the details of that.
Hard coded users here.
Eventually.
When you hit the database from here.
You will get the real.
User information here.
This.
Use.
Session.
Hook.
Is what you can use for.
Client side components.
To get information.
About the user.
The next question you might ask is.
Server side component.
Let's say.
There is a page here.
Called.
User dot.
User slash.
## [34:30]
Page dot tsx.
Given that.
This is a server component.
How can I.
See the user details here.
Fault function.
Return div.
Server.
User component.
How do I see the user details here.
And you might think.
I can do the same thing.
Const.
Session equal to use session.
And render it.
But.
As you can see.
It comes from.
Next auth slash react.
To use this session.
On a server component.
This is a server component.
I haven't added.
Use client at the top.
Which is why.
If I now go to the slash.
User page.
You will see an error.
It says.
## [35:00]
React context is unavailable.
In the server component.
If you are using a server component.
You have to use the.
Get.
Get.
Server session hook.
Const.
Session equal to.
It's not even hooked.
Your function I think.
Async.
You have to number one.
Make the function async.
Number two.
Await on.
And of course.
Stringify this.
And now.
As you can see.
I see the user's name.
And email.
In a server component.
In a component.
That's not rendered.
On the client.
Where do we see the client component?
In the app bar.
If I add an.
If I render the app bar here.
## [35:30]
Then you will see.
I see the user's details.
Here as well.
In the client component.
This has some extra information.
Status authenticated.
I see it on the.
Server component as well.
This is great.
It's a great start.
We see.
The user's details.
On the client.
And on the server.
One more question.
You know.
User.
Slash.
Route.
Dot.
Yes.
Answer is the same.
Right?
Export function.
Get.
You can still use this.
Get server session.
And get the user's details.
Let's say I do this.
I can just return.
Next response.
## [36:00]
Dot.
Jason.
Session.
Export async function.
There you go.
Now if I go to.
Slash API.
Slash user.
I see my.
User details.
What happens if I log out?
Click on log out.
Everything goes away.
User is logged out.
Anywhere.
If I log in from a different user later on.
I will see that user's details.
So.
This is how you can get a user's details.
In a server component.
In a client component.
And in an API route.
The question from here is.
How can you get the ID.
Right now.
If I click on the sign in button.
If I sign in.
You will see.
I see my details.
I don't see my ID anywhere.
## [36:30]
If you remember.
When I went to.
This specific endpoint.
Whenever we were returning.
The user's details.
Along with the name and the email.
I was returning their ID as well.
User ID 1.
Anywhere.
Neither is it in the client component.
Nor is it in the server component.
Neither.
It is.
In the.
Slash API.
Slash.
User endpoint.
How do I introduce the ID here.
Why is the ID not there in the first place.
And the answer is.
NextAuth by default does not send.
You know.
Everything that you pass here.
It will not send the ID.
If you do want to send the ID.
You have to use something called.
Callbacks.
Which we will see very soon.
But let's quickly summarize.
What have we done.
We created the.
## [37:00]
Simple nextAuth provider.
Handle sorry.
Which handled all the requests.
That come to.
Where is that.
Slash API slash Auth slash anything.
Simple credentials provider.
Added a few dot env variables.
Created an app bar.
That takes the user to the sign in page.
And signs them out.
Created a providers dot tsx.
Right.
So.
Why is the ID not there in the first place.
Why is the ID not there in the first place.
To the sign in page.
And signs them out.
Created a providers dot tsx.
That.
Currently just wraps the application.
Inside the session provider.
In the future.
If we need recoil route.
This is where we will add it.
Wraps the layout with providers.
If you.
The thing that we have defined here.
The providers component.
## [37:30]
We actually wrap the app inside.
This providers component over here.
Get the users details in page dot tsx.
Which was a client component.
Get the.
Get the users details.
On a server.
By using the.
Get server session function.
Get the users details.
In API out.
By again using the.
Get server session function.
Next up is.
How can you persist more data.
For example.
The user ID.
Or something else.
In.
All of these hooks.
How can you get access.
To the user ID here.
The answer is by default.
Next off will not give you them.
If you do want it.
You can use something called.
Callbacks.
There are a bunch of references here.
But what are callbacks.
In next off.
## [38:00]
Is what something we'll discuss next.
Alright.
Let's look at what callbacks are.
Next.js.
Allows you to.
Hook into various parts.
Of authentication.
What are these callbacks.
As you can see it says.
Sign in.
Redirect.
Session.
And JWP.
Next off gives you access.
To these callbacks.
Which is.
Basically a bunch of functions.
Inside which you can write.
Some of your own logic.
For example.
If you look at.
The sign in callback.
To begin with.
Use the sign in callback.
To control if a user is allowed.
To sign in or not.
Basically means.
What is the logic you want.
In.
This credentials provider.
## [38:30]
But.
If you want to block.
Certain people.
Let's say.
Everything is fine.
The user.
Was present in the database.
All good.
But you want to.
Callbacks comes.
Outside.
If you want to.
Prevent.
A certain user.
From blocking an application.
What you can do is.
Add.
A sign in callback.
If user.email.
Is you know.
Random.
Person.
At gmail.com.
Then.
Don't let them.
Sign in.
If you want to.
Hook into.
The lifecycle events.
After the sign in has happened.
## [39:00]
Before letting the user know.
They have signed in.
If you want to.
Prevent certain users.
You can.
Use the sign in callback.
And similarly.
A bunch of other callbacks.
The ones that we will need.
Are.
The JWT callback.
And the.
Session callback.
Let's start with the.
JWT callback.
This callback is called.
Whenever a JSON web token.
Is created.
For example.
At sign in.
Whenever a token.
Is being created.
You can hook into this callback.
And look at.
What is being encoded.
As well.
So let's try to.
See what this JWT callback.
Gives you.
When it gets caught.
## [39:30]
If I open visual studio code.
I can add.
A JWT callback here.
Which if you look.
If you look at the arguments here.
Gave you.
Token which is an important one.
And in our case.
At least for now.
Until we use.
Are going to be the important ones.
Let me console dot log.
Token over here.
And return.
Token from this function.
The callbacks.
Goal is.
If you want to change the token.
Please do it.
If you want to add something here.
Remove something here.
If you want to.
Token dot user id.
Equal to something.
Or.
Token dot type.
Equal to admin.
Do it here.
And then return it back.
In code.
## [40:00]
That's what the JWT callback lets you do.
If I.
Log the token here.
And try to re-sign in.
So let me go to.
Local host code 3000.
Or API sign in.
And sign in here.
As you can see.
What gets logged.
Name Hakirat Singh.
Email.
Sub one.
What is this sub Hakirat.
And then you know.
Expiry time.
Initiated time.
So on and so forth.
What is sub is the question.
Name and email.
I understand Hakirat.
They come from here.
Is sub the id.
And the answer is yes.
This is a common pattern.
Whenever you are signing a JWT.
You don't put an id there.
You put in a subject.
That means.
## [40:30]
The token that is being encoded.
Has the id in the sub field.
Can I change it.
Can I do.
Token.
Dot.
User.
Id.
Equal to.
Token.
Sub.
You can do that.
If you want anybody.
I don't like that convention.
I'm going to add a user id field here.
You can do that.
And return this new token.
And now whatever JWT is being encoded.
Will have a user id field as well.
That you can use.
And eventually show.
On the front end.
That is what the JWT callback lets you do.
The most popular thing you use it for.
Is you know.
Just logging the token.
And seeing.
What exactly is being encoded by the JWT.
Is the session callback.
## [41:00]
Let's look at that one.
The session callback is called.
Whenever a session is checked.
By default.
Only a subset of the token is returned.
For increased security.
By default.
But it will not return.
You know.
The id and a bunch of other things.
IIT.
EXP.
So on and so forth.
It will only give you a name and email.
Very you know.
Clean fields.
Fields that are usually public.
It does not return the id by default.
If you want to.
You can use the session callback.
And you know.
Update the session.
So that whatever reaches the front end.
Extra.
So.
## [41:30]
Why do you need the session callback.
You need it.
Because.
If open visual studio code.
Session.
Token.
User.
Session.
Dot.
User.
User.
Id.
Or so.
User.
Dot.
Id.
Equal to.
Token.
User.
Id.
Or you can do.
Token.
If.
Session.
And.
Session.
User.
Then.
Do this.
I am going to type that up.
You can get rid of it by doing it any here.
Or you know.
Fix it.
## [42:00]
The right way.
For now I am just adding in any here.
And now.
If I refresh.
Do you see.
With the email and the name.
An id field.
Yes.
I do.
Do you see it here.
No.
I don't.
I do see it on the client.
We will see how you can fix this later on.
But.
At least on the client.
I am now receiving an id as well.
How?
I hooked into the session.
And said to the session.
User.
I updated the session variable.
Okay.
Along with the other things that you have.
Let me log the session here.
Along with.
Name and email and.
Image undefined.
## [42:30]
Because I never gave it a profile image here.
Along with other things that you have.
Please have this id as well.
And send it to the front end.
I know next.
Auth.
Feels.
By default only a subset is sent.
But I know as a developer.
Id is an okay field to send to the front end.
And hence you.
That's what.
The session callback lets you do.
Do you need the JWT callback?
No right.
You can totally remove the JWT callback.
And be like.
Token.sub.
And then again the same thing will happen.
So you don't really need the JWT callback.
You do need the session callback.
Given this information.
And the front end has access to the id.
The question remains.
How will the back end get access to the id?
Let's understand that next.
So if you go to the slides.
You will notice.
I have referred.
## [43:00]
An issue here.
Basically.
Look at this issue.
It pretty much says.
GetServerSession is not returning the database user.
Slash user id.
Which is the same thing that's happening for us.
The server side component does not have the id.
The client side component does.
The way to fix that.
That's mentioned in this issue.
If you look at the most popularly looked at.
At a comment here.
So I finally figured it out.
Easy mistake actually.
When you are calling getServerSession.
In a server component.
Or in any server environment.
Make sure you pass the auth options as an argument.
This is what we were missing.
Or slash we are missing right now.
So the one thing you have to do.
If you need access to the id.
On the server.
## [43:30]
Is step one.
Move this next.js config to a separate file.
Let me.
Copy this.
Next auth config.
Basically the object that you are passing in.
Into a separate file.
You can pass it wherever you want.
I am going to pass it in.
Lib/auth.ts.
Export.
Const.
Next_auth.
Equal to this.
And use this variable.
Both.
Over here.
In the.
Next_auth/route.ts.
And.
Wherever you are using.
GetServerSideSession.
So if I paste it here.
You see it.
## [44:00]
If I paste it.
Here.
You see it here as well.
So.
Now.
If I look at the browser.
You will see it has.
You know the server component has my name.
My email.
As well as my id.
So.
Whenever you are using.
General rule of thumb.
Whenever you are using GetServerSession.
Make sure you are passing in the next auth config.
Make sure you extract out the config.
Into a separate file.
Even if I go to.
Slash API slash user.
Which is the.
End point that we have created.
Here also you have access to the id.
If you have access to the id.
You can do 10 different things with it.
You don't usually need access to these on the server.
You can always hit the database for these.
You do need access to this on the server.
Which is why you know.
Id is super crucial.
## [44:30]
For you to be able to fetch.
In.
You know.
An end point like this.
That's all for this slide.
Let me see if I am missing something here.
That's pretty much it.
Here is the final code.
If you don't want to code it yourself.
And in the upcoming.
Two slides.
Adding Google provider.
And adding GitHub provider.
We will see.
How easy it is for us to.
Update this config.
Only very slightly.
Log in with.
What are the two.
Providers are supporting.
Google and GitHub very soon.
But if you understand these two.
You can add any other provider.
Alright.
Now you will see the actual power of.
Abstraction.
And you know.
How easy NextAuth makes it.
For you to add providers like Google.
So if you open this page.
## [45:00]
It will tell you.
First you have to.
Create some credentials.
In your Google account.
So.
This will only work.
If you have a GCP account.
You will have to create.
A Google Cloud account.
And over there.
Go to this link.
Whatever is present.
On the official page.
And create new.
Credentials.
Click on create credentials.
And OAuth.
Client ID over here.
It will ask me a few questions.
And then give me some credentials.
What kind of application is it.
It's a web application.
What are the authorized.
JavaScript origins.
I have not deployed it anywhere.
So it's just going to be.
Localhost:3000.
What are the authorized.
Redirect UIs.
Here.
## [45:30]
Then you should do this.
If you have.
If you're tying it on your localhost machine.
Then it should be.
Localhost:3000.
/api/auth/callback/google.
Again.
Where will this callback be called.
Or be handled.
In the next auth handler.
And that's it.
You can't create.
I mean.
If you want to understand how OAuth works.
That's a whole different story.
You know.
Adding it is as simple as that.
If I copy over this client ID.
Let me put it in my .env file.
Because that's.
And usually where you should put it.
Google ID equal to this thing.
I will of course get rid of this.
Before the class ends.
Client secret.
And you should not share this with everyone.
## [46:00]
And given that you have this.
If you go back to the docs.
You will notice.
It's as easy as adding this.
To your providers.
And you will have login with Google.
If I go to.
Author.ts.
Along with my credentials provider.
I add another.
Google provider over here.
I of course need to import it.
Let me do that.
And then client ID.
You see a type error here.
Feel free to.
Use this as a better way to fix it.
But.
You can just default to an empty string.
Because the type error is.
If I string or.
Oh well.
Number is not assignable to string.
Why is that?
Oh my bad.
## [46:30]
Look at the type error.
It says string or undefined.
Is not assignable to string.
Basically TypeScript doesn't know.
If this actually exists or not.
In your .env file.
But here what it does exist.
I know.
But TypeScript doesn't know that.
TypeScript doesn't inspect this .env file.
Which is why.
Just fall back it to an empty string.
So that if the type error goes away.
It understands if a string was needed.
And if this is undefined.
It will still fall back to a string.
That's it.
As long as you know.
The keys here are right.
Google client ID.
Google client ID.
Client secret.
Google client secret.
If I.
Started already.
If I go here.
Localhost colon 3000.
If I click on the log out button.
It logs me out.
If I click on the sign in button.
## [47:00]
Along with the username and password.
I see sign in with Google.
I click here.
Takes me to a Google page.
I can select an account.
Let's say I select up here.
IDR@gmail.com.
I see the.
Log in with Google accounts details.
I see name.
I see an ID.
Which is you know.
My Google ID.
I see email.
I see image.
So on and so forth.
So.
Two lines of code.
And I was able to add.
Exactly the same.
If I go back to.
The slides here.
The next slide was.
Log in with GitHub.
If I open this.
Let me actually evoke.
Log in with Google keys.
Now.
And I'll forget.
## [47:30]
So let me go here.
And web line three.
Let me delete it.
Nevermind.
I deleted it.
Before the class.
And GitHub pretty much.
Remains the same.
You can create an app in GitHub.
Call it.
Oh.
Show what you need.
Depending on how much security.
You have.
It will take you a longer time.
Give it a name.
I'm going to call it.
You know.
Blog.
Website.
A homepage URL.
Which in our case is what?
Locals on 3000.
There's a good chance.
It does not support local host here.
It does.
Okay.
That's fine.
Callback URLs.
What was the callback URL.
## [48:00]
In Google.
It was.
It was this thing right here.
So can you guess.
What it might be for GitHub.
It will be this.
Hopefully.
We'll see.
If it doesn't work.
We'll come back to it.
And.
Expire those tokens request users.
No no no no.
Webhook is fine.
Make this inactive.
You don't need a webhook.
Allow this GitHub app.
Only this account should be fine.
Name reserved.
Oh.
Test auth GitHub.
Let's see.
Create a GitHub app.
And here.
It gives you a client ID now.
So go to Visual Studio Code.
GitHub client ID.
And.
A secret.
## [48:30]
Which you can generate over here.
Copy.
GitHub.
Client secret.
And you're good to go.
We're not good to go just yet.
What is the one thing that's missing.
I forgot to add the.
GitHub provider.
Let me copy the import from here.
And you're good to go.
We're not good to go just yet.
What is the one thing that's missing.
I forgot to add the.
GitHub provider.
Let me copy the import from here.
And you're good to go.
Now.
We're not good to go just yet.
What is the one thing that's missing.
I forgot to add the.
GitHub provider.
GitHub provider.
Let me.
Copy the import from here.
Let me.
Add the.
## [49:00]
GitHub provider.
Right after the.
Google provider.
Type errors.
And.
GitHub ID.
I'm going to replace in .env.
GitHub secret.
I'm going to replace in .env.
Whatever you're using here.
Is what you need to use here.
You know.
If you want to stick to.
Whatever I had here.
You can just copy that over here.
It doesn't matter.
Save this.
Go to local school.
3000.
Log out.
Log back in.
And you have a sign in.
Try signing to a different account.
Ha.
Aligned ID is required.
GitHub ID.
GitHub ID.
GitHub secret.
GitHub secret.
Let's try that one more time.
## [49:30]
Refresh.
Sign with GitHub.
There you go.
Test auth GitHub by Kirath.
Who would like permissions to.
Yada yada yada.
Authorize.
And if I go back.
You will see.
User name Kirath.
Email image.
So on and so forth.
So.
That's how you can do auth.
In.
Next auth.
As you can see.
Makes your life easy.
And the best part is.
It's still in house.
Authentication.
This is in house authentication.
Of course.
A lot of this is you know.
Abstracted from you.
Thanks to the library that we're using.
But this is you know.
A great starting point.
To.
Not in some point.
## [50:00]
It's like a good production.
For the.
Authentication library.
And you're still doing.
A lot of this in house.
Mostly all of this in house.
So you know.
It's going to be very cheap.
You're not paying per user.
If you use something like.
If you remember.
From the beginning of the slides.
I shared a few.
You know.
Providers that make.
It very easy to do authentication.
But they get very expensive.
They charge you per user.
Let's say they charge you.
One dollar per user per year.
If you have a hundred thousand users.
You're paying them a hundred thousand dollars.
So.
Yeah.
This is why you want to do it in house.
The last thing that's left.
Is a custom sign.
Not sign up page.
Like sign in page.
Right now you know.
## [50:30]
We have this page.
You might want to change its UI.
Your own sign in page.
That looks slightly prettier.
Than the default one.
If you join the cohort early.
Then you might have remembered.
Originally our page looked something like this.
But now it looks something like this.
The question is.
How can you.
Create a custom page.
Let's understand that next.
Alright.
Next up.
Let's understand.
How can you create.
A custom sign in page.
It's very straightforward.
First thing you have to do.
Is you know.
Design the page.
However you want.
So I can create a.
Sign in slash.
Page dot TSX.
Which export.
Default function.
Return.
Div.
## [51:00]
Sign in page.
Google localhost.
3000 slash sign in.
I see sign in page here.
Great starting point.
I mean.
I can add a bunch of input boxes.
In fact.
I have a very clean page written here already.
So let me just copy and paste that.
My sign in page looks decent.
It has a sign in with Google.
Sign in with GitHub.
Sign in with email.
Which is just you know.
Three buttons.
Question is you know.
What gets called.
When I click on this button.
What gets called.
When I click on the sign in with GitHub button.
And what gets called.
When you do a login with email.
I of course.
Need two input boxes here.
I've written a very straightforward code.
But you ideally want to put.
You know.
Type equal to password.
Placeholder equal to password.
## [51:30]
So on and so forth.
For the third.
Button over here.
And you know.
You probably want to design it a little bit better.
But you get the idea.
You have three buttons.
The first one does.
Await.
Sign in.
Sign in comes from.
Next auth slash react.
So this is what you have to do.
Add 10 different providers.
If you have on your own custom page.
Just call.
Sign in with the provider name.
And that will.
Call the right provider.
And you can design the UI.
However you want.
And if you want to use credentials.
Which means you know.
Username password.
Then just make sure.
You're calling it with credentials.
And passing in whatever credentials.
You want to send to the backend.
Either of these would work.
So if I you know.
## [52:00]
Click on login with Google over here.
Oh.
I just deleted my work.
My bad.
GitHub.
I probably changed the secret here.
I did change the secret here.
But as you saw.
And it did fail.
But it took me back to the original sign in page.
This is bad.
It should take me back to this page only.
Right.
We want to get rid of this page completely.
So you need to tell next auth.
Okay.
This is the new sign in page.
Where you should send all the people.
So along with all the changes that we've made.
And I'll show very soon how these can work.
I mean.
If you have the right Google key.
And GitHub key.
Then it will work.
I just deleted them.
You don't see anything.
The important thing is.
How can you tell next auth.
Okay.
The sign in page now looks something like.
## [52:30]
Slash sign in.
And the answer is.
You can.
Do this.
Okay.
So you can click on that.
Slash sign in.
And now.
If I refresh.
And you click on login with GitHub.
Even if it's.
The user comes back.
To the sign in page.
With maybe some error.
In the URL query pattern.
So you can you know.
Pass this error.
And show the user an error if need be.
But you know.
Now next auth knows.
Now even if I'm on the landing page.
And click on.
The sign in button here.
What was the sign in button doing?
In fact.
Was clicking on the sign in button.
It was calling sign in.
Next auth slash react.
Which means.
Even if I was clicking on this.
## [53:00]
It will now take me to the slash sign in page.
Why?
Because I told.
Next auth.
Okay.
My sign in page is not your custom sign in page anymore.
It's present here.
Whenever you want to take the user to the sign in page.
Whenever you click on sign in button.
You take them.
To the slash sign in end point.
And not to your original.
Custom created.
So original created.
You know.
Auth sign in page.
So.
That's pretty much it.
That's how you can get a custom page.
If you have the same thing.
So if you go to you know.
Code CMS.
You will see.
The code is like very similar.
What we've learned.
You will see it has.
You know.
Pages.
Sign in slash.
Sign in at the very end.
## [53:30]
Look at the session.
We sort of.
Store the role of the user.
Whether this user is an admin or user.
Things like these.
So.
Yeah.
You can go through this now.
It's a little bit bigger.
Because it doesn't do in-house authentication.
It also has a logic to you know.
Hit another place.
Which is you know.
Apics.
Or whatever.
This specific website's backend is.
To check the user's authentication.
Which is why.
The author's function is so long.
But if you look at it.
You know.
It's fairly straightforward.
How to do credentials.
Every code base that you open.
We can call it here.
Thank you guys for tuning in.
I'll see you guys in the next one.
Bye bye.
