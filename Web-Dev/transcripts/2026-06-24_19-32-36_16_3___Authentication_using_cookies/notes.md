# 16.3 | Authentication using cookies

## [00:00]
Hi everyone, this video is around authentication, specifically some foundation for authentication.
How do you use cookies to do authentication? What even are cookies?
We learn about this thing called CSRF attacks, if you have heard of them, CSRF attacks.
We learn about how you can connect a React app and an Express app using cookies and not local storage.
Some more properties of cookies. The reason cookies become very important is because when we reach next yes,
you sort of have to use cookies for authentication. You cannot use local storage.
The thing that we've been using for a while. I'll get to why that is.
## [00:30]
But generally, before we reach next auth, I wanted to do a basic foundation of authentication using cookies.
And that's what this video is going to be. Let's get right into it.
Hopefully, you understand by now what authentication is.
It's basically this page, right, where you can come, sign in with email, sign in with GitHub, Google, so on and so forth.
And you get access to a website. Whenever you log out, you get logged out.
And all your routes are sort of protected. If you're logged in as a user, you only get your own information.
You don't get a different user's information. Very similar to the Paytm project where we let a user sign up,
create a wallet balance and then transfer money to someone else. You could not see other people's balances.
You could see your own balance. Whenever you transferred, money went from your own balance.
That's what authentication is. Very important. Most websites will need authentication. Daily code also has authentication.
## [01:00]
App.net has authentication. Facebook has authentication. Google has authentication.
Very common concept. Question is, how do you do it right?
And this is not the right way. No one uses cookies, especially, you know, fundamentally like we're doing right now.
But they're good to know. That's what this foundation class is going to be about.
Before we get into cookie based authentication, let's rewind the clock and understand a little bit about JWT plus local storage based authentication.
We did this many times. So I'm hoping this is just a very nice revision of how authentication works using JWT plus local storage.
The first thing you do when you reach, let's say, a sign up page like facebook.com is that you fill out a form with a few details.
## [01:30]
And after you do, you click on the sign up button. What happens under the hood when you click on the sign up button?
We have done this already in the Paytm project. But to quickly revise, you send out a request to an endpoint like this.
API slash V1 slash sign up, you send your username and password, maybe 10 different things.
It's your first name, last name, meet up with. It reaches your backend server.
And that entry goes into a database, provided there is no other user with that email already.
The other thing that happens usually is, there will be an email that goes out to your specific email and you need to verify this email.
Only then does this verified entry become true in the database.
## [02:00]
When you go to this UI and sign up, the entry is made in the database.
You have an email and a password. The password is hashed.
We've done a little bit of hashed pasting. I don't know if I've taught hashed pasting, but they're very easy to add.
I recently added it in this PR. So if you want to understand how hashed passwords, how you can hash passwords,
this updated auth PR will show you how you can use the bcrypt library to do it.
Just going to leave it here in case you want to join, in case you want to figure out how to do hashing of passwords yourself.
I will also cover it in a different video.
Verified is set to false initially. Whenever you go to your email, click on a verification link is when this verified becomes true.
## [02:30]
In 1-200, we'll also look at how you can send emails and then we'll figure out how you can make sure no one else can hijack someone else's email.
Why do you need this sending email verification flow?
Because I can just go here and say, my, you know, when I'm signing up, I can say my number is or my email is mark@facebook.com or whatever you are.
Zuck@facebook.com.
To make sure I cannot hijack his email's identity, you need to verify this.
So you send a link to their email that actually verifies that this user is actually the owner of this email and then this entry becomes true.
We'll cover this later, but high level, this is how the sign up request should go.
How did we do? We did not do any verification. Everything else was straightforward.
## [03:00]
You send an entry, there wasn't a verified column, but you would put an entry in the database. Tell the user you're good to go, you've been signed up.
How did we do sign in when we were using JWTs plus local storage?
The user would send a sign in request from probably a page that looks something like this.
An email field and a password field. You click on login. A request goes out. The server checks if the password is right.
Server checks if the user is already verified. It checks both of these things. Is the password right? Is the user verified?
If they're not yet verified, if this is false, you should probably say two here in the diagram.
But if this is false, then you tell the user, please verify your email. You probably give them an option here on the front end to resend email and then you have another endpoint from which they can resend a verification email.
## [03:30]
But assuming there's no verification emails in the process, you send a request. The user sends a request. If everything is right, you return them the JWT token, which they store in the browser's local storage.
Now that they have this token, all they have to do is send this token in every subsequent request, specifically the requests that require authentication.
For example, if they want to check their details, what is my first name in the back end? What is my last name?
For an application like Facebook, if they want to see their feed, whenever they're sending a request, they will send this authorization header along.
Okay, this is the token I have. Please decode it and verify this is Hakirat and give me my details. Give me my user details in this case.
## [04:00]
But you know, in the future, you might require your post, everything. Every request that needs to be authenticated, you explicitly send this header.
This is how we did authentication up until the Paytm project.
Now we're understanding how to do authentication using cookies.
Before that, we need to understand what are cookies and how are they different from local storage? How are they different from JWT?
Let's read through it. Cookies in web development are small pieces of data sent from a website and stored on the user's computer by the user's web browser while the user is browsing.
## [04:30]
Oh, too many things. It's like local storage. If I click on application, you'll see just like I have local storage here, I have cookies.
I'm not going to click on it, else you'll be able to log in as me on this website, which I don't want.
But if you click on it, you'll see all of your cookies very similar to if you click on local storage, you'll see your JWT token for that website.
So it's something that's sent by the server and somehow automatically stored here. You don't have to do a local storage or store.
It automatically gets put in your browser. Browser understands. If the server is sending me a cookie, I will store it.
Why do you use local storage? Why do you use cookies?
A bunch of things. Even local storage can be used for a bunch of things. For example, session management.
Cookies allow websites to identify users and track their individual state across multiple pages or visits.
## [05:00]
So this is sort of related to ads. If you ever go to, you know, I don't know, whatever, buy...
Carpet. There you go. If I ever go to buy carpet and you open this IKEA website,
now after some time, I'll begin to see ads. In fact, you can see here, you are in control of your cookies.
It's over here only telling you, bhai, are you okay with us setting some cookies so we can show you ads eventually?
So one of the reasons, one of the biggest places cookies are used is for cross-site tracking, which is actually the third point,
## [05:30]
but it's very closely related to the first point as well. Here, bhai, if you go to a website, Facebook knows, Google knows,
you will see this website and they'll show you personalized ads.
Personalization. Website cookies are also used to store. Personalization for ads, for instance, cookies might store information about users' preferences,
allowing the site to tailor the content according to these interests. If you ever set a preference of, you know, I don't want to see
shady ads on a specific topic, it'll get stored in your cookies.
The most important one, tracking is again the same, you can track them across websites. If you go to
Ferlenco, Google knows, okay, you went to Ferlenco and it'll show you some ads related to Ferlenco.
Security is another reason you might want to use cookies and this is the one that we are going to use it for.
## [06:00]
Secure cookies can be used to enhance the security of the website by ensuring that
the transmission information is only done at this point isn't written very well. But by security, I mean authentication.
I'll probably change this by the time side.
Authentication means that you get some sort of a token from the backend, you store it in your local storage
and then every subsequent request, you send that cookie so that you're authenticated with the backend.
We'll be focusing on point number four, okay, authentication. Rather than going through the whole, this is the server client, browser and this is the server.
## [06:30]
When the user signs in, we will not send them, send them back a JWT. We will set a cookie on their browser, okay, there you go, this is your token and then the user will send us back the cookie in every subsequent request.
This is how we're changing the flow of authentication when using cookies for authentication. Can you use cookies for other things? Yes, but we are going to use it for authentication.
Why not local storage? This is a solved problem, we have already done this. Why? What is the difference even? You know, it's fine if you store it in local storage, if you get back a token storage in local storage, send it back.
Rather than storing it in a cookie. What is the benefit of storing it in a cookie? The biggest benefit is that you can't even do this in next JS, like do local storage in next JS.
## [07:00]
I'll come to why that is. Let me give you a brief of why you cannot do this in next JS.
If I go to any next JS application, if I go to app.hendex.com, which is a next JS application, the first request that goes out, the first request that goes out to app.hendex.com, can you ever put the authorization header there?
Can you ever get the thing from local storage and put it here? No. This request was sent from the browser. You cannot be like, hey bro, when I'm going to the top level page, please send something from the local storage into the authorization header.
You cannot do this. You cannot do, you're not doing an axios.postcall. The browser is sending the first request. And when this browser sends the first request, it cannot explicitly send a header.
## [07:30]
Especially the header, you know, that's somewhere embedded in local storage. You can send subsequent requests like this and pass in the authorization header from the local storage.
But it won't send it by default, at least in the first request. And what does next JS do? Next JS does something called server-side rendering.
Which basically means, by the very first request that comes from the browser, the very first request that comes from the browser, app.hendex.apps.com, has the user's data.
## [08:00]
In this case, it has my purchases. I have purchased this, this and this. It's already rendered on the server.
Return back. And if this request does not have the authorization header, how will the server know who it is? In React, this is not a problem. In React, what do you do? In React, you're like, bro, this is my browser.
First, I will get the front-end bundle from somewhere, usually from a CDN like Cloudflare. And it doesn't matter if I'm not sending a local storage here. This is app.hendex.devs.com.
## [08:30]
It does not matter if I'm not sending the authorization header here because I'm just getting back a bunch of JavaScript files which are same for everyone.
I'm just getting back a bunch of JS HTML files. And this is the same for everyone. Eventually, I send a request to a back-end server to get back my purchases. This is client-side rendering.
Okay, by first giving me the bundle, the JavaScript HTML bundle, then I will send the request. And when I'm sending the subsequent request, I can always be like, bro, this is how I will send the request.
## [09:00]
I'll do an axios.post with the amount. Hence, in this case, it doesn't matter. In the case of React, local storage works. You can take the cookie from the local, you can take the token from the local storage,
and send it to the back-end server. But can you do the same in React? You can do it for subsequent requests.
But for the first pre-rendered request that's going to app.hendex.com, if you don't send, you cannot send the authorization header,
and hence the server doesn't know who you are, which is why you need to send a cookie because cookies can be sent from the first page as well.
## [09:30]
If I go to app.hendex.com and click on inspect and go to application, sorry, go to network, let me refresh this page.
If I go to app.hendex.com, you will see it has no authorization header. If I look at the request, cookies, it has no authorization header.
I was not able to even, you know, I cannot be like, bro, app.hendex.com, and also do a send a local storage dot get item token, along with this in the authorization header.
I cannot write something like this in the browser, right? The very first request that's going out, that's going out.
I cannot do any programmatic logic on it. I can do it here. I cannot do it there. Which is why, can you guys see me?
The cookie though is sent by default. One big property of cookies is, once the server sets the cookies, that's previous diagram.
## [10:00]
Once the server sets the cookies, let's go to the next slide.
That's with no sign up. When you are signing in, using cookies, you send the request, server does all the checks it needs to.
It returns you a header that says, bro, set cookie, token equal to JWT.
It basically tells the browser, okay, bhai, I'm giving you a cookie, please set it.
And browsers have this property, okay, if a cookie is set on a website, they will send it in every request.
You don't have to do this. You don't have to keep attaching it to the headers.
## [10:30]
It will by default send it, which is why, if you go to app.hendex.com and look at any request that's going out.
Look at this request, there is a cookie that goes out in the, even in the top level request, the front end request also this cookie goes out.
Which is how the server identifies, this is Harkirat, who is trying to, you know, access these courses and it is able to get my courses on the server and return me the pre-rendered page.
You cannot do that in React. In React, you first get back the HTML, CSS, JavaScript, then you programmatically send the authorization header again and again to get user-specific data.
But if you want user-specific data in the very first request, you need to use cookies.
## [11:00]
That's why, one of the biggest use cases of cookies is, compared to local storage, it won't work in a server-side rendered application.
You cannot use local storage plus authorization header in server-side rendered applications.
You have to use cookies because cookies browser sends by default.
You don't have to do any programmatic logic to send it.
You tell it this is a cookie you need to send, it will send, until you log out.
When you log out, you clear the cookie.
So this is how the sign-up request will pretty much look the same.
But the sign-in request, when you log in using cookies, is why the response that you get back will have this set cookie header.
In fact, let me log out from here and try to log back in.
## [11:30]
Using my credentials.
And let me show you the request that goes out.
But more importantly, let me show you the, where is it, the response that comes back.
And does it have a set cookie response header.
Headers you can send from the client to the server.
Server can also respond back with response headers.
So if I go back here and click on login.
You will see the request that went out.
Which had, you know, my credentials.
If I click here, it will show the credentials.
I don't want to.
## [12:00]
But if you look at the response headers, it does not have set cookie.
Let's look at the next one.
Does not have set cookie.
Look at the next one.
There you go.
There you go.
The third request that goes out.
Something happens.
Something happens.
The final request that goes out.
Gets back from the server a set cookie attribute.
A set cookie header.
Okay.
Browser, please set this in your cookies section.
So that.
When that happens.
Browser will send it back in every request.
If I go to ab.hundex.com.
Whatever was in that set cookie header.
Is now going in every subsequent request to the server.
So after sign in is done.
And you get back the set cookie.
## [12:30]
And the browser sets it.
You don't have to do a local storage.set.
Browser automatically knows.
If this header is coming back from the server.
I need to set it in the cookies.
And now every request that's going out.
Is sending my cookie along.
Even the top level requests.
Even the request to ab.hundex.com.
And I don't have to explicitly attach local storage.
But this header is authorized in local storage.
This is the benefit of using cookies.
There are a bunch of other benefits.
Which is.
You can attach an expiry to them.
You can expire after 24 hours.
You can restrict them in certain ways.
Okay bro.
You will only work on HTTPS.
Not work on HTTP.
You will only work on certain domains.
## [13:00]
And you come to this when we reach the CSRF.
Or CSRF attacks section.
There are a bunch of things that cookies let you do.
That you can do in local storage.
Like in local storage tokens as well.
You can attach an expiry somehow.
But cookies sort of give you all of these constructs.
Out of the box.
I'll share what this means.
When we reach the code.
Cool.
This is how authentication with cookies works.
Slightly different from authentication with local storage.
The biggest difference is.
The server just needs to send back a header that says.
Set cookie.
Please set this cookie.
Browser.
And store it on your site.
And then every subsequent request.
The browser will send over the cookie.
With the request.
Even the request that don't need auth.
It will just keep pushing it.
Because you're not explicitly putting it.
Every request that goes out from the browser to the same server.
The cookie will be sent out.
## [13:30]
I'm receiving a call.
So I'll be back in a second.
Alright.
In this slide.
Let's go through some properties of cookies.
And you know.
Various types of cookies.
How they are different from rolling your own authentication.
If you use local storage plus JWT.
And then we'll understand a bit about CSRF attacks.
The things that I shared.
It becomes an attack vector when you're using cookies.
But how can you get rid of them?
There are usually you know.
Two types of cookies I say.
Persistent cookies.
Which even if you close the website.
And then come back to the website.
They stay.
So your authentication cookies should probably be persistent.
You don't want the user to close the website.
Went back.
And then they got logged out.
They have to re-login.
So authentication cookies probably should be persistent.
## [14:00]
And session cookies as the name suggests.
Will only stay for a session.
As soon as you close that browser.
They will go away.
What's a good use case of this?
Whatever preference of a user you want to.
Persist across just one session.
You can use these cookies for.
I can't think of a good example.
Or when you might want to use them.
For authentication.
You will use persistent cookies.
You want by the server sent it to you.
There is a one day expiry.
For the next one day.
Stay persistent.
Even if the user restarts their machine.
The cookie should still be there.
This is not a type.
This is just a property.
This should probably be here.
But secure cookies.
If you set your cookie as secure.
Whenever you're setting it on the server.
It will only be sent over HTTPS.
If you're on an HTTP website.
Cookie won't be sent.
## [14:30]
These are the things that cookies sort of.
Let you do out of the box.
Versus if you're doing this in you know.
Your own authentication.
Using JWT plus local storage.
You'll have to write all of this logic.
Check whether or not the request.
Came from a secure source.
Here cookies.
You just set secure as true.
Or secure as false.
Based on whether or not.
You want this cookie to be.
Sent over an insecure request.
An insecure host.
Properties of cookies.
HTTP only.
This is sort of an important.
Property.
Can only be.
Cannot be accessed by the client side scripts.
Basically what is happening.
When you're sending back a cookie to the client.
It's getting stored over here right.
Application slash cookies.
## [15:00]
A lot of times.
You want them to be HTTP only.
Okay.
I'm sending it on the browser.
But don't let anyone do you know.
Cookies dot.
Get token.
And get that specific token.
Local storage doesn't have this property.
Anyone can do you know.
Client side script can do local storage dot get whatever.
You cannot do the same thing.
With cookies.
If you are using.
HTTP only.
HTTP only means bro.
Use this for transmission.
Do not.
Allow client side scripts.
Which means.
Client side JavaScript.
To access these cookies.
Just a security measure.
By any chance.
If there is some injection over here.
And some external website.
Is able to run some code.
They shouldn't be able to do a cookies dot get.
## [15:30]
In any way possible.
Cookies should not be accessible.
To whoever is writing.
JavaScript code.
Be it the developer of the website.
Or somewhere else.
They will be transmitted.
They cannot be accessed though.
Same site.
We will come to this one.
We will see server text.
And domains.
You can be like.
This cookie.
I am setting it on.
Ab.100xTefs dot com.
If there is a request.
That goes out to.
Slash API slash user.
From another website.
Let's say there is a website called.
Random website dot com.
If from this website.
Someone does an axios dot get.
On.
Ab.100xTefs dot com.
Slash API slash user.
Don't send the cookie.
This cookie is not for.
## [16:00]
Random website dot com.
So anyway.
Any website.
Other than you know.
Some specific website.
For example.
You might have.
We have.
We can whitelist.
Ke bhai.
Only these two domains.
Should send back this.
Cookie.
To let's say you know.
API dot 100xTefs dot com.
So we can whitelist.
Ke bhai.
This is your.
Backend server.
Let's say.
Express.
Server.
And we can say.
Bhai.
You sent me the sign in request.
Thank you.
I am sending you back.
A cookie.
So API dot 100xTefs dot com.
Forget next years for now.
Simple.
## [16:30]
React plus express server.
And I set back.
Send back.
Set cookie header.
With domains set to.
App dot 100x.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
## [17:00]
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
## [17:30]
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
## [18:00]
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
## [18:30]
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
## [19:00]
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
## [19:30]
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
## [20:00]
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
## [20:30]
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
Assume app dot 100xTefs dot com.
you need to be very strict. You need to restrict domains. You need to use the same site attribute.
## [21:00]
If you don't use the same site attribute, what will happen? If you don't use the same site attribute,
we'll get to what same site is when we use them. But yeah, this basically represents how strictly you want to send the cookie.
Do you want to send it on similar websites or not? It has three types, right? We'll get to it over.
But do you understand C-Surf attacks? Okay, my cookie is very problematic.
Any time you send a request to ap.handexes.com, cookie goes along unless you set some very strict permissions
and hence cross-site, a different site can forge the request to the backend server because cookies are getting attached.
## [21:30]
So ap.handexes.com feels this request is coming to update their name to poop, let me update it or to transfer it.
This is what C-Surf attacks are. Let's look at how you can fix them.
Cross-site request project attacks were super common because of cookies and hence this same site attribute was intended.
What is the same site? You don't need it. Just set domains to, you know, app.handex or even star.handex.devs.com and you're good to go.
You don't need same site. What is same site? Sort of.
This might sound like a great idea. It is not. We will reach, when we reach lax, you'll understand why not.
## [22:00]
But if you're thinking, just restrict the domains and you're good to go.
True, but not really true. We'll see why.
Let's see what this same site is. Whenever you are, you get the sign-in request and you're sending back the cookie,
you can say along with the cookie by same site is either none or strict or lax.
It's one of these things. If you don't send anything, lax is chosen by default.
Lax is probably what you want most of the times.
But same site, whenever the sign-in request comes, server can send back, yeah, bhai, same site is none, strict or lax.
Can you guess what these mean? None basically means, bro, allow it from anywhere.
Which means CSERV attacks will persist. Which means you should never use none.
## [22:30]
Unless it's for some random cookie. If it's for authenticated cookies, you shouldn't.
If you send back same site as none, this CSERV attack can happen because cookie will, you did not say same site is strict.
You said same site? No, no, no, no. Any site is a lax is fine.
Which is why learncoding.com is also able to attach the cookie by default.
The browser doesn't restrict the cookie on a different website because same site is set to none.
But if you set it to strict, this is the complete opposite.
If I strictly, the website needs to be 100x steps.com.
App.100x steps.com, apr.100x steps.com, app2.100x steps.com is fine.
Same site, not same domain, same site.
## [23:00]
As long as it's on .100x steps.com, you're good, and you know, the cookie will be sent.
So, the same cookie can now be sent from app.100x steps.com.
And you know, the same cookie can be sent from whatever, projects.100x steps.com.
So, none is great, you know, sorry, strict is great.
If you set the cookie as strict, then all of my websites will be able to, I log in once, and everywhere cookie is being sent.
And it's not being sent from learncoding.com.
So, this seems great.
Strict is probably the way to go.
Or is it?
There is one problem with strict.
None and strict were good enough.
There was no need for this third type called lax.
But there is one problem with strict.
## [23:30]
Let me share what that problem is.
If you understand this, beautiful.
It means you understood something that took me years to understand.
Years to understand.
I tried to understand lax.
And you use same site lax.
I never understood what it was.
Took me a long time to figure out.
This is why you did it.
Let's kick things off with same site none.
If you set same site as none, then the request goes out here to app.100x.com.
You get back the response.
But if a malicious website sends the request, the cookie goes here as well.
So, the cookie goes from both the places.
You should never set same site as none.
You don't set anything.
By default also, lax gets selected.
The third one.
But if you are explicitly setting it, unless it's a cookie that doesn't matter to you.
## [24:00]
It's like the user's theme preferences.
Dark mode, light mode.
Then it's fine.
Even if other websites are able to see that.
But authentication cookies, you probably don't want to send.
Same site none.
C server attacks will happen.
Which is why you should not use them.
Same site straight.
The good thing is, hey, cookie goes from here.
Cookie does not go from here.
C server attacks are prevented.
But there is a downside to this.
Try to understand this correctly.
This is a little hard to understand.
Let's say, I have an affiliate partner.
I have a website called reactgoodcourses.com
that has a button that says, see Harkirat's course.
And when you click on this button, Harkirat's course opens or ab.netxdev.com opens.
## [24:30]
If I set same site to strict, I repeat.
If I set it to strict, which means, bhai, needs to come from .netxdev.com.
Cannot come from some other website.
Cookie will not go.
If I set it to strict.
And if reactgoodcourses is linking to me.
What happens when the user clicks on this button?
The user comes here.
So let me click on this button and see what happens.
The request goes out to, not apr.netxdev.com, but the front-end code, ab.netxdev.com.
And that front-end code is like, bro, request came from reactgoodcourses.com.
And hence the cookie doesn't go.
## [25:00]
Little bad, not the best explanation.
Before we explain this, actually to explain something else.
Cookies are not just used in backend websites.
In next year's websites, they are sent in both front-end requests and backend requests, I repeat.
If this is a next year's website, and this is your browser.
If you're sending a request to the front-end, which means ab.netxdev.com, not apr.netxdev.com, ab.netxdev.com.
You want the cookie to go along, right?
Because this is a next year's server.
It will find who the user is, get their purchases, and return them the pre-rendered page with their purchases.
## [25:30]
Pre-rendered page with purchases.
Basically means, if I open ab.netxdev.com, the first request that's going out, the front-end request that's going out, is going out.
There we go, is going out with the cookie.
If you look at the request headers, the cookie is going along.
This is my next auth session token, as you can see.
Even in the first request.
Why?
Because the server needs to know what the purchases of Akirat are.
So the server gets my identification from the cookies, hits the database, gets back as Akirat has purchased these 3-4k courses.
## [26:00]
Response gets pre-rendered here and returned to the user.
So whenever I'm visiting ab.netxdev.com, I want to buy the cookies attached.
But if when I had logged in, when I had sign in, and I had set same site to strict.
If same site was set as strict when the cookie was returned, then if I'm on a random website, let's say you're on learncodingfree.com.
This page, let's say, yahan pe wrote, check out Akirat's course.
As you said, check out Akirat's course at yahan pe, it said harkirat.classics.co.in or it said app.netxdev.com.
## [26:30]
When people come to this website and look at, oh, okay, these are free courses.
And then they click here on, app.netxdev.com.
Let me check that out.
They click here.
Where does this request to app.netxdev.com go out to?
This first request that went out from this page.
Click on it again.
The first request that went out.
What was the referrer of that request?
Look at it.
Request headers, nginx.com.
I can't see the referrer very well, but you get the idea, right?
## [27:00]
This request went out from learncoding.com.
This learncodingfree.com, when I click here, I did not go to nginx.com in my browser.
I did not do this.
I clicked on it on a different website.
And if same site is set to none, set to strict, then this request that went out to nginx.com will feel like, oh, bro, bro, this request is coming from learncodingfree.com.
And hence, it will not send the cookie.
The cookie to nginx.com will not go because it will feel like this request is coming from learncodingfree.com.
So I will not send the cookie.
If I go to ab.netx.com from here, the cookie will not be sent.
## [27:30]
And hence, the server will show me the login page.
I am already logged in on ab.netx.com.
I should see my courses.
But if I get navigated from a third-party website, if I get navigated from this third-party website, learncodingfree.com, the first request won't send my cookie.
And because same site was strict, and I'll see the landing page.
This is what's called top-level navigation.
If you look at it, I said lacks only get requests and on top-level navigation.
Top-level navigation means a different website pointed to you, add a button to reach your website, and you should allow cookies to be sent on those requests.
If there is a get request that is coming from top-level navigation from a different page, allow the cookie to go through.
## [28:00]
That is what lacks means.
It's between strict and none.
None means allow it from everywhere.
Doesn't matter.
C-serve attacks will happen.
Strict means only allow it from ab.netx.com or, you know, ab2.netx.com.
Lacks means don't allow it from everywhere.
But if a different website is doing top-level navigation, send the cookies.
It's fine.
It means they're sending traffic our way.
Though the first request that's going out, even if it's from a different website, it's fine.
Send the cookies so that the user reaches this page and sees their courses and doesn't reach this page and, you know, sees the landing page.
This is what same site lacks means.
## [28:30]
Again, I didn't know this for the longest time.
I just used to use same site as lacks or, you know, did not send same site and by default browsers select lacks.
But that's what lacks means.
It means it is strict.
But if a get request is coming from a different page, learncodingfree.com or even from, you know, maliciouswebsite.com.
As long as it's a top-level navigation to our page, it's fine.
We will allow the cookie.
Even if it's from a malicious website, as long as they're not sending a post request to change the data from their website, it's fine.
If they're sending people our way, we'll send the cookie even if it's from a malicious website.
So, the problem is this.
You react with courses.
If someone comes and clicks on my website, the cookie doesn't go and I reach the landing page, as well, the sign-up page, even though I'm logged in.
## [29:00]
And if you set same site as lacks, if it's a top-level navigation and a get request to whatever.
In this case, ab2.netx.com, cookies will go through, which is why same site lacks is the most important, most relevant attribute.
Or you want to set same site as lacks.
If you don't set same site, browsers assume it will be lacks.
In some cases, you might need strict.
In some cases, you might need none as well.
Cool?
Hopefully, that's weird.
It took me a long time to understand.
Alright, let's get into the codebase.
It's fairly straightforward.
Rather than sending back a token and explicitly setting it in local storage, you send back a set cookie header and the browser takes care of sending it back.
## [29:30]
That's pretty much it.
So, if you look at the code, it will be fairly straightforward.
You still need JWTs, I repeat.
We still need some sort of a verifiable token that's on the browser that's being sent back to the server.
Only how it's being sent is a little different.
Earlier, it was being sent in an authorization header and it was being set explicitly in requests.
Now, it will be coming inside a cookie.
But in the end, you'll get a token that you need to verify and based on that, you'll be able to get the identity of the user.
So, don't feel like if you're using cookies, you don't need JWTs.
You still need some way to encrypt tokens and decode them.
## [30:00]
JWTs are one way.
And you can use a different way to encode tokens and verify them later on as well.
Alright.
With that context, let's quickly initialize a basic React application.
There are a few steps here.
A few libraries that you need.
The final code is already here.
So, we can actually go through the final code.
We can write it from scratch.
It's less than 100 likes of code.
So, you can actually go through it as well.
If you want to write it yourself, you can.
First, go through this video.
See the changes.
How it's different from local storage.
And then maybe try to code all the steps are here.
Let me clone this repository, which has all the code for slide 6, 7, and 8.
## [30:30]
The first slide is the back-end code.
The second slide is the front-end code.
And the third slide is, what if you don't have React?
And you have to serve the front-end from Express as well.
But we'll get there when we get there.
Let's kick things off by cloning the repository.
Let me take you guys through the code.
Git clone v16 auth 1.
And let me open it in Visual Studio code as well.
v16 auth 1.
There you go.
That's Visual Studio code.
There is some back-end code.
## [31:00]
There is some front-end code.
Let's go over both of them one by one.
Simple, single index.html file.
Ignore index.html for now.
Sorry.
Single index.ts file.
Ignore this one for a while.
See a bunch of red squiggies.
That's because I haven't run npm install in the back-end folder.
Let me do that.
But it's a single index.ts file, less than 50 lines of code.
Should be fairly straightforward to understand.
I import express as a HTTP server.
I import one new library called cookie parser.
This is a new one.
Yes.
What does it do?
What does the name suggest?
It says cookie parser.
It is a middleware that lets you parse cookies given the request.
## [31:30]
Akhirath, can I not do rec.headers.cookie and you know, rec.headers of cookie and get the cookies?
You can, but you get a very long string.
Then you have to parse that string and you know, get an object.
Cookie parser, as the name suggests, parses that very long cookie string and gets you an object.
Akhirath, very long cookie string?
Yes.
There is not a single thing you can set on a cookie.
If I go to ab.headxtebs.com, you will notice the cookie that goes out in the first request.
It doesn't have just the token.
If you look at request headers, look at the cookie.
## [32:00]
It says, bro, Google Analytics.
This is your cookie.
Semicolon.
Next.js auth session.
This is the token.
Then a bunch of other cookies.
It's a very long string separated by semicolons.
So, if you don't use cookie parser, you will have to, you know, get this very long string
and then parse the string to get back your specific token that you're looking for.
So, you don't need cookie parser, but it will make your life easier if you use it over here
as a middleware.
It will give you an easier way to access and set cookies, which is why cookie parser is
a library we're using.
Course, done it many times.
It's been used a different way, but we'll see why that is and why we have to add these
extra arguments here.
## [32:30]
Until now, we've used course like this.
But now, today I'm saying, bro, course needs to have these two arguments.
We'll see why that is.
JWT and a type called JWT payload.
You don't need it if you feel that it is too difficult.
Just remove it.
And wherever we were using JWT payload, just type any and that's fine.
But you know, slowly start to get a little more comfortable with the types.
And lastly, path, a library that lets you can catenate paths.
We'll see later on what that is.
A secret when you're signing a JWT and verifying it.
Initialize Express.
Add the cookie parser middleware.
Add the express.json middleware.
And add course.
Put something new with it.
Credentials to origin localhost bullet 5173.
## [33:00]
In Express, if you are using course, if you are allowing cross origin requests,
you need to pass origin requests.
You need to, and if you want cookies to, you know, be set.
You need to pass credentials as to, and you need to give an origin.
I don't even know if there is a way to, you know, have multiple origins here.
I think, and I could be wrong.
It is wrong in the comments.
Let me know.
You cannot have multiple front ends from which this cookie can be set.
If you're using course in Express.
Would I be wrong?
Yes.
But I think this cannot be an I.
This can only be a string, which means there is a single front end that is allowed to set
in the cookie on this specific backend server, which is why you will a lot of times see,
## [33:30]
you know, auth.facebook.com.
If you go to facebook.com and click on login, it takes you here.
And then you log in.
You might go to, you know, topcoder.com, which has let's say 10 different websites.
If you log into any one of them, it will take you to auth.topcoder.com.
If you go to, I definitely know we did this in SDS Labs.
Let's go to sdslabs.co.
And this is a website back in, oh, it's down.
ID.key.
If I open one of these applications and click on the sign up button, let's see where that
is.
Probably a sign up.
No.
Back to probably a sign up.
## [34:00]
Only accessible inside.
Campus study portal.
Campus only.
If I go to the website and click on sign up, login.
It takes me to sdslabs.us.auth.co.com.
Take me to a different website that has authentication.
So usually, you will have, you know, your auth.xyz.com, auth.xs.com, where the user will
do authentication and the cookie will be set.
In my case, my front end will be running on a React application, which is why I save
row, course, and specifically allow this origin with the credentials, allow the server
to be able to set cookies on this specific origin.
## [34:30]
That's how this thing changes.
Here's what happens if I do this.
The cookie won't be set.
You won't be able to do authentication.
We'll see later on how we can fix this when we reach the third slide over here.
The last slide over here called front end from express.
But we'll reach there when we reach there.
Cookies become very difficult cross origin.
If your backend is on a different place, frontend is on a different place, you have
to do things like this.
A post request on sign in.
Sign up.
I haven't put it because, you know, it's a dumb request right now.
Whenever a user comes to sign in, you get their email and password.
You generate a token.
Of course, you'll hit the database here.
Check if the user credentials are right.
Get back an ID.
And then set the ID over here or user ID over here.
## [35:00]
Sign a token.
And then return that token to the user.
In the previous approach, in the local storage approach.
In this approach, you simply call res.cookie the name of your token or whatever you want
to name it.
And the actual token.
And then you can send back the user whatever you want.
This function, what do you think this will do?
We'll put the cookie in the set cookie header.
Calling this function, thanks to us having, you know, the cookie parser middleware.
Just calling this will return the user header.
This set cookie header.
## [35:30]
What happened when I went to ab100xs.com and clicked on login if you remember.
When I was doing login over here, I was getting back a set cookie header over here, right?
You look at the response headers.
It says set cookie secure next dash auth callback to this.
And set cookie auth session token equal to this.
So, in their case, they have named it this.
In my case, I have named the cookie just T-O-K-E-N.
## [36:00]
Can I write secure next yeah you can.
But I just named it simply token.
So, when the user signs in on my website, they will receive a similar set cookie header back.
Which will have, you know, the JWT I created for them.
That will automatically reach this cookie section.
They don't have to do a local storage dot set.
That's the benefit of doing this, right?
That's the whole benefit of using cookies over local storage.
This becomes problematic when you reach mobile apps.
Mobile apps don't do this by default.
You get the cookie, you put it somewhere.
This is only for browsers basically.
Cookies are, you know, a use case for browsers, not for other ways like mobile apps.
Cool.
That's how you set a cookie.
Question is how do you get a cookie?
If it's coming in every subsequent request, let's say this is a slash user endpoint,
## [36:30]
which the request came.
As I said, the user doesn't need to explicitly set it.
The user doesn't need to do this.
It will come by default.
When it's coming by default, how do you fetch it?
How did we fetch the authorization header?
We did a rec dot headers of authorization, right?
We usually do this in the middleware.
I'm just doing it here, but eventually this should be done in the middleware.
Similarly, this is how you get a token.
Sorry, a cookie.
If you want to access the token cookie, you can do a rec dot cookies of token.
How does this happen?
Again, the cookie parser middleware that we're using gives you a simple rec dot cookies object
## [37:00]
that you can use.
If you were not using cookie parsers, you would have had to do this.
Rec dot headers of cookie and then, you know, parse this cookie string and then parse the
cookie string and then eventually extract the token.
Since we're using the middleware, we can simply do const token equal to rec dot cookies dot token.
And then the similar, jwt verification.
And if everything is right, then return the user tcode dot id.
Maybe hit the database, get the user's email, their first name and return it to them.
That's what this endpoint is supposed to do, right?
This is the endpoint that the user will hit when they're on their profile page.
When they're trying to get their email password, not password, email first name, last name, profile picture.
## [37:30]
And this is how we've done authentication.
We have gotten the token from the cookies now and we called it versus getting it from the authorization header.
And lastly, what does log out to?
It sets the, well, this is not great.
It can set the cookie to slash or, you know, nothing.
Or you can call rest dot clear cookie, which will clear the token cookie, which is the same as doing, you know, rest dot set the cookie token to an empty string.
Both of them work.
These will remove the cookie, basically send back a set cookie header with an empty string, right?
Please set the token to this.
And then return the user to the user if you are logged out.
That's all for the backend.
## [38:00]
These are all the endpoints that you need.
A sign-in endpoint.
If you're not doing any validations, we're not hitting the database.
Eventually we will, in the lab.
Then sign the token and then set it in the cookie.
Here, why separately?
Why not rest dot send the cookie?
Token comma token.
Why did you do this above in one line?
And then separately here.
The answer is, you're just putting it in the response header, right?
This will pretty much do something like this.
Rest dot headers dot set.
Set dash cookie.
And, you know, append something to it so on and so forth.
So, you need to do this multiple times.
## [38:30]
You might have to add 10 different cookies, right?
Which is why you don't have to necessarily, you know, do it at the very end or call a send cookie.
You can add multiple cookies.
You do whatever you want to add.
Eventually you send similar.
Either a text or a JSON depending on your application.
That's the backend.
Actually, there's another endpoint.
Slash.
Ignore for now.
This is for when we reach frontend getting served from the express server.
We haven't reached there yet.
This is for when we have to get rid of these.
The only new slash interesting things to learn are, number one.
If your frontend and backend are different, you need to set credentials to true.
Please allow credentials to be set from this website or cookies to be set from this website.
And the second thing to learn is how to set a cookie for a user.
## [39:00]
Third thing to learn is how to get a cookie from the user.
This is the backend one.
Let's look at the frontend one.
Let's try running actually first.
NPM and start.
Let me also charge my laptop here.
It does not work because I haven't built it.
So, npm unbuild followed by npm unstart.
And now if I go to postman and send the request to, you know, slash user with somebody.
This looks wrong.
## [39:30]
This will be JSON raw, JSON body, username.
It doesn't matter if you're not using this, but here let me put something random.
Password.
Random.
So, I have a post request that I'm sending to slash sign up.
I'm going to close this.
Post.
Sorry.
Post request that I'm sending to slash user.
Don't need slash sign up.
Which will.
Sorry.
Sign in.
Which will hit this specific endpoint.
This slash sign in endpoint.
We're going to ignore email and password which is why it doesn't matter if I send it or
not.
But here let me send it.
Token will get generated.
But token is not what's being sent back.
## [40:00]
Earlier we used to do this.
Rest.json.
Token and then JWT would be here.
Right?
Now we're doing.
Can I set it on the cookie?
Return it to the.
Return whatever text to the user.
If I send this request.
Let's inspect the response.
It says logged in.
And if I go to.
Take this figure.
If I go to headers over here.
You will see.
A set cookie header came back.
It says bro.
Token equal to this needs to be set on.
And.
If I.
Look at the cookies thing over here.
This button over here called cookies.
If I click on it.
It says bro.
Token as a cookie has been set.
Postman tries to behave like a browser.
Okay.
## [40:30]
Set cookie thing came back from the headers.
If I send this request again.
It says bro.
Set cookie came back with token equal to something.
I am putting it here in my cookies.
Just like a browser would.
If it would receive the request.
Does react native do the same thing.
No.
Over there if a set cookie comes back.
It ignores.
Cookies are a browser concept.
Postman is thankfully mimicking a browser.
Okay.
If you know cookies came back.
A set cookie header came back.
I am going to put it here explicitly.
You can remove it if you want.
For example.
Token to is present here.
Let me remove it.
But whatever set cookie header comes back.
It gets set here.
So if I send this request.
What do you think will happen.
The response that I get back is.
User ID 1.
Basically means.
Control reached here.
## [41:00]
And if I log the token.
You will see the token is present over here.
And I decoded the thing.
And send back the user.
Okay.
This is your ID.
Let's try one thing.
Let's make this token 5.
And then restart the server.
Want to rebuild it.
And send this request one more time.
Not this one.
The post request.
The sign in request.
I send the sign in request.
Says logged in.
What do I get back in the headers now?
I get back.
Two set cookies.
One for token.
One for token 5.
If I look at the cookies over here.
It has token.
It has token 5.
So post 1 is catching your cookies.
Just like a browser would.
## [41:30]
And if I send back a request to slash sign in.
It is.
Sorry.
Slash user.
It's sending back those cookies.
It's also sending back token 5.
What happens when I send.
A request back to slash logout.
What did logout do?
It cleared the token cookie.
Set it as one of these work.
You don't need both lines.
By saying this.
What do the headers have?
Set cookie.
Token equal to empty.
Set token empty.
You know.
To clear the cookie for the user.
Clear the token for the user.
Cookies now.
Token 5 is empty.
Which is why.
Similar to the user being logged out.
Similar to you deleting from the local stories.
Only in this case.
It needs to happen.
From the server.
The server needs to respond back with.
## [42:00]
Set cookie equal to empty string.
And that's how you would do.
The back end of this.
Now comes the front end part.
How can I.
Write the front end for this application.
Can you think of.
You know.
What that might be.
Nothing changes.
Only thing is.
Local stories.
Cookies are taking care of.
Sending tokens and receiving tokens.
You don't have to worry about them.
If I go to.
Front end.
Slash.
Source.
Slash.
App.
PSX.
Let me also.
Let me keep the back end on.
Let me open another tab.
Let me go to front end.
And run npm install.
Let's look at the front end code.
Slash sign up should go to this page.
We don't have a sign up route.
## [42:30]
So feel free to ignore this.
We only have sign in page.
And the.
Users page.
What does the sign in page do?
It has an input box.
That checks the username.
An input box.
That checks the password.
And a button.
That sends a request to.
Slash sign in.
With these username and passwords.
And.
With the credentials true.
You said.
You don't have to explicitly send.
Any headers.
Like this.
You know.
Authorization.
Bearer space.
Local storage dot get item.
You said this.
This will make our life very easy.
Yet.
You are adding something here.
With credentials true.
Why?
Because this is cross site.
## [43:00]
There is front end and back end.
That are on different domains.
You need to explicitly have.
With the credentials true here.
Else it will not send the cookie.
You need to have.
Credentials true and origin.
This thing over here.
Else it will not send the.
Said cookie header.
Can you get rid of this?
Yes.
If the front end and back end.
Are hosted on the same website.
Then you don't need any of this.
But right now that's not the case.
Which is why.
The only difference.
That you see here is.
Whenever you are sending a request.
It goes with.
With the credentials true.
And that's it.
That's the sign in page.
User pages.
When the.
Component mounts for the first time.
Send a request to slash user.
A get request.
## [43:30]
With credentials true.
Whatever data you get back.
Set in the state variable.
And then.
Render it over here.
That's how.
Some type error you can fix very easily.
Like add a type over here.
User type.
User data type.
Get the idea.
And then you.
Render the user's ID over here.
When the user clicks on the logout button.
You send a post request to slash logout.
Again with credentials true.
Let's try to.
Run this application.
So if I go to the front end.
I say username password.
I'm sorry for light mode.
It's burning my eyes as well.
If I click on.
Submit.
It says you are logged in.
It sends a request.
Which gets back.
## [44:00]
A header.
That says.
Set cookie.
Token equal to something.
If I go to.
Application slash cookies.
Localhost colon 3000.
It says token equal to this.
This will probably be.
Here on localhost colon.
Oh I went to localhost colon.
My bad.
My bad.
My bad.
Stop.
Front end is hosted.
How is the back end returning front end.
We will get to that later on.
For now.
Go to the.
Front end code.
Which is localhost colon 5173.
Don't go to the back end end point.
Which is localhost colon 3000.
Make sure you are running both front end and back end locally.
Slash sign in.
And you will see.
A sign in form.
In the reactor website.
Again that was.
## [44:30]
Ignore what I did before.
Click on submit.
You get back.
Sign in.
If you look at the headers over here.
The response header specifically.
It says.
Set cookie.
Slash sign in.
Now it's a back end down.
Locals country.
Slash sign in.
You are logged in.
If I look at the request one more time.
Where is the set header.
Response headers.
Credential.
5173 is here.
If I go back to index.ts localhost colon 5173 is here.
Let me restart the back end.
I feel like I removed this in the middle.
And when I did I had.
I have restart the back end.
I have restart the back end.
I have restarted the application since then.
So let's see.
I saved it.
Npm run build.
## [45:00]
Npm run.
Start.
Send it one more time.
It says you are logged in.
Right.
So you are logged in.
If I look at the request one more time.
Where is the set header.
Where is the set header.
Response headers.
Credential.
5173 is here.
If I go back to index.ts localhost colon 5173 is here.
Let me restart the back end.
I feel like I removed this in the middle.
And when I did I had.
I have restarted the application since then.
I have saved it.
Npm run build.
Npm run.
Start.
Send it one more time.
It says you are logged in.
If I go here.
Look at the response headers.
Does not have set cookie.
Now I will debug.
Unless I am missing something very obvious here.
Let's go to.
Sign in.tsx.
## [45:30]
Slash sign in username password.
With credentials true.
This doesn't work right.
If I go to slash user.
I will clear the cookie.
You are logged in.
There you go.
Okay.
Makes sense.
I have already set that specific cookie.
For that specific user.
And the front end.
That's why it happened.
How can you fix it.
If you are seeing the same thing.
You can clear the cookie.
But you should remember.
## [46:00]
The cookie is set on the back end code.
So go to any back end end point.
Doesn't matter if it's one.
Click on inspect.
Go to.
Application.
And you can clear the cookie from here.
For example.
You know.
Just remove this cookie.
And you can clear the cookie from here.
You know.
Just remove this cookie.
You can remove this cookie.
Or you can.
Click the logout button here as well.
Pretty much does the same thing.
On the back end.
Slash route.
But we will get there.
What have I done now.
I have removed the cookie again.
So if I.
Go here.
And press submit.
You will see it says.
Bro.
Set cookie to this specific token.
## [46:30]
And the browser will store that cookie.
If I go to local.
3000.
Slash.
Any random back end point.
If I look at the cookies on this specific website.
Application.
You will see.
Token came back here.
Token 5 is also coming back.
Which is why.
You see token 5 here as well.
But you see token over here.
Decode.
If I go to index.ts.
I added token 5 here as well.
Which is why it is being sent as well.
But token is being sent.
If I go to slash user now.
It says.
Your id is 1.
Why?
Because the request that is going out.
To slash user.
Has.
If you look at the request headers.
Has the cookie.
Which sends the.
Token along.
It sends token 5 also.
## [47:00]
Because I said that.
But it sends the.
Token also.
Which is why the back end is able to.
Decode.
This token.
As you can see.
I am logging it as well.
And then you return the user.
The specific credentials.
If I click on log out.
What happens?
If I click on log out.
And I get back from the server.
Let me try that one more time.
So as you saw.
If I log out.
The id goes away.
But let me go back to slash.
Sign in.
And then we.
Log in.
## [47:30]
The login sign in.
Request.
Gets back a set cookie.
I go to headers.
Response.
Headers.
Oh.
I was looking at the options request.
Makes sense.
It says.
Set cookie equal to this.
That might be what I was doing earlier as well.
I was looking.
There are two sign in requests that go out.
Well.
Probably what I was looking at before as well.
Set cookie.
Token and token5.
If I go to slash user.
And click on log out.
Again.
The main request that goes out.
Will have a.
Set cookie.
Empty.
Empty.
I did it twice.
Which is why you know.
You see twice.
But I just picked both of these things.
## [48:00]
You can do just one entry work.
And now the user is logged off.
Refresh.
You will see the id is nothing.
Why?
Because.
The request is no longer sending out.
The cookie.
I cleared the cookie when.
I didn't log out.
What does clearing the cookie mean?
I sent back a set.
Cookie equal to null.
Token equal to null.
Express application.
The only weird thing is.
Here.
Why did I have to do.
This.
And why did I have to do.
This is not weird.
It's something you have to do.
If you have cross origin.
Frontend and backends.
But what if frontend and backends.
Were in the same place.
Similar to next chess.
Do I still have to do this?
Let's see.
What I have done in the backend code is.
So you know the frontend code for why.
## [48:30]
In the backend code I have added.
Index.html file.
Which if you look at it.
It's a very similar file.
It has.
A few input boxes.
One for username.
One for password.
It has a button that lets you.
Submit the username and password.
You log out.
Some meta tags.
Ignore.
A script.
That gets axios.
You can also use axios.
In simple HTML CSS.
JavaScript.
This is the place.
Where that library is hosted.
To be used directly.
In the HTML CSS.
JavaScript project.
This is what the.
Axios library.
Minified looks like.
It says if the user clicks on the login button.
Get the username and password.
And then.
Send the request to slash sign in.
## [49:00]
And alert the user.
With your login.
Notice.
I am not.
Sending with credentials anymore.
Because.
This frontend and backend.
Will be on the.
Same domain name.
Similarly.
Logout button.
Sends the request to slash logout.
Again.
Don't need.
To clear the local storage.
Don't need to.
Send.
With credentials equal to prove.
And lastly.
When the user visits the website.
I call the fetch user data.
End point.
Which.
Sends the get request to slash user.
And if there is some data.
Displays it.
In the HTML DOM.
If there is no data.
Just logs something on the screen.
Localhost:3000.
## [49:30]
Add some username and password over here.
Click on inspect.
Now localhost:3000 is.
The backend code.
How is this index.html file.
Being served from the backend code.
If you look at index.ts.
And scroll to the very bottom.
I say.
App.get.
Slash.
Anytime a user comes to localhost:3000.
Send them the index.html file.
Send them.
Path.join.
underscore.
Dillname.
Dot dot slash source slash index.html.
This path looks weird.
Yes.
Because the index.js file is here.
So you have to do dot dot.
Slash source slash index.html.
Can I put this here?
Yeah.
You can.
In your.
Any time it is built.
You can.
## [50:00]
You know.
Copy over.
Index.html.
Over to dot dot slash list.
You can do this.
You can copy it.
In the dist folder.
And then simply do this.
Or you can just fetch it from.
You know.
The source folder.
Doesn't matter.
This is how.
The frontend is being returned.
From our backend application.
In fact.
If you might have heard of EJS.
Templating system.
Pre-react days.
That will let you know.
Some things from the backend.
But yeah.
Not used anymore.
No you can understand it.
Figure out.
When you click on submit.
The request goes out.
Where does this request go out from Akira?
It goes out from this.
Index.html file.
## [50:30]
If I go here.
What happens when the user clicks on the submit button?
Control reaches here.
It does a.
Axios.post slash sign in.
With the username and password.
And alerts you when you are logged in.
If I refresh now.
The request is 1.
Which means.
The first request that is going out.
Fetch user data request.
This request.
Has the.
Cookie.
Look at the.
Headers over here.
Request headers.
There you go.
Has a bunch of cookies.
But it has my token as well.
Which is why you see.
Id equal to 1 here.
If I log out.
The server responds back.
With cookie equal to empty.
Which is if I refresh.
The user authentication goes away.
The thing to learn is.
I did not have to send.
## [51:00]
With credentials true.
Over.
In all these.
Axios requests.
In fact.
I also can remove this now.
It can be a simple.
That's happening.
I can give some completely.
Removed course.
Because all the requests.
Are happening.
From the same.
Origin.
On which the backend is.
Backend and frontend are.
Hosted on the same endpoint.
Similar to nextjs.
Now someone will ask.
Akirat.
If in express.
You can do frontend and backend.
On the same endpoint.
Why do you need a nextjs?
Good question.
Because you know.
Nextjs is react plus backend.
This is you know.
Non react plus backend.
Which is I need nextjs.
## [51:30]
In case you have a question.
Now let me just show you.
That this does work.
Let me start.
Build the backend again.
And that's it.
I don't need to build the backend.
It says you are logged in.
If I refresh.
It shows you my ID.
If I log out and refresh.
The ID goes away.
That's how you do authentication.
Using cookies.
If this was interesting.
Then the next one will be boring.
Because you know.
This will abstract away all of this.
And you will just do a bunch of function calls.
And have sign in with Google.
Sign in with GitHub.
Sign in with email.
Sign in with Facebook.
Whatever.
And you know.
A bunch of.
Very abstracted APIs.
But under the hood.
Are cookies being used?
Yes.
## [52:00]
Why not local storage?
As I mentioned before.
If you are using nextjs.
And you can write all this logic yourself.
In nextjs as well.
Like we did over here.
You can set the cookies on the server.
Or you can use this library called nextAuth.
Which even abstracts a bunch of these things.
And abstracts the login with Google stuff.
We will get to that in the next video.
I will see you guys in the next one.
Bye bye.
