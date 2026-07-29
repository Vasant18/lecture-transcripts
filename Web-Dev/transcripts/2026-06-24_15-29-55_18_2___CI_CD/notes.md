# 18.2 | CI/CD

## [00:00]
I'll start sharing my screen, and we will start today's session.
Today's class is, you know, one of the, we're getting very close to the end of 0-1, if not
at the end of 0-1.
This was, I don't think this was part of the original curriculum of 0-1, but it's a good
thing to know.
So, CICD is what we'll be covering today.
We'll be covering it in a project that we did in the last three classes, so we'll understand
how can you, given a monorepo, which has two NextGES projects, one Express projects, deploy
to EC2, or, you know, some other service in the future, Google Cloud, DigitalOcean, does
not matter, using CICD.
And what is CICD?
## [00:30]
What I want you to go to, this track, if you want to follow along, there's not a lot
of code copying, so even if you don't open it, it's fine.
If you feel like the screen share is unclear, just spam hand races, and I'll understand some
things up, but hopefully the class remains smooth, all right?
With that, let's start the class.
The first thing we need to understand is, what is CICD?
I don't know how many of you have heard of this, might be a buzzword, might be something
you've used in the past, but continuous integration, CI, and continuous deployment, CD, as the name
suggests, are the process of continuously integrating your code on GitHub.
If you look at most GitHub projects that automatically deploy, you will see as people commit,
## [01:00]
it's not, as people commit something to the code base, there are a bunch of workflows that
run from time to time.
You see, it says one slash one over here, you see a tick over here.
So something is happening continuously as people are merging code to this specific repository,
something is continuously running and continuously integrating code and continuously deploying
code.
This website does not continuously deploy code, ab.hidex.com is not automatically deployed,
I deploy it by hand.
But if we ever introduce that to this repository, then that is what will be called continuous
deployment.
## [01:30]
And what is continuous integration?
Continuous integration is a development practice where developers frequently integrate their code
into a shared repository, preferably several times in a day, and each integration is automatically
verified by building the project and running automated tests.
In a repository this big, like CMS, where there are so many contributors putting in changes
every day, it is a good idea, here every time someone is pushing something to this repository,
we should check, are all the tests passing?
In a repository this big, with so many people collaborating, it is a good idea, every commit
is checked.
## [02:00]
And even before people commit, I repeat, even before people commit, when people have created
so many pull requests, as you can see over here, we should check, whatever changes
they have made.
Are they following the code practices?
Are the tests still running?
Is the code linked it well?
And if you scroll down to this pull request, you will see it says, one workflow flow awaiting
approval.
If I click on this, it will start a workflow that will check whether or not this user's
code is linked it correctly.
Whatever they are trying to merge, is it correctly written?
Is it correctly linked it?
This is what's called continuous integration.
Making sure, before people push anything, the maintainer, which in this case is me, can
## [02:30]
just run a workflow and see whatever changes they have made, are they following a certain
code practices or not.
So that's what CI is.
CD is deploying it automatically from GitHub to wherever you have hosted your code base.
So anytime there is a commit that is happening on this main branch, it automatically deploys
to an EC2 instance, let's say.
We'll be doing both of these today for a simple repository, specifically the repository
that we've been building for the past three weeks.
Continuous deployment in GitHub.
CI CD is a general concept.
Okay, continuous integration you can do in GitLab as well.
You can do in Bitbucket as well.
You can do in GitHub as well.
## [03:00]
But the way to do it in all three of these is slightly different.
We will be doing it in GitHub today.
And if you're doing it in GitHub, here is what it looks like.
We'll be deploying a Next.js application onto EC2 servers, which means an AWS server via
Docker.
You don't really need Docker here.
We're not really using any benefits of Docker.
If it is a single EC2 machine, we can just install Node.js on that machine and deploy our
application using Node.index.js.
We don't need Docker.
But there are some benefits to learning how to deploy via Docker.
Especially when in the future, we'll be reaching Kubernetes and deploying to a Kubernetes cluster.
If you deploy to GCP app runner, ECS in AWS or Kubernetes, then it makes more sense to deploy a
## [03:30]
Dockerized app.
But even if you deploy a Dockerized app on an EC2 server, it's fine.
There are some benefits, but not a lot of benefits.
What are the benefits that are clear?
The benefit is, when you bring up this EC2 machine, you don't have to install Node.js on it.
You don't have to install NPM on it.
You install Docker and you're good to go.
Architecture diagram.
What will happen by the end of the class is, we will have a repository.
And anytime you push a new commit to GitHub, the new code that finally exists here will
reach Docker Hub and your EC2 machine, but through a workflow.
What is a workflow?
## [04:00]
It basically means that GitHub will be like, oh, a new commit came.
I'm going to run a bunch of steps on my own GitHub machine.
I repeat, this thing that you see over here is a GitHub AWS machine or GitHub Azure machine
most probably because Microsoft owns GitHub.
So anytime you push some code here, the code is first cloned onto a machine.
All of this code, the latest code is cloned to a machine.
It will be dockerized.
The final Docker image will be pushed to Docker Hub.
And then this machine itself will deploy your code to your EC2 machine.
So this is your EC2 machine.
This is Docker Hub.
And this is GitHub's EC2 machine or GitHub's Azure machine where your workflow is running.
## [04:30]
Akirat, how do you start this GitHub machine?
You don't have to start it.
If you have a CICD workflow, GitHub will start it automatically.
Akirat, do they charge for this?
Not initially.
You have some, you know, one hour of compute that you can use.
So if your process uses one minute to clone, dockerize, and push, and push, then you can
run it 60 times.
You get some credits for free.
But after that, of course, you have to buy.
You cannot bring up Azure machines for free and, you know, keep them running for a long
time.
You have to pay beyond the point.
This is the general architecture of what happens during continuous deployment.
You actually bring up a small machine for some time, for like two minutes, three
## [05:00]
minutes, to run all of these steps.
You are the one as a developer who defines all of these steps as well.
Akirat, this needs to be pushed here.
Here are my Docker Hub credentials.
Push it here.
These are my EC2 credentials.
Push it here.
If you look at the final repository for today, it is, you don't have to open this, but let
me open it and quickly show you.
The final repository, after all the things that we do today, is this repository called
week 18 to final.
And if you look at it, anytime I push a commit, a process starts that builds and pushes my
code to my EC2 machine.
This is what we're trying to build today.
Okay.
Anytime a user commits to master automatically deploys, and this is the architecture of how
## [05:30]
that happens.
We'll see this architecture in action very soon.
Once we, you know, the real portion of building this.
We are doing this in a slightly complicated repository.
It doesn't matter if it's a monorepo or not steps remain very similar.
There's nothing special you have to do in a monorepo.
You can do some optimizations.
Let me name those optimizations.
Okay.
You know, if you're deploying your next year's application, you don't have to build your merchant
app or, you know, your express app.
If you're just deploying one app, if you have three applications and you're only deploying
one, you don't have to build the other two.
That is one optimization you can do.
And if you remember from turbo repo, turbo builds, turbo cash, even if you don't understand
or remember it, it's fine.
But turbo repo, the way they make money is by providing you a build cash.
So you can add another optimization there by adding a turbo build cash.
## [06:00]
We're not going to do that, but that is the only difference or optimizations that you
can do when dealing with a monorepo.
Other than that, everything remains the same.
If it's a simple express application, or if it is a monorepo that has three applications.
The one that we are using has three applications inside.
Apps slash bank webhook, a simple express application.
Merchant app, a simple next year's application.
User app, a slightly complicated next year's application.
We built yesterday.
We'll just be deploying this today.
But if you understand how to deploy this, very simple, how you can deploy this and this
as well.
This is wrong.
We'll not be deploying all three.
If we get the time by the end, we can just copy the steps from this to deploy this and
## [06:30]
this as well.
Next question.
How do you create a CI CD pipeline?
To begin with, let's keep things simple.
Let's just build a CI pipeline for GitHub.
Let's not worry about deployment of code.
Let's just worry about integrating code.
Okay, anytime someone is trying to merge into my repository, create a pull request, I should
run a workflow that makes sure that the code that they're pushing in is building directly
at the release.
There is no error in the code that is making the code not build.
So for that, you can add your very first CI pipeline.
As I showed a while back, the 100x CMS repository does have a workflow.
## [07:00]
Anytime someone opens a pull request, a workflow can be done if I approve it because I don't
want 100 people to, you know, open pull requests and me to pay for their compute.
So I have to approve it.
Otherwise, you know, a lot of people will start creating pull requests and all of them will
run and my credits is what it will eat into.
But if I do click on it, as you can see, it checks the linting of the project.
So where is this defined in the code base?
Where is this defined?
If I, anytime someone creates a pull request, do a check and what to do inside the check.
Both of these things need to be defined somewhere in your repository.
And if you are using GitHub, the place where they are defined is this .github folder.
## [07:30]
I repeat, whenever you open a repository and if you see a .github folder, it means it has
all of your workflows.
If I open this, it has a folder called workflows.
It also has a bunch of things you can define here, but the one that we are focusing on right
now is workflows.
So if you ever create a folder called .github slash workflows in your repository and add
a YAML file over there.
Akira, what is a YAML file?
We have discussed during Docker and Docker Compose, but I'll still share.
It is very similar to a JSON file.
In fact, you can copy this whole thing and go to a converter.
This YAML to JSON and it will show you this YAML, you know, that might look very ugly and
## [08:00]
difficult for you to understand, convert it into a simple JSON.
So if I copy this YAML, the final JSON output says, this is an object with the name being
this on pull request branches star star, which I'm assuming you can understand already.
Anytime there is a pull request on any branch, run these specific jobs.
What is the first job to run?
A job called continuous integration.
The name of which is perform linting formatting to the application runs on a simple Ubuntu machine
of GitHub of Azure most probably.
## [08:30]
And what does it do?
It first checks out the repository.
Akira, what is this action slash checkout at V3?
I'll come to very soon.
Let me just share the steps.
Then I'll share what this is.
It first checks out the repository on that Ubuntu machine.
What does checking out mean?
Clones the repository.
Then installs all the dependencies inside this project.
Then runs npm run lint colon check.
Then runs npm run format colon fix.
If any of these two scripts fail, the final pull request workflow will also fail.
There we go.
The final pull request workflow, which for example, this PR, it succeeded.
## [09:00]
It says all checks have passed.
The linting and formatting on PR, which is coming from where?
It's coming from here.
The name of the workflow, linting and formatting of PR.
And what is the first job that we're running or the only job that we're running here?
Performs linting and formatting on the application.
Performs linting and formatting on the application.
So this workflow is now running because in our repository, we have put something inside
.github slash workflow slash lint.yaml.
This is a YAML file.
You cannot put a JSON file here, but it's a simple key value pair, right?
Anytime a pull request runs on any branch, then you should run this continuous integration
## [09:30]
job, which will run on an Ubuntu machine.
And number one, clone the repository on that Ubuntu machine.
How does this, what is this uses colon actions slash checkout?
You don't have to use uses colon actions slash checkout.
You could simply write over here, git space clone space, you know, the repository name,
but you will have to inject a bunch of secrets, do a bunch of, you know, this will become
a very long script to clone this repository on this Ubuntu machine.
And hence you use actions that other people have written already.
If you Google actions slash checkout, you will see there is an open source repository out
there.
And what does the open source repository say?
## [10:00]
It says, this action checks out your repository under GitHub workspace.
So your workflow can access it.
So this person wrote all the logic to clone a repository in a GitHub action.
So you don't have to write all of these steps.
Can you write it yourself?
Yes.
Should you?
Probably not.
Some person has already written it very well.
If you want to look at their code, audit their code, you can read their code and make sure
they're not doing anything shady.
But you usually use actions that other people have created.
In the future, today only, we will see how to deploy it to an EC2 machine.
Over there also, we will use an action that has been written by someone else.
And the rest of the steps we're running ourselves.
Run npm install, npm run lint check, npm run format fix.
## [10:30]
Where do these two scripts come from?
They're part of this project, right?
This project, if you open the package.json, which is right here, you will see two scripts
inside called lint fix and format fix or lint check and format fix, whatever the two scripts
that we're running.
If either of these fails, the pull request will have a very big, you know, red mark over
here.
So I, as the maintainer, can just look at it and ignore it.
I first fix the workflow, only then I will look at your pull request.
So that is why continuous integration is super helpful.
The developer doesn't have to, how are things done before CI was a thing?
I would look at their PR.
I would be like, okay, this person has made a lot of changes.
Let me check if their lint is correct.
## [11:00]
I would have to clone their branch and then run the lint on my machine.
Now I don't have to do that anymore.
I can just use CI for it.
Cool.
That's what CI does.
A quick refresher.
When should this integration run?
And you can, you know, make this very restricted.
It should only run on the, when the pull request is made on a master branch, or it should
only run when a specific file is changed.
So you can add a bunch of things in here to make it as constrained as possible.
And what are the jobs that should run?
A single job right now, which performs linting, runs on Ubuntu, checks out the project, does
an NPM install, does an NPM run lint check for matrix.
Cool.
Given this, can you now write a simple CI pipeline for our own codeways?
## [11:30]
We don't have any linting.
We don't have ESLint.
Forget linting.
Build is what we focus on.
Okay, given our monorepo, if anyone tries to create a pull request on it, we need to make
sure that NPM run build still succeeds and does not fail after the changes they've made.
So how should we change our repository?
What is our repository again?
This is our starter repository for today.
As you can see, it does not have any .github folder right now.
So we have to add all of these steps over here and commit it.
If you would want to follow along, I would urge you to fork it to your own GitHub because
I cannot merge everyone's pull request on this, that add the .github folder.
## [12:00]
But you can do this on your own, you know, github.com slash your username.
So feel free to fork this repository and then add all the changes into your fork.
That way you can, you know, try this out locally as well.
Generally, this is very simple.
As you reach the end of the class, you'll realize you don't have to write a lot of code
to be, you know, a DevOps engineer or CICD person.
So even if you don't follow along, it's fine.
If you do want to follow along, fork this and then clone the fork, don't clone the repository.
And if you don't understand what fork is by now, then probably won't.
Just follow along on the screen.
Don't try to, you know, try it yourself.
All right, let me clone this to 100x and open it in Visual Studio Code.
## [12:30]
I'm going to give you guys, I'm zooming 20 seconds to do it.
Hoping it's fairly straightforward.
Maybe take a minute and get comfortable with the repository.
What is this repository?
It has a build step, a dev step, a lint step.
It seems like it's a monorepo which has three applications.
Try to run one of these applications, Rokhi, run npm install.
Run npm run build maybe.
## [13:00]
Try this out locally, make sure the repository at least builds correctly right now.
Because you are adding a workflow in there that will make sure it needs to build.
So you have to make sure the very source repository actually builds correctly.
Otherwise people will keep creating pull requests and it will fail.
It didn't fail for me.
Oh my God.
Let's see.
Oh, this is fine.
It says Prisma client hasn't been generated.
So feel free to generate a client first.
CD packages slash DB.
NPX Prisma generate and then go back and run npm run build.
## [13:30]
And the build probably succeeds.
It succeeds.
Now we need to make sure anyone that's creating a pull request also after they change the repository
builds correctly.
So what are the steps to follow?
Step number one is just creating a .github.
I mean the steps are here.
So if you want to follow along, you can follow on from here.
The first step is creating this YAML file that you'll push to GitHub so that GitHub knows
it needs to run a workflow.
So new folder in the root folder called .github.
New folder inside called workflows.
## [14:00]
And new file inside called whatever you want to call it.
Build.yaml is fine.
What code do you need to write in here?
If you remember, this is what the CICD pipeline looks like.
You give it a name.
Let me call it build succeeds on PR.
You give it.
When should this run?
It should run whenever a pull request is made on, doesn't matter, we don't care, on any
branch.
Sorry, on any code base, but on the master branch.
If someone creates a pull request to a different branch, don't run this workflow.
If someone creates a pull request on the master branch, then run this workflow.
## [14:30]
You can add more branches in here if you want, like name, devs, so on and so forth.
But let's just stick to master for now.
And what is the next thing?
The jobs that you have to run.
We have to run a single job, a build job.
You can give a name over here, build the project.
Runs on ubuntu-latest and the steps that you follow, which again, like feel free to copy
this, I can type this out, but even I don't, you know, know them by heart.
I also Google them whenever I have to create a pipeline.
If I have to create a pipeline to, you know, deploy to a Kubernetes cluster, I will Google
what, you know, actions I have to use and I'll just copy them over.
## [15:00]
But yeah, don't feel like you need to memorize any of this.
This looks a little wrong.
Steps should be here.
Yeah, feel free to just, you know, copy the whole thing because if you, if your YAML is
a little malformed, by mistake you do this, your workflow won't run.
It'll be very hard for you to debug.
So this is directly linted.
So feel free to copy it or write it yourself.
Either way, what does it do?
Clones the repository, installs Node.js on the machine, runs NPM install.
I would assume I need to run another thing here, you know, generate prisma client, run
cd, you know, db slash packages and npx prisma generate and cd dot dot slash dot dot.
## [15:30]
I would think we need this step as well.
I don't know why I haven't added it, but I would think we might need this.
We'll see.
For now, let's just copy what we've done here.
And then finally runs NPM run build.
If NPM run build succeeds, then your PR will get a tick very similar to, you know,
this person's pull request.
If not, then it'll fail.
Let's try to push this code now to the repository.
You should push it to your fork.
I'm going to push it to my repository.
I feel like I'm going a little faster.
I'll take a pull very soon.
Let me quickly add the dot github folder.
## [16:00]
Add it workflow and push it.
The repository I'm pushing to is this one.
And after my push, you should see a dot github folder here.
I will do a pull after this, but I've pushed my changes to my repository.
If you were following along, you should make the same change and push it to your repository
## [16:30]
so that your fork also has a dot github slash workflows slash build dot yabel.
That's the only thing I did.
I did not have to go into settings and configure some CI pipeline.
Everything is in the code.
If you add a file inside the workflows folder, it will create a workflow for you.
Now, anytime someone creates a pull request, there will be a workflow running.
Let me do a quick poll.
I don't think I'm going too fast because DevOps is usually fairly easy to understand.
But let me do a poll.
Make sure we're good to go.
We're okay to go.
76% not great.
For the people who have not been able to do it, I'm opening Q&A.
## [17:00]
For the people who were able to do it, what can you do?
Yeah, try to create a pull request.
Make sure you see a workflow, things like these.
For the people who weren't able to do it, I'm looking at Q&A.
Re-share.
Let me re-share.
Recap, explain, check out a little bit more.
Quick recap.
Re-share face non-visibility.
Okay, recap time.
You have created an open source project.
This project is called Week182CICD.
It is a very nice monorepo project.
Doesn't matter, could be a NodeJS project as well.
Now, you want everyone in the world to contribute to it.
So, a bunch of people start to create pull requests.
## [17:30]
But people write really bad code.
Their code is not linted correctly.
Their code breaks the final repository.
So, what do you do?
You say, I will tell GitHub by adding this file in .github.workflows.build.yangle.
Anytime if a pull request is made on the master branch,
if anyone is trying to contribute to my project,
please run a single job.
Jobs is an array.
Which, the very first type of job that we're running is a build job.
Which runs on an Ubuntu machine.
And does all of these steps.
What are these steps?
It clones the repository of the user with their changes in the pull request.
## [18:00]
If someone has created a pull request and this workflow is running,
the repository or the branch that gets cloned is that person's branch that they're trying to merge.
So, all of their code reaches that Ubuntu machine.
That is step number one.
If you remember...
Okay, I don't mind actually...
The diagram was for CD.
After the code has been cloned,
you install a Node.js on Ubuntu-latest.
You run another action called setup-node.
Let's Google this action.
What does this say?
This action provides the following functionality for GitHub Action users.
Optionally downloading and caching distributions required of Node.js
and adding it to path.
## [18:30]
Optionally caching yarn, NPM, so on and so forth.
It will install Node.js on this machine.
This Ubuntu-latest machine.
If you want to write the code yourself,
you can put run over here and write all the steps to install Node.js.
You don't have to use someone else's action.
But it's a good idea to just, you know, in a single line use the action.
That is, it's going to install Node.js on the machine.
And then we run NPM install.
Then we run NPM run build.
We put all of this in a file.
That is the only change I made.
I did not add anything to settings.
I did not say, by on pull request, do something.
Everything I put in a file.
And now, if anyone creates a pull request over here,
let me quickly create a pull request over here.
If I go to Visual Studio Code,
let's say I have a random contributor.
## [19:00]
I create a branch.
I make some change in the code base.
I'm going to add, you know, some spaces here at the top.
Let me add these changes.
Let me commit these changes.
Let me push these changes.
And let me create a pull request with all the changes that I made.
When I create a pull request now,
a workflow starts automatically.
GitHub is like something was present in .github slash workflows slash build.yaml
that was supposed to run any time a pull request started.
## [19:30]
So, it starts to run all of my steps one by one.
It checks out my repository.
It installs Node.js.
It is running NPM install right now on a machine of its own.
This is running where?
This is running on a GitHub machine.
Step after step after step.
After the dependencies have been installed,
it runs NPM run build.
And if this succeeds,
then I will see a check mark over here
on the pull request.
Where is it?
Oh, did a lot of people create pull requests?
Yeah.
I will see a check mark over here.
If it does not succeed,
## [20:00]
then I will see,
as you can see, it failed.
Why did it fail?
Most probably,
because Prisma client has not been initialized yet.
So, I probably need to add one more step,
which I will very soon.
But let me first do a pull and understand.
Now, do we understand how you can create a CI pipeline,
not a CD pipeline,
a continuous integration pipeline,
then make sure that we do understand now.
We still don't understand.
85%.
Goodish.
I will still proceed,
because now we need to fix something.
NPM run build is failing.
Mic off.
Hello, hello, hello, hello.
I think you guys can hear me.
A lot of people have complained.
Not the case.
Yeah, I think it's fine.
## [20:30]
The problem is,
when I was trying to run NPM run build locally also,
it failed,
because it said Prisma client hasn't been generated,
which means I probably need to add another step here.
That does, you know,
npxprisma generate.
Or,
the ideal thing you should do is,
in your package.json,
add another script called db generate,
that does a cd packages slash db,
and npxprisma migrate,
and cd dot dot slash dot.
You probably should add a new script
that migrates the,
## [21:00]
Prisma generates the Prisma client,
so that,
you know,
I hope you understand why you need to generate the Prisma client.
The Prisma client is how,
you know,
your project uses Prisma to,
like connect your database.
Prisma client,
okay.
Let me know,
quick refresher of Prisma very quickly.
You only create this very one,
big one file called schema.prisma,
and based on this,
a client is generated,
in node modules,
if you remember,
a client is generated somewhere in node modules,
node modules slash add Prisma,
where did it go?
add Prisma slash client.
This is generated only when you run,
npxprisma generate,
## [21:30]
not migrate,
generate.
So you need to run this,
because your application is using this,
and the build is failing right now.
It is not able to find,
add Prisma slash client.
That is exactly what the error is here.
What does it say?
The error says,
error add Prisma slash client,
not initialized yet.
Please run Prisma generate.
So what do we need to do?
In our workflow,
we need to run this script as well,
before we run npm run build.
So what would I do?
I would add this to the build pipeline.
I would add another step over here called
generate Prisma client.
That runs npm run db generate.
## [22:00]
And what does npm run db generate run?
It runs this script right here,
which actually migrates the,
not migrates,
generates the client.
What does generating the client mean?
It means it generates
add Prisma slash client,
that specific folder.
This folder is not present by default.
You have to run this.
So this folder is created
for you to be able to use
the Prisma client
throughout your application.
Now,
if I go back to the master branch
and push this,
get add this thing,
updated workflow,
origin head.
## [22:30]
There might be some debugging to do here.
It might still not work.
It might still not exist.
It might work as well.
I don't know.
Let's see.
Let me go back to the master branch.
If I go to the master branch now,
and you can also copy this code from here
if you want to,
you know,
do it in your own fork.
Now I have a third step here
called npm run db colon generate.
Let me see if that specific thing
runs on my machine,
db colon generate.
It does.
It does generate the Prisma client for me.
It says generated the Prisma client to
.or slash node modules
slash at Prisma slash client.
So it does work on my machine.
It should probably work on the
Ubuntu machine as well.
How can I test?
A lot of people are creating pull requests.
## [23:00]
Someone just created a pull request.
Oh, everyone's pushing to this repository.
Don't push to this repository, guys.
Push to your own fork,
else, you know,
it won't work.
But as in,
I won't be able to merge your changes.
Let me create another pull request
just to see whether or not
the workflow is working.
Git checkout dash b
new change to
Let me add some lines.
Oh,
this won't work.
I forgot to,
I forgot to push this
to the master branch.
Let me do that.
## [23:30]
Git add
package.json.
What am I doing right now?
I made the change in build.yaml.
I added this and pushed it
to the master branch.
I forgot to push this
to the master branch.
So if the workflow runs,
it will not be able to find
db colon generate.
If I go to GitHub and show you,
the package.json
does not have the
db colon generate script.
That is what I'm pushing right now.
Now if I refresh,
## [24:00]
I see db colon generate here.
Now if I create a pull request,
where you know some random change.
Let's see if the workflow works.
It should work.
I have not made any very,
like a very big change.
So the build shouldn't fail.
I have not, you know,
if I remove this line of code,
build would have failed.
If I get some other random big change,
build could have failed.
But adding a single line
shouldn't break the build.
## [24:30]
Let's track the action
and let's see what all happens.
When I say track the action,
I mean all of these
are GitHub actions.
So we're tracking
this specific action.
Sets up the job clones,
the repository installs node.js,
installs all the dependencies.
Generates the Prisma client succeeded.
So I think we should be fine.
My guess was this could have failed
for some reason.
It did not.
So this worked.
This should most probably work.
And now you have a CI pipeline
in your code base
that, you know,
anytime someone creates
a pull request,
you can verify whether or not
the code is being built
correctly or not.
You can make this very strict.
Usually people add
another workflow for checking
whether or not the tests
## [25:00]
are succeeding.
Add another workflow for checking
whether or not
the coverage increases
or remains the same.
If your test coverage,
the number of files
that your tests are covering
or the number of lines of code
your tests are covering,
if they go down,
the pull request is not,
you know, it fails.
So you can make this very strict.
We haven't made it very strict.
As you can see,
this workflow passed.
If you look at this,
all of the steps,
you can track over here.
It shows you all the logs.
You know,
that's how you create a CI pipeline,
a continuous integration pipeline.
Let me do a quick poll.
So everything in the slide
is not completely correct.
There is one extra thing
I had to add,
but I'm hoping it was not
too difficult to understand
what that extra thing is.
Cool.
## [25:30]
87% is great.
That means we can proceed
to continuous deployment now,
which again,
it will be so simple.
You know,
you'll realize
being a DevOps engineer,
you know,
this Dev productivity engineer
is pretty easy.
You just need to know this
because this leads to so much
productivity increase
for all developers.
Create is a,
you know,
good job
and it's an easy job.
There's not a lot of code
you have to write.
There's a lot of ad hoc
debugging that you have to do.
For example,
you know,
I forgot the migrate script
or generate script.
I had to write this.
So a lot of your time
is spent doing
ad hoc fixes like these
because as your MonoLipo grows,
you have 10 different projects.
It becomes,
you know,
you'll just run into
some weird yarn issue
and you have to fix that.
That's your job
as you know,
the DevOps
or your CI,
CD person in a company.
## [26:00]
But yeah,
that's why it's an interesting job
because this seems like
it's really hard,
but it's not.
It's like a very easy thing to do
and feels like magic
the first time you do it,
especially continuous deployment,
which is something
we'll be doing next.
So we're done with CI.
Great that you guys
were able to do it.
And the only thing
I would say again is
do it on your own forks
to just test how it works.
It's free for the longest time
so you don't have to
pay for anything.
All right.
Now that CI has been done,
let's understand CD.
Let's add a deploy step.
The requisites,
you need to have an AWS account
or you know,
some other DigitalOcean,
Walter,
GCP account.
You need to be able
to bring up a machine.
We are doing the most
raw thing today.
This is our continuous
## [26:30]
deployment cycle,
if you remember.
We are pushing it
on an EC2 machine
or you can push it
on a DigitalOcean droplet
or on a GCP machine,
it doesn't matter.
My point is,
you don't,
you know,
this is,
no one pushes
to an EC2 machine.
Why Akira?
Because these systems
need to auto-scale.
You can't just be like,
I'm bringing up a machine,
I will put my code there.
What happens if a traffic spike comes?
Your system needs to go up,
right?
These number of machines
need to go up.
So we are just understanding
a very basic
push it to my server thing.
This also works
even app.netx.com
works on a single machine.
I'm not going through the effort
to put it on an auto-scaling fleet.
But eventually you'll realize
you should push it
on an auto-scaling fleet
of servers
for which,
as I said,
## [27:00]
you know,
these are some of the many
options that you can use.
But today,
and we'll do all this
in 1 to 100 by the way,
but today we'll understand
from very first principles.
Given there is a machine,
there is no auto-scaling,
Kubernetes does not exist,
how do you do it?
Step number one,
dockerize it.
Our app isn't dockerized
and as I said,
you can do this without docker as well
because we're just pushing it
on a single EC2 machine.
You just have to make sure
the EC2 machine
has Node.js installed,
has NPM installed,
has whatever you need.
But just to,
you know,
do slightly advanced things,
we are going to deploy it
via docker,
which means
our GitHub action
will clone the repository,
containerize it,
push the image to docker hub
and then EC2 will pull the image
from the docker hub
## [27:30]
on docker.
Cool, step one,
dockerize your application.
Now we have three applications,
not one.
What are the three applications
we have?
If you look at the code base,
we have bank,
webhook,
merchant app
and user app.
We need to create
separate docker files
for all three of these.
I repeat,
all three need to have
separate docker files.
A lot of people ask this question,
you cannot create
a single docker file for everyone.
You cannot start
three processes
on your different ports
in a single docker file.
So you need to create
multiple docker files.
The general way
I've seen this done is
you create a root folder
called docker
and inside this
you add various docker files.
## [28:00]
for example,
docker file dot
user app
and then,
you know,
docker file dot
merchant app,
whatever applications
you have.
Right now,
we're just containerizing
one application.
So I'm just going to write
docker file dot user.
Doesn't matter,
you name it,
whatever.
Eventually,
we push this to the root folder
and containerize the application.
But a single place
where we put our docker files,
I am selecting as this
docker folder.
This has nothing to do
with monorepos.
This is not even,
you know,
a part of apps or packages
which is the places
where your monorepos
looks and builds.
This is a separate
random folder.
A lot of times
this folder exists
in a different repository also
## [28:30]
when you're pushing
all your docker files.
The first file is for
dockerizing the user app
application.
And this is,
I'm hoping,
fairly straightforward.
We've done docker many times now.
How do you dockerize
a next.js application?
Very similar to how you dockerize
a node.js application.
There's not a lot of difference.
You have to run npm run build.
You have to run npm run start.
You have to run npm install.
You have to run npm install.
You have to make sure
your machine has node.js installed.
That's pretty much it.
So what does the docker file look like?
If you look at the docker file
that I created.
From node.js
alpine,
very complicated version I found.
I don't know why.
I found the latest alpine version
so that it's a small
sort of machine,
sorry,
small image
because I'm pushing it
to one of my EC2 machines
which does not have a lot of space.
## [29:00]
You can select
node colon latest
if you want.
Doesn't matter.
Point is,
the base image
is a simple node.js image.
Working directory,
you can select as anything.
I've selected slash
user slash source slash app.
A lot of times
you select slash app also.
It's fine.
Doesn't matter.
Copy over
the configuration files.
Copy over apps folder.
Copy over packages folder.
Akirat,
in the past
we used to copy over files
and then run npm install
and then copy over
the rest of the files.
Why are you copying over everything
and then running npm install?
The answer is because
we're using a monorepo.
Unfortunately,
if you're using a monorepo,
your apps folder will have
their own package.jsons.
## [29:30]
Your packages folders,
all your packages
will have their own package.jsons.
So you can write
a very complicated script
of first bringing
all the package.jsons,
then running npm install
and then copying over
the rest of things.
You probably should do it
because of the benefit
if you remember why
you should first do this,
then do npm install,
then copy over
the rest of the source code
to decrease the build time
by pushing up the docker layers.
If you don't understand this,
go to the docker class.
But to keep things simple for now,
you could replace
all three of these lines
with simply this.
Copy, dot, dot as well.
Doesn't matter.
For now,
focusing on cd
and not how optimal
our docker file is.
Then you run npm install.
Then you run
## [30:00]
cd package slash db
and npx generate
and cd dot dot
or can you run npm run
db colon generate over here?
The thing that I added
in package dot json.
Now you can
because I've added that script.
Here also,
we had to generate the client
so that the final docker image
has the
add pisma slash client folder.
npm run build
and then npm run
start dash user application.
Another script I have introduced
which
as you can see
does nothing.
It goes to the apps
slash user app folder
and runs npm run start.
So I can copy this
and paste it in package dot json.
## [30:30]
This is how you can
step one.
Just containerize your application.
Let's try to containerize it.
Let's create an image.
Let's try to run it locally.
Let's see.
Does this docker file
start my application locally?
What is the way
to build a docker file?
Number one,
the docker file should be
present in your root folder
called a docker file.
There's probably a way
to input a docker file
from a different location
and if there is let me know.
But for now,
what am I doing?
I'm copying over
docker slash docker file dot user
to docker file in the root folder.
I repeat.
I'm copying
this file over to the root folder
in a file called docker file
so that now
## [31:00]
I can run docker build
build dash key
my next app dot.
What will this do?
This will containerize
my application.
It will create an image
for me
that I can run locally
without installing Node.js.
Everything happens inside
of the container.
We haven't touched
CD yet.
We're not doing CD yet.
We're not doing
continuous deployment.
What are we doing?
We are containerizing
our application.
Start step one.
We can eventually get to CD.
One second guys.
## [31:30]
We can eventually get to CD
but for now
we're just containerizing
the application.
What have I done?
I've added this docker file
over to my code base
in a folder called
docker slash docker file dot user.
I have not added it
to the root folder yet.
I did add it to the root folder
to try it locally
but I will never commit
to this root docker file
because we have multiple
applications.
They will each have
their own docker file.
You don't want to put
a single one in the root folder
so I will eventually delete it
just to make sure
is it working right now?
I just copied it
to the root folder
and I'm trying it out locally.
## [32:00]
It's taking a long time.
Let's run this locally
and then do a bake
in case it's needed.
I think we have
a decent momentum
so I'm happy to continue as well.
Looking at Q&A
until this builds.
Can we use docker compose
to build different image?
You can use docker compose.
Can you use it
to deploy the application
though?
Probably not.
So each application
you probably deploy
on a different machine
though there's no benefit
of using docker compose here.
The benefit of docker compose
is for local development.
Start the mongodb instance
or start the postgres instance.
In our case our postgres
will be some production
postgres server.
So it doesn't matter.
## [32:30]
Meanwhile,
can we also test the application
right after developing
and each push code
should be tested
only then we can push
to github.
Meanwhile,
we can also test
the application
right after developing
and each push...
Yes, exactly.
That's what CI is.
I'm assuming that's what you mean.
Alright,
the docker build succeeded.
What was the name
of my application?
My next app.
How can I run this locally now?
Docker run port mapping
3000 colon 3000
my next application.
If I run this,
the container starts,
the logs are giving me
a little bit of a hope.
Seems like it's a little work.
If I open this,
I do see something
running on localhost
colon 3000.
So I have successfully
containerized my application.
There are some nuances
that database URL
isn't right right now
because you know,
## [33:00]
we've not dealt
with the environment file.
So this isn't completely correct.
We come to this at the end.
There are a few tools
at the very end.
But at least something
starts on localhost colon 3000.
I have an application running
in a containerized fashion.
Let me delete
the root docker file now
and let me commit
the docker
slash docker file
slash user
over to GitHub.
Let me go to the master batch.
Added docker file.
Now if you look
## [33:30]
at the GitHub repository.
What change did I add?
I created a new folder
called docker
inside which I have
the first docker file.
Eventually we'll have
three docker files here.
But to kick things off,
I have the first docker file.
What is the next step?
The next step is,
go back to slide number one.
Run these four steps.
Create another GitHub workflow
that runs every time
a commit is added
to the master branch.
I repeat,
this CD,
the deployment shouldn't happen
when someone creates
a full request.
When should the deployment happen?
Whenever someone is able
to commit.
on every commit
that reaches the master branch
## [34:00]
an auto-deploy should happen.
Shouldn't there be
some protection?
What if you merge
something wrong?
Yes.
So usually the way it works is
all of your code changes
happen in a different branch
called dev
and dev automatically
deploys to dev.100xdevs.com
and once every two weeks
I repeat,
once every two weeks
you merge the dev branch
to the master branch
and then it deploys
to production.
These are called
release cycles
which means every two weeks
you will release to master.
So every two weeks
there will be a single
commit in master
that adds all the changes
from dev
and the dev branch
is what's automatically
deploying to dev.100xdevs.com
where your QA team
is deploying to master
in a very degenerate fashion.
## [34:30]
In a lot of companies
this happens.
You don't worry about
dev staging
broad things like
environments like this.
Cool.
Alright.
Given this
can we now add
the last thing
which is
we've been able
to dockerize the application.
Let's add the CICD workflow
that pushes the code
to dockerhub.
I repeat
let's not worry
about the last step
if you remember the steps.
Let's not worry
about the last step
called pushing to EC2.
Let's worry
about the first three steps
because the first three steps
we'll be doing very often.
The fourth step
will keep on changing
based on
are we deploying to an EC2 server?
are we deploying to a GCP server
or are we deploying to a Kubernetes cluster?
First three steps
usually remain the same.
You push to dockerhub
on every commit.
## [35:00]
So let's build the CI pipeline
sorry the CD pipeline
for the first three steps.
There are a few optimizations
callouts here
if you can look at them later on.
Let's get the CD pipeline
that clones the repository
builds the docker image
pushes the docker image
to dockerhub.
Let me copy this.
Again
all of this
I googled Kby
what is the action
that will let me deploy
to dockerhub
so that I do not have to
write all the logic
to do a docker push.
This action
that seems like
it's coming from
the official docker community
is what I'm using
to publish my image
over to dockerhub.
Before you do any of this
you of course
need to create a repository
on dockerhub
so you have to go to
dockerhub.com
or harvard.docker.com
## [35:30]
I'm sorry
you have to sign up
create an account
some of you might have
created an account
in the past
during the docker classes
feel free to take
a minute or two
I'll probably go over
and see if we have
to take a break as well.
I'd like to proceed
I think there's a lot to cover
but should we take a break
yes or no?
It's a 50-50 guys
so I'll take a very small break
a five minute break
and in these five minutes
I would urge you to
quickly create an account
on dockerhub
and create a fresh repository
over here
so if you want to
try this out yourself
at least the first three steps
## [36:00]
you should be able to try out
the fourth step
you will need an EC2 machine
I'm sure a lot of you
don't have that
but at least the first three steps
you should try and do it yourself
so in the next five minutes
we'll start again at 702
sorry 802
in the next four minutes now
create an account on dockerhub
and create a fresh repository
I'll do the same
until then let me look at Q&A
feels easy?
yeah
that's the thing right
it is pretty easy
how do we autoscale?
any TLDRs
yeah so
you can use something
called an ASG
an autoscaling group
in AWS
that's the easiest way
to do autoscaling in AWS
you can create a Kubernetes cluster
and have autoscaling rules in there
if the CPU goes above X
then start a new pod
you can use something called ECS
## [36:30]
elastic container service
the name itself has elastic
which means it will go up and down
so I'm throwing a few words at you
GCP has app run
pretty much it's the same thing
you can use any of them
won't this workflow run
every pull request created by you
and then others
to reduce credits on GitHub
yes but firstly
these 95% of the code base
around the world is closed source
so you don't have
maintainers pushing code
you have real contributors
developers employees pushing code
and secondly as you saw
you can approve and disapprove workflows
you don't necessarily need
you know to approve every workflow
and not everything will run by default
you forgot to add package.json
in the user app
you forgot to add
start user app script
I think I did
## [37:00]
let's see
oh I did not push it
did I
I did not
thank you sir
thank you thank you
I do appreciate it
I forgot to push this package.json change
why not use pre-commit hooks
you can still use it
but that doesn't necessarily guarantee
a person who's creating a pull request
their code is still linked
you can get around pre-commit hooks
you can still commit random code
a lot of people don't have husky
a lot of people can commit
like this
git commit
dash m
put your message here
## [37:30]
dash dash no
dash verify
so you can't trust people
they will use git commit hooks always
tell the steps again
let me do a quick recap
of the steps today
step number
well
for this
for deploying your application
step number one
is creating a file called
docker slash docker file user
where
on your fork
of this thing
so go to this repository
fork it to your github
and then add a
docker slash docker file user
which is your docker file
for continualizing this application
step number two
add a script
that actually
starts this thing
in package.json
## [38:00]
step number three
run it locally
make sure your docker image
does build locally
copy over this docker file user
to the root folder
in a docker file
so copy
dot slash docker file
and then run docker
build
and then run docker
run
and make sure the nextjs application
works locally
basically means
you have a working
containerized nextjs application
in a monorepo
so in a monorepo
you are able to containerize
one of the applications
the next step is just
publishing it
this is where we act currently
docker command is there
## [38:30]
so oh there is a command
for someone sharing
that's perfect
that's actually much better
so you don't have to do
the whole copy thing
that I just did
let me exit this out
you can also do this
someone shared
oh there you go
copy
ah dash f
so docker build
dash t this thing
dash f
docker slash
docker file dot
user
let's see
that did not work
docker build
dash t
dot user dot
okay there you go
so you can just do this
you don't have to
necessarily copy
this file over to the root folder
yeah probably do this only
## [39:00]
that's a very ugly thing
to copy docker file
all right
cool we're at 803
let me proceed
again all of these steps
are in the slides
if you do them yourself
you'll understand them like this
it's a fairly easy thing
there's not a lot of code
you have to write
to do ci
I'm proceeding
but I will as always
take questions at the end
cool
finally create the cd pipeline
that does the first three steps
I repeat
does the first three steps
before you do this
you should create a new
repository on knocker hub
I'm going to do the same
create repository
I'm going to call it
week 18 plus
no need for description
I'll keep it public
you can keep it private as well
doesn't matter
now that this repository
has been created
who will push to this repository
## [39:30]
I repeat
who will push to this repository
it will be github
github needs to push
github will create an image
on their own ubuntu machine
and send it to docker hub
so we need to give github
your docker hub credentials
if it needs to push to docker hub
it needs to have your
docker hub credentials
right
so the next step
that you have to do is
generate some credentials
so if you go here
click on account
you can generate
a few access tokens
create one for github
new access token
github
you can give it just right
access
read and write access
if you want you can
restrict this
read write delete is fine
if github has write access
## [40:00]
it's fine if you have
delete access as well
generate
and keep this handy
I should probably have
hidden this
because now you guys
can push to my docker hub
but I will delete this
after the class
this is your password
this is how you can
push to docker hub
the question is
how do you give
this password to github
and the answer is
go to your repository
go to settings
now you have to go to
settings
and create a secret
create a secret
and put it in
the actions section
right here
so if you go to
your github repository
the repository that
## [40:30]
will be doing the
deployment
and if you go to
secrets and variables
and select actions
over here
because your github
action is what is
pushing to docker hub
you can create a new
repository secret
call it whatever you
want
I'm calling it
docker username
because that's what
we use in the
CICD pipeline
and paste your
username over here
what is my username
it's 100x steps
100x steps
oh shoot
this thing went away
I'll create a new one
so what have I done
I've created a new secret
called docker username
the value of which
is 100x steps
I'm going to create
another repository secret
called docker password
the value of which
will be this access token
that I'm just creating
## [41:00]
github delete
after class
copy
paste
the reason you have
to add all these
secrets here is because
you don't want to
put them directly in
your workflow file
you don't want
your .github
slash workflows
slash deploy.yaml
that you will add
has your docker hub
everyone in the world
can see it
you don't want that
which is why
you put them in the
secrets
and then you can
access them
like this
secrets
I mean dollar
bracket bracket
secrets dot
whatever the name
of your secret was
so this is how
## [41:30]
you put any
sensitive information
in a github
cicd pipeline
you store it in secrets
you don't paste it
directly in your
file
because if you paste it
in your file
it will reach github
everyone in the world
can see it
you don't want that
everything else is
straightforward
you just need to
replace this
with your own
repository name
I just also created
a fresh repository
so I also have to
make that change
so if I go to
repositories
100xdif
slash week 18
class
I need to update
## [42:00]
the workflow
and I will go
through the workflow
very soon
even though it's
very straightforward
let me copy this
and add this
workflow to my
project
so if I go to
.github
slash workflows
I will add a new
file here called
deploy.yaml
that does what
anytime there is a
push to the
master branch
now things are not
happening on pull
request
only if someone
has pushed to the
master branch
should you run
the build and
push job
which does what
on an ubuntu
machine
checks out the
code base
logs into
dockerhub
using docker
slash login
action
again something
docker provides
you
## [42:30]
with username and
password that come
from where
that come from
your github
secrets
if you don't add
them to the
secrets section
right here
where is it
settings
secrets and
variables
actions
I have added
both of them
for my account
which is why
the workflow
will be able
to log into
dockerhub
as me
and finally
build and
push the
repository
how does
build and
push happen
again we
use docker
slash build
push action
which is
something that
docker provides
you can totally
always write
code yourself
you don't need
any of this
you can be
like docker
build dash
t whatever
you know
image name
followed by
docker
## [43:00]
push whatever
your repo
name is
but all of
this logic has
already been
written by
some very
smart people
in docker
slash build
and push
action
you can
just use
this action
and provide
it with
all the
variables
it needs
what are
variables
it needs
number one
where is
the docker
file coming
from
where is
the context
of the application
the last
thing that you
give
when you do
a docker
build
this last
argument
context is
right in
the root
folder
docker
file
this
actually
should
be
dot
slash
docker
slash
docker
file
user
yeah
this
should
probably
be
this
and
not
dot
slash
## [43:30]
docker
file
unless
I'm
copying
over
the
docker
file
which
I'm
not
this
should
probably
be
this
dot
slash
docker
slash
docker
file
user
push
through
tags
whatever
you want to
tag the repository
with which in our case is not 100x dev slash web app
it is 100x dev slash week 18 class
that's all the changes you have to make to do step 1 2 and 3 I repeat what
do you have to what does this ci cd pipeline let you do
it lets you do these three steps clone the repository containerize your application push your application to docker hub step number four is something we haven't done yet but let's see you do step 1 2 and 3 work let me push this cd pipeline to my master branch
## [44:00]
it pushes my repository it containerizes it and pushes it to docker hub
## [44:30]
if you look at it
it already has started build and deploy to docker hub workflow for this specific commit
if I look at all my commits now
the latest commit that actually added the workflow is now running the workflow as well
to deploy it to docker hub let's see what's happening inside
it was able to set up the process you know this clone the repository log into docker hub
it is currently building and pushing the docker image let's see if this succeeds
if this succeeds then we're good to go right
## [45:00]
because if build and push had happened that's pretty much what we need there's another step at the very end
that you know you don't really need which is just verifying
okay the thing has been pushed to docker hub by pulling the image you don't need this step
just this much as these much steps are good enough again what are the steps clone the repository
log into docker hub these secrets come from the secrets that I just added and those secrets
do have access to my docker hub and then build and deploy the image
to whatever repository you had created already on docker hub which in my case is 100x-slash-vkitting class
now this succeeds which it seems like it is able to push it says pushing layer pushing layer pushing layer pushing layer which probably means
## [45:30]
I will have an image here very soon right now as you can see it says the repository is completely empty
but as soon as these steps succeed which I'm sure is going to happen anytime now
because very close to the end here
there you go now by fresh you see a new deployment has happened if you look at the tags there is a latest tagged image that reached here
did I push this from my machine did I ever run docker push no where did this get pushed from
it got pushed from an ubuntu machine that github owns purely because I told github
## [46:00]
okay anytime there is any commitment to master
please deploy create an image and deploy to docker hub here is the docker file that you need to
use to build the image that is how you push to docker hub that is how you do step one two and three which remain the same usually step four
changes based on where you're deploying but one two and three are straightforward
do we understand how to do this thing because if you understand this from here it's a smooth right the last step is very easy
and then you can call it two doubts
pretty good um yeah more than expected so let's 86%
## [46:30]
86% is great let's do the last step very quickly then guys um
pulling the docker image we are doing it in the most you know naive way of pulling it on an ec2 machine
so for that you will first have to create an ec2 machine you don't have to we don't have time
right now but after the class feel free to um create an ec2 machine download its key pair file
if you remember if you've gone through the ec2 class uh whenever you're creating an ec2 machine let me
open my aws account whenever you're creating an ec2 machine you have an associated key pair a secret
that you can use to connect to it I will have this machine called main server running if I
## [47:00]
go to my projects folder there is a kirath dash aws dot cer file that is the that contains the secret
to connect to this specific repository what do I have to do in the final step I have to push from
github to my ec2 machine I need to ssh into my ec2 machine and do a docker pull followed by a docker
restart or a docker rerun right that probably means that github needs access to my machine so do I now
need to add a few more secrets yes after you have created your ec2 machine which you know you can simply do
by clicking on launch instances selecting an ubuntu machine creating a new key pair or selecting an old
## [47:30]
one and then you know allowing maybe https access http access up and clicking on launch instance it will
create an instance for you I already have one we're doing everything here today but I feel free to try
this after the class um given this server has been created and assume this is a fresh server this isn't
but assume this is a fresh server what do you have to do after you have created this fresh machine
you need to install docker in it do you need to install node.js no do you need to install anything else no
only docker you need to install and make sure that you know you're able to run docker commands over here because
we are simply going to use docker to run the project and the docker container will have node.js
## [48:00]
our ec2 machine does not need node.js even though this machine does have it
you don't need it if you create a fresh machine it won't have it you don't need it just install node.js there
which it's very easy to do the steps are here if you want to understand how to deploy
how to install ubuntu on on sorry how to install docker on an ubuntu machine and just to confirm it is
running you can just run the command sudo docker run hello dash world it will try to run a simple
hello world container if you see an output like this hello from docker it means you're good which
means i have an ec2 machine i have docker running over here this probably has something running
let me kill that so i have a fresh docker installation nothing is running right now now i need to make
## [48:30]
sure okay any time a commit happens github pushes the code to my ec2 machine how can you do that
if you go to the last slide after you build and deploy your image and verify that it is gone i just
add one more simple step that uses apple boy slash ssh action what does apple boy slash ssh action let
you do given a host name a username and a key i repeat what did you see in my terminal when i was
searching here i wrote ssh dash i
## [49:00]
a key it also needs a key a username it also needs a username a host
a host so just providing these three things to a github action
it will understand the ssh into your machine and then it will run all of these commands in there
what are the commands that i'm running sudo docker pull pull the latest image that has been deployed
stop the old container called web dash app remove the old container remove all the images
associated images or volumes with that container you have any volumes probably can skip this step
and then sudo docker run oh probably this is remove the image doesn't matter really
## [49:30]
finally sudo docker run in detached mode give it a name called web dash app so that you know it's
easier to stop it the next time you're deploying and then port mapping and then the latest image that
you want to pull akira this will start my code on local sorry the ec2 machine colon 3005 yes
so one more thing you have to do is create an engine x server create a reverse proxy add a server
over there like this i'll show this very soon um but yeah if you want the final thing to be
accessible on something like this userapp.handex.com then you need to add a reverse proxy which
very easy to add i'll add it right now okay let's add these steps and see if they work let me first
## [50:00]
add all of these secrets so there are three secrets i need to add ssh host let me go to
my repository settings secrets add new secret ssh host this one's simple simply the url to my machine
ssh username which is simply ubuntu the third one clearly i will have to stop sharing my screen
because i don't want you guys to see the contents of this this is my secret file then you can set
into my server so i'm going to create click on create new server one second
## [50:30]
add a secret called ssh key but i'm going to stop sharing for just one second and then you know
do this very quickly
## [51:00]
all right that's done now i have ssh host ssh key and ssh username the only thing that's left is
adding this workflow step and replacing the right you know um uh repository over here docker repository
so if i go to deploy.caml and add another step here deploy to ec2 use apple boy slash ssh action
these are the three secrets and this is the script to finally run after they're able to ssh onto my
machine i just need to replace web app with week 18 class and the name can see that that is fine all
## [51:30]
you can name it whatever you want given this will this work let's see if i do get status
get add dot command action added easy to deploy to workflow
if i go back to the repository and look at the latest commit there is an action running let's try to
tail the action as you can see now it does not have oh it has the deploy to ec2 stuff yes so yeah let's
see all these will run one by one let's keep this open um and on the side let me show you quickly how
## [52:00]
would you you know do the rest of the things you need to number one install nginx after you've installed
nginx you will need to add a reverse proxy which we've done in the past so you can go to the reverse
proxy class and see how to do that i'm going to quickly do that for a new domain of mine i'm going
to add a new server over here call it just full screen this so you can follow along better
i'll need this call it week 18 class.handex.com week-18-class.handex.com um and any request
## [52:30]
that comes here should go to local-oskoren-3005 because that's where the docker container is running
or the docker port that's handling the next request um and that's pretty much it this should be listen
80 ideally it's fine if you leave it as listen 443 as long as you replace these certificates which i'll
show very soon how to do that what have i done i've added a reverse proxy for week-18-class.handex.com
to point to local-oskoren-3005 if i save this and if i do a sudo nginx dashes reload that should
reload my nginx configuration what is the next step i need to go to domains.google.com i need to add an
## [53:00]
entry over there what is the entry the entry is for week-18-class.handex.com so if i go here click
on manage click on dns manage custom records i can add a new record a type record for the ip of my
machine which is this only 18.209.201.135 but here where can i find this you can find this over here
18.209.201.135 if i save this the one more thing i have to do after this is refresh my certificate
if you look at the nginx file it is currently using the certificate for userapp.handex.com
## [53:30]
this should have its own ssl certificate and hence you need to run sudo certbot
dash dash nginx and select the specific domain of yours i mean feel free to go through these steps
after the class in the offline video um but i should do it as you can see that does do it um and now i
have i can go to week 18 class.handex.com and you guys can go here as well and this should at least
send requests to here and as you can see the app also deployed the action succeeded the final step
easy to deploy to ec2 what did it happen before why is this up in the chain it should be down
## [54:00]
this would be here is what i'm saying basically i don't know probably put it in the wrong place
or inundation is right or wrong or this is just the ordering here doesn't matter probably doesn't
matter um i would have hoped that this happened i mean not hope this should happen after you've
pushed to docker hub it might be the case the ordering here is wrong that's probably not the case
but either way since you already had an image it might have just pulled the old image over there
this step succeeded if i go to my terminal and run a sudo
walker ps you will see an image is running and it's listing on what port 3005 and what did i write
## [54:30]
in the nginx configuration okay by any request that's coming to port 3 uh week18class.handex.com
send it to whatever is running on port 3005 which is exactly why if i go to you know week18class.handex.com
even though it's on https i do have an ssl certificate and the request you know which is
port 3005 which has my next just application running there are a lot of things missing in this
specifically not a lot of things like specific things that's missing here is um the database we
don't have a database yet we should buy a production database or you know rds avn neon or tech why
don't you deploy it using docker on the same machine never do that never do databases in-house unless
## [55:00]
you have a very big use case for it and usually defer it to you know a big provider like rds and you
know let them handle um database backups cleaning up things like these um pass in the database
credentials when starting the dockers right now what are we doing we're simply doing look at the
workflow file i'm doing a docker run this thing i should add an environment variable here database
underscore url secrets dot bb underscore url and i should put this db url in my github secrets so
that you know it's able to connect to a database right now if i try to sign up the backend request
will fail because it's trying to connect to some local host database that doesn't you know there's
## [55:30]
nothing running there so that is the other thing you should do and what is this start the document
while it restarts yeah this is very simple to do right now there's an exception for some reason
the docker container you know goes down it does not restart so you can just add another flag in here
restart i forgot the exact fact you know something like this restart always or something very similar
that'll make sure if the container does go down it restarts cool that's continuous deployment on ec2
for you um let's see how many people understand a few things very quickly um but high level we
understand uh you until you try this on your own infrastructure you won't understand much um you
should try to deploy this on your own ec2 machine and if you want to get fancy if you want an
## [56:00]
assignment for today try replacing this last step with something called elastic beanstalk
aws has this auto scaling service called it's not exactly an auto scaling service it does it
uses auto scaling groups under the hood but elastic beanstalk is you know very easy way to deploy
applications that scale up and on um so try to create an application here try to link it to your
own domains and then try to replace the last step over here uh you know this one do something like
deploy to elastic beanstalk there's already someone who has created an action for if you don't have to
do much um but if you do this the benefit is your application will now auto scale um and that is
you know beneficial not beneficial sort of minimum if you're creating a full stack application if you
## [56:30]
want to get really fancy then try rather than deploying it to docker hub over here try deploying it to
something called ecr which is elastic container registry which is the registry of amazon and then
try pulling it to ecs which is elastic container service that lets you know auto scale docker containers
or maybe try using auto scaling groups directly or try using gcp cloud i think it's called yeah these are
like multiple things you can do based on what you want to deploy but it's very easy um you know it's just
one step extra that you have to add in some configuration that you have to do if you want to get fancier
## [57:00]
then you can do something called um infrastructure as code iaac which will you know you don't have to
go to an ec2 machine then and launch an instance i repeat you don't have to go to an ec2 machine and
launch an instance you can write some code that will start your infrastructure that is what infrastructure
as code means okay you write some code okay you know start ec2 machine region india size small space
8gb you run a command and your instance starts automatically that way you know everything is in your
## [57:30]
code if you have to shift from one aws account to another you run a command you should machine
start there so these are fancy things you can do that you do as a devops engineer we'll be covering
some of this in the in 1200 that's it for today guys um i'm going to open chat now um and answer
a few questions if you understood everything a little bit or you know generally understand most of the
class if you drop off now the class is done i'll be answering questions all right cool did you stop
recording no i am recording absolutely i just flip this screen and then flip it back um please upload the
remainder part of this i did it's already on aberhandex.com am i tripping over here let's see
have a hundred stuff.com 0 to 1 week 18 this one all right let me yeah it's already done um
## [58:00]
face gone sir as you remove screen share and reset can you reset one more time let me try you can
flip this on like go to discord announcements you'll find the way to fix this there is a way to fix this
um like in somewhere in your local zoom settings um can we push to docker hub first can't we push directly
to gcpaws okay so you can if you're not using docker then yes you can push directly to gcpaws you can just do a
get pull on the machine and then you know restart the application pm to restart whatever yes you can
do that talker is a more complicated way of doing it um you can do it or if your other question is
here rather than to talk about can i deploy to gcp registry or universe registry and the answer is yes
## [58:30]
you can do that as well started learning slalom today after us not feels very heavy more jargans
should i go deep or learn anything new day also can you get more slalom and i'm really interested
um here is my learning of the past one and a half years now um a lot of slalom development is
client side by client side i mean you know you don't write smart contracts very often you do like a lot of
tools for it for example you know um creating an nft marketplace there is one contract but the tools around it
are so much you know people can come and bid people can come and create a price lock if you've seen
that recently so you know spend a lot of time understanding contracts at the very least even if
you cannot take them because there aren't too many contracts like 20 contracts maybe even less to go
## [59:00]
through that are like big contracts that you do most things on slalom and next uh but uh nft marketplace uh
what do you call it price action lock or you know uh letting people buy or lend nft things in these
they're like maybe 10 20 good contracts that are being used very actively that have the most fees uh
associated to them so make sure you understand those um and then you know just understand all of
things like how do you track to them how do you like uis that are able to that allow users to do it
you know connect and buy loan out the interface on and so forth that'd be my two cents um
topic it was just feedback we always like feedback so it's open back question
## [59:30]
does 100x cms website use turbo repo build caches it does not even use a monorepo it's a simple
nexus application i read that use prettier for formatting is for linting what's the difference there is a very
subtle difference uh i'll do a class on this for profit class on es lint prettier uh you know when to use one
maybe if they're using both of them together how they conflict with each other you know fix them
github workflow is free how do they have money only for a bike you can only run a certain amount of
minutes of actions every month after that they'll ask you to great um certification and api docs are
pending certification and api docs what does certification mean api docs are pending
## [60:00]
can you repeat this i'll refresh the page can we break a week before can we get a week break i'll do a
poll as always um why is dsa and js hard understand the majority people want to run c plus plus please
have use on front end js back and just yes i know people are good in javascript i can do it i last
instructor is with us he himself suggested us i told him let me ask poll itself had you know most of
the votes were on c plus plus but i take the final call here if everyone wants this we will we can
do javascript though instructor knows javascript well uh and he said either way a lot of it will be
you know language diagnostics but i'll do another i'll do one poll one more time if you want javascript
## [60:30]
aggressively vote on javascript even if javascript was like the last or something not last second last thing
there was c plus plus and java then javascript at least if it's a closed second then we can do javascript um
why did we push to docker hub first can't we answer that build and push failed
your the command of yours the error of yours aditya tells me you did not
add this thing the context did you add context dot to your build snap at least that's what i
understand from the error message
will it be free to deploy the whole ptm application no you will have to buy an easy machine but you can
## [61:00]
buy a micro machine which is free for i don't know seven twenty hours a month or something enough um
please upload okay cool let's open that one more time
chat is open guys last maybe not last but like any more questions all right
how to contribute to aws lambda very simple create a lambda i'm sure there's an action let me google it
for you but i'm sure there's an action action to deploy you have action to deploy to aws lambda
## [61:30]
there you go there's one called aws lambda deploy i'm sure it's easy to understand let's see you know
deploy your whole serverless application into a zip sorry compressed into a zip and then check out
the code it's all go build binary uh there you go apple boy slash lambda action should be you know
enough just give it the right aws credentials secrets and yes deploy um everything you want to
try someone to create an action for it um can we convert so we converted ci cd so can you check out
firebase ci what is this is this yeah exactly this is something that was needed i just need to add
## [62:00]
the secret i'm assuming somewhere find this token where is this coming from where is this coming from
find this token where is this environment where you coming from probably this is the secret
where should i add let me also go to docker hub and revoke the api key
all right um off topic i don't have a degree do students that it does not matter if that's the
## [62:30]
question following everything yeah yeah it doesn't know your confidence not dumb confidence like your
confidence that comes from knowing the thing that you're interviewing for is the only thing that
matters so that's what i've seen um be it negotiating a higher offer being getting into the door being
getting an interview the way you talk can tell case you know that is what matters um can you do
show system design with an overview of nginx and cd ci is crystal and okay yeah that's a good point
i think i understand the question let me share my i'm sharing my screen so excel it raw what happens is
## [63:00]
this is github anytime there is a push to the master branch on github
to master a machine starts an ubuntu machine starts which gets the code from github and then number
one clones the code number two builds the docker image number three pushes the docker image to docker
hub number four tells ec2 to pull the latest image this is your ec2 machine in the last step this ubuntu
## [63:30]
machine sss into the ec2 machine and runs you know docker pull latest and then docker run whatever
your thing is um and then your application starts to run on port whatever you docker run dash p let's
say 3005 colon 3000 so you have the application running on port 3000 of your machine what you do is
on port 80 i repeat on port 80 and 443 you don't have your application running you have nginx running so
anytime there's a request that comes on port 443 which is you know app.hendex.com let's say this
## [64:00]
request reaches nginx and you have told nginx okay bye if the request is coming from app.hendex.com right
then please send it to whatever is running on port 3005 if i show you the nginx file one more time
whatever it any time a request is coming from coming to week18class.hendex.com forward that request to
localhost:3005 and that is how anytime the request comes here nginx is the first person to handle it
and forward to 3005 okay why did you do this why did you not do this 443 column this thing so that
the request would directly go here i did not do this because you know you might have multiple
applications running one on 3005 one on 3006 one on 3007 so you want nginx becomes a central layer to
## [64:30]
handle your requests and forward it to the right application that was the benefit of reverse
proxies that we understood in class right so that's why cool um can we use other people's actions
while working in a company and develop feels like other people's actions 90 percent of the office yeah you can
can you use languages written by other people yes you can you use it you don't write your own languages
you never reinvent the wheel um yeah oh kushal i understand what you're saying now let me write
that down i just deleted a lot of files on my local machine i hope i did not release delete the file
that you you're asking for release extra part of last week where we were fixing the app website let's
## [65:00]
see if i have it i'm just deleted a bunch of files because i don't have space um yes this is what it looks
like oh it does look like that what was it again error failed to solve npm run build did not that
probably means npm run build failed but why npm run build fail uh can you try the same thing locally
can you try to build using docker file.user locally can you run this command let me open visual studio code
## [65:30]
can you run this command locally and see does does this application work build for you locally itself
if it builds for you locally probably should be there so most probably you'll see an error here which
means you know you've made some application logic change probably like this you know it's causing the
build to fail is my assumption but let me know i'm still here and you know chat is open
is there any open source iaac framework like terraform i would have assumed it is oh terraform is not
open source that sounds wrong terraform github open source yeah it is open source right
## [66:00]
there are building changing yeah would be very surprised most of these like products from hashi
coppers but if not let me know this repo does not have it um it does not have the code for the core
terraform uh falling up on the index table questions yesterday i remember it a little bit how have
you used it in your workplace will you ever use it in batch and num the data the same database or elsewhere
in s3 if this is the same database how does it differ from the database roadies uh here is how i have
done it once there was a client for which for them they were they used to run ads everywhere so you know you go to
## [66:30]
your website you see an ad here they had to track how many pages saw an ad so they would get like a
million requests every second and the whole pipeline to you know store catcher one ad was around this
page ran asynchronously the way it would happen is anytime people visit various websites for their ad
runs this request goes on to an ec2 machine which puts it in kinesis um and then all of these get
basically dumped into a very big file in s3 eventually we pick up the file after an hour once every
hour once every two hours we pick up this file and we send bulk queries to um sql now this was to
optimize writes this was not to optimize reads this was to make sure as people visit
## [67:00]
more and more website millions of websites you're not hitting sql directly for every request you're
bulk sending the requests in bulk um this might not solve for your use case just use case like or it
might i don't know yesterday you said the the reconciliation time is very high either time to
every few minutes you're running a job that was taking very long to you know cache all of your data
in a database if that's the case then that's this is how it helps um you don't run a lot of sql
queries you bulk k5 them um and you run them once every hour that's how i have used it um i don't know if that's all
that you're using if you could explain your exact use case here exactly your basic troubles maybe i
can answer it a little bit better um all right let's open it one more time guys uh any more questions
## [67:30]
what's left before 1 200 open api spec a bunch of other small topics which like offline video should
be fine i think this week was probably the most almost some small things here i can just make
sure we checkbox this service um but like now we have the dsa course so like the next four months
one hundred people have something so you can you know some classes i might open for so i sometimes
i might open one people as well did the recording have ss key no i did not i moved the screen thank
you but i did keep that in mind yeah i'm pretty finicky and come through these things so i appreciate
## [68:00]
the concern though can you please explain how i can check the code changes when running through docker
compose how can i check the code for changes do you mean when you're running docker compose up how can
you hot reload is that what you mean um and if that's what you mean then go to the cms repository that does
that um you basically have to use something called bind mounts b-i-n-d bind mounts in
docker um and mount your whole local file system or like that specific directory of yours that has
the code base over to a folder in the docker container and that way anytime you make a change
in the docker container or outside there are the same thing they have the same folder and that's
## [68:30]
how your docker container knows your file has changed and it hot reloads i i'm assuming that's
why you need to understand this does this workflow logic have cached some steps like we can docker file
yes it's a good question it cannot every time it's running on a fresh machine so there's no easy way to
cache anything but this is where you know turbo repo comes into the picture because turbo repo caches a bunch of
steps and provides you something called a remote cache so you can cache a bunch of these builds in
s3 and tell the github action there are some files in s3 please pick up the cache from there but i've
not seen anyone use it i don't know they have a lot of pnf on this generally you know it's a fresh
machine it's running on every action on a fresh machine you can't use a lot of cache unless you're
## [69:00]
using remote caches which i've only seen in turbo repo i have taken zero to the course i'm a beginner
zero to one coming to end i'm confused should i continue curriculum till the year should i take a
break make multiple projects into one huh you should get your hands dirty the things from here are going
to be like this today's class today's class very you know less code more oh magic happened so this is what will happen
from you know all all of system designers is only you know having conversations around how you would
build a system so never least a lot of practice so what we've done is zero to one is the most actionable
hands-on thing i would build more projects and one minute watch a class come to a class come to you
know sorry what's recording um but yeah building projects is you know underrated as to how much
## [69:30]
learning you can even if you're building a lot of kitty projects or you know not even you know
something even if you're building them in javascript the learning that happens there is much more
than okay oh this is how system design of system like this works because you know unless you've
implemented anything you don't learn anything so should we use different machines to deploy that depends
on you uh but the point is it's very easy to write um if you want to build different machines wait you
just change the ec2 ur um you're on the same machine have the same ec2 url make sure there are different
ports and you use it as a reverse proxy um so it depends on you know how you want to deploy application
## [70:00]
benefit of using one big machine is you know scale can be shared if at some point projects.thendex.com
has a lot of users then you know the big machine can handle those users and that if at night
ad.thendex.com has a lot of users the big machine can handle those versus if you have three different
machines then you know a lot of people come on one the machine will choke so that's you can share
compute if you have a single big machine um are there any github actions that mark out spam
no but you can create one you will get a simple one right that goes to the description of a pr and
checks if it says up now something or you know name of a person or you know yeah it has a single
## [70:30]
code change does not have a code change only that specific file that's being spammed and then you can
auto close it uh yeah please do some offline videos on reverse proxy i think we have an offline video on
engine xboxy we have covered in detail um video we might have an offline video but if not there's
definitely a video where we've covered this in detail i'm learning kubernetes now should i move to a
should i move deeper into devops yeah as i said devops is simpler yet you know not a lot of people
know it not simpler but you know in the sense it's you don't have to like a lot of code you have to
understand that just you understood the cicd pattern today now there are maybe 90 percent of the
companies in the world that don't use cicd maybe the number is even higher they you know have
## [71:00]
someone going to a machine and redeploy i do that for ad.thendex.com so if you create
this type in for them how many man hours have you saved a lot sometimes there's a lot of opportunity
in devops right now because all this is very new ccd pipelines are very new human it is containers
and then orchestration is very new so there are like systems still running raw on machines if you
fix them there's a lot of scope to you know save developer time and hence make money because you
know if you save developer time you save developer hours you save that's salary that's you know value
for the company um how can you apply pagination to send it and response really straightforward um
they're like we can find a block post here but i'll give a brief um whenever you're sending a
## [71:30]
request um you can send kbro i want the data from page two um and then whenever you're searching in
prisma you can also give prisma inputs like these kbro uh ignore the first 100 records and then give
me the next 10 records so that's how as people paginate um your backend request goes out and gets
some new data um that's what page 2 page 3 page 4 in the end it's just a database call that's now
being given a few records first 100 records to ignore and then the next 10 records you get from there so
let's google it something called limits and offsets or something called a cursor that also you can use here but
limits and offsets are fairly straightforward um instead of teaching hold yes in four months
suggestion to take some youtuber scores and then on the side mentorship class and see
## [72:00]
from so yeah we'll see it's hard for me to find an epmf here um just trying if this happens this
works i think this is a good start and then eventually we can figure out if you want to get
someone else's course i can tell you my only downside with someone else's course was it's painfully
slow to watch you know recording where they're like oh let's pause because people don't understand if
that makes sense in a life class that does not make a lot of sense and the specific course
their recordings were like zoom recordings they weren't even local recordings because i was not able to watch
them um so that was my thesis but at the same time you know i'm happy to reconsider in fact if the
class does not go well then we will buy that or whatever you know collaborate that course um
and go from there cool thanks guys i think i'll call it here oh a few more questions a lot of
## [72:30]
questions actually i see i'm creating a library which converts html to pdf using puppeteer
on the server so should i first publish the library optimize it then push it you should first
publish it always publish it first time and you know eventually you can optimize it um
project rate certifications and api docs are pending i still don't understand what that means
can we get an answer to one of these need feedback wait i answered all of this how to apply pagination
answer this refresh akash what's your question okay this guy has been aggressively talking about tan
stack what's your vision we can go through it it's just another you know but i think i commented that
## [73:00]
we'll do this react query yeah we should probably do this i'll add this to an offline video react query
if there's got to be paratized because there's so many videos there are still a lot of things to do like
next jess may this slide side entering first side entries that i need to cover um first of all that
will happen then we will see this um ssl ssl certificates oh we did not do the certificates
certbot okay i did some of it today but let me certbot and what's the other one open api right open api
certbot open api and the rest of things of next jess are priority number one for me for next week and
## [73:30]
then anything else is right number two uh zoom is there any courses in one to hundred that's good
for beginners i don't know kafka things like these there's like queuing systems back in communication
i don't know if it's very beginner very beginner friendly like it's easy to understand but they're
harder things uh thanks for explaining all the real questions that helps and yes in our use case
we need to optimize get endpoints it was joining 10 tables and it takes one minute to return the
query right now i'm dumping the data from 10 tables into s3 in a parquet format iceberg tables
## [74:00]
everything this is something i don't know querying via aws athena but the latency is still of 10
seconds i want to get a lower response can't comment until i look at the database so here is
highly what i can understand that you can try number one as i said optimize queries seems like you've
already done it number two um as you said you're caching every the data into s3 you're running your
whatever your script is that goes through your database and finds the final data and puts it in s3
why do you put it in s3 like why not in another database why not in another table um what benefit you get
by putting into s3 up and uh i don't know what icebergs and parkway format is this sounds like you're
## [74:30]
very deep into this problem apache parkway is an open source consumer data format designed for
efficient data source and retrieval let me copy this this is like generally very interesting for me to read
let me put this in motion somewhere so i don't forget
i've not done a lot of big data which is why i don't know the exact answer to this i've done big
data you know you optimize sql queries until you're restricted to sql i've not done this i've never
heard of parkway at all you know what is iceberg
## [75:00]
using apache iceberg cables yeah so i'm not i don't think i'm the best person to answer this
question i'm interested to know how this all of this works and how did you arrive at the solution
you can probably add this to the curriculum as well um but yeah i don't think i'll have too much help
here uh but i would have to talk to you um i understand what's happening so how can we do that if you
have the time just ping the key on discord and get my number let's talk on whatsapp um because it's
an interesting problem i'm sure i'm going to learn something from this just push the workflows in
github repo but my build are not showing should i uh yeah so few things can happen one your yaml
## [75:30]
is malformed you have some extra space somewhere whenever you do that the build doesn't work
and github doesn't tell you so either your yaml is mal configured or yeah maybe try pushing you
and dummy commit maybe you need another comment in there but most probably your yaml is mal configured
mal configured uh it's wrong it's not uh there's an extra space in there it's not
identity type um answer these questions uh cool guys now we will call it thank you and uh akhil
but i would love to you know get in touch all right thanks guys bye
