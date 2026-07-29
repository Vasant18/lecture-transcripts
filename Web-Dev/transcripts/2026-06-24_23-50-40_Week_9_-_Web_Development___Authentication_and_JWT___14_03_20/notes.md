# Week 9 - Web Development | Authentication and JWT | 14/03/2026

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Thank you.
## [01:30]
Thank you.
## [02:00]
Hello, hello.
How's everyone doing?
Sorry for the delay.
Let me quickly open the slide.
So a few people are asking about the Super 30 contest.
It will mostly be a surprise.
It will also be followed by, I mean, at least for people who do want scholarships, followed
by interviews.
So you can't really prepare much for it whenever the interview does happen.
You know, it would sort of carry some weightage in the final scholarship if that's what you're
looking for.
## [02:30]
Without any further ado, just give me one second here.
Need to check one thing.
I do feel like we're going very slow in the cohort.
Oh, you guys can't hear me.
You can.
Yeah, I do feel like we're going very slow in the cohort.
It would be nice to speed things up a bit.
I think after today, we can, I mean, after today and a bunch of reactors when I think it's
a good spot to, you know, actually start building some projects.
With that, let's go to last week's slides really quickly once, which is, I think advanced
HTTP, HTTP part two, there you go.
## [03:00]
All right.
This is HTTP from last week where we covered concepts like middlewares, route-specific
middlewares, the fetch API.
This might be a little confusing to a few people, so I want to check before I proceed.
But if you did understand everything from here to here, then one nice thing to discuss
might be course, even though it's not super important right now.
It's one line of code that you can eventually add to your code base.
So we'll see if you want to discuss this now or later.
Primarily, the class is meant for authentication and two ways of doing authentication in these
merge stack applications, but also, you know, generally for like a Java application as well.
## [03:30]
That's cookies versus local storage and JWTs.
So let's get into this soon enough.
Before this, we might have to cover course, but a quick question that I have for everyone
is, at least do we understand everything until course, everything until this slide?
So what are middlewares?
What are, I mean, if I had to quickly recap what we've done until now in the last two
classes, you know, methods in HTTP, generally the HTTP protocol, and then headers, and then
body, and then query params, and then path params, and then, you know, writing
express code in actuality.
So, you know, do you guys understand this code?
Import express from express, const app equal to express, app dot listen, you know, whatever,
## [04:00]
3000, and then a bunch of, you know, routes.
So app dot post, something like this, app dot get, something like this, and then app dot
use, you know, some middleware that you've written above.
So function middleware, request next, somebody in here.
Do we understand all of this?
All of this we have covered in the last two classes.
All of this is fairly important for backend, you know, generally building backends.
This does not cover authentication, which is what we're supposed to learn today.
When I say authentication, I primarily mean, you know, sign in either via Google, which
is not something we cover today, but generally sign in via Google, sign in via OTP, or sign
## [04:30]
in via email and password, username and password, things like this.
How is that done is something we're supposed to cover today.
But before we get there, I need to make sure.
Yes, of course, I'm not sure.
Do we all understand this?
So let me do a quick poll.
This is what's covered until the last class.
Either way, we'll probably proceed.
But do you understand all of this?
Yes or no?
Things written on the right?
Okay, so that's one.
Pretty good.
92%, 90%.
Slowly dwindling down, 89%.
That's good enough.
Everyone else, you should probably, you know, then go through the classes and figure this
out and, you know, learn this on your own by looking at the videos.
With that, I'll proceed to today's topic, which is authentication.
We can come back to course.
It's an interesting sort of an interview question, generally interesting concept, but nothing
## [05:00]
we have to cover right now.
So I'm going to skip to this last slide, course, for now.
We'll come back to it whenever, you know.
Maybe, I'm sure there's a video I can find.
I can get an offline video.
I can discuss it towards the end today.
Let's get into authentication.
So let me go here and search for authentication using JWT.
That looks like the right slide to me.
So these are the slides for today.
What we're covering today is authentication.
That basically means how can you add login with Google, Facebook, things like these.
These are the specific subtopics.
We have not done React, so we'll skip through this.
But everything else that you see over here, you know, cookies versus local storage and
JWT, what are JWTs, what is, you know, whatever.
## [05:30]
JWT, the protocol, how does it work, how is it different from hashing, encryption, things
like these.
How many of us already know this?
How many of us already know the topics for today, which is how do you do authentication using
JWT via local storage or how do you do authentication using cookies?
That's a 50-50, bang 50-50 right here.
Cool.
So should be an interesting session.
With that, we'll get into it.
Authentication.
Until now, what we have understood is this.
You can write some backend code in index.js.
Something like, you know, the code that we wrote over here.
Let me just copy it.
We understood we can create a backend file like this.
And whenever I start this backend by running node index.js, I can now start to hit this
## [06:00]
backend from one of many clients, be it postman, be it, you know, CLIs using
the curl command or a browser using fetch.
Hopefully, we remember this.
We have created backends and we've been able to talk to this backend from one of three clients,
a CLI client, a browser-based client or something like postman.
The next question is, how do you create applications where there are users?
We have not really created any user-specific applications.
Even though we have tried, I don't know if you've tried to create a to-do application,
but if you do create a to-do application, you eventually will have hundreds of users who
## [06:30]
will have their own to-do's.
You will not create a to-do application for yourself.
I will not write a backend where I'm just storing my to-do's.
I will create a backend for the world where people can come, sign up to my website, sign
into my website, and then create their own set of to-do's.
So, the sign-up, sign-in functionality becomes super important for 99% of the websites.
Randomly pick a website.
Zepto, Blinkit, ChatGPT, YouTube, Gmail.
All of these websites have this concept of users.
You come to this website, you sign up, and then you use the functionality.
So, the question is, how exactly does sign-up and sign-in work?
What are the various ways of doing simple sign-up and sign-in?
Things like, you know, sign-up with email slash pass, which is usually easier.
## [07:00]
Sign-up or sign-in with magic links, which is like a new way to do it.
Sign-up with OTPs.
You put your email, you get an OTP.
You put your phone number, you get an OTP.
Or how do you do something like login with Google?
These are various ways users can come and sign-up and sign-in into your website.
To understand this is why we're learning the concept of authentication.
Specifically, we'll be going through two ways to do authentication, the more simpler
ways, which is either JWT plus local storage or cookies.
Any website that you look at is probably going to use one of these two anyways.
And in this process of learning authentication, we'll also learn a bit about headers that
we discussed in the past and how they actually become useful in a concept like authentication.
Cool.
## [07:30]
Let's go to the slides.
What is authentication?
Authentication is the process of letting users sign-up or sign-in into websites via
their username or password or using single sign-on, which is, you know, something like
a login with Google, login with Facebook, so on and so forth.
There are two approaches more than one to do this.
The first one is authentication using JWT plus local storage.
Actually, before we get into this, let's get into the most naive approach of doing this,
the simplest approach of doing this.
Let me just write some code.
Let me open my terminal here.
Let me create a new project called Bootcamp.
Let me create a folder here called, I think we're at week nine.
## [08:00]
Week nine, to-do app, which is, you know, one of the simpler apps.
Is there a better app I can think of right now?
No, not really.
All other apps would be fairly difficult, but maybe like a notes app.
Yeah, let's just do a notes app.
So, week nine, notes app.
Let's say you want to create something like Notion, where people can come and create,
you know, various set of notes.
For example, on my Notion, I have, you know, a bunch of smaller files, folders where I can
do a bunch of things.
A similar notes-like application or a medium-like application.
What would the backend look like?
So, let me open this in Cursor and let's start to write the code of this together.
I'm feeling fairly, you know, weird opening Cursor after a long time because Cloud Code
has sort of become, at least for me, the default way I've been writing code right now.
## [08:30]
Doesn't mean you should do it as well.
I'm just saying it actually moves like really fast.
It's been a while since I've opened Cursor now.
All right.
What was the first step of initializing a Node.js backend npm init-y?
What would that do?
It would create a package.json.
What was step two?
Creating an index.js file.
What was step three?
Installing Express because Express is an external dependency that comes from the internet.
It is not an internal dependency like FS.
After you install Express, we can write the basic boilerplate code for a backend.
What is the backend that we're writing?
We're writing the backend of a medium-like application or a Notion-like application.
The code remains the same.
## [09:00]
Const Express equal to require Express.
Const app equal to Express.
App dot listen 3000.
Now, let's say we're creating an unauthenticated medium application.
By which I mean, we don't have end users.
There is only one user that is going to exist on this website.
That is going to be me.
I'm not creating it as a business for other people to use.
In that case, a notes application becomes very simple.
It will have one post endpoint to create a note and one get endpoint to get all my notes.
Hopefully, that's simple enough.
A post endpoint to create a note, a get endpoint to get all of my notes.
What would the final website look like?
## [09:30]
It would look something like, you know, this.
I would have a webpage that says, you know, whatever.
The landing page of notesapp.com.
And when I go over here, I will see, you know, an option to, a button here that says,
create new note.
And maybe, you know, something like this.
Create new note.
And then an input box, where I can write some text.
And then click on the create new note button to actually create a new note.
And then on the left, I will see all of my existing notes.
So in the past, I might have created a note for, you know,
class on 14th March.
Which might be, in today's class, we'll discuss auth.
## [10:00]
And then I might have another note in the past that might be, class on 12th March.
Which would have been, you know, that's the Web3 class.
We discussed about Bitcoin.
So on and so forth.
And if I want to create a new note, I can come over here and type the note out.
You know, class from 15th March.
I will click on the create new note button.
It will send a request to my backend.
Specifically, you know, the second post endpoint over here.
To create the note in the backend somewhere.
So that, for all future requests from this frontend,
## [10:30]
the third note will appear on the frontend after this.
That's, you know, a very simple one page notes application.
It doesn't have multiple pages.
There isn't a separate page for creating a note.
There's a section on the right.
You can write your note, click on create note.
We'll send a request to the backend.
As soon as you refresh this page now, you will see three notes.
Now, if I write another note, click on this button, it'll put the fourth note here.
If I refresh the page, I'll see fourth note.
So on and so forth.
What would the backend look like for a non-authenticated one-person website?
It would look something like this, right?
I would probably store all the data in a variable over here.
So let, you know, const notes equal to mtri.
Case usually, here your notes.
These notes I'm going to store in a in-memory variable for now.
## [11:00]
This is bad.
And eventually, we'll learn about databases like MongoDB and Postgres and MySQL.
And that is where you actually store your data, like Facebook data is not stored in an in-memory variable like this.
Instagram data is all stored in a database somewhere.
We'll understand what databases are eventually.
We'll not reach there yet.
Right now, we're creating a variable over here, an array.
The one endpoint that that single user can hit would be, you know, a post endpoint to slash notes to create a new note.
Hopefully, you guys remember, you know, what the boilerplate code looks like for an incoming post request.
## [11:30]
Hopefully, I don't have to repeat myself, right?
What is happening over here?
App.post is a function.
First argument is a string, which is the route that you want to do.
And the second argument is the callback function that will get called whenever a post request reaches over here.
What will I do?
I will push to this notes array, whatever the user has sent.
So, our notes have two things.
They have a title as well as a description.
Let's keep it even simple.
Let's say the notes only have a description and not a title.
So, you know, all of this is in the same line, same text.
And you don't have two separate fields.
That is currently true also.
So, we are letting the user give a title to the notes separately and then the actual notes separately.
Let's just assume there's a single, you know, textual note that the user can submit when they click on this button.
## [12:00]
So, what would the backend look like?
Whenever the user clicks on the create new note button, we will send a post request to slash notes with the body that has the actual, you know, note, which could be whatever, you know, on 14th, so on and so forth, whatever the note is.
The full note we send in the JSON body.
We send in the JSON body.
If the note is sent in the JSON body, how do you get access to it over here?
Const note equal to the user in the request sent a post request.
This is the post request handler.
To the slash notes endpoint.
This is the slash notes handler.
And in their body, they gave us the actual underlying note.
## [12:30]
Could they have sent it to us in other ways?
They could have sent it to us in the header.
They could have sent it to us as a weird query parameter, as a path parameter.
But body is the most relevant place for sending data like this.
Whenever you have form data like this, when you sign up, the email password is sent to the backend in the JSON body.
When you create a note, the backend is sent to the backend in the JSON body.
This is the right place for it.
So, the backend will get access to the note here.
Rec.body.note.
Whatever is the key that we expect eventually the frontend to send, the same key is where we will find the code in the backend.
Backend and frontend is written by me.
I am the developer who is eventually going to write this HTML CSS code.
I am the developer that will write the logic of what happens when I click on this button.
## [13:00]
And what will happen when you click on this button is a post request will go to slash notes with this body,
where note is the exact key of this object.
So, in this object, at .note, the final note is present.
That is why, since I am writing the backend of it as well,
I know that the frontend is sent to the backend.note, the backend will be sent to the node.
Now, as the user keeps on sending me more and more notes, what do I really want to do?
I want to just store them in this area at the top right.
I want to keep maintaining in the backend, the user has made notes.
Hence, what I will do is, I will push to the global notes area, the user has made notes.
Now, I will just send to the user a message that says, done.
## [13:30]
Something like this.
Now, in actuality, in production systems, what really happens here is,
in MongoDB, you actually store somewhere the notes.
You store it in a real database like MongoDB Postgres.
Right now, since we don't want to get into databases, we have not learned about databases.
We are just creating an in-memory database called notes.
There are a lot of downsides of creating in-memory databases like these.
I am assuming you can guess a few of them.
We will see some of the downsides eventually.
Now, this endpoint seems to work as expected.
Seems to do the thing that it is supposed to do.
And secondly, the second endpoint, which is app.get slash notes,
## [14:00]
which is an endpoint that the user will hit whenever they want to get all of the notes of theirs from the backend.
If I come to this page and refresh, if I open Notes app on my phone,
as soon as the website opens, I want to ask the backend,
can you return me please all of my notes?
And the backend needs to return me all the notes that I have created in the past,
so that they can be rendered on the frontend.
Hopefully, that's clear.
The frontend needs to talk to the backend to get all of the notes on the frontend.
That is why we have to expose the second endpoint,
which does nothing, simply returns or sends,
JoJo Notes the user key, in this global variable, back to the frontend.
So, this is for creating a note.
## [14:30]
This is for getting all the existing notes from the backend.
It's a fairly simple, you know, code base.
It's less than 24 lines of code.
And if I put it over here, this is what our backend looks like.
And whenever the page loads for the first time,
I will send a request from the frontend to this endpoint.
This endpoint will return me all of the notes that I have,
that I will eventually render in the frontend,
as soon as I receive it from the backend.
Initially, I'll show a loader of sorts.
This request is going from the frontend to the backend,
and the response is coming back.
As soon as the response comes back, I will dump it to the frontend.
So, I have notes on the left over here.
And the second thing is, whenever I write more notes
and click on the create new note button,
## [15:00]
I will send a post request to this endpoint.
The endpoint will store the thing here in this global array,
and let me know if I can show some sort of a success alert to the user.
That is what a one-person application would look like,
where you don't have this concept of signing up and signing in.
The database is very simple.
It's a simple array, which stores all of the notes.
We don't have to store note 1 belongs to user 1,
note 2 belongs to user 2,
because we don't have the concept of users yet.
We don't have the concept of signing up and signing in yet.
Create new note,
puts something new over here,
get notes,
gets all the notes.
That's what the backend would look like.
If I run the backend,
it seems to be working.
Let's quickly write the frontend of it as well.
We wrote this last week also.
## [15:30]
Shouldn't be too difficult to write it again.
Let me create a new folder called frontend.
Let me create a new index.html file over here.
What would the frontend look like?
I will have an html tag,
a body tag,
and what do I want?
I want left-paper sare existing notes,
render hojai.
Right-paper,
this form renders.
That is what I want on the frontend.
Do you guys remember how to write the frontend
for something like this?
Something on the left,
something on the right.
What did we use for it?
We used the flexbox.
Hopefully you remember this already.
Can we use the flexbox,
div style equal to display flex,
lrdiv where I'm going to render all the notes.
Initially it will say loading,
and eventually once the notes come from the backend,
## [16:00]
we'll actually render the notes.
And second div,
which needs to be a form like this,
so it needs to be a text area basically,
a bigger input box,
or to keep things simple,
access to an input box,
type equal to text,
and then followed by a button,
which says create new note.
High level,
this is what the thing should look like.
Of course,
I'm not yet talking to the backend,
I have not yet used fetch,
I have not yet written JavaScript,
but frontend HTML would sort of look something like this.
Let's save this,
and from index.js,
let's create a third endpoint
that serves the frontend.
Hopefully you remember this from last week also.
Your HTTP backend can serve backend endpoints,
## [16:30]
can also serve frontend endpoints.
And I won't,
if there's a get request on slash,
so if the user comes to localhost colon 3000 slash,
which is the landing page,
we return them not any JSON,
like we're returning them over here or here,
we return them the actual HTML.
So what can I do?
I can do res.send file,
the full path to this index.html file,
the full path.
What is the full path?
On my machine,
it's something like this.
On your machine,
it might be something else.
On my machine,
it's slash frontend slash index.html,
something like this.
Now there are cleaner ways of doing what I've done over here,
which we can get to eventually.
But typically this is good enough,
## [17:00]
this needs to be function.
Now I have one backend endpoint,
two backend endpoint,
third frontend endpoint,
that simply serves the HTML on 4.3000
whenever a get request comes to slash.
Let's see what the frontend looks like.
Does my frontend talk to the backend right now?
Does anything happen when I click on this button?
No.
Do I send a get request to get all the to-dos
as soon as the website loads?
No.
Abi, we have not done those things.
We are supposed to do those things very soon.
Until then,
hopefully this much is clear.
If I run nodeindex.js to start the backend,
and if I go to localhost colon 3000,
on the landing page,
I see loading on the left,
I see this on the right.
Now, you know,
UI-wise,
this is a little weird,
## [17:30]
so let me just,
hopefully you guys remember what needs to be done.
Justify content,
space between,
all that will do is,
it will move the form on the right,
it will move loading on the left.
There is, you know,
would be nice to have some padding in here,
so padding of, you know,
I don't know,
whatever, 100.
And now it looks something like this,
padding horizontal,
of 100.
How do you give,
horizontal padding like this,
there we go.
So horizontal padding of 100 pixels,
vertical padding of 0,
none of the silly matters front-end code anyways.
Now,
what we want is,
as I type a node,
and click on create new node,
a backend request should go,
and this node,
should actually reach my backend ka,
## [18:00]
notes variable,
this variable right here,
on the backend.
We want,
ke,
jo bhi backend hai,
waha ka,
notes variable enrich ta jai,
badhata jai,
as soon as I click on the create new node button.
The other thing we want is,
as soon as I open this website,
for the first time,
if I go here and press enter,
initially it shows loading,
that is fine.
But eventually,
a request,
as soon as the website opens,
I should send a request to the backend,
the backend should return me all of the notes,
I should render all of the notes over here.
Do we understand everything that I've covered,
until this point,
do we understand?
A single person to do application,
front-end, back-end,
this is mostly just recap,
until we add the user logic here.
So I'm hoping this is,
you know,
simple enough to digest.
95% is good,
I will proceed.
## [18:30]
Now,
two things we have to change over here.
Number one,
as soon as the page loads,
jai se hi page load hota hai,
get all the existing to do's from the backend,
render them on the front-end.
So,
a script tag here,
where,
you know,
a function I can define called get to do's,
and I want to call get to do's,
immediately,
matlab,
page render hua,
and render hota hai get to do's call hojai.
So I define the function,
immediately called it,
if I type alert high over here,
and then refresh this page,
notice,
page load hota hai alert high ake.
As soon as the page loads,
alert high comes,
which basically tells you,
this function gets called on load.
And what do I want to happen on load?
I want to send a request to the backend,
to fetch all the to do's.
## [19:00]
There are two ways of fetching data from the backend.
One is the fetch way,
which we discussed last week.
The other is the Axios way,
which is a little cleaner.
So let's quickly learn the second way as well,
of getting data from the backend to the frontend.
Fetch is something that the browser specification provides you.
It is a global function that is available to you.
If I open this,
search for fetch,
notice,
it tells me it is a function that does something.
That is not true for the second way,
which is Axios.
Axios is a library,
that is built on top of fetch,
that makes,
you know,
data fetching from the backend a little easier.
Axios is written on top of fetch.
Which is why we are going to use Axios today,
## [19:30]
and probably from now on.
There is a detailed comparison video that I have from cohort 2,
that if not already,
should be posted in the cohort by tonight.
But,
it's actually very simple.
Let me really tell you what it,
how to do it.
The one way to get data from the backend is,
fetch.
Where do we want to get the data from?
Localhost colon 3000 slash
notes.
That is our,
sorry,
get in point is slash notes.
Both the routes are same,
only the methods are different.
Slash notes,
method by default get both,
and that is it really.
Const response equal to await this thing.
And then,
const JSON equal to await response,
dot JSON.
And then,
you know,
if I do a console dot log,
## [20:00]
JSON dot,
whatever,
notes,
the JSON dot notes,
that should determine all the notes of the user from the backend.
That should at least log them.
That is one way,
if this feels confusing,
we discussed this last week,
or we are going to see Axios very soon,
that makes this a little easier.
Let's see what happens now.
If I refresh,
right click,
inspect,
go to the console,
I see an array of length 0 is logged.
Why?
Because there is no note that exists on the backend right now.
Slowly we will add the notes,
as I,
you know,
add some note over here,
click on this button,
we add that logic,
there are no notes,
and that's exactly what we expected over here.
This is one way.
The other way is using Axios.
So let's discuss the second way,
which is using Axios.
Axios is an external library that someone has written,
## [20:30]
that I want to bring to my frontend code.
Express is an external dependency that I brought to my backend code.
Axios is an external dependency I am bringing to my frontend code.
There is a big difference in how these dependencies come.
This backend code can be available on your machine on Mac,
eventually I might deploy this on an AWS machine.
This frontend code eventually runs in the user's browser.
So this external dependency that we are adding,
will not be installed like this.
NPM install Axios.
It will be eventually when we reach React,
but I will be actually installed.
This external dependency will actually be added by,
bringing a lot of JavaScript code to our frontend.
Our frontend may,
maybe in the header tag,
## [21:00]
I will add this link,
Axios MDN link,
you know,
whatever,
CDN link.
I will add this one line of code,
script source equal to,
cdn.jsdeliver.net
slash npm slash Axios
slash dist slash Axios.min.js.
I basically add a script tag to the top of my file,
which points to this,
you know,
a lot of code that is written already.
But this code that is already written
is the code of this library called Axios.
And hence,
I can now use the functions of Axios.
Fetch comes by default in the browser.
It's part of the browser specification.
Axios is an external dependency
## [21:30]
that someone has written
that I'm bringing to my code base.
Why?
Because now look at
how easy our code becomes.
const response equal to await
axios.get the URL.
And then console.log response.data.notes.
This is just two lines of code.
This is three lines of code.
This looks a little more readable
than this await response.json.mg.s.
So usually you would use Axios.
You'll see Axios across
frontend code bases.
It's the popular data fetching library
or you know,
HTTP client compared to the
default one that the browser provides you.
This also works.
This also works.
Performance wise,
not a lot of difference or any difference.
But syntax wise,
## [22:00]
developer wise,
much easier to read this code.
Does still the same thing only.
In the head,
this function is written by someone.
But for us as the developer,
the syntax is much easier to read.
Which is why
we sort of use this.
Now let's see,
do we still get the right set of notes
in the frontend?
I have replaced the fetch logic
with the Axios logic.
Does it perform similarly?
If I refresh this page,
notice I still get back an empty array.
Which means yes,
it is working as expected.
Yes,
Axios also lets us do the same thing
that fetch lets us do.
What do we want?
We want to put them over here, right?
We want to replace this loading dot dot dot
with all the notes that I have written.
## [22:30]
How do we do this?
Using DOM manipulation.
Give this div an id,
let's say notes.
And here we write the code that says,
you know,
there are,
well there are more than one note.
There might be 10 notes,
there might be 20 notes.
So what we want to do is,
for let i equal to 0,
i less than notes dot length,
i plus plus.
So what we'll do is,
document dot get element by id notes,
dot inner html equal to empty.
I no longer want loading to appear over here.
And then for every note that exists,
I'm going to append that note over here.
## [23:00]
So I can do something like,
const note node equal to document dot create element div.
Note node dot inner html equal to the actual note to user,
which has written in the past.
Create a new in-memory div variable.
Div body of actual node is done.
If the user has 10 notes,
then this for loop will run 10 times,
once individually for every note.
And this is a new div in memory.
And then append this node to this notes array,
or this notes div.
So document dot element by id notes,
dot append child,
## [23:30]
note node.
This code will only be clear to you
if you've gone through the DOM manipulation class.
So if you don't understand this part,
you have to go back to the DOM manipulation class.
But what does this code do?
Gets the response from the backend.
Let's remove the log.
Changes this inner html of this note to be empty.
So that loading is going on.
We don't want to see loading anymore.
Data is coming from the backend.
We don't want to see loading anymore.
And then for every note that the backend gave us,
we create a development,
we give it some html.
If you want, we can give it some styles also.
We can write something like,
note node dot set attribute style,
you know,
whatever.
Border, 2 pixels, solid, black,
something like this.
## [24:00]
Padding, 10 pixels,
so on and so forth.
If you want,
you can style it even more here.
And then simply get the notes div.
And this is making it happen.
Now,
if I refresh the page,
I see loading for a very small amount.
It happens so quickly,
because frontend and backend are both running over here.
But if you look at the network tab,
what am I doing?
I am getting the Axios code base also.
I am getting a bunch of other things also.
I am also hitting the notes endpoint,
which is returning me no notes.
And since no notes were returned,
here I am not showing notes.
Ideally,
I should show a message like,
you don't have any notes right now,
but let's skip that part.
I have no notes right now,
I don't see any notes on the left.
Great.
Now,
I need to start to create a new note.
So,
when I click here,
what do we want?
## [24:30]
We want,
whenever the user
clicks on this button,
button,
onclick equal to,
whenever the user clicks on this button,
I want a,
you know,
add to do function to get called.
Something like this.
I want another function defined over here,
called add to do.
And I want,
when the user click on it,
this function should actually send a request to the backend,
what will happen here now is,
another Axios request,
a post request this time,
to the same end point.
Route is the same with both the backend.
In the backend,
this is also on slash notes,
this is also on slash notes,
but this is a get request,
this is a post request,
## [25:00]
because here I am creating something.
I will send a post request,
with some body.
The note that the user wants to,
push to the backend,
the note that the user wants to tell the backend,
this is my note.
So,
note which is going to be,
what?
Whatever the user has written over here.
All of this,
content,
is what needs to go to the backend,
right?
So,
what I want to do is,
document.getElementById,
this element,
is what I want to send to the backend,
in the note.
## [25:30]
The other thing I can do is,
I can set this value,
to be empty right after,
so that this input box becomes,
empty as soon as the request is sent.
So,
what do I want to do?
I want to,
send a request,
to my HTTP backend,
on the slash notes end point,
a post request,
with the note in the body,
so that backend store.
Ideally,
I should have something to do,
ideally,
after this is done,
I should also,
put this thing on the frontend,
let me also show it on the frontend.
Ideally,
there should be some DOM manipulation logic,
after this,
to actually put the thing over here,
or you can expect the user to refresh,
some bad websites,
you might have gone to,
where you fill a form like this,
and you click on the button,
## [26:00]
but it doesn't immediately show,
you have to refresh the page to see it,
our website is like that right now,
it's a little bad right now,
ideally what we should do is,
after the request,
you click on this,
the request goes to the backend,
the backend has you been gone,
then you should also take this content,
and put it over here,
as the new notes,
that the user has created,
notes or add anything.
And then you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
## [26:30]
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend,
and you can see it on the frontend itself,
## [27:00]
so ideally, what I should do is something like this,
add the to-do,
or you know, show the to-do in the frontend,
something like this,
const new node equal to document.getElementById,
sorry, document.createElementDiv,
give it the same style, the same properties,
and same style.
Now, this would be the input box,
whatever is written inside the input box,
## [27:30]
give it the same style as before,
append to the notes section on the left,
that new node.
So, the user has now reached the backend,
ideally, it should appear on the frontend as well.
If the user refreshes,
you can see it on the frontend,
then you can see it on the frontend,
then you can see it on the frontend,
then you can see it on the frontend,
then you can see it on the frontend,
then you can see it on the frontend,
then you can see it on the frontend,
then you can see it on the frontend,
then you can see it on the frontend,
then you can see it on the frontend.
So, append it to the notes section,
and then make it empty.
Now, I have a full stack notes application
for a single user.
Not a multi-user setup,
people can't sign up and sign in,
but I can come over here,
I can create a new node,
like, you know,
in today's class,
we learn backend.
And you can write more stuff in there,
when I click on create node,
## [28:00]
what do you think should happen?
If I right click inspect,
look at the network tab,
what do you expect to happen
when I click on this panel?
A post request should be sent out,
right?
We have written,
button,
on click,
add to do,
what is happening?
Post request is going to the slash node standpoint.
So, when I click on this,
500 status code,
which should be very obvious to a bunch of you.
What did I miss?
App.useexpress.chson.
We learnt about middlewares last week,
we learnt about one very common middlewares,
that you need to use,
you need to use,
which is very obvious to a bunch of you.
What did I miss?
App.useexpress.chson.
We learnt about middlewares last week,
## [28:30]
we learnt about one very common middlewares,
that you need to use,
that express itself exports,
the express.json middlewares.
If there is any body in the request,
this is the middlewares that extracts it.
If you don't use this middlewares,
rec.body will be undefined.
Even though I am sending body,
I am sending body over here,
I am sending body over here,
I am sending body over here.
Backend will not recognize it,
until you use express.json middlewares.
That I missed,
that is why my backend wasn't,
was giving the error that says,
cannot read properties of undefined,
reading .note.
It was trying to read .note,
## [29:00]
but .note ko read nahi kar para,
because rec.body itself was undefined.
Why?
Because I forgot to use this middleware.
Whenever you are using rec.body,
you need to ensure you are using this.
Thank you.
## [29:30]
Thank you.
## [30:00]
Thank you.
## [30:30]
Thank you.
## [31:00]
Thank you.
## [31:30]
Thank you.
## [32:00]
Thank you.
## [32:30]
Thank you.
## [33:00]
This is a simple notes application without authentication.
Ushka code is 50 lines of code on the front end, which is, you know, you can trim it down a little bit more if you want.
For example, this code is, you know, fairly duplicated.
This code and this code is duplicated.
You can move it to a function.
You can make it less lines of code if you want.
And index.js is less than 29 lines of code.
So, in like 75 lines of code, you can create an unauthenticated notes application.
Let me push this code so you guys can see it on your side.
## [33:30]
100x bootcamp, GitHub.
Can someone quickly in chat give me the 100x, like the bootcamp, GitHub, so I can push this code over there.
Anyone have the bootcamp, GitHub heavy, handy, sorry.
What the server crashes is a great question, exactly why we use databases.
But yes, if the server crashes, when you restart the server, the notes variable will be re-initialized to an empty variable, and hence the data will be lost.
That is exactly why there is the concept of databases.
If someone is looking for assignments, you can go to context.hundexes.com.
I will eventually add the assignments that you are looking for, you know, Mernstack assignments.
## [34:00]
But if you want to learn Rust, here are some Rust assignments that you can try to solve.
In, like, give me, like, 3-4 days, I'll add a bunch of Mernstack assignments over here.
You can go over here, pick the thing that you want to learn, and, you know, start to solve it.
A new repository over here.
Let me add, today is 14th March.
What are we learning?
Notes app, unauthenticated.
So, this is the unauthenticated app that I'm going to push now to a public repository.
Very soon, we'll also see here.
Authenticated one.
## [34:30]
Great.
After this code is pushed, and hopefully you guys can see it.
Now comes the bigger begging question of,
How would things change if you want to add authentication to your backend?
Someone asked a nice question, which, you know, it's a little bit of a sidetrack, but let me quickly answer.
Right now, what will happen is,
I ended up the backend to commit my code, right?
Let me restart the backend.
What do you expect to see over here?
Do you expect to see these notes again?
No.
All the notes are gone.
Why?
Because I restarted my backend.
## [35:00]
If you restart your backend, if you stop the backend over here,
what happens is, this notes variable becomes empty again the next time you start it.
Hence, there is this concept of, you know, file-based DBs that we can learn for a bit,
but eventually, MongoDB, Postgres, exist for this reason,
that your data has actually persisted somewhere else, and not in memory, like I'm persisting it right now.
But for simplicity, for, you know, we have not yet learned about databases, we'll probably learn them next week.
So, obviously, you know, this is great.
Now that this is done, what is the next step?
The next step is adding authentication to it.
Now, an authenticated notes app will look very different.
It will not simply be notesapp.com slash notes.
## [35:30]
It will have three pages and not just one page.
There will be a sign-up page.
And there will be a sign-in page.
What would the sign-up page look like?
For a very simple application, it will be something like,
give me your email over here, or let's say username.
Let's say, you know, username and password.
It will have a page called the sign-up page,
where you put your username, put your password, click on submit.
The request goes to backend on probably some endpoint,
and that endpoint returns you where is a user created or not.
There might be a case where the user is not created.
What if you're trying to take the same username as someone else has?
## [36:00]
In that case, the backend needs to reject the request.
But if everything is fine, then the backend will, you know,
tell you, yeah, you are able to sign up.
Then you'll go to the sign-in page.
Ketchup, sign-in do.
So the next screen will be a sign-in page.
Will it look very similar?
It will look very similar.
It will look visually very similar.
It will look something like this.
But what happens on this sign-in page is very intriguing.
When you click on submit over here or sign-in over here,
there is a request that goes to the backend.
The backend returns something to you, sure.
And then you need to get redirected to your notes page.
Visually, you will still be on slash notes.
But you'll see your notes.
## [36:30]
Whatever is the...
The user that signed-in over here.
## [37:00]
Once they reach the next page, they should see their notes, not other people's notes.
If I go to...
If I go to the next page, they should see their notes, not other people's notes, not other people's notes, not other people's notes, not other people's notes, not other people's notes.
## [37:30]
If I go to the next page, they should see their notes, not other people's notes, not other people's notes.
If I go to the next page, they should see their notes, not other people's notes, not other people's notes, not other people's notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes, not other people's notes, not other people's notes, not other people's notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes, not other people's notes, not other people's notes, not other people's notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
## [38:00]
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
## [38:30]
if I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
## [39:00]
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If I go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
## [39:30]
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
## [40:00]
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
## [40:30]
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
## [41:00]
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
## [41:30]
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
## [42:00]
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
## [42:30]
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
## [43:00]
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
If they go to the next page, they should see their notes.
What are the things that happen?
One is using cookies, one is using JWT plus local stories.
## [43:30]
We are going through the first one, which is JWT plus local stories.
Do you understand everything covered until this point?
Can I move to the next section of the notes app, where we add authentication to it?
Yes or no?
91% is good.
I am going to proceed.
Sign up.
The front end will look like this, for sure.
It will have a username, a password, a submit button.
When you click on the submit button, I will send it to the backend.
My username and password, the backend will probably return me something.
The backend will ideally store this data in a database.
## [44:00]
Now, we have not yet learned about databases, which is why, you know,
even a part you can sort of ignore.
Rather than storing a user in a database, we will probably store the user in a memory somewhere.
In a user's global variable, just like we had a notes global variable,
we will create maybe another global variable called users.
That will store all of my users.
So it should be pretty simple, right?
App.post/signup.
Whenever the user sends me a signup request, what will I do?
Const username equal to rec.body.username.
Const password equal to rec.body.password.
If there are two users with the same username, that's a problem.
So the first thing I will do is, const user exists equal to users.find user.username equal to username.
## [44:30]
Now, I don't know how many of you are able to read this line of code, but you know, I will explain it very soon.
Rest.status.
There is a machar.
So what I have done over here is, eventually the user's object array will look like this.
It will be something like this.
Username, akirat, password, 123123.
Username, raman, password, 32131, so on and so forth.
The user's array would eventually be an array of objects.
## [45:00]
It will not be as simple as the array of notes.
It will be an array of objects.
Array of strings, right?
You know, first to do my, second to do my, third to do my.
Now, this will also become complicated.
But, the user's object also becomes a little complicated.
It's an array of objects and not just a simple array.
What does this one line of code do?
It says user.find and then there is a function inside.
It's very similar to user.map, user.filter.
There is a video we have on map vs.filter vs.find.
You should go through that video.
What this one line of code does is, it checks,
that in some means, any user object exists,
where username is equal to the username that the user sent.
If the user sent me Hakkirath,
## [45:30]
and there is already a Hakkirath user over here,
we will return them a bad status code.
We will tell them, sorry, this user is the co-user exists.
Same happens on Instagram.
If you sign up on Instagram with Mark or with Zuck,
it will send you a response that says,
this user already exists.
Because, two people can't have the same username on Facebook or on our website.
But if that is not the case,
here it will be an early return.
If control reaches here,
that means, early return doesn't mean user did not exist,
is when we will push to this user's array,
the new user with their username and their password.
You can write it like this, username, colon username,
record password.
You can write it like this, username, colon,
rec.usr.usr.usr.usr.usr.usr.
## [46:00]
But we have already extracted them as variables over here,
so we can simply write this.
And one thing about JavaScript and even Raster and a bunch of other languages is,
if the key or value is the same,
you can actually just write this.
It is the same as doing this.
Shorthand can you, but let's just not write the shorthand,
let's write the longer hand version of it.
users.push, rest.you know, whatever.
JSON message, you have signed up.
Sign up functionality very easy.
Very similar to the notes functionality, right?
Push to the notes array, great.
Push to the users array.
Sign up simple.
Sign in tricky.
Why is sign in tricky?
Why is the second endpoint which is signing in tricky?
Because,
Now, every time I refresh my page,
## [46:30]
every time I refresh on LinkedIn,
I don't sign in every time.
I just logged in once and every future request,
there is somehow in my browser,
there is something that tells the backend that tells the data.
Because I signed in once on my laptop,
every time my laptop,
my browser is sending a request to LinkedIn,
you can give a feed.
So, it is telling LinkedIn,
that it has been signed in.
The backend is like,
this looks like it, correct?
So, I am going to let you in.
How can you make sure that happens?
How can you make sure that once a user has signed in,
all future requests for/feed on LinkedIn,
## [47:00]
or for/notes on our notes app,
they get back their own notes.
They get their own notes.
This is the core concept that we have to learn today in authentication.
What exactly happens when you sign in?
And what happens is,
when you sign in,
the server checks,
is this username and password correct or not?
So, in the sign in endpoint,
app.post/signin,
const username,
direct.body.username.
const password,
direct.body.password.
It first checks,
is there a user that exists with this specific username or not?
## [47:30]
And password or not?
And user.password
equal to user equal to password.
Again, this line of code,
people will understand who have a slight inclination,
understand.find,
understand anonymous functions.
If not, you know,
we can go through these classes,
not anonymous functions, sorry.
Arrow functions.
This line of code,
verbally does this,
that it will put that user in this variable.
Now, if user doesn't exist,
so you are trying to sign in with the wrong credentials.
If I send a request to API.facebook.com
with ZAKT as the username and
123123 as the password,
the logic should look like this.
Kya, kya Zuckerberg
## [48:00]
jo username hai,
and 123123 password wala ko user hai?
Unfortunately not.
And hence,
the Facebook backend should send me
a bad status code,
403.
And some message that says,
incorrect credentials.
Hopefully that's straightforward.
And return.
There's no point going forward from this,
user doesn't exist.
But, if the user exists,
ab kya hona chahiye
is a very interesting question.
If the user exists,
the user gave me the right username
and password
when they were signing in.
What happens,
we check if this user exists or not.
Ideally, you check in a database,
we have an in-memory database,
## [48:30]
so we checked over there.
After that,
after you know kya haan
yeh correct credentials hai,
what you do is,
you send a token to the browser.
A token is a very fancy term for
some encrypted thing,
some hashed thing,
koji uurko ek random looking string
place hai hai.
What do we do?
We send them a random looking string.
Kya achha aap harkirat ho,
yeh loho aapko aamne ek string de di.
Now, in every future request,
jab aapko aapko aapni feed padhani hai,
when you want to read your feed,
or when you want to create a note,
or you want to get a note,
yeh token mojhe zaraa phirseh baseh te hai.
I repeat,
the way sign in works,
across many websites is,
## [49:00]
kya when you sign in,
the server sends you back a token,
the server knows how to associate this token to you.
Server ne woho token ko chaisa likhha ho hai,
for harkirat,
that token might be something like this.
Harkirat 1, 2, 3, 1, 2, something like this.
The backend knows,
kya achha yeh token haaya,
to yeh harkirat ko hi di aata haamne sign in pe.
If today we create a token that looks like this,
const,
token equal to,
username,
job user ka hai,
plus,
some random string like this.
And we send that token to the user.
Let's say this is the code that we write.
Kyaar, if you're signing in,
I get the username password,
I check if the user exists,
doesn't exist on this.
If he does exist,
then we create a token in this random fashion.
## [49:30]
Now yeh hamaara tariqa random,
token generate karne ga.
It seemingly is a random token,
even though it's not really random.
If the user's username followed by a random string.
Yeh token hamaana ki user ko de te te hai.
Now,
phone's buzzing a little too much.
Give me one second.
I don't know where my phone is.
Toh, let's continue.
Now,
in every future request that the user sends,
for example,
the user might send a request to
/api/v1/user_details.
Maitlab,
mujhe meri details go.
For example on LinkedIn,
when I refresh,
there is a request that goes to the backend,
and the backend returns me my details.
Kya aap harkirat sing ho,
yeh aap ki profile picture hai,
you are working with WebRTC,
you live with Landigar,
## [50:00]
so on and so forth.
There is some end point there.
That for me returns me my details,
for you returns me your details.
How is it doing that?
Because,
the way it's doing that is,
because from my browser,
I am sending the authorization token
that I got you during sign-in.
From your browser,
you are sending the authorization token
that you got using
during your sign-in.
Hum dono ko sign-in ke duran.
When we were signing in,
we got back a token.
I am,
this token is somewhere stored in the browser,
and in every future request,
I am sending that token to the server.
That is how the server knows,
"Achha hai harkirat hai,
so on and so forth."
So,
one way to create tokens might be this.
There is a very big flaw in this way to create tokens,
## [50:30]
which is,
eventually,
someone will send the sign-in request
and figure out,
"Achha,
the token is nothing but
my username
plus a random string."
So,
what that person will do is,
he will replace his token in the browser
with Zuck,
with Zuckerberg.
And then,
he will,
since the token now says Zuckerberg
followed by that random looking string,
when he sends the request to the backend,
the backend will return him
Zuckerberg ke posts,
Zuckerberg ke messages,
which is a problem,
right?
This token,
seemingly random,
isn't really random.
It's actually predictable.
And,
you are sort of returning them a lot of power to their account.
## [51:00]
"Achha,
you signed in,
keep this token,
every time you send me this token,
I will return you all details of your account.
Every time you send this token,
I will let you create new notes."
This can't be random,
pseudo-random like this.
It can't be predictable like this.
So,
whoever is signing in the first time,
they will read the token and be like,
"Achha,
this is Harkirat plus this thing."
They will replace this Harkirat with Zuckerberg's
ID,
Zuckerberg's username,
and send the following request.
What happens in that case is,
anyone can read Zuckerberg's notes,
create notes in Zuckerberg's app,
write something like,
I don't know,
work in ChatGP tomorrow,
resign from Meta today,
## [51:30]
so on and so forth.
So,
we need a better way to create this token generation.
One very optimal way to create these tokens is,
something called JSON Web Tokens.
Why is it optimal?
Many reasons.
One big reason is,
it's stateless,
it's verifiable,
there are many reasons.
But,
if the user signed in,
we need to return them a token
that has power on their account.
Now,
you keep this token,
in every future request,
you give me this token.
You might ask Harkirat,
why can't,
in every request,
if user details,
why can't they just send me their username and password?
## [52:00]
That approach also works,
it's not the best approach,
in that case,
user name,
user password,
which gets a little scary.
Versus storing a token,
if someone reads those,
that token doesn't change much.
But,
if,
we have another approach,
which seems like the most obvious approach,
we can do authentication,
I get Harkirat,
if I am hitting /notesendpoint,
my note should be created.
So,
why can't we do this?
Whenever a request is sent to /notes,
why can't we simply check,
const,
username,
rec.headers.usernames,
in my header,
username and password,
and then just password.
## [52:30]
And then do the same check here,
who is this user?
Is this Zuckerberg?
If that is Zuckerberg,
only then push to Zuckerberg's notes.
That is one obvious,
first principles way of thinking towards this.
You know,
the person is signing in,
simply use username and password in the browser.
And then in every future request,
just send their username and password.
The backend can verify,
that yes,
username and password belongs to Harkirat.
So, let's create a new note for Harkirat.
That is one approach.
The problem there is,
in the browser storing the username and password
gets a little tricky,
a little,
call it insecure,
call it bad practice,
call it anti-pattern.
And this is the most common,
obvious other pattern that came,
was issue a token.
## [53:00]
Why is the second issuing token approach better?
Because tokens can be validated by back-ends.
In the token,
you know,
gives you more information on Zuckerberg.
What if Zuckerberg's password is,
"I love my wife",
or whatever it is,
"I don't love my wife".
If you get access to Zuckerberg's laptop,
you can read it in the browser and read it,
"I don't love my wife".
Versus if it's just a random looking token
that we had returned
during the sign-in process,
you will not know much.
Of course, if you get that token,
you can read through his notes app account,
you can read through his notes,
you can create notes for him,
but you don't get more information other than that.
You get like site-specific information.
That is why
the second approach
of issuing a token is a little better.
The question we have stuck on here is,
how should this token be created?
## [53:30]
And here,
JSON Web Tokens is one common
protocol to do it.
Why is it common?
Why is it used?
We'll come to it.
So, here we've introduced
the second external dependency for us.
We have one external dependency,
Express.
We will create another external dependency
called
JSON Web Token.
We will bring
another external dependency
to our code base.
JSON Web Token,
the name is sort of giving it away.
this
require JSON Web Token.
This library lets you
create JSON Web Tokens.
Verify JSON Web Tokens.
Basically,
given a
given a username password like this.
## [54:00]
Username
Harkirath
Password
123123
It lets you spit out,
you know,
a random looking token.
Given a secret that you know.
Harkirath's secret might be
Harkirath123
And given this string,
using the same secret,
I can get the original
username and password back.
So,
what does
JSON Web Token
the protocol,
the library let you do?
Convert a string
or a JavaScript object
into a
seemingly random token.
Convert this token
back to the original string
with the same secret.
So, what we can do is
if we use JSON Web Tokens,
## [54:30]
when the user signs in,
when the user has signed in,
I will create a token using
the JSON Web Token library
dot JWT dot sign
some payload,
payload means
what you want to sign
to this seemingly looking
random string,
in my case,
I simply want to store the username.
Whoever has access to this token
has power over the user name.
Whoever has the token,
they have all the access to this user name.
They can see the notes of this user,
they can create notes
on behalf of this user.
That is why
this username,
I am sort of hashing,
it looks like a hash,
## [55:00]
it looks like encryption,
you know,
you take this username Harkirath
and I have somehow encrypted it
using a secret,
Harkirath123, let's say.
And it looks like this now.
No one can tell original
even though that's technically wrong.
you can tell what the original thing is.
But let's assume it's encryption.
Let's assume,
let's assume JWT lets you do encryption.
Even though this is a wrong statement,
it doesn't let you do encryption,
it lets you do something else
called digital signatures.
But it's like encryption.
Given an object that looks like this,
username Harkirath,
it lets me convert it
to a random looking string.
Given the random looking string,
I can always get back
the original object for it.
Now whenever a user is signing in,
what am I doing?
I am taking their username
## [55:30]
and putting it through this JWT library
and getting back a hash
and returning that hash to the user.
JWT dot sign takes two arguments.
The secret,
the secret will be needed
during the decryption process as well.
This secret only I,
the developer of the website know.
This Harkirath 123 secret
is in the back-end code.
Back-end code is deployed on my servers.
It does not run on the front-end.
This is front-end code.
This is back-end code.
This secret is never exposed
to the front-end.
Only thing that we send to the front-end
is our token,
which signs/encrypts
the username object over here.
This object which just has
the username in there.
That is the process of signing in.
## [56:00]
Graphs B,
this is the same thing.
Sign up,
get back a 200 status code.
Sign in,
get back a JWT token.
Why?
We will come to,
what does it do?
We discussed a few times,
we can discuss more.
But,
this is the ideal approach
when you sign in.
Back-end returns your token.
Whoever has access to this token
has power over your account.
If today,
I get Zuckerberg's token.
In fact,
if I open Claude for example,
and you know,
what can I do?
What can I do?
I can stop selling for a second.
I don't got
and Claude
## [56:30]
and then,
interesting in here.
Wow, my history is like fucked.
We have a murder case.
Anyways,
screen share again
and obvious.
Alright, there we go.
This is Claude.
If I right click,
click on inspect,
go to the network tab.
And if I say,
hi there over here
and click on you know,
enter.
The request that I send.
In this request headers
you can see.
there is this thing called
A, B,
here is C.
Request headers.
There is this thing called
## [57:00]
A.
Am I not signed in?
I am signed in, right?
Request headers.
Provisional headers.
Anonymous ID.
Am I not signed in?
I am signed in.
It says HS, right?
What is this?
What is this?
I am dropping an anonymous ID.
Client version.
What is this?
What is this?
What is this?
API/organizations get request.
Oh, this is a get request.
That returns me a lot of things.
## [57:30]
Invalid authorization.
Why is it not showing?
Request headers.
Okay, it will show over here.
For some reason over here.
I am not sure.
It is not showing.
It is not showing.
It is not showing.
It is showing over here.
For some reason over here.
It is only showing you know.
Provisional headers are shown.
I wonder why.
For some reason it is not showing all the headers.
But if you look at the other tab.
Notice in my request headers over here.
I am sending this thing called the cookie.
Basically, if you look at this diagram over here.
What is this diagram?
After you sign in and get back a token.
Every future request.
You will send this token in the authorization header.
In our case the authorization header.
In case of Claude.
The same thing is happening.
## [58:00]
When I go to any endpoint of Claude.
That is only specific to me.
For example.
This is my organization.
This data should only be visible to me.
And not to you.
If you go to it.
I see my organization's data.
Which is your organization's organization.
If I go to it.
I see my organization's data.
Which is your organization's organization.
Which is your organization's organization.
If I go to it.
I see my organization's data.
Which is your organization's data.
Which is your organization's organization.
In case of Claude.
The same thing is happening.
When I go to any endpoint of Claude.
That is only specific to me.
For example.
This is my organization.
This data should only be visible to me.
And not to you.
If I go to it.
I see my organization's data.
Which is your organization's organization.
You go to the same endpoint.
You will see your organization's data.
The reason.
## [58:30]
The same request responds with different data to both of us.
Is because.
The cookie that I am sending.
Is the cookie that I got.
When I signed it inside this browser.
The cookie that you are sending over here.
Is the cookie that you got.
When you signed into your laptop.
Then all of these requests.
That are user specific.
In that you give some backend extra.
It could have been the username and password.
It could have been my anthropic username and password.
Was you know.
Just passed in the headers over here.
That is one way.
But that is an anti pattern.
The better way is.
That when you signed in.
You got some data from the backend.
And then every future request.
You are sending that data to the backend.
So that the backend knows this is you.
Because.
The backend only gave you that token.
During the sign in process.
## [59:00]
So the backend can be sure.
If I gave you that token.
This is your organization's data.
I can see it.
Because.
I have the token that I am passing somewhere.
I am not showing the whole thing.
If I show it to you.
Then you also have that token.
You can sign into my anthropic account.
Which is why I am not scrolling too much.
And showing it.
But somewhere here in these.
Many.
This is UID.
But you know.
I will tell you.
You will see a JWT.
Because if you see the JWT.
You can.
You can log into my account.
But.
Somewhere here.
It is sending that to the backend.
And that is how the backend is checking.
That is why.
If I open this.
In an incognito window.
It says.
Permission error.
## [59:30]
You don't have access to this.
Because in incognito.
I am not sending that header.
That header is you know.
If I go to incognito.
Then it doesn't have access to that.
Specific token.
So even though I am trying to access that resource.
The backend is rejecting it.
Because I don't have headers.
If I right click here.
Inspect.
Go to the network tag.
And see this.
Look at the headers.
In the cookie.
It doesn't have the actual thing.
That is needed.
The actual thing that is needed.
Is in my.
Other browser.
And that is why.
I am able to access this resource.
We understand hopefully.
Okay.
We understand hopefully.
During the sign in process.
You create a token for the user.
Which is like.
Some random looking string.
Just like you saw on Claude.
## [60:00]
We return it to the user.
And now.
In every future request.
That the user sends.
To get notes.
He will send me this.
He will send me this.
And I will have to check.
This header belongs to Harkirath.
So this is Harkirath.
Who is trying to send this request.
This header belongs to Mark Zuckerberg.
This is Mark Zuckerberg.
That is trying to send the request.
This header does not have a cookie.
It does not have an authorization header.
So this is in Cognito window.
So let me outright reject this request.
So now in all of our.
Authenticated endpoints.
Suddenly.
This became an authenticated endpoint.
Suddenly.
This also became an authenticated endpoint.
Because.
Unless you are logged in.
There is no point of.
There is no point of.
Creating a new node.
Unless you are logged in.
## [60:30]
There is no point of.
Creating a new node.
Unless you are logged in.
There is no point of.
There is no point of.
There is no point of.
Creating a new node.
Because.
Unless you are logged in.
There is no point of.
There is no point of.
Creating a new node.
Unless you are logged in.
There is no point of.
Getting a new node.
Which is like.
That guy is really good.
He will probably not join.
But let's see.
Anyways.
What I was saying was.
Abh ye endpoints.
Certainly authenticated hohe.
Yeah.
Ye bhi authenticated hai.
I mean.
Probably not.
Front end code shouldn't be authenticated.
Even though this is like.
A full discussion we can get into.
## [61:00]
But no.
This endpoint is not authenticated.
If I am not logged in.
Then I can open the front end right.
I can go to cloud.ai.
Of course it will not show me my notes.
It will show me no notes.
That you are logged in user.
But I still should be able to see the front end.
So this is an unauthenticated endpoint.
Both of these are authenticated.
What does that mean?
Before you run any of the logic.
To create a note for a user.
Or get their note.
First of all check.
If they have sent the right header.
So this is an unauthentic endpoint, both of these are authenticated. What does that mean?
Okay, before you run any of the logic to create a note for a user or get their note,
first of all, check if they have sent the right header.
Extract who this user is from the header.
## [61:30]
When the user is going to now send you requests after signing in.
In these requests, along with everything else, email or note, they will send you a header.
You can decide what the key of the header is.
Can be cookie, can be authorization, can be token.
But the first thing we will do is, we will extract the thing from the header.
Const.
Rec.headers.token, let's say.
If not token, if not token, if not token, then 403 status code, return.
## [62:00]
Send message, you are not logged in.
You are probably an incognito when sending me this request.
Because if you have signed in, you have not sent me a token.
But if the user did send you a token, the next thing we have to do is verify,
during sign in, we converted this object into, you know, some random looking stream.
Now, on an authenticated endpoint, user is sending me this random looking stream.
I need to convert it back to the original object and see, who is this person who is trying to create a note, who is trying to get the notes.
So, just like we use the JWT library to sign or encrypt, we can use the same library to const decoded equal to JWT dot verify.
## [62:30]
Now, ideally this should be encrypt, ideally this should be decrypt, there would have been better names for it compared to, you know, sign and verify.
But we will come to that when we reach, you know, a little more detail about JWT.
So, verify, was it signed using this same password?
I was the one who signed it using this password.
Here I am trying to convert their token back to the original username.
Here I am converting the username using this password into the token.
Here I am converting this token using this password into the original username.
So, username decoded dot username.
Now, at this point I know, if not username, if not username, then return rest.status403.json message, malformed token, something like this.
## [63:00]
But if everything is correct, we know this is the person who is trying to now hit the note send point.
It is an authenticated end point.
What does that mean?
Only someone who has signed up, signed in, can actually hit this end point.
Using this very long and arduous process, we figure out who is that person who actually tried.
Who, signing in, who actually tried creating a note in this case.
## [63:30]
After we figure that out, fit the process is pretty simple, right?
Create a new note, but this time, we are going to shape the, change the shape of the notes object or add it to look like this.
You know, note username, Harkirat, and you know, whatever.
Note is, go to gym, so on and so forth.
Ab sirv note nahin store kerana hai.
Our database, or seemingly database, in-memory database, now is a little more complicated.
Doesn't just store the note, also stores he, kiska note hai.
Kyunki Harkirat ka note, as well as Raman ka note, everyone's note would probably be, not probably, will be in the same eye, right?
So, what we are pushing now is, not a simple string, but, the note that the user sent, and the username.
## [64:00]
Is user ne ye note ka cha, and then we can say done.
How did the post end point change?
A lot of logic to extract the username from the token, and then, you know, pushing it to the global variable.
One question that might come is, Harkirat ye karne ki koji zarurat thi?
Why can't the user simply send me their username, um, in the header?
Aap unse token mangwaare ho.
Aap unse username mangwaare ho.
Just ask them to send their username.
Isn't this approach better?
Why are we going through the token approach?
What do you think?
## [64:30]
Is this approach better?
Of just, taking the username from the user, and avoiding, you know, um, any token logic.
Is this approach better?
Yes or no?
Beautiful.
40% say, 30% now say, 40% say, this approach is better.
This approach would be great, but, it's me, ek problem hai, botpadi.
Khi, if the user simply sends me their username in the header, ye toh, HTTP end point hai.
I can go to requestly or postman, and I can go to requestly, postman, curl.
## [65:00]
And, I can, agar, aisa ho ta, ki, username ke basis pe, hum, data return raha ho ta hai.
To, I could have simply sent a request to, api.facebook.com, slash, get private messages.
And, header may, I could have sent username.
Zuck, enter.
Agar, if the, Facebook, or meta, you know, backend was written like this.
To, you're basically, given a username, you're returning them all the data.
Kya, ek username do, maso, sarah data raha ho ta hai.
That is not secure, right?
Then, I can just send a message to read all of, or send an HTTP request to read all of,
Zuck's, um, whatever, private messages.
But, if you use the authorization approach, to, muje ek token meja hai.
But, I can't predict this token.
## [65:30]
This token, the backend returned to Zuckerberg, when he logged into Facebook, using his password.
I don't have his password.
I have his username.
I don't have his password.
Since I don't have his password, I can't hit the sign-in endpoint using his username and password.
I can't get back the token which I have here.
I can only put the token over here, which I will give back-end.
Back-end will only return me the token if I give it the right username and password.
So, that is why, user name seh data, agar backend lota ne lag gaya, then, you know, you can send anyone's username over there.
You can read whatever data you want from the backend.
That is why this whole token approach was used.
The other approach that you can use is, ke username and password, both are expected, rather than a single token.
Random 1, 2, 3.
## [66:00]
Let's say this is Zuckerberg's, you know, username and password.
So, in that case, yes, I don't know his password, so I can't hit this endpoint with, you know, the right password.
But, this is generally an anti-pattern, kab users a username and password donno mangu.
Because, in that case, it means you are storing their password in the browser, which is not great.
If I get access to Zuckerberg's laptop for 5 minutes, I will quickly go to his browser and try to read, ke chahi kya kya hai, which is, you know, bad.
That is why the token approach is the most applicable approach.
When they sign in, they get back a token, every future authenticated request, they send that token again to the backend.
So, I will press command Z, I will replace this logic back with the token.
Do we now understand why the token approach is better than the username, password approach, or the username approach?
## [66:30]
Yes or no?
Why did we actually go to the token approach?
So that, during sign in, you get back a token.
Every future authenticated request, you send the token.
Great, 95% understood, tu kya vachaviske bad?
Most end point is this, what would I get endpoint to?
It would do very similar verification logic.
So, ye logic toh sara hii same hooga.
Copy, paste.
This logic will be exactly the same.
Once you have the username, now this is the get endpoint.
Ke is user ke mojhe sare ke sare notes natake lo.
So, const, user notes would be, notes dot filter, note dot username, equal to username.
Hopefully, this is like, immediately readable for everyone.
If you understand filter, it should be very obvious.
Okay, now we don't want to return them all the notes, of all the users.
## [67:00]
We want to return them the notes of that specific user.
If this endpoint was hit with a token, which belongs to username Raman,
so we want to find the notes for Raman in the global area,
only the notes of Raman.
Similarly for Hakkira, only for other users.
Okay, hopefully that is clear or simple.
Frontend, which is another question.
First of all, backend, a few things changed.
Let's go through requestly, quickly confirm if it works or not.
So, let me quickly do a node index dot js.
Let me go to requestly, sender, localhost, colon 3000 slash signup request,
post request, body maga, username, let's say, Hakkirat,
## [67:30]
and then password, 123123.
Let me change this to JSON.
Let me send this request.
It says message with this user already exists.
I have hardcoded one user, which is why it already exists.
Let me replace this with Raman.
Send.
It says message you have signed up.
So, a new user called Raman has signed up.
Now that user will go to the sign-in page,
they will click on sign-in,
and they will get back a token.
This is what a JWT token looks like.
It looks like,
a single string like Raman was converted into such a random,
you know, looking long string.
But again, I will repeat,
this is not encryption,
and we'll come to what exactly this is.
## [68:00]
But, okay, now the token will pass.
Now, the user signed in,
they got back a token.
Now, every future request that they want to send,
for example, if they want to create a new note,
let's say Raman wants to create a new note,
where the note is,
go to gym today to make muscle.
Will this request work?
Press in this request.
No.
It says JWT malformed.
Because I never sent the right token.
I sent a random token.
That's why the error says JWT malformed.
This isn't a JWT itself.
It's all random.
Let me paste Raman's JWT over here,
and then send the request.
It says message done.
Raman's one note is gone.
Raman's two notes is gone.
## [68:30]
Raman's three notes is gone.
Now, Raman has three notes in our backend.
If Raman sends a GET request,
GET request may,
if I send the same header,
again, even the GET requests are authenticated.
My LinkedIn slash feed request is authenticated.
It returns me my posts, you your posts.
In this case,
since I'm sending the token,
it will return only the three notes that belong to Raman.
But if I sign in as a different user,
let's say I sign in as Hakirat now,
whose username is Hakirat,
and then what was my password that I had hardcoded in the backend?
It was 123123.
If I log in as this second user,
sign in,
which is a post request,
## [69:00]
I get back Hakirat's token now.
And now if I send a GET request to slash notes,
with Hakirat's token,
I will get back Hakirat's notes,
which is empty.
So a single backend is handling multiple users.
If Raman is hitting the post endpoint,
a new note is being created for Raman.
If Hakirat is creating a new note,
a new note is being created for Hakirat.
If Hakirat gets his notes,
he's getting only his notes,
which is right now empty.
But if you remember the old JWT,
the old token over here,
that was Raman's JWT,
it returns Raman three notes.
So that is how you would create the backend.
Are we good to go?
Pulse, do we understand?
Backend Pura, well done and tested.
Frontend wala paad bachakirat.
What exactly happens in the frontend?
## [69:30]
Where exactly does the token get stored?
Such that even if you refresh the page a hundred times,
aap logged in hi rehte ho.
So one last concept is left,
which is of local storage,
which we'll see very soon.
So now what I want to do is,
I want to create a sign in dot html page.
I want to create a sign up dot html page.
Our website has three pages.
Sign up, sign in, index dot html.
Let me quickly create them.
What does the sign up page have?
It has an input type equal to text.
And you know, placeholder equal to username.
And then another one, type equal to password.
Placeholder equal to password.
A button that says, sign up.
## [70:00]
When you click on this button, what happens?
A sign up function is called.
Let me redefine the sign up function.
I can do it in multiple places.
Let me just do it here.
Function sign up.
What is this supposed to do?
It is supposed to read the username and the password.
Const username equal to document.getelementbyid username.
Const password equal to document.getelementbyid password.
And send a backend request.
Using Axios again.
To me, index.html.
I can copy Axios script quickly.
## [70:30]
Axios is like a cleaner way to write all of this logic.
Axios.post.
Local post colon 3000 slash sign up.
Is where the backend request goes.
And what is the body that I want to send?
Username and password.
Now ideally, you should await this.
Const response equal to this thing.
And you know, you should show some sort of a message.
If it doesn't happen, if it says username already exists, show that on the front end and so on and so forth.
We can do all of these incrementally.
But if everything is fine.
Agar user has signed up.
What should happen next?
They should get redirected to the slash sign in page.
Is that correct?
Mandi has signed up.
I sent a post request.
## [71:00]
There was no error that was thrown.
So let me just redirect them to the sign in page.
That's what sign up should look like.
Let's see if that works or not.
Ak bar pal sign in page.
Copy the whole thing.
Paste it in sign in.html.
Visually, sign up and sign in look very similar.
Username and password feel.
Only thing is, we call a sign in function.
Which will get the things.
It will, rather than hitting the sign up endpoint, hit the sign in endpoint.
And ideally, it should, after the user signs in, it should take the user to the landing page.
To the notes page.
Let me put you to the notes page.
But what is one big detail I have missed?
That after you sign in, you will get a token from the backend.
If your credentials are correct.
## [71:30]
const token equal to response.data.token.
Now, you need to somehow persist this token somewhere in your browser.
So that once you reach the notes page,
you remove the token from the request page.
Now, in index.html, when we will eventually call gettodos,
as soon as the notes page opens,
along with this, I need to send a header.
I think it's the third argument.
Yeah, second here.
Headers.
I think it's like this.
Token.
Now, when the person comes to the notes page,
landing page, slash page,
along with sending this request,
he needs to send a header
## [72:00]
that actually contains the token
that we got during the sign-in process.
Sign-in during the time, we got a token.
But we need it on the page.
I have access to this token variable here.
How do I give that access to the next page?
This is where,
I will go to jaldise claude.com on his machine
or you know, facebook.com on his machine.
And right click, let's say this is facebook.com,
even though this is our app.
Right click, inspect.
Go to the application section.
Go to the cookies.
Or for today's section, local storage section.
I will go here and read that
where that token is present.
And this might be, you know,
Zuckerberg's token to claude.
And you know,
if I open claude right now
and open my cookies section,
## [72:30]
you'll be able to see my cookies
which are very close to these tokens.
So, here we dump the authorization token.
The token is dumped over here.
That is why the title of the video,
you know, this section was
authorization using JWT and local storage.
What is the second part?
The second part is,
after you sign in,
in your browser's local storage
for that website,
this website's local storage,
I can put the token over here.
For a different website,
it has its own local storage.
For a third website,
it's a quick local storage.
Local host 3,000
or eventually notesapp.com
that in the browser,
the local storage will keep the token over here.
Harkirat will keep the token over here
in my Chrome browser.
## [73:00]
In my Incognito,
it will not be there.
In my Brave browser,
it will not be there.
But because I logged into my Chrome,
in my Chrome,
I have this token.
So, what should happen is,
as soon as you sign in,
you get back a token from the backend.
local storage.setItem token,
whatever name you want to give.
So, local storage in this browser,
on this browser,
for this user,
store this token at the token key
in the local storage.
So, here is the token,
that will get replaced with
whatever token I got back
during the sign in process.
Sign in during the time,
I have a token.
I dumped it into local storage.
Why?
Because eventually,
the user will get redirected
from the sign in page
to the notes page.
## [73:30]
Right?
After I do a local storage.setItem,
I will send the user to the next page.
Now you go to the main notes page.
You have signed in.
Now you go to the main page.
On LinkedIn,
after you sign in,
you go to the feed page.
On our website,
after you sign in,
you go to the notes page.
So, the user will be redirected over here.
And now,
both the requests that we are sending
are now authenticated.
Both those endpoints are now
authenticated.
The slash note post,
the slash notes get
are both authenticated endpoints.
Along with sending the request,
I need to send a header,
which is as simple as
local storage.getItemToken.
During sign in,
my local storage might all be here.
And now,
even if I refresh the pages
a hundred times,
even if I close my laptop
and open my laptop,
even if I close my browser
and open my browser,
## [74:00]
it is persisted in the local storage.
That is why,
on Claude,
if you log in once,
you can, you know,
you're logged in forever.
Unless, you know,
sometimes there's expiry on these tokens,
rather than that,
you're logged in forever.
Same on our website.
I mean, local storage might all be here
after sign in.
As soon as you signed in,
after the submit button,
you have the sign in button.
As soon as that happened,
we sent a request to the backend,
we got back the token,
dumped it to local storage.
Now,
every time you go to this page,
we will get that token
from the local storage
and send it to the backend.
Both in the get to do's request
as well as in the post to do's request.
And here I think
third argument to that.
I think I could be wrong
that in get request
the second argument
## [74:30]
has the headers key.
I could be wrong actually.
Might still be the third one.
Let's,
we can't see.
We should just google I think.
But I think
that in get request
because there's no concept
of a body in a get request,
the second argument itself
you can put the headers.
But post request
when the second argument
is the body,
then the third argument
is the actual headers.
I could be wrong,
so we'll see which one of these is true.
But now,
both the add to do requests,
we're sending the token
that we got during the sign in process.
Sign in when the token
Milaos ko local storage me dal diya.
Now when you reach the notes page,
when you're adding a to do,
we are sending that same token
that we got during the sign in process.
## [75:00]
When we open the page
for the first time,
this function gets called,
we are sending that token along.
Let's see if this works or not.
Now,
one more thing I have to do
is index.js main jaake,
you know,
serve the other two pages as well.
So,
on slash sign up,
let me serve sign up dot html.
On slash sign in,
let me serve sign in dot html.
Now,
let me in on node index dot js.
Let me start off
with the sign up page.
On the sign up page,
let me keep the network
tab handy.
Let me log in as a new user,
Harkirath 2.
Password is also Harkirath 2.
Let me sign up.
Sign up ho gya.
I came to the sign in page.
## [75:30]
There is a problem.
Yahaan peh,
this should say sign in
and not sign up.
But other than that,
the user did sign up correctly,
it seems.
I got redirected to the sign in page.
Yahaan peh bhi,
Harkirath 2,
username,
Harkirath 2,
password.
Let me click on sign in.
Abaya 403 response,
matlab,
incorrect credentials.
Ab,
maybe the password that I put
was something else.
Let me go back to the sign up page.
Let me log in as a third user,
Harkirath 3.
Let me copy it,
paste it,
sign up.
Let me confirm,
sign up may,
payload may,
oh,
oh,
my bad,
right?
Dot value,
dot value.
Sign up may be,
sign in may be.
## [76:00]
Hopefully,
you guys saw this before me.
Document,
document by ID,
password,
dot value may actual
under ki value stored hoti,
right?
So let me restart,
you know there was no need
to restart,
sign up.
Now let me log in as
Harkirath 5,
Harkirath 5,
sorry,
let me sign in as Harkirath 5,
same username,
same password,
sign up,
sign up ho gaya,
redirected to the sign in page.
When I was signing up,
the payload may I send,
username,
Harkirath 5,
password,
Harkirath 5.
Preview may I got,
response may,
I chubh gaya
because I got to the new page,
but I probably would have
gotten a message like,
you know,
successful sign in so on and so forth.
Now let me log in as the same user,
Harkirath 5,
password Harkirath 5,
let me click on sign in,
and now I get redirected
to the landing page,
and in my local storage,
## [76:30]
token dekho,
ek JWT token bann gaya.
I had replaced it with ASD,
ASD, ASD.
Now,
when I signed in,
when I click on this button,
what logic runs?
Sign in pay,
this logic runs.
Sends a request to the backend,
gets the token from the backend,
stores it in the local storage.
So yaha pe,
this variable gets overridden
to the new token.
If I sign in again,
as you saw,
this token changed.
Now,
I see Harkirath 5's data,
he has no notes right now.
Let me create a new note for him.
Click on create new note.
Refresh.
I see a weird object now,
refresh khannege bad.
## [77:00]
Because,
one thing that changed was,
back in my index.jsp,
I return user notes,
which is an array of objects now.
It is not an array of strings.
So on the front end also,
when I get all the notes,
notes of i.note may actually note open.
Notes of i will be,
now something like this,
username,
Harkirath 5,
and you know,
note,
go to gym.
So I don't know the note key.
Then it says object,
object over here.
So the front end needs to change a bit.
Now if I refresh it again,
I see ASD,
ASD,
if I create a new one,
## [77:30]
go to gym,
I see two of these.
If I sign up again,
there should be a logout button here,
which should do nothing,
it should just clear the local storage.
Local storage say nikaal do.
If I sign up again as a new user,
Harkirath 6,
and you know,
Harkirath 6,
sign up,
sign in,
this user has no notes right now.
Let me create a new note for him.
Harkirath 6,
note 2.
Harkirath 6,
note 3.
Great.
Now,
let me sign in back as Harkirath 5.
I see Harkirath 5K notes.
Let me sign in back as Harkirath 6.
I see Harkirath 6K notes,
so on and so forth.
So now,
our notes app is no longer restricted to one user,
but you know,
is a multi-user authentic rate application using
## [78:00]
JWT plus local storage.
Is there another way to do it?
Yes.
What is the other way?
Cookies,
which is a whole different discussion
if we need to get to,
we can get to.
Most websites do use cookies.
Most of them,
some do,
some don't,
there are pros and cons,
but there's a video by Ben Awad,
I think,
which is a really nice video on this debate.
Cookies versus local storage.
At least,
there's a tweet,
if not a video,
as to why,
you know,
yeah,
this one,
many years ago.
Yes,
storing your token of storage is valuable excesses,
but how do you have it?
Exactly.
So,
some people say,
cookies are better than JWTs
for some X, Y, Z reasons,
## [78:30]
but that isn't necessarily true,
because Joe Akadi vulnerability
exists in JWTs,
also exists in cookies.
Either way,
you know,
they're almost equally bad,
but cookies are a slightly better UX,
but if you have a vulnerability
in your backend,
either way,
you're going to get screwed.
But we can discuss what cookies are
in the next class,
if need to be,
we can skip it also.
It is another way
to do authentication
is probably a very clean way,
but you know,
why is it clean?
What exactly does it do?
It's something we can discuss
in the next class.
Do we understand everything?
Let me push this code.
100X bootcamp.
So,
14th March,
## [79:00]
Notes app,
Anoth is one of the repos.
I'm getting another repo.
14th March,
Notes app,
Auth,
which is the authenticated one.
Public.
Create a new short variable.
How about effective guacamole?
Oh, I think I'm good.
Git add dot,
oh,
Git add dot,
Git add dot.
Added Auth,
Git remote add origin.
That is this one right here.
All right.
This is the second repo
which has the code
for the authenticated Notes app
and not the unauthenticated ones.
## [79:30]
Hopefully,
you guys now understand
both the authenticated version
and the unauthenticated version.
Next week,
we're going to start databases.
Are we good to go with,
you know,
can you create now
a to-do application
for multiple users?
Cool.
Beautiful.
Any more questions
you guys have for me today
before we wrap it up?
All right.
We'll start off with,
can you figure out how
stateless and state
full authentication works?
Yeah.
So,
what we've done over here
is stateless authentication
which basically means
this one line of code
## [80:00]
where go?
Oh,
guys,
sorry,
before I answer any questions,
there is one very important detail
I forgot
which is the auth middleware
there is one very big
bad thing about this code base
which is
code repetition.
There's a lot of logic
that is repeated.
What do you do
when logic is repeated?
You create a function for it.
But specifically in this case,
you create a middleware,
you create a middleware.
Let me create a new file
called middleware.js.
Where I'll make
a common middleware
## [80:30]
that will do the authentication checks.
So,
function auth middleware,
do you remember how to write middleware?
There's a request,
a response,
the next function
and all of this logic
of extracting the username
from the token,
I will move over here.
Kiar,
token read kawo header se,
if not token return kawo early,
decode the JWT,
get the username,
if not username return early,
if everything is correct,
only then call the next function.
I will apply this middleware
to both the authenticated endpoints,
you know,
yeah,
these two endpoints.
These two endpoints
should be clean.
Endpoints need to be clean.
It is our job as a developer
## [81:00]
to make sure
that control only
reach is over here,
if the user is authenticated.
If not,
the middleware
that I've defined over here
should early block it,
which it is doing that.
It is getting the header,
checking the token indexes,
decoding the tokens on and so forth.
Sab kut sahih hai,
uske baad hi next call kar kakha hai.
So,
let me,
you can define this middleware
inside index.js at the top.
It is generally cleaner
to describe it
outside in a different file
and export it from here.
How do you export
in JavaScript?
Module.exports
equal to auth middleware.
This will export the function from here.
How do you import in JavaScript?
We have already pata hai.
const auth middleware
## [81:30]
equal to require
dot slash middleware.
Toh,
I've just described it
in a separate file.
If this feels complicated,
feel free to copy this function
and simply paste it over here.
But this auth middleware,
I will apply to both
the authenticated endpoints.
Jahan jahan authenticated endpoints hai,
I will use a middleware.
I will use a middleware.
Why?
Because before the control reaches here,
I need to check,
are you actually a user
who has signed in?
Have you sent me the right token?
And why is this better
than the approach
we were using five minutes ago?
Because there was a lot of
code duplication here and here.
There is one small problem here though.
We ran all of this logic
and then eventually
had access to the username, right?
And ush username ki basis
## [82:00]
we were pushing over here.
Ush username ki basis
we were filtering over here.
Now that username extraction
happened over here.
Username got extracted over here.
But yaan pe toh
my username hai hi nahi.
We are sure
if the control reaches here,
toh hundred percent
the user is signed in.
But ushka username kya hai?
Okay, let me do this logic again then
to get the username.
If I am checking in the middleware,
kya are you logged in or not?
And then after
I come to know that
you are logged in control
which is here,
I am again doing the same thing.
Then code ko fit se doh baran karo
to get the username.
Of course not.
So, this will take us back
to the definition of middlewares.
Not these ones,
but these ones.
## [82:30]
What is a middleware guys?
In express,
middleware refers to the function
that have access to a function
request object,
response object and the next function.
In the application request response cycle,
middleware functions can perform
a variety of tasks such as
modifying the request
or response object.
This is the same thing.
## [83:00]
Thank you.
## [83:30]
Ending the request response cycle early.
We are doing that.
In the middleware, if the token is not present, we end the request response cycle early.
We don't call the next function.
We don't pass the request target.
Same thing over here.
We are doing point number two.
Calling the next function in the middleware.
We are doing that also.
If everything is correct, we are calling this.
But we never saw the first thing.
Modifying the request of the response object.
The middleware can modify the request object.
Request.username equal to
## [84:00]
The username it was able to extract after doing 10 lines of code.
It can dump it to the request object.
And the next handler, which is this guy right here,
will have access to it in rec.username.
Same thing over.
Because auth middleware is called,
and middlewares have the power of
modifying the request response objects.
We use this power,
and we modified the request object,
and dump the username over there,
so that we don't have to rerun this logic to extract the username.
So, here we have to get the username of the user,
which is the same lines of code repeated again.
And hence, you will very commonly,
## [84:30]
open my GitHub, open half the repositories,
you will see this one,
and only middleware that you will probably write during your next five years of your career.
Why?
Because this is the auth middleware,
which almost always looks like this,
which is get the header,
decode the header using JWT,
and, you know,
update the request object with that username,
so that the next handler has access to the username,
and then everything else is the same.
So, this is the right code for, you know,
well, the last one was also the right code.
This is more cleaner code for doing the same thing.
Let me just make sure everything is working.
Should be fine.
Git add dot.
Git commit dashm.
Added the auth middleware.
What did I change this time?
I actually added the authentication middleware,
## [85:00]
which is how you should be protecting your authenticating endpoints,
by just protecting it through a middleware,
and not rewriting the logic again and again here at the top.
Added middleware.
Oh.
All right.
That code should also be on GitHub.
Now, let me look at all the questions.
My bad.
Your question was stateful versus stateless applications, right?
So, now,
JWTs are known as stateless.
Why?
Because this token sort of holds your username, right?
We are able to extract the username.
Stateful authentication is,
## [85:30]
this token is actually stored in a database.
We use JWTs,
but if let's say I put the restriction that you can't put JWTs,
so what you can do is,
during sign-in,
create a random token,
you know,
a very random token,
math.random,
okay,
and then just store it with the user.
Yaha pe,
username, password,
and tokens store lo.
Okay,
this is stateful authentication,
and there are a bunch of benefits of stateful authentication.
The biggest one I mean,
you can revoke tokens.
Yeah,
token ko,
yaha se delete karthagui,
front end pe,
user ke pas token tha,
that remains invalid.
JWTs,
that is not true,
because whatever JWTs the user had,
in this case is sort of perpetually alive.
Once the user signs in,
as long as they have the JWTs,
they have access to their resources,
## [86:00]
which is bad,
because if your friend gets access to your laptop,
and they got your JWTs once,
they have access to JWTs forever.
For example,
you know,
we hired,
a third company,
hired a fourth employee from a fifth company,
and that company,
before he left that employee,
he extracted the JWTs from that company,
and then he joined the third company,
and now,
because that JWTs is perpetually alive,
they did not have stateful authentication,
even though he doesn't have access to that portal anymore,
his password has been changed,
he still can,
you know,
get a lot of data from that company,
because,
you know,
he has a JWT,
which is perpetually alive,
which is why,
full authentication is slightly better,
for revoking these,
you know,
tokens from time to time.
But there's a downside,
the downside is,
if you have a stateful token,
## [86:30]
then,
in the auth middleware,
you will actually have to hit the database to,
match the tokens,
which becomes problematic,
which is why there's this concept of,
you know,
access keys,
and refresh keys,
where refresh keys are stored in the database,
access keys are stateless,
and most of the times,
you use access keys for like a day,
and then after a day,
the access key,
gets,
becomes invalid,
and then you use the refresh key,
you send one request to the database,
create a new access key for the user,
and go from there.
So,
you have most sort of,
ideal middle ground,
between stateful and stateless,
when the user signs in,
you give them a stateless,
as well as a stateful key,
and then the stateful key is used once a day,
stateless key is used throughout.
So,
less database calls,
still you can evoke tokens from time to time.
How is JWT doing a digital solution?
What is a digital string,
## [87:00]
that is checking in the JWT sign?
Oh,
how is a longer question,
how does the JWT,
you know,
whatever,
protocol works under the hood,
but what is that third key,
it should be obvious,
right?
When you sign in,
JWT.sign,
if there was no second argument here,
then username,
username will be signed the same in Claude,
and in my case also.
When I create my notes backend,
I will call JWT.sign with my own password.
Claude people will have their own Claude,
## [87:30]
Sam is bad,
ugly,
that way the JWT that they create,
for the same username,
will be different from my JWT.
So,
it is like the encryption key,
even though again,
this is not encryption,
but this is the key that you have used,
to encrypt,
or in this case,
sign this payload,
and the same key in the middleware,
you are sort of using,
Harkirat 1, 2, 3,
to decode,
that this is only the developer of the website,
I have this key,
I am using this key to sign,
I am using this key to verify,
and you know,
anyone else cannot create the same token,
for username Harkirat,
if,
you know,
there was no second argument here,
and you know,
if that was all that was needed,
then I could always,
## [88:00]
you know,
do a username Zuck,
get the token,
and hit Facebook endpoint,
to read his messages,
I can't do that,
because I don't know,
Facebook's secret is what is,
that Zuck is God,
something like that,
this is my website's password,
that I use to sign,
as well as verify,
that is why,
you know,
a specific payload is signed,
using a,
call it a password,
call it a secret,
and then it is decode,
also using the same password,
or the secret,
that is what the second argument over here is,
login with Google,
login with,
you know,
meta,
login with the GitHub R,
this is a whole different discussion,
on what OAuth is,
and how it works,
in fact,
you know,
MagicLinks,
OTP login,
are all different discussions,
that you know,
we can get into,
if need be,
there are ways to do it from scratch,
## [88:30]
there are libraries,
that you can use to do it,
for example,
you know,
PassportJS is a very popular one,
that you will see in NodeJS,
NextAuth is a very common one,
you will see in NextJS,
but,
if you will not use these only,
whenever you do feel like,
adding login with Google,
or login with Facebook,
you can hide the complexity of OAuth,
these libraries do most of the things for you,
that's a whole different discussion,
on how OAuth works,
and how Facebook exposes OAuth,
so forth,
what if someone has a username and password,
they can sign in,
do we need OTP,
or something like that,
how to add extra security,
yeah,
I mean,
if someone has a username and password,
then you have a bad security practice,
but yes,
that's what Binance does,
even if someone has a username and password,
when you withdraw funds,
## [89:00]
they do send you an OTP,
and you know,
how do you think it should happen,
go to my,
the video where we created one AI,
or you know,
where we have implemented login using OTP,
in which case,
you know,
there is no password,
there is passwordless login using OTP,
and you know,
figure out what we've done over there,
it's just one extra step,
the user puts a username and password,
we send an email to them,
and then there's another second endpoint,
that they need to hit,
to actually sign in,
so there's like one endpoint,
to sort of partially sign in,
and then the second endpoint,
to actually sign the user,
where we take the OTP,
you know,
from them,
and then verify cases,
the same OTP that we send to them,
so on and so forth,
all right,
assignment,
approach would put something,
## [89:30]
and I would just,
you know,
create any full stack application,
you know,
most CRUD applications,
now you can create within memory DBs,
after next week,
you'll probably start to write real backends,
but you know,
after we learn MongoDB,
whatever,
but even if you want to do it right now,
you can think of any application,
like most of,
even think of LinkedIn,
you can create LinkedIn,
you can create a weird version of YouTube,
if you want,
these two come to my mind,
because these are the two projects,
that the school people are doing,
after learning similar things to you guys,
so you know,
very simple projects to build,
in fact,
if you want,
we can post those videos,
if they help you practice,
creating LinkedIn from scratch,
creating YouTube from scratch,
the only extra thing there is,
school people use Postgres plus Prisma,
and we have not yet learned that,
so that part might go up,
## [90:00]
other than that,
you know,
these two are makeable projects,
with all the knowledge that we have right now,
Maki Prash would put,
you know,
some more assignment in there,
so what if we give wrong Gmail,
in the,
it is valid,
how does that,
how some website have only extra passive kind of password,
oh,
that is pretty simple,
right,
we'll understand that a little bit more,
when we understand ZOD,
or you know,
input validation,
but that's exactly what you're looking for,
what you're asking is input validation,
## [90:30]
that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
## [91:00]
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and that's exactly what you're looking for,
and how does the backend reject passwords
that are smaller than three letters,
but how do you think it happens?
## [91:30]
It's pretty simple, right?
In your sign-up endpoint,
you know, simply check,
if password.length is less than or equal to six,
then you reject the request with a specific message.
Say something like, whatever.
Increase the length of the password.
So you can do this input validation manually.
Increase length of password, something like this.
This is what you asked, right?
And you know, whether it's email or not,
you can check via EJX,
whether or not, you know,
their username is of a specific format,
has add the rate in the middle,
end with a .in.com.exe,
not ORG, so on and so forth.
But there are better ways to do it also.
The better way to do it is, you know,
using something called ZOD,
which I'm happy to discuss.
It's part of the syllabus,
## [92:00]
we'll discuss it at some point.
But specifically, the problem statement
that you're asking about is input validation,
the answer that is ZOD.
Or, you know, manual input validation,
you'll get it over here.
Cool.
Alrighty, we call it here.
Thank you everyone, have a good night.
We will see you next week when we learn MongoDB,
and then we can start to create projects.
Let me do one project after that.
MongoDB, one project.
React, more projects.
That's going to be the project from here.
Try to wrap up full stack,
hopefully by two more months.
We're at the two-month checkpoint today,
14 months or 15th.
One more month,
two more months,
let's try to wrap up full stack.
So we can get new devops after that.
I'll see you guys next week.
Have a good night, folks. Bye-bye.
