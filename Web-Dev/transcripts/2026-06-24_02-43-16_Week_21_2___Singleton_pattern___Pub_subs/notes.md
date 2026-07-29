# Week 21.2 | Singleton pattern + Pub subs

## [00:00]
we're understanding some, you know, boring things like patterns in JavaScript.
Specifically, we'll discuss singleton pattern.
And if we get time, we'll discuss another one called strategy pattern.
We'll understand about the back end state management, back end state management.
We have understood front end state management, recoil, Redux.
Why do you need to do state management in the back end?
What are the times when you have to maintain state in the back end is what we'll
discuss a good example of this is real time games, like a chess game.
And lastly, we understand about pub subs or publisher subscribers.
We sort of did this in the past, but weren't able to implement it.
We will try to implement a simple, you know, ticker application today.
By ticker, I mean, you know, stock ticker that a bunch of people can
subscribe to and get the current price of Apple stock price or Google stock price
## [00:30]
so on and so forth.
That's the context for today.
Let's get into it.
I think we should be done in an hour and a half at max and then happy to review
PRs after that, do something else.
We'll go from there.
Cool.
What are we learning?
We are learning about number one stateful versus stateless back ends.
Very common interview question as well.
And generally a good thing to know if you're going to scale applications
eventually, because, you know, the way you scale a stateless application
is very different from how you scale a stateful application.
We'll understand state management in a back end application.
In case you are maintaining or creating a stateful application, which
you should avoid as much as possible.
But in case you have to create it for use case, how would you manage state
in the back end?
Then we'll understand about a common JavaScript pattern called the
## [01:00]
singleton pattern.
Why is it used?
Very often, whenever you're maintaining state in the back end.
And lastly, we'll understand pub subs, which is something I was
spending from last week and try to combine it with singleton pattern to
create a pub sub manager class.
This will be the high level of today.
Let's get ready to it.
Let's start with the very first thing, which was stateful versus
stateless back ends.
Some of you might already know this.
Some of you might be able to guess based on the name.
A stateful versus stateless back ends.
Let's start with a diagram because it's just easier if you look
at a diagram.
Let's say you have a full stack application and in the full stack
application, you have a back end and then a bunch of users
## [01:30]
connecting to your back ends.
Notice it is a very big application by very big.
I mean, you have a lot of scale.
You have a lot of users.
You only see two over here, but assume you have a million users,
which means you have to scale your HTTP servers.
A single HTTP server isn't enough.
You will need to have multiple HTTP servers.
You will probably have a load balancer in front of them,
which ignore for now, but a single server isn't enough.
But if you have a simple HTTP backend, where does this backend
store data?
If I hit the backend and let's say this is a CMS like application
and I ask, Hey, can you give me all the courses I've purchased?
Does this backend store it in memory or does it ask the database
for it?
And the answer is Akira, this is all stored in the database.
## [02:00]
The back ends are stateless in most full stack applications.
You try your best to keep the back ends stateless.
You don't store any data here.
Why?
Well, number one, back ends are very auxiliary.
They can die down any time.
They can come back up any time.
You scale them up, you scale them down.
If you start to store data here either in memory of the NodeJS process.
What do I mean when I say memory?
I mean a JavaScript variable called course purchases.
Or even if you store it in the file system here, if the server goes down,
all the data goes down with it, which is why you persist data in a database.
This guy stores no data.
Then Akira, what is the goal of this guy?
Why can't the UI directly talk to the Postgres database?
## [02:30]
Why do I have to talk to a backend, which then talks to a Postgres database?
That is a great question.
What is the purpose of a backend?
The purpose of a backend is that backend has full access to the Postgres database.
Backend has full access.
It can ask the database for anything.
It needs to filter out.
What do you have access to?
If this is Akira, I can only get my course purchases.
I can only get course videos for the courses I have access to.
If I send a request, they give me course access to some course I haven't bought.
The backend should block it.
The backend should first check.
Does Akira own this course?
And if they do, should they be given back the content?
So that is the goal of a backend.
Akira seems like backend, can't we do this directly in the database?
## [03:00]
Yes, you can.
Firebase is a very popular example of a system which is like, bro, I am the database.
And the user can directly connect to the database.
And you can actually add some rules to make sure that the user is only able to access their own data and not someone else's data.
So this architecture has been tried, you know, you have a separate place where the database and the table is stored and the browser can directly talk to it.
But generally even with Firebase, people bought sort of people migrate over to Firebase, still keep a system in the middle.
Here I will use Firebase as a database.
I don't want my user to directly connect to Firebase.
So the common architecture is stateless backend stateful databases.
## [03:30]
Most of the times you will do this.
But sometimes your backends need to store a state.
Sometimes you need to make sure that your backend will have to store some data.
What is a good example of this?
In the CMS library, in the CMS repository, or generally when you go to app.herx.com,
all the courses that you see here are cached.
All your purchases are cached here in memory.
So whenever you hit a database, the first time we get your purchases and put them here.
Then for the next five minutes, they stay here.
Then we make them stay.
So that not every request of your goes to the database.
So that is one example of where we are storing state in memory.
Should you do it?
No, this is actually a very bad pattern.
## [04:00]
You should not store the end user's data from the Postgres database here.
You can store it in Redis, which is something we discussed in the Redis class.
Generally, you shouldn't store any data in memory.
It will make your requests much faster.
That is why, you know, the first time you go here, it might take some time.
Second time, you know, immediately get your purchases.
This is your purchase, this is your purchase.
Someone is logging in from my account, I feel.
I feel I need to change my password.
That is one simple use case of when you want to store data in memory.
But as I said, that's not a good pattern.
But generally, what is a good use case of storing data in memory?
You said, okay, you know, usually all servers would be stateless and that is correct.
Why?
Because even if you cache data here, let's say, let's say you have a bunch of backends.
## [04:30]
Harkirat asked, give me my courses.
You went to the table.
You got them here.
You stored them in memory.
And then the next request went to the server.
Then you stored it in the server's memory.
And the next request went here.
There is no easy way to do distributed caching.
If the single server is where you're storing data in memory,
which is why generally this is avoided.
We have done it because we only have a single server.
So it sort of works for us.
Even if we shouldn't do it, we should also store it in Redis.
What are stateful servers?
A lot of times your server needs to hold state.
Good examples of this are number one.
As I said, we have an in-memory cache in the CMS repository.
If you look at this class, it has a variable called in-memory database,
where we sort of shove all the data that comes from the database
## [05:00]
and just keep it here for some five minutes, 10 minutes,
based on the thing that's being cached.
If you look at the functions here, there is a set function
and there is a get function.
This stores some data in memory.
This fetches that data from memory.
You don't need a fancy class for this.
You can just create a variable, right?
You can just be like const cache equal to something
and then, you know, shove all of your keys here.
But this is just a cleaner way to do in-memory caching.
So that is one example of where we are storing data in memory
and our servers become stateful.
What is the other example?
Storing the state of a game in a real-time game.
For example, the thing about chess as a game is,
## [05:30]
if you are playing chess, let's say this is your server
and you have two people playing chess.
This is person number one and this is person number two.
Let's say the person one sends a move.
E4, E5.
And then this move reaches the other person
and then the other person sends a move.
They keep on doing this for, you know, 20 minutes, let's say.
And let's say you don't want to maintain a state.
You are like, no, I will be completely stateless.
Herkirat said stateless is good.
So this server will not hold any state.
It will not store these moves in a variable.
All of these will be put where?
In a database.
## [06:00]
If you do this, here, every move that is coming by the user,
I am storing in the database.
Then the problem comes, if this list becomes very long,
let's say there are a hundred moves that have been made.
And the user comes to your server and sends, you know, whatever.
E4, E3.
You first have to validate this move.
You have to make sure, is this a valid move?
So what will you do?
You will hit the server, here, give me the current state.
You can also store the board state in the database.
You don't necessarily only have to store the moves.
But let's say you only store the moves.
Then what will you do?
You will ask the database, here, give me the current state of the board.
The database will be like,
okay, yellow.
These are all the current moves that have been played.
## [06:30]
You will bring them in memory.
You will calculate, here, is this a valid move?
I said, this is a valid move.
Then you will store this in the database as well.
And you know, let the other party know.
So on every move, you have to hit the database, get a huge list,
bring it here, validate, and then let the other party know.
This increases latency.
Though in a real-time game, a lot of times, most of the times,
it makes sense to just store all of the moves in memory.
So this is another example of where you would want to maintain state
directly on the server.
Here, this is a game that needs to be very snappy.
So I need to store all of this in memory.
Another example is a Counter-Strike game.
Let's say you have, you know, 100 people in an arena in a Counter-Strike game.
You usually maintain that state directly in a variable on the server.
## [07:00]
What will you do?
As the person moves around, let's say the person is moving around at 30 FPS.
They're sending you, I moved up, I moved down, I moved left.
At 30 FPS, 30 frames per second, 30 times one second.
Will you hit the database 30 times?
Catch up, update the location, update the location.
No, right?
You don't want to keep doing that, which is why you store it in memory.
The downside of storing in memory, there are a lot of them.
Biggest one being, if your server dies, the state dies with it.
But you can get around them.
We will not discuss them here.
I've discussed this in the past a little bit, but just wanted to share a bit.
Okay.
When do you store data in memory?
Another one last example I will give is, usually exchanges.
Whenever you are creating an exchange, not whenever you are, but like most exchanges,
will store this order book in memory, which means it will be a variable over here.
## [07:30]
Okay.
You know, these are the bids and these are the asks.
What are bids and asks?
So finance, jargon, basically the book that you see here,
this specific token I'll sell at this price and buy at this price,
are usually stored in state.
So that is where you have to use state.
That is where you have to do state management on the backend.
Your backend needs to, in a clean way, maintain these bids and asks.
Or maintain the moves, so on and so forth.
That is what stateful servers are.
Let me quickly look at Q&A if there are any questions.
None related to the class.
Someone asked, how do you add cash eviction here?
## [08:00]
And the answer is we don't.
The expiry is one minute or so.
So the data remains stale for 60 seconds.
A lot of times I go to the admin dashboard and add a video,
and the video doesn't appear here for 60 seconds because the cash isn't invalidated.
So we don't invalidate the cash very often.
That is what stateful servers are.
Servers that hold some variables.
Servers that are not completely reliant on a database like this.
Servers that, a lot of times, will put some data in the database.
But also maintain a state over here of, you know, whatever that specific application needs.
For chess, it's a list of moves.
For an exchange, it's an order book.
For CMS, it's a bunch of cash data that we keep here.
## [08:30]
Question is, how can you do state management?
What is the cleanest way to store data?
Maybe before that, one more thing we should discuss is stickiness.
One problem that comes when you have in-memory data is you have to make sure that the users
who are interested in a specific room get connected to a specific server.
I will repeat this.
Let's say you are creating, we discussed two examples.
A chess app or any real-time game or, you know, an exchange.
Maybe three examples.
Counter-Strike game.
In all three of these, let's say you are playing chess.
If two people are playing chess, then it doesn't matter,
## [09:00]
doesn't matter how many servers are there.
Let's say you have five servers because you have a lot of scale.
It doesn't matter how many servers are there.
Let's say there's one, two, three servers.
Two people that are currently playing against each other.
This is browser one, this is browser two.
Two people that are currently playing against each other need to be connected to the same server.
Why, Hakirat?
Because this is the server that has your moves, right?
This is the server that has your moves, that has your current state.
So you can't be like a second person, go here.
This server doesn't know the moves of this specific game, which is why you have to add stickiness.
What is stickiness?
It means here, if this ever dies, if this user ever disconnects or refreshes,
## [09:30]
make sure when they add, they join back, they join the same server.
You have to make sure there is some stickiness to the server that the user is joining.
You can't join the user to a random server.
That doesn't happen in a stateless server.
In a stateless server, you scale like the random server.
You connect to whatever server you want.
It doesn't matter.
You send an HTTP request to whatever server you want.
Servers anyways don't have any state.
All of the servers are exactly the same.
You can send a request to anyone.
But in a stateful server, if you know user one and user two are connected in room one,
they need to be connected to the same server that's currently holding the state of room one.
Now you might say here, can I not store the state of room one in multiple cases?
Yes, you can.
When you scale this application a lot, if you have a chess application,
## [10:00]
which has a million users in room one, you know, two people playing and
almost a million people, you know, subscribing to the game in spectator mode,
then you have to do this, you have to store the state of room one everywhere.
But that's a very, that's a scale that's not achieved very easily or at all a lot of times.
So this architecture works.
Cool.
That is stateful servers.
The same logic applies to if you're building an exchange.
If you're building an exchange, the order book that I just showed you,
this order book exists on a single server.
Let's say, you know, whatever this market is, parcel USDC.
So the parcel USDC order book will exist on a server.
Whenever I reach this page, I am being connected to that server.
## [10:30]
If I ever place an order, not directly, am I telling the server I want to buy,
through some systems, I tell some server, which then forwards my request to a queue,
which then gets picked by, you know, this specific server.
So it's not, in case of an exchange, it's not as easy as simply going here.
But you get the idea.
My request eventually reaches the server that has the current bids and the asks,
or, you know, the current state of this specific order book.
Now, there are multiple order books here.
This is just one market.
You can also buy Solana, you can also buy another token.
So each one of these run on different machines, or a lot of times,
on different cores on the same machines, but let's not do that.
The point is, you know, your request that's coming is going to go to a specific process
## [11:00]
that holds your state.
Last example was Counter-Strike sort of game, or, you know, a multiplayer game.
There also you get the idea.
Whenever you might have played Counter-Strike in Hostel,
you might have asked your friend, please create a server.
And I would assume, I could totally be wrong here, I've not played Counter-Strike.
But when I used to hear this, I always assumed,
this is the server that's, you know, storing the state and relaying their positions and all that jazz.
For, you know, lower latency.
So they would create a server in the Hostel and G1 would connect to that server to, you know, play against each other.
I would assume, I could be wrong.
Maybe Counter-Strike or something else.
But you get the idea.
Cool.
I think that's enough context about stateless and stateful.
The only other, only gotcha here is, okay, you have to add stickiness.
## [11:30]
If 50 people in the Hostel are playing Counter-Strike,
they will all need to be connected to the same backend server.
You cannot auto-scale without stickiness.
You can have another server, where another 50 people are on another game.
But these people who are on the same game need to be connected to the same server,
unless you scale a certain way, which we are not discussing right now.
So you cannot do this.
If these two people are currently playing against each other,
they will be connected to the same server.
Cool.
That is enough examples of stateful versus stateless.
And when you use stateful, when you use stateless,
most HTTP websites, you create an e-commerce website,
you create medium website, you create BDM, stateless.
## [12:00]
Do not need to hold state.
Most real-time games, stateful.
That's usually the distinction of stateless versus stateful.
Cool.
Cool.
Let's get into state in the JavaScript process.
We understood stateful servers.
We did not understand how can you store state.
We have done state management on the front-end.
We understood about Recoil.
We understood about it.
We don't understand about Redux,
but we understand Redux is a library, Recoil is a library,
ZooStand is a library.
Then let's do state management on the front-end.
What is state management in the front-end?
Here, if this is your browser, it will have a bunch of variables.
For example, you know, if I am on LinkedIn,
then these variables are all these posts that I have.
## [12:30]
My name, the number of notifications, all these things.
These things are stored in my browser somewhere.
Here, my notifications are 20.
And then, you know, my posts are an array of a bunch of posts.
And this state is what's used to eventually render components.
If you've gone through the recall class, you understand that.
Hopefully.
Even if you don't, it's fine.
There are standard ways to do state management on the front-end.
And similarly, there are standard ways to do state management on the back-end.
How do you store these variables?
So they're easy to grab.
Let's understand how you do that on the back-end.
How/where can you store state in a JavaScript process?
Can you do this?
Let's say this is a chess game where, you know, a bunch of people are playing.
## [13:00]
Let's say there's a game going on between Hakirath and Raman.
So I will store its state on the server in an object.
Here, game one is going on between Hakirath and Raman.
These are their moves.
And this is what the current board looks like.
This is like a representation, a wrong representation of a board.
You get the idea.
And similarly, let's say another game is going on between Aarti and Sameh.
Then Aarti and Sameh are playing the state of those two guys stored in the same object here.
And let's say there's a spectator who's spectating on these guys' game.
Spectator means just looking at the game, not actually playing.
Then that person will also be connected to this same WebSocket server.
So is this a good way to store state?
You could argue, yes.
You are storing everything in a very big object.
Whenever I play a move, this object.game1.moves.push, I will push my move here.
## [13:30]
I will update the current board and I will proceed.
And similarly, if Aarti is playing, whenever she sends a request, the move is validated.
If it is a good move, the move is also stored in the database.
It is also updated over here.
So this is a decentish way to store state.
This is not bad, but you know, there are better ways.
On the front end, you can do everything, you know, in state variables inside a use state,
if you're using React.
But you try to use state management for better structuring, right?
Same thing sort of applies here.
Okay, you can do better state management on the backend.
The state might be used by multiple files, not just one.
## [14:00]
So this following approach might not work.
It might work actually.
Let's look at this.
Let's look at how more practically you would implement this, right?
You would have a class, let's say called, sorry, a file called store.ts,
which exports an array or an object called games, where you store, you know, a bunch of games.
Let's say initially, of course, this will be an empty object.
Eventually, you will add more things here.
Then there will be an index.ts, where there will be a WebSocket connection that's created
or a WebSocket server that is created.
Your user connects here.
And anytime they send a message to create a new game, to create a new move, you update the store.
Okay, a new game has been created.
Please add a game4 key over here.
This is the white user, this is the black user.
## [14:30]
Or a certain move has been played.
Please update the move for game1, add another entry here, so on and so forth.
So this is one approach.
Let's say there's another file called logger.ts or database.ts, whose goal is here every five minutes,
I will take the state and put it in the database.
So that the database is in sync with the in-memory data.
So what will this do?
It will import the store from here.
And then let's say every two seconds, I am currently logging it,
but it will just store the same thing in the database.
Do we understand this code by looking at it?
Because if we do, then I won't write it.
If we don't, then I will write this code locally,
and then we'll try to see how state management happens in a slightly more raw way.
Eventually we'll make it better.
## [15:00]
But do we understand this by looking at it?
We don't understand this by looking at it.
So let's write it together.
Let's try to create a simple server with some state, with a place where we're storing some data.
Let me open Q&A also just to make sure how are we doing.
How long the state of the game should be saved?
Until the game is running.
If one party means you clear the game.
Is Redis being used in stateful?
Not right now.
You can use Redis, but what we're talking about is in-memory state.
If this is your server, storing state directly over here.
How, okay, answer that.
Why didn't we use Redis and CMS no user?
I just wanted to avoid another service or to pay for another service.
I was like, put it in memory.
I'm not going to scale to multiple users.
## [15:30]
Put it in memory.
What is more cost-efficient?
Stateless is more cost-efficient.
I mean, debatable, but you know, is more easy to maintain.
Because the user can connect to any server.
The user can connect to any server randomly.
You don't need to add stickiness.
And stickiness becomes very hard.
So it's generally easier.
You will try your best to keep your things as stateless as possible.
Doesn't make stateless require constant polling to the database to know the other
pair's moves and let them know my moves.
It does.
That is correct.
If a new person joins your game, and if you don't have the state in memory,
you will have to ask the database again, what is the current stable and return it to them.
## [16:00]
That is another very good reason you want to do statefulness in a chess game.
Did not understand stickiness.
Could you explain it again?
Yes.
Stickiness means if two people are joined by user one and user two in the same room,
which means they're on the website, whatever chess.com.
And they're currently playing against each other.
That's what room means.
What does the room mean?
Two people are currently connected to the same room.
So they're supposed to send data to each other, right?
Person one sends data.
Okay, I've moved this.
It reaches person two and so on and so forth.
Stickiness means here, since this room's state,
the list of existing moves and the future moves are stored in this server,
you need to make sure both of them are connected to the same server.
## [16:30]
You need to make sure if user one for some reason reloads their page by mistake,
reloads their internet disconnects.
Whenever they rejoin, they need to connect to the same server.
They cannot connect to some random server like you can in a stateless application.
That is what stateful means.
That is what stickiness means.
You are stuck with this server, right?
As long as you're interested in room one,
as long as you're interested in the events of room one,
the room one state is here.
You are stuck over here.
That is what stickiness means.
These guys are stuck together, right?
You cannot connect to another random server
because this server won't even know anything about room one.
That is what stickiness means.
## [17:00]
Let me answer a few more questions then we proceed.
State in streaming servers.
What do you mean streaming servers?
You mean video streaming servers.
You mean data streaming servers.
Is there any case where the state,
save data should be pushed to the database?
Not exactly.
That is a good question.
The question is here.
You are saying there is some in-memory database here.
In-memory data.
So this is your EC2 server let's say.
You are saying there is some in-memory variable here.
For example, the current board of a specific game.
The question someone asked is,
do you have to update this in the database from time to time?
Do you have to tell the database from time to time?
You are yellow.
This is what the board looks like.
And the answer is not exactly.
## [17:30]
You don't update it from time to time.
You very strictly update it.
Here move came here.
Before I let the other party know,
if the person one sends a move to the server,
it should be stored in memory.
It should also go to the database immediately.
If the server dies,
you need a track of all the moves that have happened.
You don't try to slowly push the state here.
You aggressively push the state here.
Every move that is getting related to the other person,
you need to make sure the move has reached the database
or will eventually reach the database.
You should go through the last part of my chess video
where I discuss this in a lot of detail.
## [18:00]
Redis is an in-memory database.
It is faster, but it can't handle much request.
Therefore, we need to use the concept of statefulness and statelessness.
Is that correct?
No.
Redis is fairly fast.
It is an in-memory database.
It is also very fast.
Whenever you can, you should use Redis.
Rarely should you use completely in-memory data stores,
unless you have a web application like a game.
Even then, I would argue,
you can still cache this in Redis.
In-memory is something to avoid as much as possible.
Do we need to store the server ID also
in the object for state management?
Server ID?
No.
You just have to store the current boards
or whatever the game logic is.
You don't have to worry about server ID.
Does a game like PUBG also use?
Yes.
I would argue that they do.
If there is a game like PUBG,
## [18:30]
all the hundred people that are currently playing against each other
are connected to the same server.
I would argue that.
Could I be wrong?
Could be.
Their architecture could be different.
But an application very similar to PUBG,
where I worked,
which is gather.town,
where you have a bunch of people moving around,
not really shooting each other,
but waving at each other,
moving around,
meeting each other,
talking to each other.
Here also, same concept.
You have a single server for,
they basically had 50 servers,
game-1.gather.town,
and game-2.gather.town.
This isn't any insider information.
You could just open your network tab and see.
So anytime a new game was created,
you would connect to one of these servers,
## [19:00]
whichever has the least load.
Let's say game two.
And then now everyone in the same room is connecting to game two.
So there is stickiness over there.
So yeah,
for Counter-Strike,
Gather Town,
multiplayer game,
where you're moving around,
you have a single server through which you relay information.
In fact,
here too,
in case of Counter-Strike and Gather Town,
you don't even need a database.
You don't have to ever recreate,
I was here,
I moved,
I emojified, right?
It's,
there is no persistence that's needed.
So you know,
it becomes a very easy problem.
You don't have to store any of the moves in a database,
which you have to do in case of chess.
So in case of Counter-Strike,
it becomes much easier.
You don't even need a server.
If a move comes,
person says I moved up a bit,
## [19:30]
just relay this information to everyone.
No need to store it in a database because
you never need to recreate a room,
right?
You never go to Counter-Strike and replay your game.
Maybe you do,
I don't know.
Maybe it's possible.
It definitely wasn't possible in Gather.
I would argue probably isn't possible in there as well,
in PUBG as well,
maybe it is,
I don't know.
But yeah,
you get the idea.
Cool.
Let's write some code.
Let me do a quick poll.
How are we doing?
Then we will proceed.
Before we get into the code,
we will write the code from scratch.
But do we understand stateless,
stateful servers?
Why should you generally go for stateful,
avoid stateless as much as possible?
We sort of do.
Like 84% we do.
So let me do one more round of Q&A,
very small one,
like two minutes round and we proceed.
## [20:00]
If Redis is in memory,
isn't it being used in stateful?
Or does it mean stateful just has variable?
Redis is in memory.
It is,
you can technically say,
it's distributed state, right?
It's similar to,
if you use Redis,
it's similar to you using a database.
If this is server one,
this is server two,
this is server three,
all of them will connect to the same Redis.
So you don't need stickiness anymore.
There is the,
if you are using Redis,
your game state,
if you are playing chess,
this is user one,
your game state will be stored in Redis,
which can be accessed by this server also,
this server also,
this server also.
You don't need stickiness anymore.
You need stickiness,
or you know,
statefulness in our context today means,
## [20:30]
the state of a server,
something that is not shared between multiple servers.
If you use Redis,
then all of them can sort of connect to the same Redis server
and bring back the state in memory
and do validations things like these.
Why can't we add logic
to add stickiness in a stateless application?
We can add logic to do that.
That is exactly what happens,
you know,
if I go to gather.town
and I create a room like this,
it first asks the server,
hey,
where is this specific room?
Does this room exist on game server 1?
Gather.town
or does it exist on game 2.gather.town?
So on and so forth.
And then you get back the specific server
## [21:00]
you're supposed to connect to,
you connect to that server.
So there is stickiness
and it's very easy to implement in a multiplayer game
or whatever your application is.
Why not just use Redis as a database
and clear cache once the game is over?
You can do that.
It'll add a little more latency,
but you know,
the other problem remains the same
that you will have to keep,
yeah,
that's not a bad architecture.
You can avoid it in memory
and then just store your games in Redis
and then you get them back
and then you don't need to worry about stickiness.
People can be connected to separate servers,
server 1 and another user in the same room,
let's say user 2 is connected to server 2
and then you know,
they're both playing the same game.
They're both playing the same game,
## [21:30]
which means user 1 is in room 1
and user 2 is in room 2
and you don't store anything in memory.
You store everything in Redis.
Then what will happen whenever I play a move?
If I play a move over here,
let's say E3, E4,
this move first reaches the server.
The server gets the current state
of the room from Redis.
It doesn't have it in memory anymore.
So it will ask Redis,
here,
what is the current board over here?
Redis will return it.
It will check.
Can I apply this move?
Yes, I can.
It will tell Redis key are yellow.
This move has been applied.
It will also need to publish this to the other server
that will let the other party know
this move has been played.
So yes,
this is a decent architecture.
What is the downside?
Very small downside
## [22:00]
is there will be some higher latency
to get the moves in memory,
which is fine.
So people can connect to other servers.
People don't have to worry about
connecting to the same server.
Why can't you exactly?
So someone asked,
why can't you use a combination
of Redis and WebSockets for state management?
How do we clean the data
when the user becomes inactive?
Cleaning up data is a good question.
If the user becomes inactive,
if I die,
the game state will remain here
until the 10 minute timer is reached.
And then you know,
you have some process
looking at this game has been abandoned.
It tells the database
this game has been abandoned
and you remove it from memory.
Whenever a game ends
is when you can remove it from memory
because people will no longer
## [22:30]
be sending moves to you.
People will just be asking
for the history of the moves
that you can get from the database.
Great questions.
Re-share screen.
Let me do that.
How to connect to the user
to the same server
to maintain stickiness?
Yeah, there are various ways.
That's a good question.
If you use a load balancer,
then also there is a way to do it.
But generally the architecture
that I've seen is
as I told like a few seconds ago.
Can you maintain a bunch of these servers?
Whenever the user comes to your website,
you first ask another service
which you know is usually
called the router service
because it's routing you to the right server.
You ask the router,
"Hey, I want to connect to room one.
Can you please tell me
## [23:00]
the current server for room one?"
The router checks.
Is someone else in room one?
No one is in room one.
Let me find the server
that has the least CPU usage right now.
Let's say it's this one.
So it'll assign room one to this room
and it will let the party know
please connect to server
whatever you know
backend1.gather.town
and then you know
this guy will connect to backend1.gather.town
and then anytime another user comes
and says,
"Hey, I want to connect to room one
it'll last the router."
The router will be like
"Achya, room one is part of backend one.
So please connect to backend one."
This gets even more interesting
and complicated.
When let's say the server goes down
let's say backend one went down
then the router needs to tell everyone
"Please connect to backend two now."
## [23:30]
So the router needs to make sure
that at every point
it knows all the alive servers
if you want a little bit of a detour.
You know, this is how it happens
in a bunch of applications.
You have the router
and you have a bunch of servers currently.
You know,
game1.hundredxdevs.com
if you're creating a sticky architecture then
game2.hundredxdevs.com
and the router knows
the health state of these guys.
It knows Ketchup
this is healthy, this is healthy.
How does it know it?
Every 10 seconds they tell the router
"Hey, I am healthy."
This is called heart beating.
## [24:00]
This server heart beats every 10 seconds.
"Hey, I am alive."
"Hey, I am alive."
"Hey, I am alive."
"Hey, I am alive."
So the router knows
"Ketchup, I currently have two servers.
Game1, game2."
And whenever users come
before they connect to any of the game servers
they first ask the router
they also maintain a website connection
with the router.
They ask,
"Hey, I am connected to
I want to create a fresh room
called room 1 for chess."
Then the router will be like
"Hey, I have two servers.
What is your CPU usage?"
Because whenever they push the heartbeat
they will push their CPU usage
with it.
"Hey, I currently am at 2% usage.
I am at 5% usage."
So this guy knows.
"Hey, this is the least used server."
It will let this guy know.
"Hey, please connect to game1."
## [24:30]
That is the least used server right now.
It will also maintain.
"Okay, room1 is now connected to game1."
This guy will connect to this server
and do its thing
and then eventually as more people join
they'll ask the router.
The router will be like
"Hey, you want room1?
Please connect to game1.
Setting person also connect to game1."
So on and so forth.
That's how you maintain a fleet of servers
and make sure the person connects to the right home.
Was this clear?
A little bit of a detour.
But generally, can we proceed?
Can we now proceed to writing some code?
That's what we've discussed a little bit right now.
All right.
Great-ish.
Cool.
Let's write some code.
Let's understand how you do state management.
If you are going to now store some state in your server,
how do you do it?
## [25:00]
And the answer is,
as I said, this is the ugly approach.
We can write this ugly approach,
but let's just write the correct approach
by creating some classes.
Let's skip this slide for now.
Let's understand how would you
maintain state of a game in the backend server.
Can you do something like this?
Can you just store it in an object on the server?
Yes, you can.
But there are some downsides to this.
The downside purely being, you know,
you directly interact with the data.
You are like, oh,
whenever a user tells you a move,
you have to move,
you literally do moves.game1.moves.push.
There is no easy function for you to call.
You can't simply be like,
game1.addmove or something like that.
## [25:30]
I think we will have to write everything.
Let's write everything from scratch.
Let's create a fresh Node.js project
where we write ugly way to do state management
and then slightly better way to do state management.
So all the code is here.
We can slowly try to sort of build up on it.
But yeah, let's create three files,
one called store.ts,
one called index.ts,
one called logger.ts
that do very basic state management.
Let's also take a break.
Let's take a seven-minute break plus first,
then we will proceed.
I think, you know,
little delay of the class is going.
I want to make sure before we write code,
let's take a break.
And until then, I will look at Q&A.
Take a breather.
## [26:00]
Let me also think a bit.
Do we have to directly write,
dive into singletons?
Or do we first write the ugly code?
And we will restart at 7:50.
Let me look at Q&A until then,
starting from the bottom.
Recap, please.
That's a good point.
I should recap.
Let's quickly do a recap of what we're learning.
We're learning the very first thing about
stateless versus stateful backends.
That is how we spent a decent chunk of our time today,
40 minutes.
Now we are going to dive into,
how do you do state management in backends?
If you are going to store some data in your backend,
which could be the chess game data,
or if you're playing PUBG,
then it could be the coordinates of a user,
## [26:30]
so on and so forth.
How do you store it in JavaScript?
Is there an easy way to store it?
Or should you just create a variable called,
you know, const games equal to empty array,
and just shove everything in there?
Or is there a cleaner way to do something?
How do we understand the singleton pattern,
which actually is the cleaner way to store data
if you ever want to?
This is one.
The other way is,
you can also use Redux on the backend.
I don't know how many of you know this,
but Redux works not just in a frontend,
it's a state management framework.
It works on the frontend,
also works on the backend.
So you can either use singleton pattern,
the way we will discuss today,
or you can use Redux on the backend for state management.
Lastly, we will try to,
I don't think we have time,
but we'll try to implement pub subs
for singleton pattern today,
because you know,
that is another place where singleton comes into the picture.
This is a common architecture used in many places.
## [27:00]
State management is one,
but you know,
if you want to maintain pub subs,
it's also a decent place where singletons come into a picture.
This is what we are supposed to do today.
What did we learn first?
We learned about stateful versus stateless backends.
Usually,
you strive for your backend to be stateless.
What does stateless mean?
It means you will not store any in-memory variables.
You will never store your moves over here in a chess game.
You will never store your coordinates over here in a pubg game.
You will shove everything to a database,
and your user will sort of hit your request.
Let's say this is a chess game.
The user will tell you,
I want to make this move E45.
The backend will first call the Postgres database,
bring the data in,
## [27:30]
validate,
post the data,
and then let the other party know,
okay, here is your move.
So that is what state less servers are.
All HTTP servers,
if you're creating an e-commerce website,
if you're creating any website,
mostly they'll be stateless.
Stateless are very easy to scale.
You can just bring up more machines,
bring down more machines,
and you're good to go.
You don't have to worry about stickiness at all.
But if you have a stateful server,
if you're creating pubg,
then everyone who's currently in the same room
needs to be connected to the same server,
because this server stores their coordinates in memory.
It stores them in a variable called coordinates of all users.
"Why does it store it here?
Why does it not store it in a database?"
The answer is the user is updating their location very frequently.
Every second they're telling you,
## [28:00]
I moved up, I moved left, I moved right.
If you start storing it in a database,
how long will it take for everything to go to the database?
Which is why you just avoid storing anything in the database.
Everything is stored in variables over here.
Question is, what is the cleanest way to store data in variables over here
and not store it in the database?
How do you do state management in TypeScript?
This is what we're discussing next.
Do we now understand that quickly?
I'm assuming we're not doing another poll.
I'll just look at Q&A and then we proceed.
Is it illegal to do rate-limiting attacks to get OTP in India?
I don't think I can answer that question.
I don't think, I don't know, I don't know.
Probably, don't do anything stupid with it, but yeah.
## [28:30]
What happens when a server goes down and the router is aware of the server,
how stickiness is maintained in this scenario?
How does data move from one server to another?
Great question.
Again, these are things that you are in a very big application like Gather.
But basically what happens is, let's say the server went down.
Then it will stop heart beating to the router.
It will stop telling the router, okay, I'm healthy.
So the router will realize after 10 seconds,
I haven't received a heartbeat from the server.
It means it has gone down.
Who all were connected to game one server?
Let's say this guy was connected to game one server.
Kill the wrong server, you get the idea.
Let's say this server went down.
This person was connected to this server.
The router came to know after 10 seconds, yeah.
## [29:00]
This server went down.
So what we'll do, it'll push to these guys.
Okay, please move over to game two.
So all of these clients will move on to this other server.
And as soon as the client moves here,
it will tell the server, hey, I'm part of, you know, room one.
I'm part of room one.
And then the server will bring the state of room one from DB
over here, and you're good to go for a chess game,
for a Gather Town-like game, for a PUBG-like game.
You don't need to...
Then it becomes tricky, right?
What happens in a PUBG-like game
when you're not storing any data in the database?
In that case, this will just send the new coordinates,
new location, hey, this is where I'm currently at.
## [29:30]
I am at position 1, 2.
And then everyone will refresh their server,
push their current state to the server,
and then, you know, the server will know,
okay, this person X1 is here,
X2 is here, so on and so forth.
So yeah, this is exactly what happened in Gather,
at least while I was there.
Okay, you know, if a server went down,
a new server came up,
everyone pushed their state,
yeah, I was here, I was here, I was here.
The server becomes aware of this,
and, you know,
let's everyone know that this person is here,
this person is here,
then, you know, continues as it could.
What happens if another person leaves?
If another person leaves,
then the server doesn't need to know their location.
Everyone else will know they're gone,
so on and so forth.
All right.
## [30:00]
Can you give an example of a stateful application
in an enterprise MNC setting?
Rarely, if at all, you will see that,
you know, as I said,
every company will strive towards statelessness.
That's the thing that you aim for.
We will try to avoid state as much as possible.
So it mostly makes sense, you know,
it makes sense in every sort of application
that I've usually worked on.
So chess, real-time game exchange,
in all three of these,
you have to store memory data,
but most applications,
you know, whatever, as I said,
ecom website or most enterprises
don't need to worry about these things.
All right, we're at 750,
so I will proceed now here.
Let's write some code.
## [30:30]
Let's write the Agree code first,
and then we will write the better code.
Okay.
We are creating,
trying to create or simulate a chess-like game.
We won't be writing the WebSocket logic for it.
We'll be writing some simple dummy data
and try to simulate what happens when a move happens.
All right.
Cool.
Let's open Visual Studio Code.
Let's create a empty TypeScript project.
Let me...
mkdir week 21 second live class.
Let me open this in Visual Studio Code.
I would urge you to do the same
in case you want to code along.
If not, that's fine as well.
But I would urge you to code along
## [31:00]
if you have the time
or if you feel like it basically.
Cool.
Open an empty folder in Visual Studio Code.
I'm going to give you guys 20 seconds to do it.
Hoping this is...
Not hoping.
This is simple, right?
Create a fresh folder.
Open it in Visual Studio Code.
10 more seconds and then we will proceed.
All right.
Initialize an empty Node.js project here.
What are the steps?
npm init-5 to initialize the package.json.
npxtsc-init to initialize the tsconfig.json.
## [31:30]
Are all of these steps present somewhere?
Yes.
They are present on slide number.
Three out of six.
So if you...
Oh, maybe not.
The steps aren't mentioned here.
The actual files are.
So the steps are, again,
npm init-y to initialize package.json.
npxtsc-init to initialize tsconfig.json.
What's the next step?
Change the rootdir to ./src.
Change the rootdir to in tsconfig.json to ./src.
## [32:00]
Change the outdir in tsconfig to ./dist.
Hoping that's straightforward.
Nothing out of the ordinary here.
I've done this many times.
Create a new folder called source.
And here we will be writing all of our logic.
Here we will be introducing a dummy chess-like game
with in-memory state.
Cool.
Let's start with the first file.
Call it index.ts.
Start with the second file.
Call it store.ts.
That's good enough.
But here let's add a third one called logger.ts.
So three files I've introduced.
We'll be writing the code in all three of them very soon.
But introduce three files.
Index.ts, logger.ts, store.ts.
## [32:30]
The thing to learn today is store.ts.
How can you make this better and better
than, you know, having a simple variable?
How can you introduce classes?
How can you introduce singleton pattern on top of classes
is what we'll be aiming for in this class.
But first we'll start in a very simple in-memory variable.
In store.ts is where we will export a variable.
Let's say export const games equal to an empty array.
The current list of games that I need to keep track of,
my state will be stored in a single variable called games
in a file called store.ts.
I'm not introducing redux.
I'm not introducing singletons,
which is something we will learn very soon.
## [33:00]
But for now the most ugliest way to maintain state.
It would be nice if you give it a type.
We've understood TypeScript now.
So I'm assuming you understand this code interface game,
which can have, you know, an ID, white player name,
let's say, which is a string, black player name,
which is a string.
And then move, which is an array of strings.
Let's say e4, e5, d4, d3, so on and so forth.
But try to give it a type.
Even if you don't give it, it's fine.
You can always do an any array.
This works.
But generally, you know, I think by this point,
you should be able to give types to your arrays.
## [33:30]
This is the simple store.ts file that you can find
in the slides as well, right here.
The third one called store.ts.
The interface is a little different.
This one has an ID.
It doesn't matter either way.
Next step is creating a logger.ts.
Let's say there's a file whose goal is to just log
the state on the server, nothing more.
Okay, by every five seconds,
we should log the state for some reason.
Forget what the reason is.
So how will this run?
It'll be like, bro, import, whatever, games,
prom./store, and then start an interval,
setInterval, every five seconds, console.log games.
## [34:00]
Does that make sense?
The goal of this file is to just log games
every five seconds, nothing else.
Maybe what you can do is create a function
that says startLogger, and then inside that function
do this, export this function from the logger.ts file.
The reason I created a function is so you can import
the function here and actually call it.
Otherwise, unless you import this file,
the file code won't run.
So, you know, the interval won't start.
So feel free to, not feel free to,
just create a function out of it.
If you wanted the code for this to copy,
paste, again, it is present.
## [34:30]
Here in logger.ts, you can copy the specific function.
Lastly, index.ts, whose goal is simple.
Here, we need to simulate updating the state.
We are not actually creating a chess game.
We will eventually, by the end of the class,
not exactly, like very close.
But here, we are just simulating.
Here, eventually, users will come
and they will update the state.
They will push something to the games array.
They will update the games array.
They will push moves over there.
So, let's try to simulate that by doing a set interval,
games.push, you know, a random game.
Let's say id, math.random.
And white player name, some random name,
## [35:00]
black player name, some, what's a good black person name?
Not bob.
Denzel.
And then, moves, which is an MDI.
Every five seconds,
I'm going to push to this array.
That is all that is happening.
The other thing that it will do is,
start logger to import,
and just call the start logger function,
so that it starts logging the state.
We have been able to sort of create
an in-memory database,
an in-memory store, which is nothing.
These are all fancy words.
In-memory database variable.
We have been able to create a simple array
## [35:30]
that we are using everywhere.
The reason I'm stressing so much on this
is because you don't usually do this.
You don't usually store any data on your server.
Your servers are stateless.
Your servers are arrayless.
You don't store anything on the server like this.
We are doing it because we are playing a real-time game
to challow for latency.
Or, you know, as I said,
a bunch of applications need to do it.
But the reason we are creating so much
how out of this is because
this is not usually done.
State management is not usually done on the backend.
Because there is no state to maintain on the backend.
The backend servers are stateless.
Hopefully, this is also straightforward.
In the end, we have created three files.
Index.ts is the file that we will run.
Which imports the game and the game's array.
And pushes to it every five seconds.
## [36:00]
A random game.
Can there be other things here?
Yes, I could do a game of 0.moves.push.
I can update the state.
Just like I would in, you know, a real game.
Let's not do it.
But you get the idea.
Here, you will actually create a WebSocket server.
If you look at the code base of chess.
If you go to github.com/
If you look at the WebSocket server here.
Apps/ws/source/index.ts.
What is the code here?
There is a WebSocket server that is created.
Ideally, you would do this.
Create a WebSocket server.
Catch all the events here.
And then update the state.
Then update this game's array.
## [36:30]
But you know, we're just simulating the same thing.
By putting a set interval.
We don't want to create a WebSocket server.
That pushes in data.
So let me just create an interval.
That is updating the state every few seconds.
What happens here on the real chess website?
There is a connection that happens.
Someone connects to your WebSocket server.
And then they push you a bunch of events.
That somehow reach state.
This is something we will explore by the end of the class.
A little bit.
But this is the real thing.
This is just a simulation of the same thing.
Hopefully that's clear.
If you're simulating, updating the game state.
We're also logging it.
So we can see.
Is it being updated every five seconds?
So on and so forth.
Let's see if this actually runs.
Node.disk/index.js.
Let's see what gets logged after every five seconds.
## [37:00]
Firstly, an empty array got logged.
Did I do a set timeout?
Then a slightly bigger array got logged.
Then an even bigger array got logged.
So we were able to do state management on the backend.
It's not the cleanest.
But we are able to update a variable.
You might argue.
This though is very simple.
This though we know.
In fact, why did you go so fancy, Akirat?
You could have just done this const games.
You could have just stored it in a top level file.
Why did you create a separate file called store.ts?
That's a good point.
You can shove everything in the same file.
Like same file and then you have a global variable called games.
## [37:30]
That works as well.
This is just slightly better structured.
If you have it in various files.
Do we understand this code and how it is running and what it is doing?
Of course, it's doing it in a dummy fashion.
Every five seconds, it's updating state.
In the real world, this would happen by WebSockets.
But do we understand this much if we do?
Then we will do slightly better state management using singletons.
Pretty good. 85%.
Good, not great.
But I will proceed and take questions at the end.
What is the problem in this approach?
We have a separate file.
## [38:00]
Seems like we have some structure as well.
Why do you have to do anything else, Akirat?
This is good state management.
Sort of true.
The problem is whoever is updating the state has to do this.
You have games or dot or you know whatever.
Zero dot moves dot push e4.
They have to actually open the file and understand that this is an array.
I need to update it.
Wouldn't it be nice if they could do something like this.
Game dot add move e4.
And you know for the specific room one.
Wouldn't it be nice if we structured our state a little bit better?
Arguable you might say Akiratai like this.
But generally you know it's a good idea to structure everything in a way.
## [38:30]
Whoever is calling your function doesn't have to worry about.
Oh, this is an array.
So I have to push it a certain way.
They can simply call an add move function.
Or you know an add game function.
And update the state without worrying about the internal logic of how state is making.
The other benefit of creating a class like this is.
You can always update this class to rather than storing it in file system.
Store it in redis.
Rather than store it in redis.
Store it in postgres table.
You can always update this class.
You can create multiple versions of this class.
So you know initially you can do a redis.
Storage dot add game.
Then you can do a local storage dot add game.
## [39:00]
Then if you want you can do a you know postgres storage dot add game.
So you can create multiple classes that have similar signatures.
If you've heard of you know extending classes implementing classes.
And that way you know you just change the class that you're sort of using.
Rather than doing this.
So first you are doing games dot push.
Then if you have to ever change this to redis.
You will have to do a redis dot.
Exit directly over here.
It's just cleaner to do all of this in a class.
So let's understand how can you do state management in a class.
How should I change store dot yes.
To not export a variable.
But export some class.
## [39:30]
That let's say it's called you know.
Game store.
That exposes functions like add game.
Then you know.
Add move so on and so forth.
Rather than worrying about you know.
Rather than doing a variable and pushes like this.
That's what happens in the next slide.
What is the problem?
This will work.
But a lot of times you need to attach functionality to state as well.
Let's see if we can do that by creating a class called game manager.
And expose some functions on top.
There's a callout here that says.
Another very common way to store state.
One is classes that we're discussing today.
Other is you can also use Redux on the back end.
You can use Redux.
In a back end application as well.
It's not just a react only state management framework.
Classes and singleton pattern.
Let's see how things update.
## [40:00]
If you introduce a class rather than a variable.
Kr this game dot store dot yes.
I don't want it to export a variable now.
It will export a class.
Export class game manager.
Which will have a constructor.
And then you'll have a add move function.
Game ID string move.
Have you know the current games stored.
So this dot game is equal to empty array.
And then whenever there's a move.
You do a you know.
You find the game.
And then you do game dot moves dot push.
Whatever the current move.
## [40:30]
So I wrote this little too quickly.
I will explain this in a moment.
But yeah add game.
Let me add just one more thing.
There you go.
There you go.
Rather than exporting a function.
Sorry an array.
I export a class.
The class does have an array.
But this is hidden from the world.
This is an array it maintains.
It has a this dot games.
But it exposes functions like add move and add game.
So that in index dot ts.
## [41:00]
What can you do?
You can be like const game manager.
Equal to new game manager.
This is exported from here.
And then rather than doing a games dot push.
You can simply be like games dot add.
This is my ID.
Of course you should probably send the first name
and last name here as well.
But you get the idea.
Game manager dot add.
Isn't this slightly cleaner.
Way for you to update state.
Yes it seems a little more cleaner than doing a variable dot push.
So do we understand this by looking at it?
Or is this class a little jarring?
What have I done?
Let me repeat.
I have created a class now.
## [41:30]
Rather than doing export const games equal to this.
Rather than doing this.
This is what we were doing earlier.
When you do this.
Then you have to you know have variable logic here.
If you do this.
You create a class.
Which itself maintains the games.
When you do an add game.
It pushes it to the games.
When you do add move.
It finds the right game with that specific ID.
And adds a move.
You can similarly have a remove game function here.
So on and so forth.
Creating a game manager is slightly better or cleaner.
When using it in various places.
So this game manager is a better way to do state management.
Do we understand this?
Why this is slightly cleaner?
## [42:00]
Especially when calling the functions.
How would logger dot es change?
Akira.
It would also be something like this.
Game manager from store.
Do you think this is right?
If I do const game manager.
Equal to new game manager.
And do a game manager dot.
Whatever log over here.
And let's say this has a function called log as well.
If it simply does a console dot log.
This dot games.
Is this right?
Or is there a problem here?
Can I do this?
Or do I have to do something else?
Can I recreate the instance of game manager here.
And call game manager dot log.
And have a separate instance here.
## [42:30]
In index dot es.
And do a game manager dot add?
No.
This is a different object.
This will keep adding it to this game manager.
And the logger has its own game manager.
It's similar to me doing you know.
Const games equal to empty array here.
And then doing a.
Const games equal to empty array here.
This will keep pushing to the games array.
But this guy.
Has a separate instance of games.
Which is why.
You can't re-initialize.
The game manager in both the places.
If you do it.
This logger will keep emptying the.
Logging the empty moves array.
Because nothing is being pushed here.
I'm never doing a game manager dot push.
For this game manager.
I'm doing it for the one that exists in.
Index dot es.
Let's see if that is actually the case.
## [43:00]
If I start.
The process locally.
Tsc dash b.
Nold slash index dot es.
You will see the thing that.
Gets logged every five seconds.
Will always remain empty.
Because.
I never add it to this game manager instance.
I only add it to the one that exists in.
Index dot es.
How can you fix it?
I'm assuming it's.
Easy for you to understand how you can fix it.
You can just export game manager from here.
And import it in.
Logger dot es.
That will create a circular dependency.
Index dot es would depend here.
Logger dot es would depend here.
So what you can do is.
You can export game manager.
In the store itself.
Here this is the class.
## [43:30]
But I'm creating a single instance of game manager.
This one right here.
Everyone please use this.
Don't create your own instances.
And that way.
Import this here.
And import the same thing in logger dot es.
Rather than reinitializing it.
Just import the single variable that this guy exports.
And then.
Right.
It'll just work now.
Because you're using the same store everywhere.
You're using the same instance of game manager everywhere.
First time it's empty.
But second time I would assume it works.
Why is this?
I'll get the idea.
Do we understand this?
How we have converted from a variable.
To number one.
We have converted to a class.
And number two.
## [44:00]
We have exported a single instance of that class over here.
Do we understand this?
If we do.
Then we'll understand what are singletons.
And why they become useful in this case.
78%.
Let me answer a few questions.
And then we will proceed.
Maybe for the next five minutes.
Let me answer some questions.
Then we will do.
The singleton pattern.
Which is you know.
The even better approach over here.
The third approach.
What are we currently at?
We're at the very first approach.
This one right here.
Sorry.
This one.
The bad approach over here.
## [44:30]
Slightly better approach.
We have done bad approach and slightly better approach.
We're supposed to do the singleton pattern.
But before I go there.
Let me quickly open Q&A.
Do you just want a recap?
Or do you want something else?
Use add one.
Quick recap.
Game manager thing recap.
Great.
So let's recap game manager.
What did I do initially?
I said export games equal to empty array.
I said everyone use this.
Whoever wants to use it.
Please do a games.push.
Or do a games of i.moves.push.
Call the API like this.
This is what I am exposing.
I am not going to write any logic for you.
I am going to export a games array.
You figure out how to push to it.
How to pop from it.
## [45:00]
Then we said.
Why not create a cleaner thing?
Why not create a class called game manager.
That we expose from here.
That itself keeps track.
Okay.
Forget this.
You can also do this.
Export const games equal to empty array.
And then export a few functions.
Export function.
Create game.
That you know.
Just does a games.push.
And then export function.
Add move.
So on and so forth.
You can do this.
But if you know.
There is some data.
And a bunch of functions.
That mutate that data.
That is exactly what classes do.
What are classes?
You create an instance of a class.
You call a bunch of methods on them.
## [45:30]
To update the data.
To get the data.
So rather than doing this.
You know.
You expose a clean API.
For others to update the store.
Just export a class.
Here.
This class has.
An attribute called games.
Initially.
The games are set to an empty eye.
But if someone calls add moves.
Then I will add some data here.
Or update this games variable.
If someone calls add game.
Then I will add the game.
Here I will add the move.
And if someone calls log.
I can log all the current games.
So rather than exposing functions from here.
I create a class.
And then expose the class over here.
Okay.
Why not create functions?
## [46:00]
Why not just write everything wrong?
It just gives you better structure.
Right?
A class can be extended.
If I create this class.
Calco.
I can create another class.
Called export class.
Redis game manager.
Which extends game manager.
And you know.
Use all of these function signatures over here.
Overwrite the function signatures.
I can write.
Implements.
Some abstract class.
Called game manager interface.
And then you know.
Define a.
Abstract.
Class.
Which has you know.
A method called.
Add three methods.
Then all of these.
Redis game manager.
And game manager.
Can implement the.
Game manager interface.
So on and so forth.
## [46:30]
The benefits that classes give you.
Do you need to create classes?
No.
But what benefits do they give you?
Okay.
If we created a game manager.
Then we can also create a redis game manager.
In the future.
If we let's say.
Want to persist this data in redis.
We can also create a.
Postgres game manager.
And then we can decide.
They are.
Should we use the.
In memory game manager.
Should we use the postgres game manager.
So on and so forth.
So.
That is why it's a good idea.
To create a class.
Rather than your.
Export functions.
You can totally export functions.
You can totally export a variable over here.
But creating a game manager class.
Gives you sort of better structure.
To whoever is calling it.
We export this game manager.
Create a new instance of it.
And export it.
And everywhere.
I can simply call it add game.
If I change this in the future.
## [47:00]
To let's say a redis manager.
All I have to do is.
Export redis manager.
And now everyone.
That was importing it.
Will now be able to.
Put data in redis.
Rather than storing it.
In memory.
That is why.
You want to.
Create a class.
That other people can use.
Rather than simply.
Expose functions like.
You know.
Export function.
Add move.
Which updates some.
Games array over here.
Do we understand.
Why we have used a class.
Over here now.
Maybe that was a better approach.
Go explain.
Why we need classes.
Or you know.
What benefits to classes providers.
Great.
90% is beautiful.
## [47:30]
87%.
Cool.
What is the problem.
In this approach.
There is not a very big problem.
There is one small flaw.
In this approach.
That.
Single.
Tens.
Take away.
This is good enough.
You don't really need singletons.
But in a lot of code bases.
You will see singletons.
And not understand what's happening.
Which is why I'm introducing it.
But this is good enough.
If you export game manager.
From here.
And everyone uses it.
Everyone is using the same instance.
Of game manager.
You don't have to worry about TR.
This guy will you know.
Create a new.
Game manager instance.
And then you know.
Have a separate instance.
Than the one that's exported from here.
So this is good enough.
But people can still create.
## [48:00]
There might be a new developer.
That comes in your team.
And then he's like.
I'm going to create a new file here.
Called db.ts.
That will take the state.
And put it in the database.
And by mistake.
He might do this.
Const game manager.
Equal to new game manager.
And nothing complained.
No.
There is no red squeezy.
That you see here.
We are allowing them.
To create a new instance.
And this guy might do whatever.
Db. push.
You get the idea.
Db. push.
Game manager.
Or you know.
Create.
Game manager.
Games.
So you're.
There is scope for making a mistake here.
Will people make mistakes?
Probably not.
Whoever is the new developer.
That joins the team.
Will look at index.ts.
And understand.
Okay.
I have to import the instance.
## [48:30]
They will simply import the instance over here.
And you know.
Do whatever they're supposed to do.
Game manager.
Db. create.
Game manager.
Games.
But.
They could.
Do this.
They might create a new instance.
So can we somehow.
Can we somehow.
Add a red squiggy here.
If someone tries to create a new instance.
Can we enforce.
Okay.
Only a single instance can be created.
That is what.
Singleton.
Pattern lets you do.
Singleton pattern says.
Okay.
If there is something you want.
Initialized only once.
Then.
Use the singleton pattern.
Okay.
By mistake also.
People will not be able to create.
New instance of it.
Right now.
You could argue.
Okay.
We are creating a single instance.
## [49:00]
We are exporting this.
And you might say.
Okay.
I will just do this.
I will stop exporting game manager.
So whoever wants to import.
They can't even import this.
So they won't be able.
To create a new instance.
That is great.
That is actually a great answer.
Yeah.
You don't necessarily.
Have to create singletons.
But you know.
It's a common pattern you use.
It provides you some benefits.
Like you know.
Enforcing.
No one will be able.
To call the constructor.
Which is why.
You learn about them.
But is this good enough?
It's good enough.
Do we use singletons?
Yes.
Throughout our code bases.
All of them.
Be it chess.
CMS.
Maybe not delete code.
But chess and CMS.
Throughout use singletons.
So let's understand this pattern.
What do you mean by pattern?
You know.
There are very common patterns.
## [49:30]
Many of them.
The ones that you usually use.
Are singletons.
Or one thing called strategy pattern.
Others are rarely used.
We will understand singletons today.
If we need.
We can understand strategy pattern also.
But not needed as.
Not used as much as singletons.
Singletons are the only ones.
That have seen used.
Let's see.
How can you enforce.
Okay.
No one can create.
This game manager class.
How can you enforce.
Okay.
No one can ever call.
New game manager.
And the answer is.
Just make the constructor private.
If you make the constructor private.
No one can call.
The constructor from outside.
## [50:00]
Which means.
No one can.
Do a new game manager like this.
There is no way.
You have made the constructor private.
Which means.
No one can call.
New game manager.
But how will we create.
The very first instance.
We have to create.
At least one instance.
Right.
It is called.
Singleton pattern.
Which means.
At least a single.
At least a single instance.
Should be made.
If you do this.
Not even a single instance.
Can be made.
Yes.
A single instance.
Can't be made from.
Outside the class.
But you can create an instance.
From inside the class.
Let's see how.
There is something called.
Static variables.
## [50:30]
Static variables.
And static.
Methods.
If you are from the Java world.
You probably understand this.
If you are not.
Let me explain.
Static variables.
Mean.
Here.
Whenever someone.
Creates a new instance.
Of game manager.
Right.
Let's say.
This was not private.
The constructor was public.
Whenever someone.
Created a new instance.
A new games.
Array was created.
Right.
If I create two instances.
Then there is.
A games.
Array.
For this guy.
There is a games.
Array.
For this guy.
There are two.
Separate games.
Arrays.
And if I ever.
You know.
Do a game manager.
One.
Dot.
Add.
Game.
Then it gets added to the first one.
Basically.
This becomes.
## [51:00]
Some value over here.
Attributes are not.
Associated to.
The class.
I repeat.
Games.
As an attribute.
Only comes into picture.
If you create.
A new game manager.
If you create a new.
Object out of it.
Otherwise.
This has no value.
That never exists.
Do we understand this?
Do we understand how.
All of these attributes.
And all of these.
I can never do.
You know.
Game manager.
Dot.
Add move.
I have to call.
Add move.
On an instance of it.
On an object.
Of the class.
I can't call it.
Directly on the class.
Do we understand this?
## [51:30]
If we do.
Then we can understand.
Static methods.
Static activities as well.
We understand this.
Sort of.
83% is good.
If we understand this.
What are.
If.
What if I want to do.
You know.
Game manager.
Dot.
What can you do.
On a game manager.
Destroy.
Not destroy.
What is a good static method here?
Game manager dot.
I can't think of a good.
Example over here.
What would you want to do.
On the game manager.
## [52:00]
Clear.
Sort of.
Yeah.
Let's say.
Not.
Not.
Not exactly.
Needed.
Sorry.
Makes sense.
But let's say.
You have to do this.
K.R.
Game manager dot clear.
Let's say.
Clears.
All the instances.
It will clear all of them.
So you don't want to.
You know.
Call small game manager.
Dot clear first.
And then game manager.
One dot clear.
And then you know.
Dot clear.
And so forth.
You want to create a global function.
That does this.
How can you do it?
You can define a static function over here.
Add logic to clear everything.
If you.
Create a function that's static.
It can be called.
Directly on the class.
And not on an attribute.
So if you ever want to do something globally.
## [52:30]
Yeah.
Do this.
On.
Game managers.
Not necessarily on game manager one.
Or game manager two.
Do it.
In a more abstract sense.
Which means.
You know.
Do it on the class.
And not on an object.
You create.
Static classes.
Why am I introducing.
For static methods.
Why am I introducing static methods?
Because.
We want to make sure.
A single instance is created.
We are understanding.
The singleton pattern.
So you can't.
Ever create this yourself.
You can never call it.
New game manager.
If I make the constructor.
Private.
But you can.
Expose a function called.
Get singleton.
Or.
Get instance.
## [53:00]
Which is static.
That is why.
I am introducing static methods.
Because.
If you cannot.
Initialize a new object.
How will you get.
The singleton object.
That is created.
If the constructor itself.
Is private.
You cannot do this.
How will you get.
The only one.
That we want to exist.
The answer is.
By creating a.
Static method.
Called.
Get instance.
What will the.
Get instance.
Method do.
It needs to.
Create a single instance.
Of game manager.
And return it.
So it needs to.
Do something like this.
Const.
Game manager.
Equal to new game manager.
Notice.
There are no.
Ed's queries here.
From inside the class.
I can call.
New game manager.
## [53:30]
Even if the constructor is private.
It can be called.
From inside the class.
So.
Game manager.
Get instance.
Is a static function.
That I can call.
I call it.
And then this.
Instantiates a new.
Game manager.
Instantiates a new.
Object of the class.
Rather than doing.
What we were doing before.
At the end.
I do export const.
Game manager.
Equal to new manager.
I will do.
Export const.
Game manager.
Equal to.
Capital game manager.
Get instance.
And what is this.
Get instance.
It will basically.
It needs to ensure.
If this gets called.
A hundred times also.
Right.
I will return the same instance.
Even if a lot of people.
Call this.
By mistake.
A developer.
Call this again and again.
I will make sure.
## [54:00]
Only one instance.
Is created.
And I will return that instance.
I will not recreate it.
Again and again.
How can it do it?
By.
Adding another.
Attribute called.
You can call it.
Whatever you want.
But instance is.
What it's commonly called.
Here.
I am going to.
Not just create a static method.
But also create a.
Static attribute.
What does a static attribute mean?
Again.
Something that is.
Associated with.
The class.
And not an object.
This is associated with an object.
But.
This instance is.
Static.
Which means it's associated with the class.
And what is the type of instance?
It is the same class.
## [54:30]
Which is why it gets a little confusing.
I'm confused over here.
Most people sort of get confused here.
Yeah you know.
Private static instance.
Of type game manager only.
Why?
Because this guy has to.
Create a new instance right?
It can check.
Okay.
Does game manager dot instance exist?
And if it does.
I will simply return.
Game manager dot instance.
Else.
I will.
Initialize.
Game manager dot instance.
Equal to new game manager.
And then.
Return game manager dot instance.
This is actually the code that you write.
To create a singleton.
But I can totally get.
If you don't understand it.
The first time.
So let's look at a few other places.
Where the same thing is created.
Let's familiarize ourselves with it.
Usually.
## [55:00]
The thing to do is.
Create a static.
Attribute called instance.
Create a static method.
Called get instance.
And now.
Wherever you want to use game manager.
No one can do this.
Const game manager.
Equal to.
New game manager.
Because the constructor of this guy is private.
So everyone will have to.
Use this.
And doesn't matter.
If you know.
Some random developer.
Went to tb.ts and did this.
This will still return.
The single instance that exists.
That is why it is called.
Singleton.
The question is.
How does it ensure.
A single instance is created.
Over here in the get instance function.
And the answer is.
It doesn't matter.
How many times you call it.
You could call this function.
From 10 different places.
It will check.
## [55:30]
The class that existed.
Does it have an instance attribute.
Instance attribute on the class.
Yes.
It is a static attribute.
Static attributes are associated.
Directly with the class.
And not with an object of the class.
Which is why.
If it doesn't exist.
If it already exists.
It returns it.
If it doesn't exist.
It lazily creates one.
Game manager.instance.
Equal to this.
And returns it.
Do we understand this.
Let me also share.
A few other pieces.
What this is done.
Let's go to.
The CMS repository.
And there you will see.
Cache.ts.
If you look at the cache.ts class.
Again.
## [56:00]
It has a.
Private static instance.
Of the same type.
Cache.
And it has a private constructor.
It has a.
Get instance function.
So this is like.
The common pattern.
You will see.
There was a class.
But to make sure.
It's singleton.
To make sure.
You cannot create.
Multiple objects.
Of that class.
You create a.
Static instance.
That's private.
Of the same type.
Instances of type.
The same class.
And then.
You make the.
Constructor private.
And you expose.
A function called.
Get instance.
Which checks.
Is there an instance.
Associated.
This should ideally be.
You know.
Whatever.
This instance.
Yeah.
This should be.
Cache.ts.
But you get the idea.
Does it exist.
If it does.
## [56:30]
I mean.
This works as well.
This over here.
Means.
The class.
And not.
An object.
But you can replace.
This with cache as well.
Is there an instance.
If there isn't.
Then you create a new one.
And either way.
You return it.
Another place.
Where you will see this.
This also.
Is.
Socket manager.
S over here.
There is a class.
Called socket manager.
It has a private static instance.
Which is of the same type.
Called socket manager.
I should make the constructor private.
It isn't right now.
And it has a static.
Get instance function.
Which checks.
Yeah.
Is there an instance.
Of this specific.
Class.
## [57:00]
Does this static instance exist.
If it does.
It returns it.
If not.
It initializes a new one.
And returns that.
So it doesn't matter.
How many times.
It's called.
Only once.
Will this go run.
Only once.
Will you.
Generate a new instance.
Of that class.
Do we understand.
Singletons.
Considering.
We look at.
Three good places now.
Which as you can see.
Use them.
Pretty similarly.
Wow.
Surprisingly.
91%.
I did not.
expect that.
Great.
So.
You know.
Let's just finish this code.
Very quickly.
There's nothing.
Yeah.
Pretty much.
You have this game manager.
You know.
You don't have to export this anymore.
You can simply.
In index.ts.
Go.
Game manager.
## [57:30]
Dot.
Get instance.
Dot.
Add game.
And then the same thing.
And you know.
Store dot.
Yes.
Sorry.
DB dot.
Or whatever.
Logger dot.
Yes.
You just.
Port this.
And you know.
Do this.
You will.
If you look at.
All of these code bases.
That I was just showing you.
You will see.
From time to time.
You know.
We call this.
For example.
Here I am doing.
Socket manager dot.
Get instance dot.
Broadcast.
Socket manager dot.
Get instance dot.
Remove user.
So on and so forth.
Great.
So if we understand this.
Then should we do some pub subs.
Or.
Should we.
Take a pause.
Because that's what.
The next thing is.
Pub subs for singleton.
This thing is.
Basically pretty interesting.
We'll be creating a system like this.
Where you know.
## [58:00]
You have a bunch of web socket servers.
Let's say.
And you know.
You have a pub sub.
And you have a million users over here.
Million users have created.
You know.
Web socket.
Connections to.
All of these randomly.
First person says.
I am interested in Apple stock.
Let's say.
Your front end is.
You know.
An application that looks like this.
Where you see all of these.
Prices.
Yeah.
This is the current price of.
This cryptocurrency.
This is the current price of.
This cryptocurrency.
So the users will tell you.
I am interested in Apple stock.
I am interested in Google stock price.
And the user can randomly.
Connect to any of your servers.
These servers now.
Don't have state.
These servers.
Don't have state.
They are completely stateless.
So the user can connect to any random one.
As any.
If two people are interested in Apple.
They will have to connect to the same server.
No.
They can connect to a random one.
And now.
## [58:30]
Some other external service is going to tell you.
Apple price is 200.2.
And this Pub/Sub needs to broadcast it.
To the right servers.
If this person was interested in Apple stock.
Then the server needs to tell the Pub/Sub.
Okay.
I am interested in the Apple stock.
Please give me the update.
And similarly this person.
And this server also.
If this person leaves.
Then this server needs to tell the Pub/Sub.
Okay bro.
I am no longer interested.
Don't forward me any more Apple stocks.
Updates.
This is what we are supposed to build.
But happy to do it offline as well.
And you know.
Answer questions right now.
I am open either way.
Should we proceed to the Pub/Sub section next?
Yes or no?
Oh boy.
## [59:00]
56% yes.
44% no.
Which is you know.
Bang in the middle.
So let me think.
But I think if 50%.
56% wants to get the majority wins.
But there is.
Let's do it.
Let's do 15-20 minutes.
I think that's enough to do this.
Because we won't be creating any WebSockets.
Or connections over here.
We will be getting this.
The benefit of learning this is.
Okay.
We need to implement this in chess very soon.
This is how you scale WebSockets servers.
You know.
If you want a person one.
Who is in room one.
Connects here.
And person two in room two connects here.
Even if they are in the same game.
Then you need a Pub/Sub to broadcast it.
I made an E4E5 move.
I validated the E4E5 move.
I send it to the Pub/Sub.
Pub/Sub forward it to the other server.
## [59:30]
Which is interested in it.
If the chess game has a million users.
Then you know.
You will have a million users here.
All of them will collect to various servers.
The Pub/Sub needs to broadcast.
Events of that room to every server.
So the reason I wanted to introduce.
This architecture was.
I wanted to introduce it enough.
And then if you want.
You can try to implement this.
In the chess repository.
Right now the chess repository.
Does not have Pub/Sub.
It has sticky WebSocket connections.
But if you want to scale.
Sticky WebSocket connections.
Which if you want to know.
The architecture for that.
You know.
Then just go here.
Just go here.
To the last section.
Where scaling the system.
This last 20 minutes or so.
I discuss the architecture here.
I'm going to discuss.
## [60:00]
Some implementation right now.
And if you want to code it.
Yourself you should.
If you code this yourself.
I can almost guarantee.
You know.
You'll be out of tutorial hell.
If you code it yourself.
The first time this happened for me.
Was when I wrote.
A multi pair.
Flappy bird game.
Where I wrote it myself.
I understood the architecture.
I understood some code.
But wrote this myself.
So if you want to.
You know.
If you are stuck in that stage.
I think.
I will give enough knowledge.
To be able to do this yourself.
Then write yourself.
Cool.
With that context.
Let's go into.
Pub/Sub and Singletons.
Before that.
What is Pub/Sub?
We discussed this a little bit.
In the past.
But let me quickly.
Share what is a Pub/Sub.
It stands for.
## [60:30]
Backends.
It lets backend servers.
Talk to each other.
How do they talk to each other?
If one backend server.
Wants to let other backend server.
Know something.
You know.
Which as I said.
In a chess game.
Could be.
You know.
The person one.
Is over here.
He is playing a game.
With person two.
Let's say.
Both person one.
And person two.
That are playing the game.
Are on the same server.
But there is a spectator.
There is someone.
Who is looking at the game.
From the side.
And spectating on the game.
That person.
Is let's say.
On the server.
Then whenever a move.
Is made.
It needs to reach.
This server right.
It needs to reach.
This user.
Which means.
It needs to reach the server.
Which is where you need.
Servers to talk to each other.
## [61:00]
Servers need to.
Talk to each other.
And how can they talk to each other.
Hakirath.
I will create an HTTP request.
From here to here.
You can do that.
But what if there is.
Another person over here.
On you know.
The other server.
Hakirath.
I will create two HTTP requests.
What if there are 100 servers.
You cannot create 100 HTTP requests.
Which is why.
You can create it.
But don't.
That's bad architecture.
So.
What can this guy do.
Whenever an E4.
E5 move comes.
Or whatever move comes.
It can just sell up.
Tell a Pub/Sub.
Here I am publishing an event.
On Room/Room 1.
That this move has happened over there.
E4.
E5.
And what does the Pub/Sub need to do?
It needs to be like.
Who was subscribed to Room 1?
And of course.
If P3 is here.
Even before this publish happened.
## [61:30]
This person will be like.
I am interested in all events of Room 1.
So.
Since this person says.
I am interested in all events of Room 1.
The Pub/Sub will get this message.
And forward it to the server.
Which will forward it to the end user.
That is.
One common use case of Pub/Subs.
For backends to talk to each other.
What is another common use case?
What are we building?
A stock ticker application.
People can be like.
Hey I am interested in the Apple stock.
And this person can also be like.
I am interested in the.
Current price of Apple.
So.
Wherever your service gets this Apple price from.
Which could be you know.
NSE.
Not NSE.
You get the idea.
N/SE.
Whatever is the New York Stock Exchange.
You get the price from here.
You.
You can totally.
You know.
Be like.
## [62:00]
This is a backend server of mine.
And this backend server will you know.
Send HTTP requests to whoever is interested.
You can do that.
But again.
A better architecture is.
A Pub/Sub which was just.
Made for this use case.
To the Apple stock.
And then whenever there is an update.
From New York Stock Exchange.
For the Apple stock.
I will publish to the respective servers.
Who can then take the responsibility of.
Forwarding it to the end user.
Do we understand what a Pub/Sub is?
Because if we do.
Then we can write some code.
And you know.
Do we understand what a Pub/Sub is?
Build a system like this.
## [62:30]
Great.
85%.
Would not wait.
But we will take questions at the end.
So let's understand.
How can you create.
A Pub/Sub.
Create a Pub/Sub manager class.
A Singleton class.
Called Pub/Sub manager.
Akira.
Why?
Can you do this without a Singleton class?
You can.
Probably.
Again.
As I said.
You can create.
You can just create a function.
Called.
That you can just export functions.
Called you know.
Publish and subscribe.
But it's generally a good idea.
To create a class for it.
So we're going to create a class.
Called Pub/Sub manager.
It will keep track of.
What all stocks are users.
On this server interested in.
This NodeJUST process.
Will keep track of.
Here.
People are interested in Apple stock.
Five people are interested in Apple stock.
So I will.
Subscribe to Apple.
## [63:00]
If all five of them left.
I will unsubscribe from.
Apple stock.
So.
That is what.
This specific class needs to handle.
It needs to expose simple functions.
Add user to stock.
Remove user from stock.
Remove user from server.
Things like this.
It needs to expose simple functions.
And.
Maintain the publisher/subscriber logic.
Tell the publisher/subscriber.
Hey subscribe.
Hey unsubscribe.
Things like this.
It relays the events to the right stock.
It's whenever.
Event is received.
Whenever.
An Apple stock update comes here.
It will.
No.
Catch up.
Hakirat wanted it.
Let me forward it to Hakirat.
So.
That is what this class needs to do.
Let's look at.
How you write the code for it.
Number one.
You need to start a Pub/Sub locally.
There are many popular Pub/Sub.
Redis is the one that we'll be using.
## [63:30]
So.
Try to run Redis locally.
I'm going to be a little fast.
So you know.
If you don't have Docker now.
You don't have the time.
If you do have Docker.
Try running Redis locally.
By running this command.
How does it start?
Redis Hakirat.
We've discussed this many times.
This is.
An actionable way to start.
Any service locally.
By using Docker.
The way.
We are.
The process that we are running today.
Is Redis.
Docker run in detached mode.
With this port mapping.
Redis.
If I run Docker PS.
I will see there's a Redis instance running.
Let me simulate.
Some Pub/Sub subscribes.
Let's show how Pub/Sub works in Redis.
There are steps here.
But you don't have to do this.
Let me open two terminals side by side.
## [64:00]
And.
Connect to Redis in both of them.
I have connected to the Redis server in two terminals.
Or Redis container in two terminals.
I can run Redis dash CLI.
In both of them.
And here.
I can publish an event.
To sub.
Publish an event.
I can write a command to subscribe.
To let's say Apple stock.
Subscribe to Apple stock.
Any update comes on Apple.
Please send it to me.
Right now I'm doing it in terminal.
Eventually we'll do it in a Node.js process.
And let's say I do a publish.
Apple 200.2.
That's the term price.
As you can see.
Whenever I publish.
It reaches here.
Let me start a third terminal.
## [64:30]
Where also.
I'm doing the same thing.
I'm subscribed.
To APPL.
Now there are two subscribers to the Apple stock.
I publish it once.
It reaches.
Both the places.
Of course.
This will eventually be in a Node.js process.
But hopefully this is clear.
How the Redis Pub/Sub works.
Some process can publish.
Other processes can subscribe to it.
Look here.
Whatever random person.
Publishes to it.
You cannot write.
You own this server.
Sorry.
You own this.
Whatever.
Server that's getting an update from NYSE.
You own these servers.
Only these servers have credentials to your Redis.
So no random person can publish to your Redis server.
Or to your Pub/Sub.
Only this server that's connected to New York Stock Exchange can publish.
Only these servers that are connected to your users.
## [65:00]
Can subscribe.
So no random person can subscribe to it.
And you know.
This is how you sort of.
Do simple Pub/Sub in Redis.
Now we just need to convert it to a Node.js process.
Cool.
Let's stop all the publishing and subscribing.
Let's.
You can create a new project as well.
You can just get rid of all the functions here.
And you know.
Use the same.
Project.
Let me get rid of store.ts.
Let me get rid of db.ts.
What are we supposed to implement?
What does the slide say?
You are supposed to implement.
A Pub/SubManager class.
## [65:30]
So let's write that logic.
Let's create a fresh.
File called Pub/SubManager.ts.
Export class.
Pub/SubManager.
They said it needs to be a singleton.
Even if it's not a singleton.
It's fine.
But let me make it a singleton.
We have learned something new.
Let's implement it.
Private constructor.
This dot.
Private static instance.
Which is of type.
Pub/SubManager.
Instance is of the same type.
And then.
Public function called.
Get instance.
It's a static.
Which does what?
If Pub/SubManager.instance.
Doesn't exist.
## [66:00]
Then initializes it.
And then returns it.
Makes sure.
Whoever is calling.
Pub/SubManager.get instance.
Doesn't matter how many times it gets called.
Only one instance is created.
Given that we have this.
What does this need to do?
It needs to keep track of.
Who all users are subscribed to Apple stock.
Who all users are subscribed to.
Google stock.
Who all users are leaving right now.
All of these functions it needs to expose.
It needs to expose a function called.
Add user to stock.
User ID.
And you know.
Stock ID or stock ticker.
And then maybe.
You know.
If I'm on this website.
If I'm on this page.
I will tell the server.
Hey I'm subscribed to everyone.
## [66:30]
If I move to page two over here.
Let's say.
Then I will say unsubscribe from all of these.
Subscribe to the ones on page two right.
So.
There should be another function.
Called remove user.
From stock.
If this user is no longer interested in the Apple stock.
Cut ticker.
They are now interested in some other ticker.
Right.
That's it.
This class needs to make sure.
Maybe another function is.
Forward.
Message to user.
Which needs to be called.
Whenever.
A stock update comes from New York Stock Exchange.
Okay.
This is the new price.
For this stock ticker.
It needs to forward it to the specific user.
## [67:00]
This class needs to sort of call this function itself.
Can you implement this.
I can implement this.
And there's a solution here as well.
But would you like to implement this yourself.
While I answer some questions.
In the end I'm happy to you know.
Pretty much build something like this.
Let me.
Not take you through this.
Try to implement it yourself.
The one thing I will share a little with you.
Is you know.
You created a Redis client.
Like this is how you do.
Publisher subscribers.
In Node.js.
If you want to do a Redis Pub/Sub.
You have to create an instance of.
Redis client that you can do by calling.
Pay client.
We did this in the Redis class.
So this isn't new.
If you want to the Redis class.
But you create a new.
Instance of the Redis client.
Whenever the user subscribes.
What will you do?
You will.
## [67:30]
Sort of push this to an array.
That this specific stock.
Now has this user ID.
Interested in it.
And if.
The number of subscriptions.
For that stock is one.
Which means.
This is the first person.
Who's interested in the Apple stock.
You will do a.
This dot Redis client dot.
Subscribe.
Yeah.
First person is here.
Who's interested in the Apple stock.
So you will.
Subscribe to all the events.
On Apple stock.
And what happens.
When the user unsubscribes.
Which first of all.
Remove that user.
From this.
Sort of array that we have.
And then we check.
Are the number of users.
Interested in the stock.
Zero.
Has every user.
Who's interested in.
Apple stock left.
And if they have.
We tell Redis client.
To unsubscribe.
Here we don't need.
## [68:00]
Any more Apple stock updates.
The WebSocket server will.
The WebSocket server will.
Tell the PubSub.
I no longer need.
Apple updates.
All of my users.
Who were interested in.
Apple updates.
Have gone.
They have told me.
They don't.
They don't need.
Apple updates anymore.
That is what this.
Unsubscribe function does.
And lastly.
There's a function called.
Handle message.
Which if you see.
Gets called here.
This dot Redis client dot.
Subscribe stock.
And then there's a callback.
Any time there's an update.
On the Apple stock.
Control will reach here.
You call handle message.
Which.
I trace over all the subscriptions.
And apparently only logs.
You have sent this message.
To the user.
Okay.
Apple updates.
But eventually.
You'll be.
You'll do a.
Stock it dot in it over here.
You'll tell the end user.
## [68:30]
Okay.
You know.
The stock has updated to 209.2.
So this is the code.
I would urge you to write it yourself.
You know.
And it's not too difficult to write.
And then I've written some random code.
In index dot ks.
To simulate.
Calling user subscribe.
And you can call user unsubscribe.
And see if the logs are working.
If you are you know.
Actually subscribing or not.
And then try to.
Send.
Like publish an event from here.
And see.
Does it reach the notice process.
So on and so forth.
Try to call it yourself.
If not.
I'm happy to cover it in an offline video.
But.
If you have reached this far.
If you understood this much.
If you understood how to write classes.
Which you know.
19% of you did.
And if you understood.
This much.
If this is how you create a client.
You have to connect it.
And then if you call.
Redis client dot subscribe.
It will subscribe to those.
That specific ticker.
## [69:00]
If you called unsubscribe.
Then it will unsubscribe.
From that specific ticker.
If you understand this much API.
You should write this.
Sort of class yourself.
Alright.
Time for some questions.
How was the class?
Did we understand most of the things.
Everything.
Did we not understand anything.
How was the class?
Good.
Yes or no?
And.
Yeah.
I think after this.
We just have to sort of.
Focus on 85%.
Is that I could not get.
But again.
Q&A time.
I'm happy to take questions.
I'm also happy to you know.
Explain this.
More detail.
In an open video.
But let's open chat.
And answer some questions.
If you understood everything.
If you do.
You know.
Call it.
And.
I will see you guys.
Next week.
And in some offline videos.
This week.
I'm opening chat.
## [69:30]
Alright.
Let's see.
Why do you say.
That stateless applications.
Act as a redundancy.
Stateless application.
Redundancy.
Since we are communicating.
With the database.
Eventually.
Why did you say.
That stateless applications.
Act as a redundancy.
Since we are communicating.
With the database.
Eventually.
I guess your question is.
Okay.
Why did I say.
This is a stateless application.
Here.
If a user comes.
And sends you a chest update.
Of E4.
E5.
Then it needs to reach.
The database.
And you know.
It will reach the database.
Take some time.
And only then.
Can you tell the user.
That E4.
## [70:00]
E5 happens.
So the latency is really high.
Versus.
If I was storing it in memory.
Then it was really fast.
But I also said.
Either way.
You have to store it in the database.
Even if you have it in memory.
Eventually.
It will store it in the database.
So I guess your question is.
If you are saying.
Even in a stateful server.
It needs to reach the database.
How is that any beneficial in latency.
It will still have to hit the database.
And the answer is.
If you have a stateful server.
You don't necessarily have to hit the database.
You can quickly throw it in a queue.
You don't necessarily have to wait for it.
To reach Postgres.
You can throw it in a queue.
You can throw it in a Redis queue.
Let's say.
Which is like much faster.
And move along.
Eventually.
The Redis queue can propagate to the database.
This is again something I covered in the.
Last part of the chess video.
Here.
## [70:30]
The benefit that this provides is.
You don't immediately have to send it to a database.
Throw it in a queue.
And as long as it reaches the queue.
Move along.
Eventually.
You can send bulk updates from the queue to the database.
Which is why you know.
This will be slightly faster.
Even though eventually.
This also has to propagate.
To the database.
Will the router service have its own database.
Or will it maintain a data memory.
Good question.
And gather it.
Through everything in Redis.
You can have it in a database.
Doesn't matter.
You can maintain the health status in a database.
You need it.
You don't need it.
You can't keep it in memory.
Because the routers.
Eventually.
You will have multiple routers.
You cannot have a single router.
Right.
You need to have multiple routers.
Because.
You might have so much traffic.
A single router cannot handle the routing.
Which is why you know.
They need to share states somehow.
## [71:00]
You can store it in Redis.
You can store it in Postgres database.
Doesn't matter.
But yeah.
There will be some place else for this device store.
Are singletons only used in stateful applications?
No.
This application isn't stateful.
If you look at.
Well it sort of is.
If you look at this.
You know.
Pub/Sub manager.
Singletons are used.
When you want to create a single instance of something.
A lot.
Don't you remember this?
We discussed the Prisma client.
This is also singleton by the way.
If you look at Prisma slash.
Where is it?
CMS.
Source.
DB dot TS.
DB slash.
Index dot TS.
What is happening here?
If you look at it.
When you run Prisma with Next.js.
## [71:30]
Whenever Next.js hot reloads.
This code runs from top to bottom again.
If you run this code from top to bottom again.
And you reinitialize.
You know.
This Prisma client.
You run out of the number of connections to Prisma client.
We have gone through this in Prisma.
We also read this in you know.
Prisma with Next.js.
Best practices.
Here also singleton is only being created.
If you look at the code.
First of all.
This comes from here.
Okay.
This is the code base that tells you.
Please.
You know.
Create a singleton.
What does it say here?
Const Prisma client.
Singleton.
This also makes sure.
If you look at this code.
It pretty much does the same thing.
You know.
If you are not in production mode.
It sets this Prisma instance on a global variable.
And then.
If there are hot reloads.
It uses the existing variable.
## [72:00]
If you are in dev mode.
If you are in production.
Then do whatever.
But if you are in dev mode.
As you hot reload.
This code runs again.
If you simply did this.
You create a bunch of Prisma client connections.
And then your DB runs out of connections.
So.
You create a singleton.
And then you know.
If you are not in production.
You're in dev mode.
And.
If the global for Prisma or Prisma already exists.
You return that.
If it doesn't exist.
If you call this function.
It sort of returns it.
And eventually set it.
Over here.
So.
So yeah.
This is another use case.
Where you want to use singleton.
Whenever you want to.
Minimize the number of database connections.
You're making Google.
You know.
Put that in a singleton.
So that.
Even if multiple places.
People are trying to connect to the database.
They are reusing that single connection.
That is another important sort of hope.
PR review.
YouTube does like this in subs.
## [72:30]
YouTube does like this in subs.
As in.
You don't understand that.
Off top question.
I haven't practiced JavaScript.
But I have built projects.
Watching tutorials in JavaScript.
Should I build in JavaScript?
Yeah.
Build like some canvas project.
Don't build react projects yet.
But you know.
Simple front ends using canvas.
Are a great thing too.
Build if you're just learning JavaScript.
Why is it uploaded very late?
It was uploaded on CMS.
Long story short is.
The video is very big.
It was 6 GB.
Because this time.
Long story short.
I rendered it in HD.
It was 6 GB.
It did not transcode the whole day.
That's the long answer.
So I'll try to.
You know.
Upload.
But also the slightly low quality version.
So when you export in Premiere.
Let's give you a few versions.
Yesterday I tried the high quality version.
And then you know.
It was some 8 GB.
## [73:00]
And took a long time to transcode.
The good thing is.
It doesn't have two of them.
Single dance classes.
Why are we.
Building.
We are building an open source lead code version.
With added flavor of chess.
Like competition.
Users can match make.
With random users.
To win increased rating.
Your thoughts on this?
Yeah.
We will eventually add ratings.
And everything there.
But like.
Where does lead code come into the picture?
We are building an open source lead code version.
With added flavor of chess.
Like competition.
You can match.
Oh you are saying.
One on one lead code matches.
I don't know about that.
Wait and see.
Huh.
Doesn't sound too bad actually.
Create a puzzle.
## [73:30]
But you know.
You'll have to create so many puzzles.
Let two people challenge each other on a puzzle.
Something like that.
Sounds pretty interesting.
Oh you are building this.
Okay sorry.
We are building an open source lead code version.
With another flavor.
Like chess like competition.
You can match.
Make it.
Okay.
You are making this.
So your question is.
Basic architecture to follow.
So number one.
You have to build a code execution engine.
You can use just zero.
A bunch of open source APIs.
Free APIs.
You can use them.
All related house.
That's the first part.
You need to implement.
Second part is simple.
Just like any other competition.
Two people come.
Two people join.
Both of them run.
Whoever runs the first code.
Or who submits the first.
That gets an accepted.
Follow wins.
And then you run your rating.
Logic based on you.
That's the same.
## [74:00]
In code forces.
In chess.
Whatever rating.
Logic you want to follow.
Topically questions.
Can you explain other common pattern.
Like singleton.
So there is one called strategy pattern.
That pretty much does this.
Let's say.
You have this website.
You know whatever.
GitHub.glass.exe.co.in.
And currently you are accepting payments via.
Razorpay.
But let's say Razorpay goes down one day.
And you need to switch.
From Razorpay to Paytm.
## [74:30]
Or from Paytm to Stripe.
So here you can use something called.
A strategy pattern.
Which pretty much you know.
Also has a class.
Like payments class over here.
And has a function called.
Switch strategy.
That you can call.
So you know.
You can have some.
Part of your code base.
That keeps polling Razorpay for status.
And if Razorpay ever goes down.
All it has to do.
Is call switch strategy.
With you know.
Paytm over here.
And then.
All the API calls.
Will now start to go to Paytm.
And if you call the same function.
With Stripe.
So in a single function call.
Or a single class call.
You can you know.
Switch your payment provider.
Another place where this is used.
Is you know.
A lot of times.
If you're building a website.
## [75:00]
Like you know.
Zoom.
Not Zoom exactly.
But a website like Zoom.
You're not building Zoom.
You're building a website like Zoom.
So you.
Depend on external APIs.
Like LiveKit.
Or.
Twilio.
Or you know.
What's not a good one.
They're like a bunch of them.
Let's say Agora.
Yeah.
There you go.
Agora.
So here also.
You will first.
You know.
Let's say.
Your video communication is happening by LiveKit.
But some problem happens in LiveKit.
You just call a single function.
Switch it over to you.
Call a single function.
Switch it over to Agora.
So.
Yeah.
That's not a common sort of.
JavaScript pattern.
Read about the.
Just Google strategy pattern.
It is for you.
Yeah.
This is how it works.
And then you go from there.
If you need a class check.
You know.
Discord is stateless or stateful.
## [75:30]
I would assume it's stateless.
I would assume.
High level overview of Google Meet versus Zoom.
Like the architecture.
There is.
Versus Zoom.
Similarities all around pro.
There's no difference in the architecture.
They're the same right?
Is there any.
Zoom or 10 different extra features.
Like you know.
Whiteboards.
Screaming to YouTube.
Directly from Zoom.
Things like these.
But the core of offering.
Google Meet call between two people.
A Zoom call between two people.
Is always.
## [76:00]
The architecture is the same.
There's no difference.
There might be differences of course.
Companies are.
Are different.
But yeah.
They both use an SFU.
Architects if you heard of it.
Yeah.
When to use.
Websockets.
Pretty common question.
Simple answer is.
If you need reliability.
If you need a V message to.
Go from one piece to another.
For example.
Yes.
Then you use Websockets.
If you don't worry about.
Every event is in the other place.
Which means you know.
Counter-Strike game.
If you're moving around.
At 30 FPS.
And a few events get missed.
It's fine.
As long as the last event reaches.
So there you use Websockets.
Why do we use.
Websockets in the merchant apps?
Why can't we use the app?
Because in the merchant app.
We have one extra feature.
Paytm per sol.
Payprathway.
The announcement.
## [76:30]
That comes in the sound box.
When the server needs to push an event.
To the merchant.
Hey.
You have received 100 rupees.
That's why Websockets is needed.
Can the client fold?
Yes.
Even without Websockets.
This will work for you.
That's the fancy thing to do.
Previous topics.
What is hot reloading using Docker?
I have no idea.
What is hot reloading using Docker?
Hot reloading.
I know what hot reloading is.
I don't know what Docker is.
I don't know what.
Do you mean live reloading?
Oh.
What such a.
Hot it basically means.
When you're running.
React project locally.
You run this.
What do you do?
You run.
NPM RENDEV.
And any change that you make here and save.
It immediately.
Comes to your front end.
You don't have to.
## [77:00]
Go to local store and refresh.
We immediately have that right.
Hot reloading using Docker basically means.
When you try the same thing in Docker.
If you run a front end in Docker.
Docker run.
You know some whatever.
Local front end.
What will happen is.
This local front end.
This will create a new container.
Which will have a copy of all of your files.
If you update anything in the IDE.
If you save this.
This save does not happen in the Docker container.
So the Docker container does not know a file is changed.
So.
Your front end doesn't update.
So adding hot.
Reloading in Docker.
Whenever you see this issue.
I'm assuming you saw this issue.
Either in any other possibilities.
Whenever you see this issue.
What you have to implement is.
## [77:30]
Bind amounts.
You have to make sure.
Okay.
If I make a change here in my editor.
It goes to the Docker container.
That's adding my front end.
That's what it means.
Suppose I push my image on Node.js.
To Docker hub.
And I wait.
Wanted.
And I've waited.
If I change code.
It builds image.
And push.
So.
Okay.
You need some layer.
Off topic.
Time to go to Max.
That's good.
All righty.
YouTube does this.
Next week topics.
Which I knew.
I will try to.
This week.
You know.
Organize them first.
And then post them.
## [78:00]
Yeah.
I have nothing at the top of my head right now.
Okay.
I'm going to ask some questions.
Aditi.
This page is not found.
Can you make it public?
That looks pretty good.
Oh I saw this.
I think you sent the same.
Send the same.
On YouTube as well.
That looks pretty good.
Thought I'd start this.
Let me start it.
May.
YouTube does this.
Okay.
## [78:30]
Same questions.
Same questions.
How many classes left in 0 to 1?
There are no official classes.
There are some videos that are pending.
Conceiver's here.
There's a list packed.
Akash keeps sending me from time to time.
Like the merchant app is probably the biggest one.
There's one also called you know.
Trying different clouds.
Yeah.
So like some low hiking fruit that's left.
But nothing major.
That's left in 0 to 1.
Please do class for job searching for freelancing.
There's a video from cohort 1 I'll put.
Yeah.
Maybe one day I can just you know create a random class.
We'll slide in this thing right for two years.
They'll be valid obviously.
Can a person gone through 0 to 1 cohort learn web 3?
Yeah.
Yeah.
That's a great foundation for web 3 basically.
Anyone can learn web 3 but you know if you have
the 0 to 1 foundation then it's probably the perfect stack
## [79:00]
to have under your wealth before you dive in.
Your views on 3Js is pretty good.
I've not used this too much.
I've done this once in one job but you know.
Future of web XR I don't know.
Not very bullish on it.
Playing games in web environments.
Will this be accepted in the market?
I don't know.
Long story short is there aren't a lot of companies
that use it.
So yeah.
I don't think not very bullish on games in the browser
or 3D in the browser generally.
Learning questions.
Is Apache Kafka a Pub/Sub based architect?
Sort of.
It gives you some extra things.
It lets you create what's it called?
Skipping my head.
What is it called?
It lets you create.
## [79:30]
The thing you can publish but you know only certain people
can pick up a certain this thing can pick up.
Topics.
It lets you create topics that you know certain subscribers
can subscribe to.
But yeah.
You could take it.
It also lets you replay events from a certain time.
In stocks like in Zerotha like stocks tab
are all stocks listed and subscribe to respective publishers?
Depends on their architecture.
If you open the stocks page.
Yeah.
When you open the stocks page on Zerotha let's say.
There's a good probability.
If you see 100 stocks here.
You are not sending them 100 requests.
## [80:00]
Hey please give me Apple stock.
You're probably sending them a bulk request.
Okay you know.
Hey give me.
I'm interested in Apple.
Google NVIDIA.
And then your server is like.
Okay.
I know that's the same thing.
You know publishes.
Subscribes to write things so on and so forth.
But yeah.
Yeah.
Of course I don't know the architecture.
But yeah.
This is what I would assume.
Okay you know.
If you open a page you see 100 stocks.
You tell the subscribe to these 100 stocks.
And then.
Whenever an update happens on the price of any of the stocks.
You receive that update.
How when unsubscribe is called?
Yeah.
So if you look at the code in the slides.
What does it say?
It says.
Whenever a user says.
I don't know.
## [80:30]
I'm no longer interested in the Google stock.
We check.
Is the stock.
Whenever the user says.
I'm not interested in Google anymore.
We remove that user.
From that specific subscriptions.
We remove.
This user is no longer subscribed to Apple stock.
And we check.
Is anyone else left.
That is subscribed to the Apple stock.
And if no one is.
If this.subscriptions.getstock.length is zero.
Which means.
No one is now.
Interested in the Apple stock price on this server.
We unsubscribe.
We tell you.
Sorry.
We don't need any more future.
Updates on the Apple stock.
I have no users.
That are now interested.
In the Apple stock price.
## [81:00]
All right.
Let's do one more.
But you did a new one.
I think there was some problems with the old one.
Right.
I will do.
Well.
I will not commit anything.
I will not commit anything.
But I will try to do reviews of.
This is DL code right.
Yeah.
I will try to finish all chess.
Then DL code reviews today.
I'm not committing.
But let me grab this run after that.
Why did we send batch requests in yesterday's attackers code to exploit.
## [81:30]
Did you not see.
When I was trying to send the requests.
After 300,000 requests.
My server ran out of memory.
If you bombard the other side with a lot of requests.
You.
Your Node.js process.
Also.
You know.
Is maintaining those socket side.
At some point.
It will run out of memory.
That is why we batch it.
That is why we batch it.
Next 10 I will send.
Oh.
They are done.
Next 10 I will send.
I will only have 10 sockets open at any point.
Versus.
If I send all of them together.
I will have 100,000 sockets open.
My Node.js process will clash.
To make sure that 10 requests are done.
Completed.
Closed.
We start the next 10 requests.
## [82:00]
That's why we batch them together.
You can increase the batch size.
We did a batch size of 100.
You can do batch size of 1000.
10,000.
But at some point.
You know.
You have to reach a sweet spot.
I can't send more requests than these.
But here in a multiple server environment.
How is this store.ts be synced?
So that's the thing.
What's your name?
I don't see your name.
Raj Saroj.
If you have multiple servers.
And in-memory data.
You know.
If this is server one.
Or whatever.
WS server one.
WebSocket server one.
WebSocket server two.
And both of them are.
Chess servers let's say.
And then.
## [82:30]
The first person sends an event here.
Here I am going E4, E3, E4.
This gets stored in the store.ts here.
This will go to a pub sub.
From which it will reach the second server.
Over where you know.
It will get stored in the store over here.
And then it will go to the end user.
So the store over here.
Will also incrementally update.
As it receives the event.
Not from the end user.
But from the pub sub.
So this update will happen in multiple places.
If you are storing.
The chess game in multiple servers.
All of them will incrementally update.
As they receive event from the pub sub.
One of the servers will receive it from the user.
The rest of them will receive it from the pub sub.
Thanks for answering Singleton via Prisma.
## [83:00]
Follow up to that.
If we have only one connection.
Through which we do the database calls.
If multiple people.
Query the database.
Won't that create a queue.
Increase latency for posting data.
Yeah.
Yes.
But there is.
There are more upsides and downsides to this.
Number one.
You never do.
Well you sort of do.
That is a good thing.
You don't want.
Anytime your end user sends your request.
You create a fresh database connection.
You want to maintain a single one.
And then as users come.
You want to throw data there.
Of course there is.
The client or the database will itself.
Flottle you.
If you're sending too many requests.
But.
This is like a weird solution to the problem.
Yeah.
Just so that I don't choke a single connection.
I will create multiple connections.
Never seen that happen.
Through editing me.
Sounds great.
Yeah.
We will get 10 connections for server.
## [83:30]
But you can anyways do that.
You know anyways.
You know when you're creating a Prisma client.
I'm sure there's a way to create.
To send in some attributes.
That you create multiple connections.
Three, five, seven connections.
You probably want to do that.
Versus what you're suggesting.
Also.
We have done a row based access control for users.
So that you can only access certain contents in CMS.
Row based access control.
So.
Yeah.
It's a little weird.
The way we've done it in CMS.
CMS has like.
Recursive folders.
Look at the schema.
It's.
In hindsight.
I would use like.
An almost database there.
Because you know.
The schema is so recursive.
But yeah just look at the code.
The way you've done access control is.
Every video.
Every popular video is associated to a course.
So every folder is associated to a course.
## [84:00]
Folder week one, week two, week three folder.
And then you know.
Whenever you open your purchase.
Your course dashboard.
We check.
What all purchases have you made.
What all folders do you have access to.
You see them.
All peer reviews deferred.
Until I have dinner please.
I will do.
At the very least.
Just 100% today.
Daily code I will tie.
But most of it yes.
I will do that as well.
So if this isn't daily code.
It will happen today.
Don't we have some.
Data raised problem.
If you store the data in memory.
Maybe JS is single threaded.
But like yes.
Thankfully JS is single threaded.
You don't have data raised problems.
But again.
In a multi-threaded environment.
You will have it.
In Node.js you won't.
Let's say like a person.
A person simultaneously.
Yeah exactly.
So this won't thankfully be a problem.
## [84:30]
Even if you are in a multi-core environment.
Multi-threaded environment.
You will keep all of the single game logic.
On a single thread.
Here.
This game will exist only on this thread.
So that to avoid.
You know race conditions.
Like you're talking about.
Second year.
I feel a little.
I would wait.
And then you know.
Complete your semester.
And come back.
Don't do.
The cohort in a pretty anxious state.
Do it around here.
And you know.
That's when you extract the most outcome from it.
Why does static.
We will have private inside the class.
Why does static.
You mean this.
No reason.
I mean.
Just so that people cannot do.
You know.
But I.
Whatever.
Submanager.instance.
People try to do a separate sort of.
## [85:00]
You know.
Give them an error.
People can't update this.
People can't access this.
If they want to access it.
They have to go through get instance.
That's pretty much the reason.
That's why you make anything private right.
So that people can't directly access it from outside.
Any good resources to learn about
JavaScript patterns.
Just Google about them.
The thing is.
So I wanted to.
I first created like every pattern.
But then I realized.
You don't really use any patterns.
Singleton be many.
Because I'm actually.
You know.
People rarely use any of these patterns.
Especially these factory patterns.
Adapter patterns are.
Rarely if at all.
Use it in.
You know.
JavaScript projects.
Or merge type projects.
Or next year projects.
You probably.
I've never seen them.
Other than Singleton.
And maybe Stanty.
That also I could use in the company.
Never seen you know.
## [85:30]
Patterns used.
Which is.
I sort of avoided them.
But we can talk.
A lot of people need it.
I'm happy to do like.
You know.
Class.
It will be more java specific.
But you know.
Yeah.
We can talk.
VS code.
I pushed image.
Node.js.
Docker Hub.
I wanted to change the code.
You can re-push.
You can change the code.
You can do a docker push.
It will change the tag.
Your old image will also exist.
Your new image will also.
So you can keep pushing updates to your.
Yeah.
Docker image.
Job guidance part two.
Of topic here.
Okay.
Five to ten minutes.
No.
I want to ask.
So.
## [86:00]
Share the name of the company.
I want to discuss more with you.
in a few minutes.
Google me.
It's fine.
Just ping rookie.
Get my number.
And ping me on WhatsApp.
Let's go from there.
I am working on medium loan.
As I am trying to publish.
The npm package.
Couldn't know authentication.
Works fine for my backend.
But I get this error.
The question module doesn't provide.
Sign up params.
I'll have to look at the code.
Ask a TA basically.
It seems very.
Problem specific to you.
But yeah.
It seems debuggable.
If you open your code.
Where you see this error.
Try to reset file.
See if the export has happened here.
Point a TA to your npm module.
## [86:30]
I think they'll be able to help you out from there.
Why are we doing?
This is the assumption.
Why do we check if it's greater than zero right?
Yes.
Great question.
Seems like your data structure.
Algorithms is a little weak.
Why are we doing this?
Okay.
If the.
This is one.
Because you don't want to resubscribe.
As soon as it reaches one.
You subscribe.
2, 3, 4, 5.
You don't care.
You have subscribed once.
Then unsubscribe happens at zero.
Subscribe happens at one.
Unsubscribe happens at zero.
Can you keep resending it short?
If it's greater zero.
Keep resending it.
You don't really need to send it again again.
You tell the Pub/Sub ones.
Now I need every future event on Apple for you.
Until the number reaches you.
## [87:00]
Cool.
I think we'll call it here.
Thank you everyone.
Oh, unless there are more questions.
There are more questions.
All right.
Last set of questions.
Then we'll call it guys.
How to check if my node server is about getting overloaded.
It's for a new server.
Just look at the CPU usage.
Right.
Whatever your server is.
Whatever your deploy it.
AWS, TCP.
Put up alerts.
Yeah, if it reaches 50% alert me.
You can also put up strategies.
Like if the.
Keep the average CPU below 50% of it.
As soon as it goes over 50%.
It will spin up a new server.
Read about autoscaling groups.
In AWS.
And you don't process contribution.
Easily have set up daily code.
It's starting to understand the repository of small investment.
Issue.
Can you review this?
## [87:30]
And should I raise up here?
Let's look at the issue.
Now what is the issue?
321.
Adding light and ultra code blocks.
This doesn't look very good though.
Whoever added this also I don't like.
I don't love how this looks.
I'm happy to assign this to you.
But you know make the code blocks a little cleaner.
I don't know actually this need.
I think even people.
I don't know.
I'm okay.
Created you know.
Worst case doesn't get much.
But even people who use light mode.
Like to look at their code in dark mode.
Maybe I'm assuming too much here.
## [88:00]
Mukesh, I like the idea.
Technicologically the problem leverages.
Model tool framework.
What is it?
But I like the idea.
Two people competing on Album's problems.
All pretty good.
I work in two startups.
I don't have the foreign constraint on the table.
They have the corresponding corner.
And defensive table.
But not any constraints.
When should we add hard constraints?
I think so you know in startups.
You don't even keep track of indexing.
And for key constraints.
Which is fine.
You should add them generally.
Yeah I don't care about this in startups.
We will not add NNT that doesn't refer.
But usually you should have that.
## [88:30]
You should always have that.
There's no when.
You should always have it there.
Also.
When should we use ORM?
When should we use raw queries?
There is no good answer here.
It's just you know.
If it makes your life easy.
Use ORM.
If you want to switch from SQL to MongoDB in the future.
You might have to switch.
Then use ORM.
Because it makes it very easy to switch from one DB to another.
If you want to own.
There's no good reason to write SQL queries ever.
But there are a few inconsistencies in Prisma.
Prisma doesn't let you do joins a certain way.
But it lets you send Rockways.
So you can always use Prisma in your send Rockways.
Referral request.
## [89:00]
When you're using Reduce Game Manager.
Is it async?
When calling the methods async and await.
Construct needed for normal game manager.
If a client using game manager does require.
When you use Reduce Game Manager.
It is an async task when calling methods async.
And await construct is needed.
But not for normal game manager.
Therefore.
Client using game manager.
Does require.
Okay.
I guess you're saying.
Okay.
You know.
You have to update all the function calls.
## [89:30]
Because now you will have to await them.
When you're using Reduce.
Versus if you're using it in memory.
You don't have to.
Yeah.
That is true.
There is.
What you can do is.
You can always keep the sets async.
Even if they're not async as in you know.
Even if you're only doing.
Synchronous operations.
You can still.
Put an async in front of the function.
And call away to be where.
It won't do anything.
As in.
You don't need to await anything.
In case of a memory database.
But that can get away from your problem.
That you're talking about.
You know.
You don't have to change the code everywhere.
All right guys.
I'll call it here.
I think a bunch of PRs.
Which I'm going to.
Almost 90% look at.
Well I'm 100% going to look at.
The question is.
Do I look at them on a stream.
Or you know.
In my own time.
That is not sure.
But 90% do a stream.
## [90:00]
Either on YouTube or otherwise.
And you know.
Leave you some good requests.
With that.
That's it guys.
I'll see you guys next week.
Bye bye.
