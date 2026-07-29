# (Extra, Not for Beginners) | AppX Schema Designing | [100xSchool Offline Lecture]

## [00:00]
All right, schema design.
What happened tomorrow?
Okay, got it.
Okay, so that's what we're going to continue.
Shad scene? Shad scene?
Did you understand?
Tailwind?
Tailwind.
Okay, so what we're going to do is we're going to forget what we're going to do.
We're going to continue and then we're going to get a lot of 4-5 sites,
and we're going to get a schema design.
Because we're going to get a schema design.
## [00:30]
We're going to get a schema design.
Okay, so which websites are going to be able to get a schema design?
Instagram.
It should be simple.
If it's linkedin and x is the same, x, linkedin, instagram are all the same, but okay.
What else?
X-list.
X-list.
We're going to get a lot of jobs.
And what are the good other...
I mean, Blinkit. Blinkit is good.
Blinkit would be a little tough.
What else?
Apex.
Apex is really good.
B2B products are good.
WhatsApp.
WhatsApp is good.
Spotify is good.
## [01:00]
Spotify is the same as YouTube.
Anything else?
We'll start with these 5.
Apex is the most difficult.
Apex is a parent company that a lot of other small educators use for creating their websites.
So my website that is akidat.classx.co.in or even if you go to 100xdevs.com both are sort of maintained by back-end.
Its front-end back-end Apex has been hosted.
Rozhgar with Ankit.classx.co.in, same thing.
If any of you are an educator who knows the name of Apex, such as Ashu sir, scienceandfun.classx.co.in and if you listen to Rohith.classx.co.in and if you listen to Rohit.classx.co.in and if you listen to Rohit.classx.co.in and if you listen to Rohit.classx.co.in and if you listen to Rohit.classx.co.in and if you listen to Rohit.classx.co.in and if you listen to Rohit.classx.co.in.
## [01:30]
So see, these are all websites are making a lot of people. One Apex is building websites for a lot of people. Does that mean they are doing separate schema design for a lot of educators? Probably not. There are 5-4 educators. If someone comes to a new educator, it will be on-board. That basically means that...
Okay, let's take a minute. That basically means that something is probably the back-end is the same, front-end is the same. It's not the same. But it's the same. Data-based is the same. It's probably not the same. So there are a lot of challenges in building something like this.
## [02:00]
These are known as multitenant apps. Multitenant apps or multitenant websites.
I mean, you are making a lot of people for end websites. What are other good examples of multitenant apps?
Shopify. A classic example of Apex. Apex is just called Shopify. That's all the Apex. Shopify of educators/creators. Shopify is one. What else?
## [02:30]
Even Vercel is a multitenant app. Because one person comes to their work-space. Then they can do 10 things. Then the second organization. Every organization is big.
They can be a different front-end. They can be a different front-end. They can be a different front-end. I'll do all the deployments on Netflix.com.
I'll do all the deployments on Netflix.com. You'll do all the deployments on Netflix.com.
Discord.
Discord.
They are true. I mean, these are debatable.
CMS is a very good example. Like, college CMSs.
Like, if you go to IIT.com or IIT.com.
You can go to IIT Bombay.com. Front-end same thing. Back-end same thing usually.
All of the IITs are one of the companies.
## [03:00]
There are many colleges. School CMSs.
All of the parent companies are the same.
They are the same. They are the same product.
There are a lot of challenges in the database schema.
Challenges like, you know,
I'm going to own it. I'm going to own it. I'm going to own it.
I'm going to sell it on my GoDaddy.
I'm going to own it.
I'm going to own it.
So, I'm going to own it.
I'm going to own it.
I'm going to own it.
I'm going to own it.
I'm going to own it.
Before that.
Everyone understood the product.
What do you think?
When a new educator comes to it,
what do you think?
When a new educator comes to it,
there is a website like admin.appex.co.in
## [03:30]
When someone comes to it,
he takes all the details of it.
His name is Vohra Classes.
His name is Vohra Classes.
His name is Vohra Classes.
His name is Vohra Classes.
His name is Vohra Classes.
His name is Vohra Classes.
The website is ready.
It's basically a bunch of clicks that someone does
and the website is ready.
That tells you
that it's not that every website
has a different server.
It's not that every website has a different database.
It's not that every website has a different database.
It's not that every website has a different front end.
It's not that there is a new educator
so he's developing a website.
It's just one website.
If you look at it,
if you go to it,
go to it.
If you go to it,
you will go to it.
But if you go to it,
you will go to it.
If you go to it,
## [04:00]
you will go to it.
If you go to it,
you will go to Vohra Classes.
You will go to it.
You will go to it.
You will go to it.
You will go to it.
If you go to it,
you will go to it.
Look at it.
The colors are a little different.
But other than that,
the layout looks very similar.
If I go here,
is there a difference between them?
They look very different.
But you can clearly tell
that the front end code is the same.
There are 5,000 websites
that are the same.
So the fact is that
there is a single React code base
that is handling all of these.
But it appears different based on the dummy.
If you are on Science and Fund,
## [04:30]
there are courses on Science and Fund.
If you are on here,
you are on here.
So the fact is that
the front end code is the same.
The database is debatable.
We will get there when we get there.
Actually, we have to get there.
So effectively,
if you open Apex and GitHub,
what would you expect to see over there?
You will expect to see a front end.
So you know,
Apex or you know,
admin front end,
Apex admin back end,
and you know,
client front end,
and client back end.
This admin is internally used.
We will see this scheme.
And then client front ends.
Next question is,
database.
What is important question is,
if you know,
Apex,
## [05:00]
I am and Ashu Sar,
you know,
two educators,
and you have to log into me,
and they have to log into me.
So is there a single user's table?
Where there is an ID,
there is email,
there is password,
and then there is probably educator ID.
Hakeerat96@gmail.com.
123123.
Educator ID,
1.
And then I have also logged into Ashu Sar's website,
with the same email,
but maybe a different password over there.
I don't know that it's Apex.
I don't know that it's Apex.
I don't know about Ashu Sar's website.
So that means,
I might have different passwords on Ashu Sar's website,
and you know,
if I log into Hakeerat's course,
or Ashu Sar's course,
I can find different passwords.
But this can be one schema.
That the end customers have Apex.
## [05:30]
Apex has 5000 educators,
20 million students.
So will 20 million students come to one user's table?
Or will each educator have an database?
If that happens,
then there is an Ashu DB,
which is a user's table.
But there is no educator ID.
All of Ashu Sar's students are over here.
And then of course,
there is a separate table for Hakeerat.
You know,
HakeeratDB,
sorry,
HakeeratDB,
sorry,
HakeeratDB,
sorry,
HakeeratDB,
where there is no educator ID.
All of Ashu Sar's,
you know,
teachers or students are over here.
And then of course,
there is a separate table for Hakeerat.
You know,
HakeeratDB,
HakeeratDB,
## [06:00]
HakeeratDB,
HakeeratDB,
HakeeratDB,
HakeeratDB.
And you know,
first user is signed up over here,
second user is signed up over here.
So what do you think is the better approach?
Different, why?
HakeeratDB.
HakeeratDB is not a problem.
HakeeratDB is not a problem.
HakeeratDB is not a problem.
HakeeratDB is not a problem.
HakeeratDB is not a problem.
HakeeratDB is not a problem.
HakeeratDB is not a problem.
HakeeratDB is not a problem.
HakeeratDB is not a problem.
HakeeratDB is not a problem.
HakeeratDB is not a problem.
HakeeratDB is not a problem.
There should be a DB for?
## [06:30]
Other things for let's say, a creator, a company, a creator, a company, a creator, a company.
Okay.
Okay.
Okay.
Okay.
Yes or no?
It can be more complex.
Okay.
Even if there are multiple databases, they all look the same.
There might be five features that an educator doesn't use.
## [07:00]
But that doesn't mean that a database will be the same, but there is a lot of complexity.
You have to maintain the schema for every educator separately.
So even if there are multiple databases, they all look the same.
You said, what do you say, what was your good points?
Okay.
Okay.
That might be another approach.
Okay.
Okay.
That might be another approach.
That might be another approach.
Okay.
Okay.
That might be another approach.
That might be another approach.
That might be another approach.
That might be another approach.
Okay.
Okay.
One question comes, not just for Apex.
For any website.
Let's say YouTube.
## [07:30]
Why don't we divide data?
Why don't we divide data?
Why don't we do that?
It sounds very scary.
If there is YouTube.
We have one database.
There is a big user table.
There is a big user table.
A big upload table.
A big subscription table.
So on and so forth.
So usually, why don't we do this?
Why do we do this?
We do this.
One database is different for users.
Neon or tech.
One database is different for uploads.
One database is different for subscriptions.
Generally, why don't we do this?
Relationships is the right answer.
Joins is different.
Joins is different.
Basically, we have three different databases.
We have three different prisma and schema files.
The first prisma and schema file is only users model.
## [08:00]
The other one is different.
The other one is different.
So they can be different.
Foreign key is only for the same database.
Multiple tables.
Not across databases.
Cross database joins are hard.
Which is why generally you avoid doing this for non-multi-tenant applications.
So that's the question, you know.
If we have multiple DBs.
I mean, we have multiple DBs here.
We have multiple DBs here.
I mean, we have multiple DBs here.
They have many users.
They have many courses.
And they have many courses.
They have many courses.
They have many courses.
They have many courses.
And then, you know.
And then, you know.
Asho's DBs here.
I mean, the DB is here. I mean, the DB is here. I mean, all my users, all my courses, all my courses, all my courses, all my courses, all my sales. And then, you know, the DB is here.
## [08:30]
The DB is here. The DB is here. The DB is here. All my users, courses, all my courses. Now, the logic is here. It's also difficult to join.
Why do you join? Do you understand? Same user is here. If the same user is here, he only wants to talk to the DB. If the same user is here, he only wants to talk to the DB.
He only wants to talk to the DB. So, it doesn't matter. It's almost like here, people maintain their website.
So, even though the DB is here. But, how can it be? Is there any case, when there is some data, both of them should be?
## [09:00]
If there is a website, it should be a website, it should be a website, it should be a website, it should be a website, it should be a website.
But, is it possible that we should have both of these data on a website?
Admin, which is the analytics website, analytics or admin.apex.co.com.
It has access to somebody. Where he can see all the stats, all the analytics.
So, today, how many sales have been done? How many new users have been added? How many new educators have been added?
So, unfortunately, he has to talk to all the databases. How many new users have been added? How many new educators have been added? How many sales have been added?
How many new educators have been added? How many sales have been added? That's the downside.
Now, the upside of this approach is separation of concern. There is no need of joins.
## [09:30]
Usually, until the admin comes into the picture, who wants to see a cross-organization data.
How many users have been added? How many sales have been added? So on and so forth.
You can say that. Yes. That is another challenge to the single database. But again, that is the auxiliary.
If you have an educator, it's not as bad. I get it. That is also true.
The blast radius is much lesser. If you have one database.
But usually, if you have one database, it will leak all the same.
But yes, I get it. 100% agree. Single DB versus multiple DB. Acceptation of concern is good.
And blast radius is lesser in case of vulnerability. What else?
## [10:00]
What are the pros and cons? It's very difficult to scale it.
There are some comparatives of app acceptance with this approach.
Eventually, resort it to this approach.
Because such apps may make sense. Even though there is this downside.
That the admin needs to look at it, there are many techniques to solve it.
We'll understand why.
I'll give a hint.
It shows revenue end of day to this website.
If you have to track Samheer, how much sales will be total.
So, you can see it here or not.
So, you can guess what happens.
At the end of day, there is a process that talks about all the databases.
It talks about a new database.
And then, Samheer talks about that database.
Every time Samheer opens this and it hits 5000 databases, that is bad.
So, what is the better approach?
There is another process that runs every hour, every day.
## [10:30]
That aggregates data from all of these.
And puts it in another database.
And that other database is what?
Admin.apps.cootin talks to you.
That's how you can solve this issue.
And the issues that are in English can be solved.
Okay?
So, that tells you something.
That, when we were talking about a little bit.
If a new educator comes to the admin.apps.cootin.
The person that comes to the customer support, the sales person that comes to the new educator.
Amongst the many things he does, he also provisions a new database.
He will go to Neon.tech, create a new database, copy paste, it's hard.
So, whenever the person comes and clicks on submit,
A new database is provisioned on Neon.tech.
## [11:00]
Your backend actually makes a new database, migrates it.
And that is the database for this.
Now, this now probably happens in an automated fashion.
But up until last year, 5 years of existence of Apex, this was manually.
So, when someone comes to a new developer, there was a little friction.
So, when someone comes to a new educator, there was a new database.
The reason and the problem was, when someone comes to a new developer,
then there was a mobile app also made.
Iphone or IOS.
There was an Anyways manual.
There was approval.
There were 10 things in two days.
So, it wasn't so much a challenge.
If someone comes to a new developer,
then there will be a new developer.
Then there will be a new developer.
Then there will be a new developer.
Now, I think it's a little automated.
But there will be an app's deployment automated.
So, Apex can never be a self-serve product.
## [11:30]
So, if someone comes to a new developer,
then there will be a new developer.
Because there will be 10 challenges for apps.
Yes, Shopify is a self-serve product.
You go to Shopify, you don't have a website,
you submit, you add a website.
Apex can't happen via mobile apps.
So, they will also use Postgres.
So, what happens when the new educator comes?
Whenever a new educator comes,
a new DB is created.
It's in Neon.tech, where you can.
You know, one of you starts to teach.
So, Ritwik starts to teach.
So, Ritwik becomes a new DB.
It will migrate.
And, you know.
## [12:00]
What happens after the website is that
a new database has become a new educator.
There is another downside.
Apex moves cloud providers from time to time.
They have been in AWS.
They have been in AWS,
and they have a big account.
So, they will not miss it.
They will go to GCP.
Now, GCP is going to dump one database
and move it easy.
5-6000 databases.
You know, you have to dump it.
And then migration becomes very tough.
Databases and migrations are anyway very tough.
Because if you understand
that we are in AWS today.
Where we are in our database.
Do you understand all this in the cloud?
It's like Neon.tech.
You say that in AWS.
And the machine is here,
## [12:30]
which is my virtual machine.
You know, I deploy the code.
Eventually, we will learn DevOps.
But basically, when you go to
hakira.classx.co.in,
you basically hit an AWS virtual machine,
which talks to the database inside AWS.
Returns you Roby data.
Okay.
For both front and back.
Now, let's say they want to move to GCP.
So,
virtual machine move on.
Is it difficult to move?
If they want to move to GCP,
GCP is what I know.
Google's cloud platform.
If we haven't learned the development,
we will understand a little bit.
But basically, if you want to move
from one infra provider to another.
Moving a virtual machine is easy.
You can start here.
You can run here.
## [13:00]
You can run here.
You can run here.
And go to GoDaddy,
you can change the DNS entry.
Harkira.classx.co.in,
now talks to this other server.
One second,
you can migrate here.
Do you understand?
Just check it.
So, let's go ahead.
All right.
The DNS entry changes.
All right.
Now, the machine is talking about AWS.
It is still talking about the database of AWS.
But the virtual machine was moved from here.
What do you want to move to the database?
Can you guess?
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
## [13:30]
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
Okay.
Changing the VM was easy.
Because you have to move here.
Changing the database is hard.
Because you have to pull here.
So, you have to pull here.
You have to move here.
You have to move here.
Okay.
Now, I will change the database.
But the time you have to change it,
you have to pull here.
So, this is very difficult to do without downtime.
You need to move here.
You have to move here.
You have to move here.
You have to move your complete data from here to here.
Then you move your complete data from here to here.
You have to move your complete data from here to here.
You have to move here.
There is no new data here.
## [14:00]
Because all the websites are down.
Down time is down.
After that, you have to move here.
There is another challenge that you have to move here.
Here is 5,000 websites.
You have to move here.
That is why.
That is the downside of using so many databases.
So, multi-trend applications.
Generally, over time, it has been realized
that multiple DBs makes a lot of sense.
For scaling for a hundred different reasons.
People do use it.
Even though there are downsides.
I have to say that this makes more sense.
Because I think it will be scale hit.
It will be fun.
You know, we will scale it.
But he took the decision.
It was a better decision.
And the other competitors took the decision.
They had to move to this approach.
So, multi-trend applications.
When you are sure that you have to make a B2B product.
Where end customers only need this data.
## [14:30]
So, it makes sense to have different databases for different users.
Are you clear?
Are you clear?
Are you clear?
Next question is, what is the schema?
In the end, Apex has deployed their back-end code somewhere.
Apex has deployed their front-end code somewhere.
There are 5,000 databases behind our educator's different database.
We will slowly see how the back-end is dynamic.
One back-end is different from each educator's different.
We will not come back.
But once we have a database to design a schema.
It means that we have an educator.
What do you want to see in that database?
What will happen in that database?
What will happen in that database?
That will be a user table.
There will be a user table.
## [15:00]
What do you want to see in this database?
What do you want to see in this database?
What do you want to see in this database?
What do you want to see in this database?
What do you want to see in this database?
What do you want to see in this database?
What do you want to see in this database?
What do you want to see in this database?
What do you want to see in this database?
What do you want to see in this database?
What do you want to see in this database?
What do you want to see in this database?
What do you want to see in this database database?
What do you want to see in this database database?
What do you want to see in this database database?
What do you want to see in this database database?
What do you want to see in this database database?
What do you want to see in this database database?
What do you want to see in this database database?
What do you want to see in this database database?
What do you want to see in this database database?
What do you want to see in this database database database?
What do you want to see in this database database database database database?
What do you want to see in this database database database database?
What do you want to see in this database database database database database?
What do you want to see in this database database database database?
What do you want to see in this database database?
What do you want to see in this database database database database database?
- It's not a problem. - Yes, it's a problem.
## [15:30]
All the downsides are not. Migration becomes difficult.
Admin can access to it becomes difficult.
So what's the benefit?
Nusani told us that the last radius is less.
If you're a footer, if you're a footer,
if you're a footer, you're a footer,
you're a footer.
The second scale is that now,
some of the applications are very big.
Like Rojas Arantir has been big.
So it's a database of different things.
It's a different move.
Now it's a database cluster,
so it's different from all the databases.
They share the same compute.
But some of the applications are very big.
So it's a different way.
It's a different way.
It's a different way.
So it's a lot of scale.
If it's a lot of people on YouTube,
it's 1,000,000 people on the website.
So the other people don't have to be affected.
If there's one database,
then all the requests will have to be affected.
## [16:00]
Both are affected and the others will be affected.
If they're different,
they can be down on the website.
But the other educators will remain unaffected.
Because their database will be different,
their backend will be different,
and their frontend will be different.
So 99% of educators share the same frontend backend.
1% of the best educators,
their backend frontend are different.
My backend frontend is different.
My backend frontend is different.
Okay?
So courses, users and purchases.
How many courses can be used?
Many.
How many courses can be used?
So this is a mapping table.
Many-to-many.
So if a user has an ID,
one email something,
you know,
h@gmail.com,
password123.
## [16:30]
And then courses have one,
you know,
webdev,
and you know,
3999, let's say.
And some description about it.
Image, banner,
10 things I'll have to get the idea.
Then purchases table,
user ID,
course ID.
This means,
Hakirath has bought
course number one,
and Hakirath has bought
course number two, let's say.
Duration.
Validity.
Validity.
Validity.
Validity is one feature.
This is the basic schema.
This is the 10 coupon codes.
Validity is one feature.
Let's say,
Validity is one thing we want to add.
Okay?
For each course,
one is a validity.
So when the educator will make a course,
## [17:00]
he will make a validity field.
ID,
name,
price,
and validity.
Let's say we only support validating years.
One year,
two years, three years.
Months,
days,
seconds,
let's say years,
keep it simple.
So the user can say,
it's 2-year validity,
it's 1-year validity.
Is that enough?
Is that enough?
Is that enough?
Is that enough?
Is it enough?
Exactly.
It's 1-year validity.
When,
you know,
what at?
This could be,
you know,
25th Feb.
And then this could be,
3rd Jan,
## [17:30]
2025.
expiry?
2-year validity.
So,
expiry store.
So,
expiry store.
Which would be,
when the person has been bought,
plus,
plus validity.
So,
it will be 7 here.
That also works.
You can see the expiry field.
This is the time expiry field.
This is the time expiry field.
This is the time expiry field.
Both approaches are fine.
This is a feature level.
Like,
when we did a code 1,
it was 1-year validity.
Then,
we have 3-year validity.
Now,
if you go with this approach,
if you go with this approach,
## [18:00]
that I just created add store.
And I just changed from 1 to 5.
So,
I just changed from 1 to 5.
Of course,
background logic is very different.
This is the final course.
This is the route.
This is the course content.
This is the course content.
The course content.
This is the course content.
So,
this is the course content.
This is the course content.
So,
this is the course content.
This is the course content.
This is the course content.
This is the course content.
This is the course content.
This is the course content.
This is the course content.
This is the course content.
This is the course content.
The course content.
This is the course content.
So,
this is the course content.
This is the course content.
## [18:30]
This is the course content.
This is the course content.
This is the course content.
This is the course content.
This is the course content.
This is the course content.
This is the course content.
This is the course content.
This is the course content.
This is the course content.
This is the course content.
So,
the course content content.
This is the course content.
So,
equal to await prisma.videos.find where course id equal to rec.body.courseid.get request or rec.query.courseid.
Now, I will return the course content.
## [19:00]
What is missing?
First, I have to validate that it is expired.
First, I have to validate that it is expired.
I have to validate that it is expired.
I have to validate that it is expired.
I have to validate that it is expired.
I have to validate that it is expired.
I have to validate that it is expired.
So, before we fetch any videos, we should first check const, you know, course, details.
Course, details is fine.
Which course is important to see?
Prisma.purchases.find
Yeah, you know, it should probably be purchase details.
## [19:30]
Where?
What is it?
User id.
Where user id is?
User id.
Open equality or?
User id is?
Rec.param.
Correct.param.jazzob.query.coces.
I will use the purchase details.
It may be possible that you don't even purchase the purchase.
It may be possible that you will hit the bad case in the postman,
that you will hit the course content without a pen.
So the first thing I should check is,
if there is not purchase details,
that means that you don't buy a course,
then return it.
And purchase details, you know,
.created@,
plus, you have to remove the expiry and validity.
## [20:00]
If you have created and validity here,
not just purchase,
but you have to remove the course details,
so that you have to remove expiry.
Which value is enough?
.
Great question.
You are saying that,
one time I will discuss the approach,
then we will discuss the approach.
What will the approach be?
First of all,
I will remove the course details,
so I will be like,
which course details is equal to,
## [20:30]
.courses.find,
first,
.
Where?
.
.
.
.
.
.
.
.
.
.
.
## [21:00]
If not course details, what do you want to do? People do a lot of penetration testing, random course IDs. If not course details, what do you want to check? Validity.
## [21:30]
If not purchase details, what do you want to do?
Purchasedetails.CreatedAct, UnixTimeStamp or UnixTimeStamp, when it comes to UnixTimeStamp, it will be like UnixTimeStamp, when it comes to UnixTimeStamp, when it comes to UnixTimeStamp plus number of years, Purchasedetails.Validity into number of seconds in a year.
## [22:00]
If it is $36,000, $24, $12, if it comes to UnixTimeStamp, when it comes to UnixTimeStamp, when it comes to UnixTimeStamp, then it comes to UnixTimeStamp.
When it comes to UnixTimeStamp, when it comes to UnixTimeStamp, when it comes to UnixTimeStamp, it comes to UnixTimeStamp.
Course.Validity.Date.Nope.
Now, the date, when it comes to UnixTimeStamp, it comes to UnixTimeStamp, it comes to UnixTimeStamp.
## [22:30]
If it comes to UnixTimeStamp, it comes to UnixTimeStamp, it comes to UnixTimeStamp.
If it comes to UnixTimeStamp, then it comes to UnixTimeStamp.
If it comes to UnixTimeStamp, it comes to UnixTimeStamp.
If it comes to UnixTimeStamp, it comes to UnixTimeStamp.
If it comes to UnixTimeStamp, it comes to UnixTimeStamp.
It comes to UnixTimeStamp.
this time stamp, if it is less than the current date, it is less than the current date. So, we will return. Do you understand all this?
In a validity logic, the back end has changed and the database has changed. But if it is not, then we will return.
If the educator wants to increase validity, then everyone's expiry has to increase. If there are 20,000 people that have bought your course, we have to obey 20,000 rules.
## [23:00]
This is a better approach compared to expiry store. If, let's say, we go with the other approach and expiry store, this logic becomes easier.
## [23:30]
All we can write here is, purchase details.expiry is less than equal to date.now. It's as simple as this.
Is that enough to support the feature of a user updating its validity?
With this schema, can we even support our educators and allow them to increase the validity with just this much schema? No? Why?
Because expiry store is not.
Expiry store is not.
So, if you have a variety of tests, you can use the same type of data.
## [24:00]
If you have a data, you can use the same type of data.
So, you can use the same type of data.
So, you can use the same type of data.
So, you can use the same type of data.
Are you sure?
You can use the same type of data.
So, you can use the same type of data.
If you use the same type of data, you can use the same type of data.
If you use the same type of data, you can use the same type of data.
If you use the same type of data, you can use the same type of data.
If you use the same type of data, you can use the same type of data.
If you use the same type of data, you can use the same type of data.
If you use the same type of data, you can use the same type of data.
If you use the same type of data, you can use the same type of data.
So, you can use the same type of data.
If you use the same type of data, you can use the same type of data.
## [24:30]
If you use the same type of data, you can use the same type of data.
You can use the same type of data.
If you use the same type of data, you can use the same type of data.
If you use the same type of data, you can use the same type of data.
If you use the same type of data, you can use the same type of data.
If you use the same type of data, you can use the same type of data.
If you use the same type of data, you can use the same type of data.
If you use the same type of data, you can use the same type of data.
If you use the same type of data, you can use the same type of data.
If you use the same type of data, you can use the same type of data.
But this schema is actually enough. A better schema is created at store.
And then whenever the validity increases, just take created at, add the validity to it and store it as expiry.
In case you want to store expiry here, I would generally not, that's bad schema design.
If the user, if the educator wants to increase the validity, when he clicks, submit I want to increase the validity.
It will be a very slow request, you can have to update all the purchases with a specific, update the expiry field over here.
## [25:00]
Versus, if we have another schema which was simply created at here, then only one row we have to update, which is why this approach is better.
Now coming to your question, this is one database call followed by another database call, followed by another database call.
There are three database calls here.
So what will happen here?
That this is my backend, front end user request.
And then, I call the first database, I ask something, I ask something, I ask something, I ask something, I ask something, I ask something, I ask something, I ask something, I ask something, I ask something, I ask something, I ask something, I ask something, I ask something, I ask something, I ask something, I ask something, I ask something, I ask something, I ask something, I ask something, I ask something.
## [25:30]
So what is the downside? What request will be slow?
When the user wants to fetch my courses, it will be very slow, because this is 100 milliseconds, so this is 300 milliseconds.
How can we make it better? Is what you asked.
So how can we make it better?
How can we make it better?
How can we make it better?
Correct.
Correct.
Yes.
Lot of approaches discusses.
One user can buy multiple courses, one person has multiple users.
So this is a many-to-one relationship, that maps these two.
Videos in which way?
Every?
Purchase will have multiple videos?
Every course will have multiple videos.
Every course will have multiple videos.
Will every video have multiple courses?
Yes.
## [26:00]
Yes.
Yes.
Yes.
Yes.
Yes.
We have 0-1, 1-100 and 0-100 code.
There might be one video that will be 0-1 and that will be 0-100.
All videos of 0-1 course were available in 0-100 course.
All videos of 1-100 course were available in 0-100.
So ideally, every video can be part of multiple courses.
But if I am not wrong, the way Apex does it is, that it will be duplicate entries.
If there is a video for Web 3, Web Dev, AI, DSA.
This one will have only Web Dev plus DevOps.
If there is a video for Web Dev plus DevOps, it will not be done here.
Ideally, one video can be part of multiple courses.
One course can be multiple videos.
Ideally, it should be a many-to-many relationship.
But that doesn't happen in case of Apex.
There are many reasons for it.
In Apex, it is that if there is a video that you don't have both, it will be shared every day.
If you don't upload it, then it will be shared every day.
It will be shared every day.
## [26:30]
It will be shared every day.
It will be shared every day.
It will be shared every day, but it will be shared every day.
It will be shared every day.
Course 1 and Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [27:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [27:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [28:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [28:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be our course.
Course 2 will be our course.
Course 2 will be our course.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [29:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [29:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [30:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 3 will be shared every day.
## [30:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [31:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [31:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [32:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [32:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [33:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [33:30]
Course 1 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [34:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [34:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [35:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [35:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [36:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [36:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [37:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [37:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [38:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 3 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [38:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 3 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [39:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [39:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [40:00]
Course 2 will be shared every day.
The course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [40:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [41:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 3 will be shared every day.
## [41:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [42:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [42:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [43:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [43:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [44:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [44:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [45:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [45:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [46:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [46:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [47:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [47:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 3 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [48:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [48:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [49:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [49:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [50:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [50:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [51:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [51:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [52:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [52:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [53:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [53:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [54:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [54:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [55:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [55:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [56:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [56:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [57:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [57:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [58:00]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
## [58:30]
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
Course 2 will be shared every day.
