# Week 11 - Web Development | Databases | 27/03/2026

## [00:00]
I just like that.
## [00:30]
Thank you.
## [01:00]
Thank you.
## [01:30]
Thank you.
There we go.
Hello, hello.
How's everyone doing?
Sorry for the delay.
I did forget that we have some things to do with Trello as well.
So let's do a poll.
You guys want to do Trello and MongoDB next week?
We can do the frontend of Trello or we can just do the other thing, which would be starting
MongoDB.
So which one of these two would you like to go with?
Can you finish Trello yourself?
I don't remember if I wrote any of the backend.
Yes.
No, but basically Trello frontend using DOM.
Do you guys want to do that today?
If the answer is yes, we'll do that.
If the answer is no, you guys can do it yourself.
## [02:00]
Then I'm going to move on to MongoDB, which is the next topic.
Okay.
So you guys have two options.
Let's see which one wins.
Should we start MongoDB?
Should we continue Trello?
50-50, but now we're going towards no.
Cool.
It's mostly no.
Not mostly no.
It's like 56-44.
But what I can do is I'll create an offline video for the other thing, which was Trello
frontend should be very simple and we can go from there.
With that, we will start MongoDB today.
Let me share the slides.
I'm hoping most of you know this already.
These are fairly similar, simpler primitives that I would just hope you guys have already
## [02:30]
done and this will just be practice.
But let me know if that is not the case.
We'll change the pace according to that.
Polls.
How many of us already know?
Let me share my screen.
These things.
Have you already seen things like what are databases?
What is MongoDB?
And no SQL databases.
Maybe a little bit about SQL databases.
What is the process of starting a MongoDB database?
What is the process of putting data in there?
What is Mongoose?
And why is it used?
All of this is probably the last part of backend grunt.
I mean, not the last part.
You have to do the rest of this.
But this is enough to create full stack applications.
So the question is, how many of us know the things that are mentioned over here?
## [03:00]
Have you done this already?
Yes or no?
If it's leaning towards a yes, then we'll make it quick.
If no, then I'll go slow, slow.
It is a 50/50.
And mostly leaning towards a no.
55/45.
Cool.
We kick things off into the journey of client-side exception followed by MongoDB and no SQL databases.
High-level one diagram you will see very often is going to be, you have your front-end.
This is your front-end.
Basically your HTML code, CSS code and client-side JavaScript code.
This is your backend.
Basically your Node.js code or sometimes your Rust or Go depending on whatever your backend language is.
## [03:30]
In case of Node.js, we're using Express.
So you're either Node+Express or Rust+Exempt or ActExpress and Go+ whatever HTTP framework you use in there.
Gorilla or Java+ Spring Boot.
So on and so forth.
Your backend might be one of these technologies.
The thing that we have learned until now is Node.js+Express.
But, you know, you can change these a lot.
The framework can be different inside Node.js as well.
The language, you know, even though we've used JavaScript can be TypeScript, so on and so forth.
All of them will functionally be the same.
Rust ka code might be a little faster than multi-threaded.
JavaScript code might be a little less than optimal.
1.js ka code might be more than optimal.
## [04:00]
But, mota mota, you can create a backend.
We know how to create one.
The only problem is, we've been creating in-memory variables like these.
Const users equal to MTRA.
Const, you know, if you remember from last week, organizations equal to MTRA.
Const, I don't remember, issues equal to MTRA.
So on and so forth.
We've been creating what we have been calling an in-memory database.
Inside the program's memory.
When I run Node.js, this is a program running.
It has some memory after RAM.
On that RAM, there are some variables like users, organizations, issues that are stored.
This is not the right way to store data.
Why?
## [04:30]
One of the biggest reasons is, if your backend crashes, then your data is lost.
Because it was just in-memory variables in the RAM.
They were never written to the disk.
They were never stored on your machine or somewhere else.
Which is why in-memory databases are bad.
What databases are good?
Well, real databases.
What is a real database?
A real database is, again, there are many categories.
But there are SQL databases, which you might have heard of.
MySQL or Postgres.
Then there are no SQL databases.
You might have heard of Cassandra or Mongo.
Then there are, you know, vector databases.
You might have heard of, you know, I don't remember too many names, but you know.
What is that quadrant?
I think.
## [05:00]
And then a bunch of companies doing this now, which I'm just forgetting the names of.
There are graph databases.
What is a good example here?
Neo4j.
So on and so forth.
There are various categories of databases, all solving specific purposes.
Most CRUD applications.
Most, you know, if you look at Zomato, Swiggy, Razorpair.
I don't know.
Zoom.
We'll be using SQL or NoSQL databases.
What are those use cases we can get into later.
But SQL and NoSQL are the primary.
Two ones that we have to learn.
The one that we're learning today is NoSQL.
There are many NoSQL databases.
The one that we're learning today is MongoDB.
So even though we're learning MongoDB, there are various types of databases used to store various types of data.
## [05:30]
But for our simple applications, Beater, ToDoApp, or Beater, you know, if you remember from last week, the Trello app.
For both of these, it sort of makes sense.
It doesn't matter if you use SQL or NoSQL.
They're very simple applications.
At some point, it makes sense to, you know, figure out pros and cons.
SQL has some benefits over NoSQL, vice versa.
What are those benefits?
We'll get into.
But high level, what we're learning today is this small part of this very big thing.
Generally, front-end, back-end, databases, inside databases, SQL, NoSQL, VectorDB, GraphDB.
Inside NoSQL, MongoDB.
This is what we're learning today.
NoSQL databases are a broad category of database systems that diverge from traditional traditional model used in SQL databases.
## [06:00]
So, NoSQL sort of came later.
For the longest time, in 2000s, SQL databases were the right way to store data, or the only way to store data, or how everyone would store data.
Then, someone said, let's try a different type of database.
And because it is not an SQL type of database, let's call it NoSQL database.
So, here we need to actually understand what are SQL databases and NoSQL databases.
What does SQL stand for?
We'll understand .
But, only SQL was one type of database that existed.
And then, over time, someone came and said,
NoSQL databases, which are just not SQL databases.
They are designed to handle a variety of data models.
What is a data model?
Shape of the data.
For example, users' shape here.
User is equal to, you know, something like this, you know.
## [06:30]
Remember id1, and then name herkirath, or username herkirath.
And then, password, whatever.
1231, something like this.
This is known as a data model.
The shape of the data.
Right now, the shape is in memory.
Eventually, it will be somewhere else.
But that's what the model means.
A variety of data models and workloads that may not properly fit the tabular schema of relational databases.
So, to actually understand the benefit of what NoSQL provides, we sort of need to understand what SQL is.
What is SQL here?
And NoSQL did this, which SQL does not do.
Which specifically is, handle data models that don't neatly fit into tabular schema of relational databases.
## [07:00]
So, we first have to understand, what does tabular schema of relational databases mean?
Eventually, when we reach SQL, we will understand this.
But, high level, SQL has a certain way to store data.
No SQL.
And there are some benefits that come out of this.
That I have sort of skipped, but they are not enough.
Basically, it tells you this.
Front-end, back-end, or database.
This is how a full stack application actually looks.
Until now, we have been writing front-end and back-end.
That's how we have written Trello.
But from now on, we are now going to have a front-end, a back-end, and a database where our data will be persistent.
Databases are organized collection of data that are structured to enable efficient storage retrieval and management of information.
## [07:30]
It is basically this only, but more efficient in how it is stored.
It is also persistent, which means if your node just process crashes, the data goes away.
But if your database crashes, it somehow recovers.
Now, in the worst case, yes.
One very common example is that you might have 20 lakh rupees in your HDFC bank.
I might have 30,000 rupees.
But this is just a number stored in a database.
Let's say that database is in Mumbai.
Now, there is a bomb that comes on that database.
Very high probability this, you know, that our balances are gone.
Now, of course, data is replicated in five different places.
The HDFC bank data is in Mumbai region, also in San Francisco region, also in Dubai region, also in Singapore region.
## [08:00]
So, if there is a bomb that drops on Singapore, the rest of the data is in the rest.
So, you have a lot of resiliency to store data because this is very important data, right?
Your and mine HDFC bank balances are just, you know, we are trusting the bank.
If the place where this database is hosted gets bombed, then the data is actually lost.
That machine corrupts data is lost.
Which is why, you know, there are a bunch of ways to back up data and, you know, spread data across multiple regions.
So that if there is a bomb that drops in one place, other places is safe.
So, even though databases are more secure than, you know, in-memory databases like this, they are also not 100% secure.
Databases were he bombed.
Then, whichever machine in the database was on, if that got corrupted, that got caught in a fire.
## [08:30]
It was the wire cut away, whatever.
It was the RAM corrupt away.
Someone went and, you know, lit it on fire.
Then, of course, the data is lost.
But thankfully, you know, these companies have a lot of disaster management.
They keep doing, you know, drills in the middle.
They will stop the Mumbai region or take them randomly.
And then see, if you are in Flipkart and you are in the disaster management team.
Your job will be this only to make sure that data is spread enough.
So that if one database goes down, two data, you know, there are backups of, you know, the last five years.
So that if the database ever gets lost, there is a way to recover that data.
Even though they are not 100% resilient, they are fairly resilient.
Whenever you get a full stack application, you persist data in databases.
## [09:00]
Persist is a big word.
Here we were not persisting data.
It was in memory.
It gets lost eventually.
In databases, it gets persisted.
There are various types.
Relational NoSQL graph.
We saw it.
We saw it.
We saw it.
Now, here are some properties which again would make a little more sense if we have done SQL before.
If we have done SQL before.
There is something called schema stiffness that comes with SQL databases.
SQL databases.
They are not very flexible.
Now, flexible is a weird term.
But what flexible means is, that you have to clearly tell that there is a user's table here.
## [09:30]
There is a user's table here.
That looks like this.
ID is a number.
User name is a string.
Password is a whatever string.
In NoSQL databases, the schema is not as strict in NoSQL databases.
What that means is something we will get to eventually.
But one common property that you will hear people say, in NoSQL databases like MongoDB is,
## [10:00]
NoSQL databases often allow for a flexible schema.
It is very easy to change the shape.
If I want to add a fourth field here, let's say first name.
It's slightly easier to add it here compared to here.
NoSQL databases are slightly less.
It is also possible over here.
But you know, the number of steps are a little bit more and they can be, you know, a little frustrating for early engineers.
Generally though, SQL is preferred.
It's strictness and it's benefit.
The benefit of an SQL database is that it is strict.
Versus NoSQL databases are little more flexible.
The long term usually is a downside.
## [10:30]
Scalability.
Many NoSQL databases are designed to scale out horizontally, making it easier to distribute across multiple servers and handle large traffic or volume.
This is a big benefit of NoSQL databases.
We can get more into this when we understand how SQL databases are scaled and how NoSQL databases are scaled.
What does it mean when it is scaled?
If you have a lot of users.
For example, Swiggy has, let's say, you know, 100 million users.
That's a lot of data to store in a single machine.
So how do you store them?
How do you scale your databases?
Little harder to do for SQL, not as hard to do for NoSQL.
So these are two properties.
This is like an upside of MongoDB and NoSQL databases.
This is touted as an upside, but mostly in the long run is a downside.
## [11:00]
SQL strictness has a lot of benefits.
Just like TypeScript is more strict than JavaScript.
That is why early engineers hate it.
In fact, you know, you can say C++ is more strict than TypeScript, which is more strict than JavaScript.
Which is why people generally start with JavaScript.
Then move to TypeScript.
C++ is a little more strict, which is something people do independently for DSA.
But it's really hard to understand and write C++ code.
Slightly easier to write this, easiest to write JavaScript code.
Because, you know, it's not strict.
What does strictness mean?
## [11:30]
I'll give you a simple example.
In JavaScript, this code works.
Let A equal to 1.
Let, sorry, A equal to Harkirat.
This code compiles in JavaScript.
This code will not compile in C++.
You know, if you write this C++ code.
And, you know, A equal to Harkirat.
This code will, you know, whatever.
Print out, however you do it.
Cout, A.
This code does not compile.
Why?
C++ is strict on the type level.
If A is a, if A is a string, then it is string.
TypeScript is somewhere in the middle.
You can make it strict by doing something like this.
Let A number equal to 1 and then A equal to Harkirat.
## [12:00]
This is strict code.
But you can also, you know, make it non-strict.
This type basically will be inferred as number or string.
So it works.
So, the same logic of, you know, SQL is stricter than no SQL can be applied.
To early people, it feels like this is a benefit.
JavaScript is so easy to write.
But it is actually more problematic in the wrong run.
The same is true for SQL and NoSQL.
Even though NoSQL is easy to start off with, it's usually better.
Or even the long-run people prefer.
Or bigger companies prefer SQL databases.
We are learning NoSQL databases though.
So we are going to focus on MongoDB.
MongoDB is a NoSQL database.
That uses a document-oriented approach.
We will come to what this means.
But document is an important term that we will come back to.
## [12:30]
Data is stored in flexible, JSON-like documents,
which can have nested structures and varied fields.
Something like this.
So the data we store up for Trello app, for ToDo app, for other apps,
is stored something like this in the MongoDB cluster.
There is a database that you can create inside your MongoDB cluster.
Today, if you want to create a full stack application,
number one, you will create a MongoDB cluster.
Cluster, what does it mean?
There are three machines where MongoDB are.
It can be a one-machine cluster, it can be a five-machine cluster.
MongoDB cluster means that there are many machines
that are stored in that cluster.
## [13:00]
In that cluster, you will have many databases.
For example, tomorrow we might want to create a Twitter clone,
LinkedIn clone and ToDo app.
These three databases can be created inside the MongoDB cluster.
The first database can store things like the user information.
The second database can store things like the Twitter,
the tweets of the user.
The third database can store things like the tweets of the user.
The third database, you will have three users.
Basically, the users will have ToDo app.
ToDo app will be a ToDo collection, Twitter app will be a tweets collection,
messages collection, LinkedIn app will be a post collection,
messages collection, connections collection, so on and so on.
In a MongoDB cluster, many apps can be created in every app.
Every database has multiple collections.
A MongoDB cluster, multiple databases,
## [13:30]
every database has multiple collections,
every collection has a bunch of, you know,
what are called..
But you know, call them whatever.
Rows right now or JSON documents right now.
A collection has multiple documents.
User one is one document, user two is another document,
so on and so forth.
These are technical terms.
Cluster, database, collection, document.
But you know, hopefully it's clear
that in a cluster, multiple databases for multiple apps,
and in a database, multiple collections for whatever that application has.
For example, Trello will have a user's collection,
an organization's collection, an issue's collection,
and an issue's collection,
and those four collections will be here.
Whatever variables that we had created here, right?
Let users equal to something,
let organizations equal to something.
## [14:00]
Unhsabke corresponding collections hongi.
Unhkos technically collections bulaay jata.
Haar collectionne bhout sari entries hongi,
unhsabkos documents bulaay jata hai.
Iska equivalent in SQL databases.
MySQL Postgres is called a database again.
A table and then a row.
Usme database table row bulaay jata hai.
Yaha pe database collection document bulaay jata hai.
These are documents, this is the collection,
this is the database.
Thik hai.
To effectively, you're talking about
that our application is like this,
we are not using SQL.
We will create a no SQL database.
Specifically, you know,
a MongoDB cluster.
Yes.
We will create a MongoDB cluster.
And then iska and herkirat,
## [14:30]
we are going to create a collection called the,
you know, whatever,
Trello collection.
And herkirat,
we are going to create a bunch of,
sorry, Trello database.
Iska and herkirat,
we are going to create a bunch of collections.
A users collection.
Organizations collection.
And herkirat,
we will not be storing values over here in memory.
We will be storing data here in the MongoDB cluster.
Thik hai.
## [15:00]
Let's start and understand how do you create a MongoDB cluster.
How do I start it?
There are many ways to do it.
Easiest for everyone right now is,
go to cloud.mongodb.com
and get a free one for yourself.
You can't send a lot of requests to it.
It's a very small cluster,
but you can get one for free.
So let me quickly get one for myself.
Okay.
Okay.
I have signed in.
First time I'm signing up.
So you know,
## [15:30]
asking me to do a few things.
What am I doing?
I'm creating a MongoDB cluster for myself.
Jab a MongoDB cluster ban jayega,
then I will create a Trello database inside.
Then I will add a bunch of collections.
Here.
Create a cluster.
Let me do that.
What am I doing?
Creating this MongoDB cluster,
the top level thing.
I will take the free one for now.
I will name it whatever.
Let's say Trello.
Or you know, 100x apps.
I might have a Trello database in there.
In the future,
I might have a Swiggy database in there
if I'm creating a Swiggy clone,
so on and so forth.
I will host it in the Mumbai region for now.
Click on create deployment.
## [16:00]
We are creating your changes.
While it is happening,
it is telling me Harkirat,
your username is,
your password is.
Every database out there
has a username and password.
this is a username and password.
This should be clear.
Obviously,
the database,
whenever you create a database,
it is hosted somewhere on the internet.
Something like cloud.mongodb.com/project/100xapps.
Something like this.
It, of course,
is gated by a username,
which in my case is this,
and a password,
which in my case is this.
So,
this username,
## [16:30]
password and host
will be three things
that I will probably be putting
in my backend.
Probably,
I will probably be putting
in my backend.
The backend will have this
cluster URL
so that
the backend can put data
in this users collection,
can put data in this org's collection.
Now, our backend is not going to
store data here in memory.
It is going to shove data here
in the database.
So,
which my credentials are
in the database,
we will use.
It says,
your current IP has been added
to enable local connectivity.
and it says,
this is the protocol.
This is the user name.
And,
this is the user name.
## [17:00]
And,
this is the user name.
And,
this is the user name.
And,
this is the user name.
This is the user name.
And,
this is the user name.
And,
this is the user name.
And,
this is the user name.
And,
this is the user name.
And,
this is the user name.
And,
this is the user name.
And,
this is the user name.
And,
this is the user name.
And,
this is the user name.
And,
this is the user name.
And,
this is the user name.
indexpayments_db user.
This is the password.
And,
this is the final URL.
URL are hosted.
indexapps.this.mongodb.net.
## [17:30]
This one long string,
is enough for me to,
connect to my database.
If I click on add new collection,
and paste it.
And,
click on save and connect.
It says,
Harkirat,
you can connect.
And,
there are already,
some four databases.
4 databases already.
This is my MongoDB cluster.
It already has,
one,
two,
three,
four databases.
Default databases.
And,
I can create more databases over here.
So,
if I click on plus,
it says,
I will say okay.
## [18:00]
I will say okay.
## [18:30]
I will say okay.
## [19:00]
I will do a poll.
Where do you want me to add MongoDB?
## [19:30]
Should we add it to the Trello app that we did last week or should we add it to a fresh
ToDo app?
Where to add MongoDB?
Trello app from last week or the other one which is going to be a ToDo app or LinkedIn app
or something like that.
Simple app basically.
Trello app you will have to remember the code from last week also.
So where do you guys want me to add MongoDB and you know use it?
Okay.
So everyone says ToDo app or a decent bunch do or majority does slowly or back to 50/50.
## [20:00]
But still you know 60% say ToDo app.
ToDo app it.
I simply want to create a simple ToDo application.
So let me create any more.
Users collection.
Have I created my MongoDB cluster?
Yes.
Have I created a ToDo database in there?
Yes.
Have I created a users collection in there?
Yes.
I will create two collections inside a users collection and a ToDo collection.
This work is to store all the users.
Eventually my database will look something like this.
Let me add some dummy data in there.
Add some dummy data.
I will create two collections inside a users collection and a ToDo collection.
## [20:30]
This work is to store all the users and all the users.
Eventually my database will look something like this.
Let me add some dummy data in there.
Add some dummy data.
Add some ID.
I will create two collections inside a users collection and a ToDo collection.
I will create two collections inside a users collection and a ToDo collection.
This work is to store all the users.
Eventually my database will look something like this.
Let me add some dummy data in there.
Add some dummy data.
Add some dummy data.
was a specific format of ID which is also known as object IDs or OIDs. It will be changed a little bit, password will be hashed but we will come to that later. Let's say the second user signs up, then the data will be assisted. Password 321. Now here comes a weird property of Mongo.
## [21:00]
No SQL databases. I can put a third entry here that looks like this. Email. It still works. One good and bad thing about MongoDB was it is not as strict. The schema is very different. The third row is actually wrong. This will actually cause exceptions on the front end eventually. I put it in there and then you don't tell it. Which is why even though it is touted as a benefit, it is schemaless or it has flexible schema, it has flexible types, it is usually a bad thing.
## [21:30]
It will just cause problems on the front end eventually. So, Arkihraat, this is what is the advantage of? Certain applications, this is better. What are those applications? Arkihraat, users table, how do you see? To do's table, how do you see? To do's table, how do you see? To do's table, data, this is what you see? To do's table, go to gym.
## [22:00]
And you know, this to do's table, let's say, hit the gym at 7 p.m. And then you know, another field called done, let's say, ho gya hai, nahi hua hai, false. And, kya chis bachi yaan pe? User ID. User ID.
Kya to do's table, kya user ka hai? Eventually, kya ba nah rahe hai? User's collection, jis me ek, pahela user tha, ID, you know, whatever, ASD, ASD, let's say, username, harkihraat, password, 123123, ye ek tha, ek all user tha. Now, as we create to do's, all to do's of all users are stored in this to do's collection. There is a different way to do it in MongoDB, but, you know, we are going with this slightly more difficult way.
## [22:30]
Kya to do's collection me, ab pahela user ka ka to do's stored hai, to us to do ki kuch ID hai, to do ki kuch ID hai, user ID se sa kuch nindra nahi hai, yeh to do ki bhi ek ID hai, if you remember from last week, 100x boot camp, if you remember from last week, aray, to do's,
you remember from last week, jho hum ne kode likha tha, users, organizations, boards and issues, yeh to char tables hi thay, moote moote, it's almost the same as, what I am, you know, doing over here, users collection baron, to do's collection baron, for Trello app, users, collection, organizations, boards and issues, yeh toh if you remember, every user was giving an ID, it was starting from one and then going to two, three, four, five, six, seven, eight, every organization, we were giving an ID,
## [23:00]
every organization, we were giving an ID, one, two, three, four, five, six, eight, every board, every issue, had an ID that started from one, moote, it's not incremental like this, one, two, three, four, five, it is, you know, something called as object IDs, and whenever I am creating a to do one, uska title ma store ka raha hoon, uska description ma store ka raha hoon, and then I will also store hi, kuan se user ki hai, and it might be, you know, asd, asd, that means, ke yeh to do to is user ka hai, something like this, so, I will also put a user ID, so, I will also put a user ID, but eventually, let me copy the user ID of Raman, and store it over here, user ID is going to be of type, not string, but object ID,
## [23:30]
ha, kira, the object ID kya hoota hai, basically, a string that has a specific format, madabh, uski length ithni hooti hai, usma yeh characters possible hoote hai, there are many such, you know, formats, for example, UUID is a very common format, you might have seen,
## [24:00]
this is a UUID, it has a specific length, it has, it needs to have numbers over here, can have number strings over here, so on and so forth, kaafi lembi hoti hai, if you randomly generate one, very low probability that two are ever the same, object IDs are a similar format, joh, mongo db nahi use kiya, kya,
ha, kira, humare case, id, object ID type kya hogi, UUID type kya hogi, it will not be of type UUID, it will not be of type 1, 2, 3, 4, 5, it will be of this object type ID, or type, which, nothing is, you know, is nothing but, you know, certain characters, certain numbers, that, you know, appear, and a specific length, kya, kya?
So eventually, sign up ke baad, to do ke baad, humara database asa dikhna chadhi, eventually, a database will look like this, it will have various users, it will have various to do's for all the users, kya?
## [24:30]
We have been able to do, you know, sort of this part, ab humme karna hai ye wala part, how does our backend talk to the database, to put data in there, to read data from there, to update data there, to delete data there?
Now, we will actually see the crudiness of a crud app, kya user front end that sign up karega, that means they are sending a post request, when they do, hum database ke saath interact karega, or kuch create karega, we will do a create operation in the database.
Abhi tak ham create operation kahan kar rahe tha, we were doing it over here, now we will start to do it in a real database, whenever the user creates a to do, we will put an entry in the to do's database, so on and so forth, or to do's collection, sorry, not the database.
## [25:00]
It was like this, then you know, I'll do a poll, yeh connection string hi hamaari, if you remember, I copied it, motor motor, it looks like this, how do you get one, go to cloud.mogodb.com and create one.
For the people who are facing issues, one thing you can do is, go to, clusters, database and network access, I went to database and network access,
go to IP access list and you know, edit make it 0.0.0.0/0. If you are facing issues, if not, that is fine. But what do you have to do? Go to database access, IP access list, click on edit on that user and then simply write 00.0.0.0.0.0. Now it is accessible from my IP address. Now it is accessible from any IP address. The reason I told you this is because, you know, we're just testing it, so it's fine if it's open to the world. Anyways, it's protected by password, so it's fine.
## [25:30]
Even if it's open to the world. Okay, so we have created a MongoDB cluster. We have tried to seed some data in there. We created our collections. We put some data in there. Data looks very close to the data that I have put right now, which is, you know, a users table. A to do app that I created, which I created a users collection. To do app database, a users collection, a to do collection. Now comes, how does this happen? Eventually, front-end data, back-end data database. Why don't we connect direct database? Can we connect front-end directly to database? Question for everyone. Can you connect front-end to DB?
## [26:00]
Yes, yes, no. It's a vague question. Basically, both the answers are correct. But, you know, a simpler answer is, a lot of people said yes. Some people said no. 50-50. There are a bunch of answers to these questions. If someone asks you this in an interview, it is a vague question.
## [26:30]
So, MongoDB and SQL, the browsers can't talk to that protocol. So, because of that reason, they can't talk to a database directly. But, even if they code it, you can find proxies and ways around this. The problem is, if front-end directly
database will talk to a database, then user 1, someone who's logged in as user 1, will be able to read the data of user 5 also, which is really bad. The whole point of back-ends, like, at some point, you start to feel back-end
What is the need? Front-end and database can then just directly talk. Data is being stored over here. Front-end is over here. He can read, he can write directly to the database. The answer is,
## [27:00]
back-end, it does all the checks. Who is this person based on the token? Okay, user 1. What resource is he trying to access?
So, the point of the back-end is to protect the database from all incoming requests. Check authorization
to ensure that the user has access to the database. Whatever the user is wanting to access, does the user
actually have access to it? If you can write front-end directly to database, that sort of goes up. If you
have heard of Firebase or Superbase, they do exactly this. There is no back-end in the middle. If you are
using Firebase or Superbase, front-end directly talks to the database, which is why I said it's a vague
## [27:30]
question, because it is technically possible. But, that is why people say Firebase is a little insecure.
It is a little harder to set up rules to ensure. Now, us discussion
is a little harder to set up rules to ensure that the database is not available. But, if I
do not know, we will not go to the database. But, if I do not know, we will not go to the database. But, if I do not know,
## [28:00]
the database and Superbase, if you have heard of them, are a little, you know, initially less secure, you can make them secure, because front-end directly talks to the database without a
## [28:30]
back-end layer in the middle. How will we do these current operations is what we are going to do next.
Before we get there, before we start to write the code for today, are we good to go until this
point? Do we understand everything until this point? Can we proceed to writing the code, creating
a to-do application using MongoDB and, you know, Express. No, right. That was easy. 97% is good.
So, for jaldi-jaldi, initialize an empty JavaScript project locally. Let me go to my terminal.
## [29:00]
Let me go to another folder called, man, I think this, like, the last few months until we are coding by hand, and I, you know, it would just be
counterproductive to code by hand. I have such conflicting opinions on this, but anyways, I will continue.
It's been a while since I've written a line of code myself, unless I'm teaching this.
So, it's, like, feels very weird now. All right. Initialize a new empty package.json.
Open this in cursor. Like, it's been a really long time to open cursor, also, like, to actually do something other than
classes. Open. Paste. Beauty.
I have an empty...
Oh, my bad. Let me do this.
## [29:30]
I want to call the project as to-do app Mongo.
And let me open this now.
All right.
And inside, let me quickly create an index.js file.
Wait.
Here we have code.
Let's create an express server.
NPM install express.
Great.
Let me quickly write the endpoints.
Const express equal to require express.
And then, I will do const app equal to express.
And then app.listen 3000.
That is how you initialize a simple, you know, express app.
## [30:00]
Okay, great.
I will add four endpoints.
This is a to-do app.
A sign-up endpoint.
A sign-in endpoint, Hakirath.
And a create to-do endpoint.
And then a get to-do's endpoint.
Yeh, char endpoints mein kam sal jaga, Hakirath, for a full-stack to-do application.
Okay, great.
Hakirath, these two need to be behind a middleware.
So, let me quickly create a middleware.js file, Hakirath.
And this kind of, I will do a function auth middleware, which takes a rec recs.
And next as an input.
Checks ke kya header mein token hai ki nahi.
## [30:30]
Const token equal to rec.headers.token.
And then verifies it by JWT.
Yeh, sabko yaad hai ki nahi nahi yaad hai.
Teen bar ker liya ab to.
We've done this a few times.
Do we remember and understand how I'm quickly initializing the, you know, backend of a to-do application.
Char outs honge.
Ek middleware hooga, jo.
In donohon pe apply hooga.
Because this is an authenticated endpoint.
And middleware lagane ke liya.
What do we need?
We need another dependency called JSON web token.
While this is installed.
Const JWT equal to require JSON web token.
And then const decoded equal to JWT dot verify token comma some secret of our secret 123123.
## [31:00]
You may explain it wrong, but I hope you remember from the last few classes.
If decoded dot user id, then call next.
And before you call next, do a rec dot user id equal to decoded dot user id.
Otherwise, say res dot status 403 dot JSON message token invalid or not farmed.
Yeh samse padha ja ra hai.
Hol farak nahi hai.
Ismeh, there is no difference in this.
And what we did on 20th March when we created a middleware dot jess.
Is this any different from what I've written?
No, it is exactly the same.
## [31:30]
Of course, I'm exporting it at the bottom, which I should do here as well.
But other than that, it is exactly the same.
This is the same thing we have done on 20th of March.
This is also the same thing that we have done.
If I go one week before that on 14th of March.
14th of March is the middleware dot jess.
Looks exactly the same.
But if you have used username here, user id over there, other than that, it's the same.
So I'm hoping that we are creating the middleware to get the to-do endpoint and then the get to-do's endpoint.
Create to-do and get to-do's.
Const equal to require dot slash number.
## [32:00]
Something like this.
Here I will get access to the user's user id in rec dot user id.
Same thing over here.
Sign up, sign in, create to-do, get to-do's.
Now, if we were not using MongoDB, how would we write code?
We would write it something like this.
Const users equal to mtra.
Const, you know, whatever.
To-do's equal to mtra.
If you remember from last week, const first, you know, whatever.
Current user, or sorry, let current user id equal to one.
And let current whatever, to-do id equal to one.
## [32:30]
This is how we would be writing code.
Okay, ids one se shiru hoongi, aga ke butti saainji.
When the user signs up, get their username and their password.
Check if a user already exists with the same username.
So, const existing user equal to users dot find u dot username equal to username.
If existing user.
So, early return, return.
And then res dot status 403 dot json message.
User with this username already exists.
Otherwise, we will do a users dot push id.
## [33:00]
Current user id plus plus.
And then, you know, whatever.
Username.
User username, and then password.
And then we will say res dot json id.
Current user id.
Minus one.
Something like this.
This is the sign up endpoint.
Any different from what we have done on 14th March or on 20th March.
The answer is no.
Sign up, sign in.
Is this.
Is this.
I'm going to open it up.
Is this.
I'm going to open it up.
Is this.
I'm going to open it up.
Now, I'm going to show you an interesting stat.
## [33:30]
In most super 30 interviews that we have done.
Towards the end.
Where we give an assignment for people to do.
And they can't use AI.
Most people barely are able to create the sign up and the sign in endpoint.
Which is the same.
The end point which is the same every time.
This and this.
No real difference.
Existing user is written here.
User exists here.
It's so much.
It's so much.
It's so much.
In a two hour interview, less than 10 amongst the 50 people of super 30.
Are able to go beyond this.
School.
So, you know, it's very easy to differentiate.
And if you're also struggling with this right now.
You're going to do this right now.
## [34:00]
You're going to do this right now.
Last two weeks.
We've only done this.
So, you're going to sign up, sign in and auth.
It should be intuitively obvious to you by now.
Okay.
Yeah.
It's so much.
Let me get into the need of the logic of you know.
Whatever the business logic requires.
So, hopefully.
You're going to get into the need of the logic of you know.
So, hopefully.
Let's still be just saying.
Sign in end point on the end point.
I'm going to copy and paste.
So, const JWT equal to require JSON Web Token.
Same in middleware.
I don't know.
I'm going to cut it out.
And.
Here I'm going to use the secret.
## [34:30]
I'm going to use the same thing during signing as well as during decoding.
Other than that, sign up and signing are same as the other day.
Only thing I've changed is the secret that I use using decoding.
And the secret that I use during creating the JWT.
Okay.
Sign up end point.
Sign in end point.
To do to do.
This is four end points.
Again, this is not MongoDB.
This is just what we've been doing for two weeks.
MongoDB.
But other than that, do we understand the sign up and the sign in end point and the middleware
that I have created?
Yes or no.
## [35:00]
If the answer is no.
Then you have a lot of work to do.
I will just store that user's to do in here.
## [35:30]
So I will say something like to do's dot push title, the user title page, description, the user description page.
I will create an ID to do that.
The ID is current.
I will use the ID here.
So here will be the current user ID.
And sign in copy paste.
And when I have a copy paste, I will use the ID.
Hopefully that was obvious.
And when you are creating to do's, this should be current to do ID.
Plus plus title description and.
What happens?
Eventually when we store it in MongoDB also.
What are we storing in the to do's table?
Title?
Title I have stored.
Description?
Description I have stored.
Done?
Done I have not stored right now.
User ID?
## [36:00]
User ID I have not stored right now.
ID I have stored.
So, user ID.
Done by default.
If someone has added a to do, it is not done right now.
They will eventually do it.
And then lastly, you know.
Let's keep it simple.
Once you add a to do, it's in there.
If it's done, you delete it.
So, I mean delete endpoint.
App.delete to do.
If the user ever wants to delete that to do.
Will it be gated by author middleware?
It will.
It is also an authenticated endpoint.
What happened?
User ID.
This is the same as this.
It's just a shorthand for the same thing.
If that feels confusing, this is also fine.
Rest.json.
Tell the user to do.
To do.
Yeah.
So, that is the same as this.
It's just a shorthand for the same thing.
If that feels confusing.
This is also fine.
## [36:30]
Rest.json.
Tell the user to do.
That is to create a to do.
What will be to delete a to do?
What input do you expect if the user wants to delete a to do?
The ID of the to do.
This should be intuitive.
The user will not send me.
Eventually, use a front end.
On the front end, user will have, you know, a pretty looking application like this.
Which says, you know, create new to do.
Create new to do.
And then, you know, they can write something like go to gym here.
## [37:00]
And then, when they click on this button, it comes over here.
Right next to it, there is a, you know, done button.
When they click on the done button, a back end request will be sent.
On delete endpoint slash to do.
But what arguments will it send?
Will it send the title of this?
No.
Title to do ka same ho sata hai.
You might have added galti se.
Two to do's that say go to gym.
So, it is not going to send a title.
It will send the ID.
That ID will be somewhere in the front end.
And it will send that ID anywhere.
Can be in the path params.
Can be in the query params.
Question mark ID equal to whatever the ID of that to do.
So, we can expect it in, let's say, the path params.
So, it can be something like to do ID.
## [37:30]
Const user ID equal to rec.userid.
To do ID equal to rec.userid.
To do ID equal to rec.params.to do ID.
Now, how do you delete it?
It's as simple as.
To do's equal to to do's.filter.
T dot user ID equal to user ID.
And T dot to do ID equal to.
Or T dot ID sorry.
To do's equal to.
To do's equal to.
To do's.
To do's.
To do's.
To do's.
To do's.
To do's.
To do's.
To do's.
To do's.
To do's.
To do's.
To do's.
To do's.
To do's.filter.
T dot user ID equal to user ID.
And T dot to do's.
To do's.
T dot to do ID equal to, or T dot ID sorry equal to, to do's main se, wo sare to do nikaal do, remove all the to do's, where the ID is this and the user ID is this, as it then to do's, max one hi hoga, right, every ID is different, so at max one row you will find, but you also have to check, ki a to do user ka hai ki nahi, it might happen, ki a Harkirat's ID might send a request to delete Mark Zuckerberg's to do ID,
## [38:00]
hence, you should check, ki a is there any to do which has this ID, and us to do ka user ID, yehi user hona chai, only then filter it, otherwise keep it, because otherwise, user is trying to delete a to do of a different user, who allowed nahi, you get two inputs over here, and one common security vulnerability that people do is this, ki a delete the to do that the user is talking about, delete the to do that the user is talking about, and only if they own it, agar vos ko hon karcha hai, siraf tabi, otherwise man delete kavo, or if you don't want this, keep it simple, then you can find the to do first, and you know, pale to do dhoom lo maza, asa ko, hold it kavo,
## [38:30]
const, does user own to do, equal to, to do's dot find, t dot id, equal to, you know, to do ID, and, t dot user ID, equal to, user ID, if, does user, agar vos ko hon karta hai, siraf tabi ye kavo,
## [39:00]
and rest dot JSON message deleted, else, tell them, ki a, the to do you are trying to delete, you don't own it, rest dot status, 411 dot JSON, either to do doesn't exist, or this is not your to do,
tell them, kya tum kisi or ka to do delete kar rahe ho, or, this to do doesn't exist, so we will, send you a 401 status code, kya bad things have happened,
yaha pe sab kuch, good has happened, thik hai, to we have, sign up endpoints, abis a, shoti shoti galti hain, jyase, you know,
if you remember, last week, we also saw them, ke user ID, that we are storing in to do's, is a number, but user ID that comes in request, is, also a number only, actually, that's fine,
## [39:30]
but to do ID is a string, wala vi a string gaati hai, pcs, if you remember, so we should ideally convert this to a number, so parse, int, something like this,
all the ID's should be numbers, so, you know, middleware dot ts may be, let me just parse, int,
make sure all the ID's are numbers, create to do mein koi ID to nahi hain hai hai, so that is fine, sign up, sign in,
last question, get to do's, very simple, user ID low, and simply, you know, const, user ke to do's con se hai,
to do's dot find, t dot user ID equal to user ID,
## [40:00]
and then, rest.json, to do's, hopefully, this is like,
simple to digest, in memory to do hain, not MongoDB to do hain, in memory to do hain,
abhi s'mon MongoDB daa lenge, kya ye sabko samaj hain rahe hai, sign up end point, sign in end point,
create a to do that simply pushes to the global to do's a re, delete a to do that just deletes from the global to do a re,
if you own that to do, and lastly, get the to do's that returns you all your to do's, abhi s'mon chote yote bugs ho sakte hain,
but let's see, let's run it, node index.js, let's go to request.ly,
let's send the first request on, locals.3000 slash sign up,
body, username, password, send, it says ID one,
## [40:30]
let me send, create another user, Raman, it says ID two, now let me sign in as Akirat,
it returns me my token, let me copy the token, let me paste it in the headers,
let me hit the to do end point, the create to do end point, which is,
ab.co slash to do, body may I will send, title,
go to gym, and then description,
hit the gym, something like this,
I will send it, and it says, to do made, another one, title, eat food,
## [41:00]
and I have a description here, eat, healthy, food, something like this,
now I should have two to do's, so when I do a get request on slash to do,
the slash to do's, it returns me,
to do's, is an object,
what do I have to do?
oh, find not, filter, find not, filter, find one, return, filter, start return,
to do's.filter, let me restart,
now restart, what problem problem is, I have changed the code,
I have to restart my backend,
data lost, data is lost, which is where MongoDB and databases come into the picture,
now I will start, so I have to sign up again to test,
## [41:30]
sign up, post, username, password, send,
now sign in caro, send,
now headers me dalo,
now slash to do's,
with a title and description,
take to do's,
take to do's,
take to do's,
eat food,
here we have to do's,
now go to get to do's,
and now we get back,
both the to do's,
cannot get to do's,
because it's a slash to do's,
I get back both my to do's,
if I delete one of the to do's,
if I send a delete request to slash to do's slash one,
## [42:00]
live slash to do's slash one,
hopefully it deletes my first two,
line number 80,
to do's and users need to be let,
not const,
because we're changing them from time to time,
but you get the idea,
I'm hoping you know,
app will work,
you understand,
let me push it,
but the biggest problem right now is,
because we have in-memory databases,
as soon as the backend crashes,
we collect,
the data is lost,
that is not how production systems would work,
so whenever Facebook comes back,
the data is still there,
so if the server crashes,
## [42:30]
data is lost forever,
data is still there in the database,
so how do you connect to the database over here,
is the next question,
before that,
let me quickly push this to,
today's 27th March,
public report,
public report,
## [43:00]
Thank you.
## [43:30]
Thank you.
## [44:00]
Thank you.
## [44:30]
We are going to use a third one today called mongoose.
npm install mongoose.
What is the point of mongoose?
It lets you connect to mongoose.
It lets you do a bunch of other things that we are going to see very soon.
Now our variables will not look like this.
In memory variables, no, no, no.
What we are going to do is create a bunch of mongoose-db related objects over here.
Mongoose objects, mongoose models, mongoose schema.
So now, just like middleware.js is very well defined in a separate file, imported from there to the main file.
Ideally, you should create another file called models.js.
## [45:00]
So rather than writing all of this logic here, generally a good idea to describe it in a separate file.
Can you describe it still here?
You can, but which is why separate file models.js.
Const mongoose equal to required mongoose.
For every collection that you have in your database.
What collections do we have in our database?
Harkirat, user's collection, to-do's collection.
For all collections, creator, mongoose, schema, and model object.
## [45:30]
You have a mongoose schema or model object.
What happens in the schema, what happens in the model, we will see.
Schema describes, that data is how it looks like.
How does the data look like in the user's table?
Harkirat, username, string, password, string, id, object, id.
You need to describe that here very well.
Which sounds very weird, because a little bit ago, we said that mongodb is schemaless.
Schema, why do you describe it?
That's a whole different discussion.
MongoDB is schemaless.
Mongoose tends to add a little bit of schema to it.
You can also do it without schema, without using mongoose and different libraries.
But mongoose is using it.
There is a username, which is a string.
## [46:00]
There is a password, which is a string.
And my to-do schema looks something like this.
There is a title, which is a string.
There is a description, which is a string.
We have created the schema for both of them.
## [46:30]
The other thing we have to create is the model.
Model actually lets us connect to it.
Schema is just for us to describe.
Tell the model, that data is how it looks like.
Harkirat, you have not mentioned the id.
You don't have to by default.
That doesn't have to describe anything.
That MongoDB knows that every field has an id field.
This, you know, third underscore id field over here, automatically comes to you.
You can also make this a little more strict like this.
Type, string, optional, or you know, whatever.
I don't know, default, something.
Kaffi kuch is not type.
Nullable, false, or something like that.
Allowed hai, nahi, allowed hai.
Optional hai, optional nahi hai, so on and so forth.
You can describe it more here.
## [47:00]
But we'll keep it simple.
User in password string.
Title, description, string.
Schema, what is the next thing you have to do?
You have to create models.
Const user model equal to mongoose.model users and then user schema.
And then to-do model equal to to-do's and then to-do schema.
Something like this.
For our to-do application, this is all that we need.
For the Trello application, we will have to create user schema, issue schema, GitHub schema,
whatever, you know, board schema, organization schema, so on and so forth.
Our application is simple.
Whatever is in the database eventually, we want to store over here.
## [47:30]
User schema, to-do schema, user model, to-do model.
Export, you have to say, user model, to-do model, export both of these from here.
Import them here at the top.
Const, to-do model, user model, equal to require, dot slash, kaha phe stored hai, model dot j,
something like this.
And now, in dono ko use karke, we can talk to the database.
Chya mahinath kari, hum ne, we worked really hard to write this file first.
## [48:00]
We created, we installed Mongoose as a library.
We did npm install.
Mongoose.
We created a new file called models.js.
We wrote the definitive schema, ki user ka schema hai sarhe ga, to-do ka schema hai sarhe.
Even though MongoDB is schemaless, Mongoose sort of makes it, you know,
a little more strict when it comes to the schema.
And hence, we have to describe the schema like this.
Oh, excuse me, user id vito hogi.
User id, which will be a mongoose dot types dot object type.
Something like that.
User schema, to-do schema.
User model, to-do model.
## [48:30]
Ab comes the simplest part.
When the user is signing up, existing user, kahaan se nikaal hogi.
You will find it from MongoDB.
Not from the in-memory variable now, from MongoDB.
Whatever user model was exported from here, usko amne yahan top pe import rhiya hai.
And isko use karke, we can do something like, rather than doing this,
we can say, const existing user equal to, user model dot find.
First ho ta hai, find one ho ta hai, again I forgot, let me see.
Now this is it, I think.
Dot find one, where username is this username.
## [49:00]
And then, password is this password.
Only one very important, this me ekchis galas hai.
If you can guess, you are mildly smart.
Hopefully, you guys already know, or can guess from first principles,
ke, it is not necessary, ke, backend and database are on the same server.
Even if they are, they will never be.
Even if they are, they are different processes.
Toh, whenever you want to read some data from here, or write some data here,
it will be an asynchronous request.
It will not be a synchronous request, it will be asynchronous.
It will be asynchronous.
## [49:30]
Matlab, aapko isko await kanna pune.
When we were initially understanding async await,
if you remember the slides,
waan pe hamne dekha tha, ke, what is the
common use case of promises?
Actually, async jasman ho ga, ho doon na padega, exiting.
What are the common use cases of asynchronous code?
It is, reading a file, starting a clock.
XTTP request likha hai, chotha bhi haa likhna cha hai.
Examples of IO heavy operations, database requests.
## [50:00]
XTTP requests also, database requests also.
Toh, ee jo database request hai, it will be asynchronous.
Hence, you have to await it.
This returns a promise, moota moota, if you hover over it.
It's not showing me the definition, but if I could,
it is going to return you a promise that you have to up.
Baaki sab, if you are existing user,
ye return kar toho.
Agar nahi hai, toh kya users dot push karenge?
Nahi, nahi, nahi, we will do
const new user equal to
user model dot
create.
Now, wo create hi ho da hai, kya nhi check karna padega,
but I think create hi hain.
Username, jo bhi username username bhaja,
password, jo bhi username, password.
## [50:30]
And then we can simply return the new user dot id.
Dot underscore id.
Underskore id hoki hai na, ye chizi yaar hai.
Yaha pe underscore id is the unique id of the user.
Generally good practice, ke user na aapko username password bhaja
during sign up, you return them there, username.
So, now I have changed the sign up route.
To yaha pe,
find in the database kya ko existing user hai.
Insert in the database a new user.
Again, I should await this.
These are all asynchronous.
Let's see is it working or not.
Is it working?
Kya manne is puri process mein,
did I ever give my mongodb url?
Khaihin pe bhi, kya manne mongodb ka url diya apna?
## [51:00]
Username password diya?
If you remember, what did the slide say?
Kya the backend will talk to the database,
but of course the backend needs to know the credentials of the database,
the username, the password, the url, so on and so forth.
To meri jo credentials hain,
meri jo, ye pura url tha,
if I, you know,
go back to,
if I just quit or, you know, click on,
you know,
if I quit this, open it again.
And see my connection string.
It's going to be edit paper.
And copy it.
## [51:30]
Somewhere in my code,
I have to tell it,
kya ye raha mongodb url,
yahan pe dalna hai data.
Which is where one more function we have to write,
which is mongos.connect.
Here, please connect to this database.
There are a bunch of things that are wrong
in doing what I've done over here.
It will work,
but never paste your mongodb credentials like this.
If you commit them to github,
galti say,
everyone can then read your database.
So, you know,
if you search through this on github,
you'll find a lot of people have just,
you know,
committed their mongodb url,
which is not great.
So, you know,
try not to do that.
## [52:00]
For example, you know,
ye is my just a password,
thank you, it's a need a alakha.
Ye say, thankfully, it's a need a alakha.
But somewhere you will find a url.
You know,
this might be it, for example.
This might be a real mongodb url
that someone committed on github.
So, if I go back here
and replace this with,
you know,
if I create a new connection string
with this guy's mongodb url,
so, thankfully ye to,
galt hai.
Oh, did I copy the wrong thing?
Connect,
edit connection.
Okay, let's try a different one.
If someone else has by mistake,
## [52:30]
put their mongodb url.
Yeah, I do see something.
Ye raha.
Let me copy it,
paste it,
save and connect.
Thank you so much,
but you get the idea.
If you put your mongodb url
and are committed to github by mistake,
someone might be able to read it.
Read your data,
that is not read.
Use a schema,
to-do schema,
models,
export,
now it should just work.
It should just work.
The only hard thing I had to do was
clearly describe
how does the data shape look like
in the server,
create models out of them.
Akirat,
users,
kya hai,
just link ya.
it is however the data finally shows up not the data sorry um however then it's the name of the
## [53:00]
collection basically i have to do the users need to be the same name that i mentioned this is the
name of the model this is the scheme of the model i don't know uh but i think this is fine the
arguments might be flipped also i don't know i think this is fine though let's see is is this
code enough to actually insert data in the mongo dv data so if i now run node index.js i think
i could be wrong but i think that is what tissue is uh maybe not mongoose dot model capital m
## [53:30]
that's small m it might just be small m uh let's see let's go to the slides yeah it is small m and
not capital m my bad small m small m schema me capital s hota hai model m that was a mistake on my side
let's try it again this is the models that i have written this is the corresponding signup endpoint
that i have now changed now but it's a problem here you can see all actually should work basically i
remove the global variables right and these routes use those global variables but thankfully javascript
is so less strict even though you know i'm using to do here it's defined outside it'll still just
work thank you thanks to you know javascript less strict nature if i of course hit this endpoint
## [54:00]
because todos does not exist all right let's see if i've been able to convert my non-mongo
db app non-database app to a database app yes it works i go to sign up now there are two
users let me go to requestly try signing up with a third username password
one one one let's say send it says cannot delete sign up because it is a post request and not a
the other request it also returned me the id of the newly created user if i refresh this i now see oh
hold on when i did a mongodb.connect i have to give it
## [54:30]
do you want to is this the facebook app or is this the test app or is this the to do app or is this
the twitter app in our case it is the to do app so i have to tell it kia to do app key and
under he data now if i restart and if i sign up returns me an id so i go back here and refresh
i see i have one two three three users let me sign up as a fourth user
i see one two three four users so on and so forth so now have i actually created a crud
## [55:00]
application with a database yes sir what did i do um i defined the models.js when i'm sorry models
finally my database needs to have to do's and users two things so i defined the to do schema and a user
schema and then after that was done um i exported the to do's model and the users model over here
i know i imported both the models here at the top to the model user model and then you know whatever
in this case reading the data from the user model writing the data using the user model and sign up
## [55:30]
sign in how do you think things will change the user.find it will become users model or you know
whatever it was user model user model dot find one where username equal to username and password
i will have to update it does anything else change nothing else changes that is how i migrate my sign
in endpoint from using in-memory variables to using a database what have i done rather than doing an
## [56:00]
in-memory calculation here i actually check in the database that user have this username and password
and if there is a user is when you know i return to the token for them return to the button great if i
restart my application now go to requestly and try signing in with the same credentials now notice when
application restart but still i am able to login still i get back a token because this user now
exists in my real database but it doesn't matter if i crash restart crash restart crash restart
restart i can still sign in using an old user because even if i stop my backend mongodb data
## [56:30]
mongodb data exists irrespective of if my backend crashes or not back when we had in-memory variables it
was a problem now that we have real mongodb real database it will not matter but now let me push this
sign up sign in i am hoping the other endpoints are very easy to you know migrate let me write
to do finish all the endpoints from here migrate them from in memory to mongodb
## [57:00]
so hopefully this is like easy to migrate of course when you use my repo replace uh you know
the mongodb url with your own i don't want to push my mongodb url to your github but you should put
your own over here get add dot get commit migrated sign up and sign in your job is to migrate create
gilly to do etc etc get push origin great
## [57:30]
some of them are not applicable to our code for example this one but everything else is sort of
applicable to our code okay even though we have a to do application it is not yet finished
whether it is you know we don't have a mark as done endpoint we have not yet written all the endpoints
migrated all the endpoints we don't have validations to make sure you know password
has at least six characters so on and so forth there are some improvements to me um we will make them
very soon but before that let's do a poll how are we doing do we understand everything until this
## [58:00]
point i think we can take a pause here and you know completely do another let's do trello next week
again let's complete trello backend next week and migrate it to mongodb and understand two slightly better
concepts uh one is 80% is good one is relationships in mongo even input validation great and hashing
passwords while we migrate the trello app from an in-memory database to a mongodb database so next
week a prerequisite would be the trello app backend and the goal would be to understand what are
## [58:30]
relationships in mongodb what is hashing passwords how do you do error handling and what is zord i don't
know if you'll be able to cover this much but hopefully while we build on top of an existing
application the trello application we will not create a new one we can we'll take a pause here
i think it's one and a half hours fairly training for everyone do you guys have any questions let me
open chat for everyone all right uh what is model and also the id time what model is like a more
## [59:00]
broad term model means a lot of things you know how does it look specifically in case of mongodb the
model variable that you see is if you do a you know whatever uh in this case we've written
mongoose dot model in this case it says that has all the functions to connect to the database
user model dot create user model dot find so it is a way to connect to the users collection over there
which is why it's called user model even though model is like an overly used term that means a lot
of things in this context it means that you can create a back-end
## [59:30]
one interview at last you get a lot of work in the vast detail like want to do get things as you do
but build binary setup answer is building projects is just practice right you don't have to practice
without having to code faster um which you should do yourself um and i don't seem to learn everything
github, git bucket uh it's not git bucket it's bit bucket just github is good enough and you know
## [60:00]
if you understand five git commands and releasing maybe a 6.1 and uh you know c i c d in github i think you're
sorted i don't need anything else uh very easy to move from that to bitlab to you know others um can
we create a to do object with the object of users you can i have not shown that approach that is
another way to do it slightly easier also the user's object to me to lose although you can do that you
can actually get rid of the to do's collection and you can simply store all the to do's of the user
over here that is one nice thing that mongodb has because it has you know complex types like
it just stores json right which is why you can always create an array of things let's say yeah you
## [60:30]
know actually more complex but let's just start here okay you know go to gym and then you know
another one eight words one you can have schema that looks like this it will work i like the other
approach of separate tables which is more sql like and less ethno sql like but yes you can totally do
this as well even though if you are doing this you know make it an array of objects with ids rather
than just an array of strings um can you explain this line yes mongoose dot model by line it is
returning you an object user model which has all of these functions user model dot find one
## [61:00]
one which is a logic to find from the database and return you the values user model dot create
which has all the logic to actually put an entry to a database the point of mongoose is to make
it easy for you to communicate to the mongodb cluster what mongoose expects from you is
this collection will have this type of data that is what this you know this line of code means
also there will be a technical coding no it will probably be discussions no need to go to it i
## [61:30]
would probably go to the thing but i might if i feel like you know i'll basically get a video
recording and if i feel like something shady there then i will ask any questions other than
i'll just you know behavioral um cool any other questions
even if you don't change the headers after signing again your app still works yes because the header is
just a jwt right uh and a jwt stores your header is nothing but a jwt that you know looks like this
which in the end encodes a date some data that looks like you know uh this
## [62:00]
so even if you restart your applications whatever the jwt still has
it's stateless right it's it's not like if the backend crashes this simply is a different way to
describe this it is a more encoded way to store this so if your backend crashes this
can still be it's still included as this one right if i take a number or a string to base64
and it looks like this it will still look the same for backend crashes if this is just a
different way to store this and hence backend crashing will not affect it at all
## [62:30]
um um i don't know i've not used it i've not seen anyone use it um i would assume it's another
way to you know encode data and some people might use it because it's a bunch of benefits but
none that i've seen right now like not seen anyone use it right now i've been wipe coding uh
six months startup got acquired fair bank lp but i posted on top i think it's fine i mean if you
got a 12 lp job to buy coding for you um and you know might just be getting things done might be
an important skill which seems like you have uh let's say if i use connect to my next order just
back in how many databases are created only one um you can increase the number of connections
that you have to the day actually here yeah to the database but in this case only one it is not
## [63:00]
like uh let's say five years all right we call it here thank you everyone uh we will see you next
week of three classes but i'm bringing your full style for slow yeah uh but the question is you're
building everything through projects projects cover so next week preload back in one more time
with mongodv understanding relationships zod and hashing passwords with that we call it
and see you guys next week have a good night bye bye
