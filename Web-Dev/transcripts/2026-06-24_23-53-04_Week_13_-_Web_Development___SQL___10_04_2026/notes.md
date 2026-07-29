# Week 13 - Web Development | SQL | 10/04/2026

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Thank you.
One second.
All right.
Hello.
How's everyone doing today?
I'm doing well.
Thank you for asking.
Hope you guys are having a productive week.
I'm looking at SQL.
There's a lot to do before, you know.
We can say that we're going to have a lot of projects.
We're going to have a lot of projects.
We're going to have a lot of projects.
It's like very simple stuff.
Why do we use p-signurals for image upload?
There's a whole different discussion.
## [01:30]
But there is a full class on this in the school,
which Mikey just uploaded somewhere.
The full class has been explained.
So you should just go through that class.
Skip SQL, as much as I would love to do that.
We can't really skip anything from the official syllabus.
But the good thing is we're getting close to, you know.
We'll spend four or five months on full stack only.
Then we'll reach evops.
But then, you know, Solana should end early.
I'll just do two classes a week for full stack and evops.
With that, how many of you already know?
Let me share my screen here.
This screen is fine.
Open OBS.
Open the recording from yesterday.
Delete the recording from yesterday.
And then clear my trash.
## [02:00]
And then do this.
And then start recording.
All right.
How many of us already know the topics mentioned here?
That is, what is SQL?
How is it different from NoSQL?
How do you create an SQL database?
How do you use Node.js to put data in an SQL database?
How is it different from MongoDB?
You know, creating a simple Node.js crud app using not MongoDB, but SQL.
MongoDB, we've done it.
We've done it, SQL we've done it.
Relationships, we haven't done it in MongoDB.
I need to create a video on MongoDB relationships.
I can probably just merge SQL relationships over there.
And then, what are joints?
How many of us already know all of this?
This is already coming.
How many of us already know this?
## [02:30]
The answer is 40%.
Cool.
So that should just be a slow-ish class.
Not too slow.
Very simple things.
Nothing too crazy to understand over here.
With that, we will begin today's class on SQL databases.
And how are they different from NoSQL databases?
All right.
Step one.
There are actually many types of databases.
We've done two types of databases.
Number one.
In memory database.
This is not really a database.
We've done this in a cohort.
There is no real...
No one does this.
No one uses this.
## [03:00]
Rarely do you create in-memory variables.
But to learn things initially, we created in-memory databases.
And in the assignments, you might have found file-based databases as well.
These are two things that we do initially as beginners to learn things.
Then we'd learn about Mongo or technically NoSQL databases.
Today we're learning about SQL databases.
But there are actually many different types of databases that exist.
For example, vector databases.
Something you might have heard.
If you're doing a little bit of AI, then you've probably heard of vector databases and embeddings.
Graph databases.
If you've ever created an application where you require graph-like data structures.
A simple example of this is LinkedIn connections.
Or, you know, Facebook friends.
If you notice, both of these things look like graphs, right?
## [03:30]
That Harkirat has a friend called Raman.
Who has a friend called, you know, let's say, Sameer.
And, you know, Sameer is also a friend of Harkirat.
So, something like this.
This looks like a graph, right?
So, graph-based databases are used in AI also.
And in non-AI use cases like social networks also.
To create such graphs like data structures.
We're not learning about them today.
But, generally, good for you to know there are various categories of databases.
The ones that we're going to focus on the cohort are going to be NoSQL,
which we've already done.
Ek part is my Bacha relationships.
And then SQL, which also we'll do the beginner part today.
And I hope in this week I'll be able to complete the advanced part of both MongoDB and SQL.
## [04:00]
The advanced part basically just being, you know, over here, what are relationships.
And over here, also what are relationships or technically known something else.
Foreign keys in SQL and maybe also joins in SQL.
So, these are advanced things that we have to do both.
What are we doing right now?
Basic things, which is, you know, how do you do card operations
and what library do you use to connect Node.js to your database?
What is a database? Hopefully we remember.
So, I'm not going to recap that database.
What is it used, so on and so forth.
I'm just directly going to dive deep into SQL.
So, many types of databases.
I've mentioned what are the good things, bad things of all of them.
We've discussed this in a little more detail in the MongoDB initial class.
## [04:30]
NoSQL databases, MongoDB, they are generally schemaless.
And very easy to store data in them.
By which I mean, there are no steps extra in SQL.
As we learn SQL today, we'll see that there are, you know, a lot of steps in creating an SQL database,
creating the schema of the database, putting data in there.
It's quite complicated with that compared to NoSQL, which is why for beginners and hackathon projects,
you prefer NoSQL databases.
You might have seen the application called Lovable or, you know, Bolt or any such, you know, whatever, emergent.
You will notice all of them use something called Superbase, which is also a NoSQL database.
And, you know, another equivalent such database is called Firebase.
## [05:00]
Both of them are NoSQL databases.
You will see whenever, you know, you want to easily, quickly create an application,
you will not use SQL, you will use something like Superbase or Firebase.
All right, graph databases, we're not going to discuss this in detail.
Same about vector databases.
SQL databases is what we're learning today.
SQL databases store data in the form of rows.
Basically something like this.
How is it different from MongoDB?
MongoDB doesn't have rows, it was a document.
This whole thing was called collections, cities.
And inside this collection, there was document number one, document number two, document number three.
In MongoDB, you store data as databases, then documents, then collections.
## [05:30]
In a NoSQL database, you store data like this.
There is a, what's called a table.
There is a table, jiske under tabular form me data store hota hai.
Data is stored in tabular form.
So, if I compare an SQL database to a NoSQL database, what is the difference?
The difference is, both of them have this concept of, you know, a database.
For example, a to-do database.
And it's my, you know, last week what did we make?
You know, Atlassian or whatever.
Trello database.
Database thoro mein hota hai.
E cluster mein, you can create multiple databases for your Trello app,
for your, you know, whatever, Facebook clone, for your Twitter clone, so on and so forth.
But, here, this whole thing was called a collection.
## [06:00]
This whole thing was called a collection.
And each individual thing was called a document.
Compared to, yahanpe, this whole thing is called a table.
And each one of these is, you know, a row.
If you really look at it, you know, it's tabular data just like Excel.
And each one of the rows over here represents one document over here.
So, the equivalent of document over here is a row over here.
The equivalent of, you know, collection over here is a table over here.
Okay.
## [06:30]
But one more very big difference in SQL and no SQL databases is that SQL databases ka schema,
which is strict, the schema is strict for SQL databases.
And these are also known as schema-less databases.
What that means is, it is not necessary ke population aegar yahanpe number hai,
toh yahanpe bhi number ho ga.
Population can be a number over here and can be an object over here.
This one might not even have population.
## [07:00]
It is still a valid, no SQL database.
This one might not have population only.
In MongoDB, you can collect every document, can have a different shape.
But SQL me, bhai, har row ka e customer id ho ga which will be a number,
first name which will be a string, last name which will be a string,
number which, you know, again is a string, country which is, you know,
an enum or a string, USA, UK, so on and so forth.
It cannot happen that this row does not have UK.
That cannot happen in SQL.
## [07:30]
Schema is strict.
It is very well defined.
Schema is not strict.
Schema can be anything you want.
You can shove whatever data you want in NoSQL database.
Thik hai.
Stores data in the form of rows.
Most full-stack applications will use this.
And examples are MySQL and Postgres.
There are many different types of NoSQL databases.
Harkirat, example though.
Mongo is there.
Supabase, like we discussed, is there.
Firebase is there.
Cassandra is there.
So on and so forth.
SQL bhi kaafi type ke hote hai.
Common ones are MySQL and Postgres.
Usually I prefer Postgres, but dono me jada farak hai hai.
Very easy to go from MySQL to Postgres and vice versa.
## [08:00]
Thik hai.
So this is what we are learning today.
This is what we have learnt until last week.
One, a few advanced concepts are missing on the NoSQL side that we have to learn.
A few advanced concepts here also we will not do today.
We will do in either the next class or hopefully I will make an offline video covering both of them.
Thik hai.
Question is, Harkirat, why not NoSQL?
Kya NoSQL sab kuchh nahi kar deta?
NoSQL sort of does everything.
Like it's, for most applications it doesn't matter.
If you use MongoDB, you use Postgres.
Koi farak nahi hai in terms of the performance,
in terms of the ease to scale the database, so on and so forth,
in terms of the errors, agar agar agar.
But it's the schemaless properties of NoSQL make it ideal to start a project very fast.
## [08:30]
But as your app grows, this property makes it very easy for data to get corrupted.
For data to get corrupted.
Galati se agar yaha pe, population ki jage, you know, let's say, popularity chala gaya.
For whatever reason, because database doesn't prevent that.
Because the database doesn't prevent that, you can actually write popularity high over here galati se.
Even though what was expected was population.
Harkirat, ye kaise ho ga?
Whoever is the developer might have write some bad code,
bad code ke wajhe se, NoSQL ko prevent hi nahi karayga.
But here, there is no column that is called popularity or county.
You know, county, county naam ko kolom hi nahi hai.
Even if you try to put something in which has a customer ID, first name, last name, phone and county,
## [09:00]
databases ko le ga hi nahi.
Database kaega, rejected, I reject this request.
Country I will accept, county I will not accept.
This makes your database more strict.
And the difference, like I've talked in the past, is very close to the difference that you get between TypeScript and JavaScript.
JavaScript is less strict.
Aap kuch bhi code likh sakte ha usma.
You can write code like this.
Let a equal to 1, and then a equal to harkirat.
Versus in TypeScript, if I write this code, let a number equal to 1, then a equal to harkirat.
Even though it can be infuriating, frustrating, as a developer, kiya, this ko fix kese ka noo.
Ya toh yeh rat galat hai, vada apre type hi galat di hai.
## [09:30]
Ya pher apkos ka type fix karna padega.
It's very hard.
Developer ko jada dhimang lakana padega.
But that is a good thing in the long run for your application.
For the developer to spend a lot of muscle memory figuring out the schema, defining the schema very well.
And making sure kiya, eki tariqe ka shape rahe.
Alag alag shape na rahe.
Rarely do you need, you know, separate shapes in every, you know, this thing.
Kya har row ki alag shape ho.
Yehaan pe string bhi ho sata hai.
Yehaan pe number bhi ho sata hai.
Yehaan pe object bhi dal do.
Rarely do you need, you know, different types in the same column.
If you do, you can always use MongoDB.
There are ways to do it in SQL also.
But generally, you have kha both simple schema ho ta hai.
Can be very well defined, you know, in the form of rows and columns like this.
Bunch of tables, with multiple rows.
So you prefer SQL over no SQL.
## [10:00]
Khi ka?
MongoDB mein, aap yee bhi kar sate ho.
Khiar, there is a row here that's called balance.
And galti say, there is a row here called amount balance.
Which is, you know, completely invalid.
You can do this.
MongoDB will not prevent you.
Versus SQL, you cannot do this.
You have a table and it's very clearly defined.
Khiye, agar number hai, to yeh number hi ho ga.
You can't store, you know, a string over there.
These are the five columns.
Khab, you know, five columns mein hee store kha sate ho chis.
You can't add a sixth column, which is county and not country.
Country is the right word.
You can't galti say put a wrong key over here.
Which is the good thing about this thing.
SQL.
The problem with no SQL can lead to inconsistent databases.
Can cause runtime errors because of that.
What is a runtime error?
Kya aapka Node.js project chal raha hai.
It is expecting balance to return a number.
## [10:30]
But because it returned a string, your Node.js process might crash.
You might do something in your code.
Like parse it.
And try to parse this into an integer.
But you can't parse a string into an integer and it will throw an error.
That is why it makes sense to use SQL databases.
You will see less runtime errors.
It's too flexible for an app that needs strictness.
And most apps that you will see do require some strict schema.
Rarely will you reach an application.
The schema needs to be a little more latent.
Upsides with MongoDB can move very fast.
Can change the schema very easily.
A small caution over here.
You might think that Mongoose does add strictness to the code base.
## [11:00]
Because we have used Mongoose to define a schema there.
You might say.
Harkirat.
Ye raha 20th March ka code.
And maybe a little bit later.
You might say.
Harkirat.
Ye raha 5th April ka Trello code with MongoDB.
And Harkirat.
Ye raha 5th April ka Trello code with MongoDB.
And Harkirat.
Yaha pere.
I have said.
User schema is username and password only.
Organization schema has title, description, string, admin and members only.
To how can you ever from this node.js process.
Put inconsistent data.
Agar me nha pere schema define kari hi diya.
Toh thodi mei yaha se data galat bhej pahun ga.
## [11:30]
In index.js.
And that happens also.
If you try to you know send this new user query.
With user name ki jagay a typo.
Like username.
Or you know name.
Or email.
Agar a typo likho gai yaha pere.
Mongoose will protect you.
Mongoose will protect you.
MongoDB doesn't care.
MongoDB.
If you open MongoDB compass.
And try to put any rough data in there.
You can.
Mongoose sort of protects you.
At the application layer.
At the node.js layer.
Mongoose aapko force karta hai.
Kiar schema define kardo.
You are creating a full stack application.
Even though MongoDB schema less.
You define a schema.
Aapko fayda hooga longer than me.
So.
Mongoose does add some schema strictness.
To your node.js backend.
## [12:00]
MongoDB specifically doesn't care.
There are some libraries other than MongoDB also.
Other MongoDB clients.
Which if you use.
You don't define a schema.
And then you can put whatever you want in the database.
Mongoose though.
Helps you you know.
Protect the database a little bit.
By making you.
Upfront define types.
Kiar yehi type hooghi.
Username or password hi jai.
If you try to.
Using this user model.
Put in data.
Jaha be ab user name bhi jari email bhej raha ho.
To error throw haja.
That strictness is present at the node.js level.
Not at the DB level.
Wo joh strictness hai.
Wo node.js level pe hai.
Mongoose protect ker raha hai.
Database doesn't care.
You can still put errorness data in the database.
That doesn't follow the schema.
Database me aapkushi bhi dal sape ho.
For example you know.
Balance ko amount balance kar diya galati se.
## [12:30]
You may convert it balance to amount balance by mistake.
Database does not care.
You may have down sides bhi hai thodi SQL ki.
That SQL databases have a very strict schema.
They require you to.
Define your schema.
Put your data in the database that follows that schema.
Update the schema as your application changes.
And perform migrations.
Which is a new jajan for the day.
What were the steps to create a node.js application in MongoDB?
Number one.
Get a MongoDB cluster from.
## [13:00]
Where is it?
Cloud.mongodb.com.
That was our service that we used.
To get ourselves a MongoDB database.
And get a connection URL to it.
Number two.
Create a Node.js app with Mongo's.
Hatham.
Two steps the.
We were able to create a full stack MongoDB application.
SQL me.
These steps.
For SQL.
That means you know.
Even if you use MySQL.
Or if you use Postgres.
The steps look something like this.
Number one.
Running the database.
Just like.
You get a database URL from.
## [13:30]
Cloud.mongodb.com.
You can get it from.
NeonDB.com.
NeonDB.
Let's you get.
Postgres databases.
Let's you create Postgres databases.
Let's you connect to them.
Or bhi bhoat sare hai.
Avian hai.
AWS mein.
You can create something called.
RDS.
So on and so forth.
There are various ways to create a production.
Postgres.
MySQL database.
Step one here.
Step one here.
Same hai.
Step two bhi sort of same sa hai.
But nahi.
Step two ka achli.
Step two ka achli neeche hona chahi.
Ideally.
But cha roo.
Thik hai.
Step two is actually equivalent to step four over here.
And.
Yeh doh maan lo aap extra steps hai.
## [14:00]
There are two extra steps.
That you have to do.
Before.
You can say.
Ke haa.
Mera.
Full stack application is ready.
My backend with Postgres is ready.
My backend with Postgres is ready.
We will do these two steps very soon.
But.
Are we clear?
Either like hard to read right now.
There are a lot of journal over here.
Here are there.
The thing to know is.
Jitana asana yeh karna hai.
As easy it is to do this.
It is slightly harder to do this.
Why is this hard?
Because.
Step two or step three.
Mostly step three here.
Step two ka ignore.
Step three here.
Create tables and define its schema.
Eek extra step.
Jho right side peh aata hai.
Woh yeh hai.
Even before.
If this is your index.js file.
## [14:30]
Then yehaan peh you are writing.
You know your express code.
Import express.
From express.
Vagera vagera.
You know aap full stack application bana rhe ho.
And you know you have a sign up out here.
So app.post slash sign up.
Before you write any database query here.
Pehle.
Aapko jo aapka actual database hai na.
Postgres database.
In this actual postgres database.
You have to clearly define your tables.
Ke yaar.
There is going to be a users table.
And there is going to be a.
To do's table.
And users table mein id hogi.
And username hoga.
## [15:00]
And password hoga.
And to do's table mein id hogi.
And to do id hogi.
And user id hogi.
Whatever.
To do title hoga.
And then user id hogi.
Kaunse user ka hai yeh?
To do hai.
First you have to do this.
Then you can go over here and you know whatever.
Write the.
Database queries to insert data in here.
Eek step extra hai.
Khi is ko banane ke baad.
Tables ko define dana padata hai.
One more thing that is very difficult on the right side.
Jo mein batana hi bholiya.
Is is ke liye aapko ek nahi language bhi seekhni padati hai hai.
You have to learn a new language for this.
What language is that?
Is that javascript?
No javascript toh you already know.
Is that rastakirat?
No.
It is structured query language.
SQL ka full form hi hai.
Structured query language.
## [15:30]
The full form of SQL is structured query language.
Which is another language you have to learn.
Harkirat is it as difficult as rust and javascript?
No.
It is a much smaller language to learn.
But nonetheless you have to learn some new syntax.
Ako ek nahi language ka syntax seekhna padai hai.
Klik hai.
Toh ysql bhot hai hai hai hai.
It is very strict and you know views in production systems vagera vagera.
But downside it's a little hard to start an application using Postgres using MySQL.
How we will see very soon.
So we'll start by you know creating a SQL database.
But before that let's do a poll.
How many of us understand everything until this point?
Koi sa wala abita ki know very high level what do you call it abstract things ke.
## [16:00]
I still got to know a lot of different things like these.
Any you know thing we're good 90% is not bad.
But slowly instinct towards JT is 6%.
Okay what happened there 84% beautiful.
Looking at chat or you know Q&A.
Let me turn off chat.
86%.
I look at Q&A my bad I forgot to turn off chat.
Looking at Q&A quickly anything specific there.
We have ORMs like Prisma then why do you need to know raw query.
You don't but wo aay ga na bhi aay nahi hai.
Which is why you know yes you need to learn SQL because there were no ORMs back in 2018.
But now there are ORMs so yes you don't have to learn SQL.
Because you know ORMs hide that complexity from you agreed.
## [16:30]
But we have simple secret which is why.
Now we don't know what an ORM is and hence we have to learn about SQL.
In terms of storage what takes more storage SQL?
It depends on the data that you're storing.
There is no hard and fast tool.
But the bigger question is what is easier to scale if there is a lot of data.
What you really care about is how easy is it to scale.
If you have to scale.
Then how is easier to scale like a no SQL database and SQL database.
And the answer is no SQL databases are much easier to scale compared to SQL databases.
With Mongoose we create schema but MongoDB doesn't need.
But SQL we need schema.
Yes that is true.
With Mongoose we sort of define a schema to make our node just a little more strict.
## [17:00]
MongoDB doesn't need it.
SQL doesn't need it.
SQL means there is no way around creating a schema.
What is the difference between transactions in SQL and MongoDB?
They are both the same thing right?
Transactions is a more database level term.
Not even database you know.
General term.
Probably comes from payment transactions.
That it would be wrong.
But transactions usually mean two things, three things.
Four things.
If you ever read about ACID properties.
You will realize what does a transaction represent.
It represents five things either happening altogether or none of them happening.
And theoretically they are the same thing.
Syntax wise they will be different both of them.
Which type of DBs used more?
Most companies use no SQL databases.
Do we have constraints like SQL, PZ and MongoDB?
## [17:30]
I don't think so.
I have not seen constraints in MongoDB.
No.
Do we have to install PostgreSQL systems?
You can or you can use NeonDB.
Just like I have mentioned over here.
You can use NeonDB which is what we use.
But eventually when we learn Docker it's easy to do it locally as well.
Which is faster in query.
SQL or no SQL for large data.
This would depend a lot on the shape of the query.
I don't have very clear benchmarks for you honestly.
I don't know if there is one clear winner also.
Yeah.
I don't know.
If I had to guess I could probably use SQL but I could be wrong.
## [18:00]
In Mongoose we were defining the relation ref user.
How do you do it in SQL?
You do it using something called foreign keys.
Which we will come to very soon.
Once we reach the last slide over here.
Which is on relationships.
Oof.
A lot of questions not related to everything we have covered here.
A lot of ORM related questions.
But Superbase uses PostgreSQL.
Why?
Then why not Superbase?
Yes.
That's a good question.
I have never used Superbase.
I just assumed because as an open source version of Firebase it does the same thing.
Most probably it does.
Superbase under the hood uses something else.
But user ko.
Humi jo dikhta hai.
It is a NoSQL database.
Peech hai.
## [18:30]
Actually I could be wrong totally on this on Superbase.
Firebase 100% does this.
Superbase is an open source version of Firebase.
Which is why I assumed it has you know.
You can create a no.
NoSQL like structure over there.
You can create you know whatever.
Different schemas for the same sort of collection.
Let's just confirm it really quickly.
Like if you look at a Firebase you know document.
It can happen okay.
For example here you know document number one over here looks very complicated.
Something like this.
Document number two might look very different.
Superbase is an original pitch was okay it is an open source version of Firebase.
But I do know they use PostgreSQL under the hood.
Most probably Firebase also uses a real database under the hood.
It is just another layer on top that makes it you know our lives easier.
## [19:00]
But if I had to confirm actually we just Google this right.
Is Superbase.
I've never used Superbase so I don't know.
I should though I have to create a few videos.
Superbase no SQL or SQL.
My guess would be no SQL.
But I do know under the hood they create like a Postgres database for you.
Let's see.
Oh it is SQL.
My bad I have to be wrong over here.
Build on top of Postgres.
Yeah exactly what I meant.
It does use any.
It's just not really.
JSON we support is you know.
Even though.
Yeah no it is SQL.
Superbase by default is SQL.
And I apologize I said no SQL initially.
## [19:30]
Why did I say that?
Because their original pitch was you know.
Open source was a Firebase.
But no.
They are a pure SQL database.
So I would you know change whatever.
This thing from here to you know.
Here.
Even though I would still like to you know.
Read a little bit more about this.
Before I finally give you an answer.
Thank you for the clarification though.
More question.
Firebase is hybrid.
It uses more SQL.
Why use.
My two questions which are slightly unrelated to today's class.
But.
Just read about why you need vector databases for AI.
Because vector DBs.
Well let you store vector.
Which is you know.
How everything is stored in language right.
If you're writing a sentence.
If you're going through the AI cohort.
## [20:00]
Then you probably understand you know.
If you want to do similarity search amongst embeddings.
Vector databases are you know.
Optimized to solve that specific query.
You use Firebase for website development as well.
PG also supports JSONB same as MongoDB.
Yes.
JSON.
I mean if you consider JSONB.
To be no SQL.
I don't think that's the right approach.
In that case.
Even every SQL database is no SQL database.
If you just make a row you know.
Make a column JSONB.
But I wouldn't you know necessarily say.
Just because it uses JSONB.
It has also no SQL.
That you know.
Is technically incorrect.
Neo4j is a graph DB.
Not a SQL DB.
How do we decide most SQL.
Just use SQL.
## [20:30]
Is the simplest answer here.
Unless it's a hackathon project.
You want to you know.
Put things together.
Most companies that I've seen use SQL.
Facebook uses SQL you know.
And that's here also it works.
A lot of unrelated questions.
Firebase.
My backend community say yeah.
You know.
Just go through one Firebase.
This is like a very Google-able question.
How to design a schema for a time series database in MongoDB.
That is a good question.
I've never done time series in MongoDB.
I'm sure they provide something.
Because I've seen it.
And there's like a time series section.
I've seen somewhere in MongoDB.
When I was doing that.
I don't really remember.
But they're actually better data.
This is meant for you know.
Time series.
Or storing time series data.
Alright.
Man.
A lot of questions.
Hopefully a few have answered.
## [21:00]
Sorry the chat was open.
Most people seem like they already know.
So you know.
Ignore this part.
My bad.
But.
I can tell you what this.
These toggles would make you do.
Now we need to start to create a SQL database.
You can create one locally.
Like a bunch of you are saying.
You can run it locally.
The steps will appear here.
As soon as I you know.
Fix the toggle issue.
But the simplest thing you can do.
Is go to neon.tech.
Which is you know.
Think of this.
Close to cloud.mongodb.com.
And you can log in with Google.
And you can create you know.
Databases here.
Very close to how we were creating them in.
## [21:30]
Cloud.mongodb.com.
So.
I went to neon.tech.
I logged in.
After I log in.
I can click on create new project.
I was creating a to-do app today.
I don't know what the slides do.
But.
I would assume some variation of a.
Of a to-do app.
I was like.
Nothing actually.
But okay.
I will assume we are going to create a to-do app.
So I have to name it.
To-do app.
If you are creating it for Trello.
You will rename it to Trello apps.
On and so forth.
Let's say to-do app.
Let's select.
AWS.
You can basically.
Feel free to select.
And click on create.
That will create.
A database for you.
The database will sign up.
## [22:00]
In less than one second.
Which is great.
And now.
I have a free.
Neon.
A connection string.
Is this connection string.
Something we have seen before.
You have seen it in MongoDB right.
Mongo plus srv colon slash slash.
Username colon password.
At the rate of.
Host.
And then a bunch of you know.
Flags over here.
Which you know.
We will try to ignore for now.
This.
Is how you can connect to.
This specific.
Postgres database.
To connect to this Postgres database.
This is the.
Connection string.
What are the various parts.
Of the connection string.
The.
Protocol.
## [22:30]
The username colon password.
At the rate of host.
Slash.
The name of the database.
The username is.
Neon DB underscore owner.
The password is this hash for me.
It might be something else for you.
And this is the host where it is.
Hosted.
So this connection string.
I will keep handy.
Whenever we will be writing our backend.
Let me keep this handy.
Hopefully you guys have.
Your own connection strings.
I have this connection string.
For my database.
That I was able to create for free.
How is it free?
It will remain free for some time.
As soon as you hit some scale.
They will start to charge you.
That's how most cloud offerings work.
Great.
Step one done.
Creating a database.
Did we have to do this in MongoDB?
Yes.
We have to do this in MongoDB.
## [23:00]
Using a library that lets you put data in it.
Now comes the interesting part.
What library did we use to put some data in MongoDB?
We used Mongoose.
Similarly.
There are libraries that you can use.
To put data in your MongoDB database.
This is not a library.
This is a CLI.
A command line interface called.
PSQL.
Just like cloud code is a command line interface.
PSQL is a command line interface.
A terminal based front end to Postgres.
If you want to talk about Postgres with Postgres.
You can use PSQL.
Will we use it today?
Probably not.
PG.
Short for Postgres.
Is a library in Node.js.
That we can use to connect your backend to the database.
## [23:30]
This is exactly what we want eventually.
This is the Mongoose equivalent in the SQL world.
In the SQL world.
The equivalent of Mongo is PG.
PSQL is an extra CLI.
There is a MongoD CLI also.
That you can use to connect to MongoDB.
Similarly, there is PSQL.
Let's ignore PSQL for now.
Great.
Now we have said here.
There is one extra step.
Creating tables and defining its schema.
This step we did not have to do in MongoDB.
This step we have to do in Postgres.
In Postgres.
If I try to explore this Postgres database of mine.
And click on the tables section.
I will see.
## [24:00]
The NeonDB database.
There are zero tables inside it.
There is no table inside it.
What is the table?
It is the equivalent of a collection in database.
A table in SQL is the equivalent of a collection in NoSQL.
If we are creating a to-do app.
What tables do we need?
What tables do we need?
We will need a user's table and a to-do's table.
These two should be.
MongoDB same two collections were needed.
A user's collection, a to-do collection similarly here.
User's table and a to-do's table.
So how can I create a table here?
I can't see a plus button to create a table.
MongoDB there was a plus button if you remember.
Press a plus button and a new table is created.
## [24:30]
Here, it's not that easy to create tables.
But, you have to create them first.
That is step three over here.
Before you go to step four and write your Node.js backend.
Step four is first step three.
Step three is,
your schema clearly define.
Clearly define the schema.
What does the tables look like?
What is the data inside the tables?
What is the shape of the data?
Not the exact data.
What is the shape of the data?
Is it a string?
Is it a number?
Is it a string?
Is it a number?
Password?
Just like this guy had.
You know, Paytm application would have a user's table or collection and accounts collection.
And SQL database will have multiple tables.
Right now, our SQL database has no tables.
## [25:00]
Oh, there is a create table button.
You can actually click this and you know,
use a UI to build it as well.
You can create a UI.
But, we will not learn this the easy way.
You know, go to NeonDB.
What if you are not using NeonDB?
What if you are using something else?
There is no create table.
UI.
So, the first original way to create a UI over here is.
Until now, we have a database to interact with.
This next step, in case of Postgres,
to define the schema of your tables.
Shape of the tables.
What data inside?
SQL stands for structured query language.
It is a language in which you describe
how/what you want to put in the database.
You use this language to talk to the database.
## [25:30]
The database only understands this language.
If you want to put some data, you use SQL.
If you want to get some data, you use SQL.
If you want to update some data, you use SQL.
And, if you want to create tables again, you use SQL.
If you want to create tables again, you use SQL.
If we have a to-dos table and a users table,
we will have to run an SQL query on this database.
We can use this UI also.
But, that just hides the creation of the SQL query.
In the end, an SQL query needs to run against the database.
You can run that, thankfully, through this SQL editor.
What if you don't have the SQL editor?
If you don't have the SQL editor, then you can use the CLI
that we talked about a while back.
The p-sql-cli.
## [26:00]
And then using this CLI also, you can connect to the database,
run some SQL queries against the database.
Because we are using Neon.tech, the same SQL editor appears over here.
It can be any query.
It can be query to fetch some data from the database.
Put some data in the database.
Delete some data from the database.
But right now, there are no tables only.
So, first we need to run the create table query.
The first type of SQL query that we are learning about is the create table query.
Eventually, we will learn more SQL.
This is the very first syntax of SQL that we are learning.
Just like in JavaScript we learned, then we learned functions, then we learned const.
Then we learned classes, promises, so on and so forth.
## [26:30]
We are now learning a new language.
The structured query language, SQL.
This is how you write SQL.
It's fairly readable.
Create table.
Users, name of the table.
And this is 5 changes to store.
Number one, ID.
Always a good idea to store ID.
We have seen MongoDB by default stores ID.
In our Trello app also, we had an ID that was 1, 2, 3, 4, 5.
So, definitely always a good idea to have an ID.
Which is the primary key of this table.
What is the primary key?
A primary key is that it's all in each row.
Basically, if you remember the initial thing that you saw.
Notice the customer ID here is the primary key.
## [27:00]
Because it is different for every row.
Two people can have the same first name.
Two people can have the same last name.
Two people can have the same first name and last name also.
Two people might just have the same first name, last name, country and phone also.
But the ID is always different.
That is how you identify one person as different from the other.
If this specific SQL table did not have these two rows.
Only had first name, last name.
First name, last name is a lot of people.
Which is why an ID sort of helps you identify.
Is this user 1 or is this user 2 or is this user 3?
So, we already remember this hopefully from a few classes before.
That ID is always unique.
This line of code says that.
What is the ID?
Serial.
## [27:30]
Serial means 1, 2, 3, 4, 5.
It will increase like this.
We will start from 1.
Go to infinity as more and more rows gets added.
And this is the primary key of this database.
Of this table.
Every table needs to have at least one primary key.
There is a whole concept of composite primary keys also.
We are not going there.
If you have done SQL in school then you probably know this.
There is a concept of composite primary keys also.
But generally most of the times you are creating an ID field which is going to be the primary key.
What does serial mean?
Every row that you insert, first one will have an ID of 1, single one will have an ID of 2, so on and so forth.
Username is a where care or a variable character.
Can be of length 1, can be of length 2, can be of length 3.
## [28:00]
Up to 50.
Pachas yupa nahi dal sate.
Maximum character length, 50.
Username will be unique.
No two people can have the same username.
That is what this unique constraint lets you do.
Not null.
Username null nahi ho sapta ki si row mein.
If there is a row, username will exist.
It could be A, it could be B, it could be AB, it could be ABC.
But kuch hona chayyeh, cannot be null.
Email, random dal diya.
You just need username and password generally.
But humne email bhi dal diya.
Which is also where care, which can be slightly longer.
Unique, not null.
Password, which is also where care, which is a string, not null.
If it's a number, then you can put float or something like that over here, I forgot.
## [28:30]
But if it's an integer, you can put integer over here.
For example, if you have to put age over here, age will be an integer.
Age will not be a where care.
And then created@, agar apko store karna hai ki kab create hui ti.
You may or may not want to store this.
But let's say apko store karna hai, whenever someone signs up.
Whenever you put their entry in the database,
there is a created@ field that gets stored.
This is the time that the user signed up.
So you can create a created@ field, jiska type kya hai.
Is it where care? Is it an integer? No.
The type is timestamp, which is another type that you have.
Which basically stores the timestamp with the timezone.
And defaults to current timestamp.
Yeh kaafi cool chiza joe end mil ki hoi hai.
## [29:00]
Default current timestamp.
What this will do is,
ke agar aap data daalo gae SQL database mein,
with just username, email and password.
Just username, email and password.
No id and no created@.
Toh id khud aa jaegi.
You create a serial.
One, two, three, four, five.
Jo bhi next number banta hai.
That number will come as the id.
Created@ will be the,
will default to the current timestamp.
You can put defaults everywhere.
I could put default kirat over here.
But that's not the best idea, right?
If the user does not give me a username,
I don't want to default it to kirat.
But if the backend does not give a created@ to the database,
it should default to the current timestamp.
Toh agar mein ye query,
which says create a table users,
with an id, username, email, password and created@.
## [29:30]
These five fields.
If I run this query,
in the SQL editor over here.
What does it say?
It says statement executed successfully.
Ek query run ho gae.
Now if I go to tables,
what do I expect to see?
Tables mein ab,
there is a users table.
The schema is clearly defined.
That is exactly what step number three over here was.
Create table and define its schema.
Ke before you start to do step four,
before you start your backend to talk to the database,
make sure aap apne tables banna lo.
Toh mein he haa pe a user's table banna liya.
And in this user's table,
if I try to add a record of username Harkirat,
## [30:00]
email harkirat@gmail.com,
password 123123,
and click on save changes.
Notice yeh save ho ga.
Id by default haan agai.
1, 2, 3, 4, sirali bathti jai gi.
Created at by default is the current timestamp,
which was the timestamp when the entry was made.
So that is how I have been able to create the first table.
And of course I use this UI to add a record here.
Actual mein,
if you want to insert data,
you write an SQL query only.
You write an SQL query only.
Insert into users.
As you can write a proper SQL query.
But neon.tech makes it a little easy for us,
that we can go here with the plus button.
## [30:30]
What other tables should exist for a to-do application?
Yeh to ho ga for the user's data.
What other things do you need for a to-do application?
A to-dos table.
Will it have an ID?
Yes.
Will it start from 1?
Yes.
Will it go to whatever number incrementally?
Great.
Will it have a title?
Yes.
To-do ka title max 100 characters ka ho ga.
Will it have a description?
Of the to-do.
Maximum 255 characters.
Will it have a done field?
Whether or not this to-do is done.
Yes.
What will it be?
It will be a boolean.
And then you know, created at.
You can add, you cannot add.
Probably let's keep it here.
This will create the second table.
Now, if I go to the tables.
## [31:00]
And see.
I have a user's table.
I also put some data in there.
Let me add another record.
Raman.
todo. And what's the type? Integer. Because the user's table has 1, 2, 3, 4, 5 IDs like these.
And hence, user ID over here is going to be an integer which represents where it is. I don't know
if it is int or integer, but I think it is integer only. Let's run this. Statement executed successfully.
Now if I go to the tables and see, I have a user's table. I also put some data in there. Let me add
another record. Raman. And you know, email. And some password. Now I have two users. ID 1, ID 2.
## [31:30]
In to-dos, I can start to add to-dos. There is a to-do, go to gym. Description, go to gym.
At, you know, whatever, 3 or 9. Done is false. And user ID is 1.
If I save it, the first entry has been saved. For to-do ID 1, user ID 1, that is Akirat.
Want to go to gym? Again, it's the title, it's the description, you get the idea.
So now, we have done the difficult part. The first difficult part, which did not even exist on the
MongoDB site, which was creating a table and defining its schema. What if the schema changes?
## [32:00]
What if, in the future, in the users table, I want to remove the email row, email column.
I don't need email column. Or I want to introduce another column called, you know, whatever, age of the user.
Here, you can run an alter table query. Alter table user and, you know, whatever the syntax is after.
To, you know, add column age, which is, you know, whatever. Let's say an integer, not null, something like this.
This is probably wrong. I don't think this will work. But you, you, yeah. Oh, this is something else. Default zero.
## [32:30]
Statement executes successfully. Alter table users, add column age, which is an integer, which is not null.
And its default value is zero. Why did I add default zero?
To, you are saying it is not null. But the users that are already here, they don't have an age. You are saying add an age column.
If you want it to be not null, then you have to give a default value.
To, I could have either done this, not null, then I wouldn't have to do a default.
So, you know, let's say I add, you know, gender, where care, you know, whatever, male, female, there are better data structures here, but let's say I write where care.
## [33:00]
So, now if I run this, it will work. Because I haven't said here, not null, so what will happen is, the already existing entries will have gender null right now.
Gender null. If I want, I can make this male, I can make this female, save things, something like this.
But, if I say here, I want to add gender date of, sorry, column date of birth, and not null, then this query will not run.
It will say, care DOB of relation users contains null values.
Care, you are trying to add another column, you are saying it will be not null.
## [33:30]
So, already users have a, you know, whatever. Hence, you have to add a default of, you know, whatever.
First chance also. This should ideally not be where care, this should be, you know, timestamp, you get the idea.
But I can, you know, run something like this.
What does it look like?
Add column date of birth, we are at 10.
Cannot use column in default expression.
## [34:00]
Can I take it wrong with me?
DoB 1.
Can I take it wrong with me?
Yeah, single quote, that's the only thing I can think of.
There we go.
It was single quote.
Now, what has happened?
A new column has been added, date of birth, or DOB 1, whatever I call it.
And all the existing ones, existing users say, they have been padded with 1st Jan, 1st Jan, so on and so forth.
## [34:30]
So, you can always alter the schema eventually.
This is exactly what's called a migration.
You have a database ko migrate kare ho.
Firstly, you create the database.
Eventually, you migrate the database.
Great.
Ittana sabko samajaya.
This is the first difficult part of, you know, creating databases.
The next part is, you know, interacting with the database, inserting data in the database,
reading data from the database, updating, deleting, so on and so forth.
Part 1 samajaya.
Do we understand part, oh, sorry, part 1.
Iske baat ka part simple hi hai baise.
Until we reach foreign keys, things are like pretty simple.
## [35:00]
Ittana simple tha.
Great, that is done.
97% is beautiful.
Toh, next question is, how do you insert data, Harqirath?
You press the plus icon.
That is one way, but you know, that is just NeonDB helping you out.
What is the SQL query for it, Harqirath?
It is what you would expect, you know.
It is syntax that looks like this.
Harqirath ya yaad karna padega kya karelo na?
There's no downside of knowing this.
Today, no one is going to write SQL queries by hand.
110%, you're going to either use an ORM, or use AI to, you know, write the SQL queries.
It's good enough to write SQL queries, not as complicated.
That's not true.
They get very complicated also with, you know, sub-queries and joins.
But, ignore karelo ha bhi kya.
Seek na hai, syntax seek na hai.
Insert into users table, okay.
## [35:30]
Username, email, password.
In three columns mein, values are Harqirath.
Harqirath at gmail.com, 123123.
That is the simplest insert query.
So, let me copy it.
Let me go to SQL editor, let me paste it.
Let me write Harqirath here.
Let me write Harqirath 96 at gmail.com here.
And let me write 123123 as the password.
Will this work or will this not work?
This will not work.
Why?
Duplicate key value violates uniqueness constraint.
Aagya na ek strict paart badiya sark.
Even if my backend tries to twice insert the same username, database rejects it.
Why?
Because when we had created the table,
hamne clearly kaha tha, username, unique.
Email, unique.
## [36:00]
If I try to add the same user the second time, database karne hi nahi dega.
Hence, I need to, you know, use a different username of mine.
Harqirath, you know, whatever.
Kira1, something like that.
And then, you know, this is my email.
If I run it now, it works.
This user ki id kya bani?
Dekh leete hai.
This user ki id bani?
ID 4.
Harqirath, ID 3 kaha gai?
ID 3 kaha gai?
1, 2, 4.
Okay.
Let me insert another user.
Kira2.
Harqirath124 at gmail.com.
What will be the ID?
ID is?
5.
3 kaha gai?
Let me do this again.
## [36:30]
Error rai ga?
Email user already.
Prishti kata rai, prishti kata rai, prishti kata rai, prishti kata rai.
5 bada me nai ye kya.
Then, I made this fine.
This is a unique username and email now.
Now, if I go to the tables, what do I see?
1, 2, 4, 5, 12 sida hai.
Kyo?
Just because you have written serial over here,
iska yya matlab nahi hai.
1, 2, 3, 4, 5, 6, sida hai.
It will always increment the counter at some point.
Whenever an SQL query goes, the counter will increase.
Now, that data might not actually reach the database.
Ab yaha pe kya gama ye kya rai ga rao.
It is an error.
It throws an error.
To the counter still increased.
But the new ID never reached the database.
## [37:00]
If I run it again, counter will increase, new entry not reached the database.
Counter increase, new entry doesn't reach the database.
Now, if I make this correct,
to counter bhoat aage nikil gya hai.
Harkirat, that sounds like a problem.
Not really.
That is not really a problem.
As long as the primary key is unique,
doesn't matter,
ke 12 se 16 ho gya,
16 se 20 ho gya,
20 se 50 ho gya.
Why?
Because the only purpose of a primary key is,
you know,
ke unique honi si hai.
And if it is constantly increasing,
it will be unique.
But Harkirat, then I can't say,
ke if ID is 16, I have 16 users.
Yes, you can't say,
ke if ID is 16,
then you have 16 users.
To Harkirat, how will I count how many users I have?
You will run a select query,
select count of star from users.
## [37:30]
Ki users table mein kitani rows hai?
And it will tell you,
you have 6 users.
You will run a read query.
Abhi tak am ne kaunsi query rekli?
Insert query.
What are we seeing now?
The select query.
Select,
account of star is a specific example,
but select star from users
will return you
all the columns
and all the rows
of all the users.
Select username,
email from users
will return you
username and email column
of all the users.
Username, email ID will return you
username, email ID
of all the users.
Select,
## [38:00]
kya kya chahiye?
Do you need everything?
Or do you need some things?
From concept table se chahiye?
User table se.
Where?
Some constraints.
Where email is
harkirat.gmail.com.
Let's say I just want to read
the password of Harkirat
from the database.
So I will run this query.
It returns me
the password of Harkirat.
Let's say I want to return
the ID, username
and password of Harkirat.
So I will run this query.
So first part,
select,
what do I want?
From which table do I want it?
Where?
Certain constraints.
What if there is more than one constraint?
## [38:30]
You can add that.
And, you know,
username equal to
Harkirat.
You can add more than one constraint over here.
So now this row that is returned
has ID, username, password
matching both of these constraints.
Simple here.
Insert query.
Insert into which table?
Consequency columns pay.
Consequency values.
Select query.
Select start from users.
Select a certain column from users.
So on and so forth.
Update query.
Update users table.
Set password equal to some new password.
Where email equal to something.
Let me copy this.
Paste it here.
Update users.
Set password equal to 123, 3, 2, 1.
Where email equal to
Harkirat at gmail.com.
## [39:00]
Let's say.
Run.
One query.
It's a statement executed successfully.
If I go to the tables now,
I will see
Harkirat at gmail.com
all the user has this first one.
The password has changed to 123, 3, 2, 1.
If I run it again,
password is Harkirat is cool.
What will happen?
The password will change over here too.
Harkirat is cool.
Harkirat what happens when I do this?
Update user set password equal to this thing.
Sare users ka password badal ghiya.
Tho always make sure
if you are doing an update,
add a constraint.
## [39:30]
Where?
Jo bhi condition hai.
Varnah sab users ka ho jai ga.
You have to make sure ke
where will this SQL query be used?
It will be used whenever your backend exposes
reset password functionality, right?
Jho har website me ho khi reset password.
Tho the where condition will ensure
ke ekhi user id ko update ho,
sabka na update ho jai.
If you don't add this where condition,
sabka hi update ho jai ga.
Tho you have to be sure of that.
And then lastly,
delete from users
where id equal to 1.
What do you think this does?
It will delete the very first user.
If I go to the tables now,
user id one hai hai.
User id one chali gai.
Two hai, one chali gai.
If I go back here and write,
delete from users
where id equal to 2,
what do you think happens?
## [40:00]
User with id 2
gets deleted from user with id 4 hai.
What do you think happens
if I delete from users?
Sarei users delete ho jai.
Of course.
If you don't add a constraint,
everything gets deleted.
So now I have an empty users table.
Bukha sarei users mani galti sthe delete khar di hai.
Because I wrote delete from users
and did not specify
where id equal to 1
or where email equal to something
so on and so forth.
Where will this query be used?
If a user ever comes to your website
and you unsubscribes
ke yaar muha delete my account,
destroy my account,
disable my Instagram
so on and so forth.
So whenever you select that,
is when you know a query like this might run.
Do we understand
how to interact with a database
using SQL
but from neon.tech?
## [40:30]
Now we have to learn
how to do Node.js app.
But we have to understand
how to do Node.js app.
Let's do a poll.
All right.
If we have to do it
how to do it from Node.js app.
Mongoose to not use it.
If we have to use it,
I will just put my charger 95%.
Very simple stuff.
I will be back in a minute.
## [41:00]
Let me just get a USB-C file.
I'm back.
## [41:30]
I'm almost back.
I'm hoping it will be right.
Oh, there you go.
Perfect.
Okay.
Now comes the
very simple part again.
Node.js app.
We will open a terminal.
We will go to
projects.
## [42:00]
We will go to bootcamp.
We will create a new folder called
10th April
todo SQL.
I will open this in cursor.
Or you can open this in whatever
your ID of choice.
Empty folder.
Now.
I'm going to do
the very first thing
I'm sprinting through this.
I'm hoping you guys already know this.
NPM-Y
to create a new package.js.
Index.js
to create a
index.js file.
NPM install express.
## [42:30]
To add express as a dependency.
Then some code
const express
equal to require
express.
Then const app
equal to express.
Then app.use
express.json
Then app.listen
3000.
Irrespective of what the app is
authentication you will put.
Email password you will put.
Sign up you will put.
So you will have
app.post
slash sign up.
Now comes the question.
## [43:00]
How do you connect this to
Postgres?
Not MongoDB Postgres.
We realized
saw in the slides
that we will use a library called
PG.
Just like Mongoose
lets you connect to a
MongoDB database.
PG lets you connect to a
Postgres database.
PG name is
Node Postgres name is
non-blocking Postgres client
for Node.js.
Pure JavaScript.
Optional.
Native PQ bindings.
Slightly heavy statement.
Long story short.
Non-blocking.
Asynchronous request.
You can use async await.
And send asynchronous request.
It is non-blocking.
It's not like FS.
## [43:30]
It's not like FS.readfile.
It's not like FS.readfiles.sync.
It is like FS.readfile.
Pure JavaScript version
bhi hai is ka.
Aur ek version asa bhi hai.
Jho lib PQ.
Malab C++.
Iski jo bindings ho tih hai.
Usko use karta hai.
NPM install PG ho gaya.
What is the next step?
Issa toh docs hi nahi hai.
Toh we figure out
where the docs are.
I'm sure there are you know
docs somewhere.
Node.postgres.com
NPM install PG
phele chiz kar di ham ni ji.
Okay.
Then they say
import client from PG.
Okay.
Then it says
## [44:00]
await new client dot connect.
Ab isink await
or charging ho gaya.
Hmm.
Hmm.
Yeah.
We can do this.
Not hard to do this.
Only problem is
it's hard to do
top level awaits
in Node.js.
Thankfully
they provide us
a third way to do it also.
Something called connection pooling
and as they say
in most applications
## [44:30]
you'll want to create
a connection pool
to manage your connections.
Basically matlab ye hai
ki database ke sa
And you know
## [45:00]
you'll keep reusing
those connections.
So it says
this is a more advanced topic.
Can you use this
syntax of a client?
Yes.
Should you use this
syntax of a pool?
Yes.
Why?
It will be a little hard to digest.
This should be very easy to digest.
Also it's better
because there's a
bunch of connections
your Node.js back end
creates to the DB
that you cycle through.
It is a connection pool.
So const pool
## [45:30]
kare leete hai.
Const pool equal to require pg.
Const pool equal to new pool.
And it's like
inputs hoonge.
Pool config.
Connection string.
So something like
this connection string
kahaan se aegi humare paas?
It will come from
neon.tech, right?
This is my database.
Iski connection string kya hai?
Iski connection string?
Ye hai.
This connection string
is enough for my
Node.js to connect
talk to my
Postgres database.
Did we do
mongoose.connect
agar aap ko yaad ho?
## [46:00]
Same toh cheeze hai.
New pool
with the connection string
is the same thing
as mongoose.connect.
This is the
syntax in Postgres
to create a connection pool
and talk to Postgres.
The other syntaxes
you know
that you've done in MongoDB
is mongoose.connect.
Teek hai.
That step is done.
Uswatiya kata hai.
Pool.query.
I think pool.connect
Maybe not.
I don't know.
We'll see.
The docs don't say it
so we will not do it
and then we will see.
Then kya kata hai?
Simple hai ji.
Pool.query.
Query bhes toh.
Okay.
So then
I can probably over here
do something like this.
Cost username
equal to rec.body.username
Cost email
## [46:30]
equal to rec.body.email
Cost password
equal to rec.body.password
Await
Yusko kar maa async kar du
Await
Pool
dot query
insert
into
users
Kya sin text tha?
Insert into users
Kaan gai insert query humari?
Insert into users
the columns
in our case
yehi tene columns se
and then values
which were
joh user nye username
## [47:00]
bheja wohh yaha ndal la hai
joh user nye email
bheja wohh yaha ndal la hai
joh user nye password
bheja wohh yaha ndal la hai
ab yeh toh bhoot
mushkil nahi ho gya
writing this SQL query
is a little hard
isn't it
insert into users
username, email, password, values
ab yeh variable ko utha
kya yaha kya ndal la
I can neither do this
kya acha aisa kuch ho ga
username plus
comma
plus
password
plus
password se pehle bhi quote ae ga
password ke baad bhi quote ae ga
comma
plus
email
plus
## [47:30]
empty string yeh
yeh baadhi mushkil seh meh nye lihk toh dihi
but I would rather first log it
console.log
SQL query
yeh hai humari SQL query
and then pool.query will actually put it in the database
we can say rest.json
message
sign up done
let's see does it work or not
kya ki amine
imported pool from bz
created a new connection pool
gave it a connection string
have not yet called pool.connect
I don't know if you need to
probably don't
logged the actual SQL query
insert in
abho SQL query mjha kaha se run kar ni hai
I don't want to run it from here
this is just for test purposes
kya everything is working great
this
is our backend actually talking to the database
and putting data in the database
## [48:00]
so the question is
is this query right
and if it is right
are we able to put data in the database or not
so let's confirm that
let's do a
norindex.js
chali nahi
it says cannot find pg
so I have to do a npm install pg
now if I do norindex.js
go to requestly
do a sign up endpoint
send a post request with a username
password
harkirat 123123
username harkirat
you know something random
and then email
harkirat
at gmail.com
something like this
let's say I send this
sign up request
let's see what happens
## [48:30]
sending request and waiting
it says message sign up done
let's see what log
what log is
insert
insert into
kuch warning
but other than that
insert into users
username password email
values
so
thankfully after a lot of
spring engineering over here
I was able to create
the right SQL query
even though
this is like very hard to write
it like this
so there are other ways to do it
this specifically is
a very bad way
to do SQL using pg
why
this is
vulnerable to
something called
SQL injection
## [49:00]
injection
kya hota hai
thoi dher baat padhenghe
SQL injection is a very common vulnerability
you will do across many
old PHP websites
this way of writing SQL queries
is actually vulnerable to SQL injections
but what that is
we will come to so
usse pehle
is there a better way to write this
can I not write this
do you guys know this syntax
akmai ye
ekko use karun
then I write
insert into users
username
email
password
values
username
comma
password
oh sorry email
that number 2
## [49:30]
email
comma
do you guys know this other syntax of
putting variables inside a string
so kya kya hata hai
naha bhi uliya mein
this is called
some I will tell me in chat
this is called what
this is called
wait wait
bula chha naho hota is ka
formatting nii hota
interpolation kya
i don't know
template literals
I think that's what it's called
this guy's right
these are called string literals
or template literals
string literals
bula chha naho hota is ka
I think you write only
string literals only
## [50:00]
I could be wrong
there's a better
name for it
anyways
long story short
yeh thoda
jyada pada jana
even though
this is trying to do the same thing
kya chha first to write all of this
and then after the bracket
add a single quote
and then put the dynamic variable
hakirat over here
johi user ne bheja user ne
then close the single quote
comma open single quote
password utha ke herehan dal do
then close the single quote
then comma
then open the next single quote
then email dal do
then close the single quote
close the bracket
toh yeh query
karto vohi rahi hai
it is trying to engineer that
insert statement
but this is a slightly better way
of doing this
because you know
thoda readable hai
kya chha
so parthe parthe single quote
dynamic variable single quote
comma
single quote
## [50:30]
dynamic variable single quote
yeh dollar
bracket syntax
makes things a little easier
string literals hi kya
think i think you guys are right
toh yeh thoda better hai to read
yaha pe bhi
logging ko ha taab
and you know
let's just replace this
with a very nice string literal
is it still vulnerable to SQL injection
it is
what is SQL injection
karte hai
but this is still bad
this is still vulnerable to SQL injection
but it works now
worked before also
works now also
but it's a little easier to read
let me run node index.js again
let me go to request.ly again
let me change the username a little
email a little
password a little
send
it says
message sign up done
and if i look
oh i didn't log the SQL query
but if i go to the database
## [51:00]
tables
users tables
hopefully i will see this
newly created user
beautiful
toh kya dhere dhere
hum ek SQL
backend bana paare hai
are we able to create a backend
that connects to an SQL table
beautiful
mongodb kar liya
in memory kar liya
file based kar liya
and now
we have each step 4
which is you know
SQL databases
what was the extra thing
you had to do here
we had to learn the SQL language
we had to create
these tables up front
but iske baad toh life
bhot easy hai na
iske baad kya vacha
sabse pahali jiz
you know it is always a good idea
to return the user their id
kya ap sign up ho gay ho
this is your id
how will i get my id from here
mongodb me kasi rapte thi
const user equal to user
model dot create
## [51:30]
user name
password etc
this is how we did it in mongodb
this is how we would return
the user their id
when they would sign up
ismein kya se time
probably yye pool dot query
hi hamei kuch return
karega response
so isko log karega
dhek liyate
kya what response
do i get back
from my SQL table
when i run this
query
this insert query
insert query
mujhe kya return kareli hai
if i run
nodeindex.js
go to requestly
send a request
and come back here
what do we get back
oh duplicate query error
so let me
change the email
and the user name
## [52:00]
send it again
and this time
kuch sas aya
server se back
server returns me
a very complex object
which has command
insert row count one
oid zero
row something something
nowhere do i see
kye jho nahi row
bani hai
uski id kya hai
i never gave the id
ya toh my id dhe dhe ta
toh baat or thi
if i give it a random id
then it's fine
i know the id
but i was hoping
kye id toh woh khudi
bana raha
but woh id vopas
nahi hai
kyu
because in SQL
insert statements
if you do want
the id to be returned
so you have to add
## [52:30]
returning id at the end
kyaar
when the insert query runs
whatever is the newly created row
whatever id it has
please mujhe lota da
now in this response
we will actually get that id
so now if i restart this
click on send
i will find
duplicate key violation
so i will change
the email a little
the username a little
send it again
and this time
the response that i get back
notice
usmeh there is a column
called rows
jiske anndar us nga
kyaar ek user bana hai
uski id hai
toh
what can i do
i can write
id equal to
response dot rows of zero
dot id
this way
## [53:00]
when a user signs up
they will also get back
kya unki database mein
kya id bagi hai
so if i restart this now
click on send
of course get a
duplicate id error
but now if i do it again
i get back
not just message signed up
but also the id
of the newly created
user beautiful
sign up endpoint ho gaya
yes very well migrated
from in the last 4 classes
in memory databases
to mongodb
to now SQL
akar yya ho gaya hai
to kya sign in
bhoot simple ho gaga
what needs to happen in sign in
user will give us
let's say their email
and password
user will give us their
email and password
what do we have to do
we have to check in the database
is there a user with that
email and password or not
so what will i do
const response equal to
await pool dot query
## [53:30]
what query will i do now
will it be an insert query
no
will it be a delete query
no
it will be a
select query
select star from users
where email equal to
ye email
which is your username and password
and password equal to
and password equal to
i don't know what the shape
of the response is going to be
so let me log response again
and let me just send you know
message
incorrect credentials
for now
for now
if i send this select query to the database
## [54:00]
what is the query
just to see what query goes to the database
console dot log
and then let me also see what response comes back
you can
let me run this
let me now hit the sign in end point
with the same credentials
that already exist in the database
with the right email and password
username extra diriya
email and password
was the only thing that was needed
notice
response dot
rows of 0 may
military entry
there is one user
that exists with that email and password
that means
what happens if i send the wrong password
then
this is the SQL query that went
## [54:30]
this is the SQL query that went
and what response did i get back
rows empty
ignore everything else
rows empty
there is no row that matched
this SQL query
but if i send the right one
what does that mean
that means
if
response dot rows of 0
or you can write something like this
const user found
equal to this thing
or you know whatever
user exists
this thing
if not user exists
then what will you send back to the user in this case
you will say
sorry incorrect credentials
so status
403
## [55:00]
incorrect credentials
but if this is not
that means this is the right credentials
what do you send back to the user in this case
you send them back a
JWT right
what logic
but you will return them a token in this case
which will be a signed JWT
let's see
does it work on now
not right now
no index.yes
send the right credentials
what does it return
it says
token something something
but if i send it the wrong credentials
what does it say
message incorrect credentials
so
do we now have a functioning
sign up endpoint
and a sign in endpoint
yes
is this
## [55:30]
the right way to write it
no
why
SQL injection
we will come to
soon enough
do we now understand
how to migrate
a node.js
full stack
full stack backend
from
MongoDB
to
Postgres
that is it
everything else was
hopefully
straightforward
the SQL queries
rather than running from there
I meant from here
very simple
how many of us know
what is SQL injection
let me do another poll
that says
do you know
what an SQL injection is
## [56:00]
can you clearly see
SQL injection
I am an end user
right
I can send whatever username
I want
I can send username
whatever I want
what if
I can send username
username
single quote
## [56:30]
actually username
harqirat
password
email
password
password
single quote
close
exclamation
delete
from users
exclamation
sorry
full stop
and
that is it
can you see
crazy
like
end user
the end user
can put
harqirat
as the username
totally fine
whatever
has the password
that they want
password
weird
password
single quote
## [57:00]
closing
grace
delete
from users
and then
you know
select
star
from
users
where
id
equal to
quote
something like this
maanlo
user
password
what will
our final
SQL query
look like
let me
copy
the SQL
query
and log it
let me
not send
the SQL
query
just yet
log
user
gives us
such a weird
looking
password
let's see
what SQL
query would
we send
## [57:30]
to the
database
please start
let me
send this
sign up request
response is not
defined
it says
message
sign up
done
the final
SQL query
looks like this
insert into
users
username
email
password
values
semicolon
delete
from users
semicolon
select
star
from users
where
id
equal to
1
and then
some
extra curly
base
returning
id
something
## [58:00]
like
this
insert
into
users
values
something
like
this
now
let me
send
this
what SQL
query
am I
sending
now
insert
into
users
this
semicolon
## [58:30]
delete
from users
semicolon
another valid
SQL query
one valid
SQL query
followed by a semicolon
followed by another valid SQL query
followed by another valid SQL query
I engineered my password in such a way
that when it concatenates
with the other query
this is what I wrote as the developer
but user
has a password
as a engineer
that it has 3 SQL queries
made finally
my backend is just sending a string
to the server
database
the string
that it is now sending
looks like this
first part is what we expected anyways
insert into users
but this was not expected
## [59:00]
user was able to inject
their own SQL
hence user was able to delete
all of our data
hence it is called an SQL
injection
because
the password
user
user
wants
they can keep a password
like this
we are not stopping them
they want to keep this
they want to keep something bad
they can keep something bad
they want
they can also keep something like this
so user
the final SQL query got engineered
into something like this
which is nothing but 3 separate SQL queries
followed by semicolon
and each main delete from users
let's see does that happen
let me uncomment this
let me run this
## [59:30]
it looks like this
wow
we have 5 users in our database
life is going good
our 2-2 application is making 100 dollars of revenue from each one of them
500 dollars in total
some new user comes to our website
signs up with this innocent looking password
and clicks the send request
what ends up happening?
sign up done to ho gaya
but
all my users got lost
why?
because the user was able to inject an SQL query
that is why
the way we have written this is bad
some user can give
one random looking password
and inject SQL in our database
delete everything from our database
## [60:00]
that is why
there is actually another
better syntax of writing SQL queries
which looks like this
I think excuse me
dollar 1, dollar 2
dollar 3
these templates are
email
username
email
something like this
now
what I am sending to the SQL database is
this is the only query you have to run
and this is variable number 1
## [60:30]
variable number 2
variable number 3
I am explicitly telling the database
user ki di hoi koi cheez mai
because user can put a password
that converts this into 3 different SQL queries
so what
this tells the database is
this is the only SQL query to run
this is variable 1
that you can put over here
variable 2 put over here
variable 3 put over here
now when this finally gets executed
at the database level
so database ko samaj jata hai
ke yaar
yeh pura ka pura ek string
samjhoonga mein
this whole is a string
this whole is a string
that I am going to put in the password field
mahi isko add karke
3 queries nahi banne do ga
## [61:00]
what does this template syntax let you do
it just tells the SQL database
ke haan
yeh query run hogi
with these 3 variables
and hence
wo injection ka party
nahi ho pa
now if the user tries to send
this weird looking password
with you know
a user name
and an email
will consent
still says message signed up
but
if you look at the database
puraana user bhi hai
aur
new user bhi a gaya
user ka password
is this
so a lot of time
a lot of times
you should look at your database
that means
## [61:30]
they are trying to do an SQL injection
in this case
the SQL injection did not happen
because
you know
which is always the only syntax
you should use
you should always use this
templated syntax
you should never use this
original syntax
this is also now SQL injectable
the way to make it better
is use this
template for a syntax
not use this
you know
what does the syntax look like
jo bhi variable hai
whatever you are getting
from the end user
whatever is not verified
which bhi ho sakta hai
can be random looking
SQL
put that as templates over here
use the templates over here
that's what
this template like
## [62:00]
syntax will let you do
so samajaya
what is an SQL injection
and how do you fix it
in the PG library
or any library
this is like
general syntax
that you can send to
SQL with templates
$1, $2, $3
that it replaces at the end
and you know
doesn't get concatenated
like it was before
beautiful
all right
cool then
I think we are good to go
we understand how to
interact with the database
how to query it
from a Node.js application
you know
hopefully guys understand this
you know
client.query
send
createable queries
queries also you can send
if you want
if you want
you can send them here
other than that
you know
select queries
read queries
update queries
so on and so forth
can be sent like this
only thing to know is
use the template syntax
## [62:30]
don't use the other syntax
now comes the
relationships and joins
wala part
relationships are pending
in MongoDB also
relationships are pending
here also
relationships are pending
in your life also
offline
I will try to fix
all three of them
other than that
I think we are good to
do nothing else
to do today
do you guys have any questions
if not we will call it
any questions from you guys
I will open chat
can you explain how
connection pooling works
in depth
there are actually
two types of connection
pooling that happen
I will talk about it
very soon
what's the use of an ORM
## [63:00]
let you basically hide
this complexity from you
they convert the BG library
into something like
Mongoose
they're like five benefits
read about it
google it
you can chat
you should do it
why can't we have
top level await
we have an async await
work together only in await
yeah you can't have
at least in note.js
a top level await like this
pool.connect
if I try to do this
it throws an error
it says await is only
valid inside
an async function
at the top level
of these modules
there are a few ways
## [63:30]
of doing this
async function
main one another
and then call the main
function
that is one way to fix it
there is another way
to fix it called
immediately invoked
functions that look
you know
something like this
this will not work
this will work
this will work
this will not work
in the band
you can have top level
weights
if you are using
an await
it needs to be
inside an async
how to define schema
## [64:00]
I guess your question is
schema design
that is a good question
which
there is a very nice
video from the school
that I will share
but basically for every
application it is different
how do you create
what tables you have
to create
what rows need to be
there
columns need to be there
so on and so forth
all right
coming back to the
important question
two ways of connection
pooling
which is
you might have
you know
I don't know
what the right answer
to this is
in terms of
you know
if you have a single
connection object
can it only handle
one request at a time
I don't think that is true
but
there are two types
## [64:30]
of connection pools
there are two types
of you know
it's an overused term
types of connection pools
one which we are
making
const pool
equal to new
you know
whatever
pool with the
connection strings
and so forth
something like
prisma accelerate
this is also called
a connection pool
only
what happens is
finally if you have
a database
somewhere right
this is your database
and this is your
node.js backend
you want to talk to it
to you know
insert data
data so on and so forth
this type of connection pool
will create multiple connections
to ensure
## [65:00]
that your data
that you know
is a different connection
through and so forth
common thing that you do
this one is an interesting
connection pool
what does it do
this is saying
if you have 4
node.js applications
if you have you know
for some reason
a lot of traffic
and hence a lot of servers
and hence a lot of database connections
you have another server
in US
serving US customers
then you have so many
connections to your
database
and Postgres
by default
you know
has a connection limit
there is some connection limit
right
there comes the second
type of a connection pool
which is you know
closer to what
Prisma Accelerate does
## [65:30]
which says
create a connection
pool
front of the database
the connection pool
job
the job of the connection pool
is
end user
when I say end user
you know
I mean your backend
your backend
connects to the connection pool
your backend
connects to the
connection pool
okie dokie
and the connection pool
maintains
you know
let's say
1 or 2
or 3
or 5
separate connections
to the database
so it lets you
cycle these 5 connections
## [66:00]
these 10 connections
across many backends
when do you see this
you mostly see this
there in nextjs
for a bunch of reasons
you know
on restart
they're like
whole different discussion
we can go into
but nextjs
you see this way
commonly why
because nextjs
locally run
restart
a single nextjs application
creates hundreds of connections
to a database
as it hot reloads
there are ways to fix that
at the nextjs level
but that is the first time
you probably might see this error
connection
limit
reached
at you know
your database
your database will start to
throw this error
this is where
a different type of a cloud
connection pool
comes into the picture
that you know
database
## [66:30]
your final database
only has 20 connections
and reuse these 20 connections
multi-plex them to
millions of connections
let's say
but those millions of connections
happen to only this
connection pool
this connection pool
maintains only 10 connections
to a database
so this is the
other type of a connection pool
all right
any other questions
oh
where care is limited
you can use text
if you want
infinite length
or whatever
there is another syntax
or another sorry
primitive called the
text primitive
length
you have to have to define
can we change the data
type of a primary column
## [67:00]
from CL to UID
not that I think of
that's an interesting
challenge
probably not
I don't know
probably not
alter
table users
change type of
primary key
in Postgres
can you do that
ah
okay
this is a different way to do it
you can do it
the way you do it is
sub-se-pehle
## [67:30]
here
what you can do is
okay what you can do is
sub-se-pehle
add a new column
you know
alter table users
add column
you know
new underscore id
type UUID
and then defaults to
new underscore
UUID
default
postgres
UUID
UUID
UUID
underscore
generate
I think I will install this
on database or something
let's see
default
## [68:00]
UUID
Postgres
UUID
generate
V4
I have a new
## [68:30]
ID table
which is you know
whatever
this one right here
which has a bunch of these
now I can just move over
the primary key
which is the query
alter table users
how
you know get the idea
how to change
primary key
of table SQL
can you change it
drop primary key
and then add primary key
okay let's try that
what happens
when you drop primary key
like during that duration
## [69:00]
what is the primary key
is what I am curious about
but most of the time
drop
oh this will be users
and this will be users
oh my bad
my solution
users
new underscore ID
drop constraint
users
this might be it
## [69:30]
but I am still curious
from here to here
what is the primary key
because every database
needs to have a primary key
right
now if you look at it
my database has
this new underscore ID field
which is the primary key
and this is no longer
the primary key
this now is the
primary key of the database
alright
more questions
is there a way to monitor
yes there
if you are running
locally in Postgres
yeah I am sure
there is some
there is some
logs you can read
I am sure there is a way
you can talk to
there might just be
an SQL query
that you can run only
to get the current
number of active connections
from database
pending file relationship
## [70:00]
oh life relationship
can you tell me
more about migrations
like should we
hard code logic
migration
yeah
that is a very good question
yes you
the only thing you can do
is maintain migration files
right
so you know
basically what Prisma does
for you
do it manually
whatever
10th april.sql
and write all your
create table
queries over here
and then if you ever
update the table
then you know
maintain that
11th april.sql
so on and so forth
for the people who don't
understand this is fine
once we reach Prisma
we will understand
what migrations are
but yes
pre-Prisma world
migrations were always
a challenge
and this is how
## [70:30]
I would do it
you know
keep maintaining
the log of all
the create table
and alter queries
alter table queries
that I've run
so that if another
developer wants to
work on it
he has all the
SQL queries
that I've run
from the beginning
to shape the schema
to shape the schema
of the database
that is the
only ugly way
to you know
unfortunately create
migrations
I'm going to be
easy
alright
we call it here
guys
thank you everyone
for joining
I will see you guys
next week
I'm going to do it
I'll do it
mostly
relationships and
foreign keys
in MongoDB
and SQL
so next week
let's build
maybe the Trello
project also
you know
some parts of it
I'll complete
so that way
next week
we can probably
start react
that would be nice
might be able to
## [71:00]
start react next week
unless you want
do a project
in the middle
I'll do a poll
we can do a project
in the middle
but we'll be here
frontend
and react
are the next two
things
and then we can
build as many
projects as you want
but if we type
script and react
those things
we'll finish them
the next two weeks
we'll go from there
not two weeks
but whatever
3-4 weeks
alright
thank you everyone
I'll see you guys
next week
bye-bye
