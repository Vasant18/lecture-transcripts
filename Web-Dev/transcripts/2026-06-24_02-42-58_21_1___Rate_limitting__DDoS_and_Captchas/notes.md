# 21.1 | Rate limitting, DDoS and Captchas

## [00:00]
limiting DDoS and CAPTCHA. That was the third thing I was forgetting about. Rate limiting DDoS
protection. What is DDoS and CAPTCHAs? These become useful when you reach a certain scale. So
you don't have to worry about them for a long time because no one's using your website. No one
is trying to attack your website. But at some point when you become big, by big I mean if you
either raise a funding round, then you will see a lot of these attacks. If you somehow get famous
amongst hackers, these people are making money. You will see these attacks come and then you get
approached from someone. Hey, we are the ones attacking your website. Please give us $10,000
else we will keep attacking it. Your users will suffer. So that's when you reach this scale of
attacks. We'll understand what are these attacks. We'll understand how do you fix them. The most
common ways of fixing them today. And we'll go from there. That's going to be today's class.
## [00:30]
Without any further ado, let's get right into it. Let me do a quick poll to begin with. How many of
you already know this? Rate limiting DDoS and DDoS. How many of you already know this? Not a lot of
people. I mean 70, 30, actually 65, 35, 40. Who people do? Again, as I say, the most interesting
slide here is exploiting one in production. I would urge you to try this. And if you are able to exploit
it anyway, let me know because you know, this is one of our own websites. But other than that,
it's going to be fairly easy stuff. There is a decent bunch of coding, if I'm being honest,
I valid some code here. We'll try to implement a service. We'll try to attack the service. We'll
## [01:00]
try to fix the attack in the service. So it's going to be a combination of coding as well
as theory. But you can skip the code because the code is very straightforward. Let's get
right into it. Why rate limiting? Maybe even before that, what is rate limiting? Sounds
like a buzzword, but pretty self-explanatory, right? If you are on a website, if this is your
backend of your website, rate limiting could mean you limiting the number of requests that
can come out. If there is someone who's sending you a post request, and they are sending you
this post request again and again in a for loop. If someone, let's say, wrote the code that
looks something like this for let i equal to zero, i less than, very big number, i++,
## [01:30]
axios.get your website.com slash API. Anyone can write this code. This is not too difficult
to add. I can write this code right now. And I can attack a website. I can send them a lot
of requests. I can choke their server by sending a lot of requests. Rate limiting, as the name
suggests, means you limit the number of requests that can come from a certain IP, a certain user,
so that people can't choke your servers. Even if they want to, why would someone want
to do this? For fun, to extract money from you, as I said, people do this very often as
## [02:00]
the company becomes big to extract some money from you. Because if they are sending so many
requests, a real user that's trying to use their service, a real user that's trying to
use their service, won't be able to because the server will be choked. So, very common
attack vector is to just send a lot of requests to them. So a very common thing to do on your
backend code is to rate limit the requests. Now, a lot of times rate limiting happens
directly in your express server, which means at the application level. What do I mean
when I say application level? I mean, the request does reach your application. It does
reach your Node.js server, but you immediately prevent it. You immediately throw it out. That
is one way to rate limit. What is another way to rate limit? The code will not even reach
## [02:30]
your server. The request will get blocked at the load balancer level. Or if you might have
heard of API gateways, you don't, you make sure the request never reaches your actual
Node.js server. It gets prevented even before. Before the request, firstly, the URL that the user is sending
a request to is never your actual server request, in this case, or actual server domain, in this
case. It is some load balancer URL, and you can prevent or rate limit the user here at the
load balancer so that your main Node.js process never even has to receive the request. So these
are two ways you can prevent or rate limit a user. We'll be discussing both of them, application
## [03:00]
level as well as one level above it by using Cloudflare proxies. Why do you want to do
rate limiting again? To prevent overload, rate limiting controls, how often a system can make
a request to a service, mitigating abuse without rate limiting. An application could be more susceptible
to abuse, such as brute force attacks. What is a brute force attacks on passwords? What
is a brute force attacks on password? Yeah, I will send a request. Slash, sign in, comma,
username, harkirath@gmail.com. And password, some, you know, random password that I'm cycling
## [03:30]
through in a very long list. Let's say I have a list of common passwords, 123, 123, 123,
random, 123456. And I just cycle through this array and send these requests from this, you know,
up level array. This is a brute force attack. You are brute forcing all the common passwords
that are there to try to be able to sign in from the user. This is another reason you might want to want
rate limiting, so that no one can abuse your service. Number three, managing traffic in high
traffic scenarios, like a ticket sale for a popular event, rate limiting helps manage the load on a
server, prevent crashes, ensuring a fair distribution of service, like bandwidth and access to purchasing
system. Lastly, DDoS protection, which is something we'll get to eventually. The rate limiting doesn't
## [04:00]
necessarily prevent DDoS protection. So this isn't really a point that should be here, but let's read what it says.
It says, a DDoS attack involves overwhelming a site with a flood of traffic from multiple sources. A flood of
traffic from not just one server. There isn't a single server that's sending you requests. For
example, you know, you could put a server here. When DDoS happens, when distributed denial of
service happens, keyword here being distributed, then you bring up a hundred servers all around
the world or a hundred browsers all around the world, let's say, and send a lot of requests from
everywhere. And in this case, rate limiting isn't very effective. You can rate limit based on IPs. You can be like,
## [04:30]
if this IP was sending a lot of requests, or this user from chandir was sending a lot of requests, I will block
this user. Or I will rate limit this user. But since this is a distributed denial of service attack, you
rate limit this guy, this guy is from a different IP sending request, this guy is from a different IP
sending request. So rate limiting isn't enough to mitigate DDoS. You have to do something extra. We'll come to that
eventually. Cool. That's a brief of why you need rate limiting in your application. As your
application grows, you should always have strict rate limits. Now, where do they, what is the
condition of the rate limits? It could be the IP of the user. Yeah, this IP is sending a lot of requests.
## [05:00]
Let me block it. This might be why a lot of times in college, you might go to, let's say,
check.com. I mean, this happened at my time, okay. Check.com is a website that a lot of people used to
go to to get small gigs in college. So if you know, this is the IIT RootKey campus. And I don't know
if you know this, but most campuses, like some whatever college, will proxy your requests from a
single server. So it doesn't matter what hostel room you're sending a request from. The world sees a
single IP. It doesn't matter if Harkirath is sending a request from his hostel room.
## [05:30]
Or someone else is sending a request. The world, which means, you know, some check.com server,
backend server, sees the same IP of this proxy. Let's say this IP is the IP. IIT RootKey has
like three big IPs. So let's say, whatever, 10. Some random IP. So if one user used to, you know,
overwhelm the check servers, can I want to get this bounty? Someone wrote a script. If a request comes,
I want to quickly grab it. If this one person started to overwhelm check.com, it got blocked for
everyone in the campus. No one in the campus could visit check.com because they had rate limiting on the IP
level. So that is the downside of having rate limiting on the IP level. Okay. You know, a lot of times,
## [06:00]
these IPs are shared. If I'm in my society right now, my neighbor and I might be sharing the same
public IP that the world sees. Especially in colleges, this is very common. You obfuscate
the IP, hide the IP of individual users. The same, the world sees the same IP for user as long as
they're inside the IT RootKey campus, in the IT RootKey network. So rate limiting sort of can be done
on the IP level. But as you can see, there's a downside here. So what, how, what other conditions
can you do rate limiting on? You can do it on user ID level. Okay. If Harkirath is the one
who's sending a lot of requests, let's rate limit Harkirath. This user ID can no longer send
more requests, but let's not rate limit the IP. So another common criteria to rate limit
## [06:30]
on is user IDs. The most common one is IPs though. All right. Cool. Common place to add
rate limits. Harkirath, that too means I should rate limit every request of, every endpoint of
mine, right? If I have a backend like this, which has a slash API slash user slash signup
endpoint slash API slash user slash sign an endpoint slash API slash user slash get gigs endpoint
slash a bunch of these endpoints. Should I rate limit all of them, Harkirath? Yes.
You should rate limit all of them, but the rate limits shouldn't be very aggressive. The rate limit
should something be like a single IP can send a hundred requests per second or a hundred requests
for 30 seconds. Seems reasonable. If I go to any website, Harkirath, the classics, I'm not sending
## [07:00]
more than 30 requests in let's say a 10 second span. So as long as someone is trying to access your
server at this rate, it's fine. They're probably a legitimate user. If the number of requests go above
a hundred in every 30 seconds, then you should block them. So generally though, you should have
rate limits. Your application has some set of rate limits for all of the endpoints, but these are very,
you know, these are not very aggressive. These aren't only three requests per second. These are
a hundred requests per second per user is fine. You know, even if someone is sending a hundred
requests, because if you open the network tab, there are 30, 40 requests that go out initially.
## [07:30]
If I refresh this page, you will see, you know, a bunch of requests are going out. So it needs to
be very lenient rate limit, if at all. There should be. There isn't an if at all, but very lenient.
So Harkirath, that too is simple. But there should be some endpoints that are very heavily rate
limited. I repeat, the whole application should be rate limited at some point. A hundred requests for 30
seconds or a hundred requests per second is also fine. No one exploiting your server. But an endpoint like this,
where you're recovering password. Let's say, I go to Harkirath.classics.co.in and I forgot my password.
Or if I want to hijack someone else's ID. If I want to hijack my friend's ID who I know has bought the course,
what will I do? I'll put their email over here. Myfriend@gmail.com. Whatever their email is that I know they've bought the course with.
## [08:00]
And then I will say, let's say this is my friend. I will say forgot password. I don't own this email. But I will put my friend's email and I will say forgot password. I will say yes, reset email. And an email will go to my friend.
Now an email has gone to my friend who has an OTP. What has happened? If this is my friend's Gmail, he just received an email from Harkirath.classics.co.in. Your OTP is, let's say this, 200213. I don't know this. My friend knows this. But what can I do?
## [08:30]
I can send a lot of requests. Was my OTP 00001? It will say no. Then I will say was my OTP 00002? It will say no. Was it three? It will say no. I can keep cycling through them.
And if I'm able to write a script that can automate this, I can bombard the server with, you know, whatever, 10 minutes per 6 requests. And one of these OTPs will work. OTPs are 6 rejects usually.
So what I can do is I can, even without knowing the OTP, simulate putting all the OTPs here one by one, 1, 2, 3, 4, 5, up to, you know, what will be the last OTP here, 99999. So I can keep overwhelming their server, sending a bunch of requests, and then one of them will succeed. I'll be able to hijack my friend's ID.
## [09:00]
This is a very sensitive endpoint. This specific endpoint, whatever that endpoint is, which you can see, if you click on inspect over here, and, you know, go through the process again, if I go through the same process one more time, login, put my friend's email, click on forgot password, reset password, and now, whatever request I'm sending here with the OTP, I can look at what request that is. Submit. It is this request. It is a request to harkirathapi.classx.pro.in/get/otpverify, this one. So I can write some code, right? Here, this was the request. Very long request that's going out. I can put it inside a for loop. For let I equal to 0, I less than.
## [09:30]
i less than axios.get something like this you get the idea but the otp will keep changing based on i
and then one of these requests will succeed i'll be able to reset on my friend's password which
means this endpoint should be heavily related can i use only three requests a second or four
requests a second so that even if the person is brute forcing it takes them years to brute force
through all six digit passwords so you have different rate limits for different ones and
the one that you should definitely have rate limits on are endpoints like these wherever you're using
six digit otps you should have uh aggressive rate limits this was the attack that this guy did i
## [10:00]
don't know how many of you know anand prakash i think is his name who's a very who is also a very
famous bug bounty hunter and this was the request that he did as you can see he there are tools that
let you brute force so he you know put the request in the brute force tool i think this is burp proxy
i could be wrong but mostly this is burp proxy it's a very famous tool that hackers use and he put a
lot of otps there yeah there are only 99 99 otps he put a lot of otps there and then one of them
actually ended up um resetting the password for the user so this was a bounty that he did and you
know now this is a very common attack whenever you're doing whenever you're pen testing a website
one common attack vector is to go to the o2p flow and see how rate limited this endpoint is or it
## [10:30]
isn't i think he won like 15 000 this was one of i don't know one of the first ones of his bounties
that i saw and then eventually he did a company lot of things but very common attack vector okay
this website had it i have emails of people reporting okay this specific endpoint is you know
problematic you should fix it um and then eventually we'll see we'll try to attack this website today
and we'll see how the attack gets prevented from the backend cool that is a common
place to add aggressive rate limits generally you should have rate limits throughout your application
let's implement a basic reset password flow and we'll do a pull and then we will proceed to the
site but let's try to create the functionality for something like this what are the endpoints that
the backend needs to write and what all requests does it need to accept of course this is one endpoint
## [11:00]
that we need to write otp verify another endpoint that we need to write is you know the end point that
actually gets called when you click on reset password and the email goes to the user let's try to simulate
both of them right both of them let's try to attack them let's try to save the attack so basically you
know simulate everything we've talked about are we good to go is this clear is this simple stuff or is this slightly hard
this is clear so let's proceed to writing some code then again there are two endpoints we have to write
so fairly straightforward stuff but we'll go slow let's initialize an empty type script project would
urge you to do the same if you want to try it out you can also just look at the code because it's
## [11:30]
less than 15 20 lines of code you know even if you don't write it i'm sure you do understand it
which is what matters let me create an empty folder over here call it week 20 and testing
and inside this folder i will create multiple folders because we have to create the backend then we also have to
write the script that attacks it so create multiple folders here i'm going to create the first one
called backend and then inside this backend folder is where i'll be writing all the backend code that
will be vulnerable then right next to this backend folder we'll add another folder that attacks it
let me open week 20 and testing in visual studio code would urge you to do the same in case you're
## [12:00]
following along totally fine if you're not because fairly simple stuff
i have a backend folder over here let me just introduce the other folder as well the attack
folder first we write the backend code then we'll write a script to attack the backend
how do you write the backend code done this a few times now first initialize a repository inside
cd backend and then npm init -y to initialize a package.json npxdsc
we have done this too many times i'm not explaining what's happening here then update the rootdir and
## [12:30]
the outdir in the keysconfig.json
rootdir
outdir
then charge your laptop before it dies
all right what's the next step install dependencies what are we writing we are writing
the backend of an application that lets you reset password so we want to create an express server
or an http server to add the right set of dependencies and then here is some basic code we
can write it ourselves as well but let's go through it it's very straightforward the only
difficult thing might be this what is record we've discussed this in advanced typescript but it's you know just
## [13:00]
a way to describe an object you can also you know write this a different way if this feels a little
jarring to you this record syntax you can always
i like it a different way let me show you what the different way is create a new folder called src
create a new file called index.ts and here we will be writing all of our code i've done a few
things together so let me quickly recap i created a backend folder i initialized a package.json
here by calling npm init -y this will contain all of our dependencies then i initialize
tsconfig.json with an outdir and a rootdir
## [13:30]
just so that you know the input source code is in the src folder output is in the dist folder then i
created source slash index.ts where i'll be writing all of my code i can write the code by hand as
well import express from express and you know go from there but i've already written the course i'm
going to copy it i can also choose which one you want to do but yeah this has like already the code
the thing i was saying was if this line seems overwhelming to you okay what is a record this is
the first time i'm seeing this um then you know you one you can ignore using typescript or you can use a
simpler type something like this rather than doing this you can do this
## [14:00]
both of them sort of mean the same thing for our practical purposes so feel free to use this if
that felt overwhelming but if this also feels overwhelming then you need to do a little more
types cool let me copy the code and bring it here then we go from there
let's look at what the code says import express from express const app equal to express and a put
assuming this is straightforward just an import and initializing the express application
app.use express.json because we will be sending some json data in there you need this middleware
to be able to pass that json data if you're sending json data in a post request in body
## [14:30]
this is needed to be able to pass it we are maintaining an in-memory store we are not
creating a database we can if need be and we can create a database and you know put the otp
requests there and you know stay store the user's otp there we're just putting it in memory for now
because this is just to simulate such an environment a post request to slash generate otp this is the
request that will go out whenever the user generates an otp which means whenever the user is here clicks on login
puts their email clicks on next when this forget password they click on when they click on this
and they click on reset password when they click on this button the request that goes out that
## [15:00]
actually emails the otp to them that generates the otp and stores it in a database that request
is this generate otp request and the other request that we have is the reset password request
which the user sends when you know they try to reset password or you know put basically this
request that goes out on the second submit only in our case we take the otp as well as the new
password from the user aspect of this website seems to have two stages you first put the otp
request goes out then you put your new password we will put everything in a single request let's
look at the contents of the request very simple we take the email from the user itself this seems
unsafe no this is not unsafe right i can put anyone's email over here it's not like i'm restricted on
## [15:30]
putting my own my own email you can do forget password you can go to facebook and do forget
password for any random email that you want so this email can be taken as an input from the user
there is no security vulnerability here you don't need to extract it from a cookie this isn't an
authenticated requests i am logged out over here as you can see i see sign up sign in which means i'm
locked out yet i can send this request for any random email so this input can be extracted from
the email and sent out in the in the input the email can be sent out in the input if there is no
email we send them a 400 status code if there is an email then we generate a random otp this code
generates a random number between 0 to 9999 very straightforward if you don't understand it
## [16:00]
feel free to put it in chat gpt but you know in fact this code will make sure the six-digit code is
between this to you know 9999 you get the idea so you get a six-digit code
in this otp variable you store it not in a database but just in memory for now and then you
log it on the screen we don't actually send out an email to the user ideally you should
send an email here all right i'm hoping it's straightforward it is a generate otp endpoint
that takes an email as an input generates a random otp stores it in memory because it
## [16:30]
means to later validate it as well okay when the user actually sends you know the otp along with
the new password so stores it in memory logs it and then let the user know otp has been generated
please check your email of course we're not sending an email right now but ideally you should have
some logic here to send the otp to the user on email as well that's the first endpoint what is the
second endpoint and for our convenience we're also logging it on screen so that we can get it in
the log and you know try to exploit the second endpoint but even if you don't log it we are
attackers we don't we don't anyways have the password we will try to attack the second endpoint
and hence even if we don't log it it's fine you know we'll be able to attack the second endpoint and
randomly generate an otp the second endpoint is what the attacker will hit with the bunch of random
## [17:00]
otps yeah you know is your otp is your otp one zero zero zero no is it this is it this so on and so
forth this will be brute force by the attacker what does it do it takes the email the otp and the new
password as an input yet this user had tried to reset their password had tried to send this request
this is their otp and this is their new password that they want to reset on their account if either
one of these does not exist you return them a 400 status code if all three exist you check is the otp
correct is the otp the same otp that was used to generate the specific users otp when they
## [17:30]
wanted to reset their password and if the answer is yes then you're good to go you can reset their
password in the database of course we're not doing that here because there is no database but you get
the idea you have a here you will write the logic to actually reset their password and then you know
feel free to delete it from the store because the password has been reset and you let them know your
password has been reset successfully if not you tell them invalid password if i start this application
and ts3-d2 compile the code and node dist/index.js to start the code it starts on localhost:3000 let me try to hit
these endpoints as i normally would as a normal user not as an attacker what is the first endpoint i would hit
## [18:00]
ideally i would hit them of course in a ui but since we're testing it what is the first endpoint i will
hit localhost:3000/generateotp i want to generate an otp on my account what is the body that i will
send here this is the email that i want to generate an otp on if i send this request the body that i get
back is otp generated and logged in the real world it would go somewhere as well we have just logged it
in the real world i would go to my email i would get the otp what would i do next let's see what the
log otp is it is 700167 so let me copy this what is the second request that i will send out from the ui it'll be
## [18:30]
slash reset dash password this will be the second request that i send out with my otp and the new
password reset dash password with this is the otp that was logged in the real world would be emailed
but right now it was logged and this is the new password that i want to send if i send the request
it says password has been reset successfully if i send the wrong otp over here then it will say invalid
otp do we understand the backend i'm assuming it's simple but if you have not done express at all
then it might be a little difficult let me do a quick poll before i proceed to writing the attacker
logic but do we understand the backend logic how would you create the two endpoints in a dummy fashion
## [19:00]
we're not putting things in the database we're not doing a bunch of things we're supposed to do
because this isn't a real application but you get the idea great 92 is beautiful so let's write the
attacker logic then we already know the endpoint to hit we already are javascript developers we can write
some logic that looks like this for let i equal to zero i less than you know whatever some big six-digit number
i plus plus axios dot get or whatever axios dot post this shouldn't be too difficult to add
so i would urge you to write it yourself given you have you know this service running let's say
on localhost calling 3000 can you write this logic in the next eight minutes yourself or maybe next
## [19:30]
seven minutes now yourself to attack this specific server and brute force reset password and reset the
password for it try it out what is otp store here so everyone try it out write it yourself the second
folder that i created here attack try to create a node.js process golang process doesn't matter your
choice language is your choice whatever language you want to write it in but try to attack this backend um
does it change the otp every for every single person yes it is a random otp that is generated for every
generate otp request so every user will have their own request what is otp store it is a place where
we're caching here this email had this otp we have just generated this otp for this email so that
## [20:00]
whenever the second request comes we are able to check yeah is user ka otvi for this user was this
the otp that i generated the otp that they're sending that is why you need otp store a place
where you're storing all the otp is given the emails
if you've done medium assignment you should be good to go any more questions in q a let me summarize
everything i've done until now and then we will proceed for everyone who understands everything
write the attack logic and i will also write it in three more minutes so the next three minutes i
write the attack logic there are some hints in the slides to quickly recap what we have done since
the beginning we introduced rate limiting why do you need to put limits on users specifically how many
## [20:30]
requests they can send if this is your backend you should be protecting your backend code this is your
backend code you should be protecting it so that a single user cannot send you more than you know
100 requests a second let's say or 50 requests a second and if they do you should be blocking them
that is what the rate limiting means then we discussed a common use case of aggressive
rate limits here whenever you are trying to regenerate otp this can be brute forced someone
can come and put a random otp here 0001 and click on submit that doesn't work then they will put 0002
and then they will submit so on and so forth this is an endpoint that can be brute forced so you want
## [21:00]
to have aggressive rate limits here you want to rate limit the user aggressively can only one request a
second or one request a minute or one request every 30 seconds something like that
then we implemented the backend for this okay this is going to be a simulated backend this is the code
for it an endpoint to generate otp this endpoint gets hit from this page when the user clicks on
reset password and then another endpoint to reset password when the user says yeah i want to reset
password here is my otp here is my new password this we have written this we have started locally as
well as you can see it's running on my machine this we have tested in postman as well okay it works
## [21:30]
if i send a wrong otp it says invalid otp if i send a right otp it says changed that is all we've done
until now one minute and then i will write the attacker code and if you write the attacker code
try attacking a few websites afterwards smaller websites you know what do i mean by small you know
friend project your friend might have made any place where there is six digit otp logic you can try to
attack um the attack that anand also did was on a beta endpoint of facebook so facebook was trying to
introduce a new endpoint some you know beta.api.facebook.com where he found an endpoint which was
vulnerable in the specific scenario that he brute force the otps and was able to reset password on other
## [22:00]
people's account so yeah try to find that endpoint cool 737 almost there let me start to write the
code as well steps are here in the next slide which is called exploiting the endpoint let me give you
a quick postman hack in case you want it you don't need it today but you might need it eventually when
we reach when we explore the production application whenever you've written some code in postman right
okay i want to send a post request with this body to this endpoint you can export that request in
node.js golan your language of choice if you click on this button
## [22:30]
okay
and right here if you are in postman click on this button and it'll let you export the request in
whatever language you want in my case i want to attack using node.js so i click on node.js axios and it
gives me all the code that can be used to send out the same request now i can write this myself as
well it's not too difficult axios.post localhost:3000/resetpassword and then you know this body
## [23:00]
it actually has a bunch of extra headers that we don't need so it's like too fluffed out of a code
but when we hit a production website it will be very hard for us to keep track of you know all
the body that's being sent out all the headers are being sent out so it's a good idea
Thank you.
## [23:30]
So whenever you're hitting a production website, copy the request, bring it to Postman and export it from Postman to Node.js and then I'm going to just copy all of this code and build on top of this. You can write it from scratch as well. Whatever you prefer. I'm just going to reuse a lot of this. It's become super helpful. Once I got access to someone's RazorPay, I'm not going to say who, but another educator's RazorPay account.
## [24:00]
And then I hit a specific RazorPay endpoint. If I give me the last 10 purchases, I got their last 10 purchases. Then I hit it from Postman, got their 10 purchases because RazorPay limits only get like 10 purchases at a time. I copied the code from here, wrote a for loop and exported all their purchases for the last one year.
## [24:30]
Then I realized, because I was able to see all the purchases, right? So that is another place where this becomes very useful. If you can only hit a paginated endpoint with 10 requests at a time, then you can get that request here, export it out from here and then, you know, loop over it. Cool.
Let me copy this code. Let me open Visual Studio code and let me try to attack it. CD.CD attack. What is the first thing you do? NPM init-y to initialize a package.json over here.
## [25:00]
Npxtsc-init to initialize a tsconfig.json. Change the rootdir to ./source. Change the outdir to ./dist.
Now, paste everything that Postman gave you. Postman literally gave you the code to hit one endpoint. Paste it here.
Of course, it will say Axios is not there. So you will have to install Axios by doing npm install Axios.
## [25:30]
And since I'm using TypeScript, I have to replace the required with an import. Import Axios from Axios.
And now, I have all the code to hit the endpoint. Now, this is a little too verbose of a code. I don't need a lot of these headers, but let's keep them.
You can, you know, very easily write this code yourself. It actually should be very simple. Axios.get or whatever, you know, Axios.post.
3000 and then, you know, the body has the email, OTP, so on and so forth. So, you know, this much is good enough.
This is a little too verbose. It has a bunch of extra things, but we will just try to reuse it.
## [26:00]
This is the thing that finally sends the request.
This is the first time I'm seeing this. I have seen Axios.post.
I've seen Axios.get. What is Axios.request? It's another way to send a request where all the parameters exist here in the config variable.
So the method post, headers are these, body is this. That's how these guys export it.
Feels jarring. You can choose Node.js native over here. It will give you how to send a request using fetch as well.
Even though, you know, I don't know. This seems a little too difficult. Axios is the easiest.
And as I said, you can actually get rid of a bunch of these headers. It will still work.
## [26:30]
The question is, how can I for-loopify it? How can I put it inside a for-loop?
And the answer is pretty simple, right? If this is the code that sends a single request,
why not put it inside a function, async function send request with an OTP
as an input and then just replace the OTP over here with whatever your input is.
I have created a function called send request and now I can just call it inside a for-loop again
and again send request for one, two, three, four, so on and so forth. So that is how you sort of,
## [27:00]
I'm assuming this is straightforward. Just took the code and put it inside a for-loop. Again,
you can also replace all of this with something like this, axios.post, localhost.3000 and then
body will have, you know, OTP that will come from arguments and then email will be whatever your
hard-coded email was and so on and so forth. So if you want to keep it clean, keep it clean.
If you want to copy from Postman, because you will eventually have to copy from Postman when
we are hitting a production website. So, you know, feel free to use the code that Postman gives you.
Just put it in a function so that it's a generic request now where you can keep changing the OTP.
Let's try to send this request with some random OTP. Let's see what we get back.
I would also want to do one more thing here. I would not do an axios.request.then. I would await it.
## [27:30]
I would await the axios.request rather than, you know, whatever the thing that Postman gave me
because when you're sending these many requests, you should batch them. You should send 200 at a time,
300 at a time, not everyone together. So you need to await this so you know that the first 100
requests have happened, then you'll send the next 100 requests, then you'll send the next 100 requests,
so on and so forth. Cool. That is why I'm awaiting this here. That's the only extra thing I've added.
Everything else I've copied from Postman. Let's try to call it. Let's do a send request.
One, two, three, four, five, six. Let me send the request to the random OTP.
Is my backend running? I don't think it is, is it? It isn't. So let me start the backend.
## [28:00]
Node.it is slash index.js. Let me try creating, generating an OTP by sending the request to reset
password with this specific email. No, sorry. Generate OTP with this specific email and OTP has been
generated and logged. If I look at it, the OTP is 350317. I can send a request with this
OTP and that should reset my password. Let's see if that happens. Let me compile the attack code
and run it. And it says password for this has been reset to 123123, which means I can now
## [28:30]
programmatically send this request. Why not put it inside a for loop or let
i equal to zero, i less than equal to nine, nine, nine. Oh, sorry. You guys can see it probably.
Basically something like this. Nine, nine, nine, nine, nine, nine, nine.
I plus plus. And then send request with i.
Two string. You can do this. This is almost right. There's nothing really wrong in it.
Other than the fact that you are sending a lot of requests. You are sending a hundred thousand
## [29:00]
requests together or whatever million requests together, which can cause issues, especially if
you're hitting a production endpoint. It might work locally. If you hit from here to here, it's fine.
It might just work. But when you're doing the same thing, not in production, in production on a website,
this will not work. So usually you should batch the requests. What do I mean by batching the requests?
What is the other extreme? Other extreme is that I will await every request. This is also bad.
How can you await every request? Then you're sending one request with OTP1, then waiting for the response,
then sending the second request, then waiting for the response. This is also not great.
Send 100 at a time, then wait for 100 to succeed, then send the next 100, so on and so forth.
How can you write batching logic like this? This is slightly hard to write in TypeScript,
## [29:30]
so you will have to bear with me. Even this works. So let's first make this run and then we'll add batching to it.
If you don't understand batching, you might have to understand some extra code that we write here.
But first let's send bombard all the requests. It's fine. Let me regenerate an OTP here.
It says OTP generated and logged. The OTP is 392 361. I am not hard coding the OTP here. I am
bombarding the server with every OTP inside this for loop. Let's see if it does it. TSC dash B,
nor it is slash index.js. Hopefully it's sending requests. It's just sending too many. Let's see what
## [30:00]
happens. I did not write. Maybe it does not work without batching and we have to add batching.
We'll see.
It's taking a really long time. Let me log where we are at. So let's do a console dot log.
All right. That's very slow. What was the OTP? 393 261. It will take some time for it to happen.
## [30:30]
We can talk until then. How was your day? Almost there, almost there.
Again, this will not work in a production website. We'll try to hit a production website without any
batching. We'll try to send out all the requests. Oh, okay. See, it became very slow.
Even locally. There you go. So let's batch it up. Make sense. It ran out of memory. Let's batch it
and send it in 100 request chunks. First 100 requests will go succeed. The next 100 requests will go so
## [31:00]
on and so forth. How can you do it? If you know DSA algorithm, then this should be straightforward.
You can do this.
For i equal to 0, i less than 99999, i plus equal to 100, which means sending 100 at a time. For let
j equal to 0, j less than 100, j plus plus.
Send request for i plus j to string. So first you will send request for 1 to 100, then you send from
100 to 200, then 200 to 300, so on and so forth. The only other thing here is you have, this is an
async request. So you have to wait for all 100 to happen before you proceed and you know, do the next
## [31:30]
iteration over here. So what you have to do here is something called, if you use the promise
not all API, which you totally couldn't have and it is fine. I will try to explain it,
but you know, it will be a little hard, so bear with me. I will create an in-memory variable called
promises. Const p equal to an mdi. In every iteration that is happening, where we have to send 100
requests, I create a variable called p and here I do p.push send request. Hakirath, p.push send request.
Send request doesn't return anything. If you go to send request, this is an async function.
## [32:00]
It doesn't really return anything and it really can return 0. Why are you doing p.push Hakirath?
This will always be undefined. No. Let's try to log p. console.log p. Let's see every iteration.
What does p amount to? It will have a 100 values. I hope you understand that because you know,
we are running this inner for loop 100 times. But what is in this p?
## [32:30]
What am I missing? I am sure someone knows.
Oh, okay, my bad. G++. Now, let's try that one more time. I did I++ here.
What gets locked? An array with 100 pending promises gets locked. It might feel like this
## [33:00]
doesn't return anything since this is an async function. But if you ever have an async function
where you are awaiting, it returns a promise to you. It returns something that you can await upon.
You would have done this, right? What was the other approach? Hakirath, I will do this. I will do a
await over here. Anytime there's a request that's going out, I will await that request before sending out
the next request. The problem with this approach would be, okay, you're sequentially sending the request.
First request, then the second request, then the third request. What we have to do is batching,
where this becomes a little tricky. The final code, the thing that you have to await upon is
promise.allp. What does this mean? This is capital P. Notice this is capital P promise. This is like
## [33:30]
something JavaScript gives you. The same thing you might have done if you've created your own promises.
Promise.allp says here, all the function calls that happened, let them go out parallelly. When all of
them succeed parallelly is when this await will succeed and you can move on to the next iteration.
I repeat. What are we doing? Const P equal to mt array. P.push 100 requests. This iteration runs
100 times. We are pushing 100 promises to P and then we're awaiting all 100 of them. Okay, when all
the 100 requests succeed is when we will move on to the next 100 requests. And then when all of them
succeed, then we'll move on to the next 100, so on and so forth. That is how you do batching in an
## [34:00]
async request. This could totally be very difficult, which is why I will do a poll very soon. But let me
first put it inside an async function and then call the async function. And let me try to see if this
works. Then I will do a poll after this. To quickly recap, what am I doing? When I call the main
function, I iterate over all the OTPs, but now I'm sending 100 at a time. First the OTP, 0 to 100
will go, then 100 to 200, then 200 to 300, so on and so forth. I'm not sending all of them together
because when we tried sending all of them together, our process ran out of memory. Let's see if this
works. Tsc-v, no index.js. Returns a very big error. We should put this inside a try-catch because
## [34:30]
the backend returns your 400 status code if you send the wrong OTP, so the process will crash over here,
which is why you need to either put this inside a try-catch or you could have put this inside a
try-catch. Either one would have been fine. Let's see if this works. Oh my god. Let's not log the
exception over here. And let's log where we are at. Console.log i+g. Let's see what 100 requests we
are sending out again and again. So now let me compile. And now as you can see, I'm sending 100 requests at
## [35:00]
a time and you know, I've sent 21, 600, 221, 700 together. Then I move on to 21, 700, 221, 799,
then I move on to 21, 800, 21, 899, so on and so forth. So that I don't have 100,000 pending requests
because each request takes some memory. If I have so many pending requests, then you know,
my Node.js process will run out of memory, which is why I'm batch sending them. Let's see if this works.
What was our generated OTP, it was 393261. So when it reaches that stage, hopefully that one OTP
is able to, you know, attack the server.
## [35:30]
Again, we have to do some small talk. How's the weather in wherever you're at?
Almost there. There you go. Password for this help in reset. Amongst all the requests that I'm
sending out, one of them hit the right spot. One of them had the right OTP, was able to reset the
password for this email, even though this person doesn't even know the OTP. Do we understand? Maybe
other than batching, do we understand everything? Maybe batching also we understand? I don't know.
But let's do the first poll because it's about we'll be hitting a production website.
The next thing we'll do is same steps for a prod website. Do we understand this?
## [36:00]
We understand this. Great. 90%. Great. Pretty cool actually. So then 756. Might have to,
should take a break maybe. I'm happy to continue by the way. So do you want a break? Yes or no?
No? Great. Love it. Let's proceed. Let's hit a production website next. The website that we're
hitting is slide number 5. The same website that I showed you. This classic website. Let's try to
## [36:30]
reset someone else's password. Let's not do it together. Maybe you can actually. This is good.
This will be a good test of how robust the systems are here. So let's try to exploit the same bug here.
And let's see if we're able to or not. Steps remain the same. Only thing is we need to find that
endpoint that gets hit. How can we find that endpoint? Log in. Forgot password. If you are
trying this, write on your own email. Don't write on mine. What if there is a bug? Then you get access
to my email. Click on forgot password. Click on reset password. Now, whenever I click on submit,
the request that goes out, I need to, I need the exact structure of that request. Is it a get request?
## [37:00]
Is it a report request? What endpoint is it on? What body does it send? So on and so forth. How can we do it?
You can go to the network tab. Now this website blocks the network tab. If I right click,
it's not letting me right click. So how can you bypass that? Open a new tab. First, open the network
tab and then go to this website. And if you do see something like this, a debugger post somewhere,
then click on this icon right here and then proceed from the debugger. You might see this.
Seems like it. I don't know. Maybe you don't see it. If you do, make sure you release the
breakpoints and click on the next arrow. Click on login. Put a random email. Forgot password.
## [37:30]
Reset password. Email has been sent out. Now, let me click on submit with some random OTP. 999-999.
Submit. And I was able to get the exact request. What is the request? It goes to
harkirathapi.classics.co.in/get/otpverify. Some, you know, get request with somebody. I don't care.
I don't have the mental capacity to look at every request, every header that's going out. So what
will I do? How can I copy over this complete request? You can right click, click on copy,
and click on copy as curl. Curl is another popular way to send backend requests. Just like Axios,
see, you can send requests. If you select copy as curl. Curl is just something you can run in bash to send out
## [38:00]
requests. So if I right click and click on copy as curl. You will see, if I go to my terminal,
I can paste the curl contents here. They look something like this. It says, it's selected for
some reason, but curl space, the actual endpoint that I'm hitting space, these are all the headers
that I'm sending. That's pretty much it. Seems like it only sends headers and query parameters.
If I press enter, it's similar to, you know, sending the request, but from the terminal now.
And it says OTP is invalid status 203. So I can send requests like this now. Rather than sending a
## [38:30]
request from here, I can send it from my terminal. I can also import this into postman. So what can
I do? Right click, copy as curl. Make sure you're copying the right request. If you're trying this
with me, go to postman, click on import, paste the curl over here. And you should see, get, and then
this everything is populated for you. Yeah. This is the request that was going out. These are the headers
that were going out. This is the body that was going out. These are the query parameters.
Everything is here. You can click on send. It will tell you OTP is invalid. If it does not work for you,
you might have copied the request above it. Make sure you're copying the actual request, not the
pre-flight request that's right above it. Make sure it doesn't have options over here. It has
## [39:00]
get over here. Copy this request. Copy as curl. The one that's below and then import, paste it over here.
And now as you can see, it has options. So, you know, you might have copied the wrong one.
I just copied the wrong one. Let me copy the right one.
There you go. And sending it works. What's the next step? Can you guess?
It's exporting this in Node.js because I will be exploiting this server via our Node.js process.
So let me copy this Axios code and bring it to my original attacker script. This is my attacker
## [39:30]
script that I had written. Right now I was sending a request to my backend, my localhost backend where
I was trying this out. Now I will send this request over there to the ClassX server. I will try to
exploit the ClassX server. I'll send a bunch of requests there. So paste this over here.
The config as well as Axios.request. Put an update over here. So this is the request that now I will
send. As you can see, it is a get request that goes here. Why is this a get request? That their
developers know. This would be a post request ideally. You're sending some data, but their developers
## [40:00]
have written this way, their developers have written this way. The only thing that changes here is the
OTP. So I need to make the OTP dynamic. And now this function that I had written will loop over
all the OTPs and send them requests in batches of 100. Can I exploit it? Seems like it. Could this have
worked if you did this six months ago? Yes, it did. Rate limiting was added very recently in ClassX.
Because on a Saturday, if you remember, where you know, our server also went down because they
are rate limiting everywhere and we were hitting them very often. I don't know if you remember.
But they are rate limiting very recently. Now the standpoint is fairly rate limited.
If I try to hit them tsc-b node/index.js. Let me put this inside a try catch.
## [40:30]
And try that one more time. As you can see, now it's slower. Why is it slower? Because it's hitting a
production server. It's hitting it over the internet. It's not hitting on localhost 3000,
which is slightly slower. But it seems like you're able to exploit it. No.
They have blocked me. How do you know you have been blocked? If I log a response here,
you will see it's blocked. Another way for me to test it is if I go to postman and send the
request now, it says try after 60 seconds. They have rate limited my IP. It doesn't matter if I
now send them a request from here or send them a request from here. They have rate limited my IP.
## [41:00]
I cannot hit their servers for the next 60 seconds. For the next 60 seconds, I've been rate limited.
This is how you protect sensitive endpoints in production. This specific endpoint should be heavily
rate limited. General endpoints can be, you know, slightly more lenient when it comes to rate limiting.
But do you understand how the folks at ClassX have now, you know, backed me off for the next 60 seconds.
Of course, this will work after 60 seconds. But now it will take me days to reset password by this
method. Because, you know, every five requests I send, they will rate limit me. Then I have to wait 60
seconds. Then another five requests I send, they will rate limit me. So amongst the million
OTPs that I have to send, it will take me days to, you know, use this method. So do we understand this?
Do we understand how we can test this on production websites now? Will you go out next and try to hit a bunch of
## [41:30]
websites? You might find a bug name in some bounty. This is a very low severity-ish bounty, as in most
developers already know this. When this happened on ClassX, I told them, they said, yes, we know this.
Took them a long time. They finally rate limited when they got DDoSed. Then they added rate limiting
everywhere, including to this endpoint. But, you know, very ignored sort of a vulnerability. There's a good
chance you don't get paid anything. Either way, let's proceed then. If we understand how to attack a
production website, let's understand how can you save this endpoint. How have, how they might have
saved their endpoint. How can we save ours? And this is actually fairly straightforward. If you want to do
IP-based rate limiting, you can use a library. You can also do it by hand. Whenever someone sends you a request, you know,
## [42:00]
this is your backend server. You can always extract the IP of the user from the request. And you can
have, you know, an in-memory variable const user sent requests in last 60 seconds, whatever, you know,
which stores all the requests this user has sent in the last 60 seconds. You can get the IP,
const ip equal to rec. You know, whatever is the way to extract IP here. And then you can do, you know,
this thing of user IP plus plus. If this thing of user IP is, you know, whatever, greater than
some hundred requests, then you just return right here. Too many requests. So you can write this
## [42:30]
yourself. You don't necessarily have to depend on an external library, but external libraries give you
10 different things. It's just easier to use them. Which one are we using? I mean, if you use any,
the one that we're using is express rate limit, which is pretty simple. You create a limiter,
const limiter equal to rate limiter, which is something they provide you. And you provide it,
we are in this window of 15 minutes limited to 100 requests. Only 100 requests should be allowed to be
sent by a user in 15 minutes. If they sent more than them, back them off. Tell them to wait for 15 more minutes.
Then if you do a app.user limiter, then this will be applied to all the endpoints.
If you want to apply to certain endpoints, then you can create multiple limiters, one with a more
## [43:00]
aggressive limit, one with a slightly less aggressive limit, and then, you know, use them the way we
used middleware until now. Let's see what that looks like in the code, but it's actually very straightforward.
Let me copy this code. This is now the updated code of our backend. Original code had no rate
limiting, had a generated OTP endpoint, reset password endpoint, which was not rate limited. If I paste the new code,
number one, I have to introduce the express rate limit library. So let me do that.
Introduce it in the wrong folder. I need to introduce it in the backend folder. So cd.cdbackend,
NPMI express rate limit. There we go. And what do I do? I create two rate limiters.
## [43:30]
OTP rate limiter for the person who's trying to generate an OTP. And this one is,
should be more linear. There are 3,000, it doesn't matter. Depends on what your limits are.
Here it says, here only three times you should be allowed to open or hit the specific endpoint in a
window of five minutes. And what is the other one? It is how you can max send five requests in a 15 minute
window whenever you're trying to reset the password. How can I use this first OTP limiter here?
I have passed it as one of the middleware callbacks. If you remember, whenever you create a middleware,
you can either do this app.use, whatever your middleware is, password rate limiter.
## [44:00]
Then this will be applied to all the endpoints. Or if you want to apply them to some specific endpoints,
you can be like, generate OTP, OTP limiter. Reset password.
Reset password may. This specific rate limits will be used. So on and so forth. And what were
middleware's? Before your actual request happens, they run some logic and either block the request
or let it flow. That is why our middleware makes the most sense to handle rate limiting over here.
Even if you write your own rate limiting logic, you should create it in a separate middleware.
Let's see if this works as expected. Let me compile the code. Let me
rerun the code. And now, let me first generate an OTP. Let me try to generate too many OTPs.
## [44:30]
If I send the generate OTP request once, twice, thrice, fourth time, it says too many requests.
There were only three requests allowed every five minutes. So I can only generate it three times.
What is the last password that got logged? It is this 751091. But as an attacker,
I don't know the password. I will just send them a lot of requests. So if I now go back to the attacker code,
and if I update the attacker code to go back to hitting the local endpoint and not class X,
the code that we had originally written. Let me click revert. There we go. This is the code that we had originally written.
Let me try to bombard my localhost endpoint. And as you expect, you know, it won't.
## [45:00]
It'll just get retentated. So you won't be able to attack it, node/index.js.
So trying to send a lot of requests, but the response that it's getting back is mostly something
that looks like this, which, you know, reset password. Too many password reset attempts.
Please try again after 15 minutes. Cool. That is how you rate limit endpoints. And, you know,
aggressively rate limit them, especially in cases like these, where, you know, you're resetting
password and someone can brute force your password. Do we understand this? Can we proceed?
It's DDoS. Because what we've done is not enough to prevent a DDoS. So what is DDoS?
## [45:30]
How do you prevent a DDoS is what we'll be doing next. All right. Let's proceed to DDoS attacks,
which are another common attack if you want to ever make money as a hacker.
The problem with our approach is your server is still vulnerable to distributed denial of service
attacks. This is Harkirat's machine. Harkirat tried to hit Class X. Class X rate limited Harkirat.
But if all of us, let's say there are, you know, there are currently 800 people on the call.
If all of us from 800 IPs send them requests and all of us are around, let's say,
allow 100 requests, then we can't brute force 800 K or, you know, a million OTPs, right?
So they can't prevent a distributed attack. They can't prevent, I mean, they can't. What they
## [46:00]
will do is, okay, whenever, you know, an OTP is generated, they will be like, yeah, whenever
an OTP is generated, you can, at max, have three tries. Try one, try two, try two. If you're not
able to do it in three tries, this OTP expires. So they can actually do a few things to prevent
this without worrying about DDoS. And DDoS is not for cases like this. Distributed denial of service
is for something else. The name itself has distributed denial of service. Key thing to
notice, both distributed and denial of service. What is the purpose of these attacks when someone
is attacking you like this? It is to deny service to your other users. It is to choke your server so
## [46:30]
much that other people won't be able to hit it. When have I seen this in production? I have seen this
in production during an NFT mint. What is NFT mint? NFT mint is when, you know, people are buying an NFT
for the first time or sneaker drops if you've heard of them. These are the two examples I've written
here. How can you, why do attackers do this thing? On a sneaker document, when you know a sneaker is
coming out for 20,000 rupees, but its price is going to be one lakh rupees right after you buy it.
And there is a limited supply. You will try to block everyone. Okay. I will hit the back end so hard.
Okay. No one will be able to buy it so that I send in one request. One of my requests will work, but
## [47:00]
real customers are trying to mint an NFT or real customers that are trying to buy the sneaker will be
blocked. That is one reason when DDoS is done to, you know, whenever there's a limited supply of
something, let's say there's a premiere of a movie that's coming out and it's going to black market
match, it's going to be, you know, IPL seats are going on for the world cup between India and Pakistan.
Then you will see people do DDoS. Okay. If I try to create a for loop to buy the IPL match ticket,
then I will get rate limited. But if I do it from a thousand servers throughout the world,
then, you know, they can't block me because they don't know my IP. They don't know that I'm sending
because I'm choking places. That is what distributed denial of services. Usually it's for denial of service.
## [47:30]
You take the server down. You choke them. Even if they have rate limiting, you choke them from everywhere.
To charge ransom because the service remains down. You choke the server and then, you know, email them,
we have choked our server. Please give us $10,000 in crypto and only then we will relieve our DDoS.
So, you know, common attack vector. Very common or easy to fix as well. Like nothing you want to fix here.
But for the people who don't know what DDoS is, you can fool them. Yeah, we have hacked your server
and, you know, your server is down. So, you know, give us $10,000 and then you'll fix it.
Generally, whenever you see attacks like this, it's a DDoS that's happening. How does a DDoS happen?
It's super interesting. How does someone have access to so many machines all around the world?
How can someone have access to thousands of machines? And this is where a lot of ransomware comes in.
## [48:00]
A lot of times, you know, when you have ransomware, malware in your machine, in your EC2 instances,
all around the world. One common use of putting that small software in your machine is whenever
they need to do a DDoS, they will start sending requests from your machine as well. So, there are a lot
of legitimate users that are trying to visit that specific server. Cool. That's what DDoS is.
How do you prevent them? There are two ways. Captchas aren't really a way to prevent DDoS,
if I'm being honest. Let's go to the last slide, actually. The way to prevent DDoS is,
have you seen this page that you visit? This happens on TopTel very often for me. I don't know if it will happen.
So, if you go to TopTel.com, if everyone visits TopTel.com right now, some of you might see this
page first. That says, "Checking your browser before accessing..." I just screenshot it from
Google. This is not mine. But, "Checking your browser before accessing whatever website."
## [48:30]
"Take some time. DDoS Protection by Cloudflare." Have you seen this? That's all you have to do.
You can flip a setting. You can proxy your request. You can be like, "KR, if this is my domain name,
let's say, you know, app.hanexdevs.com. And this is my EC2 machine where it is deployed.
And then there are some really smart people at Cloudflare who have figured out how to do DDoS prevention.
You proxy your request via Cloudflare over to your, you know, EC2 machine. So, any request that's
## [49:00]
coming is not directly coming to your EC2 machine. It's going via Cloudflare. And Cloudflare is
figuring out, is this a legitimate request or is this coming through a DDoS farm and it's preventing
it right here. That is why you see pages like these, which are checking are you a legitimate user or not.
If not, they'll block you right here. Cloudflare will block you right here. It won't let you,
you know, let the request reach your EC2 server. That's the easiest way to get ahead of DDoS.
Cloudflare is sort of one of the biggest players in this market. If you go to Cloudflare,
Cloudflare.com, the very first thing you see here is under attack, because this was their
biggest offering to begin with, DDoS prevention. Eventually now they're any, a cloud provider only,
but CDNs and DDoS was their biggest offering. And this is a popular one. AWS gives you something
## [49:30]
called, I forgot the name, SumShield, GCP gives you WAF. There are ways to like other cloud also
produce, but Cloudflare is the one I've seen most popularly. So how do you do this? It's actually
fairly straightforward. If you want to do this, I think there's no other way of doing this,
unless you bring your domain name to Cloudflare. I repeat,
I buy my domains from, wherever, godaddy.com, googledomains.com, this 10k devs.com, I had bought
on Google domains, but I had to transfer it over to my Cloudflare account, you can see it here now,
to be able to use DDoS. I don't think they allow DDoS prevention unless they own the domain name.
They also cannot, you know, because if I'm in Google domains here and I put, you know, my EC2 address
## [50:00]
here, okay, chest.10kdev.com points here, then this request will go directly here. It will never,
you never told, okay, this request needs to go to Cloudflare, which will proxy it to this IP, right?
Which might be one of many reasons why. They expect you can bring your domain name here first.
It doesn't matter where you bought it from, you can transfer it over or buy it from Cloudflare.
Only then do we allow you to do great limiting. Sorry, DDoS prevention. Then all you have to do is,
whenever you're setting the DNS records, right? Let's say you add a record for whatever,
chess.10kdevs.com, and it's for an EC2 server that exists on this IP, you can proxy it via
Cloudflare and save the record. If you proxy it, it will handle DDoS prevention for you,
## [50:30]
protection for you. It doesn't matter if it's a front end or a back end. All requests will be proxied
via Cloudflare and they will, basically, you know, a bunch of times you will see,
your users will see pages like these because, you know, it's time to find out if it's a legitimate
request or not. Do we understand this? How can you prevent, how Cloudflare knows the street of
attack? Great question. They know that's their job, right? To figure out, these are the common
IPs from which requests happen. They have duniya bhar ka logic to figure out, the traffic
pattern here seems super weird. The requests are coming from a lot of bot farms and then, you know,
they prevent, that's their mode, right? That's what they've figured out. What does proxied mean?
## [51:00]
It means a request is going through Cloudflare. It is being proxied via Cloudflare.
Even though I've said this chess.10k devs.com should point here, it is not directly pointing
here. It is getting proxied via Cloudflare over here. In fact, I would assume if I ping
chess.10k devs.com now, it gives me 172.67.172.221. The IP that it gives me is this. What was the
IP that I put here? The IP that I put here was this. But my domain name is pointing to this. Why?
Because it is being proxied via them. This is a Cloudflare IP most probably. If I open this,
## [51:30]
what happens? Yeah, as you can see, this is a Cloudflare page. So even though I put that chess.10k devs.com
should point here, if I ping it, it is pointing to a Cloudflare server, which is eventually proxying
it to this IP. If I did the same thing on Google domains, if I go to Google domains and if I select
another domain of mine and select its DNS, you will see if I ping backend.10k devs.com, it will directly
point to this IP. If I ping backend.10k devs.com, where does it point? 13234, 13234. But in Cloudflare,
even though I give it this IP, since I said it needs to be proxied, my domain points to some
cloud server, which eventually, after checking, is this request digitimate? Proxies the request to
## [52:00]
whatever your underlying IP is. So that is how you prevent DDoS, easiest way to prevent DDoS,
do it, forget about it. Most of the attacks are gone. If you're like, even for, you know, an exchange,
all we did was turn it on, forget about it. This gets super tricky during sneaker drops. Then
you have to do 10 different things to make it better, you know, have IP-based limits, so on and so
forth. But most websites, if you're creating a website, want to prevent DDoS, put in front of
Cloudflare, you're good to go. Last thing that's left is CAPTCHAs, guys. Yeah,
SKVA's are good to go. CAPTCHAs, I don't know, you've probably seen CAPTCHAs from like time
to time, right? Let me see if there are any questions. I'm happy to take questions at the end also.
## [52:30]
So it's like, a lot of people are saying it's Cloudflare VPN. Cloudflare is a VPN.
You could say that it's Cloudflare VPN, a virtual private network. Not technically, right? It's a proxy.
It's a server that is legitimizing whether it's a request that I got on. A VPN is
something you select. Okay, this is my machine unless I'm missing something. If this is my Mac
machine and if I connect to a VPN, my request myself, I say, needs to go through a VPN unless
I'm missing something. Okay, any request from my Mac? A lot of people are saying VPN here.
## [53:00]
It's going to a VPN and every request from my Mac is going to a VPN before it reaches somewhere else.
That's what VPNs, right? That's why I use VPNs.
Oh, yeah, you also use them for office networks, things like these, I guess.
Yeah, I don't think they're the same, but I could be wrong. Probably not. VPNs and
a Cloudflare proxy are different things. That's what I would say.
In my way. Let's see more questions. Some smart questions are coming.
Please share how you rate limit the sneaker wallet use case. For that, you use WAF that
someone has mentioned. You can add more restrictions by using a web application firewall.
## [53:30]
Let's see, somewhere here only. And adding a bunch of rules here based on IPs. They are a specific
IP, you know, let's say, you know, whatever countries that you know is going to, is not
allowed to mint an NFT because, you know, cryptocurrencies are not banned there or whatever.
You can add their IPs here. You can also do no conditions here, but block requests,
like even block requests, there you go. You can add rate limits based on IPs over here.
Basically very similar to what we did, but you know, so this is a very subtle difference between
WAF, what we're seeing over here, web application firewall and DDoS. DDoS is specifically for
## [54:00]
attacks. If there is a bot form attack happening to take your set down is when you
sort of do DDoS protection. WAF lets you do proper IP based rate limiting, basically very
similar to what we did, but one layer before. Here, if this is your, this is your application,
Node.js process, you can do rate limiting here, but wouldn't it be nice if you could do rate
limiting one level before? That's what we actually do. A certain IP should only be able to send 30
requests in every 10 seconds, things like these, what we were doing at the application level over here.
Let's see what more questions are there. Say TikTok website is blocked, so it's an IP,
that is something else. TikTok website being manned is something that DNS's in India are saying.
## [54:30]
This, you can say it's an IP based man, but not probably by TikTok as well, TikTok has done it,
but at the same time DNS's will make sure they are, the government is probably telling all DNS
to register. Here, if someone tries to go to TikTok.com, basically if I try to ping TikTok.com,
I don't know if it'll resolve. So I think that happens on the DNS register level only.
Ping.blocking.tummy. Yeah, I'm sure they do it as well. TikTok themselves says if a request is coming
from India, we block it. But at the same time that happens at the domain name level as well.
I'm doing a Q&A with people asking, wait to ask questions. Why captchas? Why captchas don't work
## [55:00]
for DDoS? Captcha does work for DDoS, sort of. The thing is, captcha is used or / needed when
your request reaches, this is Cloudflare and this is your server. Captchas are needed when the request
has reached over here and you're trying to legitimize, was this request sent by a user?
Was that a bot or was that a user? What does the captcha let you do? It tries its best to make sure
you're not a robot. It gives you a bunch of challenges, right? It makes you click or tick.
If it feels like something is happening, it'll make you select a few options. So the goal of a captcha is to
make sure you're a human. Okay, the request isn't coming out from some terminal attack.ts script. So it's not
## [55:30]
related to a lot of requests coming out. It is more related to, is it coming from a human or is it
coming from a bot? Of course, the reason you might want to send requests by a bot is to, you know,
send a lot of requests together. But the goal of a captcha is to make sure you might, after the request
has reached here, after the request has reached the server, had this person done a captcha check,
did they click on a bunch of images and selected this is a road or not? That's the difference between
captcha or when you want to do captcha versus when you want to do DDoS protection. In a very big event,
## [56:00]
you will do everything. You will do captcha as well. If, you know, a sneaker drop is what is happening,
then you will make sure, wherever the browser is and then, you know, there is a button that says
buy sneaker and same for, you know, NFT drop that is happening. You will type wherever this mint NFT
button is or buy sneaker button is, you have, you know, some sort of a captcha right above it
that the user has to solve so that we know if this was a legitimate user and not. This request came
from a browser and a person solving a challenge and reaching a server rather than, you know, directly
coming from some Node.js process. You cannot solve a captcha in a Node.js process. At least
## [56:30]
you try your best or whoever is creating that is trying their best, you know, it cannot be
automatically done by a Node.js process. A browser needs to be open. Someone needs to click a few
places and only then, you know, the captcha is considered to be succeeded. Let's quickly discuss
captchas and we'll do questions. Not too difficult to add captchas. There are a lot of free services that
you added. The best ways you want to put a captcha is, you know, again, endpoints where you want to make
sure here human is behind it, which probably means, you know, endpoints that need to be very heavily
attempted. I wouldn't put it, you know, on the reset password endpoint, but a lot of times you will
see it if you go to Binance. It's a lot of times you'll see it on, uh, sign in endpoints for an
## [57:00]
exchange. Whenever you open an exchange and you type sign in, make sure it gets higher, right?
Let's solve this specific captcha. Um, what is another use, good use case of putting captcha? Any
process that you don't, that you want to make sure there's a human on the other side. So you'll see it
informs from time to time, basically. If I go to my admin dashboard, they upload courses, things like
these, basically something like this. If I go to this, you'll see there's a captcha over here,
because this also they want only a teacher to access and you're not some random guy to send a
lot of requests here. That's another good example. Cool. How do you add captchas? They're a bunch
of these. Google has its own company like what a while back. Cloudflare lets you do captchas. So,
you know, feel free to pick and choose if anyone. Most of them are free if I'm not wrong. Um,
## [57:30]
and the way to add them is if you go to the slide really quickly. Cloudflare has this offering
called turnstyle. I don't know how to pronounce it. I've never pronounced it. I've just used it.
That pretty much lets you do captchas. So if I go back to my Cloudflare dashboard,
you will see amongst the many offerings that it has, it has a, uh, offering called
I don't know how to pronounce this, probably turnstile or turnstile, I don't know, where you can add a site.
Okay, this is the site where I want to introduce captchas. Um, they have again written the logic to,
you know, show such a box, give you challenges in case they feel something's wrong, make you select
## [58:00]
a bridge, a motorcycle, things like these. Oh, so you don't have to write it. Uh, you can simply
integrate it in your website. How? Very simple. You add a website here, give it a name, whatever,
you know, let's say chess prod and give it the domains. Let's say I'm going to host it on local
host for now, but eventually you might host it on whatever, chess.com or whatever your website is.
So you should add it here. It does verify whether or not the domain that you're adding is correct.
And then it'll give you a site key and a site secret.
Realistically, how do you think this would happen? Basically what needs to happen? Um,
whenever a user is on your browser, on your website, and they're trying to do something
challenging where you want to make sure it's a human, um, they will solve a challenge and then
## [58:30]
Cloudflare will give you a token on this front end. They will solve a challenge. They will select a bunch of, you know,
bunch of bunnies from a bunch of images. And if they have succeeded, Cloudflare will create a token.
And whenever you're sending the back-end request to your server, whenever you're sending a back-end
request to your server, you can send the token along with, you know, um, whatever your form data is.
Let's say you might want to buy a sneaker number 22 for whatever rupees, 10,000 so on and so forth.
Along with the other things you're sending, you send this token. And then on your back-end,
you verify with Cloudflare, is this token direct? Was this token generated by you on a front-end
## [59:00]
challenge? And did this challenge succeed? And if Cloudflare tells you, yes, you're good to go,
is when you can, you know, actually buy the sneaker for the user. Do we understand this?
Yeah, this seems right. If you know, you want to solve a challenge by Cloudflare. Basically,
when you solve the challenge, you are talking to a bunch of Cloudflare workers.
And then this guy decides whether or not you've succeeded in the challenge. If you have,
then with all the data that you're sending, send the token along that you are the Cloudflare token.
Then your server first checks with Cloudflare, is this token right? And then if it is, then you
buy the sneaker. Hopefully that's pretty straightforward. If this is straightforward,
## [59:30]
writing the code is also pretty straightforward. Let's write the code. That might make it slightly
easier to understand. The biggest, not biggest, like one basic thing that needs to happen here is you
need to have some front-end code. The whole point of a CAPTCHA is it runs inside the browser and not
inside some, you know, some attacker service, server service in Node.js. So you need to create a
website. The first thing you have to do is create a simple ReactJS website. Let's quickly do that.
I think we've done it many times. So not too difficult to do this.
## [60:00]
Let me just quickly create it and, you know, feel free to try it in your own time as well.
Or if you want to follow along, follow along. I'll go slowly.
Let me open Visual Studio Code. I have added a third folder here along with attack and backend called
React. And here is where I'll be adding my React code, which means my front-end code with the CAPTCHA.
The backend remains the same. Let's say I'm trying to still protect the same, you know, reset password
endpoint. I'm trying to add a CAPTCHA over there. This needs to be hit by a human only.
Source/app.tsx. Let me go to React. Do an npm install. Get rid of all the code here.
And then add a bunch of logic that adds a few input boxes. Usually whenever you're seeing the CAPTCHA,
## [60:30]
not necessarily you need an input box. Like a lot of times it happens on signup. A lot of times
it might happen on places where there are no input boxes. For us, it happens on a page where we have
two input boxes. One input box for the user to whatever, put their OTP. And then one input for the
user to put there. What's the other thing? New password. There you go. Something like this.
And then a button. Then they click on to send a request to the backend.
Update password. On click. You send a axios.post localhostcode3000/ you know whatever reset
## [61:00]
password with the right inputs, which include the email. At least for now, I'm hard coding this. Of
course, this should be different in production. Let me also do it. I mean, all of this code is in the
slides by the way. So you can just copy it from there. Send a request here with the email,
you know, whatever, the OTP, but most importantly, a token. The user needs to see a challenge,
solve the challenge and we'll get a token. That token we need to put here. And what do we have
right now? I went to Cloudflare and I created a site key and a site secret. Now I need to use this
site key somehow and on the front end, create a challenge for the user. How do you do it? There are
## [61:30]
many ways of doing it. You can do it raw also. A bunch of people have created React libraries that make it
slightly easier to do it. Feel free to pick and choose whatever you want to do. You find Cloudflare logs that show how to do it.
You know, without using a library like this or you can use a library like React turnstile that pretty much
know handles encapsulates a lot of that logic for you. And you're going to use the library.
I mean, yeah, you can see it. It's fairly simple from here. Let's quickly do it once just to make
sure we're good to go and then let's do questions. Some interesting questions today.
## [62:00]
So import turnstile from this external library and then all you have to do is
put that wherever you want the user to see the challenge. Let's say I want the user to see the
challenge here and put your public site key over here. Site key is public. Site secret is
something you need to keep on your server and save. Site key can be public. So I can just put,
you know, whatever site key I have here over here. And one last thing is when the user is able to do
the challenges, you have to get the token that you can eventually send to the backend. So, you know,
set token token. If the challenge actually succeeds, Cloudflare will return your token over here that you can store in state.
## [62:30]
And then just pass into the backend along with the other things that you're sending.
That's all that you have to do on the frontend. Let's see how the frontend looks like after this.
npm run dev. If I go here, as you can see, the frontend has, you know, something like this. Right
now it feels I'm a legitimate user. It did not make me go through a bunch of challenges. But if it
felt like, you know, this seems a little shady. This IP is a little weird. This doesn't feel like a browser.
It would have made me solve a bunch of challenges, like select, whatever, you know,
select horses in these nine images. Given we have this, ideally you should have logic, you know,
## [63:00]
have the OTP in state, new password in state. I'm not doing any of that. When you click on update
password, a request will go out to the backend. And the backend needs to verify the token.
If you look at it, let me just render the token over here. The frontend has given me this very long
token. Whenever the challenge succeeds, this token comes out. I send this token to the backend.
Question is, how does the backend verify? And the answer is, it's, you just ask Cloudflare,
is this token right or not? So let's say this is the endpoint that I was trying to protect.
Here, I will write some logic. Okay. Along with all these things,
I also want to token from the user. And then here, I will do axios.get or post,
whatever that endpoint is. Let's see. You can find them in Cloudflare box. You can also find them
## [63:30]
here in the slides. There you go. Challenges.cloudflare.com/turnstyle/v0/siteverify.
So this is where you have to send a request with the token that you just got.
And you have to put your secret over here. The frontend gave you two things, right? Whenever you
created a site, it gave you a site key, it also gave you a site secret. So that you are the one
who can verify this token. So you have to hard code this token somewhere in your code,
but like, not hard code, put it in my environment variable. You get the idea.
## [64:00]
And then you can ask Cloudflare, is this correct? Challenges.cloudflare.com/turns/verify.
You send them a token and ask them, is this right? And if you look at the result over here,
it'll pretty much return, you know, true or false based on whether or not this is a legitimate
challenge that was solved by the user. So what have we done? Whenever the user is solving,
opening the page, we are making them solve a challenge. Depending on how legitimate Cloudflare feels their browser is,
they might have to solve a challenge or just tell them, okay, you're good to go.
If their site seems legitimate, if the browser seems legitimate to Cloudflare is when it will set
the token and then you can pass that token over to the backend on your extremely protected route that
## [64:30]
you have and verify over here, okay, this specific endpoint or this specific request came from a
legitimate user because the token that they have sent, we were able to verify with Cloudflare directly.
Let's see what response we get back in the result over here. So if I rerun this, reset-password,
looks right, let's go, let's start the backend as well.
psc-p, node, disk, disk, disk, disk, disk, disk, disk. If I click on update password,
the request goes out with the course error, let me quickly add course to the backend.
## [65:00]
NPMI course, app.use course, NPMI, all these types are in the slides if you want to do it yourself,
I'm just going to be doing it so we have some time for questions.
NPM run dev, sorry, psc-v node, disk, disk, disk, disk, disk, disk, disk, disk, disk, disk.
Let's try that one more time. Refresh the page, challenge is solved. You should also disable
the button until the challenge is actually solved, until the tokens are actually available. Click here,
returns a 400 bad request, email ought to be password required, but more importantly,
## [65:30]
what was the response that we got back from Cloudflare. .json, let me await
result.json to actually see the json data that we get back from Cloudflare.
Rerun the backend and then if I refresh and send the request, you will see it says,
success true, which means this was a legitimate challenge that the user solved,
the token that the frontend gave to the backend is correct. These tokens can only be validated once.
If I send the same request again with the same token, now it'll be like, sorry, uh, you know,
## [66:00]
duplicate, timeout or duplicate the specific token has either timed out because the token is only
valid for some 300 seconds, something like that, or this is a duplicate, you've already verified
this token. If I refresh, and you know, now click on update password is when.
Is the request not going out? Refresh. Network update password request went out. Nothing got
locked though, this 10Y. Refresh. Update. Oh, sorry. Sent no token. Update. Success true. If I refresh,
## [66:30]
you get the idea. Now this specific endpoint can only be hit by humans, at least theoretically.
Can you break CAPTCHAs? You might be able to put an AI over here, put a robot over here,
whatever. But you know, pretty foolproof on most cases. Okay. You know, CAPTCHA is extremely hard
to break. Extremely hard to programmatically create. It will be very hard for you to create,
you know, an attack dot, a file like this where you can, you know, spoof the token somehow and,
you know, put some random token here. Um, yeah, that's how you ensure it's being hit by a human.
Again, this doesn't have too much to do with DDoS protection. This has more to do with,
is the request being sent by a human or is this being sent by a process? Is this being automated by
## [67:00]
some Node.js process, Gulen process because, you know, the browser or Cloudflare in this case is
making sure. Okay. Is this a browser? Okay. It feels like a browser environment. Is this a user?
Feels like it's a legitimate user. Is this not a legitimate user? Then it will make you select
a few boxes and go from there and only then will it issue you a token. Cool. Do we understand CAPTCHAs
and how you can add them to sensitive endpoints? And if we do, then we're good to go and, you know,
have to take questions after. I think we've done this slide also. Alrighty. Fair, fair, fair.
93% is great. Let's open check. Okay. Okay. Okay. Okay. Too many questions. Let's start from the bottom.
## [67:30]
How are OTPs actually generated in companies? Because I'm guessing the math function might not
be the best way. Yes. So there are a few ways. Math function is also decent. If you randomize it,
you store it. The problem with the math function is you have to store it in a database,
and which is also fine, right? So the problem with a math function that like we did right now
is, which also is fine. There's nothing wrong in it. The only problem is when the first endpoint
gets hit, you store this somewhere in a DB. You store this somewhere in a DB, that specific OTP,
## [68:00]
and then when the second request comes, you verify it from the DB as well. This is just fine.
Storing in a DB is not a problem, which means, you know, random numbers in each is fine,
but usually what happens is you use an authenticator
protocol to avoid hitting the DB. Akirath, what is an authenticator protocol? I mean,
you don't have to say, but have you guys seen this?
Have you guys seen this Google authenticator application, something like this?
Have you ever wondered how it works? Do you guys know what it is firstly?
## [68:30]
Basically, what it is is, you know, it's another way to do 2FA without sending OTP to anyone,
without sending OTP via email. I basically set this up once. I go to, you know, let's say,
BrainTrust is a website that I used to use. I have an OTP that's been generated every 30 seconds
for BrainTrust. Whenever I sign up, I just use this OTP over there, which right now is, you know,
444609. How many of you have used authenticators? If you guys know them, it's slightly easier to
explain how authenticators work, then another way to generate OTPs, but you know authenticators,
most people are authenticators. So basically what happens is, when you sign up on a website that,
you know, needs to issue a lot of OTPs, they say, KRESCANKARLO, scan this password once,
## [69:00]
and that password gets stored in, you know, this authenticator app of mine. So this app has a password,
and the current OTP for Harkirat is that password plus the current time divided by 30 seconds. So
every 30 seconds, my password changes, sorry, my OTP changes, and my OTP is a function of some
password that I got initially from BrainTrust plus the current time. And the BrainTrust server,
this is the BrainTrust server, which is the website, you know, whose OTPs will refresh here. The
BrainTrust server also has my, it doesn't necessarily have my password in the database. It has a single
password, this is our auth_password, whatever, you know, some secret that no one knows. And it says,
## [69:30]
the password that Harkirat has is going to be auth_password,
plus Harkirat's ID, which let's say my ID is three in the database. So they have this in memory,
and they know Harkirat password is auth_password plus three. So whenever I ask them for an OTP,
whenever I say, hey, what's my OTP? They are like, let's say they don't give me this, they don't
give me this password. BrainTrust doesn't have any concept of authenticators. But what they do is,
okay, they create an OTP based on their in-memory password, plus the ID of whoever is asking,
## [70:00]
plus let's say the endpoint that they're trying to ask on reset_password, plus the current time,
divided by 30, or you know, whatever, 60, if they want a longer expiry. That way you have a in-memory
OTP created, you don't have to store it anywhere. And whenever the second request comes, this is
what the first request, it returns the user an OTP, which is a function of some password that they have,
plus my ID in the database, plus the router I'm trying to hit, plus the current time. I get back an OTP,
let's say 33900. And then whenever I hit the second, like I get this on email,
and then whenever I hit the second endpoint, again they do verifications using the current
auth password, plus three, plus three, plus three, plus time. So they don't have to hit the database.
## [70:30]
This is just like long story short, this is another way of doing OTPs if you want to prevent storing
them in the database, which is generate an OTP based on a function that takes some string as an
input, which could be, you know, a password plus the ID of user, plus the router they're trying to hit,
plus the current time. And you know, that is why you might see sometimes when you ask for an OTP,
you get some OTP on your phone. When you re-ask, you get the same OTP sometimes.
How do you get the same OTP? That happens when, you know, you're using time as a function to generate the OTP for the user.
Why do you do it? Two reasons. One, if you want to get an authenticator, then you have to do it.
You know, as you saw, the authenticator app is generating a new OTP for me every 30 seconds.
How is it doing it? Because it knows this password. It knows this thing right here,
## [71:00]
very long thing for me. Specifically, it knows this, it has it here, it adds it to the current time,
and generates an OTP for me every 30 seconds. Whenever I have to hit them, let's say GitHub,
I have authenticated on GitHub, on Gmail, everywhere. So whenever I hit them, I send them an OTP,
and they are like, this is the password we gave to Hakirath. Plus, this is the current time.
So they are also able to generate the same OTP that my authenticator app has.
Now, you know, they match both of them and go from there. This is a long story short of sharing.
How you create, you know, if you ever want to add two FA in your website using something like this,
you know, authenticator, this is how you add it. Cool. Start again. First question took very long time.
Akash has a bunch of questions.
## [71:30]
Lots of front end in DDoS and ETA calls backend. How does that work? No, both.
I can put a front end, I can proxy a request to my front end. I can also proxy a request to my backend, right?
Whenever I'm going to Cloudflare, whenever I'm creating, you know, whatever DNS entry,
if the DNS entry is for an EC2 server, it will proxy the request via Cloudflare for that backend as well.
So, you know, if I go here and create a new DNS record for backend.nkdfs.com for some certain IP,
1.2.4, whatever, you get the idea. This is a backend server. It's still being proxy. It'll still do DDoS protection for me.
Is it possible to write a script to change IP via VPN continuously to brute force OTPs?
## [72:00]
It's very hard, if not impossible to do what you're trying to do.
I guess what you're trying to do is you're trying to spoof your IP
without changing your machine. Is that what you're trying?
Yeah, though you have access to thousands of machines and that's the only easy way to do DDoS.
What you are trying, can I spoof my IP somehow?
If it is possible, it is very difficult. I would argue it's, you know,
very hard to spoof your IP when you're trying to send a request.
And if there is a way, I don't know the way. If there is a way, let me know.
Can you give a rough idea of how DDoS is created by proxy servers?
So most probably, the thing that it checks for is, you can actually see a bunch of this here.
## [72:30]
If you go to security DDoS, you can actually override a bunch of the rules.
So when you write them, they'll show you.
Okay, what kind of attack are you trying to prevent?
So if you go here and try to override some sort of a rule.
Block high sensitivity rules, browse rules.
It'll show you.
Okay, if an HTTP request is coming from a known botnet, then should it be blocked?
Yes, this is the rule I want.
Whatever are the common attacks that usually happen, right?
They know them.
They understand those network patterns.
They have sort of understood them over the years.
And then that's what they keep back.
Okay, there's a botnet over here.
There's a botnet over here.
There are a lot of simulated requests that come from these IPs.
## [73:00]
So they know whenever a bunch of requests are coming from a certain region.
They're like, "Achah, there's a DDoS happening.
Prevent, stop, stop, stop, stop."
That's how they figured this out over the years.
Shouldn't we do, OTP always get an NNN?
Shouldn't we do?
Yeah, you can always do that.
You can do that.
OTP will always get an NNN.
That is correct.
How to modify and apply better rate limiting over here?
That's the basic wallet setup version.
What's your question?
300 requests per 15 minutes is too less.
Seems like it is less for single IPS.
I would say it increases a little bit.
## [73:30]
But keep it strict for some endpoints.
Like, you know, the OTP endpoints.
What if frontend developer is taking as infinite requests on the backend in a user effect?
Then the user will get blocked.
If frontend developer does a mistake, sends infinite requests,
then either your server is getting choked as 20 people using this,
or, you know, the user will have a bad experience they'll get blocked,
which they should.
They should get blocked if they're sending a client request.
It's a mistake of a frontend developer, right?
Why can't we open a network tab on RKIRAT?
And how did you implement that?
I did not implement that.
But you know, you can always override onclick.
You can always capture and prevent whatever happens by default.
## [74:00]
I'm sure there's some code that's written that looks something like this.
You know, window.mouse.on right click equal to E.
Like something like this.
Not exactly this but you get the idea.
E.prevent default.
Google it.
Very simple way to, you know.
On my website, I want to prevent right clicks.
But it does nothing.
As you saw, I can still do it.
Can you explain this line?
Records are something we covered in detail in TypeScript Advanced.
Let me go and show you the exact slides.
TypeScript.
More TypeScript APIs.
I think there is records here but could be wrong.
## [74:30]
Let's see.
Partial reading record.
There you go.
Just go through this.
You'll understand it.
In attack/source/index.js access.config, why you added await on line 28?
So, if I don't add an await over here, then this will no longer return promises.
This will become a synchronous function, right?
I have defined something.
I have defined the config.
And I'm not awaiting on this.
I am just sending this request.
So, what will p.push be?
Try to implement it locally.
You'll see this returns are undefined.
Send request will not return and undefined.
There's nothing being await.
It's a synchronous function.
It's similar to doing…
I can remove a sync from here basically.
## [75:00]
It's no longer an asynchronous function.
You are not waiting for the request to go out here.
And hence, you know, here also you cannot await on something.
And you want to await on that request, which is why you can either do this.
Return access.request.
And then also you will get a promise here that you can await.
Or you can simply await it over here.
So that this function returns a promise that you can await over here.
That is why you need to add await.
If you don't add await, this becomes a synchronous function.
The send request becomes a synchronous function.
This returns undefined.
So, you're doing, you know, promise.all undefined.
And add it undefined, which there's nothing to wait on basically.
Consider this situation.
While OTP is 1-0-0-0-0.
## [75:30]
In the first quest we breached OTP, correct?
What's the question here?
Is NK devs is Cloudflare domain?
What if we try to proxy users using Cloudflare?
You can.
I just have to move, you know, from domains.google.com over to cloudflare.com.
And only then can I do it.
And I have a lot of domains now.
So I'll have to migrate all of them one by one basically, you know.
All the DNS entries that I have over here.
I will have to go to Cloudflare and add them one by one.
Which is why I'm just avoiding it.
Also, I don't, no one CDoSing us right now.
That'll be a big deal when that happens.
What if thousand people are connected to a VPN and the VPN IP gets rate limited?
## [76:00]
That's rude.
That's what I said.
If you go, if you're in a college and, you know, there's heavy rate limiting.
Then a lot of times, even though, you know, you are sending different requests from different
hostel rooms, the public IP of them remains the same.
Which is your college IP.
And then, you know, if the college IP gets blocked,
then no one is able to visit codeforces.com or whatever website that they can do.
Quickly revise the CAPTCHA logic on the backend.
So if you look at the backend CAPTCHA logic,
it says, here, I have my normal logic.
I have my normal logic to do everything.
## [76:30]
But before I do that, I will send a request to Cloudflare.
Form data is another way to send data to the backend.
You can send it in your body like we did, you know,
something like this.
Or you can send over form data.
In this case, they expect form data in the backend.
Which is why we send the secret, which they only gave us.
No one else knows the secret.
Where did they give us the secret?
They gave it to us when we created turns.
When we created a new site or added a new site over here.
Let me delete it now because my secret was exposed.
Or just rotate the secret, I guess.
## [77:00]
You got this secret.
Let me delete it because I will forget it then.
Nothing will happen really.
I think the service is free, but still.
Yeah, I got this secret from them, right?
I tell Cloudflare, hey, I'm Harkirath.
This is the secret you gave me for my site, right?
This is me.
And this is a token that a user is telling me that you validated.
Can you confirm you validated this token?
This is Harkirath.
You gave me the secret.
This is how I proved this is Harkirath.
And I'm giving you a token.
Please tell me, have you validated this on one of my websites
with this specific client ID or have you not?
And then Cloudflare tells you, okay.
## [77:30]
Have you or have you not?
Was this token verified or generated by Cloudflare or not?
And then based on that, you know, yeah.
You get a success to or false.
And based on that, you choose whether or not you want to allow the user.
We haven't touched that query yet, yes.
Just message me on WhatsApp to do this.
There are a lot of topics that you give me.
Have to add this to the list of topics.
Okay, start teaching us cross-check layout always fixed when you reshed.
Before starting teaching, just check cross-check layout.
It always gets fixed when you reshed.
Sounds good.
Basically, before I start the class, I should reshed before I start the class.
Makes sense.
Cool.
Let's proceed.
## [78:00]
Easy class.
Nice.
Is it possible to write a script?
I'll answer that.
And again, he has a notion book.
Like, how CAPTCHA works because browser only understands HTML, CSS, JavaScript.
Or am I wrong here?
What does that mean?
How CAPTCHA works because browser only understands HTML, CSS, and JavaScript.
Browser only understands HTML, well, technically not HTML, but HTML only understands HTML,
CSS, JavaScript.
What's your question?
How does CAPTCHA work?
What is CAPTCHA?
You go to a page and you see something like this.
You click on it.
What might be the one thing that they check?
Was there a mouse click?
Was the mouse movement correct?
Was the user slowly approaching this checkbox?
## [78:30]
That might be one thing they check to legitimize.
Is this a user?
If Cloudflare feels you are not a user, then what can it do?
It'll open a challenge for you.
It'll show you nine boxes, ask you to check, you know, the streets.
You select three streets to click on verify.
The request goes out to the Cloudflare backend server.
Cloudflare backend server is like, "Achah."
Seems like the person's affected the right things.
Tells you you're good to win.
Issues are broken for you.
So why is HTML, CSS, JavaScript like restriction?
Could you repeat the question?
NotionDoc.
TimescaleDB doesn't work with Prisma?
No.
No.
You have to, no.
I mean, probably not.
Yeah, there's no easy integration with Prisma and TimescaleDB.
You'll have to write the rock queries, which will be fine, right?
## [79:00]
Please, can you try to release an offline video on TimescaleDB?
I had a really hard time implementing, but wasn't able to.
Also, you're done with 0 to 1.
I'm really lost how to learn and write code.
You write the characters and complete companies.
Since many parts of your own working on code is really different.
How can I start going through, how to find one?
If you're a little confused, just start with the ones that we have in the cohort.
If you understand them, then, you know, I can recommend a few companies.
But, you know, when I do that, everyone goes there.
So just try to find one.
There are a lot of companies who have this stack open-sourced.
I've named some of them HLB.
Just try to find them.
## [79:30]
Can you give a, okay, answer that.
So far, in my prod production-based starter, we've only used JavaScript and jQuery.
And they don't want to marry any framework.
I'm anxious as I want to switch currently at 10 LPA.
But most jobs require extra experience in some framework like React.
The problem is, what else should I learn to be worthy of hiring jobs?
Just get some on-paper experience in React.
Yeah, and, you know, I would say when you're applying for a company, just tell them you work in React.
No, I don't know who uses jQuery or why someone uses jQuery today.
But yeah, that'd be my advice.
Just start coding yourself, a bunch of this logic, what do you call it, a bunch of React.
And then, you know, whenever someone asks interview, just say you have extra experience in React.
## [80:00]
Even though you have it in jQuery.
Can you give me an idea of how I can answer that?
Why are you not starting for loop from?
Yeah, you can start from, you get the idea.
No reason, just, yeah, missed it.
But yeah, you can start from 10000.
If you know that the backend, you know, has at least, that's from one lakh or whatever.
Also, the frontend code in the slides, it's not there, it's not there.
Let me see.
I think it's there.
If you go to the slides, you will find the app.tsx code over.
## [80:30]
Oh, you're not wrong.
App.tsx code is incorrect.
Let me quickly fix that.
Before I forget.
There you go.
Fixed.
All right.
## [81:00]
Topic question.
Do they track mouse movement as well or only puzzle solving?
I don't know.
I would assume they, you know, to figure out, oh, is this a human or not?
They do track mouse movement.
I could be wrong on that.
But won't WAF and DDoS come here?
But will have DDoS come at the cost of performance?
It's crucial in case of CIPRO.
No.
What performance?
Okay, there's an extra hop.
That's fine.
That's fast enough to figure that out.
And if that happens, you know, you can always turn it off.
## [81:30]
But, you know, turn it back on in case of the game.
But no, there's no very high latency that come in here.
Why is it that, you know, it needs to be fast?
I guess what you're trying to say is, you know,
it needs to be really fast for some parts of CIPRO.
And you can always not proxy them.
But I would say RUK, you know, it's worth proxying everything.
Answer that.
Is it possible to write a script to change the icon?
Answer that.
Cloudflare is for front-end and DDoS.
And DDoS, we call APS.
How does that work?
Cloudflare is for front-end.
And in DDoS, we call it for both.
Whenever you're doing DDoS protection,
okay, I think this happened because I opened this page.
## [82:00]
But this isn't the only thing that DDoS, like Cloudflare does.
You can also proxy back-end servers.
It will protect in a similar fashion.
And just because I have this screenshot,
it doesn't mean you can't protect back-end routes
using Cloudflare from DDoS.
Hello, I have add storybook to CMS.
Oh, nice.
Very nice.
Very nice.
Let's see.
Very good.
## [82:30]
This is beautiful.
This is very nice.
This will make like front-end development so much easier
because, you know, now we can just ask people to do it.
Like create components and eventually integrate them.
I will have to review, but this will reserve the bounty.
I won't do them later.
Okay.
Let me answer questions first.
I will do reviews after this.
Like, let's answer some more questions and I'll do reviews.
So far in my prod startup, we've only used, okay, answer that, but won't.
Okay, answer that.
Why are we not?
Okay, answer that.
## [83:00]
Is it possible to answer that?
All right, this someone do figure out and tell me.
I don't think there's an easy way to spoof your IP address on the internet,
but I could be wrong.
Do you know?
If I had to guess, I would say no.
There's no easy way to spoof your IP address and try DDoS without having machines.
Any Web2 companies hiring right now?
Web2 companies hiring right now.
I mean, my question is on the top of my head, but let me think.
Depends on your salary range, I guess.
## [83:30]
For humble expectations.
And a few companies of my friends just ping Ruki and reach me and then I'm happy to connect you.
I got behind internship sort of with some person, but that's like 35,000 rupees a month.
So, you know, if you are okay with that, then P Ruki, I'll connect you.
Does backend know the IP of the user when the request is being proxied by Cloudflare?
Does the backend know the...
That is a good question.
That is a very good question.
That is a very good question.
I would assume yes, but we'll have to check, right?
We can write the code and, you know, log the IP of the user.
I would assume yes.
I would assume that Cloudflare doesn't, you know, obfuscate the IP of the user,
but I could be wrong.
Don't quote me on this.
Try this out, create a server, deploy it in production, log the IP of the user,
## [84:00]
then proceed by Cloudflare and see the IP.
I would assume that IP remains the same.
Someone attacked our multi-factor authentication endpoint last week,
and these were the steps devops and seniors took to prevent it.
It's great to understand in detail.
Shubham, could you elaborate?
Someone attacked our multi-factor authentication endpoint last week,
and these were the steps that devops and seniors took to prevent it.
What were the steps?
Can you add the steps?
What if we don't opt with only numbers?
I mean, because,
huh, then if you make a less choice between, you know,
UX and this would give a very big token, then no one can vote for it.
## [84:30]
But, you know, OTPs are a thing.
Because mobile pay, you can only send,
if you send a very long alphanumeric scale,
so it's going on mobile,
how will the person send it, you know,
copy it and send it over there.
Are all these standard ways to prevent a website,
or are there many other ways?
No, these are standard.
When you reach a very big scale is when DDoS will happen on you.
Rate limiting is more for security,
less for DDoS.
And DDoS is, you know,
it'll happen for you when you reach a certain scale.
And yeah, then you need to,
basically, you don't have to worry about this for a long time.
Unless you have a lot of enemies,
or someone understands that you make money,
and then they want to, you know, attack you.
Do you have any suggestions on the website I created with the cohort knowledge?
CryptoVoters.xyz
## [85:00]
Click here to vote on the market direction today.
187?
What does this do?
I can't see what it does.
Is it just a UI?
Oh no, okay.
There is something more to it.
Bullish, bearish.
Can't vote again.
Got it.
Seems like this is a prediction market.
Something like Provo,
you vote on both the sides,
and then whichever side wins,
money goes from here to there.
Is this that?
That's a good thing to it.
## [85:30]
Um, yeah.
Any, okay, after that,
one of the CAPTCHA engineers said that
they check the history of the user,
previous website they visited,
and also check the speed of the mouse.
I wouldn't be surprised if they do this.
That's how you do it, right?
Without making them solve the challenge,
how else would they know you're a human?
Of course, they're tracking mouse or something like that.
And what other languages browser understands?
Oh, this is something,
there's something called WebAssembly.
So, you know,
you can run pretty much any language
that can be converted to assembly
up inside your browser.
So, you can basically run CC++
on a worker thread.
Yeah, that's brief.
If we don't,
if we use DDoS in backend,
it will it show in the response time,
## [86:00]
slow down response time.
Someone else asked the same question.
I will assume it's not significant,
if at all.
But yes,
if you think about it,
if you're proxying requests,
if you're adding a sub in the middle,
of course,
there should be latency,
but I'm sure the developer has solved this.
And you know,
the latency is minimal effect on it.
I remember in 2020,
people used to attack their own website
to fake their analytics
and earn money from Google sense.
God, that sounds pretty ingenious.
Later, Google policy became a very strict
and now it blocks accounts.
How does Google know the fake views are fake
when it doesn't have access to the code?
It doesn't have access to the code,
but you know,
when you open a website
on which a Google ad is running,
## [86:30]
it is able to run JavaScript
on the website, right?
So just how Cloudflare is able to figure out
why a mouse movement
or some other way it's a legitimate user,
I would assume Google does the same.
If I create a website,
harkirathwritesblogs.com,
if I spin up a same problem with YouTube,
if let's say I upload a video on YouTube
and I start a hundred machines
and you know,
start visiting the same videos
and clicking on the same video,
through some traffic pattern,
it'll realize it's fake, right?
How does it probably,
only the engineers at Google know,
how would I do it?
Or something like this,
if you're running standard ads on a website,
like harkirathwritesblogs.com
has a bunch of websites,
you know,
if someone is trying to spoof,
## [87:00]
you know,
starting a bunch of browsers,
IPs is the first thing,
are a lot of requests coming from the same IP?
If that is not the case,
that the person has a hundred machines,
then you know,
yeah, you mouse patterns,
somehow figuring out,
if it's human or not,
I think,
you know,
is a problem that Google has solved
and how they've solved it,
I'm sure,
how they've solved it,
same,
just how you figure out
if the person is legitimate on,
using a capsize,
similar thing you would do,
track mouse movements,
history,
things like these.
Well,
okay,
does batching requests
mean you're sending
hundred requests to the server,
but just one network request,
yes,
if let's say,
I want to,
you know,
good example of this is,
if you are in a,
maybe not the best example,
based on the use cases of help,
like if you're in a game,
## [87:30]
and you're,
if you're playing Counter Strike,
and you move two steps ahead,
it's a good idea to send both of these events
together to the server,
because you know,
if the events happen so closely,
if I move one step,
and then suddenly I move one more step,
two steps happen so quickly,
it's a good idea to encapsulate them
and send them together,
you know,
like two steps happen,
that's what batching is,
yes,
you are saving a network request
whenever you're batching,
you're sending two,
three network request data xr,
also,
in the Paytm project videos,
got to know that we can add a post install script
back to JSON to generate Prisma client,
yes,
you can do that,
post installs are always good,
almost always in a Prisma project,
you will see a post install with,
you know,
npx Prisma generate,
oh, cool,
that's a lot of questions,
## [88:00]
let's do some code reviews,
or are there more questions,
I'll open it one more time,
then let's do some code reviews guys,
a lot of questions,
motion doc,
one capsule engineer,
can you please help me,
all I need to transform you,
4.3 experience,
currently I have two offers,
one from a startup,
the EB sector,
I recently received funding,
60 dollars,
and other is from the KMC,
general insurance,
## [88:30]
I would be the only SD2 in the team,
of a startup,
I mean they are head of technology,
MNC also,
but they'll be a proper team,
both of them are in the same package,
MNC is a five day hybrid work week,
while the startup is a 5.5 day work week,
so the startup is full time,
working on site,
working on the first day,
and the third Saturday,
but is this remote or not,
can you write that,
really quickly I'll refresh,
I don't care about the number,
of working days,
as a student developer,
what would you choose and why,
very obviously,
I would choose the EB startup,
that has recently raised 6 million dollars,
in fact,
unless you are,
I don't know what a big company,
but if a big company,
you know,
raise up a,
or you know,
some very other,
there are technical challenging problems,
then probably,
## [89:00]
but if it's a,
Goldman,
or JP Morgan,
versus a startup,
I'll go with a startup,
learning killer basically,
as you yourself mentioned,
you'll be engineer number two,
how much will you learn,
how much responsibility will you have,
one year of pressure,
is a lifetime of,
so much knowledge,
you know,
you can,
do a lot with it after that,
you can,
if you become this engineer number two,
for a year,
then you know,
it's a responsibility basis,
you learn so much,
you will not even attend any course classes,
you will be under so much pressure,
if you have engineer number two,
so much time in your work,
which is the best way to learn,
it's a very aggressive environment,
I'm engineer number two,
they just tell me to deploy this,
I don't even know how to deploy on AWS,
I'm feeling it out on the go,
is the best way to learn,
you spend that kind of,
## [89:30]
two years under such an environment,
you know,
you're pretty solid engineer by the end of it,
in the current company,
I've only worked on MongoDB,
and I have production level exposure to SQL,
plus I am more,
well,
I think that you're worried about,
so I'm engineer number two there,
which is a great thing,
and which is why I would choose that company,
well, you know,
chilling in an MNC,
if you're a sole earner,
then you know,
MNCs are a little more stable,
compared to a remote job,
but six million have raised recently,
I think you'll be fine,
that'd be my advice,
sir,
can I ping Rookie for internship,
please do,
if you are okay with 35,000 rupees a month,
kind internship,
please be nookie,
and I will,
and of course,
if you're good,
what is the best way for us to do,
## [90:00]
if you're good,
we've made contributions to CMS,
or you know,
daily code on any website,
just point them to us,
and then happy to connect.
How many classes are left in 0 to 1?
Oh, 0 is done,
it's just,
you know,
we're letting folks in,
but I think 30 they will as well,
we'll do farewell for 0 to 1.
Topic related questions,
implement pubsub from last class,
implement queue and pub from last class,
and had created a YouTube downloader telegram bot,
nice,
let's see what we've done.
YouTube video URL,
Node.js telegram bot,
add a URL to queue,
Python worker picks it from the queue,
publishes an event,
video downloaded,
which goes where?
## [90:30]
Nice,
so you post a video and download it for you,
pretty,
pretty good,
and you know,
common place where you want to see an architecture like this.
Yeah,
Control Shift I works,
right,
so they haven't implemented that,
if you go to,
yeah,
they have implemented right here,
they haven't implemented Command Shift I,
or whatever,
yeah,
I'm not surprised,
but yeah,
you can add them,
but it doesn't do anything,
only for rookie people,
it's a distraction catcher,
if not I click.
What if I want to communicate to a third party service,
who wants my static IP to whitelist?
I have a Cloudflare proxy in my web,
how can I give my IP for whitelisting?
What if I want to communicate to a third party service,
## [91:00]
who wants my static IP to whitelist?
Okay,
I've,
if I have Cloudflare proxy on my web,
how can I,
there is a third party service,
that your backend will hit,
your backend,
while it's hitting them,
is not going to proxy,
your users,
this is your EC2 server.
These are your,
users,
when they hit you,
they hit you via Cloudflare,
but when you hit the external party,
that you've given your whitelisted EC2 IP,
which I'm assuming is what you're doing,
## [91:30]
you're running something here,
that needs,
let's say,
you know,
this is a Postgres server,
which,
where your IP whitelisted the specific EC2 server,
there is no Cloudflare in the middle,
so you know,
whenever it goes from here to here,
it comes from the EC2 server,
so you should be fine.
gave an interview last time from metaverse company eagerly waiting for the response should i reach out
wait no no no no wait if they're going to do it you're picking them is not going to help wait for
two weeks and then reach back out at least 10 days i was logging in and poor ux was puzzled by
it's working or not so i added this cms is the least priority right now chess then daily code
## [92:00]
then cms but what is it fix sign validation error improve the ux what is the oh okay got it
oh this could be a phone number oh so the thing is actually yeah this can actually be a phone number
uh you can also phone number you can actually have any string and for yes basically you can have
anything yeah email can be anything and password tickets probably make sense but this this isn't
necessarily just even a phone it can also be a username so yeah basically doesn't make any sense
to validation on the first endpoint uh the other ones have approved if he approved i'm happy to just
## [92:30]
merge uh oh where did he approve this oh he didn't approve this maybe even he doesn't know okay i don't
know if that's true but i think user names can be anything not just email let me confirm and then
get back like me also just i don't know if i should review here so i know um does aw shield yes aw shield
i think is the same thing as cloud field i think what does it do this is just a friend told me that
they're using i'm not sure if yeah yeah exactly the same thing um hey i am from one of those cohort one
who joined this cohort i just wanted to ask should i go for in any intern etc like this and if yes how
## [93:00]
please reply if you want to go for an internship you should seem like you're in college then and yeah
yeah the best fit to learn is uh through college uh topic related questions let's see how to how
will they track otps for multiple how actually how they track otps and you get multiple otps back
to back i'm assuming your question is uh okay so yeah i guess your question is okay i went to the
website i said reset password and then you know generated an otp and i immediately sent another
## [93:30]
reset password so they generate two otps first your otp was this second otp was this if they're storing
in a database the database now has two entries for otps here reset pass otps for user id one we have
this otp for user id one we have this otp this is valid for the next you know whatever until 20th
march 2024 and so on and so forth so like you can just yeah have you know 24 if you're storing it in
database then this but a lot of times i said use authenticator logic in which case you get will
most probably get back almost you will get back the same otp only if you use some hash based password
which i explained a while back when i was going to you know authenticator and sending up then you'll get
## [94:00]
the same password if you click on it twice and you know yeah basically get the same thing again yeah
all right uh let's do one small one and then we call it all right small material you want to ask
feel free to ask i think i'll close this a little too quickly all right how does do the ddos
have so many machines to exploit great question one they have bought forms they have bought this
because it's a profitable business two a lot of times malware on various machines are used for it so you
know if you very silently put a malware on your machine not do anything when they have to ddos they will use it
so i don't know ds is a financial internship oh yeah it should be fine so the creator only so i don't
think he laughs as long as you can code good full stack stuff you'll be fine bitcoin halving is over
## [94:30]
also is binance brand in india what if i use binance now i think they're getting an fi us so i think
they're coming back to india and first question having everything is pricey can we access
.env variable by accessing the back end via console by console what do you mean console
you can get the .env file if you access into a machine that is what you mean by console and what you
mean by console why are we verifying the token in the back end when cloudflow is verifying and if the user is not
bought then it will not proceed why are we verifying the token let's say i go to the website
## [95:00]
this is the website this code is running on which machine harkirat's machine on harkirat's machine
token validation is happening right what if it failed if it failed harkirat can still send the request
right reset password with this is the new password for this email i need to make sure
the user had cleared the challenge they had passed the challenge and hence i need to send this token
along so i can ask cloudflare is this token valid and cloudflare will tell me ha ha ha this was verified
and then i will reset the password for you if you do it only on the front end even if it fails user can
## [95:30]
still send this request right user can go to postman and send this request right user can always send
this request even with this failing if there is a sign up button here that i just block until the
challenge is passed the user can just inspect element and unblock it and click on it right or go to
postman send this request you need to make sure the token that was generated is sent along with this
request so that whenever i'm verifying i verify the token as well all right one more pr does react
## [96:00]
in vhs use expo yes i mean at least that's what i asked i don't know if that's what the guy's building
but most probably yes but i don't okay cool okay that's it with the question that's the first pr
added algolia for search fucking love it very nice font daily code beautiful beautiful this is just
too expensive because algolia is not good source from what i know and you know probably not too
expensive worth trying out at the very least some pr that love is this one and you know these
understand priorities algolia search is something you know something we needed storybook is something
we needed and you know what's the candidate let's see uh search and let's see what happens
## [96:30]
ssr static integration i will review i have never used algolia friend worked here which is why i know
what the company does also they're like probably one of the most famous companies
to do search i will have to look at their api let me request review here so i don't forget um
pkg um any other pr that someone wants me to review you have that i have them requested and then you
i can prioritize yours when i start okay uh okay this one this is one this is one
## [97:00]
we probably need to hire someone to do this one i don't think i can keep up with these many prs
okay this and there you go all right uh let's see added bookmark feature you toh than already
any time you may not
but yeah pretty good i think uh
## [97:30]
okay let's do this liquid um this looks right you want to find first please not delete if you have
a box please not even delete well you can have to read a particular portion pointer when you create
one first yet if it oh this is for un selecting it i guess so one general pattern or a good thing to
know is always explicitly call delete endpoint or post endpoint don't toggle because your front end
might be inconsistent the user might feel they're selecting bookmark but you know
## [98:00]
back in which i don't know for whatever reason so always it's basically called delete user
don't toggle it in like a single post endpoint um get bookmark status
this is for getting whether or not a single where is this used get bookmark status
in the bookmark component what is the bookmark component in track card oh okay so another big
## [98:30]
thing that you're doing very wrong is
you're sending so there's a single endpoint that gives you all your bookmarks is there no so you're
sending multiple requests if i go to projects on index.com you're sending one request for this guy one
request for this guy one request for this guy one request for this guy okay is this a bookmark
that's what you're doing right or am i wrong get bookmark status is what you're doing here in the bookmark
component which
## [99:00]
track card has a bookmark component yeah basically you need to yeah i get why you're doing this because
there's probably no single way like no easy way to
this track card
there you go so yeah each card is rendering and then every card is sending a backend request right
that's bad you should get you should have basically you don't have a single endpoint right that gives
all the bookmarks that the user has that's bad you should have a single bulk endpoint have a single
## [99:30]
bulk endpoint that returns all the bookmarks you probably have it how does the bookmark how does
this work then
i get all the tracks there you go you have this right just use this yeah there you get all the
bookmarks from here why did you yeah use this in the other place as well don't send individual
requests from you know each one of these bookmark card components which is what i think you're doing
maybe you're not doing that maybe i haven't read the code enough um are you sending multiple requests
for each track card to get back the oh i should also end the recording um to get back the look
## [100:00]
if yes can you bulkify it okay there are few changes here let's move to the next one add guest
play support this will be very hard if you wanted this let's see let's see
uh user token name router dot post slash this is when the user wants to log in as a guest okay
## [100:30]
you create a guest uid you create a user and you create a token sign and return it to the user sounds
good but this doesn't exist in the database like this user token equal this thing whatever that's fine
the question is have you made so you have me changes here let's see
what's up here okay you added a player interface id user id and name okay
okay that sounds right ish name equal to game right right name the question the point is game from the
## [101:00]
right right name so i guess the question is else game new game user user id game from db
where is game from uh game from db
## [101:30]
create game if not this dot is guest game still needs to be in bb you probably need to create a new
guests table but this is not bad what you have i'll say but you still persist this in the database
basically we still need to persist this database which will not be possible because database has a
foreign key to a user's table we don't want to put the website is hard um we still need to persist this
## [102:00]
in the database um which means we probably need to remove the foreign key from
the white player to the user's table or um
yes uh can we create a probably not create two foreign keys right uh white player
probably just
create a new called guests
## [102:30]
white can other could be no here can we somehow have uh an or probably cannot on for
game to
we have to discuss the architecture um it's a good pr but um
i don't know if yeah it's just hard to figure out how do you persist in the database without removing
## [103:00]
the foreign key constraint on from game to user so figure it out to one comment here and then you know
tag me after you after you figure that out um someone wrote some smart contract let's see what it is
oh it's in solidity it's for our simple
transfer transactions dot push transfer struct what is this hardhat slash console dot so what is this
add block to blockchain is it like creating your own blockchain uh on top of it is that what this is
let's see no read me let me bookmark this what is this
## [103:30]
okay just for logging
how is this how did it not work with 2000 but works with 1000 that looks that just sounds
wrong i think i don't think it's working production unless you have already tried on production let's
## [104:00]
see oh you have tried on production let's see
uh okay
how does decreasing the timeout to download fix it
but if it does i will merge it i will test this and then issue i'm like you can still take about it's
fine it won't be very i mean it's like a you just need to time out it might be hard to figure out if
you can explain why this is it then i'm happy to you know increase the bounty why does this fix it
when you're closed it's removed
## [104:30]
oh you remove this as well that makes sense you don't close the window we do need to close the window
after the thing downloads good enough um feature auto play and next video this is very good this is
very good on cms let's see fixed next video one for vico this is decent we should change these buttons
they look so bad the blue buttons um let's see let me all stop the recording thank you everyone from
## [105:00]
the recording bye bye
