# 20.1 | OpenAPI Spec (Offline)

## [00:00]
supports OpenAPI. With it, you can validate values and types using ZOD. So you will still
use ZOD for validation, but you can also generate the OpenAPI documentation purely because you're,
you know, giving very strong types at compile time. You're telling it, these are the types,
not compile time, runtime, but you get the idea. You're giving it very strong types before defining
your schema.
Now we have a simple Hono application, but we have to write it a different way. You can't auto
## [00:30]
generate an OpenAPI spec file with such simple code. You need to have very strong types so that
whatever is auto generating your code is able to figure out the types and create the final
OpenAPI spec file. For that reason, if you look at the ZOD OpenAPI documentation, you'll see it says
ZOD OpenAPI Hono is an extended Hono class.
Hi everyone, and welcome to the video on the OpenAPI spec.
This is something we've been delaying for a while because this isn't a super useful thing,
but it becomes useful if you're thinking of building a website where you want other developers
## [01:00]
to directly hit your backend servers. I repeat, when do you need the OpenAPI spec? When does
it become important? If this is your backend application, let's say written in Node.js,
and you have a frontend for it. For example, let's say this is binance.com frontend,
this is binance.com backend. The frontend will of course send requests to the backend,
but you might want that if there's a trader somewhere, if there's a trader somewhere,
that trader can directly hit the backend of Node.js without interacting with the frontend. It's a
fairly common use case if this is a trading application, even Zerodha, not even Binance,
## [01:30]
Zerodha, Grow, any trading application, a lot of times needs that traders can directly hit the
backend of the application. Traders should not need to go through a UI and click a few buttons.
When you're building an application like this, when you want to allow traders or anyone to hit your
backend directly, OpenAPI spec becomes super useful. Binance is a great example because if you look at it,
a page like this where they clearly expose, if you want to trade programmatically, if you want to place
an order without going through our UI, you can place a new order by sending us a post request to this
endpoint with this body. When you're building systems like these, where you want to allow other
## [02:00]
developers to directly hit your backend, you want to expose them, your APIs and you know, a very clean
documentation page, OpenAPI spec becomes super useful. Let's see how it becomes super useful.
Before that, why OpenAPI spec? Why do you need this? What does it provide? Let's say this is your
Node.js express server. What if you could create a single file that describes every endpoint of yours?
I repeat, you have written a bunch of express logic over here, app.get, app.post, app.put,
app.delete, but you don't want other people to look at your code and figure out your endpoints.
You want other people to look at, for example, a documentation page like this, which clearly shows,
## [02:30]
yeah, this server exposes a /api/v3/orderendpoint, /api/v3/orderdeleteendpoint,
/api/v3/openordersendpoint, so on and so forth. So what if you could write this all in a single file?
Yeah, there is a get route, which takes a query param and returns something like this.
What if you could describe all of this in a single file and give it to the developers,
the traders, ebhai, yellow. This is our endpoints that we support. Please send us requests on these
endpoints. This is what we support in a single file rather than creating a page like this,
a single file where you describe all of this. Hakirath, why a single file where I describe
## [03:00]
all of this? Why not just give them a documentation page like this? Because if you have this single
file that has all of your endpoints in a certain format, you can always auto generate a
documentation page like this. In fact, I can almost guarantee that this page is auto-generated. All of
these docs that you see come from a single either open API spec file or a different spec file,
but usually the goal is, if this is your backend, you expose all of, not expose, you just write down,
this is the structure of my backend. There is a get endpoint /api/v1/order,
which takes a query parameter, returns this thing, describe all of this in a single file,
and then you can always auto-generate documentation pages, auto-generate clients, we'll get to what
## [03:30]
clients are, but that is one of, open API spec is one of such ways to write everything in a file.
When you create a backend, it's very hard for other people to know the exact shape of your routes.
What is, is there a get endpoint, a post endpoint, what route should I hit?
Wouldn't it be nice if you could describe in a single file the shape of all of your routes?
For example, if you go to some server.100xf.com/todo?id=1, it returns you
to-dos that looks something like this. It gives you a random to-do with a given id.
What if you could describe this in a file like this? Here, if you hit the
/do-dos endpoint on a get route with a query parameter, it returns this.
## [04:00]
If you have the single long file that lists all of your routes, you could, if you are able to
create this file that lists all of your routes, right now I've only listed one, let's say you list
all of them. You could auto-generate documentation pages, you could auto-generate clients in various
languages, we'll get to what clients are, so feel free to know this one. Let the world look at your
API routes shape without actually opening your code. Binance hasn't shared their express code with the
world. They have shared, this is the routes that the express code has. If you want to hit them,
feel free to hit them. This is the security vulnerability, then anyone can look at the API routes.
You can anyways look at these routes. If I go to binance.com, it is banned in India right now,
## [04:30]
the front end, but if I go here and click on a trade, like the button that says trade, or you
know, I go to a different exchange, I go to backpack exchange, for example, and I click on this button,
I can always inspect where does the request go out. So this isn't a security bug. They are just
exposing, these are our endpoints, you can hit them. Of course, send me some credentials of yours along
with it, your cookie or your JWT, so I can identify you, but there's no security vulnerability here for
them to expose this to the world. Let's AIs know how to hit your APIs in a single file without sharing your
code with the AI. Another big benefit is if you go to chat.openai.com or, you know, any element,
if you try to create a plugin or talk to it, the AI can look at this file and understand that this is
## [05:00]
the get endpoint, post endpoint, put endpoint, so on and so forth. And this is the shape and the AI can
send a request to your backend. So if you want to create agents ever and you want to tell the
agents, okay, these are the endpoints that we support. You can either give the AI agent this
documentation page or just give them a single file that has all of your routes. The agent will
immediately understand that these are the routes that I support. OpenAPI spec became popular when
chat GPT plugins came and they expected whoever is writing the plugin, wherever the backend is,
they expose that openAPI spec file. So that is another use case. If you have seen this page at
all ever, the swagger page, this is also an auto generated page. If you have this file that exposes
## [05:30]
all of your routes, you can in a single command generate this page that gives you a postman like
interface in your browser. We will create this in the last slide. So if you don't understand this,
it's fine, but it gives you like a page where you can see all of your endpoints, expand this,
actually hit the endpoint without using postman. We'll get to this when we reach the end of the
slides. So these are the benefits of using the openAPI spec. This is why openAPI spec. Let's
look at openAPI spec file really quickly. That'll actually clear a few things out for you. I have
just created a random single file over here, right? Let's look at an actual openAPI spec file. This is
a good reference at the end of this slide. This is the ListMonk project by Kainath, who's the CTO at
## [06:00]
Zerudha. They have a project called ListMonk. They want a very similar use case. We want people to
directly hit the backend without going through a UI. So they have created this collections.yaml
file. If you look at this file, it says, this file uses the openAPI spec version 3.0.0. This is one
of the servers that you can hit. This is the base URL. Of course, this changes in production. In
production, it will probably be something like api.listmonk.com. Some metadata, some tags,
feel free to ignore. The most important thing is paths. They say here, the backend has a slash health
endpoint, which is a get endpoint, which returns responses of 200 status code with description that
## [06:30]
looks like this and content, which is JSON, which, you know, has a property called data, which is of type
boolean. This is the single endpoint that they expose. What is another endpoint they have exposed?
A slash config endpoint, which is also get endpoint, which also has a response that looks like this.
The data for this is a little more complicated. The data for this one was fairly straightforward.
It returns a true or false. If you go to, you know, api.listmonk.com/health, which is the
first endpoint over here. The data that you get back is a simple boolean, true. Okay. The backend
## [07:00]
is up. If you go to slash config, the data that you get back is a little more complicated,
which is why it has been referenced to a schema. Okay. If you hit the slash config endpoint,
of course, this is not the exact URL, but if this works, then if you hit the slash config endpoint,
you will get back data that looks something like this server config is described at the end.
That's why it is an object, which has a property called data. So, you know,
if it looks something like this, let me open this on the side, let me
JSON validator, something like this. It will have a field called data,
## [07:30]
which will have a field called messengers, which will be of type array or string. So, you know,
messenger one, another array, and then langs, which probably is the languages that they support,
English, Punjabi, you know, Chinese, so on and so forth, and so on and so forth. Like,
they describe, if you hit the slash config endpoint with a get, this is the description of this endpoint,
returns the general server config, and what is the response that it returns? It returns a 200 status
## [08:00]
code, the content of which are of type JSON, and the data is referred at the end of the file.
Eventually, we will be creating our own open API spec file. So, if this feels a little complicated,
don't worry, we will be creating our own. I just wanted to show one open API spec file in
production. As you can see, it's a very long file, does not end, 4,000 likes, and that will happen.
Whenever you want to put all your endpoints in a single file, of course, it will be a very long file.
And what is the benefit now of maintaining this file? Given they have a file that exposes the shape
of all of the endpoints, I repeat, this file exposes all of the endpoints. There is a slash health
## [08:30]
endpoint, slash config endpoint, slash lang, slash any language endpoint, slash dashboard, slash charts
endpoint, slash dashboard, slash counts endpoint, all of the endpoints they have exposed here. This is not
their express file. This is a simple txt file, simple YAML file, which states, these are our endpoints.
If you want, you can hit them. The beauty of this is, you have all of this in a single place,
you can run a command and generate a very nice documentation page like this. What is the
documentation page? It has just all of the endpoints exposed, right? If you send a post request here,
this is the body that you can send. These are the parameters that you can send. This is the response
that you will get back. And that is so clearly described here. If you hit the slash health endpoint with
## [09:00]
a get request, this is the response that you get. So given this file, it's very easy to auto-generate. What do I mean when I say auto-generate? I mean, run a command,
and get a very nice documentation page for yourself. That is the benefit of using the OpenAPI spec.
The OpenAPI specification is a standard language, language agnostic interface to restful APIs,
which allows both humans and computers to discover and understand the capabilities of a service without
accessing the source code. This much is great to understand the power slash use case of OpenAPI spec.
It is a standard standard. What does it mean? It means you have to follow this. You can't just be like a
## [09:30]
paths. I will call it routes. It is a standard. You have to follow it. If your backend has five paths,
they need to be in the paths endpoint or your paths key, you can't randomly be like,
I will write routes key here. So it is a standard. You have to follow it.
Language agnostic interface to restful APIs. ListMont is written in Golang. We will be writing our code
in Node.js. This file remains language agnostic. This file is like, yeah, tell me your endpoints
that you exposed. If a Node.js code, if a Node.js code, and a Golang code, both have similar endpoints,
they can have the same OpenAPI spec file. If they both actually expose the exact same shape,
## [10:00]
you have get endpoint at slash config returns something. And the other one also has the same
HTTP endpoints. Of course, this will use express. This will use some other Golang
HTTP framework. But if they're exposing the exact same things, then they can share the OpenAPI spec file.
Both of them can use the same spec file, which makes it language agnostic interface to restful APIs.
These are the restful APIs that we've written. This is a language agnostic interface to it. What does
interface mean? A place where it's written clearly that these are the endpoints that we expose.
For both humans and computers to discover and understand the capabilities of a service without
accessing the code. I don't have to share my Node.js code with you or my Golang code with you. I will
## [10:30]
share this with you. You as a human can read it. We just read that they have a slash health endpoint,
a slash config endpoint. Machines can also read it. You can have a machine that auto discovers,
as in a good idea for a machine is chat GPT. Okay. If you have an AI agent, all you have to give
the AI agent is this file and it will understand, okay, I need to hit the get endpoint to, you know,
get back a certain response. This is how if you asked chat GPT, what is the weather right now?
It is able to hit a weather API because whoever is the owner of that weather API, you know,
let's say it's called weatherapi.com. Whoever is the owner of this weatherapi.com has exposed
## [11:00]
their endpoints via an open API spec file. That is how an agent can also understand an AI agent,
as in a computer can understand the shape of your backend, allows both humans and computers to
discover the capabilities. When properly defined by open API, a consumer can understand and interact with
remote service with minimal implementation logic. Akirat, again, I'm confused. A consumer can
understand. A consumer can understand. They can read the file. I was able to read the file. I was
able to understand in the backend has a slash health endpoint, has a slash config endpoint. I am able to
understand and interact with the remote service with minimal implementation logic. What does this mean?
## [11:30]
Akirat, how can I interact with them with minimal implementation logic? The answer is in this slide,
auto-generated clients. If you have the open API spec file for someone, right, you can automatically
generate an implementation to talk to them. That is what this line means. A consumer can interact with
the remote service with minimal implementation logic. We will get to this in the last slide. This
is super interesting, but let's defer this part to the last slide. Developed by some company later
donated to someone, yada, yada, yada. That's the official definition. Parts of a spec file. I showed you
## [12:00]
a very complicated spec file. Let's not look at such a big spec file. Let's look at a spec file for a
simple express code base. Okay. This is a very simple express application, import express from express,
const app equal to express. This is a port, app.usexpress.json.
An in-memory array of users. There are two users currently, no need for database, keeping it simple.
And a single endpoint, app.get/users. A single endpoint that is export.
What does this do? It gets the name from the query parameters. So eventually whoever is hitting this
endpoint will hit it something like this, slash users question mark name equal to Akirat.
## [12:30]
Gets the name from the query parameters. And if the name exists, finds the user with that specific name.
That is what this line does. Users.filter. User.name.tool or case.includes name.tool or case. If there is a
match with any one of the names, it returns them to the users.
Else returns the list of users. It should not return. This code should be slightly better.
Else it should return, you know, some null, some errors, so on and so forth. But this is fine.
It returns an array of users who have a name similar to that person. If the user gives no name,
then I guess it returns all the users. Makes sense. So if the user says KR, I want a person whose name
starts with HAR or whose name is similar to HAR, then it should return them all the users whose name
## [13:00]
has is Harkirat, Harpeet, Harman. But if the user gives no filter, then you return them all the users.
Fairly straightforward endpoint. And finally, you listen to the code. We don't have to worry
about the implementation. We have to worry about, given this code, what should the OpenAPI spec file
for this look like? It has a simple single endpoint. So it should be a fairly easy OpenAPI spec file.
This was a very long one, Harkirat. Had multiple paths. But this one has a single simple path, slash users.
So the OpenAPI spec file should be straightforward. And it is, if you look at it, what does it say?
We are using the OpenAPI version 3. Some information, metadata, ignore the paths. We have a slash users
## [13:30]
path, which is a get endpoint. Here is a summary for it. Here is a description for it. The parameters
are, we have a query parameter called name, which is of type string, which is not really required. So
it's optional. And this is a description for it. And the response returns a 200 status code with the
content being an array of type components, slash schemas, slash user. And then at the bottom, we have
defined our user schema. Here, the user is of type object and it has an ID, which is an integer and a name,
which is a string. That is how I would write the OpenAPI spec file for this express code.
## [14:00]
Harkirat, this one looks decentish, but a little difficult. I can write this,
but writing this is going to boggle my head. Are you saying I have to write this by hand?
What if I miss something here? What if ever there is a code change? Users gets a third field called
last name. Then I have to change the OpenAPI spec file also, add another third field over here called
last name. That is a good question. And that is why you usually never write the OpenAPI spec file
yourself manually by hand. You auto-generate it. We'll get to how you auto-generate it.
But let's see the power of the OpenAPI spec file. Let's copy this and let's go to,
## [14:30]
let me create a simple express application, copy all this code, run it locally.
Week with a 20, I guess, I don't know.
NPM init to initialize an empty JavaScript project. Npxtsc-init to initialize an empty TS config. By
the end, I have a package.json and a tsconfig.json. Index.ts file, I'm going to just paste all the
code here from here. Feel free to use Visual Studio code. Doesn't matter. I can open this in Visual
Studio code. Let me actually do that really quickly. File open.
## [15:00]
Uh, 2020 offline. This is the code. And what is the last thing to do? NPM install express at type/express.
Wait for a few seconds and all the errors go away. Fairly simple code base. There's a type error here,
which will be to tsignore for now. Let me run this code and ts3-d to compile it and then node index.js to run it.
## [15:30]
I have it running on local school in 3000. If I
go to local school in 3000 question mark name equal to 123
slash users question mark name equal to 123. It says there is no user whose name starts with or has
123. But if I type John, it tells you there is one user whose name is John Doe. If I type Jane,
it tells you there is one user whose name is Jane Doe. If I type J, then it will give me both the
users because both of their names are similar or like have J in them. That is how the backend runs.
But the backend work here we have done many times. Show me the benefit of the open API spec file.
## [16:00]
Good question. Let's open the open API spec file for this. Let's copy over this code
and let's paste it in the same folder somewhere. Let me create a file called open api spec.yaml
and paste the spec file over here. Okay, so you have all of your actual implementation that you will
not share with the world here. You have your spec file over here that you can share with the world.
It just exposes the shape of your backend routes. Yeah, there's a slash user's endpoint.
It doesn't really share the actual implementation logic. Yes. But what is the benefit of this?
Okay, other than people reading through it. As I said, you can automatically generate clients.
## [16:30]
You can automatically generate documentation pages that look as pretty as this. You can
automatically generate swagger pages that look like this. What is the swagger page? This page right
here. You can create a page like this so that you don't have to hit Postman. Can you show me?
Sure, I will have to Google though. Node.js create express expose swagger page given a open API file.
I'm sure there's an NPM module that just lets you do it.
## [17:00]
There you go. Swagger UI express. I can just add swagger UI express as a dependency.
I just need to ensure it takes a YAML file as an input because right now it takes a JSON file.
How to load a YAML file.
Or I can just convert this into a JSON. Either works. So the good thing about open API spec is
## [17:30]
you can write it in the YAML format. But in case you are confused with this YAML format,
you can also convert this into a JSON format. Let me paste the YAML format here on the left.
And I get the JSON format here on the right. Let me create a open API spec dot JSON file. Paste it.
It's the same as the YAML file. Only rather than the key value pairs looking like this,
they look like this. Name, on, oh, it looks like the wrong one. Copy, paste. There we go.
It looks something like this. Open API version 3.0. Open API version 3.0. The info has three keys,
## [18:00]
title description version. Info has three keys, title description version, so on and so forth. So
it's basically the same thing converted into JSON. And the good thing about the open API spec is you
can create it in YAML, create it in JSON, doesn't matter. It's a specification. As long as there are
key value pairs, it doesn't matter. Why did we convert it into JSON? Because the library that we are using,
which is going to be the swagger UI express expects it to be in JSON format. So that is why we have to
use it. Now, let me copy this code. Let me paste it here from dot slash open API spec dot JSON.
## [18:30]
Let me convert this to a JS file or, you know, TSI and then just export this export
const open API spec equal to this thing. And let me import it here.
And then what is the last thing I have to do? App dot user slash documentation.
Cool. What did I add? I added a new dependency called swagger UI express. The name itself says
swagger UI in express. What is swagger? It is this project that sort of, you know, became very popular
## [19:00]
that basically gives you this UI that looks like this. That is why it's called swagger UI express,
the project name over here. And if you add just this line of code, import your open API spec in the JSON
format. I repeat, this is the open API spec in the JSON format, which has all of your paths. Right now,
we just have a single slash users path. As long as we have that path and we do a app dot use slash
documentation, swagger UI dot serves, swagger UI dot setup, open API spec. It will serve our documentation.
So if I rerun TSI dash VN node index dot JS, you will see the slash documentation endpoint has a
## [19:30]
swagger page. It has a page that looks like this, that exposes all of my endpoints and my schemas.
It tells me the user has an ID and a name, which is an integer. This is a string, but more importantly,
it lets me see all of my endpoints and actually hit them without going to postman.
I can try out my endpoints here. If I give it a name called J, click on execute. It returns me
these two things, very similar to what I was doing in the browser. I can, you know, go to the browser
and do the same thing. But you know, as you know, browser can only send get requests, cannot send
post requests for the same reason we used to use postman. So rather than using postman, you have
## [20:00]
this swagger page that you can just share with the world. These are all of our endpoints. Please
hit these endpoints in case you want to, you know, programmatically access our backend. That is one
way to auto generate something. As I said, you can auto generate UIs that look like this proper
documentation pages. You can auto generate clients. You can auto generate swagger pages like these
with a single file to revise. What did I do? I created a simple backend and I by hand created an
open API spec file for it. I first created it in YAML. Then I converted this YAML into JSON and then I
exported this. You did not create it. You copied it from somewhere. You did not write this yourself.
Are we expected to write all of this such a big thing ourselves? No, you are not expected to write
## [20:30]
it. This gets auto generated from your code. As long as you've written your code, there should be a
way if you use very good typescript to figure out there is a name and a point and what it is returning
is, you know, users which have this shape. So you don't have to write this by hand. We will see how you can
auto generate the spec file. But do we understand the benefit of the spec file? Okay, given we have the
open API spec file for an express server by adding less than one, two and three, less than three lines of code,
I was able to create a page that looks like this. That lets me hit certain endpoints or all the
## [21:00]
endpoints of the backend. As I add more endpoints here, let's say I introduce another endpoint called
app.post users. And I do update it here as well in the open API spec. Let me update it by hand for
now. As I said, you don't always have to update it by hand, but let me for now do it. Okay, there is a
post endpoint as well. Now, if I read on it, I see a get endpoint. I see a post endpoint that I can hit
as well. If I try to hit it, again, the implementation part of the get and the post is the same.
So, you know, it'll do the same thing. Give it a J, it'll return me an array, but you know, you can get more complicated.
You can change the parameters, you can have something in the body, so on and so forth.
Right now, the post endpoint, you know, doesn't really access the body, but yeah, you get the
idea. As your project becomes bigger and bigger, so does your open API spec file. And that is exactly
## [21:30]
the reason why the list of open API spec file is so huge because it has so many endpoints. Cool.
That is slide number three, the parts of the spec file, specifically the parts you have to focus
on is all your paths and all of your schemas that are associated to paths. The endpoint for slash
users returns a user schema, all the reusable things you throw over here so that, you know,
you can use them across various endpoints. For example, I just introduced another endpoint over
here, right? I introduced the post endpoint. I can reuse all the items in this area are going to be of
## [22:00]
this user type that I can describe separately here. I could have totally be like, yeah, the type of
this is going to be, you know, this, but that's just, you know, repeating the code again and again,
I will have to write the same thing in two places, which is why it's generally a good idea to just
extract everything out into schemas and then, you know, reuse the schemas everywhere. So what are the
two things to learn? Schemas and paths. Paths are all of your routes. Schemas are all of the shapes
of the inputs, the outputs that you want extracted out so that you can reuse them in various paths.
That is the parts of an open API spec file. Okay, Akhirath, extremely complicated file that you can
## [22:30]
create. I don't want to create it myself. I want to write my backend code. I want
someone else to create it for me. I want it to be auto-generated. Seems extremely
unoptimal for someone to, you know, write this by hand. They will make a mistake while writing it
and then, you know, the open API spec file will be screwed. That is true. How to create a spec file?
You can either write it by hand. It still happens. If I'm not wrong, this one is actually created by
hand, believe it or not. I don't think this is auto-generated yet. At least it wasn't up until six
months ago. Might have changed now. For a lot of people, write it yourself, like by hand, look at the code
and then write the endpoints here. Not the best idea in the world. Auto-generate them from your code.
This is actually very easy in a language like Rust, where, you know, the types are so ingrained and so strict throughout.
## [23:00]
Okay. Everything needs to have a described type. So you don't have to do much. You just have to
add a treat and you immediately get the open API spec. That is how it happened at backpack. Backend
was in Rust. And if you look at the documentation page here, back exchange docs, this documentation
page was auto-generated from an open API spec file. This one right here, as you can see,
very similar, you know, get balances, get deposits, send a call to the specific endpoints, so on and so
forth. So in a language, if you're using Rust as your backend, then it'll be very easy for you to
introduce the open API spec file. Slightly harder in languages like Go and this should be JavaScript.
## [23:30]
Go and JavaScript because it's like, yeah, the types aren't so ingrained in the code base,
which is why you usually have to add something extra. Usually, whenever you're writing your code,
right, you have to add something extra. Okay. What is the extra thing you have to add?
Something like this. You have to go something like this. Okay. Given this endpoint,
this is a get endpoint for the slash users route. Um, the input is, you know, whatever path,
which is takes a name as input, which is a string, and then output, so on and so forth. Like you have
## [24:00]
to be very verbose while defining all of your endpoints. You define your endpoint and you define
some code on top or some comments on top. These comments automatically generate the open API spec file.
This is one way of doing it. Every time I'm writing an endpoint, whoever is the developer writing the
endpoint, it is their responsibility to make sure that the comment is also updated. If they change
this to, you know, to accept name and age, then they need to update this comment as well, because
the open API file, this file right here is generated based on this comment. This is one way of, you
know, auto-generating clients. This isn't auto-generated. This is just you, rather than writing it here,
## [24:30]
writing it over here. That is correct. This is not really auto-generated. Auto-generated is here and I
write nothing extra. Given this code, somehow we are able to generate this file. This is actually a very
tough problem. It might feel very easy. This is the code right here. Why can I not understand,
like go through the code? Why can't an algorithm not read the code and figure out and create the open API
spec file? And the answer is, as I said, unless you have very strict types everywhere, which we don't over
here, it'll be very hard to purely based on extracting the code, figure out the inputs and the outputs,
which is why you can actually, you know, use code bases and libraries that let you auto-generate code.
## [25:00]
In fact, in cohort one, we use a library called TSOA that lets you add TypeScript annotations. So things like, you know,
add route. If you've heard of annotations, if not, that is fine. This video will be uploaded to cohort two.
It covers in fairly detail, how to add annotations to TypeScript and how you can use them if you're
using the TSOA library or HONU has a native implementation with ZOD. If you remember, HONU is
a framework that lets you do HTTP, such an HTTP framework, very similar to Express. And it has an
implementation. It says, if you want to use the open API spec, just describe your schemas very strictly
using ZOD. And I will take care of generating the open API file. That is another thing you can do.
## [25:30]
There are, I mean, there is no right or wrong approach. The comments approach is also right.
Using annotations like these and using something like TSO is also right. You can also do it natively
and express. This also will require you to, you know, be a little more verbose when writing your
endpoints and, you know, describe things like this, or you can use the open API. So feel free to choose
what is more, you know, like what serves your use case better. Generally, if you have a use case
where your backend is an open API spec, you will use Rust or, you know, a language that is more type safe or
more specifically not type safe, has very explicit types everywhere. So it's very easy to generate an
## [26:00]
open API file versus in Golang and JavaScript or TypeScript. It's slightly harder. This we have
covered in cohort one. There's a cohort one video if you want to do it this way. If you want to do it
using Hono, then that is what we will discuss in this slide. Yeah. How can you use Hono plus ZOD
plus the open API spec and, you know, create a backend which will auto generate this open API file.
Let's get into that next. All right. Let's get to the real coding bit now. Let's understand how can you create
an HTTP endpoint with auto-generated open API spec using ZOD open API. Hono folks realize this is a
## [26:30]
common pattern and, you know, might be good to provide this out of the box so that all you have
to do is write some code. You don't have to write any extra, you know, documentation, any annotations.
You just write some code and that auto generates the open API spec file. Let's see how they do it.
Firstly, you have to initialize a simple Hono project. Let's do that first. What was the way to
initialize the Hono project? If you remember from the Cloudflare classes, it's NPM create Hono at the rate of latest.
So let's create a fresh Hono project. Call it week 20 offline 2. Any framework runtime is fine.
## [27:00]
I mean, Node.js is also fine, but let's stick with Cloudflare workers because that's the one
that we're most comfortable with. Let's install all the dependencies and use NPM is fine for now.
If you should use BUN or YAN and let's open week 20 offline 2 in Visual Studio Code.
Now we have a simple Hono application, but we have to write it a different way. You can't auto-generate
an open API spec file with such simple code. You need to have very strong types so that whatever is
auto-generating your code is able to figure out the types and create the final open API spec file.
## [27:30]
For that reason, if you look at the ZOD open API documentation, you'll see it says ZOD open API
Hono is an extended Hono class that supports open API. With it, you can validate values and types using ZOD.
So you will still use ZOD for validation, but you can also generate the open API documentation
purely because you're, you know, giving very strong types at compile time.
You're telling it, these are the types, not compile time, run time, but you get the idea.
You're giving it very strong types before defining your schema or before defining your route.
## [28:00]
So the open API file is generated automatically. Too much jargon? Yes, I agree.
Let's get into the code. The code says, if you want to create a route,
you should first describe what the inputs are. Is it a query parameter?
Is it a body? Is it a header? What the outputs are? What does the route return to the user?
And then finally you create your route. Okay. This is the method. This is the path.
The request has these parameters and the response. There's just one response,
200 status code, which has this schema. You write this in a highly verbose fashion.
## [28:30]
What do I mean when I say verbose? I mean, you have to write a lot of code
so that by the end of it, your open API file is automatically generated.
Finally, when you've written this route, then you create a new open API Hono app.
You do not create a new Hono app like we did over here.
You use the extended class called open API Hono. You create an app using it.
You describe all of your routes over here.
For example, you know, there's the first route that we've written.
We might have more routes in the future.
And then you say, bro, all the documentation is exposed on the slash
dock endpoint with some extra metadata information in the open API spec.
Version is 3.0 and the title is this, so on and so forth.
## [29:00]
So let's write this code and understand this a little bit better.
There are a lot of moving parts to this. This is very verbose.
Open API spec is not the best thing to write in TypeScript because you have to write a lot of code
for a single endpoint. A single endpoint that should have been, you know, fairly straightforward,
you know, whatever, c.json and then just return the user details.
Now becomes highly verbose because you have to tell what is the input,
what is the output and, you know, use zod to define that very strictly.
Let's see what that means.
Number one, let's install the dependencies.
We have a @Hono/ZordOpenAPI, so let's add that dependency.
Do we have any other dependency? No, we don't.
## [29:30]
Once that is done, let's clear this and let's start from the top.
We first have to describe the inputs for our route.
So we say, import Z, not from Zord this time.
Usually we've done this, import Z from Zord and we used to define the types.
Now we have to import Z from @Hono/ZordOpenAPI.
Describe your input schema, whenever my first endpoint is going to have schema that looks like this,
const params schema equal to Z.object.
It'll have an ID, which is a string with minimum length, one maximum length, 10th, let's say,
and .openAPI. Describe, open API file, let's call this name ID and it's present.
## [30:00]
Where is it present? Is it present in the body? Is it present in the path?
It is present as a query parameter, not even query parameter.
It's just present in the path over here, slash user slash ID.
And if you want, you can give it an example as well.
That will appear in the open API spec file.
If not, that's fine as well.
This much code is just for the inputs from the user on the route.
This much code is just to describe the inputs that the user will give in routes.
What do we have to define next?
The output schema.
## [30:30]
What does the endpoint return?
Const user schema equal to Z.object.
Again, I'm just copying it from here.
I don't know this from memory.
It would be nice if I did.
It gives me some options, name, age, and then maybe ID,
which is again Z.string.min1.max.
It's just a little bit more.
It's just a little bit more.
It's just a little bit more.
It's just a little bit more.
It's just a little bit more.
It's just a little bit more.
It's just a little bit more.
It's just a little bit more.
It's just a little bit more.
It's just a little bit more.
It's just a little bit more.
It's just a little bit more.
It's just a little bit more.
It's just a little bit more.
## [31:00]
It's just a little bit more.
It's just a little bit more.
It's just a little bit more.
It's just a little bit more.
It's just a little bit more.
It's just a little bit more.
It's just a little bit more.
It's 10.openAPI.
## [31:30]
Example 24.
I'm missing something obvious here.
Number is not definable to string
because this is a string over here.
Let's make it a number.
Let's keep a string.
There you go.
All right.
Inputs output from the out.
## [32:00]
Okay, this seems extremely verbose.
Should we keep it into a different file?
Maybe.
You can define a separate file called inputs.ts
separate file called outputs.ts
and make this slightly cleaner.
Let me export the inputs from here.
Export const Params Schema equal to this thing.
And then the outputs I can export from another file.
Given that the inputs and the outputs are exported,
## [32:30]
now I can insert the meat of my logic is here.
Here I only write the route handler.
What is the route handler?
Let's look at that next.
Import create route from @hono/.openAPI cons route equal to,
this is similar to, you know, app.get app.post in express.
This is a get endpoint with this path right here.
With the request being of type Params Schema, which comes from dot slash inputs.
And the response is, we only have one response, which will be a 200 status code.
The content of which is of type JSON.
## [33:00]
And the schema of which looks like the user schema, which comes from the outputs.
And if need be, or this might be necessary to give it a description, get the user's details.
This is how you can define the first route.
You can call it the get user route.
You don't necessarily have to call it route.
Probably should call it the get user route.
This can also be in a separate file called routes.
But I think this is good enough for now.
Lastly, you create your app.
Const app equal to new open API Hono.
And then app.openAPI route, whenever this route is hit,
## [33:30]
this would be the handler for it.
And then here you can do whatever you want.
Id equal to rec dot query dot, sorry, c dot rec dot get param,
which means, you know, this parameter right here.
And then return whatever c dot JSON.
Id is like some random data.
Can't find route because it's called get user route.
And that's how you register your very first route.
## [34:00]
Okay, if I have more than one route, then you can describe multiple routes, right?
You can have a post user route, which is, you know, a post on the same thing.
And then you can describe its implementation here.
App.openAPI.
So on and so forth.
So let's say I have two endpoints right now.
A get endpoint and a post endpoint.
Both of them share the output schema.
And both of them also have a similar sort of input schema as well.
Let's see if this works in the first place.
The first step is, does it work?
We'll get to how it generates the openAPI spec.
You know, what this line over here does.
Let's copy this line, but let's not worry about this line just yet.
## [34:30]
App.doc/doc and these metadata associated with this openAPI spec.
Let's see if it actually does what it's supposed to do.
Let's run npmrendef.
Let's go to localhost.8787/ what is the route?
/user/id.
So /user/1.
It says id, your id, age, and name.
If I remember correctly, params schema had some restrictions.
Minimum 1, maximum 10.
Let's make minimum 3.
Let's change the zod schema.
And let's see, does that fail it?
It does fail it.
It says success false.
Hold too small, minimum 3.
So I have to now pass in an id that has at least 3 characters.
## [35:00]
And if all of these zod validations succeed,
is when, you know, the control reaches the final route handler over here,
which is handling the get endpoint.
Can we do the post endpoint as well?
Yes, we can.
We can go to postman.
Or you can generate a swagger page just like I will show in the next slide.
We can also use postman for now send a post request.
And it's also done the same thing.
So that is how you can create multiple endpoints
and have a very strict zod validations on the inputs
and describe all of your outputs.
Why?
Why would you want to describe the outputs?
So that the open API spec can automatically be generated from it.
## [35:30]
Now, if I go to the slash doc endpoint,
you will notice it has my open API spec.
It says there is one path called slash users slash id,
which has get, which looks something like this.
And it has a post, which looks something like this.
We have a auto generated open API spec file.
And now you can do 10 different things with it.
You can add Swagger to it.
You can automatically generate clients from it.
Let's see how that happens.
That's the next slide.
But what did we learn in this slide?
How can you write some code that will not just create an HTTP endpoint for you,
slash users slash one, not just create this endpoint
and have very strict validations here.
## [36:00]
It will also generate your open API spec file.
Given we have this open API spec file,
let's see how can we generate a Swagger UI for it.
Thankfully, these guys have already created a
add hono slash Swagger UI package.
So you can simply use it.
If I go back and I do a NPM install,
add hono slash Swagger UI.
Copy this.
And add this slash UI endpoint at the very end,
maybe somewhere here.
App.get slash UI, Swagger UI, URL slash block.
Now, if I run NPM run dev, and if I go to
8787 slash, what was it?
UI.
## [36:30]
I see the Swagger page.
It shows me you have two endpoints on your
logter worker.
I can also interact with it.
Again, this page was automatically generated.
I did not have to create this page specifically.
That is what the next slide probably was,
creating a Swagger page for it.
Now that we understand, how can we,
I mean, I don't know if you can understand it yet,
because it's always, as I said,
very hard to write open API compliant routes,
especially if you want to, you know,
automatically generate open API spec files.
This is very complicated.
If you go through the cohort one video,
where we use DSO, that is also fairly complicated,
which is why usually you use a language like Rust,
if you want to create an open API spec file
automatically given a code base.
## [37:00]
But if you understood this, you know,
let's understand auto-generated clients a bit.
What are auto-generated clients?
If you remember, in the definition of open API spec,
like I said, a consumer can interact with the remote service
with minimal implementation logic.
Let's understand what does this mean?
Okay, given there is a service,
there is a backend, let's say, you know,
this one right here.
How can a user interact with it
with minimal implementation logic?
I know I can interact with it
with minimum implementation logic
because I don't have to go to Postman.
I can directly go from here.
So is that what it means?
Not exactly.
## [37:30]
Minimal implementation logic means,
okay, if you want to hit these endpoints via, let's say, Golang,
a Golang process, or in a React process, or in a Node.js process, or in a Rust process,
how can you, in minimum lines of code, directly talk to this?
I don't understand.
What do you mean minimum lines of code?
Let's go to the dashboard.
You have a Hono server, or, you know,
it doesn't matter if it's a Hono server,
it's an Express server, it doesn't matter.
Let's say it's a Hono HTTP server,
## [38:00]
and you don't just have the server.
You have somehow also automatically generated a
open API spec file for it.
Where does this come from?
Don't worry about it.
I mean, as we saw, it was automatically generated,
but this file is, you know, available on /noc.
This very big open API file that we saw is already available,
given that you have these two.
And let's say you're a random trader.
Let's say this backend is for a trading application like Binance.
This open API spec file is for the same application,
and you are a trader who has a C++ application,
or a Rust application, low latency Rust application.
How can you talk to this server, given you know this file?
Harkirath, I will read through this file.
## [38:30]
I will understand that there is this endpoint.
I will write code over here.
If this was Node.js, then I would have code like this,
axios.get/user/1, and you know,
cons response equal to await this, so on and so forth.
That is how I would write my code in Node.js,
that is able to talk to the HTTP server.
You could write this, but what if I tell you,
you could automatically generate a client?
Harkirath, client?
What do you mean client?
I mean, what if given this open API spec file,
I created a library for you, very similar to Express,
called Binance client, let's say.
## [39:00]
And I wrote all of this code for you.
I wrote it for you over here.
And then in your Node.js process,
all you had to do was call a function.
Binance user, fetcher, with the right arguments.
What if I automatically generate a client for you,
given the open API spec file?
Forget that the trader is writing some Node.js code.
It's going to call though.
Forget that the trader is writing some code.
Before they even write some code,
wouldn't it be nice if given the open API spec file,
you are able to create something like this,
## [39:30]
a library that says, you know,
takes an ID as an input and then,
you know, you're able to hit that ID.
What is the benefit of this?
Why would I want to create a Binance client?
What did the slide say?
The slide said, with minimal implementation logic,
the final trader who wants to interact with,
this is the trader who wants to,
who has a Node.js process,
who wants to talk to the whole node server,
they now can simply call a function.
They have minimal implementation logic.
They don't have to worry about,
there's a post request or a get request.
They simply call a function and under the hood,
all of this code is automatically generated for them.
## [40:00]
That is what a automatically generated client is.
Here, given you already have all of this,
there should be a way to parse this file.
There should be a way to parse this file.
There is one endpoint,
which has a get thingy and also has a post thingy.
There should be able to parse this file
and generate a client automatically,
generate a Node.js library automatically,
or a Golang library automatically,
that someone can directly use.
They don't have to write the,
oh const res equal to fetch.
They will simply call get user.
And then all of this logic is already written for them.
That is what a automatically generated client means.
Let's see how that happens.
Given you have this very long open API spec file,
## [40:30]
this will be your input, always.
This is your,
if you want to automatically generate anything, right?
Be it Binance docs,
a page that looks like this,
or the Swagger page that I showed you,
or even the clients that we're talking about,
the source of truth for all of them
is this documentation page,
or sorry, this very long file.
So given you have this file,
you can generate 100 different things from them
because the person has told you,
yeah, these are my backend inputs,
create whatever you want with it.
And what are we creating?
We are creating a simple Node.js client for it,
a Node.js library,
which exposes a few functions like get user,
## [41:00]
and then maybe another function called post user,
purely based on the open API spec file.
So let's copy the open API spec file,
paste it anywhere,
doesn't matter where,
let me paste it here,
call it spec.json.
And given I have this spec.json,
I can use the,
what's the library called again?
Open API TypeScript code gen.
What is the library called?
Why?
Open API TypeScript code generation.
I can use this library,
and run this command,
npx,
open API TypeScript code generation.
The input is this spec file,
## [41:30]
please generate an output library for me,
in a folder called generated.
I can run this command,
and this will generate a client for me.
What is this library doing?
This library is going through the spec.json file,
understanding,
these are the two routes.
There is a get route,
there is a post route.
And then you know,
given it knows that there are these two routes,
it is finally generating the folder,
which has your Node.js client,
which has what?
Which has this code right here.
Let's try to run it and explore what it creates.
Let me run the command,
spec.json is here.
It says there's an error,
because cat spec.json.
Let me recreate spec.json.
## [42:00]
Let me create it here.
It doesn't matter where you create it,
but let me just create it here.
Spec.json,
paste it from here.
Looks good.
NPX,
OpenAPI TypeScript code,
then input is spec.json,
output is ./generated.
It did work,
and it created a generated folder for me.
This has now,
as you can see,
a lot of TypeScript logic.
It was able to create a client for me.
What is a client?
A Node.js library or JavaScript library for me,
which exposes something called a default service,
which is a class,
which has a get user function,
which as you can see under the hood,
sends a get request to slash users,
slash ID.
However, over this,
you will see it eventually will send a fetch request.
## [42:30]
There is a fetch over here.
So what is happening?
I was able to generate a default service,
which has a get user function that I can use in any Node.js process of mine.
Let's try to use it here.
Let me do a import default service from ./generated,
cost service equal to new default service.
And I can do a service.get user,
or probably default service.get user.
That's a static file.
So something like this.
Cost response equal to await this thing.
And then, you know,
let me return whatever.
## [43:00]
You can use this.
I don't want to use it here because this is the same,
this is the same function that sort of starts the same index.ts file that starts the server.
You shouldn't start the server and it shouldn't talk to itself basically.
This default service should be used in.
It shouldn't be used here.
Right now I'm writing it.
Is using this client to sort of talk to itself.
So I shouldn't do that.
I should create a fresh Node.js project over which you can use this generated client.
And that way you can, you know,
you don't have to write, oh,
cons response equal to await fetch,
## [43:30]
go to the localhost or what was the endpoint?
What is the actual endpoint?
Slash user slash one.
What do I need to send with it?
I need to send, let's say, some header.
You can simply call a function and with minimal implementation logic,
talk to the other service.
That is what a auto-generated client is.
This default service is automatically generated.
And what does it do again?
If I go here,
it exposes a static function called get user,
where I can pass in an ID
and it under the hood will send a get request to slash user slash ID.
So that is what auto-generated clients are.
Little bit.
Try to create a fresh Node.js project.
Use this energy client over here.
## [44:00]
Let me do it really quickly.
Let me create a fresh Node.js project.
Call it trader app.
Let's say CDTraderApp.
npm-y, npxdsc-init.
Let me copy over this generated folder that I had,
which has my auto-generated client,
cp.o slash week 20 offline 2 slash generated over to this folder.
This will copy it.
And now I have this fresh trader application.
Let me open this trader application, you know,
try to write some code there.
That's ideally how you would,
that's ideally where you would trade app.
## [44:30]
Create an index.tsi and it can be like,
you know, default service dot get user of one,
cons response equal to await of this.
And then, you know, console dot log response,
put it in an async function.
And then call the async function.
This is a trader application.
This is what?
This is this thing right here.
Did I have to write any logic to talk to this directly?
No, I used minimal logic from another library that is automatically generated
to talk directly to the HONO STTP server.
## [45:00]
So if I now, number one, start the HONO server.
So week 20 offline to npm run dev.
So I have it running on local school 8787.
And now if I run this trader application,
I can just convert it to JavaScript for now because there are some
TS errors, which actually might not work.
This is in TS, right?
MV index dot JS to index dot TS.
Let me see if I can quickly fix this.
If not, I will leave it as an assignment.
What is the other?
## [45:30]
And I'll also write ES build.
ES build.
Index dot TS.
It's generated, so let's create an out file.
## [46:00]
And node index dot JS.
Fail to parse URL because I don't have a config URL generated.
Let's quickly add that.
So if we have config, the base URL should be http colon slash local host colon 8787.
I'm sure you can define this in the week 20 listing as well.
Like somewhere here, cat source slash index dot TS.
Now if you go somewhere here, you should describe the base URL as well.
Since we did not describe the base URL, it was empty over here.
So it was not able to hit that service.
## [46:30]
Let's recompile it with the base URL set and run node index dot JS.
And it still says connection refused because there's nothing
running here.
Let me run npm run dev and then run node index dot JS.
It says 400 bad request.
Too small.
I'm sending too small an ID.
Let me send a correct ID.
Let me find that one more time.
Npx ES build followed by node index dot JS.
And it returns the right response.
So I was able to hit someone else's service without writing this.
What was the other way to write the same thing?
Await fetch, you know, HTTP 8787 slash user slash one to three.
## [47:00]
I can still do this.
Like this also works or, you know, I can do a, I can totally do a npm install axios
and then do await axios dot get this thing.
And then, you know, console dot log.
Yes, that works as well.
There's nothing wrong in that.
Only that isn't minimal implementation.
Here you have to actually understand that I have to write an HTTP call to this endpoint.
Versus if you use the automatically generated client,
you don't have to worry about, oh, I have to send an HTTP call where you simply call a function.
The function takes care of, you know, actually sending the HTTP request under the hood.
That is what a automatically generated client is a little bit confused.
## [47:30]
Even I would be, if I was, because too many things happened together.
But to summarize, what have we learned?
We learned number one, what is the open API spec?
Why do you need it?
Number two, how do you create an open API spec file by hand?
If you have to write it by hand, then how to automatically generate it?
If you are using HONO as your HTTP framework.
And lastly, we understood how to, given you already have this,
## [48:00]
and you have a spec.yaml file or spec.json file.
How to generate JS clients for it.
So you can, in minimal implementation, hit the respective service.
This is what we learned.
The most difficult bit, I'm assuming, were the last two.
I think everything until here was fairly straightforward.
And it's a little different.
Most specifically, the most difficult bit was this.
How to create this week 20 offline thing that we created.
Let me also push this somewhere so you can try it out locally.
## [48:30]
In it, open API compliant backend, get remote, add origin.
So if you want to just look at the code, you can look at it over here.
So if you want to look at the code, it's present here.
## [49:00]
It also has the automat keys and the client, if you want to look at it.
But yeah, the most difficult bit, I'm assuming, was, you know, writing the backend.
We've been so used to writing simple backends.
And by simple backends, I mean, you know, app.get, app.post, you know, describing first the input,
then the output, then the route, and then giving it to, you know, an app.openAPI.
And then exposing everything.
And seems jarring, totally seems jarring to me as well.
If it does, try cutting out things, you know, try cutting out the post endpoint
and try removing the inputs to make it a little more easier.
## [49:30]
And then, you know, go from there.
Other than that, yeah, open API spec, writing an open API spec compliant,
auto-generated backend in Node.js is hard, which is why you use Rust.
And if you're curious, like how to do this in Rust, Rust open API, it's like fairly,
all you have to do is add a trade and go from there.
Poem is a decent framework, if you want to look at it.
There you go, Poem open API.
In case you know Rust, this would be straightforward.
If not, that's fine.
But yeah, this is one framework that makes it very easy for you to, you know,
pretty much, yeah, add some logic like this.
And so you have to give it the route still, you have to give it the method still,
but everything else is sort of auto-generated based on the types of the inputs and the outputs.
## [50:00]
So fairly easy way to do open API if you're using Rust.
With that, let's end it.
I'll see you guys in the next one.
Bye-bye.
