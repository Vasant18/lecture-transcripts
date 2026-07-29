# 19.0.2 | CSR vs SSR vs SSG

## [00:00]
all right hi everyone welcome to a new video on the difference between client side rendering
server side rendering and something called static site generation first two things we have actually
covered many times we might not have named them this but we have covered them many times static
side generation is something new and interesting we will learn but let's go point by point and you
know recap what is client side rendering how is it different from server side rendering and then
finally let's get into some ssg or what's called static site generation client side rendering the
whole concept of client side rendering came when frameworks like react came into the picture
## [00:30]
before that people would just write everything in their html file they would have a very long html
file and put all of their you know code in here that's how most websites were built for years
there were some frameworks like jquery that would make your life slightly better but the rendering
bit the writing of html was done by developers they would write you know div tags and span tags and so
on and so forth so this was written by developers then came react react said developers take a jail
example you don't have to write all of this you write components you don't worry about an html file
## [01:00]
you create a bunch of you know components like app.jsx and then you know
toro.jsx and then maybe you know user.jsx and just render them from app.jsx and react will do
the rendering i repeat whenever you have a react project and you have a bunch of components the
thing that actually creates the html the thing that renders is react and where does react render where does
react code and it runs inside the browser the browser is also called the client and hence the
## [01:30]
term client side rendering client side rendering is a modern technique it's called modern because for
years there was no react people used to do you know simple html but it's a modern technique now by
modern they mean you know 2012 2013 whenever react was released used in web development where the
rendering of a web page is performed in the browser using javascript the rendering of a page the
creation of html css and javascript or like more specifically just html is performed in the browser by using javascript
harkirath i have never written code that does rendering of a webpage inside the browser using
javascript yes you don't react does the react framework is written in a way where the react
## [02:00]
framework sort of puts things on dom takes things off of dom that is what's called rendering which is
done on the browser using javascript specifically the react code instead of the server sending a fully
rendered html page to the client so what is the general workflow or you know steps that happen when
you visit a react project you first send a request to whatever your website is my website.com and you
get back an html page this is usually an empty html page it just has a script tag and a css link tag
usually when you're just starting your react project when it's small you simply get back an html file
## [02:30]
with some you know script tags pointing to another javascript file so that's usually the second request
you get back html there is a script tag so you send another request to get back some javascript now this
javascript has the react code base and also has you know your own logic that you might have written
which runs on the client when this logic runs is when finally the page renders which basically means
there is actually a few milliseconds of a completely blank white page when the first request goes out
and the html comes back and when the second request goes out and the javascript comes back
the page that the user sees is a pure white page there is no rendering but then when the javascript
## [03:00]
runs is when the rendering happens and you know you see something on the page which is why this is
called client-side rendering what is client-side rendering the html being injected into the dom on the
client initially you're getting back empty html and then you're putting things in the html is what's
called client-side rendering let's see that in action let's quickly create a simple react project
let me call it week 19 offline 3 react type script week 19 offline 3 let me open this in visual studio code
## [03:30]
let me run npm install followed by npm run build not dev why npm run div why not npm run dev because
these concepts of you know client-side rendering and server-side rendering and static-side generation
make more sense to understand in your final production build okay by when you finally build the website and
put it on an aws machine let's say or on a cdn how does it perform over there if you run npm run dev right
## [04:00]
you get a bunch of optimizations so you won't really see complete csr or client-side rendering in action
which is why sorry recording right which is why we will actually be building the project for
production we will run npm run build this will spit out a dist folder for us we will go to the dist folder
and if you look at it it has a html file and in the assets it has a javascript file we will go to this
dist folder and run the following command serve if you don't see this on your machine you can run
npm install globally serve and then run the serve command what does the serve command do it serves
## [04:30]
this folder on an http port in my case on localhost coin 3000 it is serving the dist folder which means
it is serving the indexed html file the javascript file so on and so forth if i open this you see your
react project this is how you would deploy your react project also you would run npm run build get the
dist folder this folder will be deployed various places i mean you might deploy it on a cdn or you might
deploy it on an ec2 machine but in the end you know the files are being served on a port so we're
simulating the exact same thing the question is does this have client side rendering let's try to prove
it if i go to the network tab and refresh what initial html do i get back empty there is a script
## [05:00]
tag that points me to a javascript file there is a link tag that points me to a css file but the main
html is empty if the main html is empty how do you see so many you know things over here it should
say v it react over here is there is v it plus react here why is this empty good question the answer is
okay eventually this javascript file comes all of this code runs and this code is what is injecting
html over here that is why it's called client side rendering the javascript file is rendering the page
## [05:30]
is updating the html and causing this webpage to look like this why should why do you do this why does
react that sounds very weird and bad you are saying you know first when the html comes there is a blank
page yes and then the javascript runs and then this injects code over here yes that is exactly what
your client side rendering is that is exactly why react is looked down upon that is one of the reasons
that next js came and introduced server side rendering because this is bad for a few reasons
number one it is not seo optimized we have discussed this when we discussed next yes but the tldr is okay
whenever google bots or you know bing bots any search engine bots hit this specific website of yours
## [06:00]
they don't understand what your website does they say what html did i get back okay v plus react plus ps
they understand only this much they don't understand the meat of the logic of your page they don't know your
page is about whatever because that eventually happens via javascript and the google bots the
search engine bots the bing bots they don't really run javascript they are like they've of course of
course gotten better over time but you know their general thesis is just scrape html files and then
you know try to understand what this page does so that is why client-side rendering is not the best
## [06:30]
thing if you want to do seo optimization secondly it says user sees a flash before the page renders as i
said you see like a black i mean it's very it's very hard to see but you know for one flash of a second
you'll see a white screen and then eventually you know a gray screen in this case and then this
eventually gets injected in the dom it's very hard for the naked eye to catch but there is a problem
of a flash and thirdly something called the water falling problem basically you know means this
first you're getting an html file then you're getting a javascript file and then you're running
some javascript code then most probably you're going to send a back-end request okay get me my users
details if this is a to-do application then you'll send a request to the back-end that will be like
## [07:00]
give me all my to-dos and then you render them here so your water following request after request
all of these requests are happening sequentially one after the other after the other which is why
client-side rendering is not the best thing in the world then what is the solution
server-side rendering this was the foundation of our nextjs class okay nextjs gives you server-side
rendering when the rendering process converting javascript components into html happens on the
server it is called server-side rendering if you look at the workflow in a nextjs application when you
send a request to the back-end the nextjs server computes like you are hakeerath let me get all of your
## [07:30]
to-dos gets the to-dos server-side renders the page converts it into html on the server and the very
first index.html that you get back is populated it already has rendering done it already has all of
your html and you get a pre-rendered page on the front-end again this is a lot of talk let's see it in
action let's create a quick nextjs project let me stop the react project that i was running let's start a
nextjs project really quickly close this open the terminal npx create next app copy paste let me call
## [08:00]
it week 19 offline 4 let's let it run let's open it in visual studio code as well
this also is a framework nextjs is a front-end framework but its server-side renders things
if i run npm run dev over here let me wait for okay this is done so let me run npm run dev here
dev again we should whenever you're discussing rendering server-side rendering client-side
rendering don't run it in dev mode run it in production mode so let's run an npm run build
## [08:30]
to actually build our project and then finally we will run npm run start once this succeeds
and open it in locales:3000 now let's understand the power of server-side rendering if i open the network
tab if i refresh this page what do we see the very first html page that you get back if you look at
the response it has a bunch of link tags it has a bunch of script tags it's fine it has the real
logic as well the page was pre-rendered on the server it was server-side rendered the server the
## [09:00]
thing that i'm running over here did the heavy lifting of converting your components in in the specific
case app.page.tsx into html and it sent that from the backend the backend itself populated the page
rendering happened over here sent it to the frontend that is what server-side rendering means we
discussed this in a lot of detail when we introduced next chess why do you want to do server-side
rendering this is se optimized now if google hits your website the first thing it sees is a chat get
started by editing oh app.page.tsx it understands it's you know whatever this website does something
## [09:30]
that was not true for the react project it is true here get rid of the waterfalling problem there is
a single request that's going out this will do all the logic extract your token hit the database
pre-fill everything send you back everything in a single request you are not round-tripping you are not like oh
first give me html oh then give me javascript oh then give me backend request something else single
request everything happens you get back the pre-populated response no white flash before you
see content the first thing that you see the first html that comes back is populated this isn't empty
html that you get back and eventually populated first html itself is populated
## [10:00]
downsides of ssr expensive since every request needs to render the reason people say my versell bill
was very big is because versell you know charges a lot but also because next.js is very
expensive what was happening in react in react if there are 100 people on the website let's say these
are these 100 people's browsers there were there was rendering logic running on all of these machines
there was rendering logic running here running here you had your rendering logic running on hundreds of
machines when you move to next.js all of these users tell the server why please render why please render
## [10:30]
and then the server does the very expensive rendering operation so that is why it's expensive to do
because you have a server that's now computing this for all the clients versus in react all this
rendering was happening on the client and rendering is sort of an expensive process of you know figuring
out what to put on the dom creating the html it's an expensive operation so that is one reason why you
know next.js is not the best thing or ssr is not the best thing we understand how we can fix this in
the next slide harder to scale because you can't cache it via cdns uh yeah so if you've gone through the
front-end deployment video um you might have seen how you can distribute front-ends via cdns you can't
## [11:00]
do that for next.js um so yeah those are the downsides let's understand how can you get server-side
rendering also but make it less expensive i repeat how can you render the page on the server do this
expensive operation i was talking about of rendering but it will still not be expensive so like do this
operation make it server-side rendered but somehow make it less expensive somehow run this rendering logic
only once let's see how you can do that this is also very weird in next.js before next 13 or you know
before the app router there was something called the pages router i don't know if you've heard of it
what the thing that we were using right now in next is this app router but before app router there was
## [11:30]
something called the pages router static site generation was sort of easy over there it's very
weird now um i don't know what next is doing i know what was it's doing but this is how it's done
now this is how we will learn it refer to this talk even though you know the boggle your mind as to how
they do this okay static site generation if a page uses static site generation the pages html is generated at
build time the pages html is generated at build time basically means here you have a very expensive
page let's say you know your landing page and right now if you're using next chess as many people ask for
## [12:00]
the landing page the rendering happens on the server for all of these pages for all of these pages on the
server we render a few things this is very expensive what if i could do this rendering only once i could
somehow on the server create a you know landing page dot html file and now anytime someone asks me for
the landing page i don't render it again i don't convert components into html again i just return
them this statically generated file what does static site generation mean it means yeah you statically
## [12:30]
generated which means what's the difference between static and dynamic dynamic means every user wants its
own page static means you created it once everyone is going to fetch the same page that is what static
site generation means here if you know here certain page is going to be the same for everyone it will
look the exact same for everyone why not render it once during build time what is build time when you
run npm run build when you're running npm run build this process when this is running why not
pre-generate this page and then send everyone this page only why do you want to keep regenerating
landing on the HTML when you know it's going to be the same for everyone this is not true if
## [13:00]
everyone has their own landing page but if everyone is going to see the same thing for example you
know if you go to project of analytics.com this page is statically generated because everyone is going to see the same
track site the app bar will be different yes the app bar isn't statically generated
excuse me but this component you know everything that you see over here is the same for everyone
which is why we statically generate this page when will it change if you see individual progress over
here if every user sees their own progress over here then you know static side generation will become
difficult because every you will have to create you know a single landing page won't be enough every
user will have their own progress you can still do ssg over there but let's not go there
but if you know the page is going to look the same for everyone just generate it once on build time and then
## [13:30]
whenever someone asks for that page right now if anyone goes here the server doesn't render again
server has an html file server returns it to the user we'll see this very soon as well okay
how do you where this html file is and you know how it is served given that context about ssg
let's understand how can you do static site generation let's say you have you know
very similar to how on projects or herdex.com you see a lot of you know tracks
let's say we have to create a to-do website where you see a bunch of to-dos
assume everyone has the same set of to-dos you don't have different set of to-dos for different people
assume it's the same very similar to you know everyone who comes to this website sees the same set of tracks
## [14:00]
yes given you have this backend endpoint that is going to return you the to-dos
create a statically generated page and put it in next chess
akirath how do i create a statically generated page we'll see very soon
how would you write this logic if you did not if i did not say create a statically generated page
akirath i would do this i would copy this and then you know i would go to visual studio code
i would delete all the code from here create an empty you know div
and then since we are using nextjs 13 and it has asynchronous components
## [14:30]
i would do this akirath const response equal to await fetch this thing and then const data equal to
await response.json and then you know i would do something like this akirath data.todos because you
know that is what you get back from the server you get back an object which has a to-dos key
which is an array of you know all the to-dos so i would do a data.todos.map
to-do div slash div and then here i will type to-do.title and then maybe you know to-do.description
akirath this is how i would do you can give a better type over here it doesn't matter
## [15:00]
this is how you would create you know very simple dumpy akirath why this i will do this use effect
this is how we did it in react yes this is how you did it in react but you don't want to do this
in nextjs why akirath why can i not create you know const to-dos comma set to-dos equal to use state
akirath why can i not do this this is how we did it in react let's do it the same way
nextjs if you are doing this you are doing client-side rendering even though nextjs provide
you server-side rendering you are not using any benefits of it you are saying you have this
component whenever it goes to the client on the client run this logic and then on the client you
## [15:30]
know set the to-dos and then on the client uh you know the rendering will happen again it will be
client-side rendering we don't want that we want at the very least server-side editing but what we
actually want is static-side certification so at the very least you should write this code okay let's
see if this works let me run npm run dev and let's see if we see a list of to-dos
okay i see a list of to-dos notice one thing if i refresh this page the back-end endpoint changes
the list of to-dos i repeat the list of to-dos actually change the back-end is written in a way
okay you know you get a random set of to-dos so ideally when i'm going to this page shouldn't
## [16:00]
these change as well why are they not changing i repeat this fetch request that goes out it'll give
you a different response every time if you look at it i refresh this page the length of this is changing
but i don't see the same thing here on nextjs if i stop the server and restart it then i will see it now i
will see still don't see it now i see a different page what is happening over here why is it okay
even though the back-end endpoint returns a different response every time the front-end isn't doing it
the answer is because this page is statically generated harkirath how where did you write you
## [16:30]
never wrote you know i don't know uh use static page and if you've done nextjs in the past then
get server side props this is how you would use your how you would do static side generation in next
just like until last year um harkirath you didn't do any of this still this page is statically generated
yes by default if you have a component where you're doing anything if you're doing a fetch followed
by you know rendering or if you weren't even doing a fetch if this was a completely static page it will
be statically generated harkirath how do you know i can prove it to you if i put a log over here console.log
## [17:00]
data found from the backend server is console.log json.stringify data if i run npm run build over here
notice what happens during the build it says compilation error let's give it a key key equal
to 2.id try that one more time
notice this log over here what happened during build time this code ran this code ran during build time no
one has visited the website right now i haven't haven't even run npm run start still this order
## [17:30]
which what does it tell you the page is being statically generated what was the definition of
statically generated files if if a page uses static side generation the pages html is generated at build
time and as you can see when it was building these lines ran so most probably an html file was created
with you know whatever this renders and that html file will be served to everyone another way to prove
this is now if i run npm run start not dev start i've already built it now let me run npm run start
and you will notice i go here there is no log this log does not run what does that tell you doesn't
## [18:00]
matter how many times refresh the space this log does not come that tells you okay we are not re-rendering
anything the site has been statically generated that statically generated file is being served again and
again but here where is that statically generated file you can find it in somewhere here i'm sure dot next
uh server app cat index.html and if you look at this file most probably there you go there is two to
five two to five that's what you see here so this html file has been generated once if i it's not just
## [18:30]
two for you know the root page i can create another page called todos so todos followed by page.tsx and
if i copy the code here and you know rebuild the project
if i run npm run start um even on the slash to do space i will see the same blue would have been nice
## [19:00]
for the different one let me rebuild me rm dot next npm build again look at the logs
as you can see data from the server data from the server all the logs came if i run npm run start
and go to slash to do's i see two to do's over here if i go to dot next slash server slash app slash
to do's i will see uh to do's dot html over here in app itself so if i do a cat to do html you will see
## [19:30]
there is 222 which is what you know you see over here so this is also statically generated and you
know now doesn't matter how many people hit this everyone will get back this html you don't have to
re-render it again so are we doing server-side entering now no we're doing static site generation
question you might have is my battery is very low but i think we'll be able to finish this question you
might have is how can you clear the cache what if this server has some sensitive data that you know
you need cleared every few seconds the answer is you can you know pass it a bunch of options um for
example if you pass it the option of next revalidate every 10 seconds then every 10 seconds you know
## [20:00]
this request will not every 10 seconds request will go but you know if if there is a difference of 10
seconds between two requests the second request will refetch the response you can invalidate the cache
by doing this so if i go back here and run npm run build the page will be statically generated once but
it will be updated as more people send requests and you know if there is a gap of more than 10 seconds
between those requests if i run npm run start you'll see the first time i visited it's fine i get back
## [20:30]
that response whatever response i was supposed to if i keep refreshing it after 10 seconds
oh sorry this i added to the slash to do's page so let me go to slash to do's and now let me
refresh this as you can see the data got refreshed now everyone who is getting this data but if 10 seconds
pass then the data will get refreshed again data got refreshed again so that is how you can keep
invalidating cache as time goes by if you know you know this might change from time to time for example
we know okay on abl.100x.com sorry on projects.100x.com we add tracks from time to time and right now
## [21:00]
what happens is as we add more and more tracks i personally go into the server i personally i go into
the server and restart the server if you look at my whatsapp history it's filled with messages
okay yeah redeploy redeploy because you know we had static side generation and i did not use
this don't ask me why i did not use this but yeah we did not use this so if you go to daily code and
if you i would you know restart i would rebuild the project and then restart the process anytime a new
track was added to projects.100x.com because now we have like dsa tracks that are added by another
instructor right um so a great pull request to make right now would be if you go to the daily code
## [21:30]
code base then you know try to figure out how you can fix it here i'm not going to share any details but
you know that might be one thing to figure out how can you invalidate the cache every two minutes let's
say so that if a new track is added it eventually shows up here after two minutes given you already
know you know you can pass in some next configurations uh whenever you're sending fetch requests uh one
more thing you can do is if you want to you know invalidate cache um you can tag every request so
for example i can do something like this you have this request that's going out um
is tagged with to-dos and then whenever you call re-validate tags let me create a next action really
## [22:00]
quickly even though i think we have enough memory uh lib folder location doesn't matter actions and
let's call it action 1.ts let's call it re-validate if i call you know re-validate over here itself
then anytime a request comes it will re-validate any place that has the to-dos tag which you know
this guy does which means it will refresh the to-dos so now if i run the code on every refresh i will see
## [22:30]
new to-dos because on every refresh control will reach here and this will call this server action that will
re-validate all the tags because why do you have to run this on the server it's obvious right you
want to understand the server because the server is where the statically is generated files so if
you want to you know re-validate it recreate it the server is where you need to run that logic
if i try this now if i run npm run build we did add it in the to-dos page followed by npm run start
if i go to location 3000 as i refresh the page nothing happens oh i'm on the wrong page i'm going to
## [23:00]
slash to-dos refresh as you can see as i refresh the list of to-dos is changing
because you know every time i'm refreshing i'm also revalidating the cash now it depends on you
a lot of times you might have you know statically generated assets or you know things that that
don't refresh very often the most common use case of ssg is blogging websites if you have a blog you
are rarely writing a new blog right once every few months or even you know this website is a great
example of where you should use static generation because this page will mostly be constant you can
add like a cache invalidator every an hour or so but other than that you know this this page doesn't
change very quickly so it doesn't make sense to server-side render this for everyone makes sense to just
statically generated and you know just return it to the user that is what static side generation is
## [23:30]
if you want an exercise i already gave you one okay you know can you figure out how to reinvaluate
cache here but here is another assignment slightly harder and for this you'll have to go through
the docs over here it's not too difficult just go to the section on
get server oh it's not that oh it's probably not here i'll tell you what the problem statement
is i know how to do it in like next chess before next is 13 version it's probably a way to do it in
next 13 as well you know in the most specifically the app router as well uh but even i don't know
## [24:00]
what what the answer is how to do it i'm sure there's a way to do it but i've never done it the
answer the question is how can you statically generate dynamic routes as you can see these routes
are dynamic it has you know the there's no standard place there's no page.esx file where you know i can
run this logic and it'll be the same for every page whatever is the handler of this slash track
slash some id slash other id there's a single handler how can i statically generate all of these 11
pages and you know for another tag also for every tag how can i statically generate every page okay
why do you want to do that because you know if i statically generate everything then you know these
next will be very fast right now there's a small you know gap that happens it's very unnoticeable
## [24:30]
uh because of a few reasons but there's still some there's still a back-end request that goes out
and you know some rendering that happens and then you finally see this what if i could server-side
render everything my whole website could be server-side rendered think about it there's not a lot of
point of doing server-side rendering here because you know eventually we will have mcqs over here
which will be different for different people um but think about it you should know how to do it the
way to do that in before the app route and the pages route was get server-side paths so read about
get server-side not props paths uh get server-side paths
## [25:00]
i think these are more latest books let's see uh
maybe not pretty sure it gets outside paths or something like that but you get the problem
statement the problem statement is how can you statically generate dynamic routes you can statically
## [25:30]
generate a constant route the slash route is constant very easy to statically generate it but how can you
get dynamic routes that's the exercise i will leave it at as i said i don't know the answer i'm sure i
can figure it out by googling i know the answer i think in the old version or like in the pages router
i don't know the answer in uh you know the app router but if you know it let me know in the comments
there's a comment section we don't use it too much with that let's end it i'll see you guys in the next one bye
