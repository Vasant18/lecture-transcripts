# Week 22.3 | Indexing in databases

## [00:00]
Hi everyone, and welcome to the database bits of this week.
This week was basically divided into two parts.
During the live classes, we discussed how do you horizontally and vertically scale an application.
We understood about something called capacity estimation.
We understood auto-scaling groups in AWS.
And we tried to build a few applications that scale up and down based on load or on other metrics.
What we had to skip out on was indexing, normalization, and sharding.
The ticks here mean things that I thought we'd be able to cover in the live class.
Unfortunately, we weren't able to cover indexing.
So in this video, we'll cover indexing, normalization, and sharding.
The three important system design concepts when it comes to database.
It's not just system design.
You also need them.
You also implement them.
But you don't need them for a long time.
## [00:30]
Unless you have scale.
And by scale, I mean maybe a million users.
Unless you have a certain database that's growing a lot.
Unless you have a lot of customers whose data doesn't depend on each other.
These don't come into the picture.
At some point when you're scaling, you have a fire one day randomly because your queries are really slow.
Or there is an overall high-level discussion.
We are growing our system in this specific way.
For example, a small example here is, let's say you're trying to build something like Udemy.
Where if you open Udemy, there's a lot of users.
And a lot of times, their data doesn't need to be related.
For example, by users, I mean educators.
If there are 10 different courses, all the data that's fine,
data that's for this course, is not related to any good data that's for this course,
## [01:00]
is not related to any data for this course.
So you might be able to shard.
Is sharding a good idea?
What are the queries that are running?
Are there specific queries that are extremely slow?
Why are they slow?
And is there a way to make them faster by either query optimization or by adding indexing?
These are the things that we'll try to discuss today.
It'll be highly theoretical, by which I mean, you know, not a lot of code writing slash commands.
We might be doing some SQL here.
But yeah, normalization, pretty much a bunch of, you know, theoretical discussions.
Same for sharding.
Without any further ado, let's get right into it.
These are the things that we had already discussed.
The thing that we're diving into next is how do you create indexes in Postgres?
Even before that, what are indexes?
## [01:30]
There are a slide before that?
No, there isn't.
There probably should be a slide explaining what indexes are.
But let's hit things off.
What does it say?
It says indexing in Postgres.
We have created Postgres tables many times now.
Let's see how slash if indexing helps us speed our queries.
Let's get indexing.
This is a new buzzword you've never introduced.
Yes.
Let me introduce that first.
Before that, let me maybe share a bit.
How does, how do queries run?
When, you know, let's say there's a users table and you send a query called select stars from users.
So select star from users.
If this query goes to a specific database, what happens?
There is a table in that database which has a bunch of rows.
## [02:00]
And right now this query is, it's a little too, you know, long of a query so let's make it slightly more constrained.
Select star from users where user underscore id equal to 1.
So this query should ideally just return you a single record amongst these, let's say, you know, 1 million records.
What happens when you send out this search?
There is a linear search that happens.
Which basically means you start from the top and start to look for any row where this constraint is met.
If it is ever met, you return it back to whoever asked for the query.
A lot of times Postgres does some optimizations.
It might do this, okay, this is the query that's being asked.
So let me spawn two threads.
Let me make sure I still do a full scan of the database, but I do it, you know, on two different cores of the machine.
## [02:30]
So that, you know, we're able to speed up the process by two times.
Which means this specific row will look for the first, for a record like this in the first half of the database.
And this specific core slash worker will look for a record in the second half.
So SQL already, or Postgres in this case, already does a bunch of these optimizations.
The question is, what can you do as a developer?
If you know that queries are being slow, how can you make these queries faster?
With data that you're providing Postgres with.
Postgres already does a bunch of optimizations.
What can you do on top of it to make your queries faster?
## [03:00]
Indexing is one such thing.
Before we get into indexing, let's maybe try to see how long does it take for a query to run.
Let's try to create a dummy database.
Let's push a bunch of data inside.
And let's try to run some queries.
See how long does it take for a query to run.
Do multiple workers get spawned from time to time?
Or is there a single worker that's getting spawned?
So to kick things off, start a Postgres table locally, which is this step right here.
We've done this many times.
You should start it using Docker.
You can also start it otherwise.
But Docker is the easiest way to start a Postgres table locally.
So let me open a terminal on the right.
Let me open the slides on the left.
And let me run the, before I run the first command, let me just see if I have Docker running locally.
And it seems like I don't.
So let me start Docker locally.
## [03:30]
There we go.
Now let me run the command Docker ps.
And I have no containers running locally right now.
So what is the command that I can run?
Docker run with the port mapping 5432-e, an environment variable, which in our case is
Postgres underscore password equal to my secret pass.
You can send whatever you want.
Doesn't matter.
Whatever you want to, you know, have the password of your Postgres database.
Followed by dash d, which means run it in the background.
And then Postgres, if I run this command, if I run this command, it'll start a Docker container.
It happened very quickly for me because I already have the Postgres image locally.
## [04:00]
For you, it might take a longer time.
If you don't understand any of this, you should go back to the Docker classes.
Docker ps shows me I have a single container currently running on my machine.
And this is the ID of the container.
What I've done in this step, I have just started a Postgres database locally.
So I can create tables, put some dummy data inside, query the data, and figure out how long
does it take for a query to run.
Next step is running some bash commands on this specific container.
The thing is, I don't know if you guys remember, we discussed something called psql a while
back, which, you know, lets you run commands like these on a database.
## [04:30]
You can also use Node.js if this is the, sorry about that, if this is the database that we
have just created.
And now we have to run a few queries on it.
We have to tell it, hey, create a new table or select star from something.
You can do this from multiple clients.
There is no single way for you to, you know, send queries to a Postgres database.
But one of the ways is something called psql, which is a command line interface, a CLI that
lets you send SQL commands to a database.
How can you start psql locally?
You can either install psql just like I have it.
If I run psql, it says either connecting to socket because I haven't given it the credentials
## [05:00]
of my database.
But you most probably might not have psql locally.
So what you can do is you can go inside the container by running this command, docker exec
dash it, the container id slash bin slash bash.
If you remember from the docker classes, this specific command lets you run bash commands
on the docker container.
And thankfully, whenever you start a Postgres docker container, it also has psql installed
inside the container so that you don't have to install psql on your mac machine.
So even if you don't have psql, what can you do?
You can go inside your docker container by running this command, docker exec interactively,
## [05:30]
the container id followed by slash bin slash bash.
The container id will be different for you and different for me.
What is it for me?
It is this thing right here, 0578, so let me copy it.
And then let me run the command, docker exec dash it, container id slash bin slash bash.
If I run this command, as you can see, this prefix changed from this tilde to this thing right
here, which means I can now run commands inside my docker container.
Making sure the mic was right, thankfully it was.
If I press ls here, it shows me all the contents inside my container.
If I type psql here, it says connection failed.
## [06:00]
The command to run is psql dash u postgres.
If you run this command, then you'll be able to reach the psql shell through which you can
send queries.
Through which you can, this is your CLI.
psql is now your command line interface and you can send SQL queries to the database you
have just started.
So I have a database and now I can send SQL queries to it.
What is the first one to send?
Let's create some dummy users, some dummy tables, which in which you will eventually put some
dummy data as well.
What are the tables?
There's a users table, very standard in most applications.
You have users who sign up and hence you can create a users table.
Let me copy this and paste it here.
## [06:30]
As you can see, it says create table.
If I press the command slash dt semicolon, it will show me.
I have a single table right now called users.
Can I create another one?
Yes.
Let me copy this and create another table called posts.
So if I now look at it, I have two tables, posts and users.
Now let's put some dummy data inside.
Let's put a bunch of users, put a bunch of posts.
Why?
Because we have to make sure we're able to run a bunch of queries and figure out how long
did it take for a query to run.
If we have no data there, then we won't be able to learn much when it comes to indexing
or sharding.
Hence, we need to put some dummy data.
## [07:00]
This is a long command that sort of, you know, iterates over a bunch of users.
Maybe before that, I hope the schema is clear.
You know, every user has user ID, email, password and name.
So it has four fields.
User ID is the primary key.
It goes up by one.
So it's serial in nature.
Email, which is a variable character with a maximum length of 255.
It is unique and it is not null.
Every user needs to have at least an email, password and then finally name.
Similarly, there's a post table.
So this is an app similar to the medium app we have discussed many times by now.
You have a post table where there's a post ID, user ID, title, description and image.
And it has a foreign key, user ID, which references, which means this thing references the table here.
It also has a foreign key constraint.
## [07:30]
All things we've already discussed when we discussed post class.
Insert some dummy data is something new.
Frankly, I did not know how to do this.
I also Googled and figured out.
So you can always run a for loop.
So for I in one to five, insert users.
So we're inserting five users in our database.
Let me make this one screen.
We're inserting five users in our database.
And for every iteration, for every user, we run another loop to put in 500,000 records in the post table.
So every user has 500,000 posts.
That is the double for loop that we're running.
Insert a user and insert 500,000 posts for that specific user.
If I run this command, it will pretty much seed my table with some dummy data.
## [08:00]
If I take this over here, paste it here.
As you can see, it's taking a long time because it's a lot of records to put.
But once this does succeed, it will put five users.
And for every user, it will put 500,000 posts in the post table.
Pretty random data in there.
We'll explore the data very soon.
But even if you don't understand this script, it's fine.
You rarely, if at all, ever use it.
You should understand what it does though, which is seed your table with a lot of data.
If I now run the command, select star from users, you will see I have five users.
User one, user two, user three, user four, user five.
And if I run select star from posts, you will see it takes a long time.
## [08:30]
So let's put, oh God, I selected everything in a very big table.
So yeah, this is just, there you go.
Interrupted.
That's good.
Let's do a select star from posts, limit five, which means just give me the five, top five posts.
Don't give me everything and that's slightly faster than, you know, querying the whole table because it has 2.5 million records now.
Running a query to get all the posts of a user and then log what time it took.
This is something new.
This explain analyze followed by select star from posts where user ID equal to one, limit five is something new.
I already have a query that says select star from post limit five, but I don't know how long it took for the query to run.
I don't have any stats around it.
## [09:00]
And thankfully in Postgres, you can type explain analyze and as the name suggests, it lets you analyze how long did this query took to run.
And what does it say?
It says the execution time was 0.021 milliseconds.
So extremely low as you can see.
And the reason for that is, you know, this isn't a lot of data to query through.
Like now we're only getting back five records.
If you look at the count that I have in this table though, from you post, it'll probably be 2.5 million.
And if you look at the explain analyze again, it says I had to scan through 2.5 million views, rows, to be able to reach this specific answer.
## [09:30]
Which means there was a sequential scan that happened on posts.
We haven't done any optimization yet.
This is a sequential scan, which basically means what it means.
We have, we went through the table from top to bottom.
We did not even have any workers because there should be a log here that says, you know, the two workers was one out.
So pretty much means there's a linear search done on a single core.
And the execution time is, you know, 0.028 milliseconds, which is not too bad.
We should probably put in some more data, if I'm being honest, because this isn't a lot of, like, this isn't too long of a query for us to put an index on.
um so let's do that if i'm honest let's what let's increase uh actually the query is wrong that's
my probably why the query is so fast sorry yeah i'm getting the top five records i'm not getting
## [10:00]
the top five records for a single user so what happens when i run this query is it tries to go
through the table and you know one two three four five finds the five rows and returns it
if i change the query to be this though give me all the users where user underscore id is
to then as you can see the execution time blew up it is 47 milliseconds now might not seem like a lot
but compare it to what we had before before it said 0.021 milliseconds now it says 47 milliseconds
that's like a thousand times more or something like that so now comes when you start to search
through a table i don't need the first five rows i need the rules that follow these constraints where
## [10:30]
user id equal to 2 is when you know um sql becomes slow as it should it might go from the top it cannot
find any user for the first half a million rows then goes again cannot find any user then finally
finds it so it had to go through so many records to finally reach what you want versus when we just
asked it give me five records it just took the top five records and returned it to you if you run this
again as you can see it still says sequential scan on posts which means you know we're still going
through everything from top to bottom earlier we were able to find five very quickly now it took us
a long time um if the time is slowly going down 0.130 milliseconds because you're repeating the query
but if i make this something else you write equal to five it still says 88 milliseconds so you know
## [11:00]
the time is still a lot how do you make this faster this is the crux of indexing most of the times
when you're querying a table you're creating it on some constraints kr give me all the posts
for some user you're also you know limiting your records rarely do you ask database give me a million records most of the
times you'll ask can i get five records or can i get 10 max and you know you'll have some sort of
what's called pagination on your website pagination means there are pages so when a person comes to your
website they will see a bunch of data here and then you know they'll see a previous button here
previous page and then a next button here called the next page so at a time we expect users to only
## [11:30]
ask for you know 10 records so let's say there are 10 records here so the query sort of looks something
like this where we limit the amount of things we want from database we don't want everything for a user
question is how can you make this search faster how can you ensure okay when you're asking the database for some data
and you have certain constraints how can you tell the database i will be having these constraints
these queries please somehow make it faster cache the data put the data somewhere else maintain some
data structure but i'm up front telling you okay i'm going to send you queries that look like this
where i will ask you okay give me the users where user id is something please make sure you optimize
## [12:00]
this query and return me this in much less than you know whatever it's again less now but let me change
this to four or three then you see it's 82 milliseconds again how can i make this lesser by telling the database
upfront something what is this something i can tell the database and the answer is indexes focus on the
execution time it was really high let's add an index to a user id but before we add an index we need to
understand what exactly is an index and how does it make the queries faster let's understand that next
all right maybe before we proceed to understand how indexing works let's try to run this way let's see
does it improve the time it takes for the query to run this isn't too hard of a line to understand it says
## [12:30]
create index this is the name of my index i've called it idx underscore user underscore id on the table
posts with the user id being the field that we index on where does this user id come from it comes
from the fact that when we're querying our constraint is on user id if we would have constraint on other
things then this specific thing would have been something else but what is this query trying to tell
the database it's trying to tell the database okay i'm trying to i will query you a lot based on
constraint on user id so please index yourself on this constraint now what does indexing mean we'll come
## [13:00]
to very soon but before that let's try to first what was the time that i took for a query to run let
me change this to user id equal to two i've already done that so it's sort of cache let's make it one
90 milliseconds what's the time 90 milliseconds let me exit out of this and go back in so that you
know it still remains like a lot of time now the execution time is really low for all let's put
random user id there you go 64 milliseconds returned nose because there is no user with id 9 but that's
fine let me try to use id 11 same thing 65 milliseconds let me try with user id 12 same thing
execution time 63 milliseconds very expensive operation but let's try to run this line of code
## [13:30]
it says create index which means the index has been created now let's try the same thing again let's
try user id equal to 13 and let's see how much how how long does it take for this query to run and as
you can see it says 0.059 milliseconds that seems like a stark difference is there some caching happening
let's change this id no without any caching irrespective of what query you are sending the time is
extremely low what happened what did this one line of code do to take the execution time for a query in a
very big database down from 63 milliseconds to just 0.045 milliseconds that's a very big difference
like a thousand times faster why and the answer is indexing let's see what that means when you create
## [14:00]
an index on a field for example we have created an index on the posts table on the field user id a new
data structure usually a bt but you can change this data structure is created that stores the mapping from
the index column to the location of the record in the original table let's understand what that means what is
the index column what is the b plus b what is the location of the record in the original table what is
the current problem in our current approach if we don't have an index what is the problem the problem
is we do a full scan which means if i ask it for something starts from the top goes through all the
2.5 million records that are there and then eventually takes you know 65 milliseconds to figure
## [14:30]
out okay is there any data that matches these constraints but what if i told the database hey all
the users with id5 are actually present here so please start your search from here or please do whatever
you're trying to do on here here here here and here what if i somehow have cached this someplace else
in the index that's sort of how indexes work whenever you run this query which i ran over
here a while back the query was create index idx user id on posts user id something new was created
## [15:00]
a data what is the data structure something that stores data right that's what a data structure is
if an array is a data structure and objects are data structures and similarly another data
structure is created what is the data structure changes based on your requirements usually
but that data does something special let's see what that is let's look at this diagram here this is the
full search you have zero indexes but this is what happens when you create an index a new data
structure is created and it has your index column what did we index on we indexed on the user id so it
stores your index column on one side and the location of this record on the other side okay what does
## [15:30]
location mean assume location is you know the actual memory address or you know actual storage may
it's present on this byte let's say you know all this data is present in a file called you know a.txt
assume okay you know all the rows are present in such a file called a.txt user 1 user 2 user 3 user
4 so on and so forth or you know post 1 in this case actually post 1 has title has description
whatever and then post 2 has another title has another description post 3 so on and so forth let's
say these are all stored like this in a file that's not how postgres stores data postgres stores data
## [16:00]
a different way but let's assume it's just present in a file like this then this mapping
stores here user id 1's post is present over here user id 1's post is present over here so on and so
forth all the posts of user id let's say user id had you know uh user id 1 had five posts then there
would be five rows here for id 1 id 1 id 1 id 1 and the location of those posts maybe a better example
to give is let me copy this specific thing right here on the left and let me add a new row here
called six with user id is again one the user id one made another post user one post let's the
## [16:30]
description is also hello so i've added a sixth row here then what would the index look like the
index would look something like this user underscore id and then location what is the location of the
post for user id 1 it is you know it will be something over here what that thing is depends on
how postgres stores data as i said it could just be you know the line number here post 1 is present on
line number one but actually it's something else it's pages and offsets which is how postgres stores data
but we're not going there just yet or maybe at all during this class second sixth actually it'll not be
## [17:00]
second one then you know i'll share what this is so you know just keep it random over here keep you
know something random right and then two which has something and three which has something four
this says okay this is an index on the post table with the user underscore id as the field we're
indexing on and we have a sorted list i repeat this list is sorted one one two three four five even
though user id one had the first post here in the second post at the end as you can see the thing
on the right first one this thing right here points to this record the first one and the second one
## [17:30]
what do you think it points to it points to the last record right here and then two of course points
here three points here four points here five points here my point is this thing is sorted the whole
point of this is okay i will store everything sorted based on the constraints of the index so if user id is
what we're asking a lot of questions on i have this sorted list of user id's here user id one has one
posts at this location has one post on this location user id 2 has one post on this location user id 3
has one post on this location if the user 3 adds another post i will add it over here i will not
add it to the end of the index i will add it over here this way i have a sorted list of the person with
## [18:00]
user id 1 these are your location of posts person with user id 2 these are your location of posts for
person with user id 3 this is your location of the post so on and so forth why is this good
this is good because now if i ask you hey give me all the posts of user with id 3 what can you do
you can binary search here first you will not do a full scan you will not start from the top
catcher is this the row no is this the row no is this the row yes so you're trying to do a full scan
what if i give you the id as 5 then you have to go from the top and then eventually reach the last
row you know second last row so that's order of n versus now if i give you here give me the posts
of a user with id 5 what will you do you'll be like okay id is 5 let me go to the index
## [18:30]
let me go to the middle of the index is 5 greater than 2 yes it is then it means it lies in this
half then you'll be like is 5 greater than 4 yes it is then you'll be like it'll lie in this half
and you'll finally reach the right row catcher 5 exists over here and the pointer to this points to
this location right here so in order of log of n if you've done binding search this is straightforward
but if you haven't you first have to understand what binary searches but that is what we're taking
a benefit of over here we're saying whenever the user says select star from users where id is equal
to 5 what does the user say select star from users where id equal to 5 when the user sends you this
## [19:00]
query rather than going to the table directly you first go to the index you binary search on the
index you find okay what is the first record for id 5 and when you reach there is when you in order one
can directly reach the pointer to the row you don't have to go from the top and you know do a linear
search that is one way to create an index this isn't the popular one the thing on the right usually
isn't a list that's sorted it's a btree which out of scope for this video but very not very common
data structure very late advanced data structure concept called btree which pretty much does tries
to do the same thing it tries to in order of log of n tries to return you a row basically a row
## [19:30]
containing you know a pointer to another record in the original table this is the original table you're
trying to search the index the goal of the indexes here in order of login or in some order that's
less than order of n try to return me the address of the row so that i can directly reach the row
rather than doing a full search on the details that is how the query became faster now if you
did not understand this it's mostly fine i never understood this and i just did it in college once
and then forgot about it all in universe indexes make your query faster there are some very
advanced use cases where you know you have to understand what are indexes and optimize them but
most 99.9 percent of times you have to create an index forget about it when you're creating the
## [20:00]
application when you're writing the code of your application you just have to make sure you find out
these constraints you find out here all the queries that we're doing all the queries that we're doing
here these are the constraints we are calling again and again so i need to create an index by running
this command what you don't have to worry about is this is how under the hood the queries are getting
done and you know there is a new data structure that's been created that's making this query faster
for a long time sometimes as i said you have to understand this and choose you know a different
data structure based on the current use case but most of the times beauty just works and you know
is fairly uh will cover most of the use cases uh that you'll encounter in a full stack application
## [20:30]
alrighty let's see what did we do let's do a quick recap um we said we're introducing indexing in
postgres so we started in a postgres database locally we connected to it and we opened a psql shell
there we created two tables inside and then we ran a query to put a lot of data in there a lot of
users and a lot of posts then we tried to run a query to get all the posts of a user and log the time
it took for that given a user there are 2.5 million records which is why this was taking a really long
time the execution time was almost 63 seconds 63 milliseconds then we created an index and ran the
## [21:00]
same query and the execution time went down to 0.01 milliseconds something like that it became
significantly faster how because we avoided a full search a full scan and we created an index which
did something like this along with your original table created another data structure which in this
case you know created another database as you created another database but this sorry created another
table this isn't a table so don't see this out loud created another table assume it created another table
that you can binary search on that is sorted already from top to bottom and whenever a query comes to
you select star from posts where user id equal to 5 you binary search on this column and eventually
## [21:30]
reach this section right here the question you should have at this point is how is insertion log of
n if i say i'm going to insert another post here for user id 2 how will you put it here in log of n
if you try to put it here all the rows will move behind so insertion might be order of n
and the answer is yes that is why you use a b3 where both insertion and query are log of n
which tells you what it tells you okay if you do add if you do add an index there is an overhead
if you do add an index you are not just inserting your row you are not just doing
## [22:00]
this insert you're also inserting something extra here so your right will become slower ip
your right will become slower slightly you don't worry about that that's not a problem because
number one most applications are read heavy number two right is becoming heavy by little bit it took
0.01 milliseconds here it'll take extra 0.01 milliseconds it's fine read becomes extremely
slow if you don't have an index which is why there is an overhead you have to put things two places
whenever insertion happens now when you have an index but that is fine because the reads are what you
optimize for because most applications are read heavy if you go to ab.netx.com most people are asking for
## [22:30]
the content whenever you log in the content that you see most people are asking give me the content and
rarely does a new video get added right once every twice every week twice every week which is why you
optimize for reads and not for writes and even if the writes are a little bit more expensive it is
fine as long as the reads become significantly faster the data pointer in case of postgres is
something called the page and the offset at which this record can be found so you know i just put
random numbers here on the right locations but when you actually store this in postgres the thing
that's stored here in case of postgres is something on the page and the offset for which you have to
understand how actually postgres stores data under the hood which feel free to uh but you know not
really needed at all or for a really long time think of an index as the appendix of a book and the
## [23:00]
location as the page plus offset of where this data can be found i don't know how many of you have
seen appendixes of book or if you read books i don't so you know i have to google this but appendix of a
book basically you know looks something like this
you know if you've seen it okay what's this no no it's not exactly contents uh but yeah feel
free to look at this thanks can be found on page 13
## [23:30]
and hello can be found on page 15 and this thing can be found on page so you're reverse searching
here given i have this word where all can i find it that's what we're doing here right okay given the
point where all can i find it directly tell me please i don't want to search if i give you a
book without an appendix you will have to go through the book completely from the top you will have to
do a full scan on the book to find hello in the book but if i give you an index where i clearly tell
you here's a hello is present here then you can go to the index quickly look at the word hello find the
## [24:00]
pointer get a very present directly go to that page that is what indexes do under the hood so very you know
if you think of it from first principles it's very easy to understand what is the goal of an appendix
and similar is the goal of an index
in postgres with that let's move to slightly extra something called complex indexes which shouldn't
be too difficult to understand if you understood indexes the thing is not every time your queries
would be you know as simple okay select star from post values id equal to something a lot of times
## [24:30]
they look like this select star from posts where title equal to some title and
description let's say that was a field here equal to something it will have two things to search on
together not one thing i need to put single quotes everywhere something like this this suffers from
the same problem if you try to do this vertical something and description equal to something and
you know limit 100 explain analyze you will see it took 83 milliseconds for the query to run even
## [25:00]
though we have an index on the user id we are not searching based on user id anymore we are not
searching based on user id we are searching based on title and description which means what it means
the index that we had won't work anymore we have to create a fresh index the more the type of queries
you have by type i mean you know this one looks for title and description another one for user id
the more these types of queries you have the more type of indexes you have to create each query
will have its own index based on the constraints on which you're searching
## [25:30]
so for this one how can i make this specific query faster and the answer is simple
rather than creating an index on just user id i'm saying create index i have given the index a name
on posts on two fields i'm creating a compound index a complex index what's the right word complex a
complex index i'm saying here both description and title are what are needed in this specific query
so create an index on both of them take some time we will wait there we go and now if i run the same
## [26:00]
query and let's say change your description to something random title to something random now it took 0.06
milliseconds so always look at your query constraints and then create an index for it under the hood same thing is
happening you know rather than having user id here we are now be having your title and then second thing
will be description and then location and then you know for all the titles and descriptions that exist
here for example hi there and hello we'll have the location here so the location of hi there hello title
description is this and then the location of whatever you know user one post and then whatever the
description is over here hello is over here again it'll be sorted which means you first have five rows of
## [26:30]
hi there hello hi there hello hi there hello hi there hello and then one row of user one post and
hello it'll be sorted the sorting isn't too difficult right even if you have two fields it still means
you sort based on let's say you know the combined word okay hi there hello is the first word user one
post hello is the second word sort them based on your alphabetical sorting so hi there h comes before
you and hence this is the first row and you will have five such rows because we have five such columns
here with the same right line description and then the last row would be this so you will have
first you'll have five such rows and then the last row will be this this is how the index would be
## [27:00]
created on title description earlier we saw the index on user id how will this point this will point to
this row and this will point pretty much linear because in this case we got lucky and you know the
data on the left is also sorted already but you cannot assume that this last row might have been
inserted here way up here so the thing on the right is sorted thing on the left doesn't necessarily
have to be sorted what did we learn we can also create complex indexes we have to create complex
indexes if we have complex queries like these and make sure these queries where multiple constraints are
present also become faster that is what a complex index is lastly we have one more thing to discuss
## [27:30]
in indexing which is okay you shared how to do this in postgres can you share how to do this
in prisma and the answer is fairly straightforward prisma of course provides your construct to do
this you have your schema.prisma file where you've been putting your models until now
is where you can put a line like this okay i want to create an index on the field user id so
that every post of the user is indexed on user id and that is all you have to do this will
under the hood create that sql query if i sort of take this and put this in a prisma.schema file
locally the final sql that you see you will see and create index query over there because
prisma will create that query under the hood let's look at a few projects or just daily code here
## [28:00]
where i think a few places we should have indexes but we don't for example this is a model called
submissions if you don't know we're adding you know lead code like problems here to projects
or indexes.com and whenever you have such problems you see the user submissions this is that model it
stores the user's submissions and we query the users from time to time hey how many what were
my last five submissions on this problem statement what just like lead code right if i go to
lead code.com um and you know go to open a problem statement i will see all of my submissions here
on the left for a specific problem let's see if i'm logged in already i am so if i go to problems if i
open a specific problem
## [28:30]
there's a submissions section here which shows me all the submissions i made wow i saw this in 2019
this query we will also need and what do you think the constraints on the query should be for the
index what is this query it looks something like this right select star from submissions
submissions where user_id equal to something and problem_id equal to something where you know the
problem_id here is compare version numbers and user_id is my user_id so this select star from
submissions where user_id equal to something what do you think the index should be that we don't have
## [29:00]
right now on daily code but we should add what should be the index that we add to this submissions
model the answer is we should do an index on user_id and the problem statement we should have an index
on problem statement id and user_id because we will have a query that will ask the database for this
we don't have it right now and that is fine you see this problem way down the line when
you know you have a lot of users where they are either spamming your database and you have to have
a lot of spam data in your database which is when you see a billion rows or if you have a real
company that you know has scaled to so many users for example equal is a good example they
will have probably millions of users each submitting thousands of submissions so that's like a
billion records right there they do need an index on this query we don't right now but doesn't
## [29:30]
mean you don't over prepare from the beginning you know add an index here so there is one thing
you want to try try adding an index here if you really want to see if i mean this is pretty straightforward
right so don't add it don't create that PR we will eventually when we need to but you know try to maybe put
some dummy data here see in the ui does is this query slow when i open the you know whatever when
you set this project up and you open a problem statement there and you try to do a submission
and then fill the submission statement with a lot of dummy data and then try to look at the submission
and see how this query is really slow on the front end and then add an index and see how quickly it
comes back from the database so decent exercise to do or again like take it as an official assignment at
this point to number one what do you have to do set up daily code locally number two add a problem
## [30:00]
statement in there leave code like number three make some submissions number four put some dummy data
in there and then number five try to query from front end see it is so slow and then lastly try to query
add an index and then try to query from um fe again and see the query time go down cool this is an
## [30:30]
assignment that you should try out locally this will teach you not just sql but the important
things what we're learning is like writing an index even if you don't understand it someone will say
create an index whenever you join a company or now you understand it you know how and when to create
an index on you know that day when the query becomes so that's usually how indexes are shoved into a
company rarely do you you know from the beginning over prepare on indexes it's a good idea to do but you
know people are moving fast so you don't really look at it you create your schema
uh your prisma schema and you just you know forget about it um so you know that's the easy bit
anyone can put a line of code here the difficult bit is doing all of this simulating it locally
because you can't just put an index here and create a pull request what if it doesn't do what it says
## [31:00]
it does how do you know it has actually fixed the issue this is the difficult bit it is a one line
issue it should take two minutes but it takes an hour because this you learn a lot because of this so
please set it up locally do all these steps and then move from there with that indexes are done next up
in the next video we'll understand normalization if you've gone through a dbms class you've probably
learned more there than here if you haven't gone through a dbms class then should teach you a lot
of things although this is highly first principles which means you know even if you don't understand
normalization you should be able to understand that this is what it does and you know this is
why you need to understand it and this is how you create tables for an sql database let's understand
understand organization next.
