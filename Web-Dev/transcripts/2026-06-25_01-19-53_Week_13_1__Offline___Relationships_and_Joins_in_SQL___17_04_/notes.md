# Week 13.1 (Offline): Relationships and Joins in SQL | 17/04/2026

## [00:00]
relationships in both SQL and NoSQL databases specifically, Postgres and MongoDB. This is a
topic we haven't covered until this point. This is a topic that if you really think about it,
you don't really need. We'll see very soon why. But it is good to know and implement in all of
your codebases. I repeat, even though you don't need this, it is good to have this. Before what
this is, we need to understand what exactly are relationships. So let's start with a very simple
example of a to-do application. A to-do application we've built many times until now. We've built
more complex applications like Trello as well. In both of them, there have been some relationships
## [00:30]
in the databases that we've sort of, you know, not really called relationships, but they are
relationships. For example, in a to-do application, what would the user's table look like? It would
look something like this. It'll have an ID, a username, a password. You know, you can make this
more complicated with the first name, last name, things like these. But Muta, Muta, one, Kirat,
and then password, you know, something like this. And then two, Raman, and then password, something
like this, so on and so forth. What else does a to-do application have at the database level? There is
a to-do database. There is a to-do database that looks something like this.
An ID for the to-do, a title for the to-do, a description for the to-do, whether or not the to-do
## [01:00]
is done, and a user ID. Okay, which user does this to-do belong to? Something like this.
ID 1, title, you know, gym, description, go to gym, done, false, and user ID, 1. Food, eat food,
done, false, and then user ID, let's say, 1 again. That means this user ID 1 has two to-dos right
now. This is, this to-do belongs to user ID 1. This other to-do also sort of belongs to
user ID 1. What do I mean when I say belong? I simply mean, that this user ID field over
## [01:30]
here is pointing to, one second, hold on, this user ID field over here is pointing to user
User 1 in the users table.
## [02:00]
Does this look like a relationship?
User ID 1 represents this row over here.
That is what are called relationships.
A lot of times tables are related with each other.
And that connection is what is known as a relationship.
Now, you might argue that this is also a good schema, right?
## [02:30]
What if we have a single database called users and to-dos?
Let's not create two tables, let's just have one combined table that looks like this.
Hopefully, it's very obvious what the complications would be.
But let's say we combine these tables.
Let's say we only have one table.
Users and to-dos.
And let me call this to-do ID.
Something like this.
And then you don't need a users ID field.
But also, then the second user is also called Kirath.
Kirath, user ID 1.
Password 1 to 3 random.
And then this is the second to-do for Kirath.
## [03:00]
And then I could have a third row for Raman and his to-dos.
And fourth row for Raman and then his to-do.
Fifth row for Raman and his to-dos.
So on and so forth.
And you already see the problems in here.
If we start to merge the tables.
If we start to merge the tables.
For whatever reason.
From first principles, we might just reach there.
Then you can already see the problems.
If the user ever changes their password from the front end.
We will have to make that change in two different places.
It already feels very ugly.
Compared to this other architecture of separate tables.
So generally, it is a good idea to de-normalize your tables as much as possible.
Even if from first principles you reached here.
There are some, you know, rules that you can apply.
## [03:30]
To eventually reach this sort of a table structure.
These rules are called normalization rules.
Something we will discuss eventually.
Which you know, are used at the database level.
If your first principle syncing isn't great.
If your first principle syncing isn't great.
To-do should be a separate table.
Users should be a separate table.
Then there are other ways to reach this.
By using the rules of normalization.
But when you create something like this.
Then you can clearly see that there is a.
What's called a one-to-many relationship between both of these tables.
One user can have many to-do's.
Every to-do belongs to a single user.
I repeat.
One user can have many to-do's.
Every to-do belongs to a single user.
That is what is called as a one-to-many relationship.
## [04:00]
A one-to-many relationship is.
Another example of this can be.
When we were doing the Trello website.
In Trello, we had a users table.
We had an organizations table if you remember.
We had a Trello boards table.
And then we had an issues table.
Do you remember this?
Now a user table had.
You know.
Id.
Username.
Password.
Organization table had.
Id.
## [04:30]
Thank you.
## [05:00]
Org name, let's say just name, and then admin, and then had the concept of members.
## [05:30]
In case of NoSQL, members was just an array.
But in case of SQL, members will actually be another table that looks like this.
Members.
This is me denormalizing the organization's table.
In NoSQL show, you can have members directly over here.
So your entry could be something like this.
Org1, 100x devs, 100x, let's say admin with user ID 1, and then members can be user ID 2 and 3, something like this.
## [06:00]
And here I can add 1, Harkeerath, 123, 1232, Raman, whatever password he has, 3, Samir, and you know, some password like this.
So, in this case, there is one organization whose admin is Harkeerath, members are Aramal and Samir.
This makes sense in a NoSQL database.
In SQL, you generally avoid composite types like this.
This is also another rule of normalization.
Even though you can store arrays and objects like this, you denormalize the table into something like this.
## [06:30]
Members actually, it's very complicated.
Let's just assume there is no point of members functionality.
Let's add a members table over here.
What would the members table store?
It will store, okay, an ID which is the primary key, and then a user ID, konsa user, and then an org ID, konsa org ka part hai.
In our case, user ID 2 is part of org ID 1, user ID 3 is part of org ID 1.
The equivalent, joh bhi nahi dikhara tha hai, no SQL, in SQL would look something like this.
User ID 2 is part of org ID 1, so Raman is part of 100x, user ID 3 is part of org ID 1, so Samir is part of 100x.
Then comes the board stable, board stable me kya hota hai, ID, you know, name of a board, you know, title of a board.
## [07:00]
And then, org ID, konsa org koe board belong kata hai.
So, something like, you know, board 1 could be front end, and then org ID can be 1, and then board 2 can be back end, org ID can be 1, 3 can be DevOps, org ID can be 1.
And then finally, issues, ID of an issue, title of an issue, description of an issue, and then board ID, konsa a board ko belong kata hai.
This is the, what's called schema design or database design of the Trello application.
In the original Trello application, we had only done users and organizations, is kya aage haam gai hi nahi hai.
When we go beyond this, this is what the actual database schema would look like.
## [07:30]
User ID 1, issue could be, you know, fix button, some front end issue.
And then description could be something similar, or, you know, probably a little more verbose.
Then board ID 1, board ID 1 mein ek issue hai, which is fix a button.
And then, in board ID 3, there could be, you know, fix deployment, something like this.
Because it's a DevOps issue, so on and so forth.
That is how the schema would look like for Trello, eventually, when we have users, organizations, organizations have members, every organization has a board, or many boards, every board has one or many issues.
Now, given we learned about relationships yahaan pe, can you guys guess, ke yahaan pe kaisa kaisa relationships exist kar rahe hai hai?
## [08:00]
What kind of relationships are existing in this database?
Ek user,
can be part of many organizations,
and organizations can have many members.
To ek to hume many to many relationship dikh raha hai,
between users and organizations.
Specific table of user ke members and organizations.
Ek organizations ke bhoot saare members ho sakti hai.
Ek user can be member of multiple organizations.
First time we are seeing a many to many relationship.
## [08:30]
An org will have one admin.
A single user can be part of, or admin of multiple orgs.
Kia mein 100x ka, and you know, let's say Google.
Donohon ka admin ho sakti hai, ho sakti hai, if I work at Google.
Then, a single organization can have multiple admins.
Sorry, a single organization can have only a single admin.
But a single person can be admin of more than one organization.
So we can see another one to many relationship.
One to many.
Ek user, many organizations ka admin hai.
Ek organization ka, ek hi admin ho ka.
Many, one.
What other relationships exist?
Ek many to many dik ghiya.
Users or members ka.
Members or organizations ka mootan mootan.
Ek one to many dik ghiya, users or organizations ka.
Basically, akar dekha jahe toho, is or is table ke bich mein, there are actually two relationships.
## [09:00]
The easier to understand relationship is the one to many relationship.
Ke ek user can be admin of multiple orgs.
Ek org will have one admin.
That is the first one to many relationship between these two.
The second is a many to many relationship between both of them.
Which is actually facilitated by the members table.
Ye members table is what is called a mapping table for the many to many relationship between these two.
Ye phoda sa daada complicated hai, because do tables ke bich mein hai, do relationships hai.
Ek based on the admin id.
## [09:30]
And ek based on this third table called the members table.
So, many to many ko ham thoda aise bhi represent kar saate hai.
Because, this many to many relationship is actually facilitated by the members mapping table.
Jab bhi ek many to many relationship banta hai, whenever a many to many relationship is created, a third table needs to be created, barring the first two.
In ke bich mein yo one to many relationship hai, wo sirve in dohno two tables se banch jae ga.
The one to many relationship between these two, can be made using just these two tables.
But, as soon as you reach a many to many relationship, that is where, you have to introduce a third table.
In this case, that is the members mapping table.
## [10:00]
Isma stod hai, ki user id 2, org id 1 ka bhi paat hai, user id 3, org id 2 ka paat hai.
User id 2 man lo, org id 2 ka bhi paat hai.
Now, user id 2 is part of two organizations, org id 1 has two members.
Toh, org can have multiple members, user can be member of multiple orgs.
That is why this is a many to many relationship.
Technically, the many to many relationship is between users and organizations.
But, it is facilitated through a third table.
Ye third table hi toh, store kar ra hai, user id 2, part of org id 1, user id 3, part of org id 1, user id 2, part of org id 2, so on and so forth.
So, that is what a many to many relationship in here is.
## [10:30]
I know it's very hard to digest, because many to many relationships are hard.
But, you'll see them in many places.
For example, you know, in GitHub, when you add collaborators, a single repo can have multiple collaborators, a single collaborator can be part of multiple repos.
And, there are much more examples of many to many relationships that we'll see over time.
So, abhi tak, one to many between these two, many to many between these two.
Or, kya kya relationships hai.
A single org can have many Trello boards.
A single org can have many Trello boards.
In this case, org id 1 has three Trello boards.
So, that's a one to many relationship.
Single org can have many Trello boards.
## [11:00]
One Trello board is part of only one organization.
If we want our Trello to be much more feature rich, kyaar, if we want kyaar, 100x and Google can share a board.
Abhi tak, 100x and Google are working together on some project.
In that case, we might want them to share a, you know, a Trello board.
This is where then, you know, it again gets more complicated and that becomes a many to many relationship.
Abhi one to many hai.
Abhi ek Trello board ek e org min dikhega.
One Trello board is visible only in one org.
But in the future, we might want shared Trello boards.
Kyaar, this front-end Trello board is accessible to all 100x employees also, all Google employees also.
That is where we will have to convert this into a many to many relationship.
Right now, it's simple, a one to many relationship.
Every board will have multiple issues.
## [11:30]
Every issue will belong to one board.
So, this is again one to many.
So, there are mostly one to many relationships here.
Only one many to many relationship, which is the relationship between users and this thing.
The organizations he khaonga, users and organizations ke beach me khaonga.
These two tables have two relationships.
One is a one to many relationship, which is facilitated by the admin ID or admin, you know, field over here.
The other is a many to many relationship between these two, but facilitated by the members table over here.
That is a slightly more complex schema design with relationships.
This is a simpler schema design with relationships.
But what even are relationships?
Relationship khaonga, kya hodah?
## [12:00]
We were doing this without relationships also.
We have created a to-do application, both in MongoDB and SQL.
We have not really dealt with relationships.
Why do we need relationships?
Kya karte hain relationships?
Let's come to the slides for this.
Since, let's come to SQL slides first.
Even though, you know, logic is very replicable in both.
Relationships in MongoDB hai hai hai, chai?
Main relationship in SQL hai.
Great.
Since MongoDB is a no SQL database, you can store any shape of data in it.
If I ask you to store a user's details along with their addresses, you can store it like this.
Maante hoi chiz.
If we ask kyaarek user ka table banao,
and store their address, which could be a single address,
so store it as an object,
## [12:30]
or addresses, which could be an area of objects.
To kyaa, MongoDB mein aise aise store karte ho?
Kar sarte ho.
MongoDB lets you create much more complex JSON objects compared to SQL,
jahaan pe it is not the best idea to dump, you know,
kyaa, yahi pe mein addresses daal dayta ho.
And then it'll just be a very big JSON blob,
kyaa pe city daal di, and then, you know, state daal di, so on and so forth.
Even though you can do this,
it is not recommended to create composite complex columns like these in SQL.
No SQL mein, it is advised and, you know, preferred kyaa isko banae.
Why are we talking about this?
Because a lot of times,
take your database into two-three parts in NoSQL.
In MongoDB,
## [13:00]
addresses ko yehi pe store karlo,
saat mein koji chinta nahi.
But in SQL,
you are forced to break it down into two separate tables.
Kya agar ek user,
or us ke bohut sarai addresses ko store karna hai,
then,
we create database schema that looks something like this.
A user's table, separate,
address's table, separate,
and one-to-many relationship between these.
Harkirat can have many addresses,
if you go to Flipkart,
you don't just put one address,
you can have five addresses, ten addresses.
That is a one-to-many relationship.
Agar ek hi address hota ek user ka,
then you can safely merge both of these tables,
then it's fine.
If a single user can have a single address,
then it's fine.
But if a single user can have multiple addresses,
that is where,
you have to break it down into two tables,
create a one-to-many relationship between them.
## [13:30]
This is a colder relationship.
Raman has ID2,
and this address belongs to user with ID2.
Hence,
this row sort of belongs to Raman.
So we can say,
this is a one-to-many relationship.
Aur is row ka,
yaha pe hai,
there could be another address that Raman has,
it could be a third address that Raman has.
If user ID 2 ki three entries hain,
that means Raman has three addresses.
One, Chandigarh, one in Delhi,
one in Mumbai.
When you know for a fact,
ki aap ke aasi relationships bann rahe hai na,
when you know for a fact,
ki this user ID,
actually is the ID field over here in the user's table,
## [14:00]
then there is one new thing,
that you can introduce in your database schema.
I repeat,
agar akko pata hai ki user ID 2,
is actually going to be a,
you know,
entry in this ID field over here,
which basically means,
yaha pe user ID 100 ki kabhi entry hoi nahi sati,
because we only have two users.
If we only have two users,
is it ever possible,
ki yaha pe ek entry hoja hai with user ID 100?
No.
Jab user ID 100 ka koi user hi nahi hai,
if there is no user over here with user ID 100,
does it make any sense,
to have an entry over here with user ID 100?
No, akkirat.
Why?
Because user hi nahi hai,
to uska address kya ho.
That is where,
you can enforce this at the database level.
I repeat,
aap ye chiz database level pe enforce ka sakte ho,
## [14:30]
kya you can only put an entry in the addresses table,
you can only put an entry in the addresses table,
with a specific user ID,
jo yaha pe already exist karti hai.
I repeat,
you can enforce a,
what's called a foreign key constraint,
between the users table and the addresses table.
If you enforce that constraint,
abhi tak nahi kiya ham nahi,
abhi seek rahe ham,
we are learning about relationships,
we are learning about foreign key constraints.
Abhi tak,
even though we have built something similar,
we can totally create,
you know,
database schema like this.
Until now,
we have not introduced a foreign key constraint.
What does a foreign key constraint do?
Foreign key constraint says,
kya ye user ID do hai nahi,
## [15:00]
it is a foreign key to the customer.
## [15:30]
kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
## [16:00]
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
## [16:30]
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
## [17:00]
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
## [17:30]
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
## [18:00]
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
## [18:30]
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
## [19:00]
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
## [19:30]
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
Kya ye user ID do hai nahi,
it is a foreign key constraint.
So if you remember,
how we have created databases until this point,
we went to neon.tech,
we would log in,
we would create a new project,
we would name it something,
you know,
to do app for a key,
let's say,
and click on create.
Abhi tak,
when we created a database,
do you see any tables in there?
No.
How do we create tables?
We go to the SQL editor,
## [20:00]
and we write a create table query,
right?
Create table users.
Abhi tak,
we have created it,
like this,
create table users.
Abhi tak,
we have created it,
like this,
create table users.
ID,
username,
email,
password,
created at.
Hopefully this is readable,
hopefully we have done this many times,
we did the SQL class,
so you understand how to create a user's table.
Done.
The second query over here,
if you look at is,
create table addresses,
okay.
ID serial,
okay.
User ID integer,
okay,
## [20:30]
makes sense.
It is the foreign key constraint,
it is the relationship.
City,
country,
street,
pin code,
created at.
This we have done before.
The new thing we are introducing is this.
Foreign key,
ID,
references,
users ID,
on digit cascade.
Let's copy this,
let's paste it over here,
and let me just create this table.
So this table will not have a foreign key constraint.
This is how we have been creating until this point.
Abhi tak,
we had not learnt about relationships,
we had not learnt about foreign keys.
Toh,
we are going to create this just like that,
just like we did before.
Now,
I have two tables,
## [21:00]
users addresses,
and even though there is a relationship between them,
the user ID field over here represents a user over here.
So what can happen right now is,
abhi asa ho sata hai,
if I go to the database,
and say user ID 10,
city Chandigarh,
country India,
state,
street whatever,
India,
pin code whatever,
something like this.
If I go over here,
and click on save changes,
there is an entry in the addresses table,
where user ID is 10,
where user ID is 10,
in fact,
there are zero users right now.
That is a problem.
Harkiat,
why is that a problem?
It's like a phantom,
right?
This is a phantom,
## [21:30]
it can never see any front end,
because there is no user with user ID,
10.
Or,
if in the future,
we keep adding more and more users,
then randomly a user signed up late,
but he sees an address already,
that is clearly a problem.
If you have a back end issue,
you have a back end entry here.
This is where a foreign key constraint comes into the picture.
Constraint,
foreign key constraint.
what is the constraint?
What is the constraint?
If I have created this table,
if I would have created the table,
along with this foreign key constraint,
foreign key user ID,
the key is the user ID,
the reference is users table ID,
## [22:00]
and delete cascade.
Foreign key constraint,
the user ID field is here,
which refers to the users table ID field.
And,
we will come to what this is,
but ignoring this,
can we sort of,
digest and understand what this is,
the foreign key user ID,
reference is users of ID.
This is just telling the database,
every user ID in the addresses table,
should belong to an ID over here,
should belong to a user over here.
If there is a user with ID 10,
only then allow,
to create an address with ID 10.
Otherwise,
don't allow to create an address,
where user ID is 10.
## [22:30]
Let's try it out.
Let's now copy the whole thing.
Let me delete the addresses table,
drop.
Now,
I only have the users table,
and now,
rather than doing just this,
I'm going to add one more line,
which is,
foreign key constraint,
user ID,
references,
users of ID,
only task is run.
Now,
the same table has been created,
users and addresses.
But over here,
when I click on add record,
and try to add an entry for some random user ID,
that doesn't exist,
user ID 10,
city,
Delhi,
country,
India,
save.
Notice error,
## [23:00]
insert or update on table,
violates foreign key.
Foreign key is not,
user is not,
with ID 10.
How do you make it?
There is no user with ID 10.
So, how are you creating an address,
with user ID 10?
This is the constraint,
the foreign key constraint,
being enforced.
There is no point,
of adding an address.
For a user that doesn't only exist.
So,
the first user,
let's say,
is the username.
Email is,
parkirat@gmail.com
Password is whatever.
And save.
Now,
there is a user with ID 1.
Now,
you can go to the addresses table.
and create an address,
for the user with ID 1.
## [23:30]
Do you understand the power of,
foreign key constraints?
Kya fayda hua foreign key constraints?
The benefit of adding this one line of code is,
in your database,
you will never see,
a phantom address,
whose user doesn't exist.
But,
what if I delete the user?
If you have a user delete,
then we will have a phantom address, right?
If I delete this user,
with ID 1,
then I will have addresses table,
an entry for a user,
that doesn't exist.
If I have a user delete,
then what is that address?
Notice,
that address is also deleted.
Why?
Because,
## [24:00]
we had written,
delete cascade.
If the user delete,
then delete all the addresses.
That is what,
on delete cascade means.
What does cascade mean?
To spread.
What does cascade mean?
To spread.
That is why,
because we added on delete cascade,
if a user delete,
all of his addresses delete.
So,
if we added on delete restrict,
then we wouldn't have been able to delete the user.
So,
that has an error.
So,
depending on your application,
you can select on delete cascade,
or on delete restrict.
What does on delete restrict?
It will make sure,
you can't delete a user,
unless all of their addresses are first deleted.
## [24:30]
What does on delete cascade?
If you delete a user,
all of the corresponding,
you know,
addresses for that user will be deleted.
This is a simple one-to-many relationship,
between users and addresses.
Tawakiyat,
for this Trello app,
all the one-to-many relationships will be created like this.
Yes,
we will create a users table,
we will create a members table,
sorry,
users table and organizations table.
So, when we create the organizations table,
we will say,
create table organizations,
ID,
you know,
title of the organization,
which is,
let's say 100,
and then you know,
whatever description of the organization.
## [25:00]
And then we will say,
Kiar,
the admin ID is going to be,
an integer.
And we will add a foreign case.
We will add a foreign key constraint,
that the admin ID over here,
references the user's table ID,
all delete cascade.
Now,
all delete cascade here is weird,
probably should be restricted,
because if an admin is running,
you should add someone else as an admin,
and not,
you know,
delete the organization.
If Sundar Pichai has Google showed you,
then like that,
Trello account should be deleted.
## [25:30]
Someone else should be first made the admin,
and that is how it should continue.
It is not that Sundar Pichai's Google email,
or you know,
Trello account is today deleted,
his organization also gets deleted.
That is bad.
Hence,
I've added on delete restrict.
Kiar,
you can't delete only Sundar Pichai's ID.
First,
make someone else admin,
then you can delete Sundar Pichai's ID.
Now,
I have a user's table,
and I have an organization's table.
If we forget the members,
you know,
relationship for now,
what other tables would exist?
We would have a boards table,
an issue's table.
Boards table,
kai sa hon ga?
Create table boards,
a board will have, you know,
a title,
## [26:00]
a description maybe,
and it will have a org ID.
Usually you use,
you know,
feel free to use whatever,
camel case or snake case,
let me just use this.
Org ID will reference organizations.
Table ka,
ID field.
And,
a board will have a title,
a description and org ID.
And this is the foreign key constraint on the same thing.
Here,
we can add on delete cascade.
If someone deletes the organization only,
then it makes sense to delete all the boards of that organization.
Done.
And lastly,
the issues table.
Each issue will have a title description,
and it will belong to a board.
So, a board ID.
References boards ka ID field.
On delete cascade.
## [26:30]
If a board is deleted,
all of its issues should be deleted.
Board ID,
board ID.
There we go.
Now,
this is a fairly strict
database schema for Telo.
What is missing?
Members table.
which is the many-to-many relationship between these two.
All the one-to-many relationships have been created.
How would you create the many-to-many relationship?
Let's say,
new user comes.
Sundar Pichai.
Email Sundar@google.com.
Password 123123.
So, we have Sundar Pichai.
And you know,
let's say we have Larry.
Larry@google.com.
## [27:00]
Password whatever.
Now,
we have two users.
With ID 2 and 3.
We get a new organization.
The title of the organization of course is Google.
Description is google.org.
Admin ID is Sundar Pichai.
So, that's ID 2.
Not Laiya.
Sundar Pichai.
Issues.
So, you know,
let's say Google has a front-end board.
Front-end issues at Google.
And then org ID is 1.
That's the Google org ID.
Then it has a back-end board.
Back-end issues at Google.
## [27:30]
Org ID is again 1.
So, we have now two boards.
A front-end board and a back-end board.
And let's say, you know,
there's an issue in Google.
Home page design broken.
Description is, you know,
same thing.
Board ID.
Now, if I try to put a random board ID.
What do you want to do?
No.
The form key constraint is broken.
It belongs to the front-end board.
And hence, board ID 1.
Hopefully, this is, you know,
obvious and easy to digest.
What happened?
I created 2 users.
I created 1 organization.
I created 2 boards.
One issue in the front-end board.
The front-end board now has one issue.
What is left is members.
Now, Larry wants to see the same board.
## [28:00]
Larry also wants to see the same board.
So, there is the admin.
Back-end logic will allow admins and members
to see the board and the issues.
Larry is not yet a member.
Because we haven't added the
many-to-many relationship.
Many-to-many relationship,
how does it create?
There is a
Mappings table that you have to create
that we are calling members in this case.
A lot of times, it has weird names
from time to time.
In this case, it's very simple.
It's a members table.
And it will simply have two things.
User ID.
Which user?
Org ID.
And it will have two foreign constraints.
User ID references
User
## [28:30]
Users table ki ID field.
And
Org ID references
Organizations table ki ID field.
There are two foreign constraints.
The members table,
Whatever user ID field is.
Whatever user ID field is.
That user should exist.
Whatever org ID field is.
That organization should exist.
A many-to-many relationship between these two
is nothing but
a one-to-many relationship between these two
and a one-to-many relationship between these two.
This is a slightly
hard to understand
statement in the first go.
But if you really look at it,
If you really look at it,
Ek user ki haan pe
bohat saari entries hoongi.
You know,
He'll be member into many organizations.
But yaan pe,
Har row
## [29:00]
Ekhi user ko belong karigi.
I know it's very hard to digest.
The many-to-many relationship between these two
is effectively a one-to-many relationship between these two
and a one-to-many relationship between these two.
Hard to digest concept but true.
Ke is ki har row
Ekhi user ko belong karigi.
But is ki har row
might have multiple entries over here.
User ID 1
might be member to org ID 2
might be member to org ID 3
but every row over here
will belong to only a single user.
That is why
this and this
if you really look at it
have a one-to-many relationship.
This and this similarly
have a one-to-many relationship.
And combined this is what's called
a many-to-many relationship between both of them.
In duno ka many-to-many
is actually the one-to-many over here
## [29:30]
and one-to-many over here.
That's what we've written over here as well.
Extra.
There we go.
Members table has been created
and now let's give Larry a listen
the access to the Google wo.
So we go to the members table
add a new record here.
User ID 3 hai Larry ki
org ID 1 hai Google ki
and now
Larry has access to all the Google wo.
If I try to add Larry to
some random org
that doesn't exist
it says foreign key constraint failed
because members organization
foreign key constraint so high.
Whatever name it has given to that constraint
is being violated.
There is no user
there is no organization
## [30:00]
with a specific ID.
Do we understand
that whenever you are creating tables
specifically tables with relationships
you should add
foreign key constraints to them.
What should we do?
You can add phantom entries in database.
That's the only difference.
Database will have phantom entries
that is why it is a good idea
to add foreign key constraints
to your SQL database.
Something similar exists in MongoDB
even though a lot of times
you don't need this in MongoDB
only because we all give one table
so you know there is no relationship.
The document literally
has all the data in there
so you don't ever worry
about these relationships.
But if you do create relationships
or do want to create relationships
in MongoDB
## [30:30]
they are again not enforced
at the database level.
Database ko koi farrakh nahi partha.
Here they are enforced
at the database level.
If I send a wrong query
to the database
the database itself is rejecting.
In MongoDB
you can again enforce this
at the Mongooos level.
Mongooos level
you can't enforce things.
But at the database level
you can't enforce things.
What are those things
that you can do at the Mongooos level?
We will come to worry soon.
And
another fairly complex concept
in SQL is
joins.
I repeat
this does exist in SQL
and is a little hard to digest
for the first time.
## [31:00]
Only makes sense for tables like these
where you have relationships.
Where there are relationships
there
joins will come into the picture.
So let's understand
what are joins in SQL.
Defining the relationship is easy.
We have defined a bunch of relationships
and we have
a bunch of entries
users is related to organization
users is related to issues
some many to many
some one to many.
Defining the relationship was easy.
What's hard is joining data
from two or more tables together.
What is hard is
two tables' data go join
together.
For example
this is our to-do application
fairly simple schema
you know
## [31:30]
a users table
and a to-dos table.
Let me just
put this on the side.
That's what our database
looks like right now.
Okay?
Eventually
we are going to of course
create a back end.
We are going to write
an index.js file.
This index.js file
is going to have
a bunch of things right.
It will have a bunch of routes.
For example
it will have a
let me just bring this here.
Bring this here.
To-dos.
## [32:00]
To-do app
database
fairly simple database
hopefully everyone can digest.
One too many relationship
between the
users table
and the to-dos table.
There will of course
be an app.post
to sign up.
There will be an app.post
to sign in.
There will be an app.post
to create to-dos.
There will be an app.post
to get to-dos.
But manlo
there is an app.get
user
and to-dos
which simply means
you have to return the user
not just their to-dos
but also their own details
## [32:30]
like their first name
whatever
their username and their password.
this route is supposed to
return their username
and password
and their to-dos.
Supposed.
What would you write over here?
What logic would you write
in this app.get endpoint?
You would
number one
get all the user details
so you will run something like this.
pg.query
hopefully you remember the pg
thing that we did.
The pg library that we introduced
a select you know
star
from users
where
user_
you know
where id equal to
job user_kidt.
Hopefully you remember this syntax also.
## [33:00]
Something like this.
Let me just
make this a little smaller.
Probably bring this over here.
One too many.
That's the database.
Let me make this a little bigger.
pick up.
Alright.
Is that
digestible const user_id
equal to
rec.user_id
which comes from you know
a middleware over here.
## [33:30]
Something like this.
Hopefully that's digestible in the first go.
You know
let user_details
equal to
await this thing.
And then
let to-do_details
equal to
await pg.query
select
*
from
to-do's
where
you know
user_id
equal to
other one.
And then again
the same inputs.
Hopefully
both of these lines of code are
digestible.
## [34:00]
Then you simply return the user you know whatever.
rest.json
user_details
do-do_details.
Now what happened?
You actually sent two requests to the database.
And in this case we also sent it sequentially.
Then we sent it on the request.
Read all the to-dos of this user.
And then we return them to the front end.
Which is like fine.
There's nothing wrong in here.
But
what joins let you do is
they let you join data of both the tables.
Which is sort of what we need.
Right?
That is what a join lets you do.
For example.
If I ask you to fetch me a user's details and their addresses.
## [34:30]
One approach can be
"Ek query bhiji" followed by "dusri query bhiji".
Works.
But there is a better approach.
Which is using joins.
Actually it's debatable if it's better or not.
But
at least on paper you know
it returns you all the data in a single SQL query.
Rather than sending two SQL queries
"Aap eek SQL query mein stara data-read"
This is one way to write that SQL query.
This is another way to write that SQL query.
This SQL query is a little more complex.
And if you see
it has a field called join.
So
One approach is this.
The second approach is
"app.get/userdetails and address"
## [35:00]
Both are the things we want.
The second approach is
You get the user id.
So this will be
you know getting gated by auth middleware.
And you get the user id equal to
"reg.userid".
Then you say
"const all data"
That means you know the data from the DB
this table and this table is
"pg.query"
And the query looks
a little more complicated.
Something like this.
"select"
"users.id"
## [35:30]
"users.username"
Let's say password
Just the id and the username
"todos.title"
"todos.description"
"todos.done"
"todos.done"
"from"
"users.join"
"todos"
"select"
"users.table"
"id and username"
"todos.table"
you know whatever.
"users.username"
"username"
"username"
## [36:00]
"username"
which in this case
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
"username"
## [36:30]
"username"
"username"
"username"
"username"
"username"
"username"
rest.json or data. Hopefully this is digestible in the first go. Two ways of doing the same thing.
First way, the same that is mentioned in the slides, right? First fetch the user details,
then fetch the address details, then return to the front end. Or, that's the first approach,
one SQL query, second SQL query, you can fire them parallely, in this case we fire them sequentially,
we await this, then we await this, then we await this, then we send this. There's a way to send
## [37:00]
both of them together also. Either way, another approach is a more complex SQL query, a more complex
SQL query, this one right here. Select from users join to do, what this does, right? Users join to do,
on users of id equal to whatever, to do is user id. What these lines of code do is, they sort of create,
sort of, join both these tables to create some sort of a third table. That's not what it does, but
users.id, okay, users.username, users.password, followed by,
## [37:30]
todos.id, todos.title, todos.description, todos.done, todos.user_id. It creates a joined table like this,
which is a very long table as you can see. And what constraints, when it joins the table, it knows,
okay, user_id1, one, keyword, password is, you know, one, two, three, random. And you first,
to do user_id1, so it's a gym. And then, you know, to do id is key, one, and then title is gym,
## [38:00]
and then description is go to gym. And then the next thing is false, and the last thing is one. And user_id1,
which again has keyword over here, again has one, two, three, random over here,
has to do id two over here, which says food, which says eat food, which says false, which says user_id1. So,
this join statement here, it sort of joins both of these tables like this. If there are more
entries here for users and this thing, go here. Notice, user_id2 has no to-dos. User_id3,
## [38:30]
so no entry here for user_id3 until user_id3 has a to-do. There are ways to add user_id2 and 3 here,
we'll come to them when we reach the section, which is, you know, the types of joins, inner join,
left join, right join, full join, before we reach there. By default, it only adds the rows over here,
where there are two rows for Kirat. So, Kirat had an entry here and two entries here,
so two rows for Kirat here. Raman had an entry here, but no entries here, so zero entries for
Raman here. Sameer had an entry here, no entries here, zero entries for Sameer here. If Sameer had
three to-dos, there are three rows for Sameer. And Kirat, there is repetitive data here. Yes,
that is how joins work. They will join the data completely, and yes, you will find this data
## [39:00]
repeated in two rows. It is just that it's easier to visualize that there is a joined table
that has been created. And usmen se now, we are selecting users.id, users.username. So,
we are selecting these two things. And we are selecting to-dos.title.description and done.
So, we are selecting title. Description and done. These three things. In tino ko,
we have selected from this very long table with a constraint of where user_id is equal to $1,
which is, you know, whatever the user_id. So, we picked out the ones where user_id is 1.
That is why the final output that will come would be one Kirat from here, gym, go to gym,
## [39:30]
false, from here. And then again one Kirat here, and then gym, sorry whatever, food,
eat food, false here. The join lets us get all the data together, rather than which we are doing,
which also works of, you know, getting first data and second data. Let's see it in action.
We have a users table. We have an organizations table. This is an admin. One-to-many relationship.
We can either do select * from users, where id=2, followed by select * from organizations,
## [40:00]
where admin_id=2, something like this. Notice it returns. One for the first SQL query,
one for the second SQL query. We fired them parallely, but you get the idea. There are two
different SQL queries that we have sent. Compared to, we can write select users.id,
users.username, let's say, users.password, organizations.title, organization.description,
from users.join, organizations, on users.id= organizations.users_id,
## [40:30]
where, users.id= this one query, is sort of returning us the same data, but in one go,
compared to two separate SQL queries here. So, I will comment here. I will run this. I know this
is completely right. I think that's fine. Run it. Users.id=adresses.id, organizations.id.
## [41:00]
From users.join, organizations, on users.id, double equal to, double equal to hota hai.
Organization.user.id doesn't exist. Ah, my bad. Admin.id, right? When user.id=2,
original.admin.id. Always read your errors. Run it. And now, notice,
a single hero, which has ID, username, password, title, description. If I add another, you know,
## [41:30]
let's say Google has another AI lab. So, we call organization.cad, okay? With Google AI lab as
the title, and you have the same thing as the description, and admin IDs again, so on the pitch
I only. Now, if I go back here, I will see two rows. There will be repeated data. Username,
password, repeat, what? But this is like a joined table that the backend returns us. And it is
totally our choice if you want to do a join versus two separate queries. Some cases, joins make sense.
Some cases, two queries make sense, but a very popular interview question. And hence, you need to know
what are joins, the syntax of joins, and this is also, by the way, the same code in Node.js. You know,
you can send two separate queries, or you can send one join query like this. The same equivalent code
## [42:00]
in Node.js over here. The example taken over here is users and addresses table. The example I'm
taking over here is users and organizations table. Both of them are one to many relationships.
The benefit of using a join, reduced latency, simplified application logic, debatable. I think,
you know, it also makes the schema a little complicated. I honestly don't prefer joins as much
as two queries sending, you know, one after the other. But one good thing it returns is transactional
integrity. Transactional integrity. What might happen is, if you send two queries,
right, one after the other, it might happen. You send the first query, it came back. And then,
by the time you send the second query, something changed. You know, the user's new city got added,
## [42:30]
got deleted. It seems like there's some inconsistency happened. It is totally possible
for an mild inconsistency to happen. If you send one query followed by another query.
Even though it's fine, if there's some inconsistency, you probably got more latest data
here. But in case of a join, since there's a single query that goes to the other side,
you can be sure that the best state was from the user's name. You got these from the best latest
state in the database. Compared to here, you might get this at timestamp one and then get this at
## [43:00]
timestamp two and there is a possibility of inconsistency over there. That is, you know,
another reason you might want to prefer joins over non-joined, you know, SQL queries like this.
One thing I missed was, there are two syntaxes to do the same thing. As you can see,
the second one is a little more readable. What is the difference between this and this? I have written
select users.id, users.username. Whereas here, I have just defined shorthands for users and addresses.
From users u, join addresses a. What this does is, users ki jage me, her jage you use
kakta hon. So, here I can write u.id, u.username, u.email, a.city because I have given a, you know,
a shorthand for addresses. Here I can write u.id equal to a.userid. Here I can write where u.id equal to
## [43:30]
whatever the user id is. Everywhere I can write u.something rather than writing users.
something. That is the difference between this and this. Cool. Two ways to write it. Now comes the types of
joins. This also rarely will you use anything other than inner joins or you know what comes by default.
But, you know, let's still understand what's a popular interview question. What are the various
types of joins that exist? There's a very funny thing on this that I would like to add. Of course,
the interviewer asks, you know, what are the various types of joins and the guys are using chat.gpt.
I'll see if I can send it to Mikey. You'll find probably attached at the end of the video.
## [44:00]
Probably. Cool. Joins start rikki. If you might have noticed, I showed a while back,
for this specific database where Raman has no entries in the to-do's table, Samir has no entries in
the to-do's table. The final output does not contain Raman and Samir at all. What if there is an
endpoint that says, you know, post endpoint, that is, or get endpoint, sorry, that is needed.
All user and to-do's. Saree users ka data, saree to-do's ka data nikal ke do.
And you're supposed to use joins. When I joins ke to, it's easy. You send to SQL queries,
## [44:30]
one to get all the data from here. So, you know, pc.query, select star from users. And then
another pc.query, select star from to-do's. And you're good to go. Two queries
but you have to use a join. So, what will you use? You'll write something like this. Select
star from users join to-do's. That is exactly what you will do. Let's try it out. Then, you know,
whatever the database is returned, you return it to the front end. Let's try it out here. Let's
remove this constraint. Select, you know, star from users join organizations on this specific constraint.
I get back, you know, all the data here. ID, username, password, and so forth. That is,
## [45:00]
that would be great. If this was also returning me Larry Ellison ka data. Notice,
isne mujhe the endpoint said, all user data and to-do's. Jitre vi user hyun sabkabhi data do,
jitre vi to-do's hyun sabkabhi data do. Joins ko use karna saruhi hai. You have to use joins.
And you have to return both of their data together. But notice here, I get no data for Larry.
Why? Because inner joins returns row with this at least one match in both of the tables.
By default, what we're doing here, when we write just join, is the same as writing inner join,
## [45:30]
which only returns rows when there is at least one match in both the tables. If there is no match,
then no rows are returned. It is the most common type because when you're generally interested in
joins, you're interested only for entries, jo dono tables mein exist krati hai. In this case,
there is no organization that is owned by Larry. Larry ki koye organization nahi hai, Sundar Machai
is the admin of both the orgs. And hence, we don't see Larry here at all. If we do want to see Larry,
then we'll have to add a, let's see, let's see the other types that exist. Inner join, default join,
returns all the rows from the left table. And then, and the match rows from the right table.
So, what is left join? What is left join? You will get all entries from the left row,
## [46:00]
irrespective of if there is a match or not. Does Larry exist on the left side? Yes. Does he have a
match on the right side? No, he has no organizations. Yet, you will see Larry, listen.
You will just see one row for Larry, with, of course, empty fields in the organization section,
because he was not an admin of any organization. Every user that you have, that doesn't have an
## [46:30]
organization. If you do a left join. Why? That's what left join states, right? Returns all the rows
from the left table, irrespective of if they have a match on the right side. Left join will make
sure, left side, which is users table, that doesn't have a match on the right side. It doesn't have an
organization. It will still appear. That is why we see Larry over here. Then, what is right sign? You
can expect. You know, right join basically means, if there's an entry on the right side that doesn't
exist on the left side, you will see over here. But in our case, organizations or users
can be a foreign key constraint. There can never be an organization. There can never be an organization
because we have a foreign key constraint. So, in our case, in this specific use case,
## [47:00]
right join makes no sense because it will be the same as a join. Because you will never see an
organization who does not have a user. And hence, there will never be a phantom organization
in the final join anyways. Every organization will come in the final join. And hence,
right join, nothing changes compared to a join. A join, which is the same as the inner join,
will sort of be the same as a right join. In this case, every row in the organization
table will have a corresponding user. So, by default, it will be a BBI. Finally,
comes an outer join, or full join, sorry. Which, as you can expect,
will have both the tables, every row. I repeat, it's a combination of left turn and a right join,
## [47:30]
which means, you will at least return the rows when there is a match in one of these tables.
Return the rows when there is a match in one of the tables. So, Larry does not have any
organization. And there might be, let's say, an organization that doesn't have an admin,
even though that's not possible because we have foreign key constraints now. But you get the idea. If there
is an organization that doesn't have an organization, you don't use it. Rarely is it used. Mostly
inner join is used by default. That's the data that you're usually interested in giving me all the
## [48:00]
users, details, email, password, and you know, whatever. But if sometime you are interested in
other user that doesn't have an organization, show me them also. Then you can use an outer join or a left join in this case.
Sorry, full join or a left join in this case. That determines you Larry Ellison as well. That is the four
types of joins. Generally, you only deal with this. Sometimes you don't even deal with joins. You just
use, you know, one query followed by another query. Cool. That covers joins in SQL and relationships.
There's a simple version of this which, you know, I'm happy to cover in the class on Saturday.
## [48:30]
On Saturday, we'll go through basically all the slides here. Hashing passwords, error handling,
input validation, and relationships in MongoDB. Hopefully, this video covered everything that
was needed in SQL until we reach, you know, normalization and advanced scaling SQL tables
at some point. But definitely, this will cover everything. I'll see you guys on Saturday's class. Bye-bye.
