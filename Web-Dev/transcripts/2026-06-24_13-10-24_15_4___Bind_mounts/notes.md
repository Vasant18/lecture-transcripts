# 15.4 | Bind mounts

## [00:00]
as you're trying to containerize
your Next.js applications
or React applications
or even Node.js applications
while running them locally
is something called bind mounts.
This I think was the only way
to do something like volumes
for the longest time
and eventually volumes were introduced
because when I used to do Docker
back in Goldman like 2018,
this was the first kind of volumes
I was introduced to.
Bind mounts have been around
since the early days of Docker.
Bind mounts have limited functionality
compared to volumes
I think we've already discussed.
When you use a bind mount,
a file or directory on the host machine
is mounted to a container.
What does this line mean?
Basically means if this is your Mac machine,
## [00:30]
and inside this you start a container.
Let's say a Next.js application.
Until now we've been able to
mount a folder over here.
For example, a folder like, you know,
slash data slash DB
to this volume that we had created.
We've been able to mount this folder
to this guy.
But we haven't ever mounted
a folder inside a container
to a folder on the host machine.
I repeat, we've never said
a folder on the host machine.
A folder like slash user
slash Akirat slash app
## [01:00]
is mounted to a folder
inside this specific machine.
What would this mean?
This means if I make this folder
and this folder on the host machine
are the same.
If I make a change here,
it reflects over here.
If I make a change here,
it reflects over here.
This is what is a bind mount.
Basically binds a folder on your machine
to a folder inside the container.
When does this become important?
Why do you even need it Akirat
when you have volumes now
which are more fancy way to do this?
This becomes important
in some use cases.
Let's discuss one such use case.
Let's say I ask you
to create a fresh react application.
The way to do that is
npx create next app latest.
We've done this many times.
## [01:30]
I'm going to name this
week 15 4
and press enter by default.
And this could be a react application.
Could be a node.js application also.
The thing to learn is
how can you start an application locally
using Docker
and have hot reloading
working inside it.
What do you mean by hot reloading?
I mean if I save a file,
how does the Docker container
process restart?
Sounds a little difficult.
We'll see what that means.
Let's open this folder
that we have just created
in Visual Studio 4.
This is a simple
next.js application.
If I run npm run dev
and open it in the browser
## [02:00]
I see something like
a basic node
next.js boilerplate code.
If I go back to
app slash
page.tsx
let's say
and open this on the left
and open this on the right.
If I make some changes
in the top level layout
let's say I
remove
docs
this docs from here
I see the same change over here.
If I add it back
I see the same change over here.
This is what's called
hot reloading.
You're making changes here
and they're getting
replaced over here
without you having to
refresh the page.
This is very useful
in local development.
What if
## [02:30]
I want to containerize
this application
for local development now?
How would you write
the docker file for it?
We have written a few
docker files now.
So I'm assuming
you can write this yourself.
From a basic node image
doesn't matter which one
it can be an alpine image
or it can be the complete
node.js image
doesn't matter.
Workedir
let's say slash app
or you can call it
whatever you want
slash next app
doesn't matter
your working directory
your rules.
What would be the next command?
Run
copy
package
star dot
run npm install
copy the rest of the files
and then
cmd
npm
## [03:00]
run
def
This looks like
a decent-ish
docker file
if I
go to my terminal
excuse me
and run
docker build
dash t
next app
dot
it should build
this docker file
for me
with a
node.js image
with this as the
working directory
copy over the packages
run npm install
copy over the rest of the things
and run
npm run def
there you go
## [03:30]
now that this
image has been created
this
next app image
has been created
I can run
docker run
dash b
3000 colon 3000
next app
to start
the nextjs application
inside the container
and
since I have a port mapping
it will work on 3000
on my machine as well
so if you look at it
I have the nextjs application
running
from inside a container
from
inside a container
something like
this
it has
a port mapping
so that any request
## [04:00]
that's coming on the machine
on port 3000
goes to the container
on port 3000
this is how I would
this is how you would
diagramatically look at this
and this is great
if you want to give this to someone
they don't even need to have
node.js on their machine
the docker container will
bring everything inside the container
right
run it
the problem is
hot reloading will not work anymore
if I add back docs here
and save it
you will see the logs don't refresh
this thing doesn't refresh
in fact even if I refresh the page
it still has my old code
do you understand why that is
why does
if I make a code change here
in my page.tsx
in any file
in this app folder
## [04:30]
on my machine
it doesn't reflect here
why
because this container
just copied over the files once
right
copied over the files
and now it doesn't matter
what changes I make
on my host machine
in the specific folder
they won't re-go into
this nextjs file right
the nextjs container right
I'm just making changes in these files
and the nextjs container
has its own set of files
if I go inside the nextjs container
and change it
then it's a different story
if I
if I let's say run
docker ps here
and then do a
docker exec dash it
container id slash bin slash dash
and then you know
go to the app folder
inside the container
and change page.tsx
## [05:00]
oh
it'll be difficult right
what can I do
what can I do
let me remove globals.css
so that the css goes away
as you can see
if I make a change
inside the container
it immediately reflects here
it does not have a vim right now
I'm sure there's a way
to edit a thing
nano
edit file inside
docker container
app get update
app get install vim
and then now
## [05:30]
if I do a vim layout.tsx
and try to change anything
or maybe vim page.tsx
and try to change anything
basically edit
things inside the container
then this does hot reload
I deleted the globals.css file
which is how you see this error
but if I did not delete it
and simply edited
this file
inside the container
inside this guy right here
then hot reloading would work
but where would a developer
make these changes
they would make these changes
in visual studio code
they would make these changes
on the host machine over here
how can we
take the changes
they are making here
in vs code
and put those changes
to the next.js container
because if these changes
## [06:00]
can go here
then the next.js process
that's running here
will pick them up
hot reload and send
the changes over here
for that
bind mounts
can be useful right
what about bind mounts
they said bro
I can take a folder
over here
for example
let's say the app folder
go here
and mount this app folder
over to
a folder
inside this
next.js container
for example
the
slash next app
slash app folder
if I can do this
if I can
mount the app folder
## [06:30]
in visual studio code
which is
this folder right here
to
the
slash next app
slash app folder
on the container
which is
this folder right here
if this and this
get mounted
a folder inside the container
gets bind mounted
to a folder on my machine
then they both mean
the same thing
if I make a change here
it will show up here
if I make a change here
it will show up here
then if a developer
goes to visual studio code
and makes the changes
that will immediately reflect
in the container
and next.js will
hot reload
let's try that
and see if it
actually works or not
let me first
exit this docker container
## [07:00]
for that
docker ps
and then docker kill
the container id
then
when I'm starting the image
I'm going to
add a mount
that says
the app folder
in here
the app folder
in the host machine
mounts to
slash next app
slash app
where does the next app
come from
next app comes from
the working directory
inside the container
and the app folder
inside that
working directory
is what needs to be
mounted to the app folder
here so that
if there's any change
I make in any of these files
it reflects over here
if you want to add
even deeper
hot reloading
if you want to make sure
## [07:30]
any change from here
also reaches there
you can either
just mount the root folder
although this will create a few issues
or you can mount multiple folders
if I mount public also
I mount app also
so on and so forth
but usually
where are all the developers
making the changes
in this app folder
they'll add a bunch of things here
maybe in a components folder as well
but they won't be making changes
a lot of changes in the root folder
which is why
just having a single volume
that mounts app
is a great start
of course
if you have a components folder
you should mount that as well
so on and so forth
now if I run this
dash p
3000 colon 3000
let me move this
what is the difference now
I have added
this bind amount
## [08:00]
and now
if I go to localhost
colon 3000
I see the page
but more importantly
if I make any file edit
for example
I change
remove this learn from here
and save
you will see this reloaded
you will see learn
went away from here
if I add it back
you will see this compiled again
and learn came back
so this is how you would give
a real local development experience
to your end user
because your end user
needs to have hot reloading
right
you can't expect your end user
okay bye they will start
a docker container
and then you know
they will edit the file
and then they will
stop the docker container
and restart the docker container
## [08:30]
and see the changes
they need the thing to hot reload
and this is the best way
you can do it
probably the only way
you can do it
which is
you need a bind mount
from a folder on your machine
to the container
so that if there is a change
made here
that same change
is made in this container
as well
and whatever next jest
process is running here
the npm run dev
that's running inside the container
realizes your file has changed
and hot reloads the page
and you see the changes here
so that's all I had
for this one
if you want an exercise
after this
you can go to
code redx
cms
basically this codebase
whoever wrote the docker file
actually did not
if you go to docker compose
over here basically
you will see
there is no bind mount
over here
there is one
two node modules
## [09:00]
but there isn't
oh there is one
never mind
spoke too soon
this is
yeah it already has a bind mount
so as you can see here also
the person who has created
the cms repository docker file
he says by the complete folder
is mounted to
slash user slash source slash app
so that if you make any change here
it gets put in the
working directory
of the container as well
this is the working directory
that they have used
slash user slash source slash app
the reason for this is
go back here
docker file
slash user slash source slash app
the reason for this is the same
if you make a change here
it hot reloads
it hot reloads
and shows in the other place
that's all I had for this one
I hope you understand my mouse
## [09:30]
I'll see you guys in the next one
bye bye
