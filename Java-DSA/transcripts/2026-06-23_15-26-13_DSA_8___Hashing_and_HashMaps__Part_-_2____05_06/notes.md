# DSA 8 | Hashing and HashMaps (Part - 2) | 05/06

## [00:00]
hey good evening everyone
how Krishna someone 9 with it for me I got them we'll wait for few participants to join
## [00:30]
currently there at 60 yeah the recorded lectures will be a little bit
okay so spiral matrix 3 it was in homework right we will see that later because if you keep on
## [01:00]
uh visiting revisiting uh problems uh it could be a bit of an issue to you know move forward but we
will take a few doubt classes here and there and solve some problems some problems you have to put
## [01:30]
in some effort and understand okay uh because uh any day anyway the problems are there like the
solutions and are there but yeah we will see uh if it is not there we will see uh anyway we'll wait for
one two minutes I see if you let's count uh be 63 people are there any more people joining uh
yeah we will wait for uh one two minutes because I think there is an issue in sending out the link but
## [02:00]
I see less people so anyway just a quick recap before we start solving actual problems today so
really solving actual hashing problems uh in the last class we covered uh the concept of hashing
like we introduced a problem we talked about uh the problem uh where you know uh we were given to we
were given an array but we wanted to count out the frequency of all the numbers and then we have to
## [02:30]
return the number with the highest frequency so we initially started off with uh a simple approach
of creating a list of pairs and then every time uh we basically wanted to create a table sort of structure
where in the table the key would be the element and the value of that particular key would be its
frequency so in when we implemented such a structure we saw that uh like every time when we have to
query whether a particular key exists or not we have to uh literally go and search every element in
the table which was taking a linear time complexity thereby increasing our total time time complexity of
the problem uh to o of n square now the problem is that we kind of better the solution then we
## [03:00]
introduced something called a frequency array but the index was acting as the key and the element of that
index was the frequency of that particular element but there was an issue with that as well because
we saw that the maximum length of the frequency array can be the maximum number of that array and
there was a huge storage wastage of uh wastage of space right because we saw an example where there
are just five numbers but uh the largest number was 10 to the power 12 so imagine just for five
numbers we have to take 10 to the power 12 and array of 10 to the power 12 so which was like an
like a bit of overdue right so that's where hash map came into the picture where it solved this
problem of answering the question that whether a particular element exists as a key or not it gave
us the answer to the problem in constant time in average complexity constant time which you can consider constant
## [03:30]
constant time for now and as well it also helps to retrieve the corresponding value for the particular
element also we talked about sets uh where we said that sets contains only unique elements and sets
also retrieves an element in one time also adds an element in one time also removes an element in
one thing so these were the concepts that we discovered that discussed in the last class and
we also talked so i also showed you the code that how can implement a hash map in uh in java how
can you implement hashing in java both hash map and has it so i hope that you guys have
revised those concepts and even if you're not very familiar uh with hash maps and assets today when we could actually
coding things out these those things would get clear right good so having said that we will jump to the
## [04:00]
problems uh uh can't see i don't know why there is a little bit less time but anyway we will continue
with the class uh i see more people joining in so okay so the first problem what we're going to solve
this is going to be an easy problem but later on we are going to move to the second third and fourth
problems are all medium medium hard problems actually passed in interviews right first problem uh this
is called famously called two sum you will not take much problem much time to solve this problem
this is just a problem to give you an insight of how hashing works and when you should accuse hashing
and how hashing is right so these problems would be the base of all the important medium or hard
## [04:30]
level problem that would be solved henceforth right but it is very important to understand this problem
this problem is very simple you have said that you're given an array of numbers right and this array
is not sorted okay this is not sorted not sorted it can be any random order let's say 7 1 let's let me take
that example let's say it is 2 7 11 15 okay so 2 7
yeah 2 7 11 15 there is a for element right and let's say there is another input that is something
## [05:00]
called target okay now it is saying that give me give me the index of those two numbers which adds up to
this given target now what does this mean for example you see there are two numbers if you pick two numbers
that is two and seven it adds up to the given target that is nine okay so your answer would be the two
is index that is zero and seven index that is one so your answer would be zero one you have to return
this as an array okay okay now let's say let's take another example uh let's say this error is equals
to three two four and the target is equals to six so you can see that four and two are those two
## [05:30]
numbers that adds up to six okay so two's index is zero sorry two's index is one okay and one's index is
two so we will return one two okay next let's take another example let's say three three so and let's
say target is um something called uh five okay okay uh okay so this this would be an invalid output
so one thing which i didn't mention uh is let's say this this this input right which i just talked
about ar dot equals to three three and your target is five you can clearly see here that there would
be no solution at all because none of these numbers add up to this given target so it will make things
## [06:00]
easier for you the question is saying that there will always exist one solution right so you can
let's just assume that that there will always exist a pair of two numbers that will add up to the given
target right and all you have to do is you have to return the indices of those two numbers right
okay cool uh another thing is let's say that arr is equals to three and your target is six so you
cannot return three three because you cannot use the same number twice so that is also very important
okay so yeah so i think the problem is clear that you're given an array you have to find the
indices of two numbers x and y right that adds up to the given target where x plus y is equals to target
## [06:30]
if x plus y is equal to target for x and y are two elements in that array return the index of x and
return the index of y in an array of an array format which would contain two elements so this is this
is basically the problem i hope this problem is clear let's take a quick poll
we didn't miss anything i didn't miss anything uh i mean we just started a problem which is a very
easy problem it's called two sum uh it's a very famous problem 94 percent says things are clear so we
will move on with the solution cool i don't want to spend a lot of time with this problem it's a very easy
problem so what is the brute force approach to this problem the brute force approach would be running to
## [07:00]
four loops and i would say for int i is equals to zero i less than era dot length let's call it n where
n is the number of elements n is equals to error dot length right and then again i would run another
loop at int i equal j equals to i plus one j won't be equals to i because we cannot take the same element
both elements needs to be different so that is why j equals to i plus one j less than n and j plus
plus this means that we are taking two elements we are trying all combinations of elements right
so we will now check that if my error of i plus the error of j is equals to equals to target
right that means we have found a solution so what we'll do is we will return
## [07:30]
new int of two numbers one is error of zero error of i and error of j that's it okay and since there
will always be a solution so we don't need to worry about the case where we don't find a solution right
so this is basically the brute force approach and as you can see there are two fall loops involved
here because we are trying all the combinations of two numbers so the time complexity will come out
to be o of n square and the space complexity for this will be o of one constant space because
we haven't used any extra space right now the interviewer ask you he hey you're given an o n
square solution this is the brute force but can you optimize this solution okay so first of all is
## [08:00]
the brute force clear let's take a quick poll or at least just write it down in chat if you have any
doubts so far monday and wednesday uh 9 to 11 will be the classes okay today we i just uh we phone the
class a bit because i have to pack my pants i'm leaving tomorrow from my hometown so yeah
but it will be 91 okay uh krishna see there are there is an array and there's a target so the
question is ask you to find you give me two numbers right uh that you come that you did pick from this
array which sums up to this given target that's it and there will always exist a solution okay so this
## [08:30]
is what and what we did is we did a brute force solution where we basically uh like used all the
combinations of the two numbers and if we found that if these two numbers come up to the given target
we simply return the index of the two targets sorry what i missed over here is we need to return the
index so that is why it won't be the two numbers it will be the index of the two numbers right so it will be
new in uh i comma g that's it okay cool so 93 percent says things are clear uh
because i want to so i because this question asked me to return these two indices as an array format
## [09:00]
that's all okay someone said two pointer no two pointer is not the best solution to this problem
uh because okay uh i told you in the beginning that this array is not sorted again so if you want to
use a two-pointer approach over here how would you how would you use this two-point approach like you need to
change the property of this array this is just an internal giving two-point resolution would work
right but for that basically you have to sort that and then only your two-pointer approach will work
so the thing is when you sort this array okay your time complexity will become o of n log n because the
sorting is involved so your time complexity will be o of n log n and your space complexity whatever
## [09:30]
it be like that is not important so definitely it is better than your on square approach but it is not
the best approach there is an on approach to this we will see that however however
okay so for this for this when you sort this area and use a two-pointed approach for sorting it takes
over n log n time and the two-pointed approach that you were talking about takes over over in time
right this is the two-point approach right now when the question would come like this there is
another problem which i would give you as homework right that when the input array is sorted in itself
then this o of n log n will go out of picture because the array is sorted the input array is sorted in
itself so then your two-pointer solution would be often and that would work anyway let's not confuse
## [10:00]
things as of now the two let's just say if we are going with two-pointer approach that will be over and
log n because you have to sort that array and we know that array input array is not sorted so how
can we bring it down from o of n squared to o of n right what i thought right now was a brute force
approach right it is simple brute force approach just think that how would you approach this problem
you are given two numbers you have to find out the two numbers uh which sum up the given target so
what you would do is you would pick one number and try to see i try to find another number so what are
we trying to do here let's understand let's analyze the brute force approach here right so what we are
doing in this first wall loop when we write for int i equals to zero i less than n and i plus plus what we are
trying to do is we are trying to pick each number in that array right so let's say this is the array
## [10:30]
two three five seven right and what are we trying to do is we are trying to first pick two and then
we are running this loop for int j equals to i plus one uh j less than n and j plus plus right so
what are we trying to do is we're going to pick this two right and we are trying so we are picking
two as one pair and we are trying out all other pairs which sum up to the given target and the
moment we find that the pair which sums up to the given target we return that pair that's what
we're doing right similarly for three what we're doing is we're checking all the targets so
three we will pair it with five we'll play with seven and then for five we will pair it for seven
## [11:00]
right so this is exactly this is exactly what we're doing right makes sense so now
let's try to understand uh so i hope that this is clear it is the brute force approach so for every
number every number we are trying to find a check it's pairing with the all the other numbers in
the area so that that the two pairs the two combination of this number sum up to the given
target but this is coming out to be o of n square so we want to better it so for that there is an
important observation let's pick up this this array only which was the initial example that is
2 7 11 15 and the target is 9 okay so let's write it down again 2 7 11 15 and the target is
## [11:30]
let's pick the target as 22 let's make it a bit interesting okay let's pick up the target as 22.
okay so what are we trying to do is we are trying to say okay we have two so the first number is what
two we're running this fall loop in i equals to zero i less than n i plus plus this we have to do this
we have to do this is unavoidable because we have to scan through all the numbers in the area this is
is something you just cannot you know uh uh undo or this is something you can't you just cannot
avoid right it's unavoidable this is fine but now let's see how can we optimize it right because
now in the brute force approach we are using another fall loop inside this fall loop which
was taking our complexity here this or two on square now so what we are doing is we're picking
## [12:00]
one element one by one in the array okay so let's say we pick two this is the first element
this is the first element that will be coming across in this area so now when we have picked two
and we know we need a pair that sums up to the given target right so now that we found two
we already know that okay two is one number and we need another number that will sum up to 22.
now can you say i already know what is going to be the number yes how i know that my target is 22
right so my target is so this is my target so my target is 22. this is my current number
## [12:30]
let me get that right in a better way
yeah so this is my current number right this is two right and i know my target sum is going to be 22.
so can i say the other number the other number is going to be 22 minus 2 is equals to 20.
## [13:00]
Thank you.
## [13:30]
I know that if my current number is 2, somewhere in this array, there needs to exist another
## [14:00]
number that is 20.
And if I find this number 20, then I say, okay, this is a pair, simply go ahead and return
it, right?
So now, again, when we have 7, when we have 7, let's say, so we see, is 20 there?
No, 20 is not there.
So therefore, it makes no sense to move forward with 2.
So previously, what we were doing is, we were picking 2, and we were trying to form all the
## [14:30]
pairs with 2, 7, 2, 11, 2, 15.
Like, we were checking all the other numbers.
We were trying to pair 2 with all the numbers in that array.
Now, instead of doing that, we know that, okay, we have this number 2, and we know our
target is 22.
So all we need to do is, we have to check the existence of this other number, or the complement
number.
This we can also call the complement number, because this can be found by target minus the
current number.
Because, very simple, right?
So consider it like this.
X plus Y is equal to target, right?
You know X, you know target.
So what is going to be Y?
Y is going to be target minus X, simple mathematical equation.
So that is exactly what we are doing.
So we are saying, if we have found 2, we need to check whether 20 exists in this array
or not.
If yes, then great.
## [15:00]
If not, then no.
You cannot move on with this particular 2 pair.
2 won't be a part of your solution, okay?
So therefore, instead of checking all the pairs of 2, we will simply just check, okay,
does do 20 exist in the array or not?
How we will check that?
We will come to that later, okay?
Now 7.
For 7, we know the target is 22.
So what is the complement number?
The complement number is going to be 22 minus 7.
That is equal to 15.
So do 15 exist in the array?
Yes, 15 exist in the array.
So therefore, we will simply return the index of 7 and index of 15, and we are done, okay?
Now, how can you find whether this number 20 exists, whether this number exists in the
array or not, okay?
So for that, what you can do is, you can perform a basic linear search.
## [15:30]
Like basically, you can just traverse the array and search whether the number 20 exists or
not, right?
So what you can do is, you can run this loop for int i equals to 0, i less than n, i plus
plus, right?
And your x is going to be a of i or nums of i, whatever it is, and your other number,
your y, let's call it y, will be equals to target minus a of i, right?
Now, I will check if is present y, then return new int, whatever your x and y or the index
of x and y, right?
## [16:00]
So this is present function is something that we need to understand how can we perform, like
how can we write code for this is present function?
Now, this is present, a very simple way you can think of is, just traverse through that
array again and just check that whether this y element exists or not, right?
But again, if you're traversing this entire array again, this complexity would come out
to be o of n, and this would again come out to be o of n squared.
So we are again back to the square one.
So we need to check whether this number, whether this y exists in this n, and this
exists in this array in constant time.
If we are able to check this number, whether this number exists or not in constant time,
then only we can bring this solution down to o of n.
And how can we check whether this number is present or not in constant time?
The answer is using hashing.
## [16:30]
The answer is using hashing, right?
So I just told you that we can use a concept.
So I talked about hashing in the last class, right?
I talked about hashing in the first class, but I told you that one, it stores all unique
elements, right?
One, it stores all unique elements.
Second, it gets you, it checks an existence.
It checks for an existence of an element in constant time, right?
## [17:00]
So if we can maintain a has set where we would put all the elements one by one, and then
we will ask that has set that, hey, have you seen that element before, right?
It will answer me no one time.
And if it has seen that element, I know that, okay, this is the element that already exists.
So I have the x, I know the x.
I calculate the y by doing target minus x.
So I ask the has set that, hey, do you have y?
Do you have, have you already seen y, right?
And if he says, yes, we, I have the, I have the y, right?
That means y exists in the area, right?
So then I can plug x and y.
Let's write the pseudo code so that things get more clear, right?
So again, what I'm going to do is for int, i equals to 0, i less than n, i plus plus.
## [17:30]
Okay, let's do int x, x equals to arr of i, okay?
Now we will calculate the other number that is target minus x.
Very simple.
Now I will ask the has set.
Let's say we have defined the has set over here, set of an integer, right?
Set is equals to new has set, okay?
Now what we'll do is we'll ask the set, does this set, does this set contains y, right?
So, so our logic is to find, our concern was to find this, whether this number y exists in
## [18:00]
the array or not in constant time.
And that is exactly what we're doing.
And we know that this set would give me, this, this answer me this question in constant time,
right?
So if z.contains y, we know that there exists a solution, right?
So we can simply return x and y, new int x and y, right?
So this will return an array with these two numbers, x and y, right?
Now, if it says that, hey, this doesn't contain, this doesn't contain, no, this set doesn't
contain y, right?
That means no, with x, we cannot form a solution, at least still now, right?
## [18:30]
With x, we cannot form a solution.
So what we'll do is, we'll ignore this and in the set, we will add the current number,
we'll add the current number and we'll move on.
Why do are we adding the current number?
Let's check that out.
So, let's take an example, this example only.
2, 7, 11, 15.
Okay, and let's say the target is 22.
So let's write down this code.
We say, okay, what is the value of x?
## [19:00]
The first, for the first iteration, the value of x is 2.
So x is 2.
Okay, so let me run the iteration like this.
Okay, so your, yeah, so let me run it with this, x and y.
Okay, so x is 2.
What is going to be y?
Your y is going to be 20.
What is your hat set right now?
Hat set right now is empty.
Okay, this is your hat set.
So is 20 present in the hat set?
The hat set will say, no, I don't have 20.
Just forget it.
Add the x, add 2 into this hat set, right?
Now you might be thinking that why am I adding 2 to this hat set?
## [19:30]
It makes no sense, right?
Because I told you that 2 is not going to be a part of the answer.
Just hang on.
You will find it out soon, okay?
Now, let's say I have encountered the next variable that is 7.
So now for 7, we know the target is 22.
So now I will ask the hat set.
K is 15, that is 22 minus 7 present in this hat set.
It will say, no, I don't have any element called 15
because it doesn't seem 15 yet in this array, right?
I mean, though this array contains 15, but the hat set doesn't have this 15
because it hasn't seen it yet.
So it will simply return no as well here.
And you will say, okay, 7 is also not a part of the answer,
but let me add it to the hat set.
Let me not ignore it.
## [20:00]
Yeah, I didn't find the answer based on 7,
but let me add it to the answer.
Let me add it to the hat set.
How it will benefit?
We will see that just now.
Now let's say we come across 11, okay?
So now we ask, okay, have we seen 11, have we seen 11, right?
So it will say that, so why is 22 minus 11?
So it is 11.
So it will say, no, I haven't seen 11.
So I will just add 11 to the answer and move on, right?
Now comes 15, right?
Now comes 15 and now 15 says, I need 7.
Have you seen 7 before?
Haslet will say, yes, I have seen 7 before.
And therefore it will return 15 and 7 as my two numbers that adds up to 20, right?
## [20:30]
So now you understand why, though I didn't find any answer with 7,
I still didn't ignore 7 because it might happen that later on,
this 7 can form a pair with a number that is not seen when 7 was seen.
But later on when we saw 15, this 7 was important.
It's even become important.
So that is why what we did is we first asked the question to the hat set that,
hey, is there any number?
Is there any number that gives you, is there any number?
Sorry, does Y exist in the hat set?
If it says yes, then return these two numbers.
We know that X and Y are the two numbers that we need to return.
But if it says, okay, if it is not present, then we don't do anything.
## [21:00]
We don't, we have not found our answer yet,
but we don't ignore the current number and we add it to the hat set in the hope
that it might contribute later somewhere in our answer.
And that's what we just saw.
Like 7 didn't contribute to our answer initially,
but when we saw 15, this 7 become important.
And that is why we didn't ignore 7.
And that is why we are keeping on adding elements to the hat set.
Now, there is one more thing.
Here we are returning the two numbers, 15 and 7.
But our question told us to return the indices of 715.
So our question told us to return 1 and 3, right?
Because it is not asking for the numbers.
It is asking for the indices, right?
## [21:30]
And the indices can be at any other ones.
You can return into 1, 3 or as 3, 1, right?
So now, let's say I have got my answer.
That is 15 and let's say 7, okay?
So when I was here, let's say when I was at 15,
my hat set and I asked my hat set, hey, do you have 7?
It says, yes, I have 7.
But now, when I have to return my answer over here, I cannot return x, y.
I have to return the indices of x and I have to return the index of y.
So x index do I know?
So the index of x is i.
But how would I know the index of y?
I don't know the index of y because the hat set simply stores the number 7.
Does it store the index of 7?
No, right?
So now, how would I know the index of 7?
## [22:00]
It is lost.
Now, again, I have to go and search linear search the array to find where it was 7 there
in which and what index the 7 was stored in the array.
And if I do that linear search, again, my time complexity will 1 and all these efforts
would make no sense at all.
So therefore, here, instead of using a hat set, instead of using a hat set, what if we
use a hash map where instead of just storing the number, we would store the number as the
key, the number as the key, right?
And the indices as the value, number and the index.
So what will ideally happen is, so let me again write the code.
We will write map of integer, integer map is equals to new hash map.
## [22:30]
See, okay?
So now, for int, i is equals to 0, i less than n, i plus plus, my x will be equals to error
of i, my y will be equals to target minus x.
Now, simply, I would ask the question, if map dot contains key x, okay?
If it contains this key x, then I know I found my answers.
So what I will do is, return new int or array, right, of i, comma, map dot get, sorry, this
## [23:00]
is y, this is y.
This is y, right?
This is y, because we are asking the question for y, not x.
X, though we already know it's there, right?
So int, map dot get y.
So this will give me the index of y, and this i, too, already know is index of x, right?
Okay.
Now, the map doesn't contain.
We will put it in the map, just in case if it is required, just as we saw in the set
as well, map dot put.
We will put the element of x and its corresponding index.
So later on, later on, when we, when we need x, when we need x to be a part of our answer,
right, then we also get its corresponding index and we can use that index over here.
## [23:30]
Now, therefore, this contains key operation will take a constant time.
So this would be o1.
So therefore, now our time complexity comes down to be o of n from o of n squared.
And since we are using a map, and this map can at most contain n elements, so the space
complexity is increased, that's true, but your time complexity is decreased, right?
So your time complexity is brought down to o of n.
So two important things, we saw where to use a set and where to use a hash set and where
to use a hash map, we could have used a hash set, let's say it would have only asked us
to return the two numbers, then we didn't need a hash map, we don't need a hash map, right?
Because why do we need a hash map to store the indices?
## [24:00]
The indices are not really important, right?
So then the hash set would have made life easy for us.
But now, since we needed to store the index, therefore, we needed a key value pair where
an element would be mapped with vertical index, and that's how we leveraged hash map.
So is this thing clear?
Let's take a quick point.
Hash map and hash set methods, it doesn't have anything in the hash map, put, get, get,
set, remove, hash map, remove, hash map, put elements, you do, there's an element, there's
method called put, that we just saw, where this is the key and this is the value, and yeah,
## [24:30]
that's it, set means add, there's nothing much to it.
Syntax of sets I just covered in the last video, right?
Sets.add, please, not ensure that in the last video, what do we need to revise the lecture?
Sets.add, okay, this will add your elements, set.remove.
The element, this will remove an element, right?
That's it, set.contains returns a boolean value, set.contains element returns a boolean
value, right?
This is O1 operation, all of these are O1 operations.
Do you want me to code this out?
Because anyway, this is going to be the code, do you want me to code this out, like, in front
of you or this is fine, you can move on to the next question.
## [25:00]
Please, take a quick poll, anyone?
Get me a little picture.
I mean, please reply yes, if you need the code.
## [25:30]
Please reply no.
I think the poll is a bit wrong.
I think it confused the audience.
Let's, let's not, let's create a new poll and let's ask E code, required or not required.
Let's do it a bit quickly because I have better problems to solve.
What is DIY?
Okay, do it yourself.
## [26:00]
So, yeah, 60% says code is needed, so I will quickly code this out.
Okay.
I will not take much time for this, you know.
So, this is a question, two sum.
Now, it's already explained to me the question.
We have to return two numbers.
So, what we'll do is, we'll run a, we'll first create a map, map of integer.
And syntax, this means, look at the syntax, look at the syntax, go ahead and add, remove code, get it, so we can do it again.
The new hash map, right?
What we'll do is, we'll go through, we'll traverse this array.
I less than nums dot length and I plus plus.
We'll get X, which is equals to nums I.
We'll get Y, that is going to be the target, minus nums I.
## [26:30]
We will say, okay, if the map dot contains key, that means this number is present.
Again, this number is present.
Sorry, contains key Y.
If this number is present, then we return.
We know that we have found our answer, so we return new int.
And we will get our I as this first index of X and map dot get Y as the index of Y.
Okay, so this is what we want, right, the index.
And if nothing is found, we'll simply put map dot put.
X as the current index, right?
And that's it.
Here, just for the sake, okay.
So if I just do it now, the problem is, the algorithm is correct code-wise, but Java compiler
## [27:00]
will throw an error because Java compiler for every function wants an unconditional return
statement, right?
So we know that the solution will always exist, right?
And therefore, it will never come to this line.
You can never come to this line.
But the Java compiler won't understand that, right?
Because Java compiler doesn't know the input.
So if I just do this, the Java compiler will throw an error saying that it is missing
a return statement.
The reason is the Java compiler expects an unconditional return statement.
Here, the return statement is conditional.
So Java compiler is thinking, okay, what if this condition is never met?
So I have nothing to return, right?
So Java compiler is not able to understand that, no, no, the question is in such a way
that this will always return something, right?
So just to please the Java compiler, here, you will write new turn, new int, and some blank
## [27:30]
carry.
That's it.
Okay, this is just to please the Java compiler.
Okay.
We'll run this.
We'll submit this.
And this is done.
Cool.
Okay.
Chalo.
Code is clear.
I will just check the code.
In chat.
Initially, map doesn't contain any value.
Then how can we check for content scheme?
So that's what now.
If the map doesn't contain any value, it will return false.
So you know that, okay, I just write on the code, right?
So let's say, okay, let me write on the code again.
So let's say 2, 7, 11, 15, right?
## [28:00]
So let me take 7, 2, 7, huh?
Okay.
So let me take 2, 7, 15.
The target is 9, okay?
So now, let's say it is X is 2, Y is 7, right?
So map.content 7.
Does it contain 7?
No, map is empty, right?
So map doesn't contain anything.
So it will move on and put 2.
So the map, in the map, it will have 2, what?
2, 0 as the index, right?
Next, it will come across 7.
And target minus 7 is what?
Target minus 7 is 2.
So now it will check, does this map contains 2?
Yes, it contains 2.
That means you have found the answer.
What is going to be the answer?
The current index, that is 1, right?
The current index, that is 1, that is of 7.
And the index of 2.
What is index of 2?
Map.get 2, that is 0.
So it will return 1, 0.
Simple.
## [28:30]
Contents key basically tells you that whether this key is present or not, right?
So you can also do it like this.
Map.get Y.
If it is not equal to null, that means that there is some value for Y.
You can also do like this.
This and contents key are exactly the same.
This is basically, okay.
So what you can do is, so this is basically you're returning a new array, right?
You're creating a new array and you're initializing the value in that line itself.
## [29:00]
This is a syntactical sugar.
If you're like, if this is too much for you, what you can do is, you can create a new array.
Let's say int result new int is equals to new int 2, okay?
Now result of 0 is equals to I, result of 1 is equals to map.get Y, okay?
And return result, okay?
This question looks up there.
Also, if you, now this is, this is, this is the most comfortable way for you, right?
Now we can, we can, we can like put some syntactical sugar on this and instead of not writing
like this, we can simply write int result is equals to new int I, comma, map.get Y.
## [29:30]
So this is basically the same.
Here we are first initializing an empty array with a given size and then we are putting elements
into that array one by one.
Instead of doing this, we can put it in one line itself, right?
And what we are doing over here is, here what we are doing is, we created a new array
and we are storing in that result, in a result variable and then we are returning the result,
right?
Here we are directly returning the result because we don't need to store it now.
We just need to return that array.
There is no other use to it.
So why would we like create this array and then store it somewhere?
So this is also not needed.
So therefore this would suffice.
And this is basically the syntactical sugar for this, right?
So you can write it like this.
You can write it like this and then return the result or you can directly write it like
this.
## [30:00]
The last return statement is just to please the Java compiler because if I don't, if I
remove this return statement, the Java compiler will see that, okay, in this code, there
is a conditional return statement.
I mean that whenever this condition would satisfy, then only this will, this return function
will call.
But now the Java compiler would question instead of, hey, what if this, this, this if function
never satisfied, is never satisfied.
Then in that case, I would have now nothing to return.
So just to satisfy the Java compiler, I have added a return statement, an unconditional
return statement, the last line, but the Java compiler will see, okay, even if it doesn't
come, so if it, if it, even if it doesn't get inside it, inside the if loop, it still
## [30:30]
will have something to return at the end of the loop.
So the compiler would happen.
So it won't throw any error.
So in Java, always remember, you always need a conditional, unconditional return statement
at the end.
Otherwise, it would throw an error.
It will optimize, Akash, but it will still complement, what you're trying to say is like
from O of N, you try to bring it to O of N by 2 or something like that.
So that is still counted as O of N operation because in mathematical terms, it is O of N
into half.
So the half comes out.
So it is O of N.
Yeah, Akash.
So again, see, we are storing indices because it's not always that we are going to store the
## [31:00]
element as the key and the frequency as the value.
It is depending on the use case of your problem.
In one of the problems, we saw that we are storing frequency as values, right?
In this problem, we saw we are storing indexes as values, right?
So it is all about, it is all based on the problem, right?
So it is very important for you to understand that a map is a data structure that helps you
to map or get a relation between two variables or two things, right?
## [31:30]
Or two structures.
So here we have an element and frequency.
In the first problem, we had an element and frequency relationship where it was important
for us to map these two things, right?
Here, there might be a use case where we need to map a student object with its corresponding
ID or a student object with its corresponding parent.
Like, okay, this person is a particular parent of the student, right?
Or here we saw that we need to map an element to its particular index.
So map is basically, as the name of this itself, it helps us to map two different objects or
two different variables.
That's it.
Okay.
Not new int, because this will throw an error, I guess.
## [32:00]
This will throw an component error, because this is no initialization that we are doing.
You know?
See?
Think like this.
Think like this.
If I do like this, I am not giving it any size of the array, right?
So if I do like this, this will work.
This will work.
Right?
Because here the compiler says that here I am returning an array of size two.
But whenever I am writing like this, the compiler is not able to understand that what is going
to be the size of the array.
So if I write like this, now the compiler understands.
## [32:30]
Oh, that means this array has no elements at all.
And therefore, the size of the array is zero.
Therefore, it doesn't complain.
So if I write one, it will assume, okay, there is one element here and the size is one.
So it will not throw an error.
But if I simply write like this, it will not be able to understand what is going to the
size.
That is why it throws an error, right?
But if I write like this, this also works.
This also works.
Because here I have defined the size.
Since I can also write like this as well.
Okay?
Got it.
Cool.
Let's jump to the next question.
Enough time with this question.
Now let's jump to the next question.
I'm thinking what could be a good, there are two good questions in my mind.
## [33:00]
The question.
This is a very, very important question.
This is asked in a lot of companies, you see.
Medium level question and kind of kind of similar, though it's a bit hard, but it's the solution
would be based on just what we just understood, just what we just saw, right?
So it is, it says that given a binary array, now, when I talk about a binary array, it means
that it only can contain the element zero and one.
Return the maximum element of a contiguous subarray with an equal number of zeros and
ones, right?
So here you see that this is one subarray, which has one, zero and one, one, right?
## [33:30]
So this is how, this has equal number of, I think the examples over here are not right.
Okay.
Let me, let me share my screen and let me give you a proper example.
Because these examples are bullshit.
You won't be able to understand.
Let me stop sharing.
By the way, you can go and read this problem.
This is read code 525.
Let me share the screen, by the way, and make you understand the problem.
This means I just sent one by one.
Let me just, I don't know what you have, let me, let me give you certain examples.
I don't know why they have given such bad examples.
## [34:00]
Okay.
So, let's say zero, okay.
Zero, one, one, zero, one, one, one, one, zero, one.
This is an array.
This is a random array that I'll take care, take care.
So, contiguous means that all these elements are going to be one by one.
So you can consider it as a substring.
I talked about substring, right?
In the very first class.
So, substring is basically like a contiguous set of elements, right?
One by one.
So, this is a substring.
## [34:30]
This can be a substring, but just picking zero, one, and this one is not a substring.
This is a subsequence, but this is not a substring because they're not adjacent to each other.
So, contiguous means that all these numbers would be adjacent one by one after each other.
That is, they're basically going to be consecutive, right?
So, in this case, we have to find a substring or a contiguous sequence, right?
Where, let's say, let's take these contiguous sequences, one by, this is like one after
the other, right?
So, if I take this subarray, or you can consider it as a subarray as well, right?
So, if I take this subarray, right?
So, if it is a string, it is called a substring.
For an array, it is called a subarray.
Very simple.
## [35:00]
Where it contains a part of the array where all the elements are next to each other, okay?
So, here we see, if I pick this subarray, how many zeros are there?
There are two zeros.
There are two ones.
So, there are equal number of zeros and equal number of ones, right?
So, this is a, so, there are equal number of zeros and equal number of ones,
right?
Right?
The length of the subarray is four.
The question says, find me, find me the maximum subarray or the maximum, maximum subarray or
find me the subarray, find me the subarray, having maximum length, having maximum length and
## [35:30]
the property of this subarray is, it will have equal number of zeros and equal number of ones.
Right?
So, what are the other subarrays we can see over here in this question?
This is one subarray we found.
That is length four.
Can we get another subarray with equal number of zeros and ones?
Let's pick up this subarray.
Does it contains equal number of zeros and ones?
No.
It has three ones and one zero.
So, this is, this is definitely not an answer.
Can we have other answers?
## [36:00]
Let's see.
One, one, zero, one.
No.
These are not answers.
Two ones, two ones, two ones.
No.
I think this is the maximum answer that we can get.
Right?
Problem.
Zero, zero, zero.
One, zero, zero, zero.
One, one, zero, zero.
One.
Okay.
So, you can see that this is a subarray which has three zeros and three ones.
So, the length can be six and I think this is going to be the maximum subarray that can
be four.
Yeah.
So, is the question clear?
So, you have to basically find a subarray having the maximum length and that's how the property
## [36:30]
of the subarray is going to be, it will have equal number of zeros and equal number of ones
and you have to return that maximum length.
So, just spend some time to understand the question.
Hmm.
Okay.
So, if you understood the question, let us understand that how you can, how are you going
## [37:00]
to solve this problem?
What is going to be the brute force approach of this problem?
So, the brute force approach of this problem can be, again, you pick one element, right?
You pick one element and then you try to basically like, what you want to do is, let's say this
is like your subarray, right?
Zero, one, one, one, zero, zero, zero, zero, something like that.
## [37:30]
So, you're going to like have a for loop that would traverse each element of the array
and so, and this lot of examples, what you would do is, for n to i equals zero, i less than
n and i plus plus, right?
So, what you would do is, your ai, your ai, this element, you would basically treat it as
the starting of a subarray, starting element of the subarray.
So, for example, if it is zero and the first element is going to be zero.
So, you're going to say, okay, let me treat this zero as my starting element and now let
me try to form a subarray with zero as the starting element.
And now let me try to form, add one element, one by one to it, right?
So, I will add one, then I would add this one, then I would add this one and I will keep a
count of the number of zeros and ones, right?
## [38:00]
And whenever I find a count, whenever I find an equal count of zeros and ones, I will simply
update my length, right?
So, I will see, okay, I have, let me say that, okay, zero is my starting subarray, okay?
So, now I will say, okay, let me add one and do I have an equal number of zeros and ones?
Yes, okay?
So, my length is now updated to two, right?
Length of the subarray is two where I consider this subarray, okay?
See, now I add one and my length has increased, then, okay, so let me now delete it.
So, let me add this one, so this one is done.
Now, let me again add this one, again, no, no way.
Let me add this one, no.
Let me add this zero.
Now, again, we have an equal number of zeros and equal number of ones, so let me update
this length as six, right?
Then we again add zero and we see, okay, no, no, there are not equal number of zeros.
## [38:30]
So, we are done, right?
So, we are done.
So, now what are we going to do, what are we going to do is, once this is done, right?
We are going to, so now the length is six.
Next, what we will do is, we will simply increase our i to one.
Like, the i would now point to this number, right?
And now, what it will do is, it will start, it will now assume that, okay, here my zero
was the starting element, that this number was my starting of the subarray.
Here, this one, this one would be my starting of the subarray.
And now, what it would do?
It would say, okay, with this one, with this one, let me see what is the maximum subarray
## [39:00]
that I can get, right?
So, here, with this zero, I saw that what is the maximum subarray length that I can get.
Now, with this one, I am trying to see what is the maximum subarray length that I
can get with equal number of zeros and ones, right?
So, I start with one, right?
And then, I have one, then I have one again, then I have zero, then I have zero, and then
I have again zero, right?
So, now, the length is six, so nothing is updated.
So, this is also done, right?
So, now, I would go to this one.
So, again, this one would denote that, okay, with this one, so, this one, as my starting
element of the subarray, what is the maximum subarray length that I can get with equal number
of zeros and ones?
## [39:30]
So, it has one already.
It has another one.
It has zero.
It has zero, right?
Now, it has a subarray, which has equal number of zeros and ones.
So, it sees, okay, what is the length?
The length is four.
So, is four greater than whatever, the current length greater than what maximum length that
we have already seen so far?
No.
So, just discard it, and continue moving forward.
So, we add one, one, zero, zero, and we add another zero, and we are done, right?
So, this is also done.
Now, we come across this one, and we say, okay, now, let's consider this one as a starting
element of the subarray, right?
So, we start with one, we add zero, and we find, okay, now, we have an subarray with
this equal number of zeros and ones.
So, length is two.
So, is it greater than the maximum length?
No.
So, discard it, and move forward.
Then, we do zero and zero, and we don't find any element, right?
## [40:00]
So, one is done.
Next, make this zero as a starting element of the subarray.
Then, zero, we add this zero.
We add this zero.
Again, we are done, because no other element.
No, there is no other one.
So, there is no question of equal number of zeros and ones.
So, we are done with this zero as well.
So, now, we need this zero.
So, this zero has another zero.
No, nothing happens.
And, similarly, for this zero, also, nothing happens, right?
So, we return the maximum length of this entire array to be one.
So, what are we doing is, for every i, for every i, we are treating that as the starting
element on that particular subarray, right?
And, we are trying to check out all the subarrays.
So, for each ai as starting element of subarray, we are trying to calculate what is the maximum
## [40:30]
length that we can get.
And, if we calculate, and if we do it for all ai's, that is, for all the elements in
that array, we would have seen all the subarrays, right?
We would have calculated all the subarrays, right?
And, the time complexity would come out as O of n squared, because there is one loop
for doing this.
That is, this one loop for scanning the entire array, where this i, ai would denote the starting
element of the subarray.
And, then, to create that subarray, there would be another j loop, right?
Where your j loop will be for int j equals to i plus one, and j less than n, and j
plus plus, similar whole story.
So, this will be O of n squared, right?
## [41:00]
So, is the brute force approach clear?
Is the brute force approach clear?
Is the brute force approach clear?
I think there is some wrong poll.
I think the poll should be clear or not.
If there is any doubts, no, it is not going to be O of n squared, because you can keep
## [41:30]
a count sort of thing, right?
On the go.
So, why would you need an O of n squared?
I understand where you are coming from, but if you just keep a count on the go, so, just
think about it.
You can come bring it down to O of n squared.
Okay?
Got off your late.
We are solving another problem, but it's fine.
You can be in the class for some time, solve few problems on hashing, and then you can just
reverse the lectures.
## [42:00]
Okay?
So, this is our O of n squared approach.
Okay?
So, now, we have to, we have to see whether we can optimize it, and we can probably bring
it down, right?
So, there is one property.
Just like in the last problem, two sum, we saw one interesting property, where we saw
that if we know the number x, right, then target minus x, y is something that we need
to find in one time.
So, we know that if we have to check the existence of a number in that array, we can do it in one
time.
This we know, right?
This we know.
This can be done using hash maps and hash sets, right?
Hash maps, if you require not only to check that key, but also to get some information about
## [42:30]
that key, right, then hash maps is required.
Otherwise, if you just need to check only the existence of the number, then hash sets would
suffice.
So, the last problem, hash sets didn't suffice because we needed to get that.
Not only we didn't, not only we needed to check whether the number exists or not, if it did,
we needed the index of the number.
That is why we use hash maps.
But here, but if, if, if there is a number, if that, if the use case is to find out whether,
uh, that number, uh, just exists or not, then hash sets would suffice, right?
So, here we will see what is important.
But first, let's try to find a similar property.
So, let's try to think this problem in a different way.
## [43:00]
Let's try to think this problem in a different way.
Okay.
So, think about this.
Let's say, we have a variable called sum.
Initially, it is 0.
Okay.
Okay.
So, think about this.
Let's say, we have a variable called sum.
Initially, it is 0.
Okay.
Okay.
And whenever, whenever we encounter the RRI equals to 0, let's say, we do a plus plus.
Okay.
And whenever we find that it is equals to 1.
Okay.
We do a sum minus plus.
Right.
Okay.
Now, let's take this example.
0, 1, 1, 1, 1, 0, 0, 0, 0.
## [43:30]
Okay.
Now, let's take this example.
0, 1, 1, 1, 0, 0, 0.
Okay.
Now, let's take this example.
Okay.
Now, let's take this example.
0, 1, 1, 1, 0, 0, 0.
Okay.
Now, let's take this example.
Now, let's take this example.
Now, let's take this example.
0, 1, 1, 1, 0, 0, 0.
Okay.
Now, let's take this example.
0, 1, 1, 1, 0, 0.
Okay.
Based on this approach.
Just think about this part.
Okay.
Nothing else.
Forget everything else.
So, 0, 1, 1, 1, 0, 0.
Let's take this example.
Okay.
Let's take this example.
0, 1, 1, 0, 0.
Okay.
Okay.
## [44:00]
Okay.
So, what are we trying to say is that initially the sum is 0.
Okay.
So, now, we come for this element and we see RRI is equal to 0.
So, now, our sum here is equal to 1.
Okay.
Now, we get a 1.
So, our sum is reduced and our sum is 0.
So, let me write it in a better way.
Okay.
0, 1, 1, 1, 0, 0, and 0.
And this is your sum.
Okay.
This is your sum value.
Okay.
This is our array.
This is your sum.
And this is exactly what your sum is doing.
Okay.
## [44:30]
And this is our array element.
Hmm.
So, now, when your sum is 0, we increment it.
So, sum is 1.
So, your sum is 1.
So, your sum is 1.
Now, you have incremented a 1.
So, your sum is 0.
Take it.
Now, again, you see a 1.
So, your sum is minus 1.
Again.
Again.
So, your sum is minus 1.
Now, you have incremented a 1.
So, your sum is 0.
Okay.
Now, again, you see a 1.
So, your sum is minus 1.
Again, a 1.
Your sum is minus 2.
Now, a 0.
Your sum is minus 1.
It's a minus 2.
Sorry.
It's a, it's a, it's a, it's a, it's a 0.
Right.
## [45:00]
And again, it is a 1.
Do you notice any pattern?
The pattern is, whenever your sum is at 0.
Barying the initial part.
Barying the initial part.
Barying the initial part.
Then you are initialized it to 0.
Just leaving that part out.
Just leaving that part out.
Whenever your sum is at 0.
What does that mean?
This means.
So, first of all, let us see where our sum is 0.
A sum is 0 here.
So, this part.
And the sum is 0 here.
That means this part.
What is the common factor between these two?
## [45:30]
If you look closely, the common factor between these two is.
Both these sum arrays have equal number of 0s and equal number of 1s.
Right.
And it is very intuitive.
Because what you are doing is.
Whenever you find a 0, increase it by 1.
And whenever you find a 1, decrease it by 1.
So, you are basically trying to do a balancing act.
If 1 moves down.
If you find a 0, you move the sum up.
And whenever you find a 0, bring the sum down.
So, if it comes to 0 again.
That means there were equal number of 0s.
The number of 1s that added your sum.
The number of 0s brought your sum down to 0.
So, that means what?
That means whenever your sum is equal to 0.
## [46:00]
That means there are equal number of 0s and equal number of 1s.
This is a very important property that would be required to solve this problem.
If you have understood this.
So, if you have understood this.
Okay.
Now, what we will try to do is.
We will just check.
Okay.
We will just check.
Okay.
Cool.
So, now let's take another example.
If you have an example.
If you have an example.
If you have an example.
If you have an example.
If you have an example.
If you have an example.
If you have an example.
If you have an example.
If you have an example.
If you have an example.
If you have an example.
If you have an example.
0 0 0.
## [46:30]
1 1 triple 0.
If you have an example.
If you have an example.
If you have an example.
If you have an example.
If you have an example.
If you have an example.
If you have an example.
If you have an example.
If you have an example.
If you have an example.
0 0 0 0.
1 1 triple 0.
0 1 1.
0 0 1.
0 0 1.
0 0 1.
0 0 1.
0 0 1.
0 0 1.
0 0 1.
0 0 1.
0 0 1.
0 0 1.
0 0 1.
0 0 1.
0 0.
0 0 1.
1 tier.
Cool.
## [47:00]
So, let me read it.
Yeah.
Cool.
So.
And this is going to be a sum.
Okay.
So, now.
Whenever we find a 0.
We increase the sum to 1.
Okay.
Whenever we find a 0.
We increase the sum to 1.
Okay.
Whenever we find a 0.
We increase the sum to 2.
3.
Right.
That means there are 3 0's.
This sum.
There are 3 0's.
That is why it is increased to 3.
Now.
It is decreased to 2.
It is decreased to 2.
Okay.
That means what.
That means.
There is a 1.
So, it is.
It is decreased to 2.
## [47:30]
Okay.
Now.
Now.
This is 2.
This is 2.
Also.
This is 2.
What does this signify?
This signifies.
That.
This was 2.
And.
Here also.
The sum.
Again.
Is 2.
So, the relative difference.
Between these 2 indices.
Is 0.
And.
What does this mean?
That.
There are equal number of 1's.
Between.
These.
2 places.
Is it clear?
Because here.
## [48:00]
At the starting it was 2.
Then.
There was 1 0.
Which increased it by 1.
So, the sum became 3.
And then there was 1 1.
Which.
Decreased it to 2.
So, it got back to the same value.
So, the last time.
So, the last time.
When I saw 2.
That was here.
Then I am sure.
That between these 2.
Between these 2.
Places.
There are.
There exist equal number of 1's and 3's.
Okay.
If you are not.
It is not clear yet.
We will move on again.
Okay.
So, now this is 2.
This is.
Let's say.
Again.
This will increase to 3.
4.
## [48:30]
5.
6.
3.
We have seen before here.
3.
We have seen before here.
What does that signify?
That.
Let me also delete this.
So, that you don't get confused.
This denotes.
You saw 3 here.
Right.
That means.
That.
Your sum was 3.
It decreased.
And again it became 3.
That means.
So, why did it happen?
Because there was one 1.
That brought it down.
And again another 0.
To balance it up back to 3.
So, the relative difference.
Number of 1's and 0's in between.
Right.
## [49:00]
That brought it down.
Again to the same number.
That we just saw previously.
Again.
Move on.
Let's.
Let's still move on.
Okay.
So.
Fine.
4.
4 we haven't seen before.
5 we haven't seen before.
6 we haven't seen before.
So far so good.
We come down to 5 again.
5 we have seen before.
Where?
Here.
And that.
And we can clearly see.
That.
This is.
This is this part.
This part is also.
A.
Equal number.
Okay.
Now we bring it down to 4.
4.
## [49:30]
Where have we seen?
You have seen it here.
So that means.
This part.
This part.
Has equal number of 0's and 1's.
And it is clearly visible as well.
Because.
Before this.
The sum was 4.
Now.
Coming in here.
The sum is again 4.
So the relative difference is what?
The relative difference is 0.
That means.
4.
Was either increased.
And then got decreased.
Or 4 was either decreased.
And then got increased.
Between.
And therefore.
Therefore.
The relative difference.
Which comes out to be 0.
Right.
Again.
Moving on.
## [50:00]
We have 0 again.
So we will again increase.
0 to 5.
Okay.
We will again increase.
0 to 6.
Okay.
So 6.
We have seen here.
That means.
What?
That means.
Let me take another green here.
6.
Since we have seen 6 here.
That means.
This part.
Has equal number of 0's and 1's.
That is why.
When it was 6.
Again.
And 1's.
Right.
Now.
Let me.
Move on.
And let me.
Take this.
1.
Okay.
## [50:30]
So now the sum becomes.
Okay.
So 0 I was increasing.
1 I was decreasing.
Right.
So now there are two possibilities.
Where all we have seen 5.
Okay.
Where all we have seen 5.
This is important.
This.
Now this is an interesting part.
Let me take a new look.
For this.
Let me just clear things up.
Because it's an interesting part.
1.
So let me.
Clear this part.
So we have.
We now understand.
That we have seen 5.
Thrice.
Before.
Okay.
So.
Let me.
Take one color.
## [51:00]
So.
Let me.
Take one color.
This is the 5.
That we are talking about.
Right.
And we have seen it.
Once over here.
That means what.
This is a sub array.
Which has equal number of 0's and 1's.
Okay.
Next.
Where have we seen 5.
Again.
Here.
That means.
This is another sub array.
Which has equal number of 0's and 1's.
And the logic is very similar.
And you can see it as well.
Two 0's.
Two 1's.
You can see.
This part.
You can see.
That it has two 0's and 1's.
Okay.
So 1.
We have seen 5 here.
That is marked in yellow.
And the 1 marked in green.
We have also seen 5.
## [51:30]
Now let's take the other one.
We have seen 5.
Here as well.
We have seen 5 here as well.
That means.
That this part.
This part.
Also has equal number of 0's and 1's.
Right.
And you can clearly see.
See it above.
In the next.
In the upper row.
That it has 3 0's and 3 1's.
And the logic is very simple.
Why it will have.
If you have seen 5 somewhere else before.
The logic is very simple.
That it has to be equal number of 0's and 1's.
Because that's on.
This is the basis on which our logic depends on.
That whenever we are seeing a 1.
We are increasing it by 1.
Sorry.
Whenever we are seeing a 0.
So whatever is happening is.
1 and 0 are balancing out each other.
So if we.
If we come across a number.
If we.
## [52:00]
If we come across a value of the sum.
And the value of that sum is seen.
Previously.
Before.
We know for sure.
That.
The last time this particular sum was seen.
From that index to the current index.
There are equal numbers of 0's and 1's.
This is for sure.
Right.
The question becomes.
Which 5 should we consider.
Or which 5 should we pick in our answer.
If.
We pick.
If.
We pick the.
Yellow wall of 5.
That means this 5.
If we pick this yellow wall of 5.
What happens is.
Sorry.
Actually this 5.
I mean this wall of 5.
Because if this is this wall of 5.
This will be our answer.
Right.
## [52:30]
So the answer.
Would be.
The length of this sub array.
Would be 2.
If we pick.
This wall of 5.
So.
This would be our sub array.
And the answer would be.
4.
The length of the sub array.
Would be 4.
But.
If we pick.
This wall of 5.
The length of the sub array.
Would be.
6.
The length of the sub array.
Would be 6.
And what does our question.
Ask us to find.
Our question.
Asks us to find.
The maximum length of the sub array.
The maximum length of the sub array.
Which has equal numbers of 0's and 1's.
So.
It makes sense for us.
## [53:00]
To pick us.
The 5.
Which is farthest away.
From our current index.
So it makes sense for our 5.
To pick the.
To pick that particular sum.
Which is seen before.
That is farthest away.
Right.
This part.
I hope is clear.
Right.
So.
If you have to write the pseudo code.
The question.
That we are trying to answer is.
We will have this sum.
Okay.
We will have this sum.
Let's say.
We will have this piece of code.
Right.
We do.
For it.
I equals to 0.
I less than n.
And I plus plus.
And let's say.
Our sum.
## [53:30]
Is initialized.
To 0.
Okay.
Now.
We say.
If.
The error of i.
Is equals to 0.
Sum plus plus.
And sum minus minus.
I mean.
There is only 0 and 1.
So.
It is sum minus minus.
Whatever it is.
The current sum.
Is it.
Seen.
Before.
So.
Is.
The question is.
Is.
My.
Current.
Sum.
That is this sum.
Seen.
Before.
Right.
## [54:00]
If yes.
If yes.
And there is also going to be a max length.
Which is going to be my final answer.
The max length is going to be my 0.
Initially.
So my max length.
I am going to update my max length.
To.
Math dot max.
Max length.
Comma.
My current.
Current.
Length.
Of this array.
Right.
Because if this current sum is seen before.
From that index.
Plus 1.
To my current index.
I have a.
Sub array.
Which is.
Which is equal number of.
Zeros and ones.
So this will be my.
Math dot max.
Of.
Max length.
## [54:30]
Comma.
My current index.
That is I.
Minus.
Last time.
Last time.
This sum.
Or the index.
Index of.
The.
Last time.
This.
Sum.
Was.
Seen.
And also.
We have to make sure.
The index.
The index.
Of.
The index.
The index.
Of.
The index.
To give us.
The maximum answer.
So there is no point.
Of picking this.
Five.
The first question.
Would be.
## [55:00]
Is my current.
Sum seen before.
Right.
And if it is.
Then.
Give me that index.
Give me the.
That index.
Of that sum.
And make sure.
That index.
So.
In order to simplify it.
I would say.
That okay.
Let's say.
You have seen a sum.
At an index.
Two.
He can.
Next time.
You again.
See that summit index.
Don't update.
This mapping.
Because.
Let's say.
Here.
This five.
Is mapped to.
Here.
This is the sum.
## [55:30]
And this is your index.
So your sum is five.
And your index is what?
Index is.
Zero.
One.
Two.
Three.
Four.
Five.
Six.
Again.
So index six.
Next time.
You again.
See the sum five.
At index eight.
But I would say.
Don't update this.
Don't update this mapping to eight.
Because.
You will lose this index six.
And once I have found this index six.
I don't need this index eight.
Or I don't need this index ten.
Because.
It is not going to.
It is not going to contribute.
Not this index of this.
Of this sum.
Right.
It is very simple.
## [56:00]
We don't need to update the.
Index once it is found.
Right.
So now.
Who will answer my question.
That whether my current sum.
Is seen before or not.
A map.
Or a set.
Would answer this question.
Right.
Whether my current sum.
Was seen before or not.
I can easily put the sum in the set.
Just like I was doing in the last question.
I was putting the numbers one by one.
And that set.
Or map.
Would give me.
Right.
That whether this current sum.
Is seen before or not.
But hey.
Not only.
I need.
If I don't get an index.
I won't be able to calculate this length.
Because what is going to be my length.
My length is going to be.
## [56:30]
My current index.
For example.
For this case.
My current index is I.
I minus.
This is my current index.
I minus.
Last time this was seen.
So that is going to be.
I minus.
This index.
This is.
This is.
This is.
0, 1, 2, 3.
Okay.
12.
13 elements.
Zero based indexing.
So this is 12.
So 12.
Minus.
Where this 5 was last seen.
6.
So.
It will easily give me.
6.
Okay.
So this is a very straightforward calculation.
This is a very straightforward calculation.
## [57:00]
The index would be.
So your length would be.
Your current index.
That is I.
Minus.
Last time.
Or you can say.
Instead of writing like this.
We can say.
The first time.
Because since.
We are only interested.
We are only interested.
To find the maximum length.
So instead of.
The last time this one was seen.
We will ask the question.
Where was.
The first time.
Give me the index.
Where this sum was seen.
For the first time.
So if you go back to this example.
We will say.
If I encounter 5 here.
I would say.
I understand that 5 was.
Like seen.
Three times before me.
But give me the index.
## [57:30]
Where 5 was.
Seen for the first time.
Because that would maximize my length.
That would maximize my length.
And therefore.
First.
Is my current sum seen before.
If yes.
Give me.
The index.
Where the current sum.
Was seen for the first time.
Right.
And that.
And if I get that.
I would be able to get the length.
So I require two things.
Is my current sum seen.
And.
If my current sum is seen.
What is the.
Index.
This first time.
This current sum is seen.
So for that.
I need to have a mapping.
A set won't do.
Because it would only say.
Whether this element is seen or not.
But to get its mapping.
## [58:00]
But to get the index as well.
I need the mapping.
Very similar to the last problem.
So therefore.
To get the sum.
And.
Its.
Index.
And what this index will denote.
This index will basically denote.
First time.
This sum.
Was.
C.
Right.
Now.
If I have to write.
The pseudo code for this.
Again.
To just sum it up.
And then I will take up doubts.
I am very sure.
We will have a lot of them.
So we will first create a map.
Map of.
An integer.
And I know.
These cyber problems.
Would not get.
Fit easily into our head.
## [58:30]
Because these are new patterns of problems.
And new types of problems.
It won't be easy to digest the problem.
Though I was able to come up with this problem on my own.
I remember.
But.
Its still fine.
If you are not able to come up with this problem.
Its fine.
Its no hard and fast room.
But the thing is.
What you have to ensure is.
Now that you have no.
Now that you know this problem.
Now that you have seen this problem.
Now that you know how to solve this problem.
If you get a similar sort of problem.
You should be able to solve it.
Right.
I will give you homework.
Don't worry.
So.
Map of integer.
Comer.
Let's say.
You will take an integer.
New pattern of problem.
What is working.
Similar problems.
You should be able to solve it.
## [59:00]
That's where you should.
If you are still not able to solve the similar problems.
Then there is a problem.
Right.
Anyway.
So.
A map.
We will take a map.
New hash map.
Okay.
For.
Int.
I is equals to zero.
I less than.
ARR dot length.
And I plus plus.
Okay.
Now.
Again.
That same rule.
There will be a sum.
There will be a max length.
Right.
Now.
I will simply do.
Key.
If.
Err.
## [59:30]
I equals to zero.
Sum.
Plus.
Plus.
And.
Sum.
Minus.
Minus.
Minus.
Now.
I have to see.
Whether this sum is.
Seen or not.
So.
If the sum was seen before.
That means.
That.
If my map.
Dot.
Contains key.
That means.
This sum.
Is there in the map.
Already.
Right.
Then.
I will.
Update my max length.
Equals to.
Math dot max.
My max length.
Comma.
## [60:00]
My current index.
Minus.
The.
First time.
This.
Map.
This sum.
Was.
Seen.
Right.
If.
If it doesn't contain.
If it doesn't contain.
If it doesn't contain.
If the sum was never seen before.
Then.
What I would do is.
I would simply put in the map.
Map.
Put.
My.
Sum.
Understand these things.
Two things.
What I'm doing is.
I'm only putting.
The sum.
If the sum is not present in the map.
Right.
If the sum is present in the map.
## [60:30]
I'm just updating my answer.
But I'm not putting the sum again.
In this way I'm ensuring.
That.
I'm putting the sum.
Only first time.
Only at the time.
When it is seen for the first time.
Right.
So if you go back to this.
You see.
Whenever I see five.
For the first time.
Then only I put five.
Next time I see five.
I don't put five again.
Because if I put five.
This will reduce the index.
Right.
Because this will reduce my length.
Because now.
I'm.
I needed this five.
To get my answer.
Right.
I told you.
I need.
To put the sum.
Whenever it is seen for the first time.
Next time it is seen.
## [61:00]
I have to ensure.
That I don't put that sum.
And that is why.
What I'm doing is.
If I see.
That hey.
The sum is seen before.
Then I just go and calculate.
The length.
That means.
I know I have an answer.
Right.
But.
In case the sum is not seen before.
I know I cannot calculate an answer.
But I know that this sum.
I have to put into the map.
Because.
This now.
This is an important information.
That this sum.
Was.
Is now first seen.
Is now first seen.
And that is why I'm putting into the map.
So that it contributes to my answer.
For the later stages.
So.
This part is very important.
If it is seen.
## [61:30]
Then we are not putting into the map.
So that.
Because we want to.
Keep intact.
The index of the.
First index.
Sums index.
For the.
First time.
Right.
Is this part clear.
So far.
This is basically the code.
There is another one case.
Still left.
Which.
This one case.
Still left.
But yeah.
First I have to understand whether.
You got the question.
What.
Is.
## [62:00]
One case.
If you have understood.
This is a good thing.
One case.
If you have understood it.
My next.
Question to you.
Would be.
What is.
Going to be.
Your.
I mean.
If you have understood this.
So far.
I would want you to find a case.
Where this.
This code would break.
Because you have.
Missed an H case.
Here.
Okay.
All ones.
All zeros.
Okay.
All ones.
All zeros.
How are you?
All ones.
All zeros.
How are you?
All ones.
All zeros.
How are you?
All ones.
All zeros.
How are you?
## [62:30]
All ones.
All zeros.
How are you?
All ones.
How are you?
All zeros.
My sum is going to be.
One.
Two.
Three.
One.
Neither.
One.
Two.
Three.
Similarly.
-1.
-2.
-3.
Now.
Now.
0.
This is the right answer.
So.
Initially.
That means.
It's one.
Here.
It is.
0.
This is the right answer.
## [63:00]
So.
Initially.
We have a found answer.
Right?
So.
Sum is one.
Sum is zero.
But zero is not even there in the map.
Enough.
So.
It will say.
No.
Zero is not present.
But I guess this is an answer.
Right?
This is an answer.
Or let's say.
0 0 0 1 1 1.
So.
This will be like.
0 1 2.
1.
Sorry.
Sorry.
Sorry.
0 0.
1 1 1.
This is 1 2 3 4.
3.
## [63:30]
2 3.
4.
1 0.
Okay?
So.
This is 0.
This is not even there in the map.
Right?
So.
What will happen is.
Whenever the entire sum.
When the entire array.
Is going to contribute to the answer.
The answer would come out.
Incorrect.
Because whenever it sees a 0.
Whenever it sees a 0.
That means what?
At the end of the array.
If it sees a 0.
That means the entire array is an answer.
Right?
So.
At the starting.
At the starting of the.
I mean at the starting of the fall loop.
What we have to do is.
We have to put.
A 0 in the map.
And we have to put.
## [64:00]
The starting index as minus 1.
This will solve the h case problem.
Because if you put the starting index as minus 1.
So you see.
If this is the index.
0.
1.
2.
3.
4.
5.
0 is at minus 1.
7 minus or minus 1.
Is equal to 8.
Which will be the right answer.
If the array is empty.
Then though it's 0.
Then it's fine.
Then max length is initialized to 0.
Then it's fine.
Only if.
We come across a case.
Where the entire array is a.
Uh.
Entire array is a sub array.
Right?
Then we.
Have a problem.
Or we come across a.
## [64:30]
Where.
Or we come across a problem.
Where we come across a part.
Where the sum is equal to 0.
Right?
That there are equal numbers of 0s.
And equal number of 1s.
Right?
That means what?
That means.
From the start.
From the start.
So basically that means.
That.
Some was increasing.
Some was increasing.
And now some was decreasing.
Right?
So some was increasing from 0.
And it again came back to 0.
Right?
So that means.
From the start.
To this position.
This is the answer.
There might be more number of 0s than 1s.
That doesn't matter.
But this part.
Where the answer lies.
At the start.
## [65:00]
Then your case would fail.
Because.
You haven't put a 0.
You haven't put a 0 in the map.
First.
You need to tell.
Okay.
This part.
Your sum is 1.
In the first index.
But your sum was 0.
At index minus 1.
I mean your sum initially started from 0.
So you need to put this sum into the map.
And that is why you are putting it as minus 1 index.
Right?
Here you are putting sum as 1.
At 1 index.
Your 2 as 2 index.
3 as 3rd index.
But you also need to put a sum 0.
And minus 1 index.
Right?
So that if it.
If it encounters a 0.
It is able to calculate that.
Equal number of 0, 1, 2.
Is not going to be straight forward.
You can't.
## [65:30]
I don't think you can use hash map.
Any question related to that?
I mean I have not solved it.
The hash map is going to be.
But that's.
That's.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
## [66:00]
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
Good problem.
I haven't solved it previously.
But let's not get there.
Let's take a quick poll.
This is kind of a prefix.
This is kind of a prefix.
This is kind of a prefix.
## [66:30]
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
## [67:00]
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
I don't think that can solve it.
But yeah, this would be a homework for the next class.
And also another problem would be.
I will give you a few homework.
See, what I would do is.
I have this video.
I have some HashMap and Hashtex problems.
Try to go to this video.
## [67:30]
And this video contains a list of problems.
You can try to solve as much problems as you can.
And in the next class also,
we are going to discuss HashMap problems only.
So we will pick a few problems from there.
And especially those problems where you face issues.
I'm going to share this video.
You can go to this video.
And there are a couple of HashMap and answer questions.
So try to solve as much as you can.
And then we will see how much.
We will pick.
We will spend the next two, three classes on Hashtex problems.
So that you get used to this.
Anyway, let's code this out.
So let's pick a map.
So map of integer, integer, map.
Or let's call it the sum tracker.
Equals to new HashMap.
## [68:00]
Okay.
Now what we're going to do is.
We're going to traverse to the loop.
And then we're going to put a couple of hash maps.
And then we're going to go to this video.
And then we're going to go to this video.
You can go to this video.
And there are a couple of hash maps.
Now what we're going to do is.
We're going to traverse to the loop.
I++.
Before doing that.
What we're going to do is.
We are going to take a maxLength.
Equals to zero.
And we're going to put map.put zero.
And indexes minus one.
And we're going to put some.
See.
What we're going to do now.
Keep sum plus equals to numpsi.
Equals to zero.
And we're going to put map.put zero.
And indexes minus one.
And we're going to put some.
Okay.
What we're going to do now.
Keep sum plus equals to numpsi.
Equals to zero.
And we're going to put map.put zero.
And indexes minus one.
## [68:30]
And we're going to put some.
See.
Okay.
What we're going to do now.
Keep sum plus equals to numpsi.
Equals to zero.
Then.
We say.
Okay.
One.
Add it by one.
Else add it by c.
Okay.
Now.
We will just add key.
If.
Sum tracker.
Dot.
Contains key.
Sum.
Then we know.
That the sum is.
Seen before.
Then what we'll do is.
We'll update our answer.
We'll update our maxLength.
So our maxLength will become.
Our current index.
Minus.
## [69:00]
SumTracker.
Dot.
Get.
The first index.
Of the summary.
It was seen.
On a maxLength.
Right.
Else.
If it was not seen.
So.
I would put.
SumTracker.
Dot.
Put.
Sum.
And the current index.
So that it is helpful.
Later on.
Right.
And at the end.
When I'm done.
I will return.
The answer.
Okay.
I'll run this.
Map.put.
Minus.
What is that?
Oh.
## [69:30]
Sorry.
SumTracker.
Cool.
Okay.
There seems to be some issue.
Okay.
Let's debug this.
So this is saying.
I minus.
SumTracker.
I'll get some.
Okay.
Seems like we have.
Our output is coming.
One less.
So we'll see what it is.
So.
Let's take this case.
Zero.
One.
So this is zero.
Right.
So this is zero.
Right.
So this is.
One.
And this is like.
## [70:00]
Zero.
So.
I minus.
I is what.
I zero and one.
Minus.
So it should be two.
Right.
It shouldn't be the case.
Because.
We put minus one here.
Right.
So this should give us.
Minus one.
We are increasing some.
Okay.
Let's.
Like this.
Let's see.
Shouldn't be the issue.
Shouldn't be the issue.
This one shouldn't be an issue.
Okay.
I think there was some issue with this code.
## [70:30]
I think.
This was adding it.
By one.
Oh.
Okay.
Okay.
Got it.
My bad.
Sorry.
This would minus one.
Right.
Because if it is zero.
We are adding it by one.
Okay.
Accept it.
Yeah.
Please accept it I guess.
There you go.
Cool.
So.
Let me share the code.
We have ten more minutes.
We can.
Solve any doubt.
If you want.
Yeah.
So what you can do is.
You can go and rewatch the lecture.
Right.
## [71:00]
And still if you have any doubts.
Uh.
You can reach out to me.
On Instagram.
Here's my Instagram.
Uh.
If you are messaging on Instagram.
Just let me know that.
Uh.
You are a part of this course.
Because I'm flooded with a lot of messages.
On Instagram.
So I really don't reply to.
Every one of them.
So.
Like the first message.
If you're formulating.
Just make sure that you're saying that.
Hey.
I'm a part of this.
DSA course.
And so that.
That would make.
That.
So I would know.
It would be helpful.
But please.
Make sure that you're asking important questions.
And only when you're stuck.
Not just like.
## [71:30]
You're trying.
And you're not able to solve.
And then just coming up.
So that would be a waste of time for both.
You and me.
Try to leverage as much.
As many resources.
As much as you can.
Any doubts.
In this problem.
So we solve two problems.
One is.
The two-sum problem.
And based on that.
We solve this contiguous array problem.
Next day.
We are going to start this.
Longest consecutive sequence.
Irrespective.
It's not.
Sorry.
Not this one.
We're going to solve this longest substring.
Without repeating characters.
Irrespective of whether you've solved this problem or not.
We are going to do that.
So if you feel.
You have solved this problem.
You can skip the first 30 minutes.
That's fine.
Or you can do a recap.
## [72:00]
Yeah.
That was a turnary operator.
That is not specific to Java.
That is specific to any programming language.
So if you want to code this in C++.
It will be similar.
It will have an unordered map here.
And here you will just.
Put.
Whatever the code function is corresponding to this.
These all will remain the same.
And yeah.
That's it.
You can easily convert it from C to C++.
Or you can ask ChatGPT to convert it for you.
That also works.
Just place the code to ChatGPT and ask them to convert the code to C++.
That will also do.
But that is not a recommended way.
Otherwise you won't be on.
Cheeky.
Okay.
Cool.
All good.
So any further doubts?
Or I will end this class.
Quick recap is basically.
We saw two questions.
Where we first.
Where we wanted to see whether a particular number is seen before or not in the array.
In order to do that, we wanted to use a hasset.
## [72:30]
If you add numbers to the hasset.
If you add numbers to the hasset.
If you add numbers to the hasset.
To find elements in the same way.
And then you can use a hasset.
If you add numbers to the hasset.
If you add numbers to the hasset.
To find elements in the same.
If you add numbers to the hasset.
If you add numbers to the hasset.
If you add numbers to the hasset.
To find elements in the hasset.
It requires for one time.
So it enhances our.
It optimizes the solution.
But we couldn't just add hasset.
Use hasset in any of these two problems.
Because we needed a parameter based on that number.
And the parameter in both these problems.
With the index.
Where that element was seen.
So that is why we needed a mapping.
Between that element.
And that particular.
Index.
Like the particular number.
And the particular index.
That is why we have to use a map.
Okay.
So if the mapping was not seen.
## [73:00]
That is why we needed a mapping.
Between that element.
And that particular.
Index.
Like the particular number.
And the particular index.
Where it was seen.
That is why we have to use a map.
Okay.
So.
If the mapping was not required.
And we only needed.
Whether the number is present or not.
A set.
Would have sufficed.
But please remember.
That sets only contain.
Unique elements.
So there are duplicate numbers.
And you need both the duplicate numbers.
Then it becomes a problem.
So you will see a lot of problems.
I mean.
The more problems you see.
The more matured it would become.
You would understand.
Right.
## [73:30]
So yeah.
Cool.
All good.
Thanks Gautam.
Thanks for learning.
So we will meet in the next class.
That is going to be on Monday.
So classes probably will be.
7 p.m.
That is what it is going to be.
So yeah.
So yeah.
We will see you in the next class.
Till then.
I have shared a lot of questions on Hashmaps.
I have shared a video.
Go through it.
Try to solve as many questions as you can.
If you cannot solve these questions.
That is also fine.
In the next class.
We are going to start with.
One important question.
That is going to be based on.
Hashmaps plus strings.
Longest.
Substring without repeating characters.
That is a very important question.
One of the previous questions.
Of Amazon actually.
## [74:00]
And then we are also going to solve.
A couple of interesting problems.
So again.
Next class.
Two, three problems.
Depending on the speed of the class.
And we are going to further progress on hashing.
Once we have spent some time on hashing.
We have solved a few problems on hashing.
We are going to move back to two pointers.
We are going to solve a few problems on two pointers.
And two pointers plus hashing.
Once that is done.
We will slowly move to sorting and regression.
So that is going to be the plan for the next few classes.
Anyway.
Cool.
That is not required in the interviews.
But it is important for you to understand right now.
Because that helps in approach building.
Because if you don't understand the brute force.
It will feel like you are just directly jumping to a solution out of nowhere.
First you have to understand the need.
That.
Okay.
Why do I need to optimize it?
## [74:30]
Why is Hashmaps coming into the picture?
Like I started on a brute force when I told you.
Okay.
But this nested fault loop is used for finding.
Whether the element exists or not.
Right.
To create the pairs of the particular element.
Right.
But in order to optimize it.
I can just check it out in one tag.
This fault loop can be neglected.
Okay.
Cool.
That's it.
Have a great day guys.
Have a great weekend.
Thanks.
Bye.
Bye.
## [75:00]
Bye.
## [75:30]
Bye.
## [76:00]
Bye.
## [76:30]
Bye.
## [77:00]
Bye.
## [77:30]
Bye.
## [78:00]
Bye.
