# DSA 25 | Trees - 2

## [00:00]
are coming let's start
yes
hey good evening everyone
## [00:30]
okay
uh i'm going to show trees we have just covered like the very basics of trees last day so
last day uh for internet connection we should have so i'm going to pick up the diameter
problem again so it's fine like we will take care of the recordings for today and it's not going to
## [01:00]
be a huge mess so we would be on track don't worry and the last week we only covered uh what exactly
the binary tree and nid tree anyway when you solve problems you would get like it's very easy nothing
much uh yeah i'm good how are you version this is going to be coding it's not going to much i never
uh do a lot of theory i know it's very boring so i always uh like ensure there's a good amount of
coding always uh let me join
## [01:30]
yeah ipad here we don't go too
how to traverse okay we haven't done any nri tree problems um you basically have a list over
there and you basically traverse to that list but it's going to be the same see the tree traversal
algorithms are always the same um uh uh no no disconnection about continue we can do it uh so
## [02:00]
yeah what i'm saying is uh three traversal algorithms what i told you there were four three
traversal algorithms i told you right so it can be categorized into two parts one is the dfs traversal
and one is the bfs traversal bfs traversal means recursion under recursion comes in order pre-order post-order
now these type of traversals work for binary trees and i decrease binary search trees everything when you solve more and more tree
problems you will get accustomed okay second thing is uh level order traversal that is also something you can use to solve problems uh
tree problems or tree traversals and also remember when when we will be going for the graph section
tree is also a form of graph always remember this so all these traversal algorithms will also work
## [02:30]
for graph but in general in general for graphs we usually use the bfs to solve most number of
problems so in trees we generally use the dfs in in graphs type of problems we generally use the bfs
now this is just a sort of patterns that i'm giving not patterns but like after solving so many
problems this is like this is something that i'm turning out of experience okay so you can like
count on that no it's fine it's fine if you weren't able to follow the tree one
lecture there's nothing much covered over there so yeah so that's one thing and the second thing
is uh i am planning to like cover like i know i have uh missed new classes so this week i'm planning
## [03:00]
to have a consecutively four days of classes uh we will class we'll have class on tomorrow wednesday
anyway we have classes and then thursday again i will try to have a class and again i will follow
this for the next week so that you know some of the classes that we have missed two weeks of
classes so that can be covered right so is that fine with you guys also uh let me just put on my charger
just give me one second
yeah so i'm just planning now you know uh to make a few classes for this right i mean uh this week and
## [03:30]
next week because uh friday to sunday i guess you have crypto and webc webc classes right so i don't
have a chance to like take your classes over there and the other option is to give you offline recordings
i'm not sure whether that would be feasible uh but um yeah i think i think this would be a better way
a better approach uh to make up for the few classes let me know if you have anything else in mind i know
it would be hectic but um let me know like uh if you like if you if you feel it would be hectic
then anyway go and come and watch the lectures later on i mean i'm open to suggestions yeah
okay let's do one thing let's take a poll let's take a poll uh what do you guys want
## [04:00]
because see uh i mean for trees uh it is not going to be very hectic because we are going to solve
mostly problems and it's it's trees is not really a topic i mean obviously you have to go and solve
problems but trees is something very easy right so trees is all about solving more and more number
problems it's not that okay i teach you a problem and then you have to go and you know uh like so
up solve it so that you understand like like what i'm trying to say is there's not a lot of things
that you need to absorb while you are solving three problems like you need to solve a variety of
problems but each of these problems is going to be easy there's not much there's not a lot
## [04:30]
of things you need to grasp right so let's say if i was solving dynamic programming for that for
dynamic programming a topic like dynamic programming we have a lot of things to grasp right it would have
been very hard on you to have back-to-back classes right because you also need some time to practice
and get accustomed with the teachings that was done for that particular class but when it comes to
trees this is a very straightforward topic right i mean trees is not that hard so it's more about you
know you can just walk along with me so that trees is easy so that's one of the reason why i
kept uh trees i wanted to keep trees back to back yeah for just so actually i'm right now a software
engineer at google so i have uh been in this industry for five years previously i was uh with amazon for two
## [05:00]
years and salesforce for almost a year and currently i'm working on the google cloud team uh so yeah
okay cool i think now let's start the class uh the questions are anyway gonna come but let me know
yeah dp and drafts are going to be difficult so don't worry we'll have time for that we'll have
time for that but i wanted to cover trees as quickly as possible so that we can get started with dp
as well i i i wanted to make a few classes for that as well so we'll see if it becomes too hectic
what i will suggest is let's do this week let's see at least do till wednesday and if it becomes hectic
then obviously like at the end of the day you guys are going to learn so you guys are at the forefront right if you guys don't want it
we won't have it right uh so yeah if we plan out something right but but let's let's do for this
## [05:30]
week if it becomes very hectic if it becomes something that no i mean you're not able to grasp
or we need some time to practice then we will see but i don't think it's going to be a problem but if
it does then we'll see we'll plan something else but let's let's let's do that let's try this out for
this week uh because i what i wanted to do is like if i'm able to get like get trees off the line then
we can get started with dynamic programming also binary search is an important topic that is there
but yeah we'll see like i want to get start getting to dynamic programming and graphs so that once i get into these
topics you are like you now will start having a holistic understanding of the other topics again
come back and solve that no but you are not very confident that you can do that okay anyway cool
## [06:00]
let's start now let me share the screen okay i think there's an issue with the host i think i need
to make myself post for the ipad otherwise see the screen i need to share only the host okay just give
me one sec um okay nothing should be good yes
okay cool so let's now start the class so in the last class right in the last class what we were doing
## [06:30]
as we were um trying to solve this question uh uh just a second uh which class uh which time which
problem diameter so i will just paste the problem link so we'll go to the problem once again so yeah
let me quickly grab one example okay okay um yeah so let me get this example okay so this is uh going
taken from lead code so you have this sheet okay it's a it's a binary tree okay and you are asked to find
## [07:00]
the diameter of a binary tree now we have already solved the problem where we find the height of
a binary tree and the height of the binary tree is pretty simple it's just that just to give you a
quick revision the height height uh height is if you pass the root right if this is like the root
right where your node contains the value your left pointer and the right pointer right so you already
seen that in the previous class so this height problem would be so if your root is equals to
equals to null then you return zero that means if your root is null then you have no height zero right else
what you will do is you will get the uh left height right so your left height would be root dot left
## [07:30]
plus your right height that is root dot right okay and the maximum of these two maximum
of these two plus one is going to give you the height maximum of these two is going to give you
the height of the three so this is basically what we already saw in the last class i'm not going to
repeat that but it's very very straightforward that the max of the left and the right plus one for
example you want to calculate the height of this tree right what you would do is you will get the
height of this and you will get the height of this what is the height of this height of this is
two right and the height of the right right subtree is one so max of two and one is what two
right so we'll take that means we will take this left subtree right plus one this one plus one is
## [08:00]
because of the root itself so the max the height of the tree is going to be three right so the height
of the tree is going to be three where we consider the maximum uh number of nodes from the root to reach
the leaf node that is the bottom so this is basically what the height means now this question is a bit
difficult because it doesn't doesn't really ask for the height of the tree it asks you for the diameter
of the tree now what do you mean by diameter okay so a diameter is basically if you go by the definition
it's the length of the longest path between any two nodes in the tree right so when it comes to
height when it comes to height it is like it is more or less length of longest path from root
## [08:30]
to any of the leaf node so there is this condition that the height always has to start from the root
and end up and at any of the leaf node right but in case of a diameter in case of a diameter it is just
the length of the longest path length of the longest path between any two nodes doesn't necessarily
mean that the root has to be involved i mean doesn't necessarily mean it has to involve right for
example if you consider this path so this is a diameter this is this is like one this is what this can
be one potential diameter path right so this this right and in this case um uh okay so in this case
the height of the diameter is two right because you are considering two parts like two edges that's
## [09:00]
the number of edges is equal to your diameter length right now let's consider another path where we say
you know this this and this right so here it passes to root right and in this case the diameter is
the maximum the maximum diameter length is going to be three let's consider a few other examples so that
things become more clear so for example you have this tree right i'm not giving any data to this but
yeah okay so in this case this is the tree let's say and for so then you have to find the diameter
of this tree or the maximum diameter of this right i mean it's the same right so one of the possible
solution for this is using this path so this this this this and this in this case you can see that
## [09:30]
if this is the root so this is the root of the tree right so in this case the diameter passes to the
root and what is the length the length is one two three four five can we get a bigger length than this
bigger length than this um not really because if you see another path right let's say we pick a path
where it doesn't pass to the root so then we can pick this this this and maybe this so in this case
it is four four is less than five so this cannot be counted okay now so for this we can understand it
okay that diameter passes to the root the maximum diameter or the diameter right passes to the root
so it is okay now let's take another example like let's twist this example a bit where let's say
## [10:00]
this tree instead of looking like this now we add some additional nodes here we add some additional
nodes here okay so in this case in this case the maximum diameter won't be five it would be more than five
why because now let's take mark this as blue let's consider this one let's consider this path
how many number of nodes you get one two three four five six right so we get six and therefore therefore
let me mark it with blue so you get six for this blue path and therefore six is definitely greater
than five so in this case you will see that this is this is this is my potential answer this is my
potential answer and not this green path this blue path is going to be my answer not the green path
so therefore you can understand that a diameter of a binary tree diameter of a binary tree doesn't
## [10:30]
necessarily have to pass to the root it can be passed by via any two nodes in that tree right unlike height where height
has to pass and not pass but height has to start from the root and end at any of the leaf node for
diameter it can pass to any two nodes in the tree it can be via root it can be via uh any two any other
you know any other root of any not root but any other node in the subtrees for example in this case
it passes to this node right because this is the node which forms of which is basically dividing these
two subtrees that one is this and the other is this right and this this node is definitely not
the root but this node lies in the left subtree of the root so this is the entire part of the left subtree of
## [11:00]
this root so it lies in the left subtree similarly this this node could have also lied in the right subtree of the root as well
right for example if there was some other path let's say there's this there's this and then this
was something like this it was like something like this right in this case the answer would have been
this so if i just want to pick this up and maybe give some yellow path so this would have been the
path right so what is the length of this path so the length of this path is one two one two three
four five six seven so seven is greater than six so therefore this then this path would have been
the answer which lies to the right of this right subtree of them so what i'm trying to say is
that this this this can be this this diameter can pass through any two nodes in the subtree and not
necessarily the root unlike height right because for height we're always calculating the answer keeping
## [11:30]
our root in mind so is the question clear first first important thing is the question clear then we
will see the solution so let's take a quick poll
## [12:00]
okay okay one thing in mind uh what i should have covered is when i talked about the right subtree
and the answer before being a seven right so i meant that this left subtree is not there like what
i'm trying to mean is let's say this is your key right so this is your tree then your answer would
have been said right because the previous if i had shown the previous example which has contained all
the nodes in that case the answer would have been passing through the root right because it would have
taken all these nodes into account and then like the answer would have been something like this
so yeah i mean i should have deleted it so it should have been something like this right and then it came here
and then from here and then maybe something like this this would have been a better answer right but
## [12:30]
for this this part this yellow line on the right to be true uh to your diameter this would have been
something like this right or maybe this entire thing would have been blank this entire thing would
have been blank make sense okay cool and i mean maybe like forget about the test here because i'm
making it up on my own right now on the go but uh like you get the question right that's important
yeah exactly okay exactly blue and yellow can be a part of diameter you mean yeah it can be if the blue one
was there but again see what i'm trying to get at is let's say this is this is your this is your
## [13:00]
node right and you have the left subtree and the right subtree okay so one answer can be
take this as intermediate intermediary node and the diameter one of the potential answer to
this diameter can be this node and there can be some other nodes as well on the top right
so this node this is the left subtree right subtree plus your this intermediary node this can
be one of your potential answer right so now the question is the thing is that if you have
taken down this part like if you have taken down these two parts for example if you have taken down these two parts
then you cannot come back you cannot come back and take all of the things that are there maybe there
are some parts down here you cannot take that because you've already taken down this path now
## [13:30]
right so once you have taken an intermediary node you cannot go upwards or anywhere right so that's
what i'm trying to say okay so don't confuse it yeah thanks for facing the question so i hope things
are clear okay so now let's continue with the solution so how would you solve this type of problem okay
so one thing is for sure that all you need is an intermediary node where you will have the left subtree
and the right subtree right and can i say that forget about so what is the diameter right so the first of all the question is a bit i mean just like height where we say
that find the height of a binary tree but actually when we say find the height of a binary tree or
height of a tree we mean that find the maximum height why maximum height because the length of the
## [14:00]
longest part from the root to the end to the leaf node similarly when i say find the diameter of a
binary tree i say that find the uh find the longest diameter like the maximum length of a path between
any two nodes so it is like when i say diameter just think of the maximum diameter of that particular tree right
now what i'm trying to say is that for every node will have a diameter every i can say that every node will have a diameter how
for example i can consider every node i can consider every node as the intermediary node through which
the diameter the path of the diameter will pass right and i can have a diameter for every node right so
## [14:30]
let's say that this is this is this i can consider the root as an intermediary node i can consider
this as an intermediary node this is an intermediary node and right so for every intermediary node i can
calculate the diameter and the maximum of all those diameters is going to be the diameter of the tree
right this is this is very straightforward right so for example if i pick an example
so i can say okay what is the diameter let me draw this example once again so let me say one two three
four and five cool so now i'm saying okay what is the diameter of one what is the diameter of one
the diameter of one is like not one but yeah i mean i need to say that what is the diameter if i
make one as an intermediary node right which also happens to the root so it is going to be it is going
## [15:00]
to be this path so it is going to be three right there's going to be three now what is the diameter for
two the diameter of two is going to be this path where you would basically take this and this right
so it is going to be it is going to be two right diameter of three where this is the intermediary
node so in this case it is one right because it has no left tree and no left subtree no rights up to
no children so it is going to be one that is that actually not even one it is going to be zero right
it is going to be zero because there are no edges diameter basically considers the path that
means the edges so in this case it is going to be zero it's very straightforward right now let's pick
## [15:30]
up for diameter of four it is also going to be zero diameter of five is also going to be zero because
they have no children so therefore no path at all they cannot be the intermediary node so the maximum
is going to be between three and two so this is three is going to be our answer right so what i'm
trying to get at is if we calculate the diameter of every node or if you take every node as the
intermediary node right and calculate its diameter accordingly and take the maximum of all those
diameters that we calculated then we are going to get the like the maximum answer would be the diameter
of the tree right is this thing clear is this thing clear
don't worry the dsa class from today would be uploaded there was some issue in the last class but
## [16:00]
it's fine you're going to do it don't worry about the external things right now try to focus on
the class itself otherwise you won't like you won't be able to like focus on the class this will also
like be wasted and also i mean you understand my point right so try to focus on the thing that you
have got in hand otherwise it's a general rule of life so otherwise if you start thinking about
what went wrong in the past you can never focus on the future and the present okay 90 says yes cool
so what i'm trying to say is now if this is fine right now how do you calculate the individual
diameters how do you calculate the individual diameters if you look at it it's very simple
it's very simple it is nothing but here so if i say the diameter of a particular node right it is
## [16:30]
going to be your height of root dot left plus your height of root dot right you know that is going
to be a diameter because because what you're trying to get it is if you have stand if you're standing
at this intermediate you know what you're saying give me the height from here for my left subtree give
me the height till here for my right subtree and i will just add it up that's it that is it
right nothing else okay so so uh so yeah if you just now have to write it down so if i now have to
write it down it's very straightforward uh it is going to be that if i want to find a diameter
## [17:00]
where i am passing the root right what i will do is if my root is not okay if my root is null
then i will return zero that is the next case which is fine right now
uh yeah okay now or maybe let's consider it only okay now if if root is not null then what are we
going to do we are going to consider this root node as the intermediate node root okay let's let's not
## [17:30]
call this a root otherwise you would get a bit confused let's call this node only okay in that way
you would understand we are doing this for every node normally what we do is when we pass around a
node we call that we give that naming as root so that is like a naming convention like every node
every node in the tree we call it a root because in recursion in recursion every so basically what
we do is okay so what i'm trying to say is let's say this is this is the root okay oh god let's say
this is the root okay so now we are naming it as root over here that is a tree node right a node
root right then we call for this left subtree right and when we call for this left subtree we
## [18:00]
we pass this node we pass root.left so now for this subtree this root.left is actually the root of
this subtree and that is why we can also name it as root so that's the idea similarly when this
two will call the left subtree of this that is this that will only contain four then four is going to
be the root of that left subtree and that is why for that recursion call we can name that
node as root but anyway i don't want to confuse you too much because a lot of things that you need to
digest right now so let's let's make it simple and let's call this a node so that you can understand
that hey we are we are calling for each node right okay so now if that is if that is not the case
what we're going to do is we're going to find the diameter of this particular node right
so let me break it down the diameter is going to be i need to find the height and height is a separate
## [18:30]
function height is not this function because this function is diameter and height is a separate
function how do you calculate height that i've already shown you in the last class this is exactly the code for
height right so you don't need to worry about okay so height of node dot left and
plus height of node dot right okay let me just
plus height of node dot right fair enough right but hey i need to this is the diameter for this
particular node but i need to calculate the maximum diameter right so what i can do is i can have a global
## [19:00]
variable that is diameter right i can have a global variable that is diameter that is equals to okay
can we want to do the global variables you can also use the global variable or what you can do is
you can uh okay let us make things a bit simpler let us let us take let's not take a global variable
because normally global variables are not good coding conventions so let us do it this so now you have
got a diameter for this particular node okay so now what i'm going to do is i'm going to say okay i'm
going to uh also calculate i'm also going to calculate that give me the diameter give me the diameter
## [19:30]
for my left node so this is going to be my left diameter
this is going to be my left diameter right and i'm going to say give me the diameter give me the diameter
for my left node let me write it down properly so you understand now what does this mean see what i'm
trying to say is that hey let me again draw this probably so let's say this is one two three four
five okay so now when i'm here when i'm here i'm calculating the diameter for one that will pass through
## [20:00]
this so that is why i got the height for this i got the height for this and i calculate height for
this is two this is one so my diameter for one will be three make sense but hey but hey it might
happen it might happen that this is not the answer maybe diameter of two is the answer what if we had
a node like this in that case in that case the answer would have been this the answer would have
been this so it so we also have to keep a track that hey obviously the answer can be my diameter or
or it can be the diameter it can be the diameter that i have seen in my left subtree it can be the
## [20:30]
diameter that i've seen in the left subtree so that is why i'm making a call that okay i have
calculated diameter involving my node as my intermediate node fair enough that i've calculated using the height
function at the same time i also have to account that what is the maximum diameter that you've seen so
far in my left subtree because it might happen that the answer lies in my left subtree it is a it is a
possibility right what is another possibility the other possibility is the answer rise in my right subtree
that is node.right so if i want to have another example for that let me just delete it let me delete
it right delete this part and let us write let's resume let us make our original note so this was an original
## [21:00]
node right now what if it that this would have been something like um okay okay now let's say this this
node was something like this okay and let's say
just trying to give an example where the answer will lie to a left subtree node
okay so now in this case for your one for your one the answer would be like when when you're trying
to when you're trying to pass the root your answer would be this your answer would be this this maybe this
## [21:30]
this is this right so one two three four five five is the answer if you're taking root right but if you're
taking this rule then obviously your answer is going to be bigger this answer is going to be six
answer is going to be six right so therefore in this case your answer and your for left subtree it's
it's just going to be zero right if you just consider the left subtree it is going to be zero because
two is the only known that is present in the left subtree and for that answer is going to be zero
therefore for this particular example for this particular type of tree you can answer i can understand that
the answer lies to the right subtree so that is why that is why this is clear to you now let us write the more
other piece of code so this is clear to you we can now understand we can now safely say that hey what
## [22:00]
are the options for a particular node what are the options to find the diameter one is obviously my
own diameter where i am the intermediary node and what is the answer with keeping me as my intermediary
node that is this is the option one this is the option two where the left diameter is the answer
right the answer lies in my left uh my left subtree right and the other option is the answer lies in
my right subtree and what i would do is what i would do is i would return i would return math dot max or max of
my diameter i mean basically the max of these three variables and that would give me my answer make
sense right i mean these are the three options that are possible right one option is i am the
## [22:30]
intermediary node and the diameter passes through my node right so that is option one second option is
the answer lies in the left in my left subtree like i've already seen a path that lies in my left subtree
again these type of problems you can also call dp on trees like this is also a form of dynamic
programming you will see that but i don't want to call it as a dp problem because then you will start
having a lot of preconceived notions in your head right so i just want to make the problem sound very simple
right and this is a very simple solution okay and this is a type of like a problem like this is not
just about trees but this is all type of problem where which you would face a lot going forward okay
so that is why it is very important to understand this pattern of problem why because there can be
an answer there can be an answer which passes through my node that is the current node which is
## [23:00]
the node this is the right that is that answer right but the global answer can also be the answer
that lies in my left subtree right or it can lie in my right subtree just to just to so that just
you're able to relate to this problem what you can what you can think of is one the diameter passes to me
right or the diameter is passing through a node that lies in my left subtree or the diameter that is passing through the
like the diameter of the tree is passing through a node that is on my right subtree so that is why
i'm getting the diameter for my left subtree getting the diameter from my right subtree and also i'm
calculating the diameter which passes through my node as the intermediate node and getting the max of
all these three nodes and returning the answer that's it cool so is that does this thing make sense
## [23:30]
don't worry about the complexity and all we'll get to that later let's try to figure out whether
i've understood this approach at least mostly would be the question mostly mostly yeah
well i see a lot of people following this so i'm happy 90 percent says things are clear cool so now
these things are clear let us try to find out the time complexity for this solution right so for this
diameter right for this diameter function what is going to be like not time complexity but i would
say this diameter function uh is going to touch on every node at least once for example it is going to
## [24:00]
say okay what is the diameter of this node then it is going to come here then it's going to come here so
every node it is going to call this diameter function so obviously with the number of nodes is n
right we can say that there will be this n factor that will be involved now if we can figure out
that for so this is like this is the number of times this diameter function would be called now
within each of this diameter function what is the time complexity for every diameter function that
let's let's figure out that okay let's figure it out okay so for every diameter function we are
calling this height function and this height function itself has a time complexity of o of n
right so this diameter function is going to be called n times right and for each diameter function is going to
call a height function which is a time which itself has a time complexity of n so n into n which gives
## [24:30]
us a time complexity of o of n square which is a bad solution which is a bad solution because o of n
squared just to solve this is not a good solution so what we need to do is we need to somehow bring
it down to o of n or something better when is probably the better solution for this right
so now in order to bring it down to o n what is the thing what is the thing that you want to do
right what is the thing that you want to do just a simple observation just a simple observation
would help you to solve this problem see what you're doing is when you're at this node right when you're
at this node you are saying that k give me the height give me the height of this you know these
## [25:00]
two sub trees right and then once you're done when you're done getting the height to calculate the
diameter you are now calling a recursive function for this particular node for this particular node right
and this particular node is again going to say that give me the height for this sub tree and this
sub tree right but try to understand this try to understand this when you call this when you call
the this diameter function that is the blue function it already accounted to calculate for the height of
this tree like the height of this node let's take a bigger example so that things will get more clear
## [25:30]
for you so let us say that no let's let's take a bigger example okay so now we have this node right
and now i'm saying okay calculate the height of the left subtree and calculate the height of the right subtree
so when you call when you call this height function this height function is a recursive function so now this
this function this this node what it will do is it will ask you okay to calculate the height
of this let me calculate for the left subtree right subtree is going to go recursively right so we
already know so by that time this height function is called we should already know that the height of
this tree is one the height of this tree is uh sorry zero this is one this two this is three this
information you already know right cool so now now what i'm trying to say is now when all of this is
## [26:00]
done right when all of this is done let me remove this okay now when all of this is done now you're
saying okay now i'm saying calculate the diameter of this left subtree and calculate the diameter of this
right subtree and now when you're calculating the diameter of this left subtree you're saying okay let me
take this as my intermediary node so for this intermediary node again you're calling the height function for this part and this part which is
clearly a waste of time because you've already calculated the height of this left subtree and
right subtree when you were calling when you were when you were calling the height function from
this node so therefore what i'm trying to say is you're doing a lot of repeated calculations you're
doing a lot of repeated calculations and that's where your complexity is increasing so somehow
## [26:30]
somewhere down the line we need to ensure we are not calculating the height or the diameter of the
tree again and again in this case we are calculating the height of the height of the tree height of the
subtree again and again and that is something we need to take care of a kind of an overlapping sub
problem and that's the reason i said that it's a dp on trees problem although i have not
covered or given a specific name to class that's a dp but you know i would tell you one uh very general
thumb rule and there's something you need to follow while you are learning dsr any other topic
there's something i learned so uh i mean it's very intimidating to hear these names like dp graphs and
you know people tell about it and these are hard problems obviously i mean they're not easy but
## [27:00]
sometimes somewhere down the line you have to stop getting intimidated by these names and you just need
to take the problem as a problem that's it that's as simple as that so when you solve this problem you
might feel happy about the fact that you understand the solid dp on trees problem but at the end of the day
if you just concentrate on the problem and not on the names then things will be much easier for you and
you would have more confidence right so don't just get intimidated by the names okay this is this is
like a pretty tough topic and stuff and that is why i refrain from uh saying or attaching tags and
names the topic or the problems after i have solved the problem and you i feel you are comfortable
then maybe i divulge just to give you that pat on the back or make you feel good but that's the rule
i always follow and that has always helped me as well okay anyway so cool so now that you've understood
## [27:30]
this that there's a sort of a thing that we're doing wrong here that we are calculating this height of
the tree again and again let's try to figure out that you know what what can we do what can we do here to
actually uh ease out the stuff right i mean uh what how can we improve this how can we improve this so
that we uh i don't end up calculating the height of the tree again and again right cool so to improve
this to improve this what we can do is when we call this height function when we call this height function
when we call this height function for node.left as well as node.right can we also return the diameter
## [28:00]
along with this like can we create a function instead of this height and diameter function separately
what i'm trying to propose is can i create a combined function that will return me both the height and
diameter so what i'm trying to say is again again let's say this is my node this is my node
i'm very bad at drawing that's my only drawback
yeah so what i'm trying to say is when you are trying to say let's when you're trying to say okay
this is the node previously what you're doing you're saying okay for this node find me the left height
find me the right height and then i find my diameter and then i again call them my left like then i
## [28:30]
again try to find it okay what is the diameter on my left sub 3 and then i find okay what is the maximum
diameter instead of doing that instead of doing that what i'm seeing i will make one function i will
make one recursion call to my left which will give me two things which will give me two things one the
height the height and the max diameter that i've seen so far on my left similarly similarly i will make
one function call that would give me to my right that will give me the height and the max diameter
for my right so now ideally what i'm trying to say is and maybe i can just i can return these two things now
can a function return two things not really but if we can wrap them in a box for example we can make
## [29:00]
a struct or we can make a pair class or we can make a class right simple class in java or struct in c
right and wrap it under the struct or the class right then i can easily return two values right okay so
that is not a big problem so what i'm trying to say is what we want to do is let's say we will have
some class we'll have some pair class that will have these two information height and the max diameter
that we have seen so far right so let's call it max diameter right so every question call instead of
returning an int here it will return this max diameter straight enough right so and i will name
this function height and diameter because it returns with two things right and this will return
## [29:30]
something called appear right and this is like node of node okay so now if my node is equals to null
then i will return simply zero zero because the height is zero the diameter is also zero makes sense
right now what i'm going to say is i will find try to find the height i will call this function height and
diameter like give me these two things for my left subtree give me the height i will make only one
one question give me the height and diameter both both for each of my subjects my right and left okay
and this will give me pure left and this will give me pure right now what do i need to calculate i need
## [30:00]
to calculate two things one is my diameter my own diameter and my height okay so okay so let me calculate
the height first the height my height that is going to be pretty simple that is going to be math dot max
left dot height right dot height okay so this is going to be so if i just consider with this this
example you're getting the height right so okay let us start to calculate my diameter okay let us
directly calculate my diameter it will not make a lot of change so let's call it my time okay
## [30:30]
okay so this is going to be my left dot height right dot height okay and okay so this is going to be my
diameter like diameter where i am the intermediary node right so okay this is one thing and the other
thing is the diameter that i've seen maximum diameter that i've seen so far so it is going to be diameter
that is going to be math dot max the diameter that is my diameter in other words the diameter where i
consider my node as my intermediate intermediate node or the maximum of like basically the maximum of these
## [31:00]
three options one is my diameter other one is the diameter that i maximum diameter that i've seen on my
right left subtree okay and or the maximum diameter that i've seen on my right subtree that's it
so what i'm saying is the diameter that i've seen so far the diameter that i've seen so far is going
to be the maximum of three values what are those three values very straightforward my diameter that
is the diameter that passes to me that i just showed you or my left diameter like the diameter that
lies on the answer that lies on my left subtree or the diameter that lies on my right subtree so for
left subtree and right subtree diameter i've already calculated that that my function has already
## [31:30]
returned here and i just and just using the height using the height also that is returned from these two
functions i calculated my diameter right so therefore i now know the diameter and also i need to return
the height as well because my height i also need to return because that would be used by the function
that called this recursion state for example let's say this function for example let's say this note
right it will return you the diameter that it has seen so far but it also needs to return the height
because the height this height the height of this which is true is is going to be utilized by this
node so that it can calculate its own diameter according to this line right so therefore it also
need to return the height so what is going to be my height my height is going to be it's
fairly straightforward math dot max left dot height i mean you can also write like this diap plus one
## [32:00]
my diabetes my diameter plus one because it's basically math dot max left dot height plus one
right six n's now we will return new pair the diameter that i've seen so far and my height
that's it so now you can see that when you do such a thing your time complexity reduces from
o of n squared to n because now this height and diameter is going to be called for every node and
for every node you are doing constant work like you are just have you are just calling from
you're just calling the max function which are constant right you're not calling a separate
height function you are calling this own function and this recursive function and you're not calling
## [32:30]
any extra functions that is like start scrolling off a new function and a time complicity from its own
so for each of this function for each of this node the time complicity is o of one so therefore
this is going to be called n times for n nodes so it is going to be o of n into one that is o of n
so just by returning both the height and diameter and calculating it at one go instead of
calculating the height separately in a separate row and calculating the diameter in a separate row
we have reduced the time complicity from one square to one so this is going to be your code
this is going to be a code the other way of doing it would be if you don't want if you're not very happy with the idea of
where you can use a global variable diameter and you can just keep on returning the height right
and instead of returning the diameter you can like calculate the diameter here and then you can update
## [33:00]
the global variable diameter right and use that global variable diameter as the answer and you don't
need to return diameter here you can just return the height that's the other way of doing it but
this is like a more clean solution which i prefer because you don't global variables are not
always very good to use right yeah so space complexity is this this is going to be constant right
because you don't take any extra space for this it's not any auxiliary space to solve this problem
right if you don't consider the recursion stack because anyway i don't think that's
considered when you start p problems okay see calls tree is generally involved recursion stack so
generally we don't consider that when we say time context space context okay so let's take a quick poll
## [33:30]
so this problem is fairly straightforward like you can just code it out you can just take a
screenshot of this and code this out i don't want to waste time just coding this out okay this is the exact
code which you need to write diameter would be sum instead of max as in
no how can it be sum because okay uh yeah yeah right uh this is my mistake thanks for pointing this
out i just uh yeah so your diameter is going to be yeah thanks for pointing this out uh this was
## [34:00]
this is going to be your left dot height plus right dot because you're calculating the diameter right
and diameter is always going to be left height plus right height that is going to be my diameter and
then you're calculating the maximum of your current diameter left subtree diameter right subtree diameter
and at the end you also have to return your height because that is going to be important so
your height is going to be in that case okay in the height in that case the height is going to be
then it's going to be max of mac dot max uh left dot height right dot height plus one yeah sorry about
## [34:30]
that that was just missed that thing here cool make sense now let me run a poll because you might have
got confused with this because i told you when i was explaining i was explaining maybe uh like yeah the code
and explanation might not have missing but now i guess things appear
fear is something where you're encapsulating your height and diameter that's it that's it it's a
class that you are it's a class or a struct that you're creating on your own it's like custom
it's nothing inbuilt right also try to if you want you can if you want to don't if you don't want
to use this pair class what you can do is you can return just you can return just an int but you
## [35:00]
would keep on returning the height right and you won't return the diameter and you can keep a global
variable and keep on updating the diameter for that double variable right any questions
yeah i've already updated that right
there's only one function right height and diameter
okay
## [35:30]
second approach okay see second approach what i'm trying to say is
let me write down the code quickly so let's see you will have a global variable that is going to be
zero this this second approach is going to be easier code to write because you would write less
code but this is this this code will probably impress our interviewer a bit right because it's going
to be a more cleaner version of the code because global variables you shouldn't take like that
global variables are kind of risky in a real world environment in a production environment but let me also write this
score as well so that you know things become a bit easier so here let's see you have to find the
diameter right and you will have a node node now what you will do is you will say okay uh if node
## [36:00]
is equals to null and this is a global variable by the way okay global value you already understand
so if node is equals to null we return zero that means we return the height in this end we don't see
height you're not running the diameter okay now what i'm trying to say is okay get me the diameter
actually it's not the diameter i mean it's in name only diameter but actually it's it's returning the height
so node dot left and node dot right
okay and it will give you the left height and it will give you the right height but at the same time
when this function is called so now what this function is doing is it's returning to the left
time fine it's returning to the left type for the left sub tree but also also it is calculating the
## [36:30]
diameter like the maximum diameter of the left sub tree and updating that answer over in this global
variable that's what it is similarly when you're going to call for the node dot right for your right
sub tree what it's going to do is it's going to update your answer that it finds the maximum answer that it
finds the right sub tree and updates this in the global variable instead of returning it right
and it gives you the but it returns you back the height returns it just gives you back the height
right and the diameter doesn't returns it it just updates this global variable right so that's
what we exactly want to do so there are two things one is at the end we are going to return
the height so what we'll do is my dot max left height right height plus one so we have returned
## [37:00]
the height straight and simple right now we're going to return we are going to update the diameter
so this is the this is what we are going to update so dia is the global variable is equals to
mat dot max dia comma just my own time just my own time that's it here we don't need to consider the
three options because when i call the left and when i call the right they have already updated my
global variable when i call the left subtree it has already calculated the answer here when i for
its left subtree similarly for the right subtree that because the function has already updated my
answer the global variable all i need to do here is just to update this global variable for my
diameter for my own time and that is going to be lh uh plus rh my left height plus my right height
## [37:30]
that's it so the code is now fairly simple this code is fairly simple right i think this code
you would understand but yeah i mean i wanted to avoid the global variable thing but yeah i mean
this code also works does it make more sense now normally global variables are easier to understand
and easier to write but normally it's not a good coding practice and also i wanted to show you this as
well i also wanted to show you this logic because i wanted to introduce you a bit to dp entries right
so that you can understand if i've shown this approach you wouldn't have been able to figure out
that okay we are returning two things and how we are working right so yeah anyway let's lie let's take a last
## [38:00]
poll that just things are fine and if 80 people are fine then we will move ahead
so yeah i showed you two approaches fair enough we'll move to the next question
cool 80 person says okay cool now let's move on to the next question let me see what is the next
## [38:30]
question that i've put so this is an important question like please solve this question guys uh
i have already someone has already placed a link to the question right so yeah i don't need to cool
now move next problem there's also very very important problem i was asked this question in amazon and i was
interviewing so this question is basically you call the boundary traversal of a binary
very important very important question not an easy question as well this is like a complex question
## [39:00]
but yeah i mean when you understand it it would be easy right so let's take a couple of examples right
let's take a couple of examples i will also paste the question link in chat so that you can go to the
problem as well so let us try to first visualize by taking some examples and then we'll lead to the problem
so let's take one example two three okay let's take a good example i saw this in one of the youtube
videos they had a good example in place so let's take that only things about right so one two three
four five and six okay and then seven eight
nine ten eleven so now what it is saying is and also maybe let's so what it is saying is they were
## [39:30]
given a binary tree and all you need to do is you've got to print the boundaries so what are the
boundaries of the binary tree what are the boundaries of the binary the boundaries of these binary trees
are obviously the root is always going to be my boundary right like consider the nodes that are
just on the boundary if you just try to relate it right it's very relatable so obviously one is
going to be like the root is always going to be a boundary then two is a boundary right two is a
boundary node yes it's a boundary node right now is three a boundary node yes three is a boundary
node because it's at the boundary if you just try to so try to look try to look at the node
try to have four views of the three basically that's what i'm saying try to have a left view
## [40:00]
like if you look at this note from the left yes three is a boundary right now if you look at the
node if you look at the three from the bottom right from the bottom like this just try to look at
the three on the bottom then you see five six ten eleven these all these three modes are boundary
these are the boundary nodes right then you try to have a right view of the three where you're just
consider looking at looking at the three from the right okay so then in that case you will see
eleven nine eight seven all these are boundaries right and then if you try to look at the top
then you will see that one is about the root is always going to be a boundary so that is why
one right two three is a boundary node four is also a boundary node then five is also a boundary node
six is also boundary because they're now looking at the leaf nodes relief nodes from the bottom so they're
all boundary nodes right then this one is nine so nine is a boundary node eight is a boundary node
## [40:30]
and seven is a boundary right so now if i just have to simplify it the way you have to print this
boundary nodes is you will first print the root then the left like the left boundary nodes
then you would like have a bottom view and when i say bottom view will basically print the leaves
because you can understand that all the leaf nodes are going to be boundary nodes and then you will
print all the right boundary nodes but remember when you're printing the left boundary nodes it will be
from top to down that means you're printing two first and three first four and five but when you're
printing the right boundary nodes it will be from bottom up like it will be in reverse order that
means you're printing nine first and eight first and then seven right so let us take another example
## [41:00]
but this is the same example but let's say you have another variable that is eleven or let's say
twelve okay so in this case s12 boundary node yes 12 is also boundary node because 12 is a leaf node
so if you look at the node if you look at the if you look at the bottom look at the bottom view of the tree
you will see that one two three four one two three four five these are all boundary nodes because if you look at the left
then these all comes under boundary node then you start start looking at the bottom view so under
bottom view comes five but five you already included so five six then 12 comes because 12 is a boundary
right under 12 there is nothing right so basically understand this all the leaf nodes are going to
## [41:30]
be boundaries right all the leaf nodes which has no children are always going to be boundaries right
that's an easier way to remember it so five six then we'll have a 12 here and then 10 11 right and
then we'll look at the right view of the tree so right view is 11 so 11 we've already covered here
so we have nine eight seven also one will be right from the right view but one we've already covered in the left part
so therefore one is going to be like we are not going to do one so you can think in this perspective
that we're going to take a live view of the tree and print it right then we are going to print all
the leaf nodes right and then we are going to take a right view of the tree and that's it now when
doing so then you calculate the leaf nodes when you calculate the left when you try to print all the
## [42:00]
left notes right or get a left view of the three and all the left notes it might happen that you
can end up printing five which is a leaf node so now when i'm saying print all the leaf nodes you can
again end up repeating five so for somehow we have to check that you don't end up printing any duplicate nodes
right so therefore a good way of doing this is good way of doing this is print all the left nodes
excluding the leaf nodes print all the left nodes in excluding the leaf nodes then print all the
leaf nodes and then print all the right nodes but again when you're considering right you might have
a possibility of printing the leaf nodes again right so therefore print all the right nodes excluding the
leaf nodes and the other thing that you need to consider is other thing you need to consider
algorithm is when you're printing the left nodes it would be from top to bottom right leaf nodes from
## [42:30]
left to right that anyway would manage but for right nodes remember that it is going to be from a
bottom approach that the rows at the bottom are gonna come up so that's the way you're gonna print it
right now if you go to the question i will give you one minute to go to the question it says that the boundary
of a binary tree is the concatenation of the root the left boundary that leaves order from left to right
and the reverse order of the right boundary that's exactly what i said the left boundary is the set
of the nodes defined by the following the root node is left child in the left boundary if the root
does not have a left child in the left boundary so clearly this problem definition is defined very
well right so you can just need to follow this definition the saying the root nodes left child in the
right boundary right so consider this node does it has a left node no right so therefore this right
## [43:00]
node is going to be slightly if it had a left node then this would have been its boundary that's what it is
right similarly in the node uh okay so uh yeah that's that's it similarly for the right node as well
so for the right node if it's right if it's right as a children then this would be considered as a
boundary but since this right children is not there therefore we will go left and take this about
right so this is what exactly you say cool um so now go to the problem go to the problem and try to
figure out uh and then you see the code yes this is easy to understand but this is not very easy to
code it out because there's always there's always a chance that you end up missing cases
just meanwhile let me quickly take a quick one and figure out that you have understood the question
## [43:30]
this is an important question by the way and this we are directly going to code indeed code because
okay 66 percent say the number is a bit low so this goes to the problem
i will just share it here and i think let's change the code now
let me stop my ipad
so go to the problem it's also on the screen now try to go to the problem
## [44:00]
any doubts you can ask
## [44:30]
go to the lead code please because i'm going to solve from here only so
it will have you can go to any geeks office or anything
go to the decode one guys so that we are in sync
because the questions are the same platform it doesn't matter
oh okay okay cool so you can go to the
geeks office okay anyway i can solve it on
can i solve it in the service i don't find a way to solve it
## [45:00]
i don't think you can solve this question you have a compiler for that anyway we'll solve it in
decode only that's fine i'm not getting that compiler it's fine fine i mean you go to the
question from geeks office it's going to be the same and then you can see the solution here i mean
when i'm going to put it out there it's going to be same like this is going to be the same
cool all good you are able to understand the problem or should you should you need more time
## [45:30]
let me take a quick poll to understand
this is a this shouldn't have been a premium problem i don't know why yeah
so you see it's asked in amazon i mean i was i probably asked this question amazon i think first
time when i interviewed oh not this one as i said next i was asked another question which i'm going
to solve next so yeah but yeah this is also asked in amazon these three problems are very important
especially for companies like amazon and microsoft google won't ask you okay by the way i'm not
going to talk about google uh i'm not supposed to but yeah uh for at least amazon and microsoft uh
## [46:00]
the trees problem are the few especially these views all the things that is why we are going
to solve a lot of problems which include getting views of the tree i mean this is the boundary
traversal this is the boundary view then you're going to go for the vertical view right then you're
going to go for the top view then you have left view right view bottom view a lot of views you can
have right but i'm going to solve the important ones and give the least important ones doesn't work
cool makes sense so let's figure this out as i already told you there's nothing to the solution
the solution is pretty straightforward it's just that you have to code it out in a very
keeping a lot of things in mind otherwise you would end up getting a wrong that's it there's no
algorithm to this to be very honest but still it's a bit of a tricky issue it's a bit of a tricky
problem because then coding there are a lot of cases right so the algorithm is pretty straightforward
## [46:30]
so print d left nodes right print the left boundary nodes print excluding the leaves excluding the
leaves in a top-down manner okay print the next print all the leaf nodes okay and the third is
print the right nodes excluding the leaves obviously because i've already printed the leaf nodes in a
bottom-up manner so when i'm saying in a bottom-up manner you can understand that you need some sort of
recursion because now you want to do some sort of and you're when i'm saying you want you want to
## [47:00]
print the leaves in a top-down manner we can iteratively do that right it's going to be simple
it's going to be iterative right because we are going to start from the root then we are going
to go one level down all the way till it is not right but when you when i'm saying bottom of
manner that means the leaf node needs to be printed first like they're not the leaf node but the
bottom most node needs to be printed first then you can understand a stack concept comes into the
picture where the lasting first round concept will come then that is that is where recursion is going to help us right
this is a basic funder now let us try to code this out and we'll figure out uh the things uh it's going
to be straightforward um this is it getting a poll okay cool let's see that later okay cool so let
## [47:30]
us try to print this now so first let's try to print all the uh print out left notes let's do that
here and that is going to be an iterative approach because it is going to be a top-down approach right
so we need an analyst to store an answer because this returns an analyst so list of integer or answer is
equal okay cool now what i'm going to do is we're going to add a root straight away to our answer
straight forward okay now once you're done so we're going to add the root dot value
## [48:00]
once i've added the root to our answer we are going to traverse to the end of the nodes and include
all the left nodes all the left boundary nodes so let me take a node three node node is equals to
root dot left and what i'm going to do is i'm going to traverse the root is not null right
and sorry not to no till my node is not null and and not and they are not a leaf node so node dot left
not equals to null and node dot right not equals to null so that if they're not equals to null right
## [48:30]
so node dot left is equals to null and node dot right is equals to equals to null that means they're
a leaf node so what i want i don't want a leaf node so if it's a leaf node because leaf node is
something i'm going to print in my second scenario here i'm just doing the first scenario that is
print the left node so that is the reason i'm saying print all the nodes to my left print all the nodes
in my left boundary in a bottom up manner in a top down manner and that is why i'm using an iterative
approach and i'm saying exclude all the leaf nodes so what i'm saying continue this approach till my
node is null that means my node has reached the end and they are not a leaf node so now what i'm going
## [49:00]
to do is i'm going to say just add the node dot val keep on adding node dot val to my answer okay
and uh then what i'm going to do is i'm going to say okay if node dot left if node dot left is equal
to personal now trump is what did you say if the root does not have a left child and the node is empty
the node in the left boundary and as a left child and the left child is in the left boundary okay okay
if a node is in the left boundary if a node is in the left boundary as no left child but as the right
child in the right child is the left boundary right so in this case you see if the three wouldn't have
## [49:30]
been there then four would have been the answer that's what it is saying right or let's take a look at this
so it's saying that two right for two if four was not there so two is in the left of one so let's say
four is not there so ideally we should only traverse to the left so we'll only keep on traversing as
left as possible but what if there's no left node but it has a right node in that case the right node
is going to be considered is going to be considered as the next node that's what it is saying so four
was not there in that case it would have been one two five seven right so we're going to go as
left as possible but what happens if the left is not there right then we are going to go right
else it is business as usual it is going to be node equals two node dot left we're going to go as left
as possible and keep on printing the nodes but if the left is not there because we're going to print the left
## [50:00]
nodes then we're going to go that's it okay so now once you're done with this once you're done with
this we are done with this first part print all the left nodes excluding the leaves in a top down map
okay now what we're going to do is we're going to print the leaf these nodes for my root dot left
and also you're going to print the leaf nodes for my root dot right make sure that you don't print the
leaf nodes for root that way you're going to land up in trouble and that is why you're calling the print
least function twice for left nodes and right nodes right otherwise you would end up so what if there's only one
note that is root right it is only one node that is root in that case in that case you're going to land
## [50:30]
up in trouble if you just call print leaves root right so so i mean be very careful of this of this
code that's what i'm saying again like you cannot do a lot you can obviously can dial in your own way
but make sure that it is tested it is like tested properly for example you might ask ask me that hey
why are you printing leaves for my left and right software you can just instead you can just do like
this right print leaves root this will give a wrong answer if you if you exclude this and write this
this will give you a wrong answer that's what i'm trying to say because it would end up printing
duplicate nodes okay cool so this is the function that we will write soon and once you're done
## [51:00]
with this once you're done with this you also need to pass this answer because we need to
fill up this answer that's what we want to return at the end and once it is done then we
have to print the right nodes excluding the leaves in a bottom-up manner and this for that
we are going to use recursion right so we will say print write nodes and we're going to pass the
root this time we can pass root because we're going to print the right nodes
right uh root dot right and or answer and at the end we're going to return that's it okay so this
is going to be our two here's going to be a two where we print the leaf nodes and this is going to
be our three where we print the right ones in a bottom of fashion that is why we're going to use
## [51:30]
recursion so let us quickly write the third function to print the right nodes this would be easier to
write because we would be able to you know because this would be very simple to this it's just that
instead of being an iterative way we are going to leverage recursion because recursion is going to
print exactly this in a bottom-up fashion so private void uh print right nodes
c node right and the list of integer answer so first of course we're going to calculate we're
going to take care of few h cases so if my right sorry not right i mean node let's call this a node
## [52:00]
so my node is equals equals null and you can also call this a root right because this is going to be
the root of the subfee that it is going to call so my root is equals equals null then i can return
right so if my root is equals equals null then i don't need to do anything so i can just return okay
so just return also if it's a leaf node that i can also return because i'm going to exclude the leaves
right so if my root.left is equals equals null and my root.right is equals equals null that means
## [52:30]
it's a leaf node so we can return okay now what else now what we're going to do is we're going to say okay
if mine same logic same logic as we are falling here the only difference is here we're going to
go as right as possible but what if since the right subtree the node.right is not there
in that case according to the definition we are going to do we're going to go left
because it's the right subtree so we are going to supposed to go right as right as possible what
if the right is not there then we are going to go left but otherwise it's going to business as
usual and it's going we're always going to go node equals to node.right right fair enough now
## [53:00]
okay uh actually no sorry yeah since this is not an iterative function so we are calling the
recursive function so we have to call this function instead of instead of doing like this we'll basically
call this function and we'll just pass this okay and we're also going to pass the answer
the variable now once we are done with this since it's in a bottom of a and we are leveraging
recursion here here we are adding the answer first and then we will like traversing here it's a bottom
of fashion so first we have to call the bottom like the bottom nodes get the answer add it to our
answer and then we will add our current node answer in this way we will get this in reverse order so answer that
at the current node that is node dot right so first we are calculating we are just excluding the null and
## [53:30]
the leaf nodes then we are trying to go to the bottom nodes by calling this function and then we
are adding the own node right so in this way the bottom of the reverse order is being kept okay now we
are done with one and three all we need to write right is print the leaf so this is going to be fairly
straightforward so private this integer okay um very wide wide list of integer oh sorry this void uh
print right okay so print leaves print leaves you know the root and your list of integer answer
## [54:00]
this is going to be straightforward so there's nothing going to this one not going to be much here
so all you need to do is if you're if it's a null if your node is a root is null uh okay
one mistake let's make me do let's make it true okay node node and node okay so let's make it node
you can also make it two dozen okay so take a note so so if your node is null then obviously you're
going to return and here you're only going to do this thing that if you're if it's a leaf node if
## [54:30]
it's a leaf node then only you're going to print if your node.left is equals equals null and your node.right
because it's a leaf node then only you're going to print so what you would do is you would add
answer.add your node.val and you will just return that's it you don't need to do anything else because
it's a leaf node and you just add the only for the answer else what you will do is you will do a
print leaves you will do a print leaves um for your left first because it's because it says that
you have to print the leaf nodes uh from left to right so therefore it will be left first and then
## [55:00]
it would be right first that's it that's the code okay so yes also we need to pass the answer so
cool uh okay i think you're done so let's now go ahead and run it and there might be few errors
because it's not an easy code to write it will be great if we can get it done in the first row
oh okay great okay we installed it in the first row so yeah any doubts any doubts you can understand
right this is a lot of things that i have to keep in mind to code this out algorithm is fairly
straightforward but to code this out it is not as straightforward so it's the practice is very
## [55:30]
important for this type problems any doubts i will please support in chat but let's run a quick poll
i'm very sure you can like do it in other a lot of other ways as well but uh this is what i generally
do because i find it very straightforward like you break down the problems in three parts where you're
like print the left notes excluding the leaves in a top down manner so when you are saying top down
manner you can do it iteratively and you can just have a simple check to exclude the leaves next
is you print the leaf notes okay forget about it let's write this you print the right notes excluding the
leaves same logic but you just do it in a bottom-up manner so that you use recursion and then the
remaining part is by printing the leaf nodes which is pretty straightforward like which is just
## [56:00]
printing the defense by calling this much that's it so if you just break down the problem that is
simple but one of the things that you need to probably remember is when you're calling the leaf
printing the leaf function you don't call the leaf function for just the root itself you just break
it down and you call the root dot you call it for the left subject separately and you call it for the right
subject this is something you need to remember otherwise you would run into errors right that's one thing
let's let the code speed set forward so code right so let me code step down
## [56:30]
didn't go didn't come okay let me paste this in id one
what is the issue here
okay let me uh paste it out to my colleague he will paste it out okay
## [57:00]
you will get the code in your discord
you'll code the code in your discord and wait i've already given it out to the team so they would
paste the code in discord but yeah there is another understanding any doubts to this problem
all clear just two questions while printing leftmost what can be the case when note can become
null first like it's like first condition of while loop might not be required can we try submitting
without that the first condition of the while loop can you please explain why not to call what is
the first question let me try to understand this when the note can become null it's like the
first condition of while loop might not be required what is the first condition you mean
that this is not required i mean if you're not checking for no not equals now how would you
## [57:30]
figure out that okay so you're saying that since you're stopping at the leaf node you're never
going to reach a null node right but what if you consider a tree where you are where you have the root right and then you have no left subtree at all you have no left subtree at all
no left subtree at all you have no left subtree at all so now you do root dot left from here and suddenly
your node is null and what you're doing is you're doing null dot left and null dot right and you get
into an exception so that is why this check is important right uh what is the other question you
had uh can you please explain why not to call print dial okay so if you do that just try it on your
own i just try it on your own but what will happen now i'm just giving a brief idea you will end up
## [58:00]
printing duplicate notes now try this on your own like why it will help you explain the need for printing leaves i
mean you need to print the leaves right because leaves form the boundary if you see the tree from
a bottom view perspective leaves all the leaves nodes leaf nodes form a boundary from the boundary
notes of the tree that is why you need to print them just try to see the tree from different angles
right to have a left view like a right you try to have a bottom you try to have a like an upper view
you would understand now there are specific questions we are just asked to print the bottom view
just uh the top not a top but the right view the left view you'll also see questions like that as well
we'll solve that probably tomorrow but you'll see that cool any more questions
## [58:30]
i'm not sure what your name is sk98 something but yeah was i able to clear it out
how to join your discord the team will help you out like i'm sure you're already in the discord
right otherwise how you're getting into the classes
cool we'll check i don't have any specific count in mind but we're going to cover all the important
buttons uh okay so let's see
## [59:00]
you
okay uh let's solve another more question and i think that would give you some more insights
## [59:30]
so let us solve this question
i want to solve another the other question that was asked to me in amazon but today i don't think
we have 25 minutes of time so it would be a bit too much for you guys to figure out things
so we will solve that in the tomorrow's class okay tomorrow we will also have the class from 8 30
um 8 only possible so we'll try to have the class from 8 30. okay okay cool uh so yeah let's solve this
the recording will be uploaded soon okay so this question is pretty straightforward you're
## [60:00]
saying that you're given a root you're standing on the right side of it so all you need to do is
return the value of the nodes you can see in order from top to bottom right so i mean there are two
ways to solve this one is using a dfs approach so the dfs approach uh i have already given you
right i mean you can think of like this is what we use right i mean we use the dfs approach to solve
the boundary towers and there you also solved uh like there was one part where you are printing the
right view of the tree right i mean the last section that we saw in the last function that you
were calling so here it is only asking you to find the right side like the right side view just
## [60:30]
print the right side view from top to bottom and it is not asking you to print bottom up it is just
asking you to print in a top top to bottom way right so when it is asking you to find a top to
bottom way right uh you can use an iterative approach to solve this um you can also use a bfs or a level
or a traversal version to solve this as well just read to the problem once just read to the problem
and try to figure out just read to the problem and try to think what can you do about this
## [61:00]
okay so one thing that you have to understand there's nothing much of the problem but one
thing you have to understand here it is asking you to print from top to bottom in the previous problem
in the previous problem we were printing bottom up for the right view right and that is why you
are using a dfs or a recursion recursive approach but here your recursive approach or dfs won't work
because we are not printing it in bottom up we are printing it in top to bottom fashion right you're
printing it in top to bottom fashion so therefore we definitely have to use a we can use a bfs or yeah i mean i mean
## [61:30]
bfs is definitely a nice way to go that is a level of traversal which i showed using q so that is
something you can definitely use right so in this case you see one three and four these are the nodes
that is going to give you the answer right now you might have a you might think that
this is going to be pretty straightforward where we can do something like this
three node root like the first solution i'm very sure is going to come to your mind is three node
node is equals to let's let's first we'll take a linear list just a integer
## [62:00]
i'm just going to quickly show the this solution this is not going to be a solution because it's most
likely it's going to fail but i'm going to show you that why this is i'm very sure this is the solution
that comes to your mind first answer dot root dot val right and then what you're going to do
probably is going to say key let's have a three node node is equals to root not right because you're going to go
right because this is the node because you need all the right nodes right right views if your node dot
left the node dot right is equals equals to null so first you're going to add this to your answer
## [62:30]
answer dot add node dot val and then and then you're like if node dot write is equals to null then print
fine go left right as business as usual you go to its right okay and then you've done the answer
how many of you have already thought of the solution or maybe you skip this you don't need this just make
node as root okay no you can't make node as root right because then it will pin duplicate nodes cool
yeah how many of you have already thought of this edition let's take a quick poll how many of you
already thought of the solution or this is the first edition that came to your mind
## [63:00]
a lot of you thought this reason right yeah so all of these solutions i mean i know like this is the
first solution that will come to your mind and that is why i told you and 80 percent 85 percent says
you thought of this solution but it's going to give you a wrong answer it's going to give you a wrong
answer i can just run it and show it to you it's definitely going to give you a wrong answer i don't
know why this runtime error is coming okay that that is coming because if you have to do something
like this if it is equals equals to null then we just return the answer that's it this is like an
## [63:30]
h case that's fine that's not a big thing but even after doing this you have to run it one error i'm
very sure you see if it passes the sample case it does pass the sample test cases when you're going
to click on submit it gives you a wrong answer right why does it give you a wrong answer imagine
a problem imagine a problem where your left subtree is non-existent you have one three and four two
and five is not there so what is happening is what is happening is sorry sorry imagine a subtree imagine
a tree where your right subtree is non-existent so you have one two and five but you don't have the three and
four in this case what it will do it will print one and then it is going to go right and it is
singular seeking node is not null so it was done it just just print one and it won't print two and five
## [64:00]
right that is one case also consider this case also consider this case and that is why i showed you
this wrong approach let's say that you have two three you have the right you have a node in the
right subtree but after that you have something at the left of four that is two and that's that's
the tree that's the tree right that's the tree so in this case what your code will do is you print
one it will go right it will be in three and then it is nowhere to go so it will just print one and
three right but what is going to be the answer the answer is going to be one three and four
the answer is going to be one three and four because when you come down to this level that is the second
level therefore is the right most note right which lies in the left subtree which lies in the left
## [64:30]
subtree but you didn't go in the left subtree at all like from here you came to the right subtree
hoping to find a node in the right subtree but whatever there is no in the right subtree and in
that particular level in that particular level you have a node that lies in the left right it's in
the left subtree so that is why that is why this code is not going to run so now do you understand
you do understand why this code is not going to run it's very important to understand this
do you understand why this code not run right because in some levels that might happen that the
node will the rightmost node is lies in the left subtree which you didn't even consider so that is why
all you need to do is you cannot think of this problem in this way because it's going to give
## [65:00]
you a wrong answer all you got to do is you got to think of this problem in a level-wise fashion
so whenever it comes to left view so see the homework for this would be finding the left side view
printing the left side view of the tree that is something i'm going to teach you i'm teaching the
right side view that side you can easily figure out right so what i'm saying is when you when you think
about a left side view or a right side view you got to draw horizontal lines like this this is like
this this is like this then like this and you draw horizontal lines like this you figure out like
drawing the lines based on the level right so for one you have a level for two three of a level then
for four you have a level right and for each of the levels for each of the levels all you got to do
is you got to print the rightmost node so for each of the levels you got to print the rightmost node
## [65:30]
so now the problem is simplified there's nothing to it simply you have to do a level order traverser
using cues which i showed in the last class using bfs using cues right and just print the last note
that's it just print the last note so if i quickly code it out this is nothing there's nothing left in this
problem where simply all i need to do is i will take a you know a q uh let me remove this
okay and all i need to do is i will take a q integer not integer if you have three you have three node
## [66:00]
because new link list
and then what i'm going to do is i'm going to add uh so it's not true not equals to null and i'm going to add
q dot and root dot root right
okay so while my q is not empty just by performing a level of traversal that's it i'm going to get a
size first size equals to q dot size while size minus minus is written zero that means i'm traversing
## [66:30]
level wise as i showed in the last class right i'm going to take a node three node one by one
q what you know n d equals to q dot pole right okay let me take the let me define the node here you
will understand why i'm doing this let me take the node uh-huh sorry let me drop the node here
this equals to null let me define it as null and let me update it here right you will understand why
am i doing this soon so you have the size you have the end because q dot now i will check if nd
dot left not equals to null add it to the queue similarly if nd dot right not equals to null add
## [67:00]
it to the queue for the next level right now what i'm going to do is once i'm done with this particular
level i'm going to print the last right i'm going to print the last node so what is going to be the
last node of that particular the previous level of this value of nd right because for this particular
level for this particular level whatever is the last seen value of nd the last updated value of the nd
that is going to be my rightmost node right that is why i define the stream not here but here and
whatever is the last submitted value for that particular level that is going to be my rightmost
node right so we'll just add answer dot add nd that's it that's it right and i'm going to
## [67:30]
return the answer uh yeah not nd nd dot well so we'll quickly print it see if it runs it passes
submit it yes yes i accept it right so i'll just quickly paste the code meanwhile you can ask me
yeah it is an easy problem but again i know a lot of people would mess up things
by following the approach that i just showed you which is the wrong approach i'm very sure
a lot of people would do that so here you can understand so a key takeaway for this is whenever
you are asked to find the left view or the right view of a tree so when it comes to left view it is
## [68:00]
going to be easy here i printed the last node there you're going to take the first one of that level
that's it so whenever it's a left viewer right you always do a bfs level order traversal
when it comes to a boundary traversal always do a dfs traversal or post order traversal or pre order traversal
right uh whenever it comes to a vertical traversal or a vertical view right that is something you
are going to see in the next class that is also going to be yes that is also going to be us
but we are not covered vertical view we're going to cover that in the next class that's also an
important problem we'll cover the next class and the next class i think we also want to start my
research yeah cool so all good i'm going to take a final poll i've tasted the poll in chats
## [68:30]
uh we have learned a lot of important questions guys and i hope things are not dfs bfs i've already
covered in the next class sorry i've already covered in the previous class i'm going to cover it in more
detail when we read about drafts because dfs and dfs is not a very not really a topic which is to be
explained in trees i've just given you a bit of an introduction so that you can understand how it works so that it helps you
while you're solving graphs it's not a it's not a alien view but we want to like yeah uh 8 30
it's going to be the time q.pol removes the top element from the queue
i don't have any specific question in mind right i mean question number in mind but you shouldn't
## [69:00]
bother about the question number you should think you should understand uh that all the question is
all the things are covered
cool okay then guys i will see you tomorrow at 8 30 p.m uh with uh we'll continue trees uh i'm trying
to keep less theory and try to solve make you solve as many problems as cancer today we solve three
important problems today we're also going to solve more problems no no trees are not done trees are
left right we have any search trees and a couple of other things as well so trees are left there's
a good amount of things that we need to increase yeah i've already pasted a question uh link oh sorry
question sorry the solution uh to my team so they would paste it out on my via on discord right so yeah that's it guys
## [69:30]
thank you so much for joining we'll see you tomorrow at 8 30 p.m thank you so much i hope you are able
to understand things so we'll see you in the next lesson thank you
