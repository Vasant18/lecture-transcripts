# DSA (1) | Problem solving on Recursion (2/2) | 13/05

## [00:00]
subsets and subsequences so subsequences are a bit different right and subsets are a bit different
from subsequences so whenever you come across subsets right intuitively in your head you would
start thinking about recursion dp backtracking i mean we have not covered it you will slowly get
there but please remember subsets are very subsets and subsequences are a very common topic when it
comes to so whenever you see subsets try to map think of it in a recursion dp or a backtracking
sort of way and it's basically a recursion way after that you would decide whether you want to
do it in a dp or backtracking that you would figure it out but whenever it comes to subsets
most of the time it's going there's going to be a recursive recursive solution lying around right
## [00:30]
so you'll see that so first of all let's understand what a subset is so for example we have an array
okay one two three now what are the possible subsets that can be formed from this array okay so let's
see that so one can be an empty subset where you don't pick anything right so this can be one possible
solution another solution can be you just pick one you just pick two you just pick three right you just
pick one another solution can be you just pick one two or one three right there can be another solution
where you just pick two three right and then there will be another solution where you pick all the
## [01:00]
elements right so the total uh number of subsets that can be formed is there's a formula for this
that is two to the power n right so here we have where n is the number of elements so here we have
three elements in the array so therefore two to the power three is equals to eight so if you count this
one two three four five six seven eight so you can see there are eight subsets that can be formed
right so let's take another example where we have a single element zero so i just gave you a formula that
total number of subsets is equals to two to the power n where n is the number of elements in that particular array so here we have
one element therefore two to the power one equals to two that means two subsets can be formed right
so here what are the two subsets one is an empty subset and another one is a one single element
## [01:30]
right so this is basically what a subset is and here we have to print right if someone tells you
that what is the total number of uh subsets that can be formed there's a simple formula for this
right and but then the question would be easier no one would ask you that easy question right
the question would always be around whether where uh print the number of subsets right that is basically this
this this this question is and uh they and there's there's one note to be noted that the solution set
does must not contain duplicate subsets that means that let's say this is a subset right one two is a
subset so in your solution if you also print two one that is duplicate i mean the order is changing
## [02:00]
right but it is not a subset right because one two and two one it's all about picking the same number
of elements so the thing like this subsets are more about picking various combinations of elements
right where you pick only one two and three where you pick a combination of one two one three two three
or you pick all the elements right but one two and two one or one three or three one they are all treated as the
same because they are the same combination right so this is a subset subset always remember subsets
it's more about combination it's not permutation if it was a permutation problem where they have
where they would have told you to print all the permutations then one two two one uh would have been
constituted as different uh answers right but since it's a combination problem that is a subset
## [02:30]
problem these two are different right so for a permutation it is n factorial possibilities and for
a combination two to the bar impossibilities right so we would see permutation later later right
we will also solve the problem where we have to given an array we have to find the number two
print all the permutations that can be possible so you will see the problem later when
we solve backtracking but for now you will learn about combination how can we print combinations or
in other words how can we print subsets so yeah so that is it right so is the question clear to
you guys what we exactly have to do okay cool
## [03:00]
okay so here uh there is one way to solve this problem uh sorry there is an iterative way to solve this
problem that is using bitwise and it's a it's a very nice way one of my
## [03:30]
problems is using bitwise and it's a very nice way to solve this problem
that is using bitwise and it's a very nice way to solve this problem
that is using bitwise and it's a very nice way to solve this problem
that is using bitwise and it's a very nice way to solve this problem
that is using bitwise and it's a very nice way to solve this problem
that is using bitwise and it's a very nice way to solve this problem
that is using bitwise and it's a very nice way to solve this problem
that is using bitwise and it's a very nice way to solve this problem
that is using bitwise and it's a very nice way to solve this problem
## [04:00]
that is using bitwise and it's a very nice way to solve this problem
and it's a very nice way to solve this problem
that is using bitwise and it's a very nice way to solve this problem
it's a very nice way to solve it but we won't see it right
because we are learning recursion over here and we are
trying to you'll only try to use recursion here
and uh also that you might ask this question that how do you come across this
formula of 2 to the power n right so once you learn this bitwise thing
right you would understand that why this is 2 to the power n
## [04:30]
i'm not getting it into it right now right when we learn bitwise operations
right uh then uh we would learn to solve this will again come back to the same
problem you will try to solve it in a bitwise way right using bitwise
operators right and then you will see why it comes
as 2 to the power n but for now let's ignore it let's just
take this as a source of truth that we have 2 to the power n combinations right
possible for n uh numbers okay now the question is that how do we come up with
the solution okay so again we have 1 2 and 3 right
now let's say we start we are starting with an empty element right
so now here we have two possibilities right one is we pick and we are
## [05:00]
here right we are the first element okay so now
the two possibilities are that either we pick this first element or we don't pick this first
element okay so let's say we are at we pick the first element right
and we don't pick the first element okay now one thing to note over here is
that here uh you can your solution set can contain i'm not sure whether they have covered it in the
test case or not okay yeah so yeah so either you pick one element right and uh you don't pick another
## [05:30]
and you don't pick one right now from here once you have picked one you can you know your pointer
moves or moves on to two okay you're now pointing to two so from here you can either pick two or you
cannot pick two okay so let's say you pick two so then you have one two as a subset right and by the way
this is one answer right okay uh okay now okay uh let's forget this uh let's not consider the answer
## [06:00]
as of now you'll see the answer at the later yeah just just ignore the last statement okay
don't don't think about the answer for now so here we were at right and we were supposed to
what happened with this just a second yeah cool so uh initially we had an empty array right where
we had where we were standing at one right and we had an option either to pick one or not to pick one
right that means whether either to include one in one in our answer or not to include one in answer so
we had two choices and our path got divided right so now in this path we are at one where we have
## [06:30]
picked one and now we are standing at two right so this consider every level says indexes so this is the
0th index right this is the first index right and at the first the first index means and these are the
index numbers let's say okay so now consider that at this level at this level where you are at index
one where you have an option of choosing either two or not choosing two so here let's say you choose
two you choose two and here you don't choose two right now here again you are at level one that means
that index one so here you have again an option of choosing two right and not choosing two you're still
## [07:00]
with an empty array here right just a second delete this
yeah so now let's say we are at level two okay and that means we are at this index now we have an
option of either choosing three in our answer either including three in our answer or not including
three in our answer okay here also we have an option of either including three in our answer or not
including three in our answer again since these are all at the second level we have an option of
## [07:30]
either including three in our answer or not including three in our answer similarly including three in our
answer and not including three in our answer right so now after this after this we are left with no
more elements right because we have three elements so we will stop and index two and all the all the
all the combinations that we get at the last level is basically would give us our answer right so you
will see one two three four five six seven eight we get all the eight combinations and this is
exactly equal to what we saw over here so now in case if you're still confused what we exactly did over
here we basically focused our logic on a very simple thing what was that at every step i don't know
## [08:00]
what is this coming out just a second it's a bit disturbing so at every step we had two options
one option was pick the current element so this is all what recursion is about right in in the previous uh
class we were talking about uh this particular problem right i'm not sure how many of you were
there in the previous class but here we had two choices where we were taking one step at a time
and we're taking two steps at a time that's why that's why the recursion tree was divided into two
## [08:30]
parts when we're solving the factorial problem we had only one uh uh we had only one decision to
take right that means the fact uh yeah this is quite far uh but let me again reiterate it a bit over here
okay so in the fact problem fact of n was dependent on fact of n minus one this was a very
straightforward formula so forget it and we're talking when we're discussing climbing stairs a
climbing says at every step we have two choices right to take one step at a time or to take two
step at a time and our solution was dependent on these two these two states right similarly over here
our solution is dependent on two approaches one is to pick the current element and do not pick the
## [09:00]
current element and in this way once you reach the end once you reach the end of the array that means
that you have no more elements to pick whatever elements you have got so far will get you the answer right
i'll get will get you the combinations so this is the basic funder and this is the this is this this
funder this logic would be applicable for all the subset related problems for all the combination
related problems for all the dynamic programming problems to pick or to not pick is the question
right so this is this is basically understand this really well because whenever we'll be solving all
the dynamic programming problems like subsets are max sac everything is just related to this so
## [09:30]
is this clear or do you want me to write on this again for you
okay let me take a poll and try to understand because i feel a lot of you might uh okay so let's
see how many of you just let us answer the poll that how many of you want me i see 30
i see around 30 i would quote it out don't worry i would quote it out okay so i would just probably
## [10:00]
again go through it because there are 30 people who are not comfortable i would quickly go through it
again okay just quickly go through it again okay so see what is the logic the logic is in subset you have
two opportunities we have two choices right one is whether i should pick the current element or i
should not pick the correct element and even if you're not able to come to terms with this as
don't worry we are going to solve a lot of subset problems the entire recursion and dynamic programming
most of the problems is dependent on this a lot of problems to solve and this will get embedded in
your head right so the question is but for now just try to understand this in any subset related
problems you have to answer this very basic question that hey i have two choices should i pick this
element or should i not pick this element and for every step for every index you have to do this
## [10:30]
and at every step if you have two choices your paths will diverge right and it will lead to
different solutions let's see again so for example we have one two three right so now uh we were
starting at with an empty element right and we are at zero level and level is basically equivalent to
your index right so now we are at zero level that means we have our choice is to make decision for
this particular index so what is the decision that we have to take whether we have to include the
current element or whether we whether we won't include the current element so let's say we take a
decision of including the current element that is one and we take a decision of not including the current
## [11:00]
element so if we include the current element what do what do our current answer contain so i mean
what is the what do we have right now we have only one if you don't take it is a blank area clear now
we move to level one okay and at level one what are the two choices we are at index one right because
level is corresponding to the index so now we have two choices do we pick two or we not pick two so
let's pick two and include it in an answer so we have one two and if you don't pick two then we have
only one right we don't include two in answer similarly here you pick two you include two in
## [11:30]
your answer and you don't include two in your answer right now we are at level two that means we have
moved to this element right because see when you have an array like this and you want to find out
all the possible combinations if you break down the problem it's all about getting going to each
particular index and saying hey do you want to be included in my answer you don't want to be
included in my answer right because if you see if you see these answers right if you
## [12:00]
you don't want to be included in my answer right you don't want to be included in my answer
you don't want to be included in my answer right you don't want to be included in my answer
you don't want to be included in my answer right you don't want to be included in my answer
you don't want to be included in my answer right you don't want to be included in my answer
you don't want to be included in my answer right you don't want to be included in my answer
## [12:30]
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
## [13:00]
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
## [13:30]
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
## [14:00]
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
## [14:30]
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
## [15:00]
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
you don't want to be included in my answer right you don't want to be included in my answer right
so here we have where n is the number of elements so here we have three
## [15:30]
thinking like this that hey do we want to include you forever no sorry it is not error dot n minus one
it is equal to error dot length that means it has reached the end of the array in that case
simply answer dot add the list that is sponsored right is this clear uh if it is not we will just uh
code it out uh now okay yeah yeah we will code it out right now this is the pseudo pseudo code okay
uh now we are going to write it down and quote
are you able to see the screen i guess yes yeah yeah we would i would see i mean anyway i'm coding
## [16:00]
it out so you would figure it out right i mean it let me quote it out first you would i think a lot of
your doubts will be cleared but if not then again ask me i would be more than happy to uh explain okay
cool so here uh i will be doing in java but c++ code is very similar right so don't worry it's all
about uh here we are using a list of list you would be using a vectors of vectors right so uh let us
create a helper function okay let us first create a helper function first let us create a uh a public
variable right uh which is basically a list of lists this will store our final answer that means see
## [16:30]
what how does our output looks like it is basically an array of arrays right or a list of list right so
first we are creating this list of lists variable which would be global right so list of list of
integer this is our final answer is equals to uh new array list we are instantiating it right this
would be basically in a c plus plus it would be vector vector right okay now let us write a helper
function why we are writing a helper function because this is a function that is already given to us
right but we saw in order to write our own function we need an index number that is which is the current
## [17:00]
we saw in the pseudo code just now that we need the index number where we are currently standing or we
also need to pass this list that or the answer that is being formed so far right right so we need to
pass these things and we can't do that because these are predefined functions so that is why whenever
you see uh such a place such a such a scenario we would always go for a helper function right so let's
create a helper function public void helper where obviously we would pass this array and we would also
need to pass the current index where we are standing right now where we have to take a decision
right or this can you can also think of it as the level number when you're always explaining the
## [17:30]
right running the uh and then i was explaining you the quote not the quote the problem right the
solution and the list this list is basically this list right this individual list right so list of
integer let's say the answer for the combinations combinations formed so far right i'm giving big
names so that you're going to be able to delete right okay cool so now let us first take care of the
two conditions okay one condition is okay and here you will call this helper function
## [18:00]
nums you will start at the zero index and you will just pass an empty list just an empty list you
will pass right okay now we have two options pick the current element and the other option is do not
pick the current element so if you pick the current element what happens we call this helper function
right where we pass this array we increase the index obviously because we want to move to the next
element next level and we don't add anything to this list because we are not including this current
element in our answer in a further answer else we are picking the current element so for that first
## [18:30]
what we have to do is we have to take this combination right and we need to add it
to our list that means the current element is nums of index right and then we have added it to our
answer and then we need to pass this to our helper function so this is nums index plus one that means
we have increased the index we're moving on to the next element and now since we have picked the
current element we are going to pass this list right to the recursive function so these are the two
combinations do not pick the element pick the current element right and then we have to also take care
## [19:00]
of the base case what will be the base case if your index has reached the end of the area that is nums
dot length this would be equal to your vector of size if you're coding in c plus plus what you will
do is that means you have reached the last level right that means you have got one of your plausible
answers that means and you have one of the plausible answers resides in this list so what you would
do is you would add it to your final answer or your main answer so it's basically let's say you've got this
answer and you're adding it to this particular bigger list so final answer dot add combinations
from so far right and you would simply return okay so is this code clear like i would not run it right
## [19:30]
now but is the algorithm clear to you or the code clear to you
yeah one bracket is missing
okay okay repeat okay cool see
we created a helper function okay and we have a list of list of integer that that contains our final answer
okay that would contain our final answer because in the output we can see that it is returning a list
## [20:00]
of list or an array of arrays list is basically an area dynamic array right similar to vectors in c
plus plus right so now you see that so basically we created out this will contain our this list of
list or this array of array will contain our final answer okay so we just instantiate it that's
it now we created a helper class helper function where we are passing this main array this index
points to the current index where we are standing where we have to pick and make a decision that
whether we want to include this element or not right because we have to go through every element
right and we have to take a decision whether we want to include this current element or not so this
## [20:30]
index basically denotes the current element right and then this list is basically your combinations
that is being formed so far right so for example let's say when we were uh during the dry run right
we started from an entry array and then we took a decision of including one and not including one
right so when we include one right so we have to store this in somewhere right because this would
go and this would contribute to your answer finally similarly we also have to store this
somewhere as well similarly from here from one we also took a decision whether we should include two
or we should not include two so this company so we have to store these things right so here also
this will be like two if you want to include two if you don't want to include two right similarly in
## [21:00]
the next level this would be if you want to include three so this will be one two three
and so on so all these this this intermediate answers right these are not the final answers
right because the final answer will only come when we sell the final combination will only come
arrive when we come arrive at the last index right scan through all the elements but these are
intermediate combinations that are being formed so far right so we need to store it somewhere and that is the
duty of this list to store this uh intermediate combinations that are being formed so far so
that when we reach the base case we would be able to add this particular thing to our final answer
## [21:30]
for example let's say when we reach the end let's say we can find a combination let's say one two or
one three or one two three just at the end right see one two three is being formed at the last level
so we would add this one two three which is a list to our list of lists that contains our final answer
right is this thing clear that what is the duty of this combination so far
cool okay
so now what happens is uh okay so now what we are doing is so whenever we reach the end right that
means we have no elements to pick so what we would do we would simply add this combination form so far
## [22:00]
to our final answer and return that's it i mean we have found one answer that means you have reached
the end of our solution okay now if you have not reached the end i mean we still have elements to
pick so now we are standing at a particular element now this part comes in the picture the main recursive
recursive recursion part comes here okay we have two options right now okay one is we do not pick
the current element or we do not include the current element let's say like this do not include
the current element in our answer or in our combination or include the current element in our
## [22:30]
combination okay so if we don't do not include the current element combination we don't need to add it
to this list right so we'll simply pass to this helper function this array increase the index because
you want to move to the next index and next element and this array as it is right now if you want to
include the current element in a combination what we would first do is we would add combination forms
of i mean we will just basically add the current element to this list right and then we would call
this helper function and then we would pass this modified list where we just added this current element
and we would increase the index right because we want to move to the next element and that's it that's it
right so is this thing now a little bit clear yeah i think i would come to that don't worry but is
## [23:00]
this this is i'm still at the pseudo code this is not i mean if i run this or if you run this
we'll get into errors right i mean there are still things to be done but that is not from
an algorithm side that is more from the programming language side so that is why i kept it separate
i'm trying to keep the algorithm separate i'm trying to make you understand the algorithm
first the nuances of the programming languages i would come later because that is not that
important you will eventually figure that out right but anyway i would explain it for the sake of
this problem and the code but is this pseudo code clear let me take a poll and let me understand at least
this algorithm is clear so let me
## [23:30]
launch a poll
um
okay i don't know there's some issue with the pool in the launch in the pool
## [24:00]
just a second
okay there's some then some issue with the launching the poll i think i don't have access or
something uh this is weird
anyway um yeah but is this is this uh is this clear guys like is this pseudo code clear before i
actually try to
pull would have been better let's understand let me try it again
## [24:30]
okay okay okay actually uh like there are a couple of couple of yes there are a couple of uh
people saying no not here so i'm not able to figure out how many people what is the percentage
like uh but yeah i mean i let me okay so let me again uh probably do a dry run right uh with the code because a couple of people are saying things are not clear uh i think the poll would have helped just hold on for a couple of minutes but
## [25:00]
yeah i have message in the group uh they were coming up to the poll
just one second now we are getting the poll done i don't know why i don't have access to the poll but
uh don't worry this is i'm just new so maybe
## [25:30]
yeah so this is this is the debate right now some people are saying to move on some people are saying
things are not clear so that is why a poll is important uh but see i i feel that it's at the end of
the day what you can do is if if the certain thing is not clear right i know recursion is not a thing
that you can grasp easily right i mean it you would face issues right if you haven't solved similar
problems uh or if you're solving a problem for the first time so all you want to do is after the class
you've got to spend some time right and you will take this code and write on this on your own i can
also do that for now if you wish to but for many people it might be boring right so that's why i want
to see the scale that how many of how many of you things appear or not that's why i was waiting for
## [26:00]
the poll just a second let me see if the poll is here
so whatever i explained right whatever i explained in the uh
oh in the pseudo code right it is exactly that whatever i explained in the algorithm it is
exactly doing that uh so uh okay just a second i don't know why this code is not created
## [26:30]
no you should not use a return now because see it's not about c plus plus or java it's the same
uh from a function perspective you're not returning anything right over here so that's why it should be
wide right they're not returning anything uh by the question
could you please explain uh i am mostly going to use java rahul but c plus plus also works uh
there's not much difference uh did you explain a part combination form power is a list but then
## [27:00]
finance is a list of this okay see uh this is a list of list right i mean this is the final output
okay let me let me just uh explain to you things i understand this there's a bit of a doubt so
let me share the screen again like and one okay
## [27:30]
i'm sorry for the poll and all these will be taken care of in further classes because a few things are
not set up so yeah so see first of all if you see what is our answer what does our answer look like
so let's say we have an array which isn't just an array right what is one two three so our answers
are an empty array as just a single one two three right one two one three one two three right this
is the answer did i mean something two three is also there right so here it is our answer is
basically a list of lists or an array of basically a 2d array simple right so since we are using list
## [28:00]
because you can see that these none of these arrays are of fixed sizes sizes because this is a size zero
this array is of size one these are of size three so you can understand right that's why uh a list is
an area of dynamic size right where you don't need to redefine the size so now that is why it is a list
of list so our final answer if you see the code our final answer is basically our a list of list okay
and this combinations that were being formed so far what is exactly that so you see that when we were doing
## [28:30]
this dry run we picked one right so when we picked one so we need to store this one somewhere right so
let's say this is the first regression level let's say this is this is this is where we are starting
the helper function okay now this helper function is including is that index zero right so it is an index
video.
## [29:00]
Thank you.
## [29:30]
Thank you.
## [30:00]
Thank you.
## [30:30]
Thank you.
## [31:00]
Thank you.
## [31:30]
Thank you.
## [32:00]
Thank you.
## [32:30]
Thank you.
## [33:00]
Thank you.
## [33:30]
Thank you.
## [34:00]
Thank you.
## [34:30]
Thank you.
## [35:00]
Thank you.
## [35:30]
Thank you.
## [36:00]
Thank you.
## [36:30]
Thank you.
## [37:00]
Thank you.
## [37:30]
Thank you.
## [38:00]
Thank you.
## [38:30]
Thank you.
## [39:00]
Thank you.
## [39:30]
Thank you.
## [40:00]
Thank you.
## [40:30]
Thank you.
## [41:00]
Thank you.
## [41:30]
Thank you.
## [42:00]
Thank you.
## [42:30]
Thank you.
## [43:00]
Thank you.
## [43:30]
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
## [44:00]
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
to include a final answer but here now if you go and run this would give an error right you will
see to that this will give a wrong answer okay the reason is that whether in c plus plus or whether
in java right the problem is this is now a language agnostic problem this is not a uh not nothing
## [44:30]
related to the algorithm right so this is basically a list right and whenever you pass a list or a
vector by reference in c plus to a particular function what happens is this list that you pass
here for example you pass this particular list to this particular function again right they are they
are being passed by memory address or by reference not by value in other words this list is not being
copied here a separate copy is not being made right so basically the memory address is is being passed
as a result whenever you are making further changes to this list it is affecting your other answers
## [45:00]
right so it is just a concept of shallow copy versus deep copy or passing by value versus passing by
reference does that thing make sense to you like are you guys aware of it yes right yeah it's a language
specific thing right so it's very straightforward so all you have to understand is whether in java or
whether in c plus plus right if you if uh especially in java right uh whenever you're passing this list
it is being passed by reference that is the memory address is being passed and it is not passed by value
right so as a result uh what you need to ensure is since you are mutating the list here so when you're
## [45:30]
not picking the current element it's fine you're not mutating the list but when you are mutating the
list right over here all you got to do is you have to again put it back to the original configuration so we
have to write this line of code again where you have to basically remove the last element that
you just added right so combinations dot remove combinations dot size minus one in c pluses also
to do that right because if you're especially for passing the vector by difference right okay so what
we did just now since we were adding this index once after our recursive function is being called
just after this line we are removing it we are removing this particular element that we just added
## [46:00]
so that we don't end up mutating that list and this is also what you can call backtracking
right this is also called backtracking but here i'm not getting into backtracking as of now just i mean
i would get into backtracking in some future classes otherwise you would get confused but yeah
this is what we are doing so this is just the concept of the language right and here also we have
to ensure that we are making a copy of this of this of this list before we add it to our final answer
right otherwise the final answer will contain all the same values right so let's say if you don't do
that i will just show you if you don't do this okay you will see all the answers will have the same value
## [46:30]
because now they're all pointing to the see all of them are empty because now they're all pointing to
the same memory address so that's why every time we add a new answer we have to make a copy
of this particular array of this particular list similarly in vector okay for vector you don't need
to add this line right when you do in c++ because in c++ the corresponding function is a pushback
function right and pushback takes care of this so in c++ this line is not required but in c++ this line
would be required okay but in java the add function doesn't take care of uh the uh this copying thing right
## [47:00]
so now if you run the code you see this is accepted and if i go and submit this should pass
okay so is this thing clear to you i will just paste the code
yeah we removed the uh element because see as i said once you are adding this particular element to
this list this list is being passed as memory right by memory address so to every states to every states
they all have the same list at the end right because there's only one list being created in the memory
## [47:30]
and then all the recursive states are using that same name the same list so if you're adding this
number or this particular element we have to ensure we are not uh we are not intruding into
others answer therefore whenever we are adding it and we are calling our recursive function once our
recursive function is executed we are doing a cleanup job where we are removing the element that we added to
this list so that when the next state takes this list they don't include the unintended element that
didn't intend to that we wanted that our recursion state wanted to but their state didn't want to
## [48:00]
the new array list is added because we want to make a copy of this final answer that's it because
see again all this particular combinations form so far is only one in the memory right there's only one
instance of it in the memory but when we are adding it to find this final answer we need eight
instances because they're eight different answers right so if you don't make a copy of this one
instance then every element every element like each of these elements will be pointing to that one
memory address right and that would give us the same answer so if you remove this we saw that
we are getting all empty arrays the reason is they're all now pointing to the same memory address and
## [48:30]
all of them are now empty because every time we have added a new element we have at the end we have
removed it right so therefore whenever we are adding new element right we have we got to remove it
and also when we're adding it to the final answer we would make a copy of this so this is
a very much a language specific thing even in c plus plus you've got to do this uh for c plus plus
this line is not important because in c plus plus in vectors the pushback method are two overloaded
methods right where you are if you are passing by reference this copying thing is automatically
taking care of them here we have to copy it on our own and how we are doing that we are creating a
new list where you are if you pass where if you pass a list in the constructor they create a new
## [49:00]
error list they make a copy of this error list and they return it and that is the copied element is
being added to the final answer it's fine i will share the i will i will share the thing later let me
share the code later if you can't copy it see i mean again if even if you think you're not getting
certain things we would solve same variety of problems again and again there are a lot of problems
on this right so once you start solving these problems you would figure out a pattern on your
own it's it's not that hard yeah i understand this is the first problem not very conversant with
## [49:30]
dsa you are not very conversant with recursion right but since it's the first problem you would face
issues right but as we solve more and more of these problems the second problem is extremely related to
this right so when we solve the same problem another problem of this kind things would start getting
more clear so you've got to give it time right these are not very easy topics i would say if you're a
complete beginner no it is index equals to that means uh if you're standing at num dot line minus one
farad that means there is another there's the last element you are not considering right because you also
need to take a decision on behalf of the last element whether to include it or not right
cool uh let us uh take a poll let me see if i
## [50:00]
i don't know why am i not able to create a poll but polls are very important
uh okay i will just ask him to create another poll just to see if we are even here
## [50:30]
can we pass new list each time new list each time to call helper no that won't make sense right
because you have to store that answer right if you're creating new list you are basically
we are passing okay so let me again shift it to ipad to answer your question
see this is your list right
## [51:00]
did it go
so these all are your list right this one two one right so from here let's see you're standing at
this particular index and you're saying what if you pass our empty uh a new error list to a to the next
helper helper function right so let's you're standing at here and you pass our empty array list so then
this information would be lost you know so let's you're standing at here you have to send this one to
this because you're adding two to this one or you're adding right so so therefore you need you can't
pass an empty array list because if you're passing an empty and if you're creating a new array list that
## [51:30]
is essentially an empty array list and if you're passing an empty list this information is lost the
information of the previous level is lost right because you have to build or answer on top of that
information from the previous level right and we were and uh we were creating a copy it's because
that if you're not creating a copy all of these answers would be pointing to same element right
okay
thanks
okay let me see first
## [52:00]
okay i have to first get this whole thing sorted because i don't know for some reason i'm not able
to create the pool myself uh otherwise it's a bit of an issue to understand but yeah this
i'll sort this out don't worry let me try it again
and yeah for some this piece might be a bit fast some for some the pace might be extremely slow so bear
with me i mean since i don't know where you guys stand so once i get hold of it probably my next
week you will be able to anyway we are going to start things on scratch so uh things would be good
## [52:30]
yeah i'm not getting the relaunch option that's the problem
okay let me okay now i think i got the wrong button okay so i've created a poll guys
okay it seems pretty good i see 90 of you
yeah i think i think 88 percent of you guys are mostly clear 80 90 percent which is pretty good i
would say so okay so shall we move on to the next question
## [53:00]
the next question is really much related to this is the next question is a slightly harder version
of uh the this particular problem right so uh yeah i will discuss that in the next after i solve
this problem i will discuss in the next 15 minutes of this class right uh whatever how are we going
to move right with this class because see i it's just my second class last one of the trial session
uh so i mean i got to understand it where things stand whatever what you guys have been taught so
you will see okay yeah i am from kolkata
## [53:30]
optimization in terms of not real okay so one thing which i didn't discuss is what is the time
complexity of this the time complexity is going to be two to the power n right because they're two to
the power n combinations right and if you consider copying the list as a time complexity then you can
say it's two to the power n into n because of the base case we have to copy those lists right so yeah
that's about it no you can't optimize this you can solve it in an iterative way there are two
approaches one is using a bitwise method to solve this or another way the bfs method to solve this so
that is one of my favorite approaches using the bfs method to solve this where this
## [54:00]
jhanjat of recursion is not there it is like a far intuitive way to solve but i deliberately code it out in
recursion because i want you guys to understand this concept because this concept is of picking and not
picking would be extremely important going forward okay
yeah no no see the last element of the array is at length or length minus one right and we cannot
discard that right because we have to pick that but era dot length means we are okay so we are
considering zero based indexing right so if you're so if you're starting from zero your last
element would be error dot n minus one enough cool uh let's move on to the next problem okay i think
## [54:30]
yeah let's move on to the next problem so let us let me first let's do it first now okay so here the
problem says uh so this is a very famous problem right this is what you call a combination sum
so this problem says that you are given an array right of let's say two three six and seven okay and
you're given a target okay now they are saying that pick a subset of this array which whose sum is
## [55:00]
equivalent to this given target okay so for example let's say that one of these combinations can be
two two three in the previous problem what you are doing we are just blindly printing all the subsets
here we are filtering subsets where we are saying we have added an extra condition don't give me all
the subsets only give me those subsets that sum up to a given value that is target okay so here you can see
two two three is one value seven is another value right so yeah i think these two are the only
## [55:30]
subsets that can be formed let's say for two three five and let's say the target is eight okay in this
case two three can be one subset that sums up to eight three five can be one subsets that sums up to
eight right uh are there any more possibilities yes there are uh okay sorry not two three two three three
yeah two three three is one subset that sums up to eight and three five is one subset that sums up to
eight then also okay so now one thing let me first try to do now okay so now you might be questioning
## [56:00]
that where the second three is coming from because here we have only one three in the main array right
yeah so this problem is this problem is gets hard a bit on this level where it is saying that you can
pick a multiple pick a particular element multiple times you can pick a particular element multiple
times in your problem in your answer so therefore your two if you pick two more four times that also
contributes to your answer right so for this there will be three answers one is two three three three
three five five three five and two uh two picked up four times to give you this answer eight right
## [56:30]
so to sum this up you would be given an array you would be given a target and you have to
come up with a combination of numbers where you can each where you can pick each element multiple
times in your answer right and you have to return all those combinations let's sum up to a given
target okay so in this case you had the main array is two three six seven your target was seven so you
just your answer was uh uh two two three right and directly seven right here you had two three five and
your target was eight so one of your answers was two three three where you picked three twice one was
## [57:00]
three five and your one was picking two four times is this question clear what are we trying to do
okay so we're going to take a quick poll take a quick poll take a quick poll
not really a tough question it's a medium question but some of you might find it a bit
tough because you're starting with recursion right and and uh yeah i mean i would try to wrap it up
pretty fast because i have to keep last 10 minutes to discuss uh what we are going to do forward
## [57:30]
okay cool i think i think 80 83 85 80 percent of you have understood this question
uh it's not about duplicate element don't think of it in that way think of it as where you can
repeat multiple elements right yeah you can say you're right with you it's not just about subsets
because subsets may you don't pick one element more than once but yeah i mean you're right when
you say that yeah now the class will be till 11 mostly i guess it can extend with 10 15 minutes
yeah there are situations which just recursion is the most optimal choice okay cool i think 80
## [58:00]
of you understand this understood this question so let me just move forward if you even if you don't
understand the question you would slowly uh get the hang of things i'm not sure whether we would
have time to code this out today if not you would definitely code it out tomorrow i mean in the
next class on thursday okay so how do we approach this problem right so let's say we have
two three six seven right or let's take uh this example this example is slightly better two three five
two three five when a target is eight okay now we have to so what are the conditions one find out
## [58:30]
different combinations that sum up two target that is eight in this case right and your combination
can contain a single element
multiple times okay
cool so that's why you see in your answer of this two three five and target is eight you pick three
## [59:00]
multiple times three five and you pick two multiple times right so how do we approach this so let me
write it again two three five your target is eight so let's try to understand so whenever you are
thinking of any combination problem i just told you try to think of in this way okay whether we should
pick this particular element or we do not pick this particular element it's that simple just bring
this problem to this granular part where at each element try to think from each element's perspective
because in recursion when you're writing the recursive code right you're writing the recursive code from
an individual element's perspective and you are thinking that okay if that works for that particular
element it will work for all the other elements so you are thinking from an individual's perspective
## [59:30]
right so here we would also think from an individual individual's perspective where we would be like okay
you're initially starting off with an empty array and we are at level zero that means we are at index zero right and here we have two
numbers okay one is we pick this particular element two and we don't pick this particular element to an
answer so what happens if we pick this element two right so again this combinations form so far
is basically denoted by this don't get confused again these are all denoted by your combinations
form so far so when you make pick two in your answer when you include two in your answer your
## [60:00]
combinations form so far is two that means the list that we were passing around in helper function
here also we are going to do the same thing when we write the code okay so this is two now if you don't pick two this is
your this is empty right but again there's a little bit of cash here when you pick two you can again pick
two right so therefore your index here would be equals to zero you won't increase the index previously
in the last problem in the subset problem we were always increasing the index right irrespective of
whether we were picking if you go and check the code we whether we were picking or not picking
that particular element we were always increasing the index by one here when we are picking a particular
## [60:30]
element we are saying hey hang on we can again pick this particular element because this particular
element can come in and answer multiple times consider this case now where you when you are
picking two two two we have picked two four times so here when we are saying hey we can we are
picking this particular element we are optimistic about the fact that we can pick it again and as a
result we won't increase the index the index will still be at zero so here your recursion state
right so this this is a recursion state your recursion state is in order two things one is your index
and the other thing is your combinations form so far in the subset problem your recursion state was
only defined by the combination form so far because your index was always increasing by one
## [61:00]
right so here since you're not picking two your index let me delete it
so that we can get no space
here your combination form so far is empty because you have not picked two and since you have not
picked two you're saying okay i'm not picked two i don't need this element i won't pick it up again
right so therefore you are increasing the index by one because you are saying hey i have not picked
two so i'm not going to pick it ever again i'm not going to pick the pick this element ever again
right so that is why you are increasing the index by one now here again from here you have two choices
## [61:30]
one is to again pick two so if you again pick two now your recursion state your combination form so far
looks like two two right and your index is again zero because again you can pick two you have picked
two again you can pick two and from here you say no no i don't want to pick two i already picked two
once i don't want to pick two so here your cf will look like two and your index will increase by one so
basically whenever you're deciding to not pick a particular element then only you're increasing your
index when you're deciding of not uh picking a particular element you are not increasing that
## [62:00]
particular element okay so understand this very careful okay
just let me go to the chance what you guys are saying
a greedy approach
anyway let's okay okay so again if you come here now we are at index one right so at index one we have two
choices we pick three so if we pick three this will be like three right and our index will still be one
because we can again pick three and if you don't pick three this would be an empty and your index will
## [62:30]
increase to two right now from here we can again pick two and our index will be equals to zero and
we won't pick two and this time our index will be equals to one and in this way it will go along
and from here again let's say we will again pick two and our index will be zero right and we won't pick two
and now our index will increase by one so here now we see that we have reached the target
right so whenever we reach the target we can just add this combination into our final answer
right so that will be our base case now let's say we come to a point where let's say
## [63:00]
so let's try to understand also the base cases what can be the base cases one is we have
reached our target okay that means the sum of the combination that has been formed so far is
equal to the target then what we do is we add that combination form so far into our final answer
okay combination form so far right the second one thing the terminating condition can be when
the sum of the combination forms of our array is greater than the target that means there is no
point in continuing any further because already the sum is greater than the target so if you keep on
## [63:30]
adding more elements it doesn't make sense because it is going to increase it is going to it is never
going to equal to the target right so then we can terminate in this case all the terminating conditions
and the other base case would be that when you are run out of uh when you have like exhausted
all the elements in the array right when your index is because equals equals to r dot length
like that's what we were doing in the previous problem so these are your three terminating
conditions when you reach your target you will just add your final answer right and your some of the
uh combination that has informed surprise already doesn't target you don't need to check any further
## [64:00]
because it does it you understand that it's a wrong path that we are going and it is not going to give us
any sum which is equal to target or else we have decreased the end of the array there's no more
elements left right so then when when when any of these three base conditions match then we know
we have to terminate terminate recursion right else else we have again two options one is we do not
include our current element in our in our combination form so far or in our answer or we include
## [64:30]
the current element in our cf cfs combination for the array that we are passing in the previous helper
function so now if we do not include we will do our helper function where we would say key the array
that is the original array we would increase our index because we are saying we have already picked
we are not going to pick this element anymore just pass on and and our cf right and if we include
the current element then what we will do is first we will add cf dot add uh okay another thing we
need to pass is the target right because there is another thing that is the target right target is
also another thing we need to pass so therefore uh just let me
## [65:00]
yeah so here the target you have to pass right that what is the target sum that is intended and we pass
this right and the target doesn't change it doesn't decrease because we have not included our current
element here what we would do is when we are including the current element first we would add the error of
index the current index to this array right then we will call the helper function we'll pass this array
## [65:30]
we won't increase the index because since we have decided to pick this current element we can
again think we can again uh include it right just as we saw here we included two that means we
can again include two right so that is why we are not increasing the index here and now we are
reducing the target because we have already picked so let's say we have eight right and we've
already picked two and two so now the target that we'll address left to achieve this achieve is
four right so we are doing target minus the element that we just picked that is ar of
ind right target minus elephant and the combination that is forms of one right and at the end uh we
## [66:00]
would remove the current last element because just as we saw we are passed by reference so therefore
we do need to do a cleanup job this is now related to the algorithm this is more about you know taking
care of the programming nuances because we know that uh since this this cf is going to be pointed by
is going to have only one instance so we need to remove we need to do this cleanup once we have found our
uh recursive function so that it doesn't uh intrude into others answers right so is this is a pseudo
code here that this is the base condition there's the base condition these three are now the base
condition and now again there's the same logic that whether we want to include or we don't want
## [66:30]
to include for everyone basis on the perspective of each element if we want to include our current
element then what we do is if we don't want to include then we just say okay just move on to
the next index we don't bother about this current element anymore we don't decrease our
target and we just pass the cf list if we decide to include this current element we say okay
first add this to the cf list then call the helper function but hang on don't
increase the index because we might again include this this particular element in our answer right
decrease the reduce the target right and pass the cf and after this helper function is done we need
to do a cleanup that is why we need to do cf.removear event just like previously what we're doing
in the subset wallet thing as well that we are removing after we are the element that we just
## [67:00]
added after calling our recursive function i will show you the sweet code number is uh
39 i will just score it out i think we have some time but is this is this in here
let me again take a quick poll
uh yeah
just put uh okay i think 75 percent i see people have understood 75 percent but still
## [67:30]
uh i want to understand where are you guys not here which is which is what part is bothering you
i want this number to be at least 80 percent currently it is 74 75 so what part is bothering you
this is uh 39 combination sum this is the name of the problem we just search it you will understand
see i mean just i will just show you the code okay i did code it out i quoted it out before just to
save some time like i can quote in front of you as well but i think we're already short of time so
## [68:00]
let me just show you the previous code see the code first
okay see this is the solution right see if your target is equal to zero right that means you have
reached your answer you have what one what one answer so what you're doing is you're adding your
final answer and you're making a copy of similarly to what we were doing last right we're adding this
combinations that is formed so far that is this list right here i just gave normal variable names
because i was calling for myself so yeah okay now your another base condition is what if your index
## [68:30]
has already reached the last element right and all or else your target is less than zero means
your target has your the sum of the this particular cf has already surpassed your target
so in that case you know you're on the wrong path you didn't find any answer and it is returning
right because if you had to find an answer you would have found it here so this condition
didn't match and now you're at a point where you are you have exhausted all the elements or your
target is already less than zero you would never find the answer so just return don't do all these
things right don't waste time now your base conditions are not met that means you're still good for
finding the answer so what you would do is you would just say okay i won't pick any element or i won't
## [69:00]
pick the current element so if you're not picking the current element the target doesn't reduce
you increase the index by one and you keep the cf as it is next option is to uh to pick the element
right to include the current element so first you add this current index right and then you are
decreasing the target but here you are not increasing the index the reason being you can't pick this
element again if this problem would have told you the variation of the problem would have been
hey uh you can't pick up one single element multiple time in that case then we would have
done index plus one here as well just we were doing in the subset problem but here they have put a trick to this
problem made it a bit tricky by saying hey you can include this particular element more than once
right so that is why since we can include more one element more than once therefore we are not
## [69:30]
increasing the index because we can again include this element in the next recursive recursion call
at the next level right but again if they are told hey you can only include one time only then it was
index plus one here as well since it is not we can include it multiple times we won't increase the index
and we are passing this list and here i've just said that this is this is solved uh this problem is
solved we are removing it from the list uh this element from the list so that it doesn't interfere with
others solution right just as we were doing in the subsets problem so if you compare this code with
the subsets code you would just see that everything is seen it's just that this is the extra base
condition that we have where the target is less than zero where you have an extra parameter but the main
## [70:00]
thing is in the subset problem we were always increasing the index here since we can pick an element
multiple times when you're picking an element when we are taking a decision of picking element we're not
increasing the index let me take a poll again and see if this this code makes clear to you
if you understood the previous problem well this would make sense to you there's not much difference
## [70:30]
between these two problems but if i not understood the previous problem i admit that this problem won't
make much sense to you i see that 70 72 percent are good
## [71:00]
huh target minus candidate index is because your target is getting reduced now because you're adding
one element right so when you're including one element so let's say your target was eight and
you've already included two and two right so now with that two and two your you only need to get four
right we are creating helper function outside because if you see this uh this main function that you
## [71:30]
have got this this doesn't match with the signature with the helper function because you need to pass
these things right and this is not included here so therefore you need to create a helper function
i already explained the pseudo code right when i was explaining
okay let me most of you get it which is a good thing but
## [72:00]
let me again uh just for the last time maybe give you a quick
yeah so you had two three five right and the target was eight so initially we're starting with an empty
array right and your index was zero and here you had an option of picking two so if you're picking two
## [72:30]
you're not increasing the index if you're picking sorry yeah and if you're not picking two then
you're increasing the index right now here you are uh picking two again because your index is zero
so your decision of picking an element which element you want to pick or not uh is depending
on your index right so here you again decide to include two and as a result your index doesn't
increase your index is still zero and here you're let's say you're you're you're think that
you think that okay i don't want to pick two again so your index increases by one similarly
here your index is one so decision is about picking three or not so you let's say you pick three to answer
and you don't pick so if you pick three to answer your index will still
## [73:00]
be at one and if you pick three to answer your index will be at two okay so now let's say at two you
again decide of picking two index will remain at zero since you pick two and here your index let's
you don't pick two again so your index will now increase right similarly for here for two if you
again pick two right your index would be remain as one right and again if you pick uh if you don't
uh pick two then your index will remain as two and next will be equal to two right so i mean multiple
combinations will happen so let's say now here as well if you pick two again
## [73:30]
your index will still be zero and but you see that hey you have reached your answer right so this answer
will be added to your list right okay and else let's say you don't pick two so it will be two two two
two and your index will be equals to one so it will just be like this it will continue in this way right
till it reaches the base case so let's say example from here where index is one lets you pick two two
three okay the index is one so you want to your question is whether you want to pick three or not
right and now when you pick three your index is still one but here you find you've reached the answer
## [74:00]
so there's no the recursion three will terminate here right but for here when you don't pick three
it will be two two and your index will be equal to two because you don't pick three right so you've got
this answer this answer right and let's say also when you are at here right so let's say now you
say i again pick three so index will still be one and let's say no i don't pick three so it will be
three and your index is equal to two right now from here you index is two that means your decision is
about picking five or not so let's you pick five right so you pick five therefore this is now being
added to your answer right index is equal to two but this is not added to the answer because it sums up to eight
right uh similarly let's say uh yeah so this is three five right so yeah i mean is this clear now
## [74:30]
because like to explain this whole three would be a bit of a mess but i i think i think it's clear i
guess now actually this is backtracking this is actually backtracking but i was i'm not very
keen to take names as of now otherwise what i've seen is mostly when students start their program
dsa journey these are these names that intimidated them a lot so the moment i say hey there's a dp
problem at the start of the problem or it's a backtracking problem you would get intimidated
right from the start so i don't want you to throw away names of buzzwords i want you to approach
any problem as a problem and then tell you okay this is back this was backtracking this was dp right
## [75:00]
cool uh i think we covered two problems which was about recursion uh if things are not clear we will
again come back to it don't worry now i just wanted to take a quick poll that whether in
the next class you want to continue with recursion recursion problems backtracking
so i already took two classes on recursion do you want to cover uh get into backtracking right
uh which is the next topic of the question you want to continue from here or you want to
uh basically start from scratch where let's say we can pick an array right to start off with so let's
## [75:30]
take a quick poll for that let me create a poll from the next class onwards let's say next class topic
next class we continue with recursion or start with backtracking i mean this will be the same we will
get into backtracking or you are not able to figure out things and you want to start let's say from a
from scratch well let's say we start on a very basic of dsa for example let's say we'll start from areas
or we can let's say learn about collections or something that no i already have a video on that
## [76:00]
so i won't oh okay so let's let's let's let's take this poll
let's launch this okay
why it is okay when this was first yeah i tried a poll i would share sure but don't worry
## [76:30]
okay the class seems pretty divided on this 51 percent
seems like a very tough call because it's 50 50 almost
okay it's 50 50 so since it's 50 50 i have to give the benefit of doubt to start from scratch
because i feel that would be more comfortable for you guys so we'll start from arrays okay we will
start from very basics of dsa we would build up uh and uh yeah one thing which i would send you is
## [77:00]
if you have the time go to this video i have this video on java collection so this if you go to this video
i have not discussed any single extra thing i have only discussed in terms of whatever you would be
requiring in terms of dsa so everyone i feel since we'll be falling around along this class just go
to this video right i have shared this in chat uh this covers collection from scratch right this will
cover how to use maps what a list what an analyst right what assets what assets if you go to this video
you would have a very clear understanding of what we in case you don't know in case you're not very
conversing with collections this is a very nice video right uh so yeah
## [77:30]
also one thing we can do is uh i mean since you've already picked up a topic we can solve
more and more recursion problem to uh i mean get comfortable with things right i mean i understand
recursion is tough but at least we have a context right i mean since we already had two classes on
this so i mean if you solve more and more recursion problems i think things would get clearer right
because arrays would be like a completely different topic altogether i mean it is a very ad hoc topic
right there are some problems that needs to be solved so i mean yeah so that's that's the thing syllabus i
## [78:00]
i would share but at first i wanted to understand where you guys stand and what are your references
so at this stage it's pretty divided 50 50 but again i wanted to understand that what you guys
people who don't have any clue at java you would learn uh trust me once you code along with me
at least the best thing that will happen is you would learn java with me because i would be explaining
## [78:30]
each and everything uh i would be explaining each and every line in the code so you would be learning java with me so
that would be at least beneficial for you because anyway you have to learn java eventually
and it's fine if you do it in c plus plus you can take the pseudocode and you can uh c plus
code pseudocode would be available right i mean it's it would be available any one of you can out there
like volunteer to help it yeah
yeah i will do that uh give me some time
cool i think we are good but uh again this had put me into a bit of a doubt uh because you guys are 50 50 on
## [79:00]
this but i personally i feel it would be better to continue with recursion because we have now solved
like couple of problems on recursion right i mean last last day we solved around two problems
today we solved around two problems and uh i personally feel if we continue with recursion
we would not lose the context right we had given some hard work to reach here right
so i mean if you want again i can take that recursion class you want if you want me to take
a recursion basics of recursion class again i am more than happy to do that
so i think for the context it's very important that we start with recursion so how many of you in
## [79:30]
case people are again i would ask this poll how many of you will just end this class with this poll
that uh how many of you want me to start recursion from scratch like whatever we thought in my last
class and don't worry about the language guys those that would be sorted trust me uh one if you don't
understand java you would understand java as we code along because i would be explaining each and every
line of code and after the class you can get any anyway you would get in c plus and anyway if you
## [80:00]
have any questions you can reach out to my instagram like uh any basic question you have i will try to
answer you can reach out to me on instagram you can search it's a public account you can reach out to
my instagram it's fine okay i think uh 55 percent of you guys want me want to redo that class i would
ask if the webinars are recorded uh if it is recorded then please go you can go through it as
well just to save some time where uh you can come with that and uh yeah if they recorded i think you
you guys can probably go and check the recording right because in the previous session i already covered
## [80:30]
recursion so if you still don't understand that the next class you will see if i want to again repeat
those topics or we can move with regression problems anyway more problems you solve you would
understand right so i don't want to waste your your time right so that is the thing he i mean what i would
suggest is we continue with recursion we continue with recursion problems yeah things might be a bit
hard recursion is not an easy topic for beginners but at least you know we we would be slowly you
would get there right and also you need to put in some efforts right cool okay i think we are good
for today um i would put the syllabus and all uh just give me a few weeks uh one or two weeks to
## [81:00]
understand how this thing works because uh i am also coming to terms terms with what do you guys want
and what you guys where do you guys currently stand because some of you seems to be pretty comfortable
some of you are not so let me give me out the time to talk out the things exact path right and uh if
not then i would probably start with very simple topics just to give you that understanding of dsm
and for others it's fine like uh even with arrays you get asked questions from arrays as well and
any questions can be sometimes really hard as well right so it's not that the areas are easy topics
or basic topics it's not like that but yeah i mean arrays doesn't have a question on arrays for
## [81:30]
example or strings for example doesn't have that basic overhead of recursion or that particular you
know thing anyway uh we'll see to that we'll see to that uh i will let you guys know about the topic of
the next class also let me give me some time to think about it okay because since it was 50 50 so
it was also i have to restructure a few things and understand uh what is the right way to go about
it so give me some time for that i will let you know about the next class probably it is going to
be on recursion but then we'll see we'll discuss right uh recording is available with recursion yeah
all these stuff you can reverse these recordings you can resolve these problems you can give it a dry
run i am very sure all these things are going to help you guys out and if still not like i am
## [82:00]
again there to take these classes doubt sessions i'm more than happy to repeat this topic so it's not a big thing
but what i want is some progress so that at least we move forward for the sake of others
and even if you face doubts we can see to it okay so yeah timing will be mostly around 9 to 11
that's what we are thinking uh so yeah and that collections video you can just paste it in chat
i would paste it again you can give it a watch you would be conversing with java a bit and you would
be uh understanding collections in case you don't so at least before the next class the homework would
be to watch that entire video it's a two hour video try to try to see that video so that at least
you understand collections how it is using java uh so that when i code along you're able to follow
## [82:30]
right and uh yeah if you are recording in c plus i'm hoping you will be knowing stl right so yeah
collections is a very important topic we even use it every day in our day-to-day work as well so it is
not related to dsa it is related to our work as well so it is that important very important topic
cool yeah it is possible i would ask to add me over there right yeah you can ask any questions on
issue but if you are in a first second year just try to learn stuff right now don't be too much
bothered about the area where you can get into final year we will see cool and it's already
11. i will be ready over here we will see you on thursday probably and um next time yeah watch the
## [83:00]
recursion video that is being recorded if possible if things are not clear then again watch this video
of today's class try to solve these problems only don't take too much of a predict if things are not
clear try to solve these problems try to run sit with these problems if any if you have any doubts
reach out to me or we will discuss in the next class right try to use the community as well right and uh
yeah so and then also do watch that collection video as well so that you are conversing with java
collections right and c plus plus stl vectors they're very similar to java collections they're not
different at all it's just the syntax that are different so yeah having said that we will get
at you for today uh have a great uh weekend guys have a great week guys and i will see you next
## [83:30]
class probably on thursday 9 p.m thanks guys good night
you
## [84:00]
you
## [84:30]
you
## [85:00]
you
you
## [85:30]
you
you
you
## [86:00]
you
you
you
you
you
you
you
you
you
## [86:30]
you
you
you
you
you
you
you
you
## [87:00]
you
you
