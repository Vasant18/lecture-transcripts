# DSA 26 | Trees 3

## [00:00]
of all nodes that have a distance k from the target node okay so this problem is going to be
very very important because this problem uh we are going to learn a couple of new concepts from
this problem okay and these are the concepts uh we are uh like going to utilize when we solve
graphs as well so this problem that is why i have hand-picked this problem and this problem is going
to be very very important so pay attention as we solve it cool so this problem says that you're
given the root a root node a target node so in this case the root node is three the target node
is five and given the value of k which in this case is two okay now you are being asked that
print all the nodes that lies at a distance k from this target node that is five so what i'm
## [00:30]
what that what it is trying to say is that from five okay this six and two they lie at a distance of one
considering every edge as a unit distance right so every edge is considered as a distance of one
so by that logic you know six is that a distance of one two is a distance of one right now two's child
seven and four they are a distance of two right why because you have to go through two edges or two
levels right you can think in terms of edges the number of edges or in terms of levels right we have
already done level order traversal so you already know the concept of levels right so seven and four
we should definitely output it because they lie at a distance of two from five but but here is where
the problem gets tricky if you were asked to sign seven and four this would have been fairly simple
## [01:00]
right but it's not as simple why because this one this one is also considered as a distance two uh from
five how you go upwards five from three this is the three that a distance one from five and then one
is a distance two from five right let's take a look at this other example no this is not the example
okay so let's say if you're asked to find all the nodes which are at a distance three so for five if
you go down six two are a distance of one seven four at a distance of two and you can't go any further so there is no
node that is on that is uh that is a lie that lies at a distance three from five that is below it now
if you go up here three that is distance of one one is a distance of two but zero and eight they are
at a distance of three so if you're if the value of k was three you would have outputted zero and
## [01:30]
eight here the value of k is two so you would output seven four one right if the value of k was
one you would have outputted six two three because all these nodes lie at a distance of one so is this
question clear is this question clear to you company tags okay i mean just to give you a bit of motivation
okay anyway let me share the ipad screen now i've got
## [02:00]
okay is the question here guys you can ask if the question is not clear this question is straightforward
huh please okay so
okay cool so let me take another example right that i have got for you so this is three
this is five this is one okay this is the same example okay six no see i think it's a different
example together two are different seven four one zero and eight okay so let's consider this three
okay now that's it this is my main node this is my main node this is my target node and obviously this
## [02:30]
is my root node right so you are given these two inputs right now you are being asked to find all the
nodes which are at a distance of two okay so which are the nodes that lies the distance of two six and
two they lie at a distance of one seven and four they lie at a distance of two right so seven and four
would come in the output right seven and four would come in the output now here three if you go up
right if you go up three is a distance of one from five right because you have to traverse to one end
or one level up right here we were going one level down here we were going downwards so far we have
only traversed downwards in a tree right while you're doing yourself you'll never traverse upwards right
## [03:00]
so this is three this is a distance of one this one is a distance of two so this will come
right so this will also come to our answer right so our output would be seven four and one is the
question now clear guys i think this should be clear right i hope the question is now clear
cool so now the question is clear how do you solve this question okay so based on whatever we have
learned it's a binary tree it's a binary tree right so based on whatever we have learned so far just
try to solve the simpler problem first right i mean always remember whenever you are trying to solve
a problem right try to break down the problem and try to solve the simpler problems first so what is
the simpler problem here the simpler problem is finding the nodes that are at a distance key right
## [03:30]
from the target node which is five and which is which lies below five like which are basically the
descendants of five because that we can easily find right how can we find that we can do a simple
level or a traversal right now why now you might ask that why are you thinking of level or a traversal see it's very simple
you are saying that find me that all the nodes that lies in a distance key and what do you mean by
distance here the distance is equal to the level right so if i consider this as target node so this
is at a level zero these are a level one and these are a level two right so that is basically the
distance is basically equal to level and that is why if you do a level or a traversal level or a traversal
slash bfs right this would give you this would give you so if you start if you start from this
## [04:00]
right you start from the target node and you start a bfs from there just as we have seen right and it
traverse uh so what how would you do the bfs so let's say initially you will have a queue right you know in a level or
a traversal you will always have a queue so first you will insert five and your level will be zero so
now from five you will go to six and two so you will remove five and you will insert six and two
and now you're at level of one right so then from six you see you remove six and you see there is
nothing in nothing at six so uh i mean there's no children of six you don't put anything and you
remove two and you put seven and four right and now your level increases right so now your level is
two and now when you see your level is two you just say is seven and four are the two nodes that lies
## [04:30]
at a distance of two or at level two from the current node that is five so this is straightforward
this you can easily find right this is not a trickier part of the problem what makes the problem tricky is
when you have to find this particular node because this particular node is first of all it doesn't
lies as your descendants like you just cannot just like so based on the traversal that we have
learned so far right you cannot traverse this tree from five to one right you cannot traverse
and cannot reach this tree like that right so in order to reach this tree you have to first reach
three you have to first reach three and then you can reach one right so to traverse upwards now we
have not seen a problem yet or we have not seen a traversal yet but we are traversing upwards
right or in other words we are traversing to its parent we are always or we are always starting
## [05:00]
from the top and we are traversing with children but we are never traversing with the parent and it is not
possible as well the simple reason is if you consider a binary tree node structure what do we have we
have a val we have a left pointer and we have a right pointer that's it these are the three things
we have we don't have a parent pointer right so if we had a parent pointer then we would have easily
we would have been able to traverse the parent but here the need of the hour is the need to solve like
the very what the important thing to solve this problem is that we need a parent pointer right we
need to somehow have a parent pointer or we need to keep a track of the parent so that from five
from five we can traverse to three right and then so on we can continue with our approach so is the thing clear so far
## [05:30]
any doubt so far like we need two two things one we can simply perform a bfs to get the nodes that
lies below five that are that are basically the direct children's or daddy descendants of five and
to find the other answers that lies that for which we have to go to the parent right because there
will be one path as well where you have to go to the parent and then see subsequently right we are
teaching please uh okay so yeah so let's take a quick poll yeah the class was 8 30 but my teams
can do it at 8 and they asked me to join at 8 20 so there was a misconception but we are solving this
## [06:00]
problem all nodes at a distance came from the mining tree so you can just like probably go through it
quickly it's not a very hard problem okay so yeah so now you get it right i mean so okay so there are
two things one we definitely need to traverse to the children's but we also need the parent so let's say
there is this target node this is the target node so there would be you know nodes that are below this
but we also have to find go to its parent right and then there will be some nodes that are children
of its parent and also from here as well we have to also go to experiment and there will be some
children as well why because these nodes the all these nodes can be potential answers for this
problem right so so while we are starting to do bfs from here if you only traverse to children if you
## [06:30]
only put the children into the queue for example if we get five right if when we get five in the bfs
we are only putting six and two in the in the queue for the next iteration but we also have to put
that we also have to put this three as well because three also comes at a level one right
so now what i'm trying to say is that let me now delete all these things and let me just try to
like show you what type of reversal do we need exactly to solve this problem
so let me take a different okay so let me make things a bit simple so now let's say we are at five
## [07:00]
right so in this queue is the queue we put five okay now we remove five and and the level is zero
right our level is zero now we remove five and what do we put we put six two that is very straightforward
we've already seen that but we also need to pick this three because this three is at a level one
right so we also will put this three as one uh three uh three as well and now our level will be
one right so level will be one and we are supposed to find all the nodes that are at level two right
because k value is two okay now for six now for six we cannot put we are not we are removing six
but we're not going to put we don't we don't have any children right we don't have any children so we
## [07:30]
are not going to put back anything but wait one thing when we remove five when we remove five from
the queue what are the two things that we put on the queue right so for a node x when it is pulled
from the queue when it is removed from the queue right what are we putting back to the queue one
x's children which is pretty straightforward which we are doing for so long right then you're doing
level on traversal but you're also putting x's parent that is the reason that is the reason when
we remove five right we put this children that is six and two in the queue and we also put its parent
three because your parent can also be a potential answer and in this case the parent three also lies at a level one
## [08:00]
right now now when we remove six and we remove six okay we see it has no children so we are not putting
back any any note or a right six has no children but but it has a parent right it has a parent so
we are going to put back five here right now the moment we put back five here do you understand we
are going to get into an infinite infinite loop right because five is a node that is already being
processed and if we again put back five in the queue right and if five is again processed then it will
again put six to three and as a result six will come and six parent is five so six will again try to
## [08:30]
put five and this process will go on and run into an infinite loop and our process like it will
basically give a time limit accident error because the queue would never be empty right you get this
you get this like why we cannot put back five again or in other words we cannot put back a node which
is already being visited or being already being processed by the queue so a node that is already being
visited or the node which is already being put into the queue we cannot afford to put it again and this
is a very important concept because this is what we are going to do a lot in graph this concept of
visited node is going to be very important right so far we have not seen it in soil solving trees this visited concept
because when you are traversing a tree right you usually do not have any cycles what is cycle and
## [09:00]
all you're going to learn that later but usually you can just for now you can imagine like this we
have not gone we have not faced such a situation where we need this concept of visited right but
here we find that yes we need this concept of visited because now that we have a parent pointer
right how we how will we have a parent point and that is something i'm going to come back later
but for now i assume that we also have a parent pointer along with this left and right node right we somehow
have a parent pointer so therefore form six we can end up visiting we can end up visiting five as well
which is not a good thing to do right because five is already a visited node right so that is why we also have to keep a
track of visited nodes right so when five is visited and how do you keep a track maybe you can keep a
## [09:30]
set right maybe you can keep a set so when five is put into the queue you add five to the set and when
six is you put to the queue add six to the set and q2 is put in the queue you add two to the set when
three is being put into the queue you add three to the set right now let's say when six is when
then three is sorry when six is processed right obviously six has no children so you would put nothing
into the queue but then you are trying to put five into the queue but before putting you check hey
is my five is five already visited and how you can check that you can check that in one
time because you would just check whether that set contains five or not and in this case it contains five so therefore you
won't put back and five as well to the queue right now six is done comes two right so first children
## [10:00]
so for two you would remove two and you would put seven and four you would put seven and four right
and uh and also you would try to put five because two is parent is five but five is visited right so you
won't do anything and by the way we will put seven and four here we will add seven and four to the
visited set right so two is done for three uh okay so for three we would add one three's children is one
right and three's parent three's parent is not because three is the root so in this case we are
not doing anything and one is being added to the visitors now once three is done once three is done
we have to we will increase our level and our level will be two right so now when our level is two
## [10:30]
that means whatever nodes are there in the queue at this particular level they are going to be the
answer because these are the nodes that lies at a level at a distance of two or at level two from
my particular node and i will just return the contents of the queue in this case this is seven
four and one so is this thing clear i'm happy to take up questions now just give me one moment
## [11:00]
yeah sorry i got a point okay good so is the algorithm clear so what are we doing we are
trying to do a level or traversal from the target node and we are trying to let every note that we're
getting out of the queue right you're trying to put the children but before putting in the children
we are checking hey is this one already visited and then second is if it is not visited then only
we are putting in right and also for the parent we are trying to put in the parent into the queue but
## [11:30]
before putting the parent we are just checking that hey is there no parent already visited if not then we
are putting it okay right if you take set for visited isn't there any duplicate value at any nodes um
what is okay so you are you are trying to say that if the nodes itself uh contain duplicate values then
how to differentiate it yeah for that you can use a tree node right you can make a has set of three
nodes i'll just check the question uh whether it contains unique values or not but if it doesn't
contain unique value then you can make a hassle of three and that also would go
but here in this question it has already made life a bit easier for you all the values node dot
value so if you go to the question in the constraints the question has already made life easier for
you but if but it's a good point actually but if the values are not unique then instead of a tree node or integer
## [12:00]
sorry instead of a has set of integer you will have to make a has set of tree node right and that will solve for you because then if you're making a has set of tree
nodes you know tree node is an object right and it doesn't you have not overwritten the equals and
hash code method right so as a result what it do what it would do is by default it would take the
memory address of the tree node and when it takes the memory of this tree node then it becomes a
unique uh unique entity right by the way i would suggest one thing especially people who are going
to code in java for people who are going to do in c plus plus you might skip this for now but
especially for people going to do in java uh there is one video uh okay so there's one video i've
already told you uh especially that 2x batch would know i'm not shared probably for the 3x batch go
## [12:30]
through this video uh not the entire video i mean if you want to go to the entire video that's great because i've covered java
collections framework from scratch but still if you if you don't want to then go to this part i will
share the video first first go to the uh section where i talk about this thing the equality and the
hash code thing um i don't know like you can go to the description and check out the chapters that
you would find i've definitely taught it i don't see it right now but it's there somehow you would
find it like check check check check it i think it will be there in hash set or hash map somewhere but
## [13:00]
yeah check this video it's a very useful video if you especially if you're willing to learn java
collections this would be helpful but uh not really required as of now but uh the concept might be
helpful later okay but anyway if i get time i will be just not really cool uh so is this question is
this question um clear now i mean whatever okay let's take a quick poll any doubts guys please feel
free to ask doubts how are you traversing back to parents that's a good question that's that's
something we have not covered here now that is something exactly what we're going to discuss
right i see 70 percent of the people are clear normally i try to keep it on 80 percent then we proceed to what
where is where is the 10 percent guys why are you still not able to figure out how already done a
## [13:30]
quick recap so see it's simple you're doing a level order traversal from the target node that is five
so you're trying to do a level order traversal the only difference is instead of just traversing to
your children you're also traversing to your parent as well how are we traversing the parent that's
something to discuss now but for now imagine you have a parent just like you have a left right
pointer you also have a parent pointer that points out the parent right so we are doing these three
traversals we are simply performing a bfs just remember before adding a node to the queue we are checking
that whether the node is visited or not right in that way we are ensuring we are not running into an infinite loop
by not by ensuring we are not visiting a particular node already visited more than once and also we are
keeping a track of all the visited nodes like whenever we find new nodes we add it to this
## [14:00]
visited set right when i write the things would get more clear but this is like the general intuition
okay now if things are good here if you are with me so far then the next question is how do you keep
travel depend how do you keep track of the parent right so it's not very hard if you want if you think
about it right it's easy how do you keep track of the parent you can do a like you can start from the root
and you can simply perform a level of traversal or any traversal if you wish to whatever traversal you wish to i
would try for a level of traversal just to keep the questions in sync right so i can just start from the root
level of traversal and i can just make a parent map or something right i can make a map right to keep
## [14:30]
a track of the parent okay i can yeah i can make a map for uh you can make anything right i mean i
think a map would be more preferable right so for you for example you can do something like okay so
let's say you can make a map of three no three no okay and this will be like okay five's parent or
uh this parent five's parent is one three's parent is one uh three's parent is one huh no sorry three's
parent is null one's parent is something like that so you will keep a map like this and how will you
populate this map you will simply use a bfs you will simply perform a level or a traversal starting
from the root where what would you do where basically when you're trying to put uh let's say how does your
## [15:00]
bfs code looks like your bfs code looks like this right while not q empty right you do a q dot pole
right you are getting a node right and now what you would do is in the map map uh okay so then what
you do is you try to traverse the node right so when you try to traverse while okay okay let me write it
here so you do something like while the second yeah so while not q dot is empty you get the size
## [15:30]
right just to traverse it level wise then while z minus minus greater than zero and all these blah
blah then you remove one node sorry you remove one node from the q and then you see if nd dot left
not equals to null then you put back this you know could q dot add nd dot left right and similarly you
do the same for the right as well right i'm not writing the code but for the right you also do if nd
dot right not equals to just put you out you got an nd dot right you added to the queue along with this
also do this mp uh map or parent map whatever you wish to call it parent tracker map right parent of
## [16:00]
um nd dot left is equal to nd simple similarly parent of here parent of nd dot right is equal to nd
so in this way now you have a parent map right so now when you would be traversing this when you
would be doing this actual traversal so basically you would need two traversals of bfs one is to
keep a track of the parent that is this this this track this this bfs traversal and this one the
second where when you have to find a parent what you would do is you would just use this parent
tracker map to get the parents simple it will be just one time and to traverse this this will be
often and this bfs traversal will also be often so it will be often plus one so that is one time
## [16:30]
complexity and not really required decency list it's just a parent map will help right why we want
to complicate things and uh here cool clear then you can move on to the code part if i do when i
do the code part the things will be clear right but at least from an intuition perspective are things
here cool uh so let me move on to the code part now uh code we are going to write right now go up so
## [17:00]
don't worry we will we will understand it right now okay so let me now take uh over the screen uh by
removing the ipad and uh let me share the screen here so share screen just let me know if you're
able to see the screen you can see my uh lead code screen right because i don't want to write the code
explain and then people say no yeah cool i've already done that okay so let me start
## [17:30]
okay so this is the main function that is distance game right so what we want to do is first we are
going to write a function that will track our parents right that is the first thing we're going
to write okay so we'll write a private function private void and what we'll do is we will have
some function called track terms okay and uh what are we going to pass we obviously going to pass the
route right we are going to pass the map right and we're going to pass the target right uh no target
is not required you're only going to pass the route and the and the map right so the root you know root
## [18:00]
and three node i'm sorry map of three node to three node for a particular node what is your particular
parent that is this map right parent map that's it right this map we will pass it from here we'll
create this map at this function and we'll pass it to this function okay cool now from here we will
do a simple vfs right so q of three node q is equals to new linked list okay and we'll add q dot add root
here now while not q dot is empty here we don't need the size and all because we need to traverse we
## [18:30]
just need to you know do a simple vfs and put the parent put the just like the parent that's it so
what we'll do is uh we will remove the node and we'll check if q dot left not equals to null then do
a few things and if q dot right not equals to null then do a few things right okay so here what we'll
do q dot add md dot left okay and parent map dot put um uh nd dot left its parent is nd itself similarly
## [19:00]
so yes that is it okay so is this part here is this part here let me do it step by step let's
this part clear like the parent tracker uh parent uh track parents function is clear or not have any
questions you can ask i mean obviously you can do it in python i would transfer the code for you wait i
## [19:30]
would use chat gpt to give you the code in python as well i mean see in today's world when you have
chat gpt and all you can just space the code and you can get the corresponding version try to focus
on the dsa class right you try to focus on the algorithm normally when you write codes in dsnr the
corresponding code for another any of the other language is very simple you don't we don't really
do a lot of language specific things here it's just basic data structures that you use and that's it
okay so see what we are doing is we are creating a cube we are doing a simple bfs we are doing a simple bfs
we are putting uh the root right and then we are trying to go with left and right nodes if there's
## [20:00]
a left node we are putting it in the queue and just just a simple bfs that's it the only extra
thing that we're doing is we have a parent map function basically which is like if you want to
consider it this is like the map looks like this a node is to node parents nodes parents that's it
right so the key would be the node itself and the value would be the node's parent so what
you are doing is you're putting so nd.left right this is the node and you're putting its parent as nd
right because if nd has a left child then nd.left is the node and nd is the parent
similarly if nd has a right child then nd.right is the node and nd is the parent
fair enough right and uh yeah that's that's it right and also then put like this uh parent
## [20:30]
map goes to the root it would be null right so you also need to put that parent dot map for the
root it is going to be null right parent map dot root that is going to be null okay cool okay
understood ishika this is the problem 863
what is this here line 16. we have so for root what is the parent root's parent is null right
root doesn't have any pen that's why you're putting a uh this is not clear guys can you proceed
## [21:00]
or if any doubts it's key value area that's what i said right for a node node's parents would be a
value okay cool so let us continue so this is a track parents function okay now this is the main
function we have to create this map that's the first thing we have to do so map of tnode tnode
parent map is equals to new hash map and then you have to fill in this map so you have to call this
track parents function where you pass the root and you pass this parent map so once you pass this map
## [21:30]
your parents are now getting tracked in this map so one problem which you had where you didn't have
your parent pointers now it is solved with the help of this function right so now you have the parent
pointer with the by the virtue of this map as well as you have the left and right pointers because that is
anywhere being contained now what you need to do is i need to do a dfs a simple dfs so we will take
a q of an three node q is equal to new linked list right we will also take a set of integer why i can
take a set of integer because it has told that all the nodes value are unique right if it was not the
## [22:00]
case then we would have used a set of three nodes right so set of integer visited because new has set
okay now what we do is we add the root no we don't add the root we want the target because the target
is the place from where we are starting our journey right so remember this so you add the target
and we mark visited or add target dot val that's it right cool okay now what we do is we
also mark the current level as zero okay now we start why not q dot is empty okay if my current level
## [22:30]
is equals equals to k that means i need to break out i need to break out that's it and if that's the case
what i would do is whatever is being contained in the queue at this level that is going to be my answer
so list of integer answer is going to be new arrow list while not q empty while not q is empty i will
i will just do answer not add q dot poll um q dot poll is a tree node so we need the value of it so
yeah q dot poll is a tree node dot val right yeah that will be because it's an integer cool and we'll return the answer okay
## [23:00]
now let us write this bfs code okay bfs code so here we know that we have to get the size so
that we can traverse it level wise so q dot size and while z minus minus is later than zero simple bfs code that we are writing now what we do is
what we do is we get the uh we get a note right so t note note nd equals to q dot point we pull the note one by one
okay in this current level now we check if q dot left okay so if q dot if current uh not sorry currently nd dot
## [23:30]
dot left not equal to null and not visited dot contains nd dot left dot val that means that
and my left i have a left time and it is not visited yet right so in that case what i would do is i will
add nd dot left dot val in my visited area i will mark it as visited right mark it as visited and then i
will also add it to the q dot add nd dot left okay there are two things that i will do okay similarly
## [24:00]
for the right so if nd dot right not equals to null and not visited dot contains nd dot right dot val
then i will add this mark is visited so nd dot right dot val right and i will add nd dot right to the q
okay similarly now what i will do is if not visited dot contains that traverse the children now it's time to
traverse the parent so parent tracker or parent map right parent map parent map parent map if not
## [24:30]
visited it contains parent map dot get uh what parent map dot get the current node right so it is nd
so get me the parent of this node right and if it is not visited if it is not visited then only visit
it visited dot add nd dot visit dot parent map dot get nd right parent map dot get nd and also one
thing we have to check what if the parent parent is null i mean for root the parent will be null right so
we have to also check that if parent map dot get nd is not equals to null and they're not visited so
parent map dot get when the parent of the parent node is not null and it is not visited then visit
## [25:00]
it and parent map dot get nd dot val so what is the val of this node so mark this parent node as visited
and you will add it to the q dot add parent map right so add parent map dot get nd and mark this right
so with the help of this we are visiting the left children right children as well as the spirit right
and this is this is going to be like done for each level so once we are done with this while
loop means we have done with one level so i'll increase the level by one right and this will
## [25:30]
continue and when it reaches our desired level it breaks out of this loop and then we just read the
contents of the queue add it to our answer and return it let me just quickly run the code and see if
it works okay so q dot left where did i do q dot left okay so this should be nd dot right
so let me see there's another exception cannot read feed value because it's not okay so which is this
line 58. nd dot right not equals to null they're checking it what is this issue
## [26:00]
okay let me just check it once uh so it is saying that you're getting an all value but here we have
already checked that nd dot right is not equals to null right so if it is not equal to null then it is
not null then why it is giving an issue to get the value it shouldn't rate let me check what is
an error cannot read feed file because local nine dot right is nothing that's weird okay
## [26:30]
so
okay so let me do one thing let me make this a tree node itself just to keep things a bit simple
because we are always putting the val right so it is making things a bit complicated so let me just
just to simplify this let me use this
this is the node right in any way this is like a food so now we have simplified this and we are using
a tree node right and now what we are doing is okay one thing we also should add target right so yeah
## [27:00]
so the setup three node is visited uh we've added a target you have visited here we're not adding the
val anymore so now we are just directly checking this nd.left is not visited uh we are adding
that nd.right is not visited we are directly adding the nd.right and also the visited not
cool i think this should be fine at least let's check what's there okay this passes
cool so now let's submit the code and it's accepted cool so yeah so any doubts any doubts please
okay yeah that's another thing thank you i missed this yeah i said it's ran maybe there was not
## [27:30]
enough messages cool okay any doubts with this
okay so i added a double operator here and also i simplified the code i just made instead of an
integer i made the code or set of three nodes so i always don't have to add a val and there's a
code and it is consistent right so yeah so let me know if you have any doubts
oh oh sorry i accidentally what was the question i accidentally closed the browser what was the
## [28:00]
question name again uh didn't know the resistance game okay
share the screen again
yeah let me know both the code ones let go to the code ones and let me know if you have any issues like
let me go to the code and let me know if you have any issues
yeah you can do without a parent node but the problem would be very clumsy so that is why i i
don't i won't prefer that i have solved when i first solved it i did it using without parent but uh
## [28:30]
the solution was very clumsy yeah okay sure
## [29:00]
Thank you.
## [29:30]
Yes, guys, they're all good.
We can move to the next question.
You need the code in Python?
Just give me one minute.
Give me the code.
I'm asking Demi to do this for me.
And here you go.
I don't know whether it is right or not.
I cannot paste the code in chat because it is not allowing me to paste the entire code.
I don't know.
## [30:00]
There are some restrictions, I guess.
What can I do?
Let me see.
Code share online.
New file.
Let me see if I can share code.
So share.
Copy link.
Check if you can access this link.
Check this one.
This is the Python one.
I will also print the Java one as well.
So this is the Java one.
In the same I pasted, okay?
Just check if you can access.
## [30:30]
Okay, cool.
So I pasted the Java and Python.
C++ also you can paste.
You need the C++, okay?
Give me the C.
But C++ and Python, I haven't run it, right?
I mean, just run it once and check if it's working fine.
Giving the C++ as well.
You have given it.
Cool.
Should be good, I guess.
But still, just run it and check if it's working fine.
Cool.
I pasted the C++ as well.
Okay, guys.
Cool.
Let's now start.
So let me open this.
Keep this link.
I will paste all the code here only for today's class.
Okay.
Cool.
You're done with this problem.
So give a pat on your back because this is not an easy problem.
And you've solved a very important question because this question,
## [31:00]
even I was asked in a couple of companies in interviews.
So yeah.
Nice.
Good one.
Good progress.
So now we are also going to move to a problem,
which I was asked in Amazon in one of their interviews on site.
So this problem is from trees.
And by the way, Amazon's favorite interview questions are generally from trees, right?
So yes.
So one of the one, one, one occasion I was asked a VP on trees problem,
which was kind of similar to the diameter of tree, diameter tree problem that we solved, right?
So it was almost very similar to the problem.
I mean, it was a bit harder than what we solved, but yeah, I mean.
So let's now shift to my iPad.
Okay, so, so, so, so, so, okay.
## [31:30]
Let me close this one and let me come back here.
So now the next question, you know, is always this one.
Okay.
So the next question is this.
Let me paste in chats here.
It's a very important question.
So let me grab hold of an example.
Okay.
So you can see my screen, right?
Okay.
So.
This problem says that, you know, you are given a tree, right?
## [32:00]
You are given a tree and like this, 15 and 17.
And you are being asked to print the, do a vertical order traversal of this tree.
It's a binary tree.
You have to do a vertical order traversal.
Okay.
Now the problem is in this lead code version of the problem,
they have explained this problem really well.
That, you know, there will be rows and there will be columns and you need to like
traverse the problems column wise.
In the interview, I was asked the question, this concept of column wise,
like breaking the problems into columns, right?
Was not given to me.
So I had to figure it out.
Okay.
So that's what makes the problem a bit more harder.
But if in the lead code problem, I see they've already given out that,
Hey, this, you have to break down into rows and columns.
## [32:30]
And according to the columns, you have to basically arrange it.
Right.
Anyway.
So what do you mean by a vertical order traversal?
Like if I just tell you that, Hey, you have to travel, you have to print this
notes vertically, right?
There's something new to you, right?
You won't be able to figure out that easy.
Right.
So basically this is all about, this is all about drawing lines.
So this is one line.
Okay.
Then this is another line.
Right.
And then this is one line.
And this is, there is other line.
Right.
So in the first column, so you see, this is the first column.
This is the second column.
This is the third column and this is the fourth column.
Right.
So in the first column, you have to print nine.
## [33:00]
Then for the second column, you have to print three 15.
So it is a list of list.
Right.
So we'll basically turn a list of list where the first element in the list will be for
the first column and second column, third column and so on.
Right.
Then it will be 20 and then it will return seven.
Right.
Now let us take another example.
I'm just following the lead code examples.
So this example is, let's say one.
Now you have two and you have three.
Then you have four and you have five.
Then you have six.
You have seven.
Right.
Now let me draw the columns again.
Let me see you for this.
This is one column.
Right.
This is your second column.
## [33:30]
This is your third column.
Right.
This is your fourth column and this is your fifth column.
So if I want to name it, if I want to name it, this is your first column.
This is the second column.
This is the third column.
This is the fourth column and this is the fifth column.
Right.
So in the first column, you have four.
In the second column, you have two.
In the third column, you have one, five and six.
Right.
Now, in a column where you have more than one elements, you need to sort the elements according
to the values and print it.
So in this case, it will be one, five and six.
Right.
Okay.
Now, what if, what if instead of five, you had a one?
Because this problem is saying that here you can have duplicate values as well for each
## [34:00]
of the tree nodes.
In such a case, in such a case, which tree node you would print first?
You would print the tree node first, which comes at a lower height.
In this case, this tree node comes at a lower level, at a lower height.
So we'll print this tree node first and then this tree node and then, you know, six.
Right.
So anyway, let me, so basically what it is trying to say is in a particular column, if
you have more than one element, you will sort this elements based on the values.
And even if the values are same, then you would pick the, that tree node first, which
comes at a lower height, at a lower level than yours.
Right.
Anyway, this is one, five, six, then four is three and five is seven.
And this is basically your, these are all lists.
So you have to return a list of lists.
Right.
Let us take one more example.
## [34:30]
If it is fine.
Okay.
Okay.
Let us take this example as well.
So this will make things further clear.
One, two and three.
Then you have four and you have six.
Right.
Then you have five and you have seven.
Right.
So let me now draw those column lines.
This is one.
This is two.
This is three.
This is four.
Right.
So you have these columns.
This is column one.
This is column two.
This is column three.
This is column four.
And this is column five.
So in the first column, you will print four.
In the second column, you would have two.
Third column, you have one, six, and five.
## [35:00]
Right.
But you have to print it one, five, and six.
Because remember I told you that you have to sort based on the values.
Right.
Fourth column is three.
Fifth column is seven.
That's it.
So we have to return a list of lists.
Is the question clear, guys?
Just the question, like not exactly how we're going to solve it, but the question.
Cool.
So I see that most of you guys have understood this question.
So now the question is, the duplicate nodes part is that, let's say, that instead of this,
## [35:30]
instead of this, both of them are five.
Both of them are five.
Sorry, both of them are six.
Okay.
So now which node, which node should come first?
This node should come first or this node should come first?
Because you're not printing values here, you will return a list of list of tree nodes.
If you see the question, I've pasted the question in chat.
So you will see on your code, you're returning a list.
Okay, you're returning a list of integer here.
That's weird.
Then this, okay.
This is weird because this makes the question.
So see, if you go to the question, what does this question say?
The question says that, okay, I think they've changed the question a bit.
## [36:00]
They made the question a bit easier.
Okay.
Now just forget this part in that case.
Because when I solve that problem, it was a case where I was returning a list of tree nodes.
And then in that case, what it was saying is, now both the values are same.
If the values are same, then how would you sort it?
Because here you're not returning a list of integers.
You're returning a list of tree nodes.
So which tree node you would put first?
So in that case, it was saying, put that node, put that node, which comes at a lower level than you.
Right.
For example, I actually choose a wrong example.
Let me say this is five.
And let's say this is five.
Okay.
So in this case, this tree node, this node would have come first because it was at a lower height.
But anyway, in this case, that is not valid because they're saying that, you know, just
sort the node by the values and you're just returning a list of lists of integer.
## [36:30]
So that is fine.
That case is gone now.
So you can just print it in order.
Right.
Cool.
So is the question clear?
I think it is, right?
I mean, you can see good number 90% is clear.
Okay.
So how will you solve this?
Okay.
How will you solve this?
So this is the question I was asked.
Okay.
So, yeah.
So now, if you go to the lead code question, you will see that you have explained it.
The question itself has explained, given you a hint to solve the problem.
Right.
But ideally, they won't, you know, I don't know whether they're like, I was not given that
hint to solve the problem.
But yeah.
Anyway.
Yeah, exactly.
It's because we're turning a list of list of integers.
## [37:00]
So in that case, it doesn't make any difference.
Okay.
Cool.
So now, the thing is key.
How do you solve this problem?
Right.
How do you solve this problem?
So based on whatever we have learned so far, right, we can, like, you can understand that
you can do a BFS as well.
That is fine.
You can do a BFS to solve this problem.
Or you can use a BFS or any of the pre-order in order to, any of the traversals, like any
of the normal tree traversals that you have solved.
Right.
That is fine.
Like, it is no hard and fast rule that you have to use a BFS, you have to use a DFS, nothing
like that.
Because if there was a concept of levels, then I would have said, just close your eyes and
go for a BFS traversal.
So there is no concept of levels here.
Right.
Then what is the concept that you have to find out here?
## [37:30]
The concept is of the column numbers.
The concept is of the column numbers.
Right.
Cool.
So now let us try to draw a skeleton of the tree.
So what does the skeleton of the tree look like?
It looks something like this.
It looks something like this.
Right.
So now what we have to keep a track of is the column numbers.
Right.
So, and, okay, cool.
So now let's say this is a root.
This is a root.
And let's say, let's, let us give some arbitrary column number for root.
Right.
Let us choose, let us give some arbitrary column number to root.
## [38:00]
For example, let us give zero.
This is like a safe column number to give.
Right.
Because we're starting on the root.
Right.
So let us say that the column number of root is zero.
Right.
Now when you go to its left node of the root, when you go to the left node root, because you
know, you would be, when you do a preorder traversal or a postorder traversal, what do you do?
You, you call the recursive function for ND dot left and then you call the recursive function
for the ND dot right.
Right.
For example, you do something like this, right?
Traversal ND dot left.
If ND dot left not equals to null, then ND dot left and traversal ND dot right.
That is, that is what you do.
Right.
Now, what I'm proposing is along with, along with passing the ND dot left, right?
Along with passing the ND dot left, also pass the column number, also pass the column number
## [38:30]
because this column number is going to be important to keep a track of how we are going to see
that, but just pass a column number and what column number when you pass, right?
So when you are at zero, can you say the column number is of this left node is going to be
minus one and the column number of this node is going to be plus one, right?
Now for this node, when you go to its left, the column number is going to decrease
by one, that is minus two.
And the column number of this is going to be plus one, that is minus one, plus one, that
is zero, that means that this root and this node lies in the same column.
That's what, that's what exactly what was happening, right?
You just draw this line, you will figure out, right?
Now for this node, it is, it is, it is, it is, it is in the column number plus one, right?
## [39:00]
So if you go to the left node, this will lie in the column zero because when you traverse
left, your column number is decreasing by one, makes, it makes sense.
And if you're going right, your column number is decreasing by one, right?
So now you can figure out that this node, this node and this root, they all lie in the
same column that is zero.
And in this case, it is going to be plus one, plus plus one, that is plus two.
So it lies in the column plus two.
Now, now for each of these nodes, you can figure out that I have assigned a column number
and how these column numbers are getting assigned.
I just showed you that you will assign a column number of zero to the root.
And then when you go to the left, that column number will be minus one.
And if you go to the right, that column number will be plus one.
Because the current column number plus one, if I'm going right, and current column number
minus one, if I'm going left, that's it, right?
## [39:30]
So, so for this, the column number will be whatever the column number is of its parent,
minus one.
And for this, whatever column number of its parent, plus one, because it is lying to the
right of its parent.
Fair enough.
Now, the second thing is keeping a track, keeping a track of all the nodes based on that
corresponding columns, right?
Because if you see here, we were keeping a track that, hey, for one column, there is
this four node.
For second column, there is this two node.
For third column, there is this one, five, six.
How do you keep a track of it?
How do you keep a track of it?
It's simple.
You have done it.
You have done it again and again.
This should come into your head.
We will use a map.
We will just use a map.
That's it, right?
So this map will basically be a tree node, right?
## [40:00]
This map will be basically a tree node and a list of trees.
That's it.
That's it.
So basically, sorry, this is not a tree node.
Sorry, I messed it up.
This should be an integer.
I will tell you exactly what this will denote.
So the key will be an integer and the list will be a tree node, right?
So what does this integer denote?
This integer denotes a column number.
And what does this list denote?
The list of tree nodes, the list of tree nodes that lies in that particular column.
That's it.
That's it.
Is this in clear?
This is a basic funder.
Now the code and all you will see, but this is a basic funder.
Just a second.
## [40:30]
I'll see you next time.
## [41:00]
Okay, cool.
Okay.
Okay, so recording of tree one is not going to be uploaded because they didn't record the
session.
So it's fine.
Tree one is even, I mean, we didn't cover a lot.
So if you just go to trees two, trees three, you will understand things.
Map of integer, list of, you can also keep a list of integer.
That is also fine.
You can also do it like that.
Tree two is uploaded, right?
## [41:30]
Trees two should be uploaded.
Is trees two not uploaded yet?
Trees one, I understand.
I heard that they didn't record the session.
Gaurav, you can take a list of integer as well.
That's also fine.
If you want to take an integer, that's also fine.
Trees two is not uploaded.
Okay.
Let me put it down in charge.
Let me, yeah, I've told these guys, they would upload it.
## [42:00]
Okay.
Cool.
Trees one is not going to be uploaded.
Trees two is uploaded.
Okay.
I told them they would be, they would be, and we have me.
In trees one, we just did what is a binary tree, what are trees, and we saw pre-order,
in-order, post-order, level-order traversal, and maybe a couple of questions like symmetric
tree and, yeah, symmetric tree, mirror image, all these things.
Not, I mean, very basic stuff.
You can go and solve these questions now, because we have solved way more difficult questions
than this.
I don't have a similar YouTube video, but, yeah, if I make a video, I will share that.
## [42:30]
Cool.
Is it okay?
So, I think let's come back to this.
So, I think this is pretty clear now.
So, what are we doing is we are trying to assign columns to every node, right?
And then we are simply going to, like, traverse, do a simple tree traversal, right?
A recursive tree traversal, and we are using a map, and this map will keep a track of each
of these columns.
Now, then what we'll do is, once we are done with this tree traversal, we'll get the list
of each of these maps based on the column numbers.
We'll traverse the list of these maps.
And we'll sort the list of these maps, and then we'll add it to our list, right?
So, I think this is pretty simple.
Now, let's go to the code, because the code is not going to be that straightforward, right?
I mean, the algorithm is straightforward, but let's quickly look at the code, okay?
## [43:00]
There's a couple of things we will do in code, okay?
So, let us quickly share the screen now.
Okay.
So, you can see the screen.
You can see the screen, right, guys?
Please give me an yes, if you can see the screen.
YouTube channel, you can search by Hrithi Datta.
Hrithi, yeah, I'll just paste it.
Okay.
You can see the screen, guys?
Okay, cool.
So, what you're going to do is, you're going to, like, first have a traversal function,
free traversal function, right?
But before we do for this traversal function, we can call this traversal function as a helper,
## [43:30]
right?
We need a map, right?
And let us create this map.
So, private map of integer, because you guys, it's integer and a list of integer, right?
Because you guys wanted a list of integer, okay?
Map is equals to new hash, that's it.
Initialize the map, okay?
This will be a column.
This will keep a track of the nodes for its corresponding columns, okay?
Now, let's do a helper function.
Let's traverse the tree.
Let's traverse the tree, starting from its root, two, and the column number, we are assigning
a zero, okay?
So, now let's make a private function, private void traverse tree node node, and its corresponding
## [44:00]
column number.
Now, what I'm going to do is, we are going to say, okay, okay, we are going to first check
if the node is equals to equals to null, and then return, simple stuff, do nothing, okay?
If the node is equals to equals to null, it is written.
Otherwise, what we are going to do is, we are going to say that if map.get node not equals
to null, if map.get node not equals to null, then what we do is, we say, map.get node.
So, the map.get node will give me a list, right?
## [44:30]
And in that list, I will add, oh, no, sorry, map.get column number, right?
Because I am keeping, this is my column number, my column number is going to be my key, right?
So, my map, then my map.column number, all right, copy to me, all right?
Yeah, map.get column number, I need to change my laptop.
Yeah, so if the map.get column number is not equal to null, that means I have to add the
node, so that's not equal to null, so that means there is already a list, and in that list,
I need to add my node.
Make sense?
Okay, if that's not the case, if map.get column number is equal to null, that means for this
## [45:00]
particular column, for this particular column, I am getting the first node, which means
that first I have to create the list, first I have to create the list.
So, map.column number, I have to first create the array list.
Right?
And then, I will do map.get column number, I will get the list and add the node, right?
You can also write it like this, just to make things a bit simple.
So, map.get column number is equal to equals to null, then I would just do this.
If it is null, then I would just create the array list, and then I would just remove these
parts.
So, see, the code gets a bit simpler.
## [45:30]
So, what I am doing is, doing the same thing, but just simplify the version of the code.
First I am checking, if map.get column number is equal to equals to null, that means
is there a list or not, right?
If the list doesn't exist, then I would first create the list, and then I would get the list
here, and add the node there, right?
Not exactly node, but I would add the node dot val, right?
So, I would get the node dot val in the node.
So, is this thing clear, guys?
Is this thing clear?
Is this thing clear?
What we just did, because this is a concept we are going to face time and again, especially
when we solve graphs, this is a concept we are going to face time and again.
Cool?
Now, do you want to see one magic?
I mean, do you want to see, I mean, this code can be elegantly written in one line, and
## [46:00]
that is surely going to impress your interviewer.
So, it's fine if you don't understand it.
It's going to be done by lambdas.
You can still use these three lines of code, but just to show you some magic, you can replace
this line of code by using this.
Map dot, there's a function in map, map dot computer absent, right?
Which basically takes your key, right?
And for this particular key, if you don't have a, it takes a function.
So, it basically says that, you know, if this key is absent, then what I'm going to do?
Whatever I'm going to do, for that, give me a function.
And that function is basically, you're giving a function, and that is going to be new analyst.
## [46:30]
And this function returns you the list.
So, it is saying that, if for this column number, if the list is present, then return
me the list, similar to get out default, right?
So, it is saying, if it is not absent, if the column number is present, just return me
the list, right?
But if the column number is absent, if the column number is absent, then compute, then call
this function.
If the column number is absent, then call this function.
And what is this function doing?
This function is just creating a new analyst, right?
And then this list will return, and I will then add my node dot back.
Again, it is saying, hey, is the column number present?
If the column number is present, it will simply return the list, right?
For the particular column number, if the column number is not present, then what it will do
## [47:00]
is, it will use this function to create an array list, and then it will return the array
list, and then I can add my node dot back, right?
If this is complex to you, you can still use this, okay?
Cool.
Now, we are done with this.
Now, what we need to do is, we need to simply call the helper function.
So, helper of node dot left for column number minus one, because when we are traversing
left, it is going to be minus one, and helper of node dot right, column number plus
one.
That's it.
Nothing else, okay?
So, we are done with this.
Okay, this is the traversal function.
We have kept a track of all the columns.
We have marked our individual nodes as the column numbers.
And we have put it in the map, right?
## [47:30]
Now, what we need to do is, the map is now populated.
We have the list.
Now, we need to sort the nodes according to the values, right?
Before we return the integer, right?
So, now what are we going to do is, okay, there's one more thing.
There's one more thing.
When we are printing this, the column numbers itself needs to be sorted, right?
I mean, all the nodes that are in the first column number, they should come first.
Then, all the nodes that are in the second column number, they should come first, right?
But, you know, you know that in a map, in a map, the keys are not sorted in itself.
The keys are not sorted in itself.
So, therefore, if I just traverse the map, the first key that comes won't be the first
## [48:00]
column number.
I mean, the first column, right?
It can be any key.
It can be any column number, right?
But we need the lowest column number first.
So, we need to traverse in the lowest column number, the maximum column number, right?
So, for that reason, we need these keys to be sorted as well.
So, one thing which you can use is a tree map, but you know the tree map would increase the
time complexity from O of, I mean, O of 1 to O of log n, right?
I mean, all the operations of a tree map are O of log n, right?
So, just to avoid that, instead, because at the end, what we need is, we need to traverse
from the lowest column number to the largest column number.
So, for that, instead of having a tree map and increasing the complexity, we'll just keep
a track of the minimum and the maximum columns.
## [48:30]
So, integer dot max value and max, min columns, right?
Min column, min call, and max call is going to be integer dot min value, initialize it, right?
And here, what we're going to do is, there's going to be a global variable, and I'm going
to keep on updating the columns, all the columns that I've seen so far.
So, it is going to be my min call and my column number, and max call, it's going to be max
of max of max call and my column number.
So, in this way, I keep a track of the minimum column number and maximum column, right?
Now, once I've kept a track of this minimum and maximum column number, it's going to be
## [49:00]
simple.
So, all I need to do is, I need to traverse call number from min column, min call, call number
less than equals to max call.
So, instead of, if you had to use a tree map just to sort the keys, where all you needed
was a minimum and max call, you would increase the time complexity of all this, right?
One constant to log in for every operation, okay?
So, call number plus plus, okay?
Now, what we're going to do is, we are going to get the list, right?
So, we're going to get a list of integer nodes, okay?
And that is going to be, okay, so we're also going to check that if the map, right?
## [49:30]
So, map dot get column number, because it might happen that column number doesn't exist.
So, the map dot get column number not equals to null, then only we will perform this operation.
Yeah, so map dot get column number not equals to null, map dot get column number, right?
So, it gives me the list of integers, and I will just sort these integers.
## [50:00]
That's it.
This is all based on the values.
And what else?
Then, I have to return a list of lists, right?
So, I'll create this list of lists here.
That is what you answer.
So, this is the list of integer.
So, you can answer.
Practice this question, guys, because an algorithm might be easy.
But, you know, even when I'm writing the code, sometimes I'm also making a couple of misses, right?
And so, for you, like, it's not going to be easy because you're going to solve it the first time.
Because remember, especially in a coding interview, in online coding now, you can run, you will have a compiler, and you can check whether your code is running or not.
But in a coding interview, there, you won't be having a compiler.
## [50:30]
So, you will have to write the code in some Google Doc or some other piece of paper, and then you have to dry run the code on your own with all the test cases, and then you have to submit to the interview.
And then, if the interviewer finds out that, hey, your code is not running against a particular test case, that is going to go against you.
So, that is why it is very important, you know, to keep on practicing the problems on your own and make sure that before running the code, dry run the code.
Because in a coding interview, again, you won't get the, you know, you won't get any compiler to run the code, right?
Cool.
So, this is your, okay, so just coming back to this.
So, what is this?
So, yeah, collection.
Basically, what we are doing is we are creating a list of list of integers that is going to be answered.
## [51:00]
And what we are going to do is we are going to add this answer to a no.
Right?
So, what we are doing is we are getting, for each column number, we are, each column number, if it is, if there is an entry for this column number, we are getting that list.
We are sorting that list, right?
And we are adding that nodes list to your answer.
Right?
Cool.
So, that is exactly what we are doing.
And, yeah, we are good.
Okay?
We are good.
So, we can just write down the answer.
We done it.
Cannot find symbol.
Okay.
So, this is going to win call.
Helper.
Okay.
Okay.
Sorry.
This is going to be traverse.
## [51:30]
Cool.
Submit it.
Okay.
It gives the wrong answer.
What is the wrong answer?
3, 2, 2.
Okay.
I think I have sorted it in a wrong order.
Okay.
I have sorted it in a wrong order.
Okay.
So, let me see.
The output is 2, 2, 3.
But, okay.
They need it in descending order.
Cool.
So, what I will do is I will pass our collections of reverse order.
That will basically pass a reverse comparator and that will sort it in reverse order.
So, let me.
## [52:00]
Okay.
What is the problem here?
What it is saying?
They sort these nodes by their values, right?
Here it is sorting in ascending order.
Okay.
This is a bit weird.
Okay.
So, this is the case.
And what I can figure out is 9 is on one column.
3 and 15 is in the same column.
But 3 and 15, they have sorted it in ascending order, right?
So, now, if I don't pass it, I was getting an error in one test case, which was sorting in
## [52:30]
descending order, right?
So, let us see what was the test case.
Wrong answer.
So, this is the test case.
Okay.
Actually, hard to debug because this doesn't support visualization.
So, I can't visualize the tree.
Okay.
This is going to be a bit strange because this is just based on sorting.
So, 0, 1.
So, you can see this is the column, right?
You'll see all these nodes are in this column.
But, there's some sorting order that we are messing up as far as I can understand.
So, here, I am sorting in ascending order, but they want this in descending order.
Why?
Why do they want it in descending order?
I have to draw the tree, I guess.
3, 1, 4.
## [53:00]
Without getting to visualize the tree, it's going to be tough if we try to draw the tree.
So, let's say 3.
They are passing in level order, right?
3, 2, 2, 2, and 4.
## [53:30]
Why 3 comes first?
Oh, there you see.
There you see.
So, that's what I was mentioning.
So, this 3 now comes at the top because this 3 is at a lower level.
So, this 3 is at a lower height.
That's what I was mentioning.
So, see, that's why I was mentioning.
But then this is actually the problem not being well-defined because you see now where it is
being defined.
It is just that they sort these nodes by the values.
But this concept of height is not defined.
And I think I solved this problem before.
That's why maybe I had this notion in mind that somewhere else I have to keep the track
of the height.
And now you can see that what it is saying is in case you have to give priority to the
## [54:00]
height first when you're sorting, right?
You just cannot sort by values, right?
You have to first give priority to the height.
I mean, what I'm trying to say is that since 3 comes at a lower level than 2, 2, so 3 got
to be put first, right?
3 got to be put first.
So, that is why we also need to, yeah, they're sorting it by rows, right?
So, that is why we also need to keep a track of the height as well, which makes the problem
unnecessarily complex.
But, yeah, we can do that as well.
We can take care of that as well.
Cool.
So, what we're going to do is, so basically it is saying that, you know, if you are sorting
## [54:30]
it based on height, if you have, you're basically going to sort it based on height, but if the
heights are same, right?
In this case, so in this case, let's say, if it was 2 and 5, 2 and 5 rise in the same
height, right?
So, then you would put 2 first before 5.
Or, if this was 5, 2, you would push, you would, for this column, your output would be
3, then 2, then 5, that's what I was saying.
3, 2 and 5, because 2 and 5 are in the same height, but they would come in the, but now
they are in the same height.
So, when they are in the same height, so just sort them according to the values, right?
I think I've already mentioned, it's my bad, I didn't see it.
## [55:00]
It's a list of top two auto-moderings for each column, and then multiple nodes in the
same and the same column, in such a case, sort these nodes with the values, got it.
So, we have to sort it by based on the height, and in such a case, if they are in the same
height, then we have to sort it according to the values, right?
Cool.
So, in this case, you also have to keep a track of the height of the nodes as well.
So, how do we keep a track of the height of these nodes?
First, what we have to do is, instead of making this a list of integers, we have to create
a pair class, which will keep a track of the height, as well as my column numbers, okay?
In height and in column number, and I will make a constructor, in height and in C, and my
## [55:30]
height, my column number is going to be C, and my height is going to be A.
So, in each pool, this will be a pair, okay?
Now, this will have a height variable as well, because now I will be keeping track of the
height.
Here, I will be passing 0 and 0.
This is fine, because I'm always going to increase the height by 1, so this is going
to be fairly simple.
Height plus 1, height plus 1, right?
Okay.
What else?
Okay.
Here, you have to add a pair, which will add the height, which will add the height.
## [56:00]
And, okay, I think this is not going to be column number.
We are going to keep height, because we are creating the key based on the column number,
right?
So, column number is already there as a key.
So, we need to keep the value here.
So, this will be int val, and this will be val is equals to D, okay?
We'll keep the height and the value, because column number is anyway there as the key.
So, this will be val equals to D, cool?
So, here we will create a new pair, which will contain the height and the nodes value.
## [56:30]
That's it, new pair, height, comma, nodes value.
Cool.
So, this is done.
So, and then we, okay, sorry, I made a mistake here.
This should be as it is.
I thought this is the traverse function.
No.
This is just the main and max function, right?
So, we have to pass the height here.
So, height plus 1, and pass the height plus 1, okay?
So, just take a look what we are doing.
We have created a pair class, which contains the height and the value of the node.
We have, instead of a list of integer, we are now keeping a list of pairs, so that the height
is also there along with the val.
And now, what we are doing is, we are adding the, in the list, we are adding the height as
well as the nodes val.
And we are passing a height in the traverse function, and we are keeping a track of the
## [57:00]
height.
That's it, by doing height plus 1, initially, we are passing 0, right?
Now, this is all good.
Now, this is going to be a pair, okay, of nodes.
And now, we are trying to sort a nodes, right?
But each of the nodes is a pair.
So, we have to pass a custom comparator, P1, P2.
We have already talked about comparators, right?
So, this is a very important, this is basically what you call a custom sorting, where you need
custom comparators to sort, because here it is not very simple.
You are not just sorting a node.
You are sorting a, not sorting a list of integers, you are sorting a list of pairs, and pairs is
a custom class.
So, how will the compiler know how to sort it, right?
So, for that, you have to tell the compiler that, hey, this is exactly the way you would
sort, right?
Cool.
So, what I will do is, I will first check if the height of the nodes are similar.
## [57:30]
So, if P1.height is equals to equals to P2.height, in this case, return P1 sorted
based on the values.
P1.val minus P2.val, right?
P1.val, right?
Cool.
Else, always sorted according to their height.
Yeah.
And once you have sorted this, this will be added to your answer.
Yeah, this will be added to your answer.
Cool.
So, yeah, always sorted based on the heights, but if the height are equal, then sorted based
on the values.
That's it.
I think now I'll show them.
## [58:00]
Answer.add nodes.
Okay.
Answer.add nodes.val.
What is the issue?
Nodes is the pair, right?
So, okay.
Okay.
Got it.
We cannot do like this.
So, we have sorted a list here.
So, each of these columns.
So, we need a list of, we cannot directly add a list of integer.
We need a list of integer.
## [58:30]
LST equals new add list.
And then we need to traverse this list.
This problem is unnecessarily complex.
Not complex, but like a lot of code which is very, just to print this in a particular
order, it is like taking away the essence of the problem and you have to do all these
things.
It is a bit frustrating.
But anyway, you have to do this.
So, list of pair, list of pair, p from the nodes, I will add lst.add, p.val.
And this will give me a list of integers.
Sorry, not list of list of integers.
This will be a list of integers.
LST.
## [59:00]
So, this will give, so basically this will, like from a pair of, from a list of pairs, I'm
creating a list of integers because I need the val, right?
And this pair is already sorted.
So, I just get the values and then what I do is I add it to my unsanswer.add list.
Now, it should be good.
Cool.
So, yes.
It passes all the test cases.
So, yeah, just let me paste it in the code file, link that I shared.
What happened?
Okay, my laptop is hanging, which is not a good sign.
Okay, any doubts?
My laptop hanged.
## [59:30]
Yeah.
Let me change my laptop, that's for sure.
No, in C++ map data structure, they're not stored in sorted order.
That's a wrong assumption you have.
In C++, when you just define a map, it's a sorted map.
It's a tree map.
So, the complexity is overlogin.
Basically, in C++, when you use a map, it is an ordered map, right?
In Java, when you use a map, it's a hash map.
## [60:00]
If you're not, just a second, I think there's some lag.
Yeah.
Okay.
So, in Java, you have to explicitly define it because you can, whenever you want to use a map,
if you want to instantiate it, you have to instantiate using a hash map or a tree map, right?
In C++, since it's not a strongly typed language, whenever you define a map, it is an ordered map.
So, the complexity of a C++ map is login.
That's an equivalent of a tree map.
But when you do, but when you explicitly define it as an unordered map, then it is a hash map,
and that complexity is overlogin.
So, when you're using C++ map, right?
If you're typing unordered map, then it only is a hash map.
If you're just typing a map, that is not an unordered map.
That is an unordered map, and its complexity is login.
## [60:30]
Just go and check this.
Anyway.
So, a patient is coding, like patient, a code in the chats.
Not chats, sorry.
In the coding link that I shared.
So, just take a look.
Yeah, unordered map in C++ is O1.
But just a map, if you define just a map, it's O1.
It's login, because that is an equivalent of a tree map.
That is an unordered map, where the keys are sorted.
It is a bad practice to use global variables, but it's fine for DSA problems and coding interviews,
because anyway, you have to use...
You'll see, in the DSA problems, you won't have the structure and the code libraries, right?
So, it's fine.
Use that.
Cool.
Is this clear?
Is this problem clear?
And also, two things.
I think, I mean, I will keep on telling this from time to time.
## [61:00]
But, you know, it's very important that you name the variables properly.
Like, you see, I am leaving the...
I could have easily named something like IJ and stuff.
But I'm trying to give meaningful names to each of these variables so that it makes sense.
That is something I have to follow.
And the other thing is, you know, you also have to ensure that you are dry running the code.
You cannot keep on writing code and then running it and then checking, oh, there's some error
or this test case is not passing and then trying to, you know, make amends.
If you keep on doing it, it will create a bad habit out of it.
I understand it's something that we generally do, but it will create a bad habit.
So, if you try dry running the code from now on,
it's a very nascent stage, and when you would be sitting for the coding interview,
things would get much easier.
Because remember, guys, you won't get a compiler to run in a coding interview.
## [61:30]
I will just share one video.
This is, like, how I prepared, well, in the last one month before my Google interview,
this is how I prepared.
So, there I have talked about these things.
I will just share it in case it helps.
So, there, you know, there you will see I have talked about all these things.
How did I, you know, speed and all the key here.
This is like you are a nascent stage, so you don't need to take all these parameters
in back on, but at least you can see the case that I'm talking about
how do I use to ensure that I'm dry running the code, not submitting the answer every time.
So, it's a very compact video, you can see, and it's not just for Google.
It works for every interview.
But, yeah, Google is slightly on the harder side, so that's why, like,
for some companies, it would be a bit easier.
## [62:00]
But still, like, you would get an assence, right?
So, you just can watch this video and take the tips that I've shared in this video,
and you can use that to code accordingly.
Cool.
So, is this question clear?
I think we're almost time, so I don't know whether we'll have time to solve other questions.
So, there's one other question I wanted to solve, okay?
## [62:30]
So, that question is, like, finding the top view of a tree.
So, top view of a tree, I'm not going to solve this, right?
I don't have so much of time.
I'm just going to give you a gist.
So, it's very similar to this vertical order traversal, and it's a simpler version of this
vertical order traversal problem.
So, all you've got to do is, you need to just assign column numbers.
So, you need to start from the root, if the column number is 0, and then what you want
to do is, you need to assign column number by the similar logic that we use, that for
left is minus 1, for right is plus 1, and you need to assign column numbers for every
node, right?
And you're going to do a BFS traversal, right?
Here, we do a DFS traversal, we use recursion.
Recursion won't work for that.
We have to use BFS, finding the top view, and remember, when you're inserting a
## [63:00]
particular element to the queue, you're not just going to insert a tree node, but along
with that, you're also going to insert a column number, right?
Now, once you insert that column number, right, the first node for each column, the first
node for each column is going to use the top view.
That's it.
It's simple.
Imagine, if you're starting on the start, the first node that you're getting are going
to traverse like this level-wise, right?
The first node that you get for each column is going to be the top node, right?
That is it.
Just try to solve this code on your own.
If not, let me know.
I will give you the code.
Or maybe next day, I will give you the code.
I won't give you the code.
I have the code, but I won't give you the code.
I don't have the code, I have to write it, but yeah, I will give it in the next class.
Not this class.
And if you have any issues, you can reach out to me on Instagram.
That's where I'm available.
## [63:30]
Oh, this is my Instagram ID.
So, yeah.
Problem statement is like the vertical order traversal.
That is the problem I got on Amazon.
And if you have any doubts, you can reach out to me, okay?
Cool.
I think we are done with the class mostly.
Just solve the left view.
This problem is the solve.
Left view of binary.
Just search and you will get these, you know?
Left view.
Top view I already discussed.
Right view I already solved.
So, solve these.
Tomorrow, I will.
So, tomorrow we will have a class.
At 8 or 8.30, we'll let you know.
So, there we are going to get into binary search trees.
We have solved a couple of problems in binary search trees.
## [64:00]
So, you are going to get into binary search trees, okay?
We are trying to cover, we are trying to make up for some classes.
So, we will have two more classes this week.
Wednesday and Thursday, like tomorrow and day after tomorrow.
The classes will start either at 8 or 8.30.
I will let you know, okay?
Most probably is going to start around 8.15.
So, try to join around 8.15.
8 will be a bit too early.
And 8.30, I mean, some people find it a bit late.
So, I will keep the class around 8.15, okay?
So, 8.15 to 10.15, 10.15.
So, that you can also, you know, be deleted early.
Cool then.
I think that's it.
So, we will have the class on Wednesday and Thursday.
We will try to cover binary search trees in the next two classes.
We have covered a couple of questions on binary search trees.
To practice these problems.
## [64:30]
Next class will be on binary search trees.
The two classes.
Once we are done with binary search trees, we will spend a couple of more classes on trees.
Just solving adult problems.
One or two maybe.
One of them would be tries because I also have to cover tries.
And I would try to cover tries within this series of lectures on trees, right?
One of you asked, I think, reached out to me on Twitter.
That, hey, I am not on Instagram and I am not able to understand tries.
Don't worry.
We will do that.
Just wish of what should be a good way to practice ESA.
I mean, there is no such good or bad way.
Just keep on solving all the problems that fall along the class.
And try to solve more and more problems.
Don't just stick to the problems that I am solving in the class.
Just also try to solve more similar varieties of problems, right?
## [65:00]
Cool.
And you will figure a way out.
For example, when I was doing, started with DSA back in 2018, 2019, right?
I mean, there were not, there were no resources.
No one was teaching us about DSA.
No one was talking about DSA.
We didn't know how to crack interviews.
I come from a Thai city college.
Got into a service-based company.
We had no guidance at all.
And now, you guys have so much guidance.
We have seen so much stories, you know, where people from these colleges getting into these companies.
So, now, you guys got a lot of guidance.
So, what I feel is if we can do it, and that, at that, during that stage, you guys should be able to do it, right?
Cool.
Where to start applying?
We can discuss these questions on Instagram, first of all.
Like, I run a Q&A every weekend, so you can just reach out to me on Instagram.
But, yeah, for that, just to answer your question, like, May 2025, I mean, is your pass-out date, if that's the case.
## [65:30]
So, basically, companies hire in the winter and the summer.
So, they hire in Q1.
That is around January, February time.
That's whether hiring is at the peak or it's at the Q3, right?
So, cool.
So, cool.
I mean, just reach out to me on Instagram if you have any more doubts.
I will see you in the next class.
That is tomorrow.
8.15 minutes.
Try to join.
I will share the class link.
Okay?
And see you tomorrow, guys.
Thank you so much.
Take care.
Bye.
