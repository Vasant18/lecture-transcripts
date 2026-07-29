# Prisma and ORMs ( Cohort 3 )

## [00:00]
Either find a place here or something else.
With that, we will share screen.
We will open projects on 100xf.com.
I'm so grateful that we made it.
Because it takes a lot of effort away from, you know,
recreating the slides, considering we already have them here.
So let's go to the Prisma section, guys.
I'll send in the chat the slides, I'll link as well.
This specific slide became very popular in the last cohort.
Let's see what happens this time as well.
Because of this woman.
I don't know, I've talked about this woman a lot.
Like, there's this...
Oh, wait, I haven't stopped chat.
My bad.
Any word on DynamoDB?
It's good.
If you don't...
Like, managed databases are decent, man.
A lot of companies use them.
## [00:30]
There's a company that people are getting hired to.
Everything is managed.
Cloudflare for servers.
I think Cloudflare is one of these two.
They use for, you know, databases.
They don't want to do anything themselves.
Which is fine.
Scale as well.
It's a little expensive at scale.
But, you know, a lot of people use Firebase.
It's fine.
It doesn't really hit you until you become really big.
And then it hits you.
My cost is so high.
I used a managed service.
And then you have to migrate, which is a pain again.
But discussion for another day.
Let's get back to today's class.
Shouldn't be too difficult.
If you're able to understand SQL, Postgres very well.
Then ORMs should make your life easy, if anything.
So hopefully it's a lot of difficult.
But we'll see as time goes by.
There are 12 slides to go through.
Everything including...
## [01:00]
This might be a little hard.
Relationships.
It's a little weird how they're done in Prisma.
Just understanding the difference between what is generating a Prisma client,
what is migrating your database.
Yeah, everything else is very straightforward here, if I'm being honest.
Slide number 8 will be a little hard.
Slide number 10 will be a little hard.
Everything else will be simple.
With that, we'll get into it.
Thank you.
## [01:30]
Thank you.
## [02:00]
Do you understand?
ORMs today.
ORMs stand for, oh boy.
Object Relational Mapping.
I keep saying ORM and ORM.
## [02:30]
I forgot what the full form was.
There are two definitions.
The boring old definition that you would get taught in school by a teacher like this,
who reminds me of a friend also.
The boring old definition says,
ORM stands for Object Relational Mapping.
A programming technique used in software development to convert data between incompatible
types, type systems in object-oriented programming languages.
This technique creates a virtual object database that can be used from within the programming
language.
When we create some of these Prisma queries, you'll understand what this means.
What is a Virtual Object Database?
Even Mongoose that we've been using until now is sort of an ORM.
It's more technically called an ODM, Object Document Mapping, because you're not putting
## [03:00]
in rows, you're putting in documents.
Mongoose is also sort of an ORM only.
So if Mongoose comes back, you saw how easy Mongoose was.
This will also be very easy.
ORMs are used to abstract the complexity of underlying databases into simpler, more easily
manageable objects within the code.
What this line of code means is, now that we had to write SQL queries ourselves.
We had to make sure SQL injection doesn't happen.
We learned specifically what is SQL injection.
Another side track here, there's a company that someone got hired to, and they found clear
SQL injections in there.
They told the CTO, CTO was like, nahi hai.
They showed the CTO, then the CTO was like, fix karo.
Then the guy started to fix, and realized that there are 6,000 SQL injections.
The guy was like, tiki, I'm gonna get that fixed.
So, a lot of problems that originate with SQL databases, specifically SQL injection, can
## [03:30]
be avoided out of the box if you are using an ORM.
We'll see how that happens very soon.
But an easier to digest definition, simple definition is, ORMs let you interact with your
database without worrying too much about the underlying syntax.
We had to learn a lot of SQL in the last class.
Select, star, from, users, where, user id is equal to 1.
A full new language we had to learn.
Structured query language.
ORMs will hide that complexity from us.
It will make our life very easy.
MongoDB, we did not have to do this.
Mongoose did not have a query language I had to use.
What did I do in Mongoose?
I simply wrote, users.find1.
## [04:00]
Where user id is 1.
This is what I had to do in MongoDB.
What did I have to do in SQL?
Select, star, from, users, where, user id equal to 1.
So, you have to learn this syntax in SQL.
But Mongoose may, MongoDB may, we did not have to do it.
So, we are trying to use Prisma now.
That will convert our SQL queries also into something like this.
Prisma.users.find1.
Where, user id is 1.
So, our goal is, what will ORMs let us do?
They will hide this complexity from us.
We will be writing code like this.
And this will return us a user subject.
## [04:30]
Simple as that.
That is, one of many benefits that an ORM gives you.
What are the better benefits?
What is its, you know, before we get there.
Why should you do this?
Why ORMs?
Why do you want to do this?
When you can already do this.
If we use the PG library, like we did last week, we were able to do this.
Now, I am telling you, use the Prisma library.
So, that you can do this.
So, why am I introducing the Prisma library to you guys?
Why am I saying that Prisma use go?
Because, the syntax is simpler.
Ye query, last week we wrote the query like this.
This week, we will write something as simple as this.
User.find, where email is this thing.
So, the syntax is much easier as the application developer.
## [05:00]
You don't have to learn a new query language.
You can simply write queries like this.
Number two, abstraction that lets you flip between databases you are using.
Yeh, very important thing.
Okay.
If you ever want to move from Postgres to MySQL to Prisma, sorry, to MongoDB, it's easy to do here.
It's still not very easy, like migrating old data.
## [05:30]
Thank you.
## [06:00]
Old data that you might have in Postgres,
it's very hard to move a database.
But your Node.js application may,
you will not have to change much.
If you ever migrate from MongoDB over to Postgres,
so you don't have to change all of these queries now.
Your Node.js code doesn't need to change too much.
Of course, you will have to migrate your old database.
If your old data was in Postgres,
## [06:30]
you will have to copy all of that data over to MongoDB.
You will have to see how the schema has changed
as you move from here to here.
So, migration will be hard.
But your code will be the same.
If you write this code and you are using Postgres,
this is the raw query that will eventually reach Postgres.
If you are writing using Prisma and using MongoDB,
you still have to write this.
The raw query that will reach MongoDB will be this.
Mongoose.fine.
So, that is why it is preferable to use Prisma or ORMs.
Generally though, rarely do you migrate your database.
This is a very risky problem.
So, I would not consider this as a very big reason to use an ORM.
But this is another benefit that you get.
## [07:00]
This one is super important.
Type safety.
If you remember the queries that we wrote last week,
we were writing raw queries here.
The way we would send a request to our Postgres table would be
client.query.
Our raw query over here,
select star from users.
And then, you know,
the arguments I want you to send.
Select star from users where ID is $1
or email is $1.
And then here I would pass as the first variable in there.
If you write this code,
we have written this last week.
If you write this code and hover over result,
TypeScript will tell you,
which type is any.
If you write this code,
## [07:30]
TypeScript can't figure out that you have written select star from users here.
It doesn't know what exists in your users table.
## [08:00]
It doesn't know what exists in your users table.
So,
it doesn't know what exists in your users.
The type over here was any.
What that would lead to is,
you can't write,
you can't get autocomplete.
If you can't write result dot,
and it would automatically,
the VS code would show me dot email,
dot ID.
Because we are using the PG library,
there are ways to do it here also.
You can pass in the type here as a generic.
## [08:30]
Whole different tangent.
If you write this raw query,
and you hover over result,
result will tell you,
Type is any.
There's nothing wrong here.
But it's not very strict when it comes to type.
You don't get autocomplete in VS code.
You will not get autocomplete in VS code.
## [09:00]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [09:30]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [10:00]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [10:30]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [11:00]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [11:30]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [12:00]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [12:30]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [13:00]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [13:30]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [14:00]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [14:30]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [15:00]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [15:30]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [16:00]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [16:30]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [17:00]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [17:30]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [18:00]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
## [18:30]
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
You will not get autocomplete in VS code.
After 30 days of launching your application, you have to add another field here.
You have to add another field called age, which is a number.
So how will you add that?
You can't run the create table query again.
You have to run an alter query.
## [19:00]
Alter table users, add column, age in teaser.
After 30 days, you have to run this script.
Then after 30 more days, you have to add something else.
You have to run another script.
These are called migrations.
You are migrating your database.
Your database is getting new tables in there.
The tables are getting altered.
This is very hard to keep track of.
I am currently a developer.
I started a new project.
I started my database.
I migrated my database.
I ran these three commands here.
But when another developer wants to test it on their machine,
## [19:30]
I have to send them these migrations.
I have to send migrations.
These are the commands that you have to run.
One after the other.
Your user's table will be created.
So these migrations are actually part of your codebase.
We did not do this last week.
I did not create a folder where I was putting these.
We ran them raw in our database.
That was wrong.
You should have a folder in your codebase that says migrations.
Whatever database migrations you are running,
you should store them over there.
This is one of the reasons.
If you go to the end of the file,
you will see all the migrations of CMS.
What is CMS?
It is the codebase of app.100xtevs.com.
## [20:00]
The codebase,
there is a folder called migrations.
And it has all of these commands.
The first one being,
create table users,
create table course,
create table user purchase.
And then the second one being,
alter table course.
Add another column called description.
Because after three days,
we realized that every course needs to have a description also.
So we added this.
So database will change very quickly.
And all of these migrations,
should be in a single place.
You should not have them in your own machine,
and running them raw on your database.
And other developers,
I don't know about the schema.
This schema needs to be shared with the world.
And you will have to do it yourself.
## [20:30]
If you are using PG,
like last week,
it will happen automatically,
if you are using Prisma.
So this folder that you see,
so many folders are here.
So many migrations we have done.
All of these migrations were automatically generated.
I did not have to write them again.
This is one of other benefits of ORMs.
Whenever we are changing any column,
any row,
adding a column,
deleting an old column,
that full audit log is over here.
So whoever wants,
they can come,
run all of these one by one,
and their database will look exactly the same as my database.
So if you ever want to run CMS locally,
you have to run all of these queries in your Postgres database.
## [21:00]
How do you run them is a different question.
In a single command,
you can run all of these.
But you will have to modify your tables,
slowly and steadily.
J3B tables exist in CMS.
So that your database schema looks the same as other developers.
Prisma gives you that,
that gives you that out of the box.
It gives you automatic migrations.
You just change one thing,
and it automatically generates,
please run it in your database.
It automatically comes over here.
In fact, if you look at it,
it's timestamped.
2023, November 25th,
at this specific UNIX timestamp,
I added something.
2024, January 11th or 14th,
I added something.
So all of these are automatically generated migrations.
## [21:30]
Prisma gives you that out of the box.
That is another benefit of Prisma.
These are the four benefits to recap.
Benefit number one,
syntax is much simpler,
life will be much easier as a developer.
Number two,
not an important one,
but you can easily flip between databases,
if you ever have to.
Rarely does that happen,
that you're moving from Postgres to MongoDB.
Number three,
super important,
type safety.
It makes your code type safe.
It gives you types like these on your variables,
so you can get autocomplete.
TypeScript will begin to complain
if I start to access user.email1.
If I have a typo in my code base,
when a user.email1
go access,
TypeScript will complain.
TypeScript will say,
## [22:00]
user only has an email field.
Why are you trying to access email1 field?
So, that is another benefit of ORMs.
Last one is automatic migrations.
When we write the code,
you will see these migrations come up slowly and steadily.
Cool hai?
Benefits of Prisma are done.
We understand what are ORMs.
We understand why should you use ORMs.
As we write code,
we'll understand these,
we'll see these benefits in actuality.
Now comes the question.
Is Prisma the only OIM?
The answer is no.
Prisma is totally overly used.
But Drizzle is another one
that we'll be learning through the cohort.
That again gives you similar things.
Automatic migrations,
## [22:30]
type safety,
so on and so forth.
But Prisma kya hai?
Today we are learning Prisma.
Let's read through what it says.
Prisma is the next generation Node.js
and TypeScript OIM.
Very faddy statement.
Prisma unlocks a new level of developer experience
when working with databases
thanks to its intuitive data model,
automatic migrations,
type safety,
and autocompletion.
So four big benefits they have given.
Let's see what these benefits are.
First thing they said is data model.
In a single file,
you can define your schema.
What it looks like,
what tables you have,
what fields which table has,
how are the rows related to each other.
Yeh saara kuch,
## [23:00]
you can write in a single file.
Let me show you that file for CMS.
If you go to cms/prisma/schema.prisma,
this is that single file we are talking about.
What did it say?
In a single file,
define your schema.
That is what we have done over here.
Kya, there is a courses table
that will look like this.
Now this is not SQL.
I am not writing create table course.
I am writing a very generic thing.
This is Prisma syntax.
A model is a course.
It has an ID field which is an integer.
Apex course ID which is a string.
Description which is a string.
Image URL which is a string.
There is a user purchases table.
There is a content table.
Every video is a content.
There is a course content table,
certificate table,
so on and so forth.
## [23:30]
There is a lot of tables.
But I have not written any SQL.
I have written them in Prisma syntax.
And Prisma automatically generates these migrations for me.
Prisma.
This code I have to write.
Yes.
But all the other code,
everything you see in this folder,
is auto-generated.
If today,
I go to prisma/schema.prisma
and add a new field here.
I add in the users table,
let's say,
I add another field here called age.
I just have to add it here.
I have to run a command after that.
And automatically,
there will be another migration that gets added.
## [24:00]
Where you write,
alter table users,
add field age.
So,
all of these are automatically generated.
You just have to worry about a single file.
That single file isn't SQL.
Because Prisma doesn't work just with SQL.
Prisma can work with,
no SQL databases also.
Prisma can work directly with MongoDB.
So,
you don't have to give it SQL syntax.
Give it some standard syntax.
SQL syntax will automatically be generated.
Automatic migrations.
Already learned this a few times.
Prisma generates and runs the database migrations,
based on the changes to the Prisma schema.
As I change this Prisma schema,
I add another field over here.
It automatically generates the migrations.
And also,
## [24:30]
migrates my database.
We have database.
How?
We will see very soon.
But it takes care of all of this.
Type safety,
we already saw it.
If we are using Prisma in our codebase,
we will get a user variable over here.
Whenever I hit the database,
this is slightly wrong.
I have to await over here.
But if I do await userdb.find,
it will return me.
An object just by type is very well specified.
I can simply access user.email,
user.password.
And lastly,
autocomplete.
If I write user.f,
what do you want to do?
User.find,
user.update,
so on and so forth.
That is what Prisma provides.
Pretty much the same benefits as an ORM.
Slide two and slide three are very similar.
Here,
we understood why ORMs.
## [25:00]
Here we saw Prisma provides you the same things.
That, you know,
we said that ORMs you can give you.
So that is why you should Prisma.
Do we understand high level things?
Can we start to code?
Let's do a poll.
Let me launch it.
Do we understand everything?
91% is decent.
I'll answer doubts at the end.
But I think we can proceed with 91%.
Start to write a little bit of code.
Let's initialize an empty typescript project guys.
We have done this many times now.
Let me see through this.
And defining a schema.
Generating migrations.
All right.
Yeah, this is simple enough.
Don't even worry about it.
Both simple things.
Let's initialize an empty typescript project.
Let's initialize an empty typescript project guys.
We have done this many times now.
Let me see through this.
And defining a schema.
Generating migrations.
All right.
## [25:30]
Yeah, this is simple enough.
Don't even worry about it.
Both simple things.
Let's initialize an empty typescript project.
Let me create a new folder.
Called project/cohort3.
I'm going to call it.
What week are we at?
I think we are at week 18.
So week 18 Prisma.
And npm init-y.
To initialize an empty.
Package.json.
Let me open this in.
Visual Studio Code.
I have an empty project.
That empty project has a package.json file.
And now.
I want to.
Step 1.
Initialize TypeScript in here.
How can you do that?
Npm install TypeScript.
If you want to do that.
You want to have a new folder.
You want to have an empty folder.
## [26:00]
You want to have an empty folder.
You want to have an empty folder.
You want to have an empty folder.
You want to have an empty folder.
You want to have an empty folder.
You want to have an empty folder.
You want to have an empty folder.
You want to have an empty folder.
You want to have an empty folder.
You want to have an empty folder.
TypeScript in here.
How can you do that?
Npm install TypeScript.
Vaisi toh slides have some.
All the dependencies.
You can go to the slides.
And install all of them together.
I am going slowly slowly.
I am just installing TypeScript for now.
Baki ki dependencies.
We will add as need be.
I am just running.
Npm install TypeScript.
Followed by.
You know the next command.
Npxtsc-init.
## [26:30]
We know this.
Hopefully we have done this many times.
This is how you.
Initialize an empty TypeScript project.
JavaScript project.
TypeScript project.
To initialize a TypeScript project.
You first create package.json.
How did I create package.json?
Npm init -y.
Then install TypeScript as a dependency.
How did I do that?
Npm install TypeScript.
Then you generate an empty tsconfig.json.
Npxtsc-init.
These are the three commands that you run.
After these three commands are run.
Your tsconfig.json file is here.
What is the next step?
You change root dir over here.
## [27:00]
What did I do?
What did I do?
I generated tsconfig.json by running this command.
It has a bunch of defaults for my TypeScript code.
And I am changing the root directory to be ./source.
And the out directory to be ./dist.
Same thing we have done many times until now.
Same thing is present in the slides also.
Initialize TypeScript.
tsconfig.json.
Change the root dir to source.
Change the out dir to dist.
Then we would create an empty src file folder.
## [27:30]
And add an index.ts file inside.
Empty source folder.
Add index.ts inside.
And let me just do console.log.hi.
Just initializing an empty TypeScript project.
Nothing too complicated until now.
A last thing we have to do.
To compile and run this project.
Go to package.json.
And add a dev script.
There is already a test script.
That does nothing right now.
This could delete karo.
Add a dev script.
That first builds your TypeScript file into JavaScript.
Tsc-b kya kata hai?
TypeScript compiler.
Tsc.
Converts your index.ts file.
## [28:00]
Into an index.js file.
That is what tsc-b does.
And node dist slash index.js.
This file command will.
Let me run this command over here.
What does it do?
Npxtsc-b.
Creates a dist slash index.js file.
And node dot slash dist slash index.js.
Runs that JavaScript file.
So now.
Any type I run.
Npm run dev.
Anytime I run.
Npm run dev.
These two commands would run.
First one would compile my code.
Second one would run my JavaScript file.
Let me run it.
And I see.
## [28:30]
Hi there over here.
Take 20 seconds.
Try to catch up until this point.
I will recap all the steps.
Npx.
Sorry.
Npm init dash y.
Followed by Npxtsc dash dash init.
Sorry.
Npm install typescript.
Npxtsc dash dash init.
Change rootdir comma outdir.
Add source slash index dot ts.
Put a simple console dot log there.
Add the dev script.
Dev should be tsc dash b.
And node dist slash index dot js.
And then run.
Npm run dev.
These are the steps that I have followed.
Take 20 seconds.
Try to run them on your side.
Buhut difficult hai.
Directly go to replit.
Create a new typescript.
Repel.
Good to go.
You don't have to do it locally.
If you've not been able to catch up.
## [29:00]
In the next 20 seconds.
Ah.
Alright.
That's how you create a typescript project.
Which has no prisma inside it.
No prisma inside it.
And then run.
And then run.
Npm run dev.
These are the steps that I have followed.
Take 20 seconds.
Try to run them on your side.
Buhut difficult hai.
Directly go to replit.
Create a new typescript.
Repel.
Good to go.
You don't have to do it locally.
If you've not been able to catch up.
In the next 20 seconds.
All right.
That's how you create a typescript project.
Which has no prisma inside it.
Next up.
We will add prisma as a dependency.
If we had to use mongodb.
What dependency did we add?
Npm install.
## [29:30]
Mongoose.
If we had to use postgres.
What dependency did we add?
Npm install.
Pg.
What are we using today?
We are using prisma.
So what will we add?
Npm install.
Prisma.
The same steps are present in the slide as well.
Npm install.
Prisma was there.
I just did it later.
This has a new type script.
It's a new type script.
That's how you create a typescript project.
Which has no prisma inside it.
Next up.
We will add prisma as a dependency.
If we had to use mongodb.
Npm install.
Prisma was there.
I just did it later.
This added a bunch of extra things also.
Specifically.
Tsnode and @type/node.
Ignore it for now.
It's fine.
## [30:00]
What we're doing is also fine.
You don't have to add these two as a dependency just yet.
Cool.
The last thing is.
After you have installed Prisma.
You need a few files here.
If you remember the CMS codebase.
There was a full folder.
Called Prisma.
This Prisma folder had a schema.prisma file.
Where we were putting all of our database schema.
We want these files in our codebase also.
We are also creating a full stack application.
CMS is also a full stack application.
They have a prisma/schema.prisma folder.
We will need the same.
So what do I have to do here?
Npm.
In it.
No sorry.
NPX prisma init.
This command.
## [30:30]
If you read through it.
What do you say here?
Your Prisma schema was created at prisma/schema.prisma.
It generated this folder for me.
And added an mpschema.prisma in here.
I can also write it myself.
I can create the prisma folder myself.
Put schema inside myself.
I don't have to run this command.
Just a commonly used command.
NPX prisma init user low.
It automatically generates your files.
This is your prisma file.
Read about it over here.
Looking for a way to speed up queries.
Use prisma accelerate.
This is how they make money.
They want you to.
That's why they put this pitch in the comments.
But we will get rid of all the comments for now.
## [31:00]
And see two sections.
Generator.
Client.
Provider equal to Prisma Client JS.
What is this?
We will come to very soon.
Data source.
DB.
Provider equal to PostgreSQL.
URL equal to.
Environment variable say.
Pick up database underscore URL.
Kuch toh code it gave me.
Until now.
We thought ke.
Schema.prisma mein toh bas.
Models hoate hain.
What database looks like.
What tables do I have.
But it has two extra things over here.
Data source hopefully.
Is straight forward.
What is your data source?
## [31:30]
Prisma can be used with.
Prisma can be used with.
Prisma can be used with.
MongoDB also.
It can be used with PostgreSQL also.
It can be used with MySQL also.
So you have to tell it.
Abhi kiske saath use kar raha ho.
What are we using it with?
PostgreSQL.
Default value.
Yehi aati.
And URL.
Where is my PostgreSQL URL?
Where is my PostgreSQL?
Where is my PostgreSQL?
That I need to put over here.
So.
I can either put it directly over here.
Or.
Generally.
All your sensitive things should be in a.
Top level dot env file.
So when I ran.
NPX Prisma in it.
It generated this.
Top level dot env for me.
I can go over here.
## [32:00]
It has a bunch of comments.
Let me get rid of them.
And it has a database URL.
Which I need to replace with.
My database.
What is my database?
I don't have one right now.
So.
What is the next step?
It's to get yourself.
A Postgres database.
Now.
I am using neon dot tech.
Because it's just.
You can get one here for free.
But you can run it locally.
You can get it from a different service.
You can have a paid one.
Doesn't matter.
Depends on you.
I am using neon dot tech.
To create my database.
Why is this so slow?
Hopefully the video isn't slow.
Neon dot tech is a little slow.
To recap.
## [32:30]
Since I am using Prisma with Postgres.
I need to get myself a Postgres database.
That is what I am doing right now.
I am trying to.
Rent a new free Postgres database.
Because.
Neon dot tech gives you.
10 free databases.
Or one free database.
Something like that.
It is not running for me right now.
I don't know why that is.
I will drive for another 30 seconds.
If it doesn't happen.
I will run it locally.
There you go.
Sort of started for me.
I can click on new project.
And create a fresh project.
I am going to call it.
## [33:00]
Prisma test.
Class.
This will.
Generate a new.
Database for me.
If you do the same.
You will get one for free.
And you know.
You can of course.
As your scale increases.
You have to pay them.
But initially it is for free.
That is fine.
This is my database URL.
This is how I connect to my database.
We have done this last week.
Postgres last week.
This is my.
Postgres URL.
If you notice.
It tells you.
How to use it.
Do you want to use it with Neon driver.
Do you want to use it with NexJS.
Do you want to use it with Prisma.
Do you want to use it with Prisma.
We want to use it with Prisma.
So it is telling you.
Data source DB.
Provider Postgres SQL.
## [33:30]
URL.
This.
That is what we want to do.
We have.
Data source DB.
Provider Postgres.
URL equal to this.
We just need to copy this.
Postgres string.
And use it.
Or paste it over here.
This is my database URL.
My database URL.
Isn't this random thing that.
Prisma put here.
It is this.
This is my.
Postgres database credentials.
I have put it where.
In my top level.
.env file.
Why?
Because schema.prisma made it written.
Pick it from the .env file.
There will be a database URL.
In the .env file.
Yahaan se uthao se.
And put it over here.
I can paste it directly over here.
This also works.
## [34:00]
But the problem here is.
I will commit this to GitHub.
And then everyone will be able to see my database.
So that is why.
You should not commit this to GitHub.
Put it in an environment variable.
Same thing.
We have done over here.
In CMS.
Data source DB.
Provider is this.
URL is database URL.
I have not committed my .env.
I have my database credentials.
You don't commit this to GitHub.
If you see in the root folder.
There is no .env here.
There is .env.example.
But the core .env is not here.
The core .env.
Is in the .gitignore file.
.gignore file.
## [34:30]
.gignore file.
Git should ignore this file.
Because.
This file has my credentials.
Git should not commit this to GitHub.
It should stay locally on my machine.
And that is exactly what happened.
So what did I do?
Generated the file.
Went to Neon console.
Got myself a new database.
Went to .env file.
Pasted this.
Now comes the.
This was all bootstrapping the project.
Now we can actually start to create our tables.
Put data in our tables.
So on and so forth.
But we can understand.
Do we understand.
How to bootstrap.
A new fresh empty.
This thing.
I haven't made Akash.
Sorry.
## [35:00]
Aryan co-host.
That's why I have to do the polls myself.
Simple enough.
95% is beautiful.
So what are we supposed to do next?
What application are you creating?
To-do application.
To-do application.
Core-selling application.
Second brain application.
Let's say.
I want to create a.
To-do application.
Or any application.
Users table.
You will always need.
A model called.
Users.
Or a table called.
Users.
Okay.
What will you have.
An id field.
Let's say it's an integer.
Let's say it's.
Auto increment.
## [35:30]
And it's our.
Primary key.
At id.
I think.
At id means it's my primary key.
At auto.
I think we can add auto increment here.
But we'll see.
Auto increment.
How much are.
It should start with one.
First user's id should be one.
Then two.
Then three.
So on and so forth.
Every user should have a username.
Which should be a string.
Which should be unique.
Password.
Which should be a string.
Which doesn't have to be unique.
What else?
Age.
Which should be an integer.
This schema looks decent enough.
For now our users table looks like this.
## [36:00]
It might change in the future.
But abhi clearly it looks like this.
Only red squiggly is here.
Unknown field auto increment.
To kya hoti hai.
Let's see.
Oh.
At default auto increment.
My bad.
Okay.
By default.
It should auto increment.
One, two, three, four.
Like that.
I have written my schema.
In the schema.
Not chrisma file.
I have not yet.
Generated SQL from it.
I have not yet.
Run my SQL.
In my database.
Abhi manne kuch nahi ki hai.
Define.
It's like writing a doc.
It's like I've written a doc.
My schema needs to look like this.
## [36:30]
Now comes.
The first important step.
Of.
Prisma.
Okay.
After you've written this.
Migrate your database.
What does migration mean?
Generate the SQL.
Run the SQL on your database.
What do I have to do next?
I have to run this new command.
That you need to learn now.
NPX.
Prisma.
Migrate.
Dev.
I don't know if it's prod or something else.
But let's run NPX.
Prisma.
Migrate.
Dev.
What is it saying?
Environment variable loaded from .env.
Schema loaded from .env.
Schema loaded from .env.
## [37:00]
Here.
Data sources.
Db.
Postgres.
Database.
NeonDB.
Schema public.
At this end point.
I am migrating this database.
What does migrating a database mean?
Adding the user's table there.
Running the SQL command over there.
Let's see if it happens or not.
We'll wait for some time.
It says.
Give a name of this specific migration.
This is important.
Because if you look at our migrations.
In CMS.
All of them tell what is happening.
Can I initialize the table over here?
I updated the course over here.
Added the content field over here.
So on and so forth.
The name you have here.
Let's say initialize.
This name becomes handy in your migrations.
At this time.
This migration was done.
## [37:30]
So it's just easy for me to see.
Where did I add that migration of Discord?
Where did I add the migration where slides were added?
That's why this name is.
You know.
Should be descriptive of what is happening.
In my case.
I'm initializing it.
So I gave it the name of initialize.
What does it say?
The following migrations have been created.
And applied from the new schema.
The following migrations have been created.
And applied from the new schema.
The following migrations have been created.
Migrations have been created.
Migrations have been created.
In my case.
I'm initializing it.
So I gave it the name of initialize.
What does it say?
The following migrations have been created.
And applied from the new schema.
The following migrations have been created.
Migrations mein ek neya folder ban gaya.
Jis mein migration.sql ban gai.
## [38:00]
Automatic migrations.
I wrote this.
Automatically.
Migrations folder mein.
A new folder was generated.
Which has migration.sql.
Which has the raw database queries.
Create table user.
Id serial not null.
Username.
Password.
Age.
Username is the primary key.
Aisee bhi lick sakte ho.
Aisee bhi lick sakte ho.
Either is fine.
In their case they have written it this way.
Create unique index username key on user username.
Create unique index username.
Why did it create an index?
Oh uniqueness constraint yaha lal hai.
Create unique index on user username.
It could also have done this.
## [38:30]
Unique.
Both of them would have done the same thing.
Ya pae it has added the uniqueness constraint alag se.
Ya pae could have added it like this.
So it's just about how Prisma automatically generates it.
It can generate it like this.
Unique yaha lick diya.
It can alag se say user name is unique.
Thik hai.
What did it say?
The following migrations have been created.
And applied for the new schema.
Apply bhi ho gai hai.
What does that mean?
The database that I had over here.
If I open that database.
And go to tables.
## [39:00]
And wait for it to open.
Let me refresh.
Khaafi slow hai.
Can you see a new table here created for users?
Kya mujhe create table query kuch se lichni padhi?
Did I have to write the create table query myself?
No.
Automatically it got created.
Automatically it got applied.
Yehaan pe now I see id, username, password, age.
There is a new folder that got generated.
Underscore prisma underscore migrations.
## [39:30]
Isma bhi kuch kuch store hota hai.
You can probably guess this mein kya store hota hai.
This is storing.
This is the first migration that had happened.
This is the name of the first migration.
To isse prisma figures out ke kitna migration ho gai hai, kitna bacha hai.
If in the future I add another change here.
Again you only add changes here.
You don't have to change this SQL.
Don't touch this SQL.
This is auto generated.
You add changes here.
I want to add another field called city.
Which is a string.
Then I just have to do this.
And then I will re-migrate my database.
## [40:00]
We will wait because it's a little slow.
Meanwhile let me look at Q&A really quickly.
Oh.
Add default auto increment.
That might be what you are seeing here.
Foundry when Monday by max.
Can we do a dry run before generating?
Yes.
I think you run npx prisma migrate dev dash dash dry run.
So it shows you the diff before actually migrating it.
Add id means.
It means this is the primary key.
When I added add id over here.
If I go to the final migration.
You will see.
Constaint user primary key is the primary key of this database.
## [40:30]
So add id means.
Yes ko uniquely identify karega.
How to join in Prisma.
Join in Prisma is tricky.
I think pehle toh they did not even allow joins.
They only did.
What do you call it.
Sub queries.
Or you know would do multiple queries.
And now I think there's some controversy.
Some blog post.
And then I think now there's a way to do it in Prisma.
We'll explore it.
Add a new name for the migration.
Added city.
And this will do the same thing.
You can guess what it will do.
It will.
Create a new folder.
Add the migration over there.
And what did it do.
Alter table user.
Add column city.
## [41:00]
Text not null.
Add a new column called city.
It should be text.
It should be not null.
If I add a question mark over here.
It means it can be null also.
Question mark means optional.
So if I don't want it to be null.
If I want it to be null.
So I can add a question mark over here.
And that's the second migration that is done.
Applied also.
Someone was asking for dry run.
I think it is this.
But I've done it before.
So I know there's a way to do it.
Dash dash.
It is not this.
But there is a way to dry run a migration.
We can google it.
Figure it out.
Refresh.
How to dry run a migration in Prisma.
## [41:30]
Let me spend like 30 seconds here.
There is an answer.
Looks like if we adopt it in a perspective.
Technically running a migration development.
Test the migration first.
By running a few shadow databases.
To make sure they are valid.
However it won't necessarily help with data migration.
The message would be.
Sorry.
Data are doing something else.
They are suggesting you should create a new database.
They have a concept of shadow databases by the way.
You can update.
You can give it a different shadow database.
Which as the name suggests.
Different database that you migrate to.
I think it's another argument over here.
Shadow database.
Shadow database URL.
But let's not do that.
What they have suggested is.
## [42:00]
Decreate a new database.
And do dry running over there.
But it's not great.
But we will see if there is a better way to do it.
Let me refresh.
Mind me at the end of the class.
We can brainstorm on this.
Let me just finish this.
By 9:30 at max.
Then we will discuss.
It's taking a long time.
But long story short.
City field.
There is a city field in my users table.
This part is simple.
Migrating the database schema is simple.
Let's go back to the slides.
What did we say?
Create NPX Prisma init.
Created the empty schema out of Prisma file.
Selecting your database.
We selected PostgreSQL.
It is a good idea for you to add a Prisma extension.
I already have it.
## [42:30]
Which is why I see all of these colors over here.
You can also add it in Visual Studio code.
Then we started to define our data model.
Something similar we wrote.
Model users.
ID, username, email, password.
Assignment.
Add a user to do table in your application.
Don't worry about foreign keys.
Okay.
Assignment we did here.
Can you add a to do table?
Given we already know how to add a user's table.
What do you think the model for a to do table should look like?
Model to do.
It will have an ID.
Let's keep it in an integer.
Add default.
Auto increment.
And this will be the ID of this table.
What else do you do in a to do?
You store the title.
## [43:00]
You store the description.
And you store whether or not this to do has been completed.
That looks decent.
Kuch bacha his mein.
User ID.
Konse user ki to do hai?
User ID.
User ID kya hai ap hai?
Maari user's ki id kya hai?
It is an integer.
So.
That's all you need.
I have the schema for a to do application.
Same we did in Mongoose if you remember.
We had a user schema we defined.
We had a to do schema we defined.
Same thing we have done over here.
Users and to do's.
We haven't had foreign keys yet.
We haven't added relationships.
That's a discussion for later.
## [43:30]
But for now.
Users table.
To do's table.
Decided.
Created.
Next step is.
Migrating the database again.
Every time you are touching schema or Prisma.
Any time you are changing something here.
You need to re-migrate the database.
NPX Prisma Migrate Dev.
We'll wait for it.
One time.
## [44:00]
Look at Q&A until then.
How do you migrate the db when there is already some data present in it?
Oh.
Great question.
We'll see very soon.
Update_22.
Great question someone asked.
If there is already some data in there.
Then how will you migrate the database?
So there are a lot of things.
If you are deleting something.
So that is fine.
If there is a database that has some data.
We have removed the user id field from here.
It will completely get removed from all the entries that were there.
It gets tricky.
When you add something.
If there are 10 rows that already exist.
And then you add something new here.
I don't know.
Title, description, time.
Date time.
If I add a new field here.
Now this is a problem.
Because there are 10 entries already in there.
Then there is no time field.
So how can you add a new field over here?
To Prisma will complain.
So you can either make this optional.
If you have to ignore them.
They don't need any date time.
The new ones need a date time.
So you can either make it optional.
Or you can give it a default value.
## [44:30]
So you can either make it optional.
Or you can give it a default value.
It will completely get removed from all the entries that were there.
It will completely get removed from all the entries that were there.
It gets tricky when you add something.
If there are 10 rows that already exist.
And then you add something new here.
I don't know.
Title, description, time.
Date time.
If I add a new field here.
Now this is a problem.
Because there are 10 entries already in there.
There is no time field.
So how can you add a new field over here?
Prisma will complain.
So you can either make this optional.
Or you can either make it optional.
Or you can give it a default value.
So they will all get the default value.
Either is fine.
Ya toh make it optional.
Toh the database will complain.
It will be like.
## [45:00]
Some data is there.
This new column will be null everywhere.
Second one is.
Add default now.
Which means.
Cool.
Database has been migrated.
Now next step.
Let's check the database.
Let's see.
Refresh.
There are three migrations that have been applied.
To do table will be here when the refresh happens.
Now comes the part of.
How do you integrate it with your.
Backend.
Exploring the database.
We saw the database.
We have seen it as migrated.
It has a user's table.
It has a to-do's table.
## [45:30]
The next step is.
Generating the Prisma client.
This one is important.
This also leads to a bunch of.
Errors in you know.
Prod.
This is cohort 2 syllabus.
And there was a slide called.
Auto-generated clients.
So this is something you should get comfortable with.
This term comes a lot.
Even when you ever use the open API spec.
Whatever that is.
You auto-generate clients.
Same thing we have to do today.
Auto-generating.
Clients.
What is a client?
Yeah.
If this is the database.
And this is my node.js application.
A client lets you.
Connect to the database.
Update the database.
So.
## [46:00]
What is a client?
That will give you something like.
Client.user.update.
Client.user.insert.
Client.user.get.
To all of these.
Commands.
You will get on the client.
What is a client?
A file.
A class.
Something.
To convert it.
To convert it.
You know.
Write the raw SQL queries.
In our node.js application.
We will not be writing anymore.
You know.
Select.
Star from users.
Yeh hum nahi likhenge.
We will be writing this.
Client.user.get.
To for this.
We need this client.
Yeh khaan se aega.
## [46:30]
This is something you have to.
Generate.
If you look at the schema.prisma.
You will see.
We have added a generator over here.
Okay.
I want to generate a Prisma client.
Mere koeh client chahiyeh.
That will connect to the database.
So for that.
And you can have various type of generators.
You can generate multiple things.
You can generate a lot of schemas.
You can generate.
Abhyam.
But this is just one of many generators that exist.
Okay.
Given this schema.
Generate something from it.
Isse kuch banna do.
Now what we are generating is a simple Prisma client.
But you can generate a bunch of things from this.
To generate the client.
You have to run the command.
NPX Prisma generate.
## [47:00]
What is the second command.
You need to get very comfortable with.
NPX Prisma generate.
Do command hai.
Baar baar run hoti hai.
Very popularly you will use in projects.
NPX Prisma migrate.
NPX Prisma generate.
To get comfortable with these two commands.
NPX Prisma generate.
Will.
Generated a Prisma client.
To.
Dot slash node modules.
Slash.
At Prisma slash client.
Now.
One new thing to know is.
Ke node modules hai.
You can bring folders here from NPM.
Which we do.
We bring express over here.
We brought TypeScript over here.
We brought Prisma over here.
But some things.
You can generate and put also here.
You can create files inside node modules.
And that is what this guy did.
## [47:30]
It generated a Prisma client.
To.
Node modules slash.
At Prisma slash client.
Node modules slash.
At Prisma slash client.
Ye jo folder hai.
Ye abhi abhi generate hua hai.
If I delete this.
And rerun the command.
What did I do.
Oh I deleted the whole thing.
My bad.
Upsh daisy.
NPM install Prisma.
Abhi aga mai add Prisma folder.
This me client hai.
Let me delete the client.
And let me run.
And let me run NPM Prisma generate.
Or NPX Prisma generate.
The client folder.
I would have hoped.
Would have gotten pre-generated.
But nahi mana.
Generated Prisma client.
To.
Dot slash node modules slash.
At Prisma slash client.
## [48:00]
Dot slash node modules slash.
At Prisma slash client.
To dikhani ra bhai.
To it's just VS code that is not showing it to me.
Let me show you one more time.
Let me do node modules slash.
To a user.
To a user.
I would have hoped.
I would have gotten pre-generated.
But nahi mana.
Generated Prisma client.
To dot slash node modules slash.
At Prisma slash client.
To dikhani ra bhai.
NPM install Prisma.
Client per ni dikha ra.
Ya to VS code is not showing me client.
CD node modules slash.
At Prisma slash.
Haan.
## [48:30]
So it's just VS code that is not showing it to me.
Let me show you one more time.
Let me do node modules.
At Prisma.
Let me delete client.
Let me go back.
Now client folder ya haan exist nahi karta.
If I try to do ls of node modules.
At Prisma slash client.
To kare ya folder exist nahi karta.
But if I run npx Prisma generate.
And then try to do the same thing.
To it is showing me.
Yeh saari files got generated.
How did they get generated?
Because I wrote a generator over here.
Given this schema.
Yeh to generate karna hai hai.
I can add more generators.
## [49:00]
But we just have one generator for now.
What have I automatically generated?
A client.
What are we learning?
Automatically generated clients.
Generating the Prisma client.
Client represents all the functions that convert this into this.
We as the application developer want our lives to be easy.
So we will just write this code.
Under the hood.
This gets converted to an SQL query.
And that is fine.
So for that you have to learn npx Prisma generate.
Yeh hum ni kar liya.
Ab dekhte hain node.js application me use case server.
This is just an important step.
The thing to learn is.
There are two commands that you run npx prisma migrate dev.
To migrate your database.
Whenever you change this you will run this.
## [49:30]
And the other one you will run is npx prisma generate.
To generate a new Prisma client.
What is a Prisma client?
A bunch of files.
In at Prisma slash client.
All of these files.
What these files do is a different question.
But you have to generate them once.
We have to generate them once.
We have done that.
Ab dekhte hain ki node.js application me.
How do you create the node.js application?
Creating a first application.
Pretty simple.
Just like we did import mongoose from mongoose.
We have to do import prisma client from at prisma slash client.
Yehi toh folder bana tha bhi.
What was the automatically folder created generator?
At prisma slash client.
Isi mein toh kuchh code hai.
That converts my queries into raw SQL queries.
So in my index.ts.
## [50:00]
Jaha peh I have just done console.log hyder.
I can do import prisma client from at prisma slash client.
It is similar to me doing import mongoose from mongoose.
Same thing.
Mongoose lets me connect to my MongoDB database.
Prisma client will let me connect to my Postgres database.
Const client equal to new prisma client.
This will generate a new or whatever.
An instance of the prisma client class.
This is a class.
This is an instance of that class.
And now ab dekho auto complete ki power.
Client dot user is coming as an auto complete.
Client dot to do is coming as an auto complete.
This is the benefit of using prisma.
Ke you don't have to figure out ke kya likhna ho ga.
## [50:30]
You don't have to do client dot query.
Select star from users.
You can do that also by the way.
Client dot raw query likh ho ga?
It means you can write a raw SQL query.
But we don't want that.
We have an orm.
We will simply do client dot user dot.
Again auto complete.
Create.
Create many.
Create many and return.
We just want to create.
Data.
Yuh likha.
User name.
Automatically sawa raha ya ap ke lih.
Harkirat.
Ja na hai.
Yuh haa pe jake.
Dekh bhi sake ho.
What are the types?
Username I have to give.
Password I have to give.
City.
## [51:00]
Age.
Where does this folder exist?
Yuh saari type ka haa pe hai hai?
Yuh thar dot prisma slash client pa hai hai.
I would have assumed it will be add prisma slash client.
But this type came in.
Dot prisma dot client.
Slash client sorry.
Username.
Or kya thii types?
Phrir bool jam hai.
Password age city.
Password age city.
That is all you have to do.
This is so much easier.
Than doing this.
Client dot query.
Insert.
Into users.
Username.
Password.
Email.
Age.
Values.
Harkirat@gmail.com.
123.123.
## [51:30]
21.
Delhi.
Yee bhi kar sakte ho.
This is how we have been doing it until now.
But isn't this much easier?
Yes.
Harkirat it is.
So that is what an ORM is.
Khatab ghani.
Let me put this inside an async function called main.
Or maybe create user.
And let me call create user.
There you go.
As simple as that.
This will insert an entry into my database.
Let's try it out.
How do I run this typescript file of mine?
How can I run the typescript file?
That calls client dot user dot create.
By running.
## [52:00]
NPM run dev.
Compile the code.
Run the code.
Exit it.
Hopefully it did what it was supposed to do.
Let's see.
Let's go to the database.
Slow.
Slow.
Yeah.
That's okay.
There you go.
Tables.
We'll wait for it.
Let's see.
There we go.
There we go.
User's table main entry.
Username Hulkyat.
Passport 12212821.
ID 1.
That's it.
How do you delete a user?
Delete.
Where?
ID is 1.
That's how you delete a user.
How do you update a user?
Update.
Where ID is 1.
That's how you delete a user.
## [52:30]
How do you update a user?
Update.
Where ID is 1.
Set the data to be username Hulkyat2.
That's how you delete a user.
That's how you delete a user.
How do you update a user?
Update.
Where ID is 1.
That's how you delete a user.
How do you delete a user?
Delete.
Where?
ID is 1.
That's how you delete a user.
How do you update a user?
Update.
Where ID is 1.
Set the data to be username Hulkyat2.
That's how you update a user.
How do you read a user?
Find first.
Where ID is 1.
## [53:00]
Find first or find many?
Find first.
This will return you that user.
Let's see if it does.
const user equal to this.
And notice.
Console.log user.age, city, ID, password.
Automatically.
Question mark dot aya.
Because user can be null.
Or can be this thing.
User null bhi toh ho sata hai.
This ID might not exist in the database.
So types are so good.
It is telling you automatically.
Either it will have this.
Or it will have null.
If I just want the username.
I don't want the password.
I can say select.
Username.
Toh.
Then if I hover over this.
## [53:30]
It says that entry.
Or it will have a username.
This is the benefit of Prisma.
It has.
Automatically.
Automatic type generation.
This is not any.
Automatically knows.
You only want to get username.
Toh.
Of course.
User will only have a username field.
If I remove the select.
Then it knows.
It gives you everything over here.
Let's log user.
What do you think will get logged?
Is there a user with ID 100?
There isn't.
So if I run this.
What will get logged?
Null gets logged.
But is there a user with ID 1?
Yes there is.
If I run this now.
I get the user.
## [54:00]
Rather than doing mongoose.find1.
We are doing client.find1.
The only thing is.
Client is generated.
Client is generated.
Client will have to be generated from this schema.
We have to know that user is a thing.
Then you generate the client.
This schema is a client.
Client has created you know.
Whatever that created.
It has created.
The client.usr is a thing.
Client.usr is a thing.
Client.
Whatever the other thing was.
To do is a thing.
So on and so forth.
Cool.
Let's do a poll.
Did you understand Prisma?
Simple things.
This is the relationship.
This is the simple bit.
## [54:30]
Let's do a poll.
I will have to do it myself.
Simple enough.
91% is beautiful.
92% even.
This was faster than I hoped for.
Very nice.
The last thing that is left is.
That's good.
Relationships.
This will be hard.
Bear with me for 10 minutes.
10 minutes.
Prisma lets you define relationships.
To relate tables with each other.
Do we remember foreign trees from last week?
Last week what did we learn?
You should not shove everything in the same database.
If you are using SQL.
Normalize your database.
## [55:00]
Break it down into various small databases.
For example.
To do database.
There will be a users table.
There will be a to do table.
But they will be related to each other.
Here is the user ID field.
That represents.
That this to do is for this user.
This to do is for user ID 1.
So you should specify these relationships.
Upfront.
Foreign keys.
Why?
Because if you specify these upfront.
Then your database becomes very strict.
This is no entry with ID 3.
There is no user ID with ID 3.
You can't add a row over here with ID 3.
So you should define these foreign keys very well.
You should define these relationships.
## [55:30]
This represents this.
This represents this.
User ID over here.
Is a foreign key to the ID thing over here.
This is a foreign key to that.
This exists in a different table.
Why is that helpful?
That is helpful because.
Then in the future.
If you ever try to buy mistakes.
Put an entry over here with user ID 5.
And user ID 5.
It will throw an error.
That is why this is beneficial.
So.
Schema remains the same.
You just have to define the relationships.
Prisma makes a little weird.
You have to do it two places.
We are saying user can have multiple to-dos, which will be an array of to-dos. This will not reach the SQL table. Here a new to-dos entry will not come. We are just saying there is a one-to-many relationship. Every user will have multiple to-dos, which will be of type this, to-do array. And every to-do has a user ID field, where, or you know, a user ID field, which is related to this ID field, through this relationship.
## [56:00]
Every to-do is related to a user somehow. And what is that somehow? How is it related? Every to-do will have a user, of type user, this type ka. But there is a relationship between the user ID field here, which references the ID field over here. What have we said? Every to-do will have a user entry, which is of type user, which goes through this relationship. The relationship being, that is related to the ID field here.
## [56:30]
foreign key type, that is related to the ID field over here. Every user has a bunch of to-dos. Every to-do has a parent user, admin, whatever you want to call it, to-do parent.
## [57:00]
You can call it whatever you want, which is of type user. And there is a relationship between user ID field over here, and the ID field over here. Simple enough?
What did we say?
Every user will have a bunch of to-dos, of type, to-do array. Every user will have a bunch of to-dos, of type, to-do array. And every to-do will have a user, of type user, this type ka, which is related to a relationship, where the user ID field over here, references the ID field over here.
## [57:30]
That is the extra thing you have to add, if you want to specify relationships.
What have I done? User will have multiple to-dos. To-do will have a parent user.
Let's see it in action. Let's try to migrate the database. And let's see kia SQL query bunny finally.
That will give us more clarity on what exactly this does.
So, npx prisma migrate dev.
We'll wait for it to happen.
## [58:00]
Still waiting for it to happen. Let me look at kia until then.
How will we know the schema file which is foreign key?
How will we know in the schema file which foreign key user ID?
You are clearly defining the one-to-many relationship, right?
User can have many to-dos.
To-do will have a single user. That is a clear one-to-many relationship.
So, of course, this field over here is the foreign key to the user's table, referenced via this ID.
If I am doing migration in my local and then deleting the migration file, so I can get those files by
running the same commands. No, that will mess things up a lot. Never do that.
## [58:30]
Don't touch migration files after your database has migrated. You can do it,
but then you'll need to have a lot of migration issues, then you have to fix them.
So, if you've ever, if you've migrated a local database, it's fine.
But then you have to clear your database and re-migrate it.
If you try to start to fix migrations, things get very haywire.
So, never touch, if this one of these migrations has reached your database, no, never touch it.
Name for the new migration will be added relation.
Don't touch these files that have reached the prod database or dev database.
If they have reached your local database, so you know, updating them will give you local errors.
So, just delete your local database, create a new local database and then re-migrate everything.
Rather than, you know, if it ever touches the production database, do not touch these files.
## [59:00]
Do not update them, do not, you know, change them at all.
Prisma gets very finicky, then you have to either delete your whole data and re-migrate.
Or you have to fix these migration issues, which are also a pain button.
Why client needs to generate it manually?
Why Prisma does not generate it automatically during migrations?
So, it does generate it automatically also.
Like, if you migrate, if you see, I ran NPX Prisma Migrate,
then automatically it generated the client also.
But, if I'm a new developer, then I have to generate it, right?
I don't have the client with me locally and I don't want to re-migrate the production database, let's say.
So, if I'm a new developer, I will bring the code base locally, I will re-generate the client.
But, when you run migrate, by default it runs generate also, the Prisma client does get generated.
## [59:30]
We have added the relationship.
Let's look at what got added.
Alter table to do, add constraint, this is the name of the constraint, foreign key user id, the references users of id.
On delete restrict, on update cascade.
Ye, if you've done this last week, add a constraint.
I mean, they always use this syntax.
We did it a different way last week.
We would, you know, add the foreign key directly over here.
They are doing all of these, they are specifying all the constraints.
## [60:00]
But, what does the constraint say?
The constraint says, kiya, a foreign key manau.
For user id in the to do table, alter table to do,
jho to do table hai, yeha manau pa.
Ispe alter kar do, ye wali field, add a foreign key over here.
Which references, user's table ki, id field.
That is exactly what we said, kya boda tham nahi yaa pe.
Ke we created a relationship.
Notice, it did not create a new to do's column.
It did not create a new user column.
It understands this is a relationship.
It knows relationships can be propagated by foreign keys.
It just added a single foreign key, user id se, id pe, that is it.
Iska fayda kya hooga?
## [60:30]
The benefit of this is, ke now, if I go here, I can say,
kya give me the user and include their to do's.
If I now, let me add a to do to our database.
So, we have a user with id one.
Let me add a to do.
Go to gym.
User id one.
Let me add this to do over here.
And since I have described this relationship,
and they understand the user can have many to do's.
## [61:00]
I can include to do's over here.
If I now run npm run dev,
I get back the user's detail.
I also get back all of their to do's.
Now, does it use joins?
Did it send two queries?
Did it send a sub query?
It's a different question.
We can see that.
Most probably, it will send two queries or a sub query.
It will not do a join.
That's 99% sure that happens.
But as the application developer is in your life very easy,
you just have to do this.
And you know, you've got all the to do's for the user.
So, if you ever have an endpoint that needs to expose
the user's details and all of their to do's,
this is your endpoint, simply call the whatever.
Get user function over here.
So, that's pretty much it.
## [61:30]
That's how you do relationships.
Can we do a quick poll?
Now, there are many kinds of relationships.
One to many is the most common one.
But there are one to one relationships.
There are many to one relationships.
There are many to many relationships.
How do they come into the picture?
We'll discuss.
But do we understand one to many?
Sort of 90%.
Good enough.
All right.
88% per poll.
I'll do polls or your questions very soon.
930 per we'll call it.
A few things I can give you also.
Okay, try to figure out.
Okay, raw query can I get database?
See, there's very easily,
you can have some config you have to flip.
You have to pass something.
I don't know, you know, log queries.
Oh, I guess that is it.
Let's see if this is it.
This probably isn't it.
## [62:00]
Yeah, this isn't it.
But like, find a way so that you can see
the raw query that is going to Postgres.
You can learn a lot from it.
What does the raw SQL query look like?
So, you know, take that as an assignment.
And relationships are done.
These are just functions created to T22.
Last thing is expressifying it.
Like, how would you create an Express application?
With Prisma as the ORM, Postgres as the database.
You would install Express.
Great, that is done.
You would create an HTTP server.
## [62:30]
U2app.get/users, let's say.
This will return you all of the users.
So, here you have to go.
First users equal to client.user.findmany.
This will return you all the users that you have.
Await it.
Rest.json.
That's how you create the user's endpoint.
Then you might have a user for a specific ID.
How do I get all the details?
Or, you know, two do's let's say.
## [63:00]
Two do's for all the users.
For a specific user.
Const id equal to rec.params.id.
Client.user.find1.
Where id is this id.
And also select.
You know, two do's to be two.
This will return you everything for that user.
Fine.
First.
I'm just making types a little happy here.
You can also add zod in here to fix the types.
And this will give you, you know, all the details of the user.
## [63:30]
As well as their two do.
Now let me do a app.list in 3000.
Let me run the application.
If I go to slash users.
What do I see?
I see one user exists.
If I go to slash users slash one.
Or slash user slash one.
What a hit point.
Sorry.
To do slash one.
It crashes.
So, yeah.
The one thing about them is.
Prisma does a lot of checks up front.
When I say string pass.
Because rec.params.id will be a string.
That is what is the type error here.
So, I pass it a string.
## [64:00]
It's not going to happen.
So, here I'll convert the string into a number.
You can do this.
You can do parse int of id.
That is fine.
And then I should.
This will not crash.
Right now it crashed.
Because it was expecting a number over here.
I gave it a string.
Because rec.params.id.
It wasn't an integer one.
It was a string one.
Let's try it one more time.
Refresh.
And now you will see I get the user.
I don't get any users details.
Let me do that also.
Okay.
I would like to include username.
And you know, whatever.
Password, let's say.
Now if I start it.
## [64:30]
I see the user.
I see the username.
I see their password.
That's how you do it.
That's how you.
X-Specify.
Up is my application.
Generate the client.
Create the X-Spec server.
Add your endpoints.
Rather than doing mongoose.find1.
You are doing client.find1.
User.find1.
Client.todos.find1.
So, it's simple as that.
There are a few more things.
Like pagination.
How can you join?
Someone asked that.
How do you do many-to-one relationships?
One-to-one relationships.
Or one-to-one relationships.
Things like these.
Or one-to-one relationships.
That's a question for another day.
Maybe tomorrow.
But Mota, Mota.
Do we understand this?
Let's do a quick poll.
## [65:00]
Is there anything else that we have for today?
Oh, that's last slide.
That is it.
I'm going to open Q&A for a bit now.
But if you understood everything, this is all you had to do.
The difficult things, as I said, we can explore right now.
What does the query look like under the hood?
The SQL query.
How do you do different types of joins?
How do you do many-to-many relationships?
Or many-to-one relationships?
Or one-to-one relationships?
Limit, pagination, offset, things like these.
So, those are things we can discuss.
## [65:30]
We'll also do them tomorrow.
But first, let me look at Q&A and see.
Any questions until this point?
Is there any speed difference between Prisma and Drizzle?
Great question.
It's probably documented somewhere.
There shouldn't be too much.
The SQL query under the hood that's going to the database is what matters.
Now, it might happen.
Okay, Drizzle enforces joins.
Prisma does not enforce joins.
So, in that case, of course, one of them will be slower,
based on if they're generating different queries.
But if both of them are generating the same queries,
it'll be a very minuscule difference.
Like, going and talking to the SQL server takes most of the time, right?
Generating the query doesn't matter.
So, it shouldn't be too much different.
I am creating a CMS clone.
I want to create a WebRTC in it.
## [66:00]
If you're using something like LiveKit for WebRTC, it'll be very easy.
If you're building WebRTC SFUs in-house and really hard.
If you're using some open source SFU, that'll be a little easy.
But, you know, deploying it is hard.
So, basically, V1 should be very easy.
Use Pion or MediaSoup, one of these.
Or, if that gets too difficult, use LiveKit.
If you're saying, if it says countries database, a lot of times, this happens.
Neon has troubles from certain Wi-Fis.
I've seen this.
If I connect to my VPN right now, Neon will start to reject my requests.
When I was in Paris last time, when I was doing this class, you know, in Koh2.
Same thing.
It would not connect.
From certain IPs, it doesn't connect.
So, you know, just try changing your IP, your network should be fine.
All right.
## [66:30]
Seeding, oh, that's a good point, actually.
How do you seed data is also a good point.
For example, if you go to prisma/seed.ts in CMS, it lets you seed data.
What does seeding data mean?
If a new developer comes to your team, they will migrate the database.
That is fine.
But there will be no initial data in there.
If you've ever set up CMS locally, you will see some initial data in there.
Some users, some courses.
That happens through this seed.ts file.
So, one thing you can do or should do is in your Prisma, create a folder create seed.ts.
And here, write some code.
For example, you know, function create dummy users.
## [67:00]
And, you know, here, just do something like call create them users.
Import.
How do you put client here?
Oh, yeah.
So, basically, import Prisma Client.
Format Prisma Client.
Const Client equal to new Prisma Client.
Client.user.create1.
Create username.
Age 21.
Password 123123.
City.
Delhi.
So, just create this, you know, top-level file that creates a user.
## [67:30]
And then maybe create some to-dos.
I think.
To-dos.
Create.
And then, you know, description.
Go to gym.
Title gym.
Done.
False.
So, like, put a bunch of data in here.
So, that whenever a new user comes and tries to run this, they can run npx prisma db seed.
I think you have to do a few things though.
You have to add this to package.json.
## [68:00]
You have to add this to package.json.
You might have to add tsnode as well.
So, like, npm install tsnode at type slash node.
And then, if you do npx prisma db seed.
As it is saying, running seed command, tsnode something.
And then, it failed for some reason.
Let's see what the reason is.
Uniqueness constraint failed or username.
My database is already user with hakirat hai.
So, let me know.
So, when a new person comes and they seed the database, the database will be empty.
My database already had an entry for the user hakirat, which is like failed.
Let me run it and it says the seed command has been executed.
So, you are able to seed the data.
So, when a new developer comes to your team, clones the codebase and runs this command,
## [68:30]
they see some data in there.
That's what happens in CMS.
You start CMS, you see a user in there.
You see some courses in there.
You know, all of these courses will be seed by default.
So, in the dashboard, you are able to run with some data.
That's what seeding is.
When it is open and the website stops, there is no network.
How is it done?
I don't think that's in 100x devs.
Like, I'm pretty sure you can see the network logs in here.
Network.
Yeah, we have not done anything like that.
You can go through it.
It might happen on kira.classes.co.n.
It's very easy to do.
Like, figure out if the console is open.
There might be some event.
If that happens, refresh the person or something like that.
How can we store hash date password database?
## [69:00]
That has nothing to do with the database, right?
We do an npm install bcrypt.
After this is done, you, whatever, import bcrypt from bcrypt.
And yeah, you know, whatever the user's app.post, it's user.
const username equal to rec.body.username.
const password equal to rec.body.password.
const hashed password equal to bcrypt dot whatever, you know, hash.
Give it the raw password.
The number of rows.
And then in the user's table, do a client dot user dot create.
## [69:30]
Username is the same.
But the password is the hashed password.
So that has nothing to do with the database.
That happens over here.
Database has nothing to do with hashing the password.
That happens outside.
Funny.
Can I get opportunity form list link?
It's in cohort to discord right now.
It'll come here eventually.
Alright.
Seems like no more Q&A questions.
So I'll just open chat now.
So let's do the chat questions now.
## [70:00]
Any questions guys?
Alright.
Go to last week's class.
We've discussed joins last week.
Next week.
Great question.
Probably next chess.
Next week.
Tomorrow.
Some things in Prisma might be good to add.
But not more than 30 minutes.
So we can probably start next chess tomorrow.
Which is great.
That means by next week we'll be able to finish next chess.
Which means projects are coming.
Out of topic.
Bcrypt and Argon2 which is better.
Most people use Argon2.
Surprisingly.
Bcrypt has some compatibility issues.
I know recent video of mine you might see K.
It was not working well.
I don't know with what.
But I had to create my own library that had the same schema as Bcrypt.
## [70:30]
So Argon I've seen used in most places.
Can you do a quick recap of migrations?
Can you skip migration?
Can you quickly recap migrations?
Yes.
So whenever you have a full stack application.
Initially you have a user's table over.
Let's say you're creating Facebook.
Then you added a social network.
Take care.
Then after one year you added messaging.
Take care.
Then after one year you added games.
So the schema changes over time.
Migrations.
Let you keep track of.
Kase kase table change.
Over time.
Initially the first time the application was created.
Facebook was created.
Only user's table was there.
Then after a few days they realized.
Okay.
We are going to support to do.
So to do's table is there.
## [71:00]
These are called migrations.
Your database is migrating with each one of these commands.
It's a good thing to have these migrations in a single place.
So that.
So he doesn't have to figure out and ask other developers.
He doesn't have to ask them.
He will run all of these commands again.
Good to go.
That is why you need migrations and that's what they do.
Was I not recording?
I was.
Not just working with VoIP.
Oh boy.
## [71:30]
How bad do I get to know call is being ringed?
Yeah.
Oh boy.
This takes me back.
I have not worked too much with VoIP.
I have always been interested.
A lot of clients would ask for it.
But I would just throw my hands up in the head.
I think you could be wrong.
But VoIP and WebRTC both have this initial challenge.
Once you get the other person's SDP, you can talk to them.
I think VoIP also has SDPs only.
But you have to initially send the SDP to the other side.
So.
There is this Node.js project only that I have used to use.
Let's see.
Node.js wipe.
Voice over IP protocol for people who are wondering.
If you ever join Google Meet via your phone.
## [72:00]
That uses wipe.
But it's like really hard to do.
And you know something I've never done honestly.
But I think.
If you're doing it yourself basically.
You have to somehow signal the other guy's SDP to yourself.
How that happens is you know.
Out of IP grid.
But I'm always interested.
If you find something you'll let me know.
I also want it to.
Would love to see.
Or you know create a WebRTC call where I can join via my phone.
That'd be pretty cool.
Alright.
Why is it recommended to install Prisma as a dev dependency?
Because most of the things that it is doing.
It is doing at dev time.
When you're developing.
You are migrating your database during development.
You are generating the client during development.
## [72:30]
You are using TypeScript during development.
So when you use something during development.
It is a good idea to put it as a dev dependency.
You don't use TypeScript during running.
You run JavaScript code.
You don't need a TypeScript dependency over there.
That is why.
Prisma you don't need when you're running your code.
You need the Prisma client.
But you don't need Prisma when you're running your final code.
That is why it's good to have as a dev dependency.
How to connect Prisma with PGAdmin?
Oh, pretty easy right?
PGAdmin may just put this.
Prisma has nothing to do with it.
Open PGAdmin and put this database URL over there.
Put this database URL over there.
## [73:00]
Let me refresh the password as well.
What does it mean to say that dev environment is down?
Isn't dev our local machine?
How can it be down?
Can migration be reverted?
If not, how to fix this mistake?
Great questions.
So two parts to your question.
The first part, dev is not local.
That is local.
When you're running it locally, it's called local.
Then there is dev, there is staging, there is prod.
So these are three environments.
Basically, we have projects.handexfs.com.
We also have staging.projects.handexfs.com or staging.placement.handexfs.com.
## [73:30]
Everything has a staging environment.
Why?
When people are committing to the master branch very actively, it should go into the staging environment.
So if staging is down or dev is down, it means that staging is down.
The current commits that have been made in the main branch, they have brought staging down.
So you should not merge the current changes to the production branch.
If you go to CMS, there is a main branch.
If it reaches here, it should reach staging.app.handexfs.com.
I don't think this is set up or not.
But ideally, it does reach here.
So which commit is here, they reach our dev environment or staging environment.
But if a commit over here breaks something, then staging will break.
## [74:00]
We will say staging is down or dev is down.
And whenever we fix it, in the next commit, then this will come back up.
Production branch, when something happens every one week, then it reaches app.handexfs.com.
Staging, every commit on main reaches here.
Deploy over here.
Production, every once a week we deploy over here.
That is what it means that dev environment is done.
What is the second question?
Migrations can't be reverted.
You can undo them.
For example, if I, you know, whatever, schema.prisma.
If I added a new field here called age, it is here.
Migrate it.
I can remove it and re-migrate.
## [74:30]
Bunch of Notion docs.
All right.
A real-time WebSocket chat application has been made by a friend here.
Hosted on, oh, franked on herself.
Why?
Very cool.
Love to see it.
Let's chat.
That looks decent.
Love it.
Some doubts.
Oh, just look decent.
Your profile is decent.
Let's see.
## [75:00]
Cgp is also decent, bro.
Okay.
How do I communicate this?
So, I'll just keep this open.
I'll share it with the HRZ.
They'll talk to you.
You can go from there.
Although, you know,
you could body opposite anything.
I'll go.
But, you know, yeah, profile is decent.
So, you know, you might get somewhere.
I'll go to Sydney or London or 12.
Oh, I have no idea, bro.
I'm not going for US because visa restrictions are also expensive country.
Yeah.
Sydney is where most of my people go.
So, I've heard it's decent.
## [75:30]
But now they're putting a bunch of restrictions.
I don't know.
So, you know.
But do it, yeah.
Sydney sounds good.
That's what I would take for you.
Take a decision yourself.
Sydney is probably cheaper than London also.
What happens if I delete a random migration file in Prisma, then how do I keep track of data?
You are screwed.
You can regenerate the Prisma files.
There is a way to, you know, recover Prisma files as well.
If you delete them though, I don't know, man.
That might lead to, I mean, one thing you can do is delete everything.
And then you re-migrate your database from scratch.
Like, open database, copy, backup, delete your database, re-migrate everything.
It will generate a new fresh file, init file, and go from there.
That is one way to do it.
That's how we had done it once.
But Prisma gives you ways to clean up migration if this happens by mistake.
But generally, try again, this doesn't happen only.
## [76:00]
Are schemas inversely proportional?
Like, can we get users data, users to do, so we can get, yes, you can do that as well.
So if I do, cons to do is equal to, client.todos.find, first select user2.
So this will give you the to do's as well as the user's details.
Try to change machine with network as well, what is the issue?
Oh, okay.
Let's create an issue.
New issue, bug.
## [76:30]
Something is up with week seven.
Someone might have touched the database or something.
I would assume that's what went wrong.
And where's AK?
He's taking a break right now.
Oath, please.
Oh, okay.
Sure.
I'll take note.
Oath.
There's a blog post.
I'll find it and, you know, take you through it.
It's very nice.
Done, done.
I was going through, especially that it's an object data modeling tool.
Yeah, I have no idea.
It's like in jargon that I've also learned.
It's an ODM.
## [77:00]
It's not an ODM, it's an ODM.
I have no idea what an ODM means.
I've heard about object document mapping and objectation mapping.
Like, oh, it's not even an ODM, it's something else only.
Object data modeling tool.
Like, I can just guess from its name.
Object data modeling tool.
So, you know, something that lets you map objects.
You can see, I get it.
So, yeah, I have no idea why they call it an ODM.
It has features very similar to an ODM, right?
Abstracts all the complexity of connecting to MongoDB.
There's no need of migrations in Mongo because it's schema-less.
So, yeah, I always assume it's an ODM.
But yes, it's technically an ODM.
What that means, God knows.
What is the difference between normal join and full join?
And this is something.
## [77:30]
Normal join versus full join.
Normal join versus full join.
What is a normal join?
We discussed inner joins and full joins.
Oh, it's the same thing we discussed last week then.
Yeah.
So, basically, let me show you SQL.
There are four types of joins that you can do.
One of them, I'm assuming what you're calling is a normal join.
And then there's full join.
So, normal join is inner join.
Join or inner join mean the same thing.
If I ever write select * from users join to-dos.
Or if I write inner join here, they both mean the same thing.
## [78:00]
Inner join mean what happens?
Do no where there should be an entry.
Only if there is an entry here and here, does it finally appear in the final output.
But full join mean, even if it is in one place and not in the other place, it appears.
If there is no to-do for that user, you will still see that user in the final entry.
To-do rows will be empty.
And similarly, if there's a to-do which doesn't have a user.
You can even say because you have a foreign key constraint.
But let's say there's a to-do that doesn't have a user.
If you do a full join, that to-do will appear in the final output set.
If you do an inner join or a normal join, then it will not.
All right.
Let's see interesting questions you have here.
Done.
## [78:30]
Brain readouts.
I have built a website generating a shareable link.
Another user generates a hash, gives it a friend.
How should I make a frontend so that you can access the brain?
I was thinking of making a new page.
That is correct.
And the frontend getting the...
That is correct.
That is one way to do it.
Don't have it as a query parameter.
Just have it as a link.
Slash brain slash share link.
That's good.
Atom.
Since we haven't used atoms up until now, we require the future project.
Can you set some projects?
Yeah.
If you want to use recoil at all, good idea to do it right now.
It gets a little finicky when you're doing it with next years.
Because it needs to run on the client.
But next year is the server side rendering.
## [79:00]
So I think one thing you can add is a global atom called config.
That let's say you update things like dark mode on here, light mode on here.
You have the font size that the user wants to see on your second brain application.
So make all of these configrables.
Put them in an atom so that everywhere you need font size, you get it from the atom.
That's one thing you can do.
The assignments are great for learning stuff.
But could you set some projects which make...
Based on knowledge of up until now, sometimes it gets overwhelming.
I tend to forget things.
Yeah.
What would be a good project at this point?
Probably a simple one only.
Paytm from Cohort 2 is actually pretty decent.
So you can try that.
Or e-commerce is on very similar lines.
But you know, don't build e-commerce clones.
## [79:30]
Maybe video.
But there's a lot you can do in e-commerce clones.
For example, when someone is buying that resource.
So this is a very complicated channel thing.
It sounds easy, but it's not.
Because if you only have five t-shirts available and 10 people are buying it at the same time,
how do you make sure you know if I can buy it and you don't give it to 10 people?
Things like these get a little complicated.
So maybe try building an e-commerce app with strong focus on this.
You can't ever make your inventory negative.
If there are five t-shirts you have, only five people can buy it.
Six people will not be able to buy it.
Are there any extensions for Pisma like in Neovim?
I would assume.
Not that I'm sure of.
Not that I know of.
There might be someone might have done something.
All right, when we will use UPR debt money doesn't receive shock keepers.
## [80:00]
Is that because Paytm?
Or haven't bind with the transaction?
I'm assuming you're asking,
if you don't see the transaction on the other side,
reflected it's mostly the bank that's not telling Paytm.
Because Paytm doesn't have to do much.
Banks are slow, archaic and you have to do the real transaction.
So you know, I would assume it gets stuck on here.
But I don't know exactly what you're asking.
Where is the transaction?
You know, what specific error case are you talking about?
It's when it's saying it's stuck right now.
Is it that that you're asking?
Or sometimes you send, but the acknowledgement doesn't come on the other side.
Is that what you're asking?
How much data access do we have in the industry?
How much leverage can we refine data?
Is code written 10, 20 years back?
## [80:30]
What does that question mean?
How much data access do we have in the industry?
Have or in industry, how leverage we have to refine data?
Oh, okay.
I'm assuming your question is code is very old.
How much can you change it?
Long story short, you don't change it much.
The systems built, you can work with them.
It's very hard to do revamp or change schema.
Make it better.
Everything is very slow moving.
So join may table create.
Create a class about using ORM, ODM necessary.
It's not necessary.
It makes your life very easy.
So you should do it.
It's not necessary.
Nothing is necessary.
You don't need NodeJS.
You can create a Java application.
It's not necessary.
It's a good thing to do.
So, you know, that's the answer there.
## [81:00]
Why a hydration error infects next year's application?
Is it completely fresh?
Yeah, there you go.
I know what the error is.
Oh, you have to look at a code.
But basically, you probably have some client or server component,
which is getting access to things like, you know, date.now.
Or you're doing something like this.
It's clearly telling you basically.
Okay.
This hydration error comes when the thing that is rendered on the server
is not the same as the client.
And you are creating a date application.
So I would assume somewhere in your use effect,
you are creating a new date,
which renders separately on the server and the client.
That's why this is happening.
So put that inside the use effect of, yeah.
Put it inside an effect.
Effect will only run on the client.
Wherever you're doing this.
Wherever you're using date or date.now,
## [81:30]
don't use it directly in your component.
Use it inside a use effect.
That should fix it.
But yeah, totally makes sense why it's happening on this.
A website like this.
We'll talk about this.
Why do hydration error comes in next year?
But long story short.
Next year renders things on the client and the server.
So if you ever call date.now.
So server and client are different.
And it's telling you clearly,
server and client are very different things.
So you've done something weird.
So the weird thing that you've done is,
you've rendered the date inside the component somewhere.
So client and server is giving you a hydration error.
Done this one.
Alright, we'll do one more round and we'll call it.
## [82:00]
Alright, all of them.
I've not decided on any project, but I can do Zoom.
Like there's no, whatever is a challenging thing we'll do.
It was actually pretty simple.
But we'll do it for, you know, because I've mentioned it.
But we'll see.
I haven't decided on projects.
Happens very ad hoc.
So we can find something like that.
Why don't we get a complex query from Prisma to run,
so that we have to run multiple queries?
Why don't we get a complex query from Prisma to run,
so we don't have to run multiple queries?
Oh, I'm not saying it runs multiple queries.
## [82:30]
It might run a subquery.
It doesn't do joins.
Which also I think they've changed.
There's a way for you to flip for two joins.
But why is it a different question?
Like, you know, they decided to go with this route.
If you're querying.
There are also, joins don't make sense always.
Sometimes they make a query really slow.
No black or white answer as to whether or not you should use joins.
They don't do it.
And that is fine.
If you feel your specific use case, you need joins.
Or you need, you know, specific queries.
You can always run a raw query in Prisma.
Prisma lets you run raw SQL queries also.
So you can run that and, you know, make it a little easy.
How to make notification system just normal sockets?
Or you should use queues if you're creating notifications.
It's a very standard use case.
You need queues.
## [83:00]
You can get overwhelmed with a bunch of notifications.
You shouldn't, you know.
You should slowly, slowly process them.
Not all at once.
There is no way to automate it.
You can add it to your CI/CD pipeline.
Any time the schema of Prisma has changed.
In the CI/CD pipeline, new migrations are created.
And, you know, auto-commit it to the repository.
Automatically, the database is migrated.
Although, generally, it's done manually only.
Because it's a very risky thing to, you know,
do anything like this in a CI/CD pipeline automatically.
So, you don't do this too much.
Give some Gleam server headaches just off-site for people.
We'll see.
Deciding the location yet.
Still up in the air.
Have decided.
Any other?
Okay, I'll answer that.
## [83:30]
Python dev.
Should I deploy to EC2?
Yes.
Or, you know, yeah, your own VM.
You can do, yeah, if you can't spend it, definitely don't do a cell.
It'll take you less than an hour to figure out how to deploy to EC2.
I'll also probably, hopefully, have DevOps videos out soon.
So, you need to go from there.
What are microservices?
And, well, we'll learn about that.
Also, hustling with projects and making content responsive design.
Hmm.
Microservices are basically, you know, you don't have a single big backend.
You divide it into various parts.
For example, you know, good example might be,
you have a separate authentication system.
Is this a user?
Is this an admin?
How much access does it have?
Are they accessing the wrong endpoint?
And then, you know, some to-do services actually doing the to-do checking.
As Abhidh Bhani said in, you know, his meetup here,
that monoliths are default.
## [84:00]
Microservices need a reason.
So, you don't need to divide your application into multiple applications,
unless there's a reason.
Reason being, you know, you need something that's only available in Golang.
So, in that case, you need another microservice written in Golang.
But usually, a single code base hota hai.
Maximum, two code bases hota hai.
One for HTTP, one for WebSocket.
But beyond that, if you're breaking down, you have to answer why.
Why are you breaking down into various services?
And if there's a good reason that you do it, then microservices
is basically a bunch of services that you're creating.
A bunch of Node.js processes that you're creating.
We'll learn that probably during, you know, 1-200.
We can't do one project where we'll break it down too much.
You know, create a lot of microservices.
Just to, you know, understand what they do.
Responsive design.
I'll get, you know, cash out food or something.
I can do it myself also.
## [84:30]
Like, I hate doing it.
So, we'll see.
You know, back burner, not important right now.
Today, we'll go to GitHub.
How do you want to use it by email in the future?
Oh, if you ever go to CMS today and try to clone it.
Agar aap yeh repository ko architrape me clone karte ho.
To yeh migrations hito hai, jo aapke local database mein jayenge.
You will create a fresh database.
These migrations will go into that fresh database.
That is how you will be able to run CMS on your machine.
So, that's how they are used by other people.
We need to keep updating migrations ourselves.
Okay, answer that one.
Have you decide?
Okay, answer that.
Cool.
Notion docs.
You mentioned last week of referral, but I haven't received any HR yet.
I know you're on Twitter, right?
## [85:00]
You messaged me with Twitter also.
Yes, I haven't forwarded your email to HR yet.
I can do that today.
It's easier to open with, I know.
Doesn't work for me though.
Sargam fixed it, but then it broke again.
I'll figure it out.
Is there any reason you haven't deployed or launched your own
Indie web developer?
I don't have time yet.
Good luck, though.
How do you know so many experiences?
You do things so many times.
So, that's how you get comfortable.
Why do you actually use to do as a consultant?
Oh, what did you?
Oh, it's a lot of building the same thing for everyone.
It's a lot of copying, pasting code everywhere, if I'm being honest.
And you know, feeling very proud about it.
## [85:30]
But you know, don't copy place from one client, even though you do.
It's mostly, you know, you have a lot of expertise in one thing.
For example, you have created Express applications 20 times.
Now, let's say no one in the world can create Express applications.
And there's a boom of Express.
So, you know, what takes you five seconds will take, no one else can do.
So, it gives you a lot of power.
So, it's a lot of, you know, a lot of reach out to the Aten, you know, you pinch them.
Very difficult.
So, you know, $200 an hour.
And they're like, okay.
And then you copy paste your code, do it in five hours, bill 20 hours and you know, make money.
What diet?
Yeah, I'm not the best guy.
I'm not following, you know, yeah, not the best guy to ask this.
Very bad diet.
Very, you know, family isn't here.
## [86:00]
So, ordering a lot of Super 30.
No, I wish I could give Gunas.
By the way.
Okay, cool man.
See you.
All right.
How do I preview PDF or any other format when someone uploads?
There are PDF viewers, but generally if someone uploads a PDF, you convert it into images.
You decompose it into various images and that is what you render on the front end.
But there are, you know, PDF.js that let you render PDF on the front end.
It's very incompatible with mobile devices.
So, generally it's a good idea.
It's a PDF upload query.
Break it down into various PNGs and store it in your database.
Show the PNGs.
How do we upload any files?
There are good ways to do it, bad ways to do it.
Bad ways to do it is use something like Malter.
And you know, from your backend upload it to S3.
Good ways to do it is generate pre-signed URLs and let the user upload directly from the front end to the server.
## [86:30]
All of these things, great questions, that I'm putting in a very long doc.
Which has like 100 of these standard things, standard way to do this.
Whenever that comes, you know, you'll find them there.
That's how the user can upload directly to your object store.
And that's how you do it.
You avoid the standard approach of using Malter on your backend and you know, uploading from your backend.
Is there a way to parse the content of a PDF?
Yeah, PDF.js will do it, give you all the contents, send it to an AI.
It's finicky though, like PDFs are very weirdly written, so you know.
Did you leak your API QR phone numbers on YouTube?
I think I might have from time to time.
I don't use Neomium at all.
Which website we're using for AI-generated images now?
They're all manually generated for the moment.
Can you push this code on GitHub?
## [87:00]
Okay, few people asked this.
So let's do it.
Now I think we're at week 18.
So week 18.
Ah, it's private.
Week 18.
Prisma.
Public.
## [87:30]
That's done.
Okay, I've committed it to the 100x.coho3 repos.
All righty.
Done.
Got my peer-emergence CMS.
Got it very cool.
Let's see.
What did you do?
Oh, nice.
That's pretty cool.
How do you filter?
Did you break the title?
Because it was happening at the same point.
I don't know.
But we'll see.
But good work.
How do social media posts work?
And like and dislike system.
I'm supposed to save the state update and update it on the front end and the back end as well.
There's going to be a lot of requests.
I'm sending requests to update like on the post.
## [88:00]
Yeah.
So a few things.
This is like very challenging, right?
Why?
Because when you send a like, then you can put it in a table.
You can have a likes table.
You can have a table called likes.
Which will have user id and then post id and you know, has liked.
So one user comes, you'll add one.
User id one on post id two has liked.
The problem here is what?
If you want to see the number of likes, then you have to query this table.
Go through all the rows and figure out.
So usually there are two tables.
There's, you know, the likes table.
Then the like count table.
And your hand page is just that post id two has 10 likes right now.
## [88:30]
So you have to make sure whenever you do this update, you do it in both the places.
You use a transaction so that whenever a new entry is made over here,
then you know, this goes up in the same transaction.
If one of these fails, both of them revert.
Is that too many database requests?
I don't know.
Do people like post too much?
Probably.
So yeah, there are like standard ways to, if you know something is happening in bulk,
then you have to slowly send it to a database.
There are like standard things like ETL pipelines or, you know,
throw it into a queue, slowly pick it up from there and put it in bulk in the database.
But you know, this is the difficult, not the difficult, but you know,
the thing you have to think about.
Okay, should I have a separate table?
Because you need this table.
This table will tell you whether or not this person has already liked.
So if only the people who are in here can dislike, other people can't.
## [89:00]
So, you know, that's why you need this table.
But this becomes very expensive in the gateway.
You can get me the number of rows in here.
That is why you need two tables over here.
Okay, what's your second question?
For the post schema, Google have found that I have to include a unique id for every post.
That's just this id, user id, post id.
What do you mean by post schema?
I don't know.
I'm assuming you mean second name.
And id, unique id is this only.
Post id, user id.
That's what they're talking about most probably.
Let me know if not.
All right.
Done that one.
Oh, no.
This one's done.
EVM and TISOs.
## [89:30]
I have done some token projects.
Currently, companies are going to program.
My company is launching a couple of projects.
I want to learn trust.
But the web 3.
Slow, I watch.
Yeah, exactly.
Formal YouTube on YouTube happened to the comments.
Some people are selling a course for lesser price.
And things will take them free.
Share the links.
Okay, I think you.
Oh, I got your message yesterday on WhatsApp.
Yeah, let's talk.
So do you have any questions?
Currently, resources about Anchor.
Currently, yeah.
Yeah, so that's you have.
Honestly, whatever you need for Anchor in Rust is already on YouTube.
So I have two videos on YouTube on Rust.
Probably the first.
You need both of them.
First and second one.
Second one discusses lifetimes, which is fairly common in Anchor.
But other than that, Anchor is not too difficult.
It actually makes your life very easy.
What's difficult is writing raw Solana contracts.
## [90:00]
But if you understand the data model, which you may or may not,
because you're saying you're an EVM developer before.
You understand PDAs and how data is distributed in Solana.
If you understand that, then writing Anchor contracts is easy.
Go through Rust Studio 1, then Rust Studio 2.
Then create a simple, you know, I don't know, escrow contract.
Yeah, create a simple escrow contract.
That's a good starting point.
Then move on to, you know, I don't know, whatever you want to build.
Maybe go through the token program next.
So step one, Rust Studio 1, Rust Studio 2.
Create a simple escrow program.
Go through the token program on Solana and then go from there.
If you're not going to talk about it, then we can talk.
I think this is a good strategy.
So I think you'll be sorted.
You'll figure out what's happening.
## [90:30]
All right, this is done.
I'm not getting A, B in request body.
You are using JSON.
I can't see anything wrong here, honestly.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
## [91:00]
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
All right, send requests.
Hey, you are right, what the fuck?
Oh, you're probably doing what I'm doing.
You're most probably not selecting JSON over here.
What this does is, it adds a header.
Specifically, you know, content type header.
Yeah, you're missing this.
You're not sending content type applications here.
You're missing this.
You're not sending content type applications here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
I can't see anything wrong here.
All right, send requests.
Hey, you are right.
What the fuck?
## [91:30]
Oh, you're probably doing what I'm doing.
Here I can't see anything wrong here.
There you go.
You're most probably not selecting JSON over here.
What this does is, it adds a header.
Specifically, you know, content type header.
You're missing this.
You're not sending content type application JSON.
Or if you're in Postman, you're not selecting JSON over here.
That's probably what I'm making.
Express.json only knows you've sent JSON
if you've sent this in the header.
I don't know if I'm sending JSON.
So you're probably not doing that.
That's what's causing it.
All right.
Oh, so here.
Oh, you are adding content type though.
Yeah, now I don't know.
This looks right.
Oh, what the fuck?
Bro, what the fuck?
Seriously?
## [92:00]
Who's Boidy?
I hope you got it.
There's a typo in your code.
Done, done, done.
All right, cool guys.
We'll call it here.
Interesting long class tomorrow.
We'll do a little bit of Prisma.
Then we'll probably start SSR.
You know, make foundation for next year.
Next we'll do next year.
Cool.
I'll answer two more questions.
I'll call it.
Which model do you use for that image?
I don't know.
Someone else did it.
He used Comfy for sure.
He was touching me.
So why would he tell me?
And what else?
Okay, same one.
All right.
Cool guys, we'll call it.
I'll see you guys in the next one.
Bye-bye.
