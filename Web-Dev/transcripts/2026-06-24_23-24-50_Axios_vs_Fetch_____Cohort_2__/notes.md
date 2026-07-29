# Axios vs Fetch | [ Cohort 2 ]

## [00:00]
Hi everyone, this video's goal is to understand the difference between Axios and Fetch.
These are two popular ways to hit a backend server and get back response from there.
For example, we have our some server that we've used many times now that gives you a
randomly generated list of two rules anytime you hit this specific endpoint.
The way to hit this endpoint until now, we've seen only one way, which is using Fetch that
both the browser and Node.js natively provides you.
What do I mean when I say natively?
I mean, if I click on inspect here and go to the console, if I type Fetch, it shows
## [00:30]
me Fetch exists as a function.
I can actually call Fetch, pass in the URL and get back the response.
We have seen this syntax a few times.
I will show this very soon here as well.
Similarly, if I go to my terminal and type Node, and you can try the same on your side
if you have Node installed.
If I type Fetch, it says Fetch is an asynchronous function that you can call.
The same is not true for Axios.
If I type Axios, it says Axios is undefined.
Same is true here in the browser as well.
The reason for this is Axios is an external library that really smart people have written
to make it easy to send HTTP requests because the syntax of Fetch is a little weird and
## [01:00]
there are a few other extra things that Axios provides you and a few libraries written on
top of it.
Other than the cleaner syntax, Axios provides you five different things that are sort of
good to have in your project.
This is why the popular way to send backend requests is Axios and not Fetch.
Let's write some code.
This is a empty Node.js REPL.
You can create one on your side.
The way to do that is this.
Go to REPL8.com, sign up or sign in, click on create REPL, select Node.js here and create
this Apple.
This basically is a playground for you to write some Node.js code where we will be writing
some code to see the difference between Axios and Fetch.
## [01:30]
First thing, let's write some code to hit this endpoint and get back the number of to-dos
that exist.
All right.
What do I have to do?
Write a function.
Let's call it main, which when called needs to log the number of to-dos that exist.
The way to do that using Fetch is send a Fetch request, which returns a promise.
What does Fetch return you?
It returns a promise, which is why you can either use this syntax dot then response.
## [02:00]
Convert this response into JSON.
Fetch the JSON part of this specific response, because we know, okay, this specific server
endpoint returns you JSON.
If we thought this returned as something else, we would have called this different function
right here.
For example, something like response dot text.
And I waited on it.
Why did we have to wait on it?
Because response dot JSON, converting this response that Fetch got into JSON is an asynchronous
function.
Why?
Just how the maintainers have written it, unfortunately.
Should it be asynchronous?
Probably not.
It's just parsing out some text and converting it into JSON.
So ideally, it shouldn't be JSON, it shouldn't be asynchronous.
## [02:30]
But since this is asynchronous, you have to wait on it.
If you don't wait on it, what will get stored in this will be a promise.
If I log JSON here, and if I run, you will see promise pending got logged.
If I await on it though, and if I run, then you will see the actual object got logged.
So if you are using the Fetch syntax, then you first have to make the call.
And once the call succeeds, you have to make another asynchronous call to convert it into
JSON.
And then you finally get access to JSON, which you can, in our case, log this so that your
## [03:00]
assignment is done.
This will log the total number of to-do's on the server, which, as you can see right now, it says zero because it's a randomly
generated, I'm hoping it's a randomly generated string.
Sorry, randomly generated to-do's.
So the list keeps on changing.
If I run it again and again, I'll get a different set of to-do's from the server.
This is the syntax.
Again, look at it to hit a backend server and get back a response.
If you're using Fetch, can we write this in a different way, Kirat?
Yes.
There are a few different ways you can write this same code.
This is the complete promise syntax using .then.
## [03:30]
You can also make this function asynchronous.
And then you can make this syntax like Kirat, let me write this below.
So you can compare both the functions const response equal to await fetch.
This function and this function both do the same thing.
They both send out a fetch request, get back a response, convert it into JSON and log the number of to-do's on the server.
Same thing happening here and here.
If I comment this out and run it, you will see again, one got logged and then the same number will get logged based on how many to-do's you got back from the server.
## [04:00]
This syntax, as you can see, is slightly cleaner compared to this syntax, which is why usually if you have the choice, you should prefer writing the async await syntax rather than writing the .then syntax.
All right.
This is a great start.
We have a simple function that can send a request to the backend using the native fetch functionality.
But what did I see?
Axios is another library that lets you do the same thing and in a slightly more cleaner fashion.
Let's see how.
First thing, since Axios is an external library, you have to import it, const Axios equal to require Axios.
## [04:30]
Let me clean the code a bit.
Let's just have this main function right here.
And now, let's write the same backend call again using the Axios library.
The way to do that is, Axios dot, if you're sending a get request, then Axios dot get.
If you're sending a post request, it would have been Axios dot post.
We'll see how post requests and put requests compare in both of these.
Let's pick things off with just an Axios dot get.
If I write Axios dot get here, the good thing is, Axios is a much smarter library compared to fetch.
It will automatically understand that the data that's coming back is JSON.
## [05:00]
So you don't have to do this.
You just have to do.
Whenever you're using Axios, you will get access to the final thing here in response dot data.
Where did you get access to the final thing here?
You got it by awaiting on a function.
You awaited on response dot JSON and then you got back the final JSON data.
But Axios makes it much more cleaner as you can see.
You, in a single line of code, are able to send the request, get back the response.
And then response dot data has your final JSON data.
## [05:30]
You do not have to do this extra step that you have to do here in fetch.
This is just how the maintainers of Axios sort of taken away the pain of, you know, doing two calls, because if you know the data that's coming back is JSON, Axios can itself understand and parse it and return you the final data in response dot data, right?
This is the big difference between fetch and Axios, which is how the syntax is written.
Axios gives you 10 different things which we'll see very soon.
But the very first difference between both of them is the syntax and how clean the syntax of Axios is compared to that of fetch.
So if I run it now, it's first installing Axios, as you can see, npm install Axios, and then once it is installed, it is able to send the same request, get back the same response.
## [06:00]
Try to compare both of them.
And you will see, at least for me, the syntax below is much cleaner because in a single line of code, I get access to the data, which is here, I have to do two lines of code.
Now, let's look at some other things.
How can you send a post request here versus here?
If you want to send a post request here, the way to do that is this.
You send in a second argument here, and the method you set as post.
Get is the thing that's present there by default.
If you want to make it post or put, this is how you change the method.
## [06:30]
How do you do the same thing here?
Rather than doing Axios.get, you can do Axios.post or Axios.put or Axios.delete.
Whatever is the request type that you want to send, the way to specify it here is this.
The way to specify it here is this.
Axios.just make that specific function call.
So let's find an endpoint that we can hit post endpoint.
Example, let's see if we can find a good post endpoint.
Post test endpoint.
## [07:00]
There you go.
Seems like Poptal has one.
If I send a get request here, it returns me something.
I'm assuming the same happens for a post request.
So let's see if that does happen.
Send a request to toptal.com slash developer slash postpin slash random endpoint.
## [07:30]
Let's do it just for fetch right now.
Let me close this.
So this is a request that I'm sending using fetch.
Let's see what it logs.
It'll probably throw an error.
Yeah, because as you saw, what does this return you?
It does not return you JSON.
It returns you text.
So how should this function call change?
It should change to .text.
If you know it is going to return you plain text, then this is the function call you have to make here.
If you know it's going to return you JSON, then you have to do the JSON request.
Let me just log JSON here or whatever.
Let's call it textual data.
And if I run it, on sending a post request, I get back this data right here.
## [08:00]
I can run it multiple times.
You can also go to toptal.com slash developer slash postbin, and this will probably give you an endpoint that you can try out.
Now, let's try the same thing here.
Here, as you saw, I had to change .json to .text based on what I expected the response to be, which means, as the application developer, I need to upfront to know if the response coming back is text or not.
Versus, in Axios, I can simply do this.
Axios.post.
Hit the endpoint.
## [08:30]
And log.
Response.data.
And as you can see, the data got logged.
I do not have to worry about making an extra call to .text or .json.
Axios is able to parse it automatically.
All right.
This is the syntax difference between fetch and Axios.
The other things you might worry about is how can I send headers.
The way to do that here is like this.
The way to do that here in Axios is.
I think it is this only.
## [09:00]
I think it's more actually.
We can confirm.
The good thing is Axios is a very popular library, has all the documentation you need here.
So you can go here and search for headers.
So when you're sending a post request, sometimes you might want to send some data as well.
So the way to do that here, if you remember, was this.
Username, Harkirath, password, one, two, three, four, five, six.
The way to do that here is you send the body as a second argument.
And then the third argument can have the headers.
So I can either do this by the body that I'm sending.
## [09:30]
Username is this, password is this.
And the third object can have the headers written too much here.
So let's try to log all of this.
Let's try to create a quick HTTP server.
And then see if you're actually able to, you know, hit that HTTP server.
Does this header actually reach the HTTP server?
Does this body actually reach the HTTP server?
And these are the only high level things that you need in a library.
You need to know how to change request method, which we know can be done by here.
.post, .get, .delete.
Send body, which, as I said, can be the second argument here.
And then send headers, which is the headers key in the third object here.
## [10:00]
All right.
Let's try to log this one and actually see if this hits the server.
So I'm assuming this works, but we don't have a real end point to test, you know,
whether or not username, password is actually reaching the backend,
whether or not headers are actually reaching the backend.
So let's, there are a few ways to do it, by the way.
You can also always search for request HTTP dump.
This will, there you go.
HTTP dump is a website that lets you, as the name suggests, dump HTTP requests,
which basically means if I went to this website, HTTP dump.app and created my own dump,
it will basically give me an end point and any request that I send on this end point,
## [10:30]
it will log everything about that request here.
The headers, the body, whatever you want to look at.
So if I take this end point and if I put it here, and if I run this,
you will see it said a request came here.
The body had this, the headers had the authorization, bearer space one, two, three,
and it was a post request.
Similarly, if I change this to, you know, a get request and send it,
then you will see another dump here.
You have a get request came.
So if I send some, you know, query parameters along question mark A equal to B,
## [11:00]
I can inspect that here as well.
You have, there were some query parameters.
A equal to B.
And then the headers, I don't see a header here because
when you're sending a get request, then you cannot send the body.
So the second argument cannot be the body.
The second argument needs to be this request config.
I keep saying request config here.
This request config is what all do you want to send along with this,
which you can put in this object.
Headers is just one thing.
You can put a bunch of other things here.
But if you want to put the headers, if you're sending a get request,
it will be the second argument.
Now, if I send this, you will see the latest get that came as my authorization header,
## [11:30]
bearer one, two, three.
So what did we learn?
We learned, if you're sending a post request, then though, the first argument is the URL
that you're sending the request to.
Second argument is your body.
And the third argument will contain your headers.
But if you're sending a get request, in a get request, you can never send post body.
You cannot send any request body in a get call.
You can send query parameters if need be.
You cannot send this body, which is why in a get request, the second argument contains
headers, in a post or in a put or even in a delete, whatever request can send back
a body, there the second argument is the body, third argument is the headers.
## [12:00]
Is this, as you can see, get request to github.com slash axios slash axios.
The browser has no way for you to put some extra body here.
So this is a property of a get request.
Get request means you cannot send body.
You can send query parameters.
If you want to send some extra data, you can send via query parameters.
You cannot send it via the body, which is why if you're doing a get request, the second
argument will contain your headers.
If you're doing a post request, then your second argument will be the body.
And the third argument will contain your headers.
Same for put.
In a put request, you can send somebody.
## [12:30]
In a delete request, you can send somebody.
Only in a get request, you cannot send somebody.
But in a get request, you cannot.
And so the second argument will be headers.
In a post request, you can.
So the second argument will be the body.
Third argument will contain your headers.
All right.
Let's see if I'm missing something.
Another thing that you might want to know is another way to send request is this.
If you don't want to specify the method over here, you can simply do axios URL.
And then here you can be like method post.
If you don't want to write the method here, not get your post, which ideally you should.
This is just another syntax if you want to know.
You can always be like axios URL.
## [13:00]
And then this is my method.
And then probably the third argument, if I'm being honest.
We'll see.
I'm just winging it here.
Yeah.
As you can see, post request came when I used this syntax await axios method post.
Did these headers work?
Let's see.
They did work as well.
Then I can probably send body here.
Username.
Run.
Now, body, this is not the right way to send body.
If you're doing just axios, let's see what the right way is.
Go here.
## [13:30]
Search for it.
It is data.
So if you want to use this axios syntax, oh, you can go even cleaner.
You can basically do this.
URL.
Headers, data, username.
So it really depends on how you want to write your axios requests.
You can write them like this as well, where you don't specify the method here.
Everything you specify in a single object that is an argument.
Axios.
URL is this.
Method is this.
Headers are these.
Data is this.
If I run it, I'll check in the HTTP post when dump is it.
There you go.
## [14:00]
You'll see it has the body.
It has the header.
It is a post request.
If I change this to put.
You will see a put request came with the same things.
All right.
That's it.
That's all the syntax I wanted to discuss for axios.
Just get comfortable writing axios.gets and axios.posts.
And if you want to try out, use this HTTP dump.app where you can dump all of your requests
and see how whenever you're doing a post call, what data is actually reaching here.
Whenever you're doing a get call, what arguments are actually reaching here.
So on and so forth.
All right.
With that, let's end it.
I'll see you guys in the next one.
## [14:30]
Thank you.
