# Next.JS

## [00:00]
All right, cool, leaving the questions to the end.
I'm hoping today's class will be around one and a half hours and then 30 minutes for questions
because today's concept is might be a little hard for people to grasp.
So today's class is, I wouldn't say shorter, I don't know, actually, we'll see.
But you might have a lot of questions, as you should.
I wouldn't call this a very big plateau.
If you know React, NextJS isn't too difficult to learn, but I'm going a little deep into
why NextJS was introduced, what are the things it solves for people, why it's become so popular.
So at some point, you might feel a little overwhelmed in case you do.
## [00:30]
At the very end, 30 minutes, I think today, we will do Q&A.
I'm hoping it's simple enough, all right, let's get right into it.
Why NextJS?
So server-side rendering, NextJS might sound like buzzwords to a few of you.
Oh, seriously, sorry, can you guys hear me?
My mic levels aren't changing.
Hello, hello, can you guys hear me?
All right, so you might have heard of server-side rendering, maybe, or NextJS as a popular library.
Why was NextJS and server-side rendering introduced is the first very big question.
Why is NextJS taking over the world?
Why is every open source project, beatcal.com, or any website, usually, even my website, where
## [01:00]
you look at the recordings, is written in NextJS.
What's the shortcoming of React that NextJS fixes?
Let's discuss that.
There are three broad things I've written here.
There are more problems with React, I wouldn't call them problems, but like real-world shortcomings
of React that NextJS came to solve.
Next is owned by a bigger company called Vercel.
Vercel, I think, a few years ago this was true, this keeps changing.
Vercel owns NextJS, they maintain NextJS, and I feel they have very high incentive to
make NextJS better, which is why NextJS moves very fast when it comes to adding new features,
## [01:30]
compared to React.
Because React may, for Facebook, React is not a money-churning thing, it's an open-source
project.
For Vercel, NextJS is a very big thing, which is why you see, they make a lot of innovations
very quickly, and that is why I feel that Next will start to replace React in most websites,
and most websites will move to NextJS.
So what are these things that NextJS solves?
First one, water falling, this buzzword, and also interview question, what exactly is
water falling in a React project, and how do you fix it, and how does NextJS more specifically
fix it?
Let me move to my iPad here.
So until now, we've written React projects, and in React what happens, when you go to a
## [02:00]
website, let's say 100xdebs.com, you hit the server, usually a CDN, what we discussed
yesterday, you get back in index.html file, and this index.html file has a script tied
to a JavaScript file, which is a very big JavaScript file, which has a bunch of React
code, bunch of your component code, all that jazz.
The problem is, in a real-world full-stack application, for example, our Tudo application,
our core-selling application, first request goes out, what comes back is an index.html
file.
Then you hit the back-end server to get the user details.
When you get the user details, you render them on the screen, until then there is a flash
## [02:30]
for just a second.
If I show this in a slide, on most full-stack websites that have a back-end and are written
in React, these are the lifecycle of events that happen.
First you get an empty index.html.
It has a JavaScript file, but HTML is completely empty, which means you will see white flash
for very minute times, which is why you don't notice it, but this is the first thing that
comes.
Then comes the first render, which means rendering all the screens, all the things that don't
require the back-end.
And finally, our app bar, and these buttons, like the sign-in button, both depend on whether
or not the user is logged in.
If the user is logged in, you see logout here, if the user is logged in, you don't see these
## [03:00]
buttons.
You see another round trip from the server, and only then should you render this.
So there is, as you can see, a few flashes.
It might happen, you are on the courses phase.
Over there, you first get the user details.
Once you see like, ah, the user is authenticated, then you send another request to get all the
courses and render them.
So this process is highly, this is what's called waterfalling.
First, one back-end request goes out, oh, you get back the thing, you render something.
Then another back-end request goes out, you get back the thing, you render something.
This is unoptimal.
Again, it doesn't seem like that because it happens so quickly.
If you go to the website from yesterday, you will see a small flash.
It doesn't happen for too often.
The white flash you don't see at all.
The white flash you sort of see sometimes, sort of don't.
But it's not noticeable.
## [03:30]
But as your project grows big, this is one problem that you need to solve.
People thought that this is one big problem.
Then Next.js and server side rendering came to solve.
Second big problem.
It is not SEO optimized.
What is SEO?
SEO stands for Search Engine Optimization.
When Google came into the picture, when Bing came, only HTML, CSS, JavaScript files existed.
They did not even have a back-end, like concept of a back-end.
There was static websites everywhere.
So the way they scrape websites all over the internet is they hit the server, get back the
HTML and try to read through it.
And based on that, they understand this YouTube shows a bunch of videos.
Some other websites shows something else.
But what do we get back from a server if it is running a React code?
This is the HTML that you get back.
## [04:00]
Granted, there is JavaScript here.
Eventually, if re-rendering happens on a browser, you get back all the content that you see here.
But search engines don't run JS.
Search engines are simply like, what is the index.html file?
What does it contain?
Does it contain any information for this specific website?
In the initial render, it doesn't.
So the search engine is not able to understand what is this website doing?
It is working for an end user in a browser, which is running JavaScript and React code.
Search engines don't run React.
In JavaScript code, search engines are meant to scrape HTML and based on that, decide what
the website is doing.
This information is nothing for a search engine.
So when they wrote React code, they realized that search engines are not indexing them.
The problem is your initial HTML that your server returns is very empty.
## [04:30]
So your search engine is not able to understand what is your website doing.
Third thing right here was, React will not work in a place that cannot run JavaScript.
What is this place?
Emails is one such big place.
Even email from make my tape, from Yatra, from any website, that's not plain text.
That looks a little pretty.
For example, this email from cal.com.
What you see here is HTML.
And browser, sorry, not browsers.
Gmail email providers don't let end users, or like cal.com, send JavaScript.
Or like they can send JavaScript.
They won't execute it for security reasons.
Hence, whatever HTML comes back gets rendered as such.
If you have some JavaScript written in an email, it will not run inside your email client.
## [05:00]
For example, Gmail.
Gmail.
Which means, what is the initial HTML that comes from the server for React app?
This.
Which means, if I write a React app and try to send this to an email, it won't work.
Because it will simply render an empty page.
It will never execute the JavaScript, which actually does the re-rendering and renders the
whole thing here.
This is the third problem.
This is another very important use case for server-side rendering.
Server-side rendering basically means, you write your code in React.
That's fine.
But your server is where the first render happens.
And render here means, simply converting this empty HTML file into sort of a filled HTML
file.
Or the first render at least.
## [05:30]
What does the first render here look like?
It looks like something like this.
Render basically means you don't have to worry about any fetch requests that are happening
afterwards.
If I refresh this page, the code that should appear here, without the back-end request that
checks, that should this be rendered and this be rendered, is what's called the first render.
The HTML that renders maybe this image and this text is the first render.
If this first render you can do on a server, then you are good for use cases like this.
As long as this page doesn't need to have some functionality like sign-up, sign-in buttons,
which emails don't.
Emails just have buttons usually.
These buttons can only do one thing.
They can redirect you to another website.
These are just hrefs.
They cannot add functionality.
I go, you click here and something happens.
## [06:00]
Loader comes, nothing like that.
JavaScript does not execute for emails.
This is the use case for server-side rendering.
This is why Next.js, like generally a bunch of other frameworks, introduced this concept
of server-side rendering.
They said React is great.
React returns this to the end-user.
And then when this JavaScript begins to execute, at some point the first render happens here.
I will do the first render on my server and then I will send the HTML.
I will also send the React JavaScript.
All the future renders can happen on the client.
But the first render, I will do on the server.
That's what's called server-side rendering.
More practically, if you go to cal.com's repository, you will see in the packages folder, there's
## [06:30]
an emails package.
I talked about this in my video in which I was decoding their repository.
The important file here is this file.
You will see, this file, what does it do?
It takes a component as an input.
It takes a template as an input, which is what it converted into a component.
So it takes a React component as an input and it calls react-dom-server, which is a library,
dot render-to-static markup, which means render-to-static HTML and also like add some script
tags.
But basically the big thing it does is takes a React file, converts it into whatever the first
HTML render might be and sends that to the end client.
That is what appears in that cal.com email, this thing right here.
## [07:00]
This is how they solve this problem.
This works well if you just want one render of your own.
React-dom-server is a very nice library that lets you do this.
It lets you render React, convert it into HTML on a backend server, send that HTML and it just
converts it into an HTML.
You can send it to the end client or whatever you want.
But this specific function simply converts a component into HTML.
Now you have to send it to the end user, that's a totally different thing.
But that is what this library is used for.
This solves the use case of, okay, if there is an end website that doesn't run JavaScript,
you can simply render it on the server.
Another use case is very old browsers, extremely old browsers don't run JavaScript.
## [07:30]
They only run HTML, extremely old machines don't run JavaScript.
For them also this works.
But they're like 0.0001% of the audience all around the world.
So you don't have to worry about them.
But this is another use case that server-side rendering swaps.
Cool.
Very quick recap of what is server-side rendering and why do you need it?
Server-side rendering is basically, you have your React code,
which is a, more importantly, let's say a single app.jsx file.
When you build it, usually when we build it, you get an HTML file,
and like a JavaScript file, a CSS file, and you have a link to the JS file here.
What is server-side rendering?
Given this component, I'm going to convert this into a fully-fledged HTML file,
## [08:00]
which has all the right DOM elements for the first render,
which means if you have use state here, and use state changes based on a backend request,
and changes the state, all of that it won't do.
Just the initial render.
For example, if here, if I had a typography from Mui, and then I wrote a title,
that will come here as h1 tag.
But if I did some JavaScript logic inside a use effect, that won't happen.
This HTML file is starkly different from this HTML file.
This one is the server-side rendered file.
This is the normal JavaScript file that we've been working with until now, HTML file, sorry.
This works definitely for websites, not optimal, not great, has water falling,
## [08:30]
but that's still fine, but it definitely won't work for things like emails,
which is why server-side rendering is a concept, and it's a good concept.
Other concepts are, other reasons are SEO.
Your SEO engine cannot scrape and understand, because this doesn't have your website's details,
it just has a very small file and a JavaScript external link,
which these guys don't understand.
But they do understand HTML, so if you put everything in HTML, hydrate the page,
then SEOs or search engines will be able to scrape it.
Cool, hopefully.
On a high level, we understand what is the server-side rendering and why you need it.
Question is, how can you do it?
One way, I showed you this.
## [09:00]
This works if you just want to render once and give it to the end-user,
it will render everything in HTML.
The problem is, we want a website that's initially server-side rendered,
so that SEO people understand it, but all future things, for example, clicking on a button,
if I type something here, a state variable changes, type something here,
state variable changes, a re-render happens.
All of that I want to happen on the client.
The client should still have the normal JavaScript React code it had,
but the initial render, the initial HTML that comes from the server,
should be well-hydrated, it should have the initial sort of render on the server,
and then all the future renders, if I change something,
if a state variable changes, and then the color of these things should change,
that can happen on the client.
So the client bundle still exists.
If you look at a React, a Next.js final output, it will still have this,
## [09:30]
but here in the div id=root, it will already have some HTML tags pre-hydrated,
because the initial render happened on the server.
Next.js is one library that lets you do it, and it looks very similar to React,
so it's very easy for you as a developer to move from React.js to Next.js,
and that's why it sort of became popular.
Alrighty.
One thing to know is, initially only HTML CSS JavaScript existed,
then React came. React also converts everything to HTML CSS and JavaScript.
In React, you can write normal HTML code,
as you might have seen in the past inside components,
you can write JavaScript, you can also import CSS.
Just like React is a, HTML CSS and JavaScript is a subset of React,
React is a subset of Next, which means,
## [10:00]
inside Next, you can write React components.
There are some things that are slightly different,
but most of the times you're just writing normal React components,
and as an end developer, it's not too much of a hassle to move from React to Next.js.
Okay?
In fact, if you look at the cal.com, let's come back to that later,
but there, if you go through the folders, if you know React,
you'll be able to small, small understand, okay, this is how the cal.com website is built,
even though it's written in Next.js.
Very simple syntax, very similar syntax.
Alrighty.
What is SSR?
I've talked about this a few times, just going to read from it again, here again.
The process of doing the initial render on the server is called server site rendering.
All the following renderings, updates, state changes happen on the client,
and still has the React code.
Can use other server components with divs and span.
## [10:30]
So when you're on the server and you're rendering,
on the server, you're creating HTML CSS JavaScript files.
You are creating HTML, divs, spans, all of these things,
and putting them in an HTML file, shoving that HTML file down to the client.
So this all happens on a server now.
Can import libraries that only the server needs to keep the bundle size small.
Another important use case is, let's say,
there is some library that you only need for the initial render to,
let's say, get some data, very heavy library.
What you can do is, on your server, use that and not send that to the end client.
If your end client does not need it later on, then your server will have that library,
it will do whatever magic it needs to do during the server-side rendering time,
and then the end client doesn't need that library,
## [11:00]
it won't send it to that, to the end client.
Next, just sort of optimize that way.
It figures out what components are used for being rendered on the server side,
what components are being rendered on the client side,
and the client bundle becomes smaller.
Bundle basically means the size of the JavaScript file becomes smaller,
because some libraries, that only the server needs it, stay on the server,
don't go to the end client.
Finally, have complete access to the backend.
Oh yes, one important thing, one bigger thing here is that you're, okay, so,
Next.js, as I said, does this thing called server-side rendering,
which means there is a backend server, where rendering is happening.
Basically means there is a server on the internet, EC2 machine,
where some, let's say, process is running on port 3000.
## [11:30]
Very similar to if you run npm run dev in a react application.
There's a server that runs on a port.
I explained this yesterday. React is very easy to distribute.
You get final HTML CSS JavaScript files, you put them on a CDN,
CDN distributes it.
Next is slightly different. Since it's doing server-side rendering,
there is a server that needs to be running, and any time an end user asks for some data,
the server renders the page for them and resends it.
Sometimes, if person one asks for some data, the server-side rendering for them is different.
For example, in an email, sometimes, on my email, you will see my name.
Hi, Harkirath. Welcome to cal.com.
On your email, you will see your name.
Which means during the initial server-side render, the HTML that comes back might be different for me,
## [12:00]
might be different for you.
So you always need a server that's doing this server-side rendering,
which is effectively an EC2 machine, a backend machine.
And even though it is serving this frontend, it is running a server somewhere,
and that HTTP server is what's serving the frontend.
Cool. Minor detail.
Since it's running on a backend server, what you can do is,
you can also run your MongoDB instance.
Let's say, don't do this in production.
Let's say, theoretically, if this is the backend server that's doing your initial rendering,
you can also run, you can run the next app here.
You can also run MongoDB here.
What will that do?
This is your end user.
He asked to React, send me the HTML.
## [12:30]
Sorry, next.
And next was like, okay, MongoDB, give me this user's detail.
Mongo gave it to it.
And then the user returned the HTML with their name, let's say, here.
Why is this better?
Because how would this happen in React?
There is one server, not even a server.
There is a CDN, which sends the user back the complete bundle.
Then the user sends a request to a backend server.
Then the backend server, let's say, MongoDB is running on the same server.
Still, there's an extra round trip to a server,
which is what is like the waterfall concept.
Okay, initially you get back from the server, an HTML,
and your server needs to go to a backend server, do the fetch.
And even if MongoDB is running on the same backend server,
there's still an extra hop.
Versus, in Next.js, what happens?
## [13:00]
You can run your frontend next app, your normal backend.
Let's say Node.js backend.
Your MongoDB on the same EC2 server.
Doesn't happen in production, but let's say theoretically.
And there's a browser.
It asks next, give me the landing page.
Next is like, okay, who is this user backend?
It's on the same machine.
So the round trip time is really small.
Backend is like, okay, DB, who is this user based on the JWT?
Return, return, then finally return.
So this saved a few round trips over the internet.
Everything happened in the same server in a single request.
End user sent a single request, got back a single response,
and hence the latency that the user sees to see their details goes down.
That's another benefit of Next.js.
## [13:30]
Read from a file, do all of these things.
Like it is a backend processor on a backend server.
That backend server can do a bunch of things.
It can read from a file there.
It's almost like an HTTP server, Express-like server.
When the user sends a request to get a frontend page,
the backend, while it's server-side rendering,
can do 10 different things.
And it has the power to basically read from the file system,
call, connect to the MongoDB,
which is the most important part of the file system.
And it's like, you know,
this is the end of the file system.
And it is the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
## [14:00]
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
## [14:30]
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
## [15:00]
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
And it's the end of the file system.
This JavaScript that runs here.
This JavaScript that's running here.
During the process of hydration.
Let's say creating the initial render.
This JavaScript cannot use local storage.
Because local storage doesn't exist here as a concept.
This is the server code.
This is the back-end code.
Back-end code doesn't have this user's local storage.
That's present here.
If you ever need local storage.
You cannot do it using the server side rendering.
You will have to send back the bundle.
## [15:30]
And then the bundle will get access to the local storage variable.
And then send request to your back-end server.
We will see this very soon.
When this becomes a problem.
Because we store our JWT in the local storage.
Doing our core selling app in our to-do app.
So this will become a problem.
In the assignment that we will be doing today as well.
The back-end doesn't have access to.
You can't write code.
That runs during the initial render.
That looks something like this.
I don't know.
Window.getElementById.
Or you cannot use local storage.
And if you use a fetch also here.
Assuming that this is the code that's running on the server.
During the server side rendering.
Fetch will happen from the back-end.
It can still run.
But local storage will give you an error.
Local storage doesn't exist on the server.
## [16:00]
It's a client-side concept.
So you have to make sure that when you're writing the code.
The initial render that happens.
Doesn't try to access any of these variables.
The Next.js will also complain.
It will tell you.
If you don't try to access local storage here.
This code is running on the server.
Move this someplace else.
So that it runs on the client.
So this is one thing you need to know.
And this is a common error that comes.
You write your code like you used to.
And suddenly Next.js starts complaining.
The local storage does not exist.
And you're like why does it not exist?
It exists in the browser.
But that's because that specific code line.
Is running on a server somewhere.
Where we'll see very soon.
It cannot run hooks.
It doesn't understand state.
When the back-end server is doing the initial render.
Very practical example of this is.
## [16:30]
Let's say there's a component.
That looks something like this.
A counter component.
It has a state variable at the very top.
Let's say initialize to 2.
And then finally.
It returns.
And some HTML.
Which has a button.
OnClick.
Basically call this setc.
So whenever the person clicks on the button.
Setc increases by 1.
It's a simple counter example.
If this is put inside a Next.js application.
What will happen is.
The initial HTML that is created.
Will look something like this.
## [17:00]
It will have a div.
It will have the button.
And let's say here.
I was also rendering.
The state variable c.
It will have 2 here.
Which was the initial state.
So.
When Next.js renders.
Does the initial render.
It goes over all the state variables.
Unki joe.
Initial value.
So.
So.
When Next.js renders.
Does the initial render.
It goes over all the state variables.
Unki joe.
Initial value hai.
It puts that initial value.
And it puts it everywhere.
That's the HTML that goes to the end user.
So the initial render.
If the same thing would have happened on the client.
Same.
In React.
Let's say.
The same HTML would have been spit out on the client.
## [17:30]
But since Next.js is doing it on the server.
The initial pass of the render it will do.
And it will just use the default values for all state variables.
Any future state updates.
If you have a use effect here.
That updates the counter variable.
Clicking on the button.
Updates the counter variable.
All these happen on the client.
Like they used to in React.
Only the initial render.
Which means.
Going through the component.
And converting all of these into the default values.
And finding out what the.
HTML should look like for that.
Is what Next.js does.
Does not.
Run anything inside a hook.
Does not react to any state variable changes.
That all happens on the client.
Only render once.
I think we've talked about this.
Also lets you.
So one more thing Next.js lets you do is.
Since there is a server already running.
## [18:00]
That is giving every person different HTML based on what they want.
It also gives you very easy functions that you can write.
And that way.
That backend server.
The server side rendering server.
That big server that's running.
Can also expose simple HTTP routes.
So you can basically write your backend here as well.
You don't need an express application.
You can write both your frontend.
And your backend inside Next.js.
And that becomes sort of.
That has become sort of a very popular pattern these days.
A lot of people have stopped using.
Express.
They don't have a separate backend.
They write a single repository has.
Next.js code.
Has the backend code.
And then has everything.
This is not Monorepos.
This is.
Even if you don't have Monorepos.
If you have a single.
Simple Next.js application.
In the Next.js application.
You can write backend code as well.
## [18:30]
And it can expose backend routes.
Just like it exposes frontend routes.
You cannot do that in React.
All righty.
Project setup.
Too many abstract things we've talked about.
Let's.
See how you actually.
Practically write it.
This is all you need to know for an interview.
The standard sort of interview questions.
That people sort of ask.
This is good enough knowledge.
To know about server side rendering.
Let's.
Try to initialize the project locally.
See what it looks like.
And then we'll do a poll.
Ask more questions.
As I said.
Today's class.
Probably one last 30 minutes.
Then a lot of questions at the very end.
Cool.
This is what we have written until now.
It's a nice website.
It is a course selling website.
Let's you sign up.
Once you sign up.
## [19:00]
Shows you a bunch of courses that you've created.
All right.
This is the repository.
I have posted it in the announcements.
I would urge you to clone it locally.
So you can try it out.
I'm going to do the same thing.
So please.
Clone this repository.
Locally.
I'll give you guys 5 minutes.
And.
Yeah.
Just clone it.
I'll show you how to set it up.
Until then I'll open chat.
Because it seems like a few people had questions.
Anything related to server side rendering.
That's not clear.
Oh repo.
I'll post it here.
One second.
I posted it in discord on announcements.
There you go.
Oh sorry.
One second.
## [19:30]
Everyone.
There you go.
Explain hook not rendering part.
Okay.
If there's a next Jess component.
Let's say that looks something like.
Which one?
Components.
If this.
This one doesn't have a use effect.
If this thing.
This component.
Which is what?
A courses component.
Initializes an empty state.
Has a use effect.
Does a fetch.
And then renders all the courses.
If this component is served by next Jess.
What will it do?
It will look like.
Okay.
What is the initial value of courses?
Empty state.
Has a use effect.
Does a fetch.
And then renders all the courses.
If this component is served by next Jess.
What will it do?
It will look like.
Okay.
## [20:00]
What is the initial value of courses?
Empty array.
Cool.
It will ignore this.
It will ignore this.
It will render based on an empty array.
Which means it will render nothing here.
It will simply render a div.
And that is what it will send to the end user.
On the client is where this hook will run.
And then init will get called.
And then courses will get updated.
And then this.
The final render will happen on the client.
For such a component.
And the.
This.
This part.
Next Jess will ignore it.
It will ignore all use effects.
It will ignore if you are doing a set courses inside some function.
This all it will ignore.
It will render your final thing based on this initial state variable.
And then return it to the end client.
Cool.
## [20:30]
Three more minutes.
For you guys to set up the code locally.
Chat is open.
How much initial render?
Overfronted.
Initial state.
Initial render is basically.
If this is the component being rendered.
Then this.
If this is included another component.
Then going there.
Finding what are the initial values.
Rendering that based on initial values.
If that uses another component.
Going there.
Finding initial value.
Rendering based on that.
That's it.
So where is the client.
So where is the client.
I'll show you very quickly.
The client is basically everything after the initial render.
And so if I click on buttons.
That's all happening on the client.
## [21:00]
This request is also still going from the client.
We'll see how to fix it.
I'll show this sort of practically very quickly.
In like the next 10 minutes.
Will load time increase.
If initial HTML takes time to generate on the server.
Yes.
It will increase.
There are optimizations also that you can do next.
You can do this in react as well.
You don't have to return the whole bundle.
You don't have to enter the whole page first.
But yes.
Theoretically.
If you are doing an extra process on the server.
Of course.
That extra process is happening on the server.
And getting to the client.
But usually servers are much more.
Heavy than a browser.
Your server can do that faster.
That same competition needs to happen on the browser anyways.
It's just happening somewhere else.
So yeah.
Theoretically.
If the process of rendering takes really long time.
If you have a very ugly server running.
## [21:30]
Then yes.
It will take more time for it to render and come to you.
Alright.
NextJS 13.
We will talk about it.
We are not using NextJS 13.
Because not a lot of projects are using it.
Cal.com has not yet migrated to routing using NextJS 13.
So that is why we are not introducing it.
Also.
I don't think it's the best strategy to introduce that directly.
Let's see how this was done up until six months ago.
Then we can talk about NextJS 13 as well.
Not a lot of projects are using it right now.
Is it good practice to be back in the same place?
Not really.
I mean.
Depends.
Server.
Sorry.
Database definitely don't keep on the same machine.
The same machine is not the best.
Not the worst thing in the world.
A lot of companies are doing it basically.
This is going to be a very common spec of having your NextJS app which has your front-end and
## [22:00]
your back-end.
Because NextJS also lets you sort of distribute these applications very quickly.
So our front-end and back-end are both reasonably distributed.
Which is very fast.
One more minute.
Then we will proceed.
What if you open a specific page?
How will server-side be entering for that page?
Very good question sir.
We will come to that very soon.
How much waterfall issue would be impacted if not updated to NextJS?
I think a few of these questions might be answered in the next half an hour or so.
Repeat the counter functionality example.
Okay.
But the counter functionality example is basically.
This is a basic component here.
Counter has a state variable at the very top.
## [22:30]
And then renders a div.
Renders the C variable right here.
This is the C variable.
This is the set C.
If this is what NextJS was serving.
This is your first component at NextJS serving.
It will go through this and realize, okay, seek initial value is 2.
It will be like, what should the HTML look like for this?
A div.
A button.
2.
Whatever.
Slash button here.
Slash div here.
And this is the HTML it will send to the end-user.
And with the React code.
If there are future use effects here.
If button onclick calls a function.
That will all happen on the client.
Because the client is who will click the button right.
Onclick will never execute on the backend server.
That is all code that goes to the end client.
## [23:00]
Only the initial render is what?
NextJS does.
That's what server side rendering is.
The initial render.
Going through all of these.
The initial render is what?
NextJS also.
Cool.
Alrighty.
Moving on to converting our React app to NextJS app.
So hopefully you guys have opened it.
I'm going to open it in VS code as well.
Let's look at the folder structure right here.
Let's see what are the things that are different from our React application.
What was our React application?
If you go to github.com/
I think it was week 10.
Yeah.
This one right here.
This contains all your React code.
## [23:30]
Let's look at the React code.
An app.jsx file.
Which does routing over here.
Then based on what is the route at the URL.
Render a certain component.
This is very different in NextJS.
Because when the user goes to this page.
They need to get the server side render HTML for this page.
If they go to the /signup page.
They need the server side render HTML for this /signup page.
So you will see.
Not in NextJS 13.
This is not how this is done in NextJS 13.
But most places and wherever NextJS is used today.
This is the folder structure.
There is a pages folder here.
Which has.
As you can see.
A signin.tsx.
A signup.tsx.
## [24:00]
And a courses.tsx.
You can know everything else.
Maybe index.tsx as well.
Index.tsx.
Which has all the code.
That.
If you go to week 10.
The landing component had.
This component right here.
Whatever is the code of the landing component.
Is present where.
In Index.tsx.
Similarly.
Whatever is the code for the signin component.
Is present in signin.tsx.
And similarly signup and so on and so forth.
So effectively.
In React.
You have a top level app.tsx.
This is what gets.
Rendered first.
And here.
Based on the route.
You render a subchild.
A subcomponent.
## [24:30]
In NextJS.
You tell separately.
This is my code for signin.
The /signin page.
This is my code for /signup page.
If you want to create a page.
Let's say.
Called.
/course.
/course ID.
Then it will be present.
Somewhere here.
You don't have to create it.
We won't.
I'm just telling you.
This is how routing happens in NextJS.
How in React.
App.js is a top level file.
And this is how you do routing.
In NextJS.
There is a pages folder.
This is what will get served at /.
This is what will get served at /signin.
This is what will get served at /signup.
So on and so forth.
Alright.
Let's maybe quickly run this.
## [25:00]
And see what this looks like.
So go to your Next2 folder.
Run npm install.
Oh sorry.
Whatever your folder is.
When you cloned it.
Go over there.
Mine is called Next2.
Then run npm run def.
And it will tell you.
Ok.
I've started this server on.
Let's say localhost:3000.
Open this.
And you will see something like this.
I changed the image.
Everything else is the same.
Notice one thing.
In this NextJS application.
Go to the network tab.
Refresh the page again.
Check out the first HTML file.
You will notice.
It is very different from the React HTML file.
More specifically.
A lot of.
The code.
For example.
## [25:30]
This Coursera admin code.
This H2 tag.
Is already present in the initial HTML.
The initial HTML that the server returned.
The first HTML file.
Which for React looks like what?
Looks like something like this.
This is what a React app returns you for the first time.
But.
On our landing page.
This big HTML file is what gets returned.
And this has a div tag here.
Already.
The first HTML that came.
Already has the div tag for this.
Already has the div tag for this.
It does not have this.
Because this comes later on.
When we run something inside a use effect hook.
But this and this come in the HTML.
Even the image tag comes in the HTML itself.
This is the difference.
## [26:00]
If an SEO.
If Google is trying to scrape websites.
When they scrape this.
They will see Coursera admin.
And they will realize.
Ah.
This is a code selling website.
So this is the benefit.
Or the difference between an XJS app and a React app.
Sorry.
Let's try to see how does it do it.
And what exactly is happening here.
Let's try to look at the code.
This website.
Will have very simple sign in page.
Sign up page.
Coursera.
All that jazz.
If you go to sign up.
In the HTML.
Welcome to Coursera.
So if Google is scraping it.
They will see welcome to Coursera.
They will realize this is the sign up page of these guys.
Versus if this was React.
They won't be able to figure out anything from this initial HTML.
## [26:30]
Cool.
Let's look at the code.
Let's start with the landing page.
So index.tsx contains some code.
This is exactly the same as the code we saw.
You have the same recoil store.
Somewhere here.
Ah.
Atoms and selectors.
Exactly the same one.
These files have literally been copy pasted from the code selling app to here.
Only thing is I've converted them into TypeScript.
That's the only difference.
Otherwise there's no difference here.
Also feel free to ignore the store completely for now.
Other differences.
Navigation is different in React and in Next.
In Next.
The way to do navigation is this.
You use the use router hook from next slash router.
## [27:00]
And whenever you want to go from one piece to another.
You do a router dot push.
This is what pushes it into the stack.
So that if you press the back button here.
You go to the previous page.
Effectively this is a single page application.
Ideally if I refresh this.
Now.
It's easy.
Refresh this and navigate.
If I press back.
Ideally I should go back to google.com or whatever website I came from.
Because this is a single page application.
But this router dot push.
The reason it is a push is because you push it onto a stack.
So that if the browser user presses back.
They go back to the previous page.
What is the other difference?
If you go to.
Sign in dot tsx.
## [27:30]
You will notice.
What was the difference?
This.
And there was a link.
Oh we're not using it.
There's another difference.
Which is.
If you guys might remember.
We have used a link tag in the past.
In react.
What it lets you do is.
It looks something like this.
Link to equal to.
Let's say.
I don't know.
Slash courses.
And then here.
Let's say you write.
Go to courses.
React router DOM.
More specifically in react.
Here it will come from next.
So next also lets you.
Import the link tag.
From like some.
## [28:00]
Next slash link.
Something like that.
Basically all routing goes to next now.
Routing is not controlled by react router DOM anymore.
Routing is controlled by next.
That is one change I made.
When I moved.
Copied the component here.
Into a Next.js application.
The other change I made was.
The thing that I showed before.
Which was.
The use router.
I remember making a few other changes.
We will see as those come by.
Alright.
Other thing I changed was.
I converted everything to TypeScript.
Everything else is the same.
The component logic is being copied.
And moved over to three files.
The process page.
Now let's see.
This solves the SEO problem for sure.
As you can see.
The three problems we solved.
Water falling.
Not SEO optimized.
And doesn't work in places where JavaScript does not.
## [28:30]
This is not applicable to our website.
Our website will always run in a place where JavaScript runs.
We need to fix two things.
Water falling.
And it not being SEO optimized.
SEO optimization thing.
Bit is fixed.
The only other thing that's left is.
This right here.
Initial render.
Does not look great.
Then this page comes.
And then this page comes.
Even this first part is solved now.
If you might remember.
If you go to the Coursera page and refresh.
You don't see the initial white thing here.
Because the first HTML that comes back.
Has this.
Has this.
So on and so forth.
But you see another flash here.
If you look at the app bar.
And if you look at these buttons.
They still.
There's a round trip that's happening to the backend server.
If you click on the network tab.
And also it starts the backend server locally.
## [29:00]
So you will have to.
Go.
And clone.
So what you can do is.
Go to the Next.js application.
And change the backend server URL.
In config.ts.
Which is.
Somewhere here.
Replace this with.
The backend that we've deployed on the internet.
So you can just test this.
On your machine.
Without having to start the backend.
You can also start the backend.
It's the same backend from.
This repository.
But ideally.
What you can do.
Is simply replace the backend URL.
And it will just work on your machine.
So on your machine.
Replace this base URL.
With.
What was that backend URL yesterday?
Oh this only right.
Yeah.
If you might remember.
Yesterday.
Our frontend and backend.
## [29:30]
Are both deployed here.
On week10.100xdev.com.
So you can simply replace.
The backend URL.
With week10.100xdev.com.
Don't have a slash at the very end.
And your frontend.
That you're running locally.
The Next.js frontend.
Can not talk to your.
My backend.
That I have deployed on AWS.
Your machine can also talk to it.
Because the URL is on the internet.
This thing right here.
So if I refresh now.
One thing to notice is.
Yes.
The initial HTML.
That comes back.
Looks fine.
Has this and this.
But.
The network request.
To check whether or not.
I'm logged in or not.
Which was the slash me request.
Does still go from the client.
Which is why you see a flash.
You see.
## [30:00]
Sign in and sign up don't appear.
Why does this happen.
If I go to.
Components slash app.jsx.
You will see.
If user loading.
Which means.
So where do we do.
This logic of checking.
Whether or not this user is logged in.
We do it in this component.
Called init user.
If you look at the.
Init user component.
What does it do.
It gets set user from recoil.
Inside an effect.
It calls init.
What does init do.
Sends a backend request.
To slash admin slash me.
Which means.
Asks.
Hey am I logged in.
Based on this token.
And if.
It does get back a username.
We set that thing.
In the recoil store.
If not we set.
## [30:30]
User remain to null.
To other components.
So if you look at.
The app bar component.
Here we see.
We say.
We get the user loading.
From.
The recoil store.
Where does this.
Get set.
This gets set.
Here.
And here.
Which means.
There is a second of.
Or two of.
The backend request going.
Responding back.
And only when it responds back.
Does.
This thing fail.
User loading becomes false.
And hence.
We actually render the thing.
Which means.
We still have the problem.
Of waterfall.
Our client.
Even though it's slightly.
Hydrated.
What's happening.
## [31:00]
The.
Init user component.
Is a little weird.
In the sense.
Not weird.
This is how things are done.
In react.
We have moved to next.
Yes.
So we would ideally want.
Why doesn't the server.
Only return us.
Quick.
Whether or not you're logged in.
We will see why that happens.
And why we are.
Not able to do.
This thing.
The answer is local storage.
If we store our JWT.
In the local storage.
And when you ask the browser.
Initially.
For the front end.
You don't send anything.
You can't really write logic.
In the header.
Send local storage.
When you're hitting a website.
When you're hitting a website.
## [31:30]
In the local storage there.
Which is why.
The server cannot tell you.
Whether or not you're authenticated.
Which is why.
This will always happen on the client.
Unless you use cookies.
Which is what.
The assignment of this week is.
Which is.
We have to move our backend authentication.
From headers.
Which is what we're doing right now.
To cookies.
Because cookies are always.
Sort of.
Sent with the request.
Then it will always be sent to the backend.
Even if I'm sending a request like this.
Versus.
If there's a header you want to.
Send back.
It will never be sent here.
You can send a fetch request.
And put the header there.
But by default.
No headers.
Standard headers are sent there.
If you go to the network tab.
## [32:00]
You will see.
Some headers that go.
Just like.
Request headers.
Accept.
Accept encoding.
But the token doesn't go here.
Neither will it go.
There's no way for you to say.
Oh please.
Pick up token from local storage.
And then put it in the header.
You can't do that.
And that is why.
We always have to do water falling.
Unless we use cookies.
Which is what the assignment is.
Before that.
Let's try to see.
There's another page here.
Called slash courses page.
And this has the same problem.
Of.
You know.
Sending the request.
There's some error here.
Which I have to check real quickly.
## [32:30]
Ah.
I know this is.
Okay.
Yeah.
So.
Let's take a pause here.
Let's do a poll here.
And then we'll come to the second part.
Which is.
Understanding how you can do.
The water falling bit.
That's left right now.
We'll do it for courses.
There is a route here called.
Courses SSR.
Which does the same thing.
Courses server side rendering.
Um.
So this part we will do.
And the part of fixing.
Water falling for this.
Button and the app bar.
Is what we will do in the assignment next week.
Alright.
Time for a poll and a break.
So 10 minute break.
A poll.
## [33:00]
And also like questions.
Launch.
Okay.
Okay.
66%.
So we will do a doubt session.
No worries.
Next ten minutes are purely for doubts.
And the poll results are 65.
So 65 is not great.
Which is good.
Because there's not much left.
This was.
There's some things left.
But mostly this was the major chunk of the class.
Now we will take doubts.
And try to process everything.
Opening the chat.
Alright.
Do all pages need SSR.
Or some specific pages.
So ideally in the real world.
The answer is only some specific pages.
If you log in.
That is a page that Google anyways won't get.
When they're scraping right.
So all logged in pages.
Usually admin dashboards for websites.
They are written in React.
Because you don't want your admin websites.
To be indexed by Google.
## [33:30]
But your end user applications.
For example my website.
Should be written in React.
Alright.
So all logged in pages.
Usually admin dashboards for websites.
They are written in React.
Because you don't want your admin websites.
To be indexed by Google.
But your end user applications.
For example my website.
Should be written in React.
So that Google can index it.
Does the server need to have an HTML parser.
To do SSR.
Maybe.
Maybe not.
It needs to be able to.
Convert JS to HTML.
So HTML parser technically.
Means something that can parse HTML.
It doesn't need to parse HTML.
It needs to convert React.
Into HTML.
So it needs to have a transpiler.
It needs to do the thing.
That React does here on the browser.
Which is converting components.
Into HTML.
The same thing you need to do on the server.
It doesn't need to have an HTML parser.
## [34:00]
Technically.
Right.
Right.
So.
So.
Alright.
Thank you.
Does next help with the type of influence.
Like types for frontend and backend.
So next.
Not exactly.
TRPC is almost exactly that.
It gives you.
Same types that you can share on frontend and backend.
Any change you make on the backend.
Your frontend begins to complain.
Maybe next does that as well.
TRPC specifically solves this problem that you're asking.
It helps you with frontend backend types.
Sub child pages.
Do we also need to provide files for all pages.
That are hosted on our website.
Do we.
## [34:30]
Could you ask your question again Karthik.
I'm lost for 10 minutes.
Init and auth part.
Ok.
I will share the init.
Repeat the init and auth part.
This is the next.js website.
This looks exactly the same as our.
React website.
If you go to the React website.
Sorry.
Not this one.
This one.
You will see there's an app.jsx file.
Which has the recoil root.
And all the routing at the very top.
Based on the route you're on.
This gets rendered.
This is starkly different from how next.js does routing.
Next.js.
Before next.js 13.
The ideal way to do routing was this thing called the pages router.
What is the pages router?
It simply says.
## [35:00]
Create a pages folder.
Whatever you put here.
Will be exposed as routes.
On your website.
So if you create.
A signup.tsx.
What will be.
There will be something available on.
Localhost.3000/signup.
Similarly.
If you.
Create a signin.tsx file.
Whatever this component is rendering.
Will be available on.
Slash.
Signin.
Now forget for one moment about.
Ok.
This is doing it through a server side rendering.
Light side rendering.
Whatever.
The important thing to note.
Is just the routing.
How routing is different.
Routing on.
Next.js.
Is you create a pages folder.
## [35:30]
And each one of these pages folder.
Contains what.
It contains what should be rendered.
On that specific route.
Now how it happens.
Is slightly different for next and react.
But this is the routing difference.
Hopefully this part is clear.
Ok.
Index.tsx.
Whatever component.
Is exported by default.
By this file.
Is what will render on slash.
Whatever is exported by default.
On signup.tsx.
Is what will be.
Rendered on.
This page.
Slash.
And so on and so forth.
The other big difference is.
If you go to slash signup.
What will the backend do.
This npm run dev process.
That I am running.
It is effectively like an HTTP server.
## [36:00]
An express server.
It will get a request.
On slash signup.
When the request to slash signup comes.
It will realize.
This is the component.
I need to render.
Let me first server side render it.
And.
Create some HTML.
Send that.
And also send the normal things.
I used to send.
In a react application.
So what will it do.
It will be like email.
Default value is empty.
Ok.
Email default value is empty.
Password default value is empty.
Ok.
Password default value is empty.
Let me create an HTML file.
It has a div at the top.
Has a div at the top.
Then it will go to typography.
Ok.
What is typography.
If you go to this component.
## [36:30]
This is a component written by the movie guys.
There.
There are a bunch of sort of.
Variables that.
Over there also.
It will figure out.
Variant is h6.
So I need to create an h6 tag.
It will create it here.
Slowly it is.
Converting this component.
Into an HTML file.
Once it is able to do it.
That is the thing.
It returns the server.
Along with the react part.
If the user clicks on this button.
And if there is a state.
Change here.
The re-rendering.
Based on that state variable change.
Will still happen on the client.
So if I go here.
And if I add something.
Add something.
If I add the Redux.
Extension.
I don't unfortunately have it right now.
You would see.
Re-renders are happening on the client as well.
## [37:00]
It is just that.
The initial.
Thing that is coming from the server.
Which is this.
Response right here.
All of this created.
Based on the initial.
State variables.
Which is like.
Empty for email.
Empty for password.
Let's say.
I.
Default this to.
Your email.
Dot com.
And save this file.
Now if I refresh.
Is this sign up?
Sign up.
Also have to set value here.
Value equal to email.
Now if I refresh.
You see a default value here.
## [37:30]
But more importantly.
You will see.
The initial request that came out.
That went out.
Sorry for my server.
In the HTML itself.
This thing was there.
This thing that you can see.
So in the HTML itself.
There is this input tag.
And in the input tag.
The initial value is your email.com.
So what is the server side rendering thing doing?
It is checking.
Oh what page are you accessing?
Sign up.
It will go to pages.
Slash sign up.
It will see what is the default.
Exported component.
Here it is.
In signup.tsx.
What is the default.
Exported component.
It's called login.
It should ideally be sign up here.
It doesn't really matter the variable name.
## [38:00]
Exported by default.
So the variable name can be anything.
More importantly.
It goes here.
And then finds the initial values.
For all the state variables.
Puts them in the HTML.
Returns the HTML.
Also returns the same things it would.
If it was a React application.
So anything in the future from here.
Which is state variable updates.
Do happen here itself.
Alrighty.
Two more minutes.
Should we prefer writing apps in Monorepos.
Next.js.
Next.js.
Next.js with Monorepos.
So if you look at my Next.js application.
The store is present here itself.
Not a good idea.
You have a Monorepo.
Store is present separately.
Components are present here.
Ideally.
Components are present in a different folder.
## [38:30]
In a Monorepo.
Okay.
Recap some people ask for.
I think I recapped the whole thing once.
What if you hydrate the initial HTML code.
Within public index.html.
And put the styling so it hides the user.
But stays visible for SEO.
Would it work?
Good question.
The initial index.html.
It's hidden somewhere here in.
Next.js.
But.
I get your point.
The point is for every page.
Index.html will look different.
And.
It will be very hard for you to maintain.
20 different index.html files.
For this page.
The initial index.html has welcome to Coursera.
For the landing page.
It has.
These things.
So it will be very hard for you to maintain.
## [39:00]
So many different index.html files.
So.
You cannot do that.
I don't still get why SSR would be fast.
This looks like it's going back to old times.
You could say that.
The benefit is.
Okay.
Server side rendering.
Okay.
Search engines cannot optimize.
I wouldn't say this is going back to old days.
Old days were writing HTML CSS in JavaScript.
You are still writing React.
The benefit of React wasn't client side rendering.
Or server side rendering.
It was.
Ease of writing components.
That you can still do.
Ease of not being able to maintain the whole state.
That is what React does.
Next.js.
Now it's your.
It depends on you whether or not it works for your use case.
But things like server side rendering.
Decrease.
Backend communication time.
## [39:30]
Especially this thing.
Of you know.
Sending.
First getting a JavaScript bundle.
Then hitting a backend.
Then getting back the user details.
And then rendering this button.
Is a very ugly pattern.
This flash that comes.
Isn't something that should come.
Tender itself.
You should get back.
Okay.
Hamro.
This person is logged in.
So this is now a choice.
Whether you want to use Next.js or React.
But it's become popular.
And people do use it.
Alright.
A few more questions.
I'm happy to come back to at the very end.
Until then.
Let's proceed a little.
And let's try to solve a problem.
Before we proceed.
Please change.
Package.json here.
From.
Next.dev.
## [40:00]
To.
Next.dev.
Restart the process.
The reason for this is.
If you go to config.js.
Or config.ts.
I've hard coded the next URL.
To localhost.com 3001.
You'll see where we use this.
But this is sort of where I've hard coded it.
You can also replace this with 3000.
And keep the same old Next.dev here.
Either way.
Whatever port your Next.js app is running on.
Which for me now is 3001.
Is the port.
Where.
That you should put here in the next URL.
Cool.
Alright.
If you go to the pages folder.
Along with all these things.
All these react pages.
## [40:30]
That I've written.
There's another folder called API.
If you might remember.
I told you.
Next.js also lets you write backend.
Let's look at what these are.
If you look at the hello.ts file.
It exports a function called handler.
By default.
Don't worry about the types.
Just focus on.
Doesn't this look similar to.
App.get.
Some.
Route, comma.
Rec, comma.
S.
This request, comma.
Response.
Something we used to run.
On an express server.
What Next.js said was.
I'm running a server.
This server does some odd thing.
It's server side renders.
But I'm running an HTTP server.
Why don't I let you run backend code.
Alongside it.
## [41:00]
So you can.
Whatever you write in the API folder.
Whatever routes you.
Right here.
You can write handlers.
Similar to.
The handlers written in express.
So if you check here.
I export a handler here.
Which returns status 200 and JSON.
If I save this.
This is saved already.
Go back and try to go to.
Slash API slash hello.
You will see it returns JSON.
This is cool.
Because now my.
Next.js app.
Is running both things.
Frontend.
As well as backend.
And I can write multiple routes here.
To a single.
Not even a monorepo.
Single next.js repository.
Which has my frontends over here.
My backend code over here.
Right.
All this backend code runs on the server.
How do we know?
## [41:30]
I have done a console.log.
Hi there here.
And I see this log where.
I see this here.
What does that mean?
It means.
This.
This code is actually running on the backend only.
That is why I see the output here in the terminal.
And it returns.
Whatever it returns.
It's able to turn it.
This is very similar to.
Any other backend application.
Alright.
If you look at it.
It again exports a handler.
Which simply returns.
This big.
JSON of courses.
The reason I've done this is.
I want to return some courses from the backend.
Without authentication.
Authentication is what needs to be done in the assignment.
But without authentication.
I simply want.
There to be a route.
Which gives you all the courses for now.
## [42:00]
Irrespective of who the user is.
Could be me.
Could be anyone.
Could be the person is not logged in.
For now.
This route returns you.
All the courses or some courses.
And the schema of this route.
Is exactly the same of the schema of the route.
The same route.
On the thing that we deployed yesterday.
So if you go here.
Go to the courses tab.
The request that goes out.
To get the courses.
Which is.
Slash admin slash courses.
The response that it returns.
I just copied this response.
And pasted it.
As the response for our next.js backend.
For now.
Ideally you should check here.
Who the user is.
By.
## [42:30]
Checking the cookies.
And then hitting the database.
And all that jazz.
For now we're doing this.
Okay.
We simply return this hard coded value of courses.
So if you go to your browser.
Login.
Slash courses.
Sorry.
Slash API.
Sorry.
Not here.
API slash admin slash courses.
You see this big.
JSON object.
Which has all your courses.
Why is this cool?
Or why did I want to show this?
Because.
If you look at.
We have two routes here.
Or two pages here.
The courses.tsx course.
Which is the same as our old courses endpoint.
What did our old courses endpoint do?
Let me sign up here real quick.
In our next.js application.
Sorry.
Localhost: 3001.
## [43:00]
You can try to sign up as well.
You can put whatever email you want.
Put a random password.
It'll just work.
After I log in.
The slash courses endpoint.
Is still not hydrated from the server.
If you look at.
The network tab.
If I refresh this page.
There is still a request that goes out to.
Slash API slash admin slash courses.
So I have.
I am sending this to.
I am sending this to.
The hard coded URL that I generated.
You can also send this to the old server.
Running on 100x.
Week2.100x.com.
Both are fine.
The point is.
This call is still happening on the front end.
## [43:30]
Which means.
This still has a problem of an empty flash.
And then the server returning you the thing.
You don't see it.
Because it happens very quickly.
But if I go to.
The courses route.
If I put a set timeout.
Around the init call.
Of let's say two seconds.
If I delay the request.
That gets me the courses.
Just artificially for now.
You will see.
For two seconds you don't see anything.
Then you see the courses.
I artificially inflated this.
But let's say the backend is flow.
Then there is a small time of.
You not seeing anything.
You might argue.
I can just put a loader here.
You can do that.
I do agree to all of this.
The point of server side rendering is.
You want this page to be indexed by search engines.
So whenever a search engine.
Hits slash courses.
Search engine should be able to know.
Selling this course.
## [44:00]
Selling this course.
Selling this course.
Which is why.
You need to make sure.
The initial render.
Returns all the courses.
How can you do it?
Agree ways.
I will just.
Hard code all the courses here.
In the state variable.
That way.
If this is a next.js application.
It will pick the state variables from here.
Since the initial state variable.
Has all the things that I had marked out.
In the.
End point right here.
If I just take all of these.
Paste it here.
Then that's sorted.
I would say that is true.
But only for now.
Have we.
Hard coded these.
Eventually these will come from a database.
And you cannot make a database connection.
Do a database call here.
Inside like.
React component.
## [44:30]
This all needs to happen inside the backend only.
So the question is.
How do we fix this?
We have a backend route.
The backend route.
Returns you the right things.
Without any authentication.
Right now.
And now.
Which is something we need.
Because.
The way we are doing authentication.
Which is local storage.
Cannot happen on the backend.
I will repeat that.
Why that is the case.
So I have created an endpoint.
That returns you.
A bunch of courses.
I just need to make sure.
Okay.
This courses page.
This courses component.
Doesn't pick up the empty array.
Or doesn't get the empty array by default.
By default.
Before it sends the HTML.
It gets all the courses here.
The initial value of courses.
## [45:00]
Should be something.
So that.
It doesn't return me an empty.
Object.
And then I slowly.
Hydrate the page.
I want the HTML that comes back.
To be hydrated.
How do we know that.
The current HTML is hydrated.
As you can see.
There are no courses initially.
Secondly.
You can see.
Okay.
Only after 2 seconds.
Is the request going out.
To slash courses.
Which actually is getting to the courses.
And then you are rendering it.
I want this to happen in the initial render.
That is the problem we want to solve.
And the way to do that.
Is.
If you go to courses.
SSR.
TSX.
First.
Just test it out.
Just go to courses.
## [45:30]
SSR.
As the endpoint.
And you will notice.
The app bar flash is still happening.
And that will happen.
That will be fixed.
And see if there is a request that goes out to.
The backend to get courses.
And the answer is no.
There is no request that is going out.
To get these courses.
Which means where is this request going out.
This is going out on the server itself.
When you go to the.
Slash courses.
SSR.
Endpoint.
Which means whoever is handling this.
Which is.
That is.
Exported by default.
By courses.
SSR.
Which is.
This guy I think.
Which is this.
What is.
Courses.
This guy.
## [46:00]
This guy somehow.
Now is.
Doing all that magic.
Of getting the courses.
From the backend.
Here itself.
How.
Through this thing called.
Get server side props.
Get server side props.
Is a function that you can export.
From.
Your.
The same file.
That is exposing your route.
The route needs to be.
Or the specific component needs to be.
Exported by default.
But the function needs to be.
Exported as a const.
So you can do this.
You can also do export.
Const.
Get server side props.
Equal to async function.
Both of these are fine.
Important thing is.
If your file.
The top level file.
## [46:30]
In pages.
Or whatever.
Pages.
User.
User 1.
User 2.
Whatever.
Exposed this.
What will happen is.
What will the next.js compiler do.
It will first make sure.
The control goes here.
Before it even creates the HTML.
Control will go here.
All this magic will happen.
And once this magic happens.
Whatever you are returning as.
Props here.
Is what goes into the default.
Export.
And that.
Governs the initial render.
I repeat.
What governs the initial render.
If you don't have.
A get server side props.
This name needs to be exactly this.
You cannot write some random name.
## [47:00]
If you don't have this function.
I delete this function.
Then it's simply.
Get the default values of the state variables.
Put them in the HTML.
Send them to the front end.
So you have HTML that's coming.
But it doesn't have.
It just has the default states.
If you want a non default state there.
If you want to put some data.
That comes from another backend.
You need to make that backend call.
Here in the get server side props.
The backend call will go out.
On the server itself.
Anytime.
A user goes to this URL.
First control will reach here.
A backend call will go.
It will get back the courses.
We have already hard coded them for now.
So there is no authentication needed here.
In fact.
If you try to do authentication here.
If you try to send.
Local storage dot get item.
It will start complaining.
## [47:30]
It will say.
Local storage does not exist.
Why?
Because as I said.
This logic is running on a server.
On an EC2 machine.
Local storage is no node.js concept.
Local storage is purely a browser concept.
So local storage can run here.
Cannot run here.
This is why we cannot do authentication yet.
Because we store our.
Auth variables.
Our token in the local storage.
We can do authentication via the.
Waterfall link.
When this thing comes.
Our next.js backend.
Cannot yet.
Do authentication.
It will be able to in the future.
If we.
Because we get access to.
Somehow we get access to.
Rec dot.
Cookies here.
That will be the assignment.
But until that happens.
This is a non authenticated open page.
Anyone can hit the courses.
## [48:00]
SSR page.
And what does it do?
Control reaches here.
From the backend request goes out.
You get back.
The list of courses.
Where are these defined again?
In the.
Slash API.
Slash admin.
Slash admin.
Sorry.
Slash courses.
Courses dot yes.
What does this return?
A list of these things.
These come on the server.
Props.
We say what are the props.
For the component.
That's exported by default here.
It is these courses.
Which means you get access to them.
Here.
And that is what goes to the frontend.
If I go to the frontend.
Refresh this page.
If I look at the initial.
HTML that comes back.
You will see.
Full stack.
## [48:30]
Oops.
Sorry.
You will see full stack.
Dev course.
Which is.
Whatever.
Somewhere here.
In the HTML itself.
Not in React.
That is.
There as well.
There are state variables.
All that jazz.
But.
In the initial HTML.
It's here.
They will know what's up here.
They're selling these courses.
To be able to index my.
Website.
Cannot happen in React.
The same thing.
Let's do a poll.
And then.
If this is not here.
We will do another one.
Okay.
60%.
Which is not great.
For the people who understand this.
There's not too much left after this.
## [49:00]
I will take questions after this.
Let me see if there's anything else I wanted to teach today.
I want to teach a little about next 13.
If you already understand this.
I wasn't going to teach much.
I was just going to tell you that next 13 was introduced recently.
And next 13 is.
You should read this blog.
And it's not recently it's been six to eight months now.
But a lot of projects are not yet migrated to next 13.
If you go to cal.com you will see it hasn't yet migrated.
If you go to cal.com's apps.
today. I want to teach a little about Next13. If you already understand this, I wasn't going to teach much. I was just going to tell you that Next13 was introduced recently, and Next13 is, you should read this blog, and it's not recently, it's been six, eight months now, but a lot of projects are not yet migrated to Next13. If you go to cal.com, you will see it hasn't yet migrated. If you go to cal.com's apps, web, which is the final website, this is a Nextjs application. You will see pages here, and you will see all the pages that these guys have, for example, slash 404, slash teams, slash, if you go to cal.com, slash
## [49:30]
teams, whatever you see here, you don't see anything here, but I'm sure there's either some route or this is a protected route. But all these routes are what gets finally rendered on the cal.com website. And Next13 introduced a new way to do routing, which is not this pages router, but something else. You can read over it here. Most projects don't use it, which is why you don't use it. This is another slide that you can go through. But more or less, the thing after this was, move the code selling app to Nextjs. I've sort of done that. A lot of pages haven't been moved. You should move them as well. Use Next for both front end and back end, which means move the back end code also here to API slash whatever. That is the other assignment. So copy all the code from Express.
## [50:00]
expose a bunch of routes here and expose all the things. Have JWT, Mongoose, all these things here. These things all run on the server so you can have them. Use cookies for authentication versus local storage. Because as I told you, you can't yet do server side authentication on the first render because we're using local storage to store the token. You can slash will be able to do it if you're using cookies. Make sure all the pages are getting data on the server side so the initial flash that you're seeing on the website doesn't happen. This flash. And yes, you will face issues when you try to move this app bar thingy. You'll have to do some code duplication. Feel free to do it. Just wanted to leave these prompts as an assignment. I will also release an offline video in two, three days. I will explain this if you want to wait for it.
## [50:30]
If you can. Else, I would urge you to, I think you have enough skills at this point, especially if you're in the 60% to build something like this yourself. I urge you to already do it. It shouldn't take too long. A base starter project is already here. And unless you write, you won't learn. So I would highly urge you to go here and start filling all the, where is it? Start filling all the API routes. Start bringing in other components and so on and so forth. If you understood, feel free to proceed. I think after this, I'm just going to recap a bunch of things for people who did not understand. Let me do a recap of my own and then look at doubts. So full recap of the class. What did we learn today? We learned about this thing called Next.js, which is a library.
## [51:00]
Next.js, which is a library that was introduced by a company called Vercel.
## [51:30]
Next.js, which is a library that was introduced by a company called Vercel.
Next.js, which is a library that was introduced by a company called Vercel.
Next.js, which is a library that was introduced by a company called Vercel.
Next.js, which is a library that was introduced by a company called Vercel.
Next.js, which is a library that was introduced by a company called Vercel.
Next.js, which is a library that was introduced by a company called Vercel.
Next.js, which is a library that was introduced by a company called Vercel.
Next.js, which is a library that was introduced by a company called Vercel.
Next.js, which is a library that was introduced by a company called Vercel.
Next.js, which is a library that was introduced by a company called Vercel.
## [52:00]
On top of React, which means if you have an existing React project, you can very easily
move it to Next.js.
The only thing you have to do is move the routes out of the React DOM router into pages in the
Next.js app.
Next.js app.
That is the only thing I did.
What is happening under the hood is a bunch of new things.
But as a developer, if you want to move project from here to here, and you don't worry about
## [52:30]
hydration, you don't worry about the waterfalling problem, then this is good to go.
Your website will still work.
The question is, what was the benefit?
Why did we do it?
The benefit was, you want whatever React that you've written, when you ask for the code
on a specific route, for example, /signup, it returns you along with all the React code
that was present in the pure React project, it returns you some HTML.
So your page is pre-hydrated.
It has some text there, which is default text.
If there are courses, it already has the course cards there present by default.
## [53:00]
So that whenever a search engine like Google scrapes through the internet and reaches my
website /courses, it doesn't get back an empty HTML file with a script tag.
It actually gets back a page that looks something like this, which has a bunch of courses, has
the titles, they are injected in the HTML file.
That is the high level code of using Nextchase.
Client, side, ending.
How do we do this?
In our application, the most important route that I have built now is the difference between
## [53:30]
the slash course route.
Sorry, the slash courses route, which is this route.
And the slash course is SSR route, which is this route.
If I open them side by side, let's look at the difference.
Let me refresh both of them.
Again, now, you might argue that you have artificially introduced a delay here.
I would say, yes, you are right.
I'm deliberately making this slow or like simulating the server is slow.
But if you refresh, empty page comes, then everything else comes.
Refresh, whole thing comes.
At least for this part, this code comes in the HTML itself.
## [54:00]
This is the benefit.
Programmatically, what is the difference?
If you go to slash courses, it is simple, very similar to what you've done until now.
Let's just remove the timeout.
What does it do?
An empty array is defined at the top.
You can also define like a loading variable here.
Cons loading, set loading equal to use state true.
Then you can call, after the response comes back, you can call set loading as false.
And then here you can be like, if loading, then return like a spinner.
Some goal spinner.
So you could do this and you might argue, that is good enough.
## [54:30]
Now, if the user comes here, they will first see a spinner until the backend request succeeds.
As soon as the backend request succeeds, they will see this.
I would be like, yes, from a UX perspective, that's great.
User is not seeing an empty page, they are seeing a loader.
But still doesn't solve the problem of Google trying to scrape them as a SEO engine.
It still returns an empty HTML or like an empty page or like a loader page to Google.
Google does not understand this is a full stack course page.
So for that, the question was, how do we fix this?
Recapping this part, let's remove the loading bit.
We call init inside a use effect.
Since this is inside a use effect, even though we are using next.js,
this init will get called on the client.
## [55:00]
As I said, all effects, all state variables are ignored by the server side rendering engine.
It does not care.
Just cares about the default value.
Doesn't care about what's happening inside an init.
This logic will never run on the server, always run on the client.
So if I go to the client now, on the left, what happens?
Init gets called, we send the backend request.
After the backend request succeeds, which is this slash courses request, do we set the variable?
Then we render them one by one here.
Course component is just the pretty component to make it appear.
Question is, how do you convert it to this thing on the right where these get prefilled in the indexed HTML?
So if I go to pages slash courses SSR, SSR stands for server side render.
## [55:30]
So if I just wanted to convert that slash courses endpoint to a new endpoint,
which server side renders the initial set of courses, how will it do it?
The default component that's exported here, gets courses by default from somewhere.
Question is where?
And the answer is this thing at the bottom, the get server side props,
this constant function that's exported by this file called courses SSR,
sends the backend request rather than you calling the backend request in init.
When it gets the response, that is what this function returns.
And whatever is being returned by this function gets injected to this courses component
before it's sent out to the end client in HTML.
## [56:00]
So rather than picking the default values from the state variable,
if there is a function that looks something like this, control will first reach here.
In which in our case, it sends the HTTP backend request and then it returns it.
So the only big difference that's happening between this and the other component,
courses SSR and courses is in slash courses, this is our next year server.
This is our browser.
Browser gets back the HTML.
This guy sends the request to our backend server, gets back, updates the state.
This is what happens in slash courses.
What is happening in slash courses SSR?
This is our next year server.
## [56:30]
This is our browser.
Browser sends the request.
Next.js sends the request to our backend server,
which in this case is running on the same machine because we're using next.js as the backend engine.
If we use express, if there's another EC2 instance, that works as well.
This can send the request, get back the response.
Only after the response comes back, will it hydrate the courses?
And the hydrated courses will come here.
So the end user will see a bunch of courses by default.
Alright.
Let's do another poll and then we will take questions.
Lol.
Everyone understands.
Why did I leave the class early if everyone understands?
Okay.
## [57:00]
So what I can do next is maybe discuss next 13.
Because it seems like 90% already understand everything.
So let me discuss next 13 a little.
Then I will take doubts.
But if 90% already understand, then we can just proceed.
I apologize to the few people who left.
I will just post this early as well.
And people can come back to this part.
So if you left during the live session, this is the point where you can come back.
So last year, I was talking about this a while back.
Okay, Vercel is sort of a behemoth of a company.
If you look at how much money they've raised, it's a lot.
Because they're solving the real problem.
$313 million.
This would be a good company to contribute to.
## [57:30]
Next.js code is all open.
Vercel also has a bunch of other libraries that you can look at.
Extremely specific, deep knowledge of a lot of things.
Because this is not just using next.js.
This is writing the code of next.js, which is a behemoth in itself.
But all the courses are also open source.
Last year, they introduced this thing called next 13.
So what they keep on doing is over time over years is improving next.js.
This is why I was saying that next.js moves very faster, much faster than react.
And hence, next, I feel eventually become the standard.
Because react might become legacy.
By legacy, I mean, of course, next will always depend on react.
But the speed of development is not as high as Vercel.
## [58:00]
Because Vercel has a lot of incentive to move everyone to next.
If everyone moves to next, they have their few businesses through which they can make money.
Last year, they introduced next 13.
This is what someone was talking about today.
Why aren't we learning this?
We can learn this.
College don't use this.
But you will see here a bunch of big differences that came from the early version of next to
this.
This was a very big release.
And one of the big difference was the directory structure.
Until now, we are using the packages, sorry, the pages router.
This means based on what files you put here is what gets rendered here.
They said remove this.
We will reduce a new router.
So they have a new sort of router that looks something like this.
## [58:30]
Okay.
The app directory makes it easy to layout complex.
What does it look like?
I think I could totally be wrong.
Just read through this.
Let me just go here.
So if you should go basically, if you understand next enough, after you've created the project,
you should definitely go here and look at the new react 13 documentation.
I was reading this this morning.
Frankly, neither have I used this nor do most open source projects yet use this.
Eventually, slowly people are moving to next 13.
But even for me this morning, this was like a new thing I learned.
How does next 13 work?
So let me just share this quickly.
Defining routes is slightly different now.
There is a new routing system, which looks something like this.
I think there is a top level app and anything you put inside it is a route.
## [59:00]
So inside of the apps folder, if you have a dashboard folder, inside of the settings folder,
there if you put, let's say a page.js file.
So page.js is what will appear in the final thing.
Hopefully that's clear.
If I go to /app on a website on react 13, whatever is present in /app/page.js gets rendered.
Similarly, if I go to /dashboard, whatever is present in /app/dashboard gets rendered and so forth.
This is how routing is different in react 13.
A bunch of other things that I introduced was I was going through this this morning.
Like along with the page.js, you can find a few files like loader.js.
What should happen when the backend request, for example, this server side hydration that happens,
## [59:30]
we get some data back from the server.
Maybe somehow can we show a loader.
So for some other reason, there is a loader.js file here right next to page.js that you can put.
That does all the loading.
When the page hasn't yet loaded, what should appear for the user, so on and so forth.
So I went through all of this this morning.
Isn't too difficult.
But maybe after point.
And they also sort of handle these common use cases of internationalization.
If you want to change language on the website, you can do it very easily using next 13.
So this is good to read.
Won't help you on open source project yet.
Will help you if you're creating your own project because they've made a lot of things very clean.
So you can read through this.
If you create a full next 13 application.
## [60:00]
Great thing to put on your resume.
I've created a full stack.
End-to-end application in next.js 13 with the latest router.
Good to impress people.
Also, it might most probably will happen to all the projects open source or otherwise.
Eventually move to next 13.
So there will be a huge push or a very big project to move everything from this pages router to
the new router.
Use all the constructs that they've provided here.
So if you're already comfortable with this, you can pick those big issues and start solving them.
I would urge you.
First, though, get comfortable with next.js, which means I think the best way to do that
might be this.
You go through the assignment, create the assignment, which is I've already created the react code.
I think by this point you'll understand this website variable.
The code for the week 10 website, which is the course selling application.
## [60:30]
Front-end, back-end, MongoDB, everything.
Not very complicated.
This is written in JavaScript, but I would urge you to create this in TypeScript.
When you're initializing a new next.js repository, the way to do that is create this
NPX create next app at the latest.
So I would urge you to create a fresh next.js application and then start moving the week 10 here
one by one, component by component, front-end and back-end.
That might be the best way for you to learn.
Both of the things that you've learned until now, which are writing components.
But more importantly, moving from JavaScript to TypeScript, because the week 10 project
on GitHub is in JavaScript.
And secondly, all the next.js constructs, writing the back-end next.js, writing the front-end
## [61:00]
next.js, so on and so forth.
Only thing to keep in mind is, whenever you create this, select TypeScript, yes, ES link,
whatever you want.
You've not learned this yet, so maybe no.
Tailwind, no, unless you want to do styling in Tailwind.
This thing, yes.
But here, it will say, do you want to use AppRouter?
So AppRouter is what was introduced, the new routing framework that was introduced
in Next 13.
Here, select No.
If you want to use this routing, the Pages Router.
If you want to do the Next 13 thing, feel free to press Yes here and understand how routing
happens there.
And that's even cooler.
But again, as I said, a lot of open-source projects yet only use the old router.
Select No here.
And this, you can select as either, just changes your imports a little, and it will create
your project.
Once this empty project is created, I would then urge you to copy over components, write
## [61:30]
the back-end again and try the whole thing.
That will be the assignment.
A lot of learning might happen here.
If you have not caught up until now, feel free to write code yourself.
Don't copy-paste me.
Try to write the whole thing, so on and so forth.
That's enough motivation.
Let's open chat for doubts.
All right.
Let's see.
We can only have one file in Express.
And you can write all the routes in that file.
Correct?
But in NextJS, instead of using GetPost to write all of the routes, NextJS uses folders
to create them.
Isn't this ugly?
I do agree, this is ugly.
A lot of people complain about this.
I think, and I could totally be wrong here.
Okay, this has changed in Next 13.
But yes, I do agree, this is ugly.
Can we create a single file and describe?
Unfortunately.
## [62:00]
So if you're using this router, the Pages router, then they're definitely not.
This is the way to do routing in NextJS period.
99.9%.
Now, I could be wrong.
Maybe there's some specific library that fixes the problem.
But the Pages router was, unfortunately, written this way.
A lot of people don't hate this as well.
They're like, and this is fine.
But yes, I agree.
In Express, you can write all the logic in a single file here.
Still confused if the Next hydrates before each new client request?
Or does it hydrates before each client request?
Or does it hydrate?
It does not.
So that's the thing, right?
If you go to Courses.tsx, if you look at, sorry, Courses.sr.
Eventually, this will be different for every user.
Every user will have their own set of Courses.
## [62:30]
Which is why it cannot cache this response.
Every user will have its own response.
So it has to run all of this logic again and again.
You can add separate sort of caching here.
You put a cache layer before the GET.
And your server-side render has some caching, extra caching in Redis, in-memory, wherever.
But if you don't have that, then for every user, a different request is going out.
And you will, in the assignment, somehow get the user's cookie here.
Every user has a different cookie.
Which means, for every user, a request goes out from the backend.
Which might also feel so ugly, right?
Your NextJS server will be so heavily loaded.
What if 10,000 people come at the same time?
Earlier, there were 10,000 requests to serve HTML, CSS, JavaScript.
You would just send that.
It was the end user's job to send the, let's say, /courses call.
## [63:00]
Now, your NextJS backend will have to send 10,000 backend calls.
And that is true.
Which is why NextJS also, always you should use something like Vercel or deploy your own
network of computers.
Because now your backend server is doing a bunch of things.
It's no longer just sending back HTML, CSS, JavaScript.
But this is the way NextJS is sending it.
This is how it happens.
Rehydration happens every time separately for every user.
Good question.
When does 4 to 9 occur?
4 to 9 is too many requests.
Like, if you have a rate limit on a website, then if you say, okay, this, a user should only
be allowed to send 10 requests a second.
If you send 11 requests, then you should return, ideally.
If it's a good server, the developers over there will write the logic.
## [63:30]
The status code 4 to 9.
So you're front-end to understand how you're sending too many requests.
Too many requests roundtips happen in rendering the landing page.
So 4 to 29 happens when you're sending too many requests to a server.
Usually happens when you try to treat out a server.
When you're trying to break down a server.
Sending 5,000 requests in a for loop, you will get a 4 to 9 to a server.
Again, it's just back-end code that some people have written.
So if the developers in that company are smart and good and follow status codes, then they
would have written some code like if user.request count whatever is greater than some big number,
then if rest.send status 4 to 9, not JSON, too many requests and so forth.
## [64:00]
If they haven't written 4 to 3, whatever.
Ideally 4 to 9 is to be used for this.
How many roundtrips are okay, tolerable, because it's not decent?
So, good question.
Doesn't really matter.
This website is running on the internet right now.
If you go to /courses, it's not too bad.
It's like bearable.
And if you put a loader here, it's pretty bearable.
So, it's not like React is bad, or all these roundtrips and water falling is a bad thing.
It's a bad pattern.
For an end user, it doesn't matter.
This is why thousands of websites will react and not Next.js.
Next.js solves the problem.
If you want to use it, use it.
If not, fine.
But this is the problem that they tend to solve or aim to solve.
What is hydration?
So technically, hydration means something else than the context I'm using it.
## [64:30]
What I mean by hydration is just rendering, more specifically the initial render.
When the request went back to the server, rather than returning an empty, something that looks
something like this, rather than the server returning this, it does an initial render on
the server itself and returns all of that.
That is what the context that I'm using hydration in.
Hydration actually means something else.
What I mean here is with the first render.
Basically, we're doing self-site rendering for web scraping.
But this aren't we depreciating UX.
So UX is also better, right?
I mean, one could argue UX is better.
Everyone has different opinions here.
## [65:00]
But rather than a loader coming and data coming back, isn't it better?
Okay.
Everything comes back together.
Secondly, this is my browser.
I'm in India.
Let's see the servers in the US.
I first send a request.
Let me share my iPad.
I'm in India.
Front-end servers in the US.
Back-end servers in the US.
I send a request.
Get back HTML.
This is how things happen in React.
I send a back-end request.
It returns me data.
I then put it here, render it, whatever, so on and so forth.
So there's two round tricks to the US here.
Versus, if it is the next application, what will happen?
## [65:30]
Single request to the front-end.
If you have done the right things, your Next.js server has the back-end running, has the front-end running.
And let's say it's very close to the MongoDB server.
Somehow.
You could say, yeah, Akhirat, I will make the back-end also very close to the MongoDB.
I would say, yes, you are right.
But the back-end and front-end, you can run on the same machine literally.
So here, front-end request went.
Next was like, okay, back-end give me the user details.
If the DB is very close, the total time here will be much lesser than the total time between two round trips.
Even if Mongo and back-end are closer, and here, Mongo and the complete server are very close.
Still, this second round trip versus request going from here to the same server is much lesser.
## [66:00]
So there is another benefit of other than web scraping, the back-end request happens very quickly.
More question.
For the assignment, where do you have to deploy?
You should deploy.
Or feel free to deploy on Vercel.
You don't have to use AWS.
You can use AWS.
Whatever the last week would apply, which is like npm run build, npm run start, or pm2 start, that command.
It'll just run it.
So you can use AWS.
AWS will only be a single machine if you deploy it on Vercel.
It'll reasonably distribute it to your front-end and back-end, both the things.
So ideally, you'd want to use Vercel.
Okay.
So next, basically, we get a static HTML CSS JavaScript file.
And when we do a state update, React happens.
Exactly true, sir.
That's the best definition.
The initial static HTML CSS we get, we also get the React part.
## [66:30]
And all future state updates happen on the client.
And if I use Next as an API, how different is it from using Express in terms of deployment?
So the good thing about deployment, specifically the thing that you're asking, is you don't need to deploy both of them separately.
Simply, you can deploy on Vercel.
Simply, you can deploy on AWS.
A single command, a single port, everything is running.
Here, if you look at it, the front-end and back-end are both running on the same port.
So localhost:3000/coresssr is running the front-end, slash API, slash admin, slash code is running the back-end.
So the front-end and máquina are both running on the same port.
Which means you don't even need Nginx.
You can use Nginx for reverse proxy.
But you don't have multiple processes.
You have the same process.
## [67:00]
You can use Vercel for both front-end and back-end.
And unless you have a lot of load on the website, it will host there forever for free.
Can't render client components which have hooks on the server side?
Yes.
Do we have to use a provider using useClient to serve it?
So useClient is slightly different.
Maybe let me explain that real quick.
That's a good question.
UseClient as a concept came in React 13.
Before React 13, what would happen is, so what if, let's say theoretically, you needed access to local storage here for whatever reason.
You wanted to do here itself, const x equal to local storage dot yet item.
## [67:30]
Something.
Something.
Not inside the useEffect.
Inside the top level.
For whatever reason.
If I save this and I try to go to slash courses end point now.
Courses window dot local storage.
I would have expected to complain.
Let's see.
What else can we do?
Document.
Get element by ID.
Something.
Somewhere here.
This is not the right example.
Unfortunately.
Sorry.
I'm trying to think of a good example here.
Where had I seen this before?
Sorry.
Give me one minute.
## [68:00]
If I'm not able to.
Private answer.
I'll explain this later.
I forgot.
I forgot.
So the question that you asked was.
The most specific thing that I saw was.
Where should you use client?
Let me just actually explain this next 13 concept.
And how this used to happen in the pre-next 13 days.
Sorry.
Pre-next 13 days.
So the question was a good question.
Which was.
Where do you use this thing called use client?
And the answer is.
Next 13 sort of introduced this.
How do you use this?
How do you use this?
How do you use this?
How do you use this?
So the question was a good question.
## [68:30]
Which was.
Where do you use this thing called use client?
The answer is.
Next 13 sort of introduced this high level concept of.
Client side components versus server side components.
So until now.
What would happen was.
Whatever you had here in pages.
And whatever transitive components you had here.
You would initially enter them on the server.
And then.
They would go to the client.
Now.
What if one of these components.
The example that I was trying to show was.
One of these components.
Use some construct like local storage.
That's not present.
On the server.
## [69:00]
The next.js server does not understand local storage.
It is a browser concept as I told you before.
We were seeing this.
Complain when we went.
If you go to.
Coursessssr.tsx.
And if I uncomment this line.
It was complaining.
That local storage does not exist.
Because this logic runs on the server.
I was hoping.
If I run this here.
It complains similarly.
Assume that it complains similarly.
There are some.
I have seen this myself.
There are cases where.
Sometimes you have written.
Accessed something here.
Like window dot.
Document dot get event by id.
Or something you have accessed.
That is not present on the server.
In those cases.
You can mark certain components.
To be client only.
Which means.
## [69:30]
This one.
Don't render on the server.
Even the initial render.
Send it to the client.
And the client will render it themselves.
In the.
Pre-react 13 days.
I think it used to happen.
Using this thing called.
Lazy importing.
Import component.
Next.
Next.
Next.
Client.
Component.
Lender.
Before.
Next.
13.
Never mind.
I will come to this.
We will explain this.
In the.
Offline video.
But my point I wanted to explain was.
There is a.
Stark difference between two things.
Which is.
Server side components.
## [70:00]
And.
In the.
Client side.
Components.
There might be cases.
Which I am not able to find one right now.
In which you want a certain component.
To purely be rendered on the client.
This is your high level react component.
Let's say this react component.
Imports another react component.
And you want to buy this one.
Don't.
Do the initial render on the server.
Send it as it as an empty component.
And the client should render it.
In the pre.
Next 13 days.
The way to do that was.
I think.
When you import.
This other component.
In the original file.
You import it.
Either using lazy or some other construct.
When you are importing the file.
You import it with some function.
I forgot what this was.
Most probably it was lazy.
Could be wrong.
## [70:30]
In next 13.
It is simply.
Whenever you are defining a component file.
Let's say.
Sign up.
Dot JSX.
Or course.
Dot JSX.
At the very top.
If you write.
Use Client.
That would mean.
This component.
Would purely be rendered on the client.
Even if you are using next JS.
Which means.
If.
If.
If.
If.
If.
There is a high level page.
Let's say.
Course.
Which imports.
Sign up.
And renders it.
If.
At the very top of this file.
You write.
## [71:00]
Use Client.
And the browser.
Sends the request to the server.
The server will.
Server side render this one.
It will not server side render this one.
The server side render.
The rendering.
Even the initial render for this one.
Will happen on the client.
This is the way to do it in next 13.
And there is a way to do it in next.
Before next 13 as well.
And the use case for this was.
There are some components.
That.
At the initial render itself.
Require some browser constructs.
So those you definitely need to.
Backend will begin to complain.
Okay.
Ha.
This is not.
I don't understand local storage.
Something like that.
Cool.
Very long-wheeled answer to that question.
Let me take a screenshot.
So I can explain this later as well.
If next can do backend.
Then why do monodepot?
## [71:30]
Because backend isn't the only thing.
Right?
As I said.
There is backend.
There is UI.
There is store.
There is incal.com.
There is email.
There are a bunch of small small small small modules.
Your frontend and backend.
The final frontend and backend can be here.
In the next.js app.
Or next.js component.
Or package.
But this can use a bunch of small small packages.
For example.
You could have a next app.
You could have a react app.
And both of them would like to use the same component.
So you should define them in a separate package.
So just because you can do backend and frontend together.
Does not mean you still need monodepos.
You still need to.
They are still useful for maintaining separate packages.
Difference between next.js and angular.
## [72:00]
I don't think I can answer that very well.
But in terms of what is being used in the industry.
I think it is react.
You ask here.
Why are many enterprises using angular still.
I have no idea.
But I mean Google will use angular.
Because they created angular.
But other than Google.
If a company is using it.
It's mostly because that's what they started with.
And it's very hard to move to react.
But everywhere I've seen.
No one uses react.
View still companies use.
But like angular.
I haven't seen as much already.
Provided we need some components on the client.
But mostly SSR.
Can't we process data within the same file.
Like Mongoose.
And everything.
And then send.
And have the same as API for the request.
Provided we need some components on the client side.
For SSR.
To process data within the same file.
## [72:30]
Like Mongoose.
And everything.
And then send.
And have the same API further.
So I think.
From what I'm understanding from your question is.
The question is.
If server side rendering.
Is only needed for.
Some data.
For example on the courses page.
It is needed for.
What's on the app bar.
Your name.
And maybe the courses.
And maybe it's not needed for.
The chat bar here.
Let's say there's a chat here.
And you don't need server side rendering for it.
So from what I'm understanding.
Your question is.
Can't we do this bit in SSR.
But this should send all the back end requests.
From the client.
And the answer to that question.
A lot of back end requests.
Still happen on the client.
For example.
My course selling website.
## [73:00]
Is an XJS application.
But if you go to it.
A few things are.
Hydrated from the back end.
If it works.
Will we go to it.
Need to complain to these guys.
Worst time for it to stop running.
So when you go to this website.
When it will be up.
If you're watching this video on this website.
If you open it in a new tab.
And click on inspect.
Click on network.
And refresh.
You will see a few back end requests.
That go to.
Harkirath API.classx.co.in.
Which means.
There are future requests.
That happen on the client as well.
## [73:30]
Not everything you need to do.
During the server side render.
Finally it opened.
As you can see.
A few requests are going out.
From the client as well.
Not everything is going out.
From the back end.
But a bunch of.
Who is this user request.
App bar.
Whatever is stored here.
Happens from the back end itself.
Not everything needs to happen on the back end.
Already.
Chat.
Why cookies and not using headers.
For sending tokens.
Also.
Will the back end be done separately.
Like in nest.
Express.
Or next API.
So first question.
Why cookies?
And the answer is.
We are not using cookies right now.
If you go to.
Week10.100xdevs.com.
The token is stored in local storage.
## [74:00]
Application.
Local storage.
This is my token.
Which means.
If I want to send a request to the back end.
I will have to send.
A fetch request.
Whenever I send the fetch request.
I have to add the token to the header.
The first request that goes out to the server.
This one right here.
This.
Week10.100xdevs.com.
The one that gets back the HTML.
Will not have that header.
The future back end requests.
I can put the header.
JWT.
Whatever.
This authorization header.
I can put in back end requests.
But the first request.
That I just simply hit from the browser.
Will never have explicit.
Headers.
I cannot put an explicit header here.
Cookies however.
Go out with every request.
If you set a cookie on a specific domain.
## [74:30]
Instead of.
Using headers for authentication.
Every time.
Even if I go to.
Week10.100xdevs.com.
Here in the browser.
The cookie will be sent along.
Which is cool.
Because now.
I will have access to the cookie.
Here.
In Courses SSR.
Here I can somehow extract the cookie.
How there will be a way.
That is what you need to figure out.
For the assignment.
You can extract the cookie here.
And then.
Forward this cookie.
To the back end.
So that is why.
You need to have.
Cookie based authentication.
When it comes to.
If you want.
All the back end calls.
Especially authenticated back end calls.
To happen here.
In the back end.
In the front end ideally.
## [75:00]
In the server side.
Ending engine.
If you have that token stored.
In local storage.
You will have to wait.
For the client bundle.
To come back.
And then this client.
Is what will send.
The back end request.
Which will.
Send the authorization header along.
Which is in this case.
This thing right here.
Because this is not present in the server.
This is only present in the browser.
And the browser.
In the fetch request.
In the fetch request.
It can send it.
In this first browser request.
It cannot send it.
Which is why.
You need cookies.
You have a few more questions in there.
Will the back end part.
Be done separately.
For the assignment.
It needs to be done in next itself.
So you should have.
## [75:30]
All the routes.
You should move all the routes.
Here.
To API admin.
Here.
And what was the third question.
Oh I guess the only question.
Okay.
Do all the pages need SSR.
Ideally.
Not every page needs SSR.
Which is why.
This whole courses hydration.
That you were doing.
This thing right here.
You don't really need to worry about this.
Page probably needs to be indexed by Google.
But after you log in.
And let's say if you're on this website.
And watching a video.
That page doesn't need to be SSR.
Because Google doesn't need to.
Wait.
Index it.
And Google will not be able to reach that page anyways.
Because Google does not have a cookie.
That has access to a course on this website.
So Google can only hit the public pages.
Which is this page.
This page.
## [76:00]
So these pages.
Are good to be SSR.
The first.
Is the curriculum worth saying the code is something working.
Alright.
Thank you.
Does Next help with inference.
Oh I think I already answered this.
Cool cool.
Any more questions guys.
Pause.
Repeat the cookie part please.
Sure.
It's probably a difficult bit.
Especially if you have to implement it yourself.
Next week.
iPad.
This is my browser.
Forget our application has a back end.
It's a pure front end application.
A blogging website.
A portfolio website.
Some website doesn't have a back end.
If I go to that website.
It's a blog.herkirath.com
I hit a server.
I get back some HTML.
That gets put here.
## [76:30]
There is no back end right now.
This request that goes to blog.herkirath.com
Sends a few headers by default.
I cannot explicitly tell it.
Okay bro.
When you are going here.
Please check the local storage.
Take the token from there.
And then put it in this request.
And send it with the initial request.
The first request that goes out to a front end.
Is controlled purely by the browser.
Which is the first request that goes out to a front end.
It's controlled purely by the browser.
Which is the first request that goes to a front end.
That goes out to a front end.
Is controlled purely by the browser.
Which means the headers that go in there.
Are also the headers that the browser controls.
And hence.
If let's say you go to weekten.hundex.com
The first request that goes out.
## [77:00]
If you look at the headers.
I can't change these headers.
Whatever are these headers.
Are these headers.
Browsers puts them there.
Cookie is one such header.
That if cookie is set.
For a certain domain name.
The browser will by default.
Send it.
With the request.
As you can see cookie.
This is going out with the request.
I haven't explicitly set a cookie.
Which contains.
This token right here.
But if I do that.
And the way to do that.
Is on the back end.
Another way to set the token.
If you set the token.
When you set the token.
The browser will itself by default.
Send that cookie.
When you go to weekten.hundex.com
It will never send that by default.
## [77:30]
By going to your local storage.
And finding this token.
That is why.
You need to set the cookie.
Or use cookie for authentication.
Because now.
If you go.
The first request that goes out.
To the next.js server.
Now this is not the next.js app.
But when you deploy the next.js app.
The first request that goes out.
Has the cookie.
So you will have access to the cookie here.
And then using this cookie.
Somehow.
Like there will be a context variable here.
And then.
Add the cookie.
Since you have the cookie.
When you are forwarding the back end request.
You can send that as a header.
Or.
You can just.
Somehow actually call.
This API route that next.js is running.
With the cookie.
Like the cookie will be propagated there.
## [78:00]
Slash.
API slash admin slash courses.
And this response will now be.
The user specific response.
Which is why.
This will have this user's courses.
Which you can then put there.
So that is why.
You need to have cookies.
You will be fine without cookies.
The only problem will be.
You cannot server side render.
User specific things.
Here.
Most of the time.
I get course errors.
Are connecting front end to back end.
And it's.
Not agreed on course policies.
So.
The good thing is.
If you use next.
You won't.
Both front end and back end.
Are running on the same port.
On the same website.
So you won't get a course error.
## [78:30]
For sure.
If you are using next.
For both front end and back end.
In your express server.
If you are using express.
Or you have to find some.
Specific origins here.
And the.
Front end that you are accessing from.
Doesn't have it.
Or.
You are on a.
HTTPS front end.
And your back end is on HTTP back end.
Then also you get a course error.
So much of these random.
Cases in which you get it.
This repository has course.
Completely sorted.
So you can.
Go to this week 10 repository.
And look at what we are doing here.
The same thing you can do in the opposite.
React code of any page.
Is injected into index.html.
By dist folder.
Contents like solution.js.
How.
Is it.
Converted to default.
## [79:00]
React code of any page.
End.
And any solution.js.
Codes.
Could you ask that question against Neha.
Cookie ho gya.
Vercel has thin back end.
What do you mean thin back end.
All components in next 13.
Must have used client at the top of file.
Otherwise you will get it.
All components should have used client.
The components that.
Are server side components.
Also need to have used client.
I mean that might be two.
I only read this this morning.
So you might be right on that.
But let's see.
Routing.
Endering.
Server components.
Somewhere here I read this this morning.
The ones that don't have used client at the very top.
## [79:30]
Are by default.
Sir site ended.
Maybe that's wrong.
Can you give an overview on the conversion.
And types of files in next.js.
As there are brackets.
Oh okay.
It's very simple.
It's basically.
If you want something to be accessible at.
Local.
Or whatever.
Course.
One.
This is the dynamic thing.
We haven't discussed.
Then you just have to create.
In the pages.
Create a folder called courses.
In courses.
Create the file called.
Whatever.
Course.
Id.
In square.
What this means is.
This course id.
Can be dynamic.
Which means.
Slash courses.
## [80:00]
Slash one.
Slash two.
We'll all go to this page.
And here.
Whatever function you've defined at the default.
You can use some hook here.
Use params or something like that.
From next.
Course id.
Or maybe something like that.
Or maybe something like this.
And you'll get access to course id.
And then you can do things for this course id.
That's the.
One of the most used.
Dynamic route.
And there are a bunch of others.
I think the one that you're asking is this one.
This I also saw this morning.
I don't know what this does.
There's another one.
That looks something like this.
I also saw this this morning.
I haven't used this in the past.
So do Google what this does.
I have no idea what this does.
This one does dynamic routing.
This I saw in the morning.
I don't know what this does.
But it would be good to Google and understand.
## [80:30]
Maybe you won't teach me.
A generic question not related to today's class.
I've done Angular way in the past.
And both support TypeScript.
Every JavaScript project supports TypeScript.
I don't have the best answer to this difference.
I don't know the technical differences between the two.
I have used Angular only once.
And my experience.
This is not just a basic thing.
The syntax was very weird for me.
It does not mean anything.
It could be a good project.
And it's not used in the industry for sure.
By industry I mean the projects that I kind of look at.
Never have I seen Angular being used anywhere.
I've still seen Vue.js being used.
But React and XS slowly are becoming market leaders completely.
I'm sure there's some stats somewhere.
## [81:00]
Angular is the least used front-end framework.
Why now I don't know that.
That's just developers sort of.
Bing developers and choosing one.
Can I run NexJS project without any server?
You can run NexJS project without any server.
So you don't need to run backend.
But you will always need to run a server.
Because there's server side rendering happening.
Which means there's always a server running.
That is the reason you can't really distribute NexJS applications via.
Traditional CDNs.
Okay let me.
Too many words together.
In React finally you get a bundle of HTML, JS, CSS file.
Traditionally what was called a CDN.
Content Delivery Network was.
A bunch of machines that you can put content in.
## [81:30]
These files are content.
HTML, CSS, JavaScript, image files, videos are all content.
You can distribute them via CDNs.
Next.
Does something called server side rendering by default.
Which means there's a server that always need to run a port.
Which will render.
Do something which will be different for every user.
And return it.
And hence.
Question again.
You can never run NexJS without a server.
You always need an HTTP server running.
And it's not a dumb HTTP server like CDNs.
CDNs also run an HTTP server.
There's something running on an HTTP port.
But their goal is to just return a static file.
NexJS however.
Unless all your files are static in next.
Which won't be the case multiple times.
Needs to do some server set rendering.
Which means there's always a server running.
That your browser is hitting.
## [82:00]
Now if you use Vercel.
They sort of.
These small servers they have.
They have it all around the world.
If you deploy an app on Vercel.
It will be.
That's a small mini server.
Will be running on.
A bunch of machines around the world.
So it will sort of be distributed.
But it's not exactly a CDN.
That's being used.
That's just a recently distributed set of HTTP servers.
So navigate is made by router.push.
In next.
Or can we still.
You.
Good question.
You.
You cannot use.
Navigate.
99.9%.
Because I don't think this uses react.
Router DOM under the hood.
I could be wrong.
But I don't think you can use navigate.
I could be wrong.
What if get server-side props is too heavy to load.
## [82:30]
Then the site will stay like that forever.
So.
That is a good question.
What if.
This takes.
A really long time.
I actually don't know what happens.
If this takes a really long time.
So let's try to simulate something.
That's a good question.
Which I'm curious to know the answer for.
Course SSR.
Let's do.
This is just.
I'm sleeping for like.
Five seconds.
If you don't understand this.
Don't worry about it.
Remove this.
And let me.
Do this.
And let me do this.
So what I've done is.
Sleep for five seconds.
## [83:00]
How is this sleep for five seconds?
Is take home assignment.
But this line of code will sleep the.
Basically stop this here.
Not exactly stop this in technical terms.
The thread won't stop.
It will do other things.
But.
This will be awaited for five seconds.
Only then will the control reach here.
Let's see what happens on the front end.
If we do this.
And we go to the.
Slash courses SSR.
End point.
One.
Two.
Three.
Four.
Five.
Yeah.
Just keep loading until.
It finally proceeds.
So yeah.
That's what happens.
So that's the good part.
There is no need of a loader.
All the data is hydrated.
Before it reaches your front end.
But there might be.
## [83:30]
Few things you don't want.
To be server-side standard.
For example.
You might say.
Even though mine is an XJS application.
I'm fine with this going.
To the back end.
And coming back.
And then in that case you'll have a loader.
But.
The initial.
Oh.
Another case might be okay.
I only load five courses initially.
And then as the user scrolls down.
We fetch more courses.
That is a good question.
This is something I was reading this morning.
Okay.
What if you have a client-side component.
And then is there a way to pass props.
From the client-side component.
To the server-side components.
Apparently there is in X13.
I was reading this this morning.
Somewhere here.
But.
It is a little too advanced.
Even for me.
And maybe it's used somewhere.
## [84:00]
Maybe it's not used in most places.
But yes.
Next 13 did introduce such a concept.
Which I was reading this morning.
You should dive deeper.
And then tell me what it is.
You should dive deeper.
And then tell me what it is.
You should dive deeper.
And then tell me what it is.
You should dive deeper.
And then tell me what it is.
If we are doing server-side rendering.
It doesn't have window access.
That is right.
How do we make it look perfect.
On the screen size.
Responsive in general.
That is a good question.
It doesn't know the window size.
That is true.
How you make it.
Responsive is.
See.
It returns HTML finally.
## [84:30]
So in HTML.
You could have the right set of media queries.
If the final width is more than this.
Then do this.
If the final width is more than that.
Do that.
Something like that.
Just one second.
Yeah.
So.
Yeah.
What was I saying?
So.
So.
Just because it doesn't have access to the window width.
On the server-side render.
Doesn't mean you cannot do a responsive website.
Even when you are serving plain HTML CSS JavaScript from.
The.
A normal pre-reactive server.
There also.
How do you do responsive websites?
Through media queries.
Right?
So you can have the same type of media queries being returned.
And then when your final HTML gets rendered on the.
## [85:00]
Website.
Is where HTML figures out.
This way.
So on and so forth.
So.
If there is no main.jsx file.
Where to put recoil root?
Oh there is.
There is a main.jsx file.
Oh sorry.
I did not explain this.
There is.
There are two files here.
Underscore app.tsx.
Is that.
Top level main.jsx file.
Which is where I have put the app bar.
And the recoil root.
This is where you should put the recoil root.
Good question sir.
How questionnaire is created while creating project?
I mean this is a project manager question.
This may be helpful in interview questions.
Okay.
TDD based next project.
That's a good question.
Usually it's very feature based.
## [85:30]
I mean I can answer how it happens in my company.
It's like this we need to make.
And then the developer makes it.
And there is no layer of PMs in the middle that tell.
How to make it.
Like.
Or test driven development at all.
It's very ad hoc.
In these companies.
In big companies like Microsoft.
I am sure there is.
You know.
Test driven development.
And you know.
Defining features.
So on and so forth.
So someone from.
Those companies might be able to answer that question.
But in startups.
Nothing like this happens too much.
There's a feature requirement.
And the developer decides.
How they want to build it.
The monorepo in the name itself.
There's a single repository.
For both front and back.
And everything.
And if you're using next.
For both front and back.
## [86:00]
Everything will be the same repo.
Is it common to use wheat.
Or any other sort of.
This is the most popular one.
Wheat.
There used to be something called create.
React app.
Isn't used much.
A lot these days.
Wheat is the most popular one.
And the next has its own.
Create next app.
And so forth.
Are we moving from next.
To next completely from now.
You could say that.
It's very easy to move from next to one.
Or like react.
It's hard to move from react to next.
So if you know next.
React isn't too difficult.
So you can interchange.
But like.
So cal.com uses next.
Backpack uses react.
Because backpack is an extension.
Doesn't need.
So like different.
For use cases.
Every website uses different things.
## [86:30]
But like next is the difficult one.
If you know next.
React is very easy.
Can we supplement loader.
I think I already answered this.
Alright.
Might have to call it here guys.
Any last questions.
Can we do website query params still.
You can do query params.
You can do dynamic routes.
Dynamic routes I just showed.
Through the.
Bracket thing.
You can still pass.
Query params and get access to those.
To those on the server.
Can you make offline video.
On assignment.
Or.
With problem with a movie theming.
Okay.
I can make that.
It's not too difficult.
If you want I can make.
A video only.
Or like a project.
That you can just look at.
Simple.
## [87:00]
So how does next create its own server.
If yes where.
So it's all in this dot next folder.
Here there's a server folder.
Somewhere here.
A server runs.
Let's see.
I was trying to read through this.
This morning.
Stored.
When you're doing dev.
When you're doing.
A final production build.
And there's a server.
That runs from here.
Most probably it's somewhere here.
Let's see.
I'm not wrong.
It's an express server only.
Let it search.
Ah okay.
So.
There is express somewhere.
In a file.
Here.
In the dot next folder.
## [87:30]
Most probably.
That is where the.
HTTP server runs.
That serves everything.
Can we just do.
With 100%.
With auto.
You can do media queries.
Give the width more than this thing.
You can use.
Mooi grids.
Whatever.
Under the hood.
Use media queries.
So just with server site rendering.
It does not have access to window.
Then.
The final HTML.
When it feeds the browser.
It will have access to window.
And it will be able to do.
Whatever responsible logic you put.
I said.
All the front end components.
Any component without that.
Will be a server site rendered.
Exactly.
And to answer the question.
Why some component names.
Have square brackets around them.
## [88:00]
Because they have attributes.
Like OS ID.
If you want to extract data from the URL.
You need to log.
Yeah.
So curly braces I understand.
Which is like this thing.
That's what I do.
Most components I don't understand.
You can write react server components.
In react 2.
You can.
But next.
Yes.
It moves much faster.
It gives you different type of routing.
And just slowly became popular.
As the.
Framework to server site rendering.
You can use the react server components.
To do the same thing.
You can use.
React dom dot.
Create HTML.
I think that we saw in the beginning.
Cal.com uses.
It really depends on what you want.
For that specific use case.
So this has become the more popular.
Easy library to server site rendering.
That hides a lot of complexity.
Of it happening.
## [88:30]
All right.
Might have to call it here guys.
Thank you so much for joining.
Please.
And.
Assignment please do.
And then I'll do it as well.
Someone asked about.
Unsubscribe.tsx.
It's just like a.
Similar to main.jsx.
Which basically means.
Your final component being rendered.
This, this, this.
Before it gets rendered.
This or this.
This gets rendered.
This gets rendered.
And then your final component gets rendered.
All right.
Cool.
JS for emails.
You did not write react code.
You wrote HTML as a JavaScript code.
That's how you.
Solved that.
Problem.
So before react.
This wasn't a problem.
React introduced the problem.
## [89:00]
By later request.
Client side rendering in the browser.
Okay.
Sure.
One last question.
And then I'll call it a night.
To answer the question.
The question is.
Please explain.
What do you mean by later requests.
From browser.
And client side rendering.
Great question.
If you look.
Remember the slash courses.
SSR endpoint.
Here.
The server would fetch.
Server would do the final fetch request.
And return you all the courses.
Pre-hydrated in the HTML.
Let me command Z.
This just works as expected.
## [89:30]
All right.
So all these came pre-hydrated from the server.
Let's say you only want to.
Want 10 to come pre-hydrated.
And as the user scrolls down.
You want more to get added.
Just like Facebook feed.
Or LinkedIn feed.
In that case.
Your next.
Server can only return you HTML once.
This is a single request.
That goes out.
That gets a single response.
Which in our case.
Has all the courses.
In the.
Front end itself.
But as the user scrolls.
Let's say scroll beyond a point.
Or there was a.
Next page here.
Take me to the next page.
## [90:00]
Then you would from here.
Send a fetch request.
So back end request.
Would go from here.
To slash.
Course slash.
Page two.
Give me all the courses for page two.
Or give me more courses.
And then as the user scrolls down.
They keep getting filled here.
Reset the courses variable.
And then re-rendering is happening on the client.
And that is the difference.
The initial thing you get from a server.
If any new thing is happening.
Here on this page.
Scrolling down.
More data is coming.
All that will come through.
Traditional React.
Concepts that you've done until long.
Send a fetch request.
Get back the data.
Call a set courses.
And that would re-render the whole thing.
Alright.
Hope that answers that question.
We'll call it tonight here.
Thank you everyone.
## [90:30]
More questions.
Please ask.
And put on an offering video.
Hope that.
Helps you guys.
Alrighty.
Cool.
I'll see you guys next week.
Bye.
