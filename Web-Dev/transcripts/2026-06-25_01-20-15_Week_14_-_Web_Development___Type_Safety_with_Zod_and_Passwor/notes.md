# Week 14 - Web Development | Type Safety with Zod and Password Hashing | 18/04/2026

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Thank you.
## [01:30]
Thank you.
## [02:00]
Thank you.
## [02:30]
Oh, oh, sorry, sorry, sorry, sorry.
Okay, zoom, there we go.
All right, everyone.
Sorry for the delay.
Let's begin today's class.
We have AMA session for career advice.
I think career advice is pretty similar.
## [03:00]
Go to most videos on my channel or any channel right now.
Everyone's giving career advice, so there's no point of another nuanced AMA for this.
Anything else that is interesting here?
Let's see.
In the Web3 Bounty Context, I think the top 50 will get there as well.
So only the top 50 will get $200 each because I think a very poor performance by even the top 100.
So it will be probably $200 for the top 50 minus, you know, plagiarism, so check it out.
That's why you'll be good to go.
$200 is great.
You know, hopefully the next one has more competition.
You know, then we can do more prices, like $100, but this time it will be $50.
## [03:30]
All right, we begin.
There are four sort of advanced dish topics left.
Mostly three.
I have mentioned that MongoDB is a lot of easy and simple.
Hashing passwords and actually input validation.
Hashing passwords and input validation using ZOD.
How many of us already know this?
Do you already know what is input validation using ZOD?
And what is the point of hashing passwords?
Why do we do them?
So on and so forth.
The libraries we use, okay, 4060 usually remains the same.
The ratio in WebDev, TKG.
We will start with a simpler thing over here.
Until now, we have written, you know, a decent bunch of code.
## [04:00]
Let me open one of the projects we might have done.
For example, 10th April 2do SQL.
Let me open this SQL, you know, code base, which has four things.
App.post slash signup, app.post slash signin, app.list in 3000, and then, you know,
a pool.connect over here.
Hopefully this code is like one-shot readable.
You guys know what this code is doing.
Sign-up or sign-in endpoint are fairly simple.
There were some discussions we did around SQL injection, but if I remove this comment,
I, you know, add this back.
That's how you create a fairly simple CRUD in SQL and Express and MongoDB.
## [04:30]
Sorry, SQL and Express.
But there is a small problem in here.
The problem being, okay, if I run this, you know, node index.js, if I go to requestly,
and this could be any backend.
I mean, this is my backend, but this could also be api.facebook.com, api.google.com,
api.100xtevs.com.
If I hit the sign-up endpoint with good inputs, username, Samir, email,
Samir at gmail.com, and password, 123123.
## [05:00]
You know, password, not 123123.
I love my baby, I don't know, Kiara is usually a good choice.
I love my baby Kiara, which is because, you know, Samir loves Kiara Advani.
So, if you sign up using this, what happens?
It says, sign up done, ID 28.
This guy is signing up to the website with a password that he uses everywhere.
This password he loves, because, you know, whatever.
He has some reasons for having this password.
The problem is, the developer of this website, the developer of this website, can go to neon.tech,
can explore the database.
If he goes to the tables, he sees, oh, Samir, password is, I love baby Kiara.
## [05:30]
There are two problems with this.
Problem number one, this guy, if Samir is his friend, you know, he's going to tease him
with his specific password.
The bigger problem is, most probably this guy, Samir, has repeated his passwords.
How many of you repeat your passwords on Gmail, Twitter, Facebook, Zepto, Blinkit, you know,
whatever, other applications.
A lot of us do, a lot of us don't.
But most people, you know, at least people who have not been coding or haven't gone through
this specific class, when I mean this specific class, I just mean, you know, if you see
this vulnerability, you will probably never repeat your passwords.
But generally, it's not a good idea to repeat your passwords, even though 90% of the people
do.
So now, I have Samir's credentials on my website, my to-do app.
But there is some possibility that Samir has the same credentials on Gmail, so I can go
## [06:00]
to gmail.com and put this here.
And, you know, put the same password, I love my baby Kiara here, and I'll be able to get
it.
So this is a very common thing you do in colleges to hack your friends.
A lot of times what happens in colleges is your website, your college ERP is hosted on
HTTP.
So you go to, you know, erp.itr.ac.in, and, you know, whatever, this specific website is
not hosted on HTTP, HTTP, it's hosted on HTTP.
So you can do something to, you know, capture the network requests, read the password of your
friends, and then, you know, log into their Facebook, log into their whatever, XYZ.
Hence, it's never a good idea to repeat your passwords, but everyone does it.
## [06:30]
So, what is the problem?
The first one that we're seeing for the day, that end users will log into your website and
end users are dumb enough to sign up using the same password they have on Meta, on other
things.
If you want to hack their ID is great, then just store the password in plain text.
But, if you are a good developer, if you are a good team, if you are a good company, you
should always never store their password in plain text.
Don't store their password in plain text.
He might have written, I love Kiara, he might have written, I hate Trump.
We don't care about his political or romantic choices.
## [07:00]
We simply store the password in a hashed format.
If the password that guy gave is, I love baby Kiara, somehow we should convert this into
some hashed format and store it in the database, so that no other, you know, user, no other
developer from our team can read the database and figure out his password on other platforms
as well.
This is also like a regulatory requirement for a few companies, almost, you know, in some
countries, you can never store the plain text password.
Even though the password will come until this point, you know, the user will send you the
plain text password.
You should never log it.
You should never store it in some other store like Redis.
You should never log it to something like a logstash or, you know, some, some metrics
## [07:30]
service like Sentry.
You should simply get the password immediately, convert the password into a hashed password
using some hash function.
Hopefully you guys remember what hashing is, what is hashing and how is it different from
encryption?
But you should hash the user's password and only store the hashed password in the database.
So if the user comes to your website and they sign up with, you know, username, Samir, password,
I love Kiara, you should first convert their password into some random looking hash that
can't be, you know, you can't go from this hash and come back to the original input.
## [08:00]
Hopefully you guys remember what hashing is and how it is different from encryption.
Encryption is two-way.
You can, you know, encrypt I love Kiara using some sort of a password, 123 secret to some
random looking string, but you can always decrypt this also using the same password.
Hashing is one way.
So if you convert I love Kiara, this password into a hash, you can never go from this hash
to the original string without brute forcing.
If you've ever seen an MD5 hash, you can only brute force, I say output to nai a nai a,
I L say password to nai a, I L say password to nai a nai a, I L say password to nai a nai
## [08:30]
and karte karte you will be able to reach, but there are infinite possibilities of brute
forcing this and hence almost zero probability that given this hash, you can get back to the
original string.
So now what will be stored in the database will be a random looking hash so that developers of that
team can't really, you know, read through the database and figure out the user's password.
Okay, but why do you want to do it? Wouldn't it be nice to store the user's password?
Yes, this is the debate, are you a good team or a bad team, you know, a bad team would
ideally store the passwords in plain text and use them in 100 different places, but even
if you think you are smart, you will have hashed passwords, if you ever get hacked, if
## [09:00]
you know, your backend ever gets hacked, big hacks happened and an academy was hacked back
in the day, the database was leaked, and if in the database you're storing it in plain text,
then everyone will know that you were storing it in plain text and you're a bad company
and you're all your passwords to plain text store.
Hence, always a good idea to hash passwords before storing them in the database.
Password hashing is a technique used to securely store passwords in a way that makes
it difficult to recover for misuse. Who will misuse it? If someone is able to hack your
website or your database, they'll be able to misuse it. If your developer gets naughty,
they'll be able to misuse it. Instead of storing the actual password, you store the hash version
of it. Do you want hashing make a problem? There is a problem in hashing, which is
K, what if person 1, Samir, signed up to your website and the final hash for Samir was
## [09:30]
this. Let's say there's another user called Hakirat and you know, he has the same password
and you know, Hakirat works in this company only. Hakirat works in this company, he knows
the database, he has access to the database. So if Hakirat's password hashes to
the same thing as Samirka password, what does that mean? That means Samirka password can
be found out by Hakirat, right? If there are two entries in your database, where the hash
is the same, that means the original password was also the same. If you're able to somehow
get first guy's password, you can also get second guy's password. That is a problem with
## [10:00]
hashing. There is still a problem with hashing. Okay, let's do it. But if you know, Bill Gates
comes to the website and you know, we don't know his password. But in the database, we
can clearly see, for the username Bill Gates, the hashed password is the same as the hashed
password for Hakirat, as the hashed password for Samir. So we can just approach this person,
can you please tell us what your password is. From here, we will be able to get Bill Gates's
password. And hence, just hashing is not enough. Generally, what you do is, you add a salt to
the password. Salt is, you know, you sprinkle something, that's why it's called a salt. You
put another random string over here, you know, I love kiya, followed by 123 random. And where
## [10:30]
123 random is, you know, the salt for Hakirat. And when you hash, you hash both of these.
You say, that this hash is whatever, you know, this thing. And you also store the salt in the
database. You store the password and the salt in the database. The same thing for the second
guy. But second guy's, you know, hash will be something else. Salt, sorry, salt will be
something else. Salts are always unique.
That way, even if their original password is the same, the salt will make sure that the
## [11:00]
final hash is different. So, we will store the salt in the database as well. And same
is true for Bill Gates. Even though Bill Gates has the same password, but since his database
salt that we create is, you know, some 312 random, you get the idea, you know, some other
random looking string, his hash will look different, even though the original password is the same.
So, here, his hash will be, you know, whatever, something like this. And his salt will
be 312 random. So, what is the other thing you have to do along with hashing? You have
to do, add a salt to every, you know, password before storing it in the database. A popular
## [11:30]
approach of hashing passwords involves using a hashing algorithm that incorporates a salt.
Either use a hashing algorithm that incorporates a salt, or use a hashing algorithm that doesn't
incorporate a salt, doesn't use a salt. Either way, don't just hash the password, hash the
password followed by a random looking string. A random value added to the password before
hashing. This prevents attackers from using pre-computed tables or what are called rainbow
tables for cracked passwords. What is a rainbow table? Basically, you know, someone might have
for this hashing algorithm, MD5. If you take isle of qr, the output is going to be this. Or even at
least common passwords like 123 random. 123 random over MD5 hash, that someone might have, you know,
## [12:00]
stored in a table. So, you can always find, you know, rainbow tables. This is a 123 random hash,
always the same here using this password. It'll be, you know, the MD5 hash will be this, the
shaman hash will be this. These are two different hashing algorithms. 123 random is such a common
password, almost abka hota hai. Okay, you know, you can create a rainbow table, which basically, you know,
rainbow table is a fancy term for all common passwords. You know, 123 random is very common, 123456 is very common,
common. 7910 is very common. Hello world is a common password. You know, do not touch is a common password.
So, you can keep these hashings pre-compute. That way, you know, if in the database ever this hash comes
## [12:30]
and you have not used salts, then you know what your original string was, do not touch. Do not touch original
string was, if you have hash. But if you add a salt to it, even though the password was, you know, do not touch,
the final salt will not be present in any, the final hash will not be present in any rainbow table,
because you know, salting has a little extra.
There's a library called bcrypt. It is a cryptographic hashing algorithm, sorry, not a library, an algorithm,
also a library in Node.js. Designed for securely storing passwords, bcrypt is a common library you use
## [13:00]
for storing passwords. It does have the concept of salting inbuilt in it, which is why, you know,
it makes things a little easier. Otherwise, you can always, you know, not use bcrypt, use something
like MD5, use something like shawan, and just add salting, could say. That is the only difference,
but most companies will just use bcrypt. This is what people are saying, you know, okay,
quantum computers will come and break hashing. If they break hashing, then, you know,
they'll somehow be able to brute force in two seconds, across all the possibilities that exist,
and get the original string. Abhikile computers are not as smart, or, you know, don't have enough
compute, given a hash, you can't brute force to reach the string, do not touch, you want to run up.
But people are saying, you know, hashing algorithms are going to break whenever
quantum computers come, so on and so forth. Developed by SumGuy99, it incorporates a salt,
## [13:30]
and it's designed to be computationally expensive. It is designed to be computationally expensive.
Manaya had janu said, computationally expensive, so that people can't brute force
to, you know, get the original string, given a final output, given a final hash.
Getting the original string is really hard, because it's computationally very expensive
to go from here to here. It also has a salting in-built, which is great.
Okay? So here comes how you can, you know, generate a hash using bcrypt.
And then, there are like a few ways to do it. One is bcrypt.generate salt,
and salt rounds mean, how difficult to make it. You can generate a salt in one round,
which will be slightly easier. You can generate a salt in 10 rounds, which will be, you know,
## [14:00]
salt running up, salt running up, first time running up, first time running up, first time running up,
so on and so forth. It'll be very hard to each salt.
This will simply generate a random string, which we're calling the salt, and then bcrypt.hash,
my plaintext password and salt. If you give it to these two inputs, it is finally going to give
you the hash that you store in the database. This is one way to do it. Technique two is,
bcrypt.hash, my password, salt rounds, and that's it. Give it, call a single function,
or call two separate functions, your call. And, you know, get the final hash over here.
So let's copy this, let's paste it here.
const hashed password equal to, I wrote this a while back, right?
This password code database may store karne se pehle, hash karne ho.
## [14:30]
The hashing algorithm that we're using is bcrypt. Let me do a npm install bcrypt.
Let me do a const bcrypt equal to require bcrypt. And now, this line of code will convert the
original password into a hashed password, which is what we will store in the database. It's
not a hashed password, it is a hashed password. So let me change that. So one line of code
only we changed. But the implications of changing that one line of code is that the database
will no longer store plaintext strings as passwords. It'll always store a
string along with the hash in the database. So let's try that. Let's send a signup request
## [15:00]
now. Let's click on send. And now, it says duplicate key violates. So this email is already
registered. So let us, you know, use a different email. And now it says, oh, we have to use
a different username as well. Username is different, email is different. Now, it says signup
done. And even though a very, you know, weird looking password is here, in the database
what exists is, wait for it, this. That is the password that exists in the database.
You know, there are parts to this specific hash. As you can see, one of the parts is the
hash, is the salt. The other is the actual string. But you know, this to probably means
## [15:30]
the version of bcrypt that we're using. This also has some significance. And then this is
the first part. And then this is the second part of the string or the hash. And one of
these also stores the salt also. Similarly, one of these is the salt, the other one is the
final hash. Somewhere here is the salt also, somewhere here is the hash also. Of a final very
weird looking string, where it is very hard to get to the original password that the user
put. This was the original password, it got hashed into something like this. So, at least,
we know for a fact that the database is a problem solved. We know for a fact that the passwords
are not being stored in plaintext in the database. Very common interview question, you should know
## [16:00]
the answer of, you know, how should you store passwords in the database? What is salt and
why do you need salt? Hopefully, you know, are obvious to you by now. Question, should you
store, or you know, better question someone would ask would be, how do you store passwords
in DBs? And the answer is, you hash them before storing? Second is, you generate a salt for
every user to prevent, you know, rainbow table attacks. And then, you use a computationally
## [16:30]
expensive algorithm, like bcrypt, to prevent brute force attacks. Hopefully, that's, you
know, easy enough to digest. Okay, if someone asks you this question in an interview, this
is the answer that you have to give. Great. But there is no problem. In the database, I have
stored a password in the hashed format. Will my sign-in endpoint work as expected now? Is my sign-in
endpoint? Ab sahih kaam karega, ya apir sahih kaam nahi karega. Conch response equal to pool.query,
select star from users, where email equal to email and password equal to the plain text
## [17:00]
password. This SQL query assumes, ki jho user password bheze raha hai plain text me, database
has the same plain text password. But does the database now have a plain text password? Also, this
is SQL injectable, so you should, you know, fix this. Just like this one is not SQL injectable,
this one should also, you know, be converted to not be SQL injectable. But more than that,
ye query chaldehi hi band hojaayi. Now, if I sign-in using the correct credentials, sign-in
mein kya-kya inputs hain? Email hain, password hain. So if I send the right email and right
password, it still says in correct credentials, why, kyunki, this SQL query will of course fail.
## [17:30]
Is email or is password ka koji database mein entry nahi hai. The database entry is for email
and hashed password. So how do we fix this? Hakirat, yehaan pe ase karlo aap. Just like we hashed
the password here, hashed the password here Hakirat, aur usse compare karlo.
Kya ye sahih hai? Let me do a pool. Is this right? I have, in the sign-in endpoint now,
said keya where email equal email, password equal hashed password, aur yehaan pe hash
karke, pehle password ko hash ka gira. Is this right? This will make sure ke yaar,
jyeseen yehaan pe sign-up ke duran password hash ho ke database mein gya tha,
yehaan pe bhi password hash ho jaega, database mein chek ho jaega. Kya ye sahih hai?
50-50. Man, 50% of you are not great, is all I will say.
## [18:00]
Abhi toh sunat na dekha tha ki ye eek salt generate kata hai, which is random. Then hashes.
Yehaan pe bhi toh salt generate ho jaega na, new salt generate ho jaega. Here if the user's password
was I love kiara, uspe salt might have been something like this. And then yeh hash ho ke,
might have spit out something like this. Here if you call the same function,
the user's password is I love kiara. But a new salt will be generated. Every time you call
bcrip.hash, sab se pehle bcrip.gen salt gets called. You are passing it the number of salt rounds,
right? Har bari random salt ho jaega. Toh, you can't use, you can't call hash, call hash password
## [18:30]
before or you know, you can't call bcrip.hash before. It is going to generate a new hash for the same
password. Yehaan pe same password ka jo hash hai, I love kiara ka jo hash hai, will be different
from what I love kiara ka hash will be over here. Why? Kyunki this will have a separate salt,
this will have a separate salt. You can't hash first and compare. What you have to do is,
you first have to simply get the user from the email. Kyaar this email ka user,
mujhe loata do. Password we don't care about just yet. This email ka jo user hai ho loata do.
User exists ma us ki value ko liya ho, and then call bcrypt.compare. bcrypt.compare is a function,
## [19:00]
jis meh you can pass the original string and the encrypted string, and ho bata dega ka kya yeh
doonho sahi hai ki nahi. If I pass the original string here, password, and the encrypted string that,
the hash string that came from the database. User exists dot password. And by the way, you know,
yeh yehaan pe nahi ho ga. Yeh sort of yehaan pe ho ga.
Right? If user doesn't exist database ka, toh is user name ka user hi nahi hai. There is no user
with this email. But if there is a user with this email, before you just send them the token,
## [19:30]
JWT logic of sab kuch karu se just pehle, first compare these, right? Const, correct password
equal to await bcrypt.compare. This returns a boolean. And then if correct password, only then
return the user a token. Else return the user in corrected actions. What does bcrypt.compare do?
It says that it is the original password here. And if you take the password in the database here,
kya is password ka salt nikal ke meh original password dal ke hash kan do? Do I get the same
password or not? What does this compare function do? It first gets the salt from the hashed password,
## [20:00]
you know, whatever, appends it, just be, you know, whatever the logic is, um, to add the hash to the
password, appends the salt to the plain text password, hashes it. And then compares, and then compares.
Toh, sab se pehle, database password ko lega, also salt nikal ke, we'll put the salt over here,
call the hash function, and compare the value over here and here, and make sure they are the same.
If they are the same, then compare function worked, and you know, you know for a fact,
database mija value hai, that is the correct value for this plain text password. But if the database
value, if this compare function does not return a 2, that means database ki value alag hai.
Thik hai, so both the things change, not just the signup endpoint, but also the signin endpoint,
## [20:30]
and how did the signin endpoint change? Tabhi, in signin endpoints, you'll a lot of times see
that the database query only goes with the email or the username, does not go with the password,
ki ki password ko database se ata hai, and then you have to you know, somehow compare the password that
came from the database, and the password that the user sent, and figure out if they are the same
or not. Well basically, if you hash this with the salt, you arrive at the same output or not.
Let's try if it works or not, then I'll do questions. If I now sign in, it says token something
something, but if I sign with the wrong credentials, it says message incorrect credentials. So now,
both signup and signin endpoint are working with hashed passwords. Do we understand this? We've
only added two-three lines of code, but you know, the reason behind adding those is what is
## [21:00]
important, and maybe also you know, understanding what salts are, why did we have to compare,
rather than hashing first, on and so forth. Do you all understand the concept of why do you need to
hash passwords, and how do you compare in the sign in endpoint after you hashed passwords? 91% is
good. 10%, we'll come in a little bit. First, let me complete the second concept also, which is
you know, slightly harder, not harder actually, it's easier but broader. You guys know how to do
error, right? Tri-cats about that, so you know, just wanted to share that in these slides. Input validation.
Now, there is something we learnt in the last class. There is something called SQL injection. What is
## [21:30]
SQL injection? You add, I think, database which was, you know, this one right here. If you send this as
the password, it somehow is able to SQL inject and delete all of your users. You know, users, your
end users can interact with your sign in endpoint or sign up endpoint using many ways. And one way can
be, they send you a password that is able to inject SQL, specifically this SQL to your database and
## [22:00]
delete all of your users. So, to protect this, if you remember, we used, you know, the other syntax,
the templated syntax of talking to the database, something like this, $1, $2, $3, which ensured,
that even if the user has password hashing over here, thankfully, if he does send a weird-looking
password also, it will hash. So, you know, all of this SQL will be hidden into a hash and hence
it will be fine. But, you know, they could also SQL inject over here, they could also SQL inject over
here, on things that we are not hashing. And hence, always a good idea. Two, not always a good idea.
Important and obvious for you to use this $1, $2, $3 syntax. This is bad. This specific query
## [22:30]
is SQL injectable right now. How do you fix it? You add, you know, $1 over here. And you add
email as an argument over here. That will ensure that SQL injection is not going on. If you don't understand this,
you have to go back to the class on SQL injection. Now comes the second important concept, which is
input validation. You can't trust your end-user, that they have a string. User name format that is
expected is a string. Email format that is expected is a string. Password format that is expected is a
string. We might have age, you know, let's say the concept, the type that is expected is a number.
## [23:00]
But, can you trust your end-user to send things in the same format? If they come to your website, then sure.
You have it in the logic to hit the frontend or to the backend. And hence, you will make sure
your end-user is very notorious. So, SQL injection can arrive at here. So, if your end-user is very
notorious, they will try SQL injection. The next thing they will try is this.
Okay, name, user, and you know, age, and you know, power, whatever, you know, some random thing.
They will, user name may send an object or an array. They will start to send weird things to your
## [23:30]
backend. So, when they now click on send, username may kya aega? It will not be a string like
harki rat. It will be an array of object. So, this SQL query that we are sending,
we will basically cause the backend to crash. In case of SQL, in case of MongoDB,
the user name may be added. Actually, it won't be added. Mongoose will prevent it. But you get the idea.
They can send you invalid types. Hence, the thing that we are learning is,
input validation. Input, when they are sending, can be not what you expect. Because you can't trust your
## [24:00]
end user, I can always go to api.you know, whatever, facebook.com/signup, and send whatever
I want. I'm not going to the frontend, I'm going to request your postman. I'm trying to exploit
their backend. And hence, it is your responsibility as a developer, if the user sends such a request,
what happens is, if I click on send, sometimes this can lead to crashing the database,
sometimes it might not lead to crashing the database. But it says value too long for type
characters wearing 50, which makes sense. But let me just do something smaller.
## [24:30]
and send. Duplicate key, send. Sign up done. And then, what was the username in the database?
You know, somehow in this case, he was able to put a weird looking, you know,
username in our database. But they could just go, you know, 20 steps ahead. They could make this a very
complex object. I'm trying to find a case where it just crashes. And I think this one would.
Something like this. And now if I click on send, you know, some error comes,
your backend sort of crashes. Your end user can see, you know, and read something like this,
## [25:00]
even though, you know, there are ways to prevent it. But now, if you have a end user,
you have a backend crash. Sort of. Crash is not done. But error is done.
You are not sending them back a clean message. You're sending them a message,
you know, he can clearly read, you know, slash user, slash project, slash bootcamp,
slash 10th April. Your end user is able to read through your file system a little bit.
Not really through your file system. You have a directory structure.
So, what you need to do is, you need to ensure that the password is coming, the username is coming,
## [25:30]
the email is coming, the email is coming. How will you do that?
How will you do that in Node.js? How can you ensure that this type string, this type string, this type string, this type string.
You can do many things actually. You can write logic. If type of username is not equal to string,
So, res.status403.json message input incorrect, as such. And then, early return.
The same is true for, you know, username, email, password. This is one thing you can do.
You can add more checks also. Password length, which is, if password.length is less than six, let's say,
## [26:00]
then we will return. Okay, you know, whatever. Password should at least be six characters.
That is one way to do it. This is manual input validation.
You can also add a check over here. If username.length is less than three, you know, we don't allow that.
Early return again, so on and so forth. You can manually add a lot of these checks. What is the problem here though?
Your backend will start to look very cluttered. You have three input username and then you are just validating the inputs.
## [26:30]
You have username and email and password. And then comes your actual business logic, which is less than three lines of code.
Business logic is less than three lines of code. Input validation is so many lines of code.
Which is just, you know, a little weird and ugly. Does this work? It does work.
You can always do manual input validation. If I send it now, the right inputs, it works.
But if I send the wrong inputs now, email, something like this, username, it says inputs incorrect,
which is great. I see a clean enough message from the backend. I see a 403 status code from the backend.
The backend is not crashing. There is no error that is coming on the backend because we are doing manual
## [27:00]
input validation. To make this process of input validation at least a little easy came this library
called Zod, which is the most popular library, at least in TypeScript for doing input validation.
TypeScript first, schema validation with static type inference. A lot of this is only valid once
we learn TypeScript. Actually, I think JavaScript will work. Let's see. The real power of this
shines if you want to do something called end-to-end type safety in front-ends and back-ends.
If you want to use, you know, type inference, which is something that we reached TypeScript.
But now we have not reached TypeScript. So the simplest benefit that Zod provides you is,
that you install Zod to your codebase. You write something like const Z equal to require Zod.
## [27:30]
If you write Z, you don't have to write Bcrypt here. You can write Bcrypt one, two, three, one,
two, three. What is the name of the variable? Generally, the convention is that I can write
express one, three, one, two, three. As long as you are doing default imports like these,
you can write whatever you want. This is not a default import.
In the brackets, you have to write pool only or you can write pool as, you know, whatever.
Pool to or, you know, not as something like this. If you want, you can rename this to pool to like,
like so. You have to put pool value here in pool to. But for default exports,
## [28:00]
where there are brackets, you can write whatever you want. In general practices,
you write const Z equal to require Z. Z is the variable name that you use for the Zod object.
Then for every endpoint that you have that needs input validation, for example,
the signup endpoint and the signup endpoint, you write Zod schemas. You write Zod schemas,
for example, signup schema equal to. Is this like Mongoose schema? Yes and no, like sort of.
Schema ka matlab generally hota shape of the data. In our case now, the shape of the data is
username, email and password. The database shape kya hai? Is it username, email and password? No.
Database ki shape hai, username, password, email created at id. One thing hai on usman.
## [28:30]
So this is not really schema for the database. This is schema for the HTTP layer. There are two sets
of schemas that we're dealing with now. Kya agar ye aapka frontend hai, frontend can be browser and
can be postman, can be requestly. When it hits the backend, we are first doing schema
validation here. We are doing schema input validation here. That is the first type of
schema that we're looking at. And then eventually we hit the database, where there is another set of
you know, schema that we have. Kya database ma data kya hota, just like we had you know,
a mongoose.schema in our mongoose, whatever, when we were talking to the MongoDB database.
## [29:00]
This schema is database schema. This schema is input validation schema.
This is simple. Whenever you get back an object from, you know, from the frontend or wherever,
you have an object, it just validates the shape of any object in JavaScript. Over here, we have an
object called rec.body. And we expect that the user has a rec.body. Username, which is a string.
Password, which is a string. And then email, which is a string. With some constraints that email,
password should be at least six characters. Username should have, you know, greater than three
## [29:30]
characters. So you can describe that shape in a ZOD object. You can say sign up schema. It is a
object, which has three keys. Username, which is a string, which has minimum length of three.
Password, which is a string, which has minimum length of six. And then email, which is a valid email.
What does Z.Email do? It checks, that is a valid email. Is this a valid email? It isn't. Is this a valid
email? It isn't. This is a valid email. So there are certain constraints that are required to say if a
## [30:00]
string is a valid email or not. Z.Email will ensure that email field actually has a real email.
Password field will ensure that password field has a actual string with a minimum length of six.
Save it for users. Now, rather than this, do you remember, we had five checks for input
validation. Five if statements. Rather than doing that, you can simply do
const data, success equal to signup schema.safeparse.rec.body.
Signup schema.safeparse will return you success as true or false. So you can
## [30:30]
either put this inside a try catch and then use pass. Or if you don't want to add a try catch,
use save pass that will not throw an error, but simply return you success, which will be either true
or false. This one line of code will do all the input validation for you.
Now comes down to one line of code. If you have created the right schema.
Then you can simply do signup schema.safeparse, give it the required input, which in this case is the
request body. And then if not success, user body does not follow this format. Either email is not of the
## [31:00]
right format or password is not of the right format, does not have length of six, so on and so forth.
If not success, then simply return, tell them, you know, let's start status 403.json
.json.message, incorrect inputs.
Then you can either extract username from red.body.username or data.username.
Data.username, data.username.
Data may actual parse data, so you can, it's the same as red.body in this case, data.you know.
The good thing of using data is that you can type safety.
We'll see the small ones for each type script. But now, data,
data, data types are defined in this data object. It's a shape, if you can read through
## [31:30]
this, this is like type script types, which today even in a javascript file,
because signup, but save parse, you know, knows that it's parse,
then data shape will be like this. Data shape will be like this.
That is why it is a good idea to use data.password here, data.email here, data.username here.
You can always use that.body as well. Same thing. Everything else remains the same.
What we have done is, one line of code we have added over here, just to ensure
that the signup schema is parsed or the input body. If I rerun this,
node index.js, if you request me, if I sign up using a wrong input schema,
I get incorrect inputs. If I sign in using a right input schema,
## [32:00]
then it says, well, it just signs up. So you get the idea.
One line of code will ensure that everything is parsed. Input validation is done.
But if the inputs are incorrect, you know, something like this,
how do you know that where it comes from? If I send the wrong input,
such as email, I have valid email emails. This is like an invalid email.
I have a short length of password, and the username is correct.
If I send this, all I get back is incorrect inputs. Sometimes, you know,
on the front end, the user might be giving a small password like this.
## [32:30]
User is not trying to tamper with your backend. User has simply, you know,
forgotten to put an email over here, and has put a username here. The user has given a very
small password like 12, which our backend doesn't support. In this case, you should
tell the user that this field has a problem, and this field has a problem. This isn't a valid email,
and this password is, you know, whatever, smaller in length. So, if I send now, I just get back
incorrect inputs. Ideally, the user should also be shown what went wrong. The good thing is,
this function also returns you the errors, which you can send to the front end, or you can log for
your own sanity to see. If I restart this now and send, it actually returns me.
## [33:00]
What errors are? This is really hard to read of an error. Seems like error is a string.
Which I don't think is true, but let's see. Now, the front end gets not just messaging
correct inputs, also gets what error is. This is too small. Password is too small. And then,
invalid format for the email. So, you can just show these on the front end and tell the user
that two things are wrong. One is your email wrong, fix it. It's invalid format.
## [33:30]
I fix that. Second, password is too small. So, fix it. Minimum length is 6. Now,
if I send, it says, sign up. Done. If I send it with the wrong inputs, you know,
username, I try to send, you know, whatever. Something like this. I get back now,
not just an invalid message, a 403 status code. I actually get back the actual error,
of what went wrong. Right now, just one field is wrong. But, you know,
two fields can be wrong, three fields can be wrong, so on and so forth. That is what ZOD
lets you do. It lets you describe the schema of your input to the backing. And then,
from time to time, you can validate things. Even though you can use this in a hundred
different places. This job is simple. Given an object, it can verify that the shape of the
## [34:00]
object looks a certain way. That is the job of ZOD. One common use case is this,
but this can be used in, you know, bunch of other places. If two backends are talking to each
other, then also you can use it for, you know, schema validation and making sure that
some other backend is giving data in the shape or not. It is used a lot in, you know,
OpenAI requests. If you're ever doing a JSON compatible OpenAI request using Node.js,
you will see ZOD being used over there. You define the schema well. So,
LLM knows that LLM doesn't send data in which format. If you go to the, you know, if you go to, you know,
whatever, chat cpt.com. And say, only return me valid JSON of this format. User string. I want you
## [34:30]
to return a random name. Something like this. You say LLM. LLM may or may not return it in the same
format. In this case, it did. But you can't trust the LLM. So, what you can do is, whatever
input the LLM returned, you can use ZOD to verify that the input is not right. Another place ZOD can
be used is validating the response of an LLM and making sure that whatever format we expected it to
return the data in, did it return the data in the same format or not. That is another place you will
see ZOD being used fairly often. Do you guys understand the concept of ZOD? Generally,
what is input validation? Why is it needed? Let's see. Okay, simple enough. So, you know,
## [35:00]
simple to do task from this point. Wow, everyone understood. Beautiful. We call it here. I'm very,
I don't call it tired, but just my stomach is upset as fuck. So, how are we doing? Do you guys
have any questions for me? Why not just use a regex for validation? Regex for validation of email.
Regex is used for validating certain patterns. Email. It made our life so much easier when
we were using, you know, 1.9 of code. So, you literally check that email is of specific format
or not. So, if regex, which is, you know, whatever, slash, in this case, you know, I don't
## [35:30]
know, you know, written regex, whatever, you know, something like this, forward by this,
forward by this, forward by this, star, at the rate of, whatever, a lot of other things,
star, dot, dot, you know, whatever, something like this, dot match email. Who wants to write
regex logic like this when there is a very nice z.email single function that you can use to do the same
thing? That is why it's a good idea to, you know, use ZOD rather than writing regex yourself.
Let's do a review class at some point. Not today. I'm not using SQL database, but you know,
## [36:00]
MongoDB is enough. Not really. Probably not enough for, you know, the long run. Initially,
it's fine. But there are classes. Go through them now. But yeah, I made a website. Okay,
answer that. Length of the hash. It is, you know, Bcrypt output format. I think 64 bytes. Same
as though for 1st 256 bytes. So, whatever is, you know, the output length for Bcrypt is the final end of
the hash. What does pool.query do? It queries the database. I mean, this should be obvious,
right? Pool.query. Go to the SQL class you'll know. It is a pool of connections that you create
to query the database. Why is it an async call? Is there also a sync function? There is a sync
## [36:30]
function. It is an... That is a good question. It is... Hash is an async call. Why? There is a
hash sync to do it synchronously. But there's probably a good reason why they compare sync to you. So,
no, there are sync versions of it. Yet, they do provide async versions. Always a good idea to use async
versions. The question is, what exactly? I think there's some cryptography task that is being offloaded to
the OS, which is why it's asynchronous. I could be wrong. We should, like, you know, Google this and
figure out. Okay, what exactly is the asynchronous part that the JavaScript thread is not doing and
## [37:00]
someone else is doing? When you call it hash and compare. I'm sure there's, you know, something
that is being offered to the operating system. But we don't use Bcrypt library, then do we... Yes.
So, before Bcrypt was there. So, Bcrypt was there or became popular, I don't know. But when I started,
when I had this class back in 2015, when I was taught about salts,
you know, the actual hash is also stored. But yes, if you use your own algorithm, you will
have to create another field over here called salt, and your password will just be the password hash,
the salt will be the actual salt. Could also, if you hash, if you hack a few databases,
you'll find, you know, users field, users table, there is a separate field called salt.
## [37:30]
Also, here in the code, we are using require, but generally import. Yes, we will reach the import
syntax very soon, as soon as we, you know, whatever, reach TypeScript. Then let's use the other
syntax from there. Can you share any go plus react over source code ways? There is ListMonk. ListMonk,
let me write it down for you, which is in the same stack that you're looking. No, it is go plus view.js,
I think, but you know, close enough. We are awaiting every async request. What's the point of the whole
thing? If we are awaiting every async request, what is the point of the whole thing? If we are awaiting
## [38:00]
every async request, what is the point of the whole thing?
How to design a standard password in Zod? How do you make sure, you know, okay, one uppercase,
one lowercase, at least one number and one special character. How do you check something like
that? You will have to write a function. Verify. Custom logic for password in Zod.
## [38:30]
Yeah, dot refine. There we go. So dot mean dot refine, the value I have. Now here, whoever was
into rejects, you know, getting very excited about rejects. There you go. There is a rejects that
ensures that at least a Zod ke bich mein character ho. Nahi hai to ye error through ho
jayega. And then you know, you can add similar more refines over here. You dot refine, at least
small A to small Z ke bich ho na chahi hai dot refine, at least, you know, whatever.
Exclamation se leke, you know, whatever. Hash, in may se ko yek ho na chahi hai. And then the last one is you know,
numbers, I guess, ke in may se at least yek ho na chahi hai in the specific whatever. So keep refining,
use the refine function five times, or four times in this case, to check if there is at least one uppercase,
one lowercase, one special character. Only thing, other thing to know over here is what this is,
## [39:00]
which is rejects, which is like fairly simple, so just google what rejects are. I've heard of
joey, I've never used, I don't know if you can even pronounce it joey or something else,
but I've never really used it. I have almost always used and seen TypeScript everywhere.
Even though this sort of looks very similar to Zod, also seems to like do something similar to Zod,
but I have no opinions on either why one might be better than the other. Looks, you know,
simple enough or similar enough to Zod as well. So this might be another one to look at.
Anything else? Why not compare hash password to the password DB? Oh, because
## [39:30]
salt to DB in here, you can't sign in here, if you hash the password,
hash database before salt, you can also hash that also works. You can first get the password from the
database, you know, then you can say, you know, const unhashed password is, that is exactly what
this compare function does as a standard code. Compare function kha ra hai? Isi mein se salt
nikal raha hai, isi mein se salt add kara hai, isko hash kara hai, dononko compare kara hai,
you can write that logic yourself also. But either way, you will first have to hit the database
to get the salt from the database, right? You get the salt from the database, append it to the password
that user gave, hash that and then compare that with the entry in the database. But that is exactly what this guy does.
## [40:00]
Alright, any last questions?
A way to make sure that we will still wait till the request returns the response.
We are awaiting every asynchronous call, so aren't we wasting asynchronous ability? The code feels
very synchronous to me.
AD happen. Do you understand well, you know, what asynchronous and synchronous calls are?
What cases do you use async for? If you have an await over here, so your JavaScript thread can,
you know, handle other requests to other things. A way to make sure that we will wait
## [40:30]
to get the response, we are awaiting every asynchronous call. Yes, you know, like this,
or this. So aren't we just wasting asynchronous ability? No, we are using asynchronous ability.
This is an asynchronous function call, we are awaiting it. And hence, we're using the asynchronous
ability. What that does is, is your thread hai, or chizay karne chala jayega, while you are
waiting over here. While you are waiting on this select star query, the thread will start to do other
things, which is a good thing. We are not wasting asynchronous ability, we are using asynchronous ability.
The code shouldn't be asynchronous, because database calls are never synchronous, and you know,
neither is this hashing calls that we're doing. Can you please cover secret
## [41:00]
management of JWTs in some class? And swagger? Sure,
Swagger should be easy enough. Secret? JWT secrets? Secret management for JWT secrets?
What is that? You mean generally secret management, like things like Doppler, or
where environment variables are stored, I think that's what you mean? I'm happy to,
sounds like a good topic to add.
Does bg.hash always have a promise? Yes. If you hover over it, you will see the return type is a promise.
But you can call hash sync in case you don't want to return a promise and simply return
a string. Feel free to use hash sync over here. But almost always, you know, async calls will be
more performant than sync, because the JavaScript will be able to do other things.
## [41:30]
All right.
Cool. I don't learn anything new these days. When someone asks me, do I follow videos? But when I do,
you know, mostly just practice, man, one project at a time. Pick a project, start building it,
you'll run into errors, Google them, use AI well to understand the issue and, you know,
keep going from there. That's usually what I do. I will call it here. I will see you guys. Oh,
man, we have another class tomorrow morning. You'll see my hazy face, because like,
early in the morning over here, it's not early, it's like 8:30, but whatever, it's early for me.
I will see you guys tomorrow when we do Rust part three of the videos uploaded,
part two kalena, part three should be simple enough, and then we also have a part four for us,
which is what we'll do next week. I'll see you guys in tomorrow's class. Bye-bye.
