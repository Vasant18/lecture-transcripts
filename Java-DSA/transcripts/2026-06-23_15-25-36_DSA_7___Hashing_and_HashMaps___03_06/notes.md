# DSA 7 | Hashing and HashMaps | 03/06

## [00:00]
Kiitos.
## [00:30]
Kiitos.
## [01:00]
Kiitos.
Last week we got some questions. Were you able to solve it? What were the questions? I think in last class we talked about array list, right? So how many of you were able to solve these questions? Okay, of course class. Make sure that you go and check out at least the last session. We covered a very important topic, lists and array lists and vectors. So it's going to be important going forward. So today we are going to learn another structure that is hash maps.
## [01:30]
Not sure whether we can cover sets, but hash maps and a little bit of hashiness will solve some problems.
## [02:00]
Thank you.
Thank you.
Thank you.
## [02:30]
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
## [03:00]
Kiitos.
## [03:30]
Hey guys, are you able to see the screen and also hear my audio?
All good?
Okay, cool.
So, today we are going to start learning a very interesting topic that is hashing and
it's going to be an integral part of this entire course going forward.
So in the previous class, I talked about this list data structure.
So, in the last class, we talked about list and in one of those, one of the type of list
## [04:00]
is an array list, right?
Which is basically a sort of a dynamic array, right?
So whenever we saw that, okay, we need an array where we don't know the size of that array
beforehand and what can it be, we need some sort of a dynamic array that would, where we
don't need to specify the size beforehand and that would keep on readjusting the size on
its own or going forward.
A new case for that would be, for example, if I ask you to find the prime numbers, or print
the prime numbers from let's say one to a million, right, or 10 to the power 5, right?
So beforehand, you don't know that what is going to be the number of prime numbers between
## [04:30]
1 to 10 to the power 5.
Because if I ask you to return all the prime numbers between these arrays, you need to
define and meet some sort of array, right?
Or some sort of list to return those prime numbers.
But if you have to define a genetic array in Java or C++, you need to know the size of
the array beforehand and you cannot just, you know, you cannot define a random size and,
you know, keep on adding elements.
Because if that size threshold gets bleached, then you run into an exception or an error.
So in order to deal with that, we introduce something called an arraylist, also vectors
in C++, arraylist in Java, which is basically a sort of a dynamic array that keeps on adding
numbers or keeps on adding elements into your array, where you don't need to define the size
## [05:00]
or you don't need to have any predefined size and you can keep on adding elements infinitely
and the arraylist takes care of that, right?
And we also discuss that how this arraylist works behind the scenes, how it leverages an array
and all those things we discussed.
So if you haven't checked out the class, make sure after this class, you go and check it out.
However, this class is not really related to the last class.
So if you still haven't watched it, no worries.
You can go and check it out anytime, but it is going to be important going forward.
So please, please go and check it out.
Okay.
But yeah, this has not much relation with today's class.
Okay.
So in this class, we are going to learn something called Hashnash.
This is for Java.
For C++, it's going to be an unordered map.
Again, just a tactical difference.
## [05:30]
We are going to look at it both if required, but we are going to focus mostly on the concepts
and we are also going to see if we have some time.
Obviously, we are going to solve problems only.
And yeah.
So that's mostly about today's class.
So probably we'll spend some time on this for the next one or two classes.
We'll see how this goes, but it's a very important topic.
Okay.
Cool.
So now, every data structure comes or gets introduced when we face some problem.
Right?
So let's say necessity is the mother of invention.
Right?
That happened, has, has, has, has happened over the years, it has come out of a problem.
## [06:00]
Right?
So we will see what, what was that problem that led to the discovery of hash maps?
Or why do we require hash maps in the first place?
Because it's very important to know that why are we facing the problem?
For example, we talked about ArrayList.
Right?
We saw that there was a certain problem that this ArrayList, that needs needed to be solved.
And that's where ArrayList was coming to the picture, which was performing better
than a generic error.
Right?
So see how, so now we'll understand how, why do we require hash maps in the first place?
And then we will see what it is.
Right?
Cool.
Okay.
Let's consider an, um, a question.
Okay.
So let's consider a question where you say, find me the highest frequency or let's say,
## [06:30]
find me the number with the highest frequency in an array.
Very simple question.
For example, let's say, I've been given an array, let's say two, three, five, two, one,
three, two, seven, eight, seven, and like that.
Right?
If you keep a count of these elements, you see two comes exactly one, two, three, three
times.
Five comes once, seven comes twice, three comes twice, and so on.
If you keep on calculating, you will see that two comes thrice and this is the number with
## [07:00]
the highest frequency.
Okay.
So the question is very simple.
You have here an array.
I need to count the, like, you need to find the frequency of all the elements and return
the number with the highest frequency.
And yeah, that's it.
Right?
So this is a very, very simple, straightforward question.
Now, how would you solve this question?
What is the, like, very simple approach that comes to your head when you see such type
of a problem?
The simple approach can be, we can create some sort of a, let's say a pair.
Okay?
So let's say a pair is very similar.
So we can, in Java, a pair would be a class.
## [07:30]
You can consider a class in Java very similar to a struct in C, right?
Or in C, and even in C++, you also have a class concept.
Though I haven't covered concept of groups, but I think that you are at least conversing
with what classes and objects are in Java.
Right?
Let's take a quick poll to understand this.
We are, like, conversing with struct, struct or class objects, these things.
Let's take a quick poll.
Okay.
80% are aware.
Don't worry.
Even if you're not aware, we'll cover that in one of our, few of our OOPS classes, where
I would test upon objects and classes.
## [08:00]
But for now, this is not very important, but just need to understand that the way we can
do is we can keep a list of tests, right?
We talked about this in the last class.
So what we can do is we will scan to this array.
Okay.
And you will see, okay, we have an array.
Let's say we have created an array list.
Okay.
Again, array list because we cannot create an array, right?
Because we don't know that what, what, what, you don't know what's the size of that array
is going to be.
Right?
Why, why, why do you don't know that?
Because you don't know that what is the count of all the unique elements that exist in
the array.
Right?
Because you will need that.
Because what are we trying to do is ideally we are trying to create a some sort of table,
a mapping table.
Key two.
## [08:30]
Okay.
Okay.
And it has come eight times.
So this is basically what we are trying to build.
Just like how we built over here.
We are basically trying to build this.
Okay.
So we need some sort of a mapping or a table sort of a thing.
Just like you can consider like a record book, right?
Key.
Let's say a record book can be Riddhi's, Riddhi's account.
Let's say I have rupees 500.
Right?
In Akshay's account, let's say you have rupees 200.
So this is basically some sort of mapper where you can consider this as the key.
Right?
And this has considered, and in computer science terms, this as the value.
Right?
So this is what we are trying to get.
So now coming back to this question, what are we trying to achieve over here?
## [09:00]
We are trying to build this sort of thing.
Right?
Where we, with this table, with this key.
Key of this table would be the actual element.
That is this two, three, five, and seven.
And the value would be the count.
Right?
So how can we do that?
So we can take help of this pair class that is there in Java.
So pair class is nothing.
It is basically a key value pair.
Right?
I mean, let's say there's a class called point in Java.
Right?
Which stores X and Y coordinates.
Right?
So that you can build a class in Java.
That is basically, that is basically, stores X and Y coordinates.
So it is basically, instead of storing one variable, you club two variables in one structure.
And that is basically point.
So you can see this will be struct of point.
## [09:30]
And then in X and Y.
Okay?
Something like that.
Anyway.
So now coming back, what we can do is, let's say we encounter two.
And then this is our table that we have got.
So we see, okay, is two there in the table already?
Is the record of two already there?
No.
So we will insert.
We will insert two in the keys column.
And we will assign its value to be one.
One because it is coming for the first sign.
Okay?
So let me give proper columns, column names to this.
So this is, let's say, the element on the left side.
And this is the value on the right side.
Okay?
Now we encounter three.
And we ask ourselves that we scan through this table and tell us, hey, is three there
## [10:00]
in this table?
No.
Right?
So put three in the table and assign its value to one because it seems for the first
thing.
Two is done.
Three is done.
Okay.
Now let's say we encounter five.
Okay?
So five is not present in the table.
So it will be assigned one.
Okay?
Similarly, now we come to two.
Now we scan through this table and we find, okay, two is there over here.
So increases value, increases value by one because now it is seen once.
So it is now two.
So two is done.
Now we come across one.
So we scan through this table.
Is one present here?
No.
So we insert one and assign its value to one.
Okay?
So one is done.
Now three comes.
## [10:30]
We scan through this table.
We see, okay, two not equal to three.
Yeah.
Three is there.
Three is there.
So what we will do is we will increase the value of three by one.
The current value by one because now it has been seen twice.
Okay?
Three is done.
Now we again encounter two.
And we see, yeah, two is there in this table.
So we don't need to make an extra entry.
What we need to do is we need to increase this value by one.
So two is encountered thrice.
Two is done.
Now we come across seven.
Seven.
Is it encountered before?
Is it there in the table?
No.
So we assign its value to one.
Seven is done.
Eight is not encountered before.
So eight's value is one.
And then seven is again encountered.
Seven is already there in the table.
So we increase seven's value to two.
## [11:00]
That's it.
We are done.
Okay?
In this area where we have an element and its corresponding value where the value denotes
that how many times it appears.
Or we can also give it a better name and call this the frequency of that particular element
in the array.
Now, how you can maintain this?
How you can maintain this?
Like this is like, this is the general idea.
How we can do this programmatically?
How we can maintain this table programmatically?
The idea is to create a list of pair.
Okay?
In the last class, we saw a list of integers.
Right?
List of all.
Maybe.
And I told you that this, this can be a list of anything.
This can be a list of integers.
## [11:30]
This can be a list of doubles.
This can be a list of anything.
Right?
Any, any, anything.
So here we are creating a list of pair table equals to new error list.
And I'm writing this little code for this.
And what will happen is we will traverse the array.
Okay?
So for end x, each element from the array.
Right?
Here x is the element.
Right?
Okay.
Let me give it a better name.
Let me give it an element only.
Just in case you don't get confused.
Element.
Okay?
Now, what we'll do is we will traverse.
We will traverse through our table.
Right?
First, to check whether the number exists in the table or not.
## [12:00]
Whether there's an entry present in the table or not.
So, to do that, what we'll do is we will traverse through this pair class.
So we will basically traverse through this array.
So we'll take each pair, pair p from this table.
Right?
We call this record.
Okay?
Let's, let's give it a better name.
Let's call this record.
So we'll traverse through each record in the table.
Right?
That's it.
And let's define this pair class.
So this pair class will contain two things.
One is your int element and your int frequency.
That's it.
This pair class will contain these two things.
That is the element and the frequency.
## [12:30]
So you can, this is the element and this is the frequency.
Okay?
Now, what we'll do is we'll check if, if record dot element is equals equals to the current element.
That means what?
There's a record already for this.
There's a record for this element already in the table.
So what we'll do is, what we'll do is, we'll take that record and we will increment it.
So record dot frequency plus plus.
Right?
And also we'll break out.
Because once we have found, once we have found a record in the table, we don't need to continue any further.
## [13:00]
So basically what we're doing is, we are going to this elements.
We are going to this record one by one.
And once you have got a record, we increase this value by one.
We increase the frequency by one.
And we break out of this.
Right?
And we are drawn.
So for every element, what we are doing is, we are traversing to the table.
Right?
Every record in the table.
And we see, okay.
If we found an element, then we do this record with frequency plus plus and break.
Okay?
Now, what if, what if we didn't find this record?
Right?
Let's say there's a new element which doesn't exist in the team.
So for that, what we'll do is, what we can do is, we can, let's say, have some flag
here.
So boolean record exist is equals to false initiation.
## [13:30]
And if this record is found, so what we'll do is, we'll say record found is equals to true.
Okay?
Now, once we come up, once we are done, once we are done traversing to this call loop, and
still, we didn't find any record.
Still, we didn't find any record.
If record not found, then we have to insert a new record into this table.
Right?
So for that, what we'll do is, we will add, and into this list, this table, table dot add
new pair.
Right?
We are adding a new record.
## [14:00]
Where the value of the element will be the element.
And the corresponding frequency is one because we are finding the element for the first thing.
Right?
And we are done.
Right?
So this, this entire concept, this entire concept, this entire loop, this entire piece of code
will create this table, which will contain the element and its corresponding frequency.
Now we want to find the number with the maximum frequency.
So what we'll do is, we will traverse through this table, we'll traverse through this table, and find the number with the highest frequency.
It's going to be very simple.
So we will have, and let's say, int, let's say, max frequency is equals to zero.
## [14:30]
And we'll also need the max element.
Right?
The element which is the maximum frequency.
And let's say it is set to some minus one or something.
Right?
Because just a flag that no element has been found yet.
Now we need to traverse this table.
So what we'll do is, we need to traverse to this table.
So we will say, pair record from the table.
And we will say, okay, if record dot frequency is greater than the maximum frequency that we
have seen so far, then first we need to update our max frequency to record dot frequency.
And we need to also update our max element to the current element that is record dot element.
## [15:00]
Okay?
And at the end, once you're done scanning through this entire record table, we've got the max
frequency and the max element, we will return the max element.
Okay?
So this is a very basic way of solving this.
What would be the time complexity?
The time complexity will be, if we go to this loop, so this will be O of n for traversing
entire list, entire list, entire list, entire area.
So this is time complexity.
The time complexity is O of n.
And within this, for each element, for each element, what we're doing is, we are traversing
to that entire table.
Right?
So in the worst case, we, so if you're traversing this entire table, this entire table's maximum
## [15:30]
length can be the length of the array itself or length of the array itself.
Right?
So this will be O of n into n.
That is O of n square.
Right?
And what is the space complexity?
The space complexity in the worst case can be O of n because we are storing each element
and its corresponding frequency.
So it is O of n.
Any doubts so far?
What I have just got?
Any, any, any doubts?
You can write it down in chats and let's, we will first solve that before moving forward.
So this is just the first step into solving this problem without knowing anything.
Whatever we have learned so far.
First take a quick poll and then we'll see where we stand.
Which outer loop?
## [16:00]
Which outer loop I didn't get?
This outer loop is basically traversing for each element in the array.
So what are we doing?
We are traversing each element.
See, okay, understand this.
We are traversing each element in the array one by one.
And for every element, we are scanning through this table, record table.
And we are checking that, hey, does this element exist?
If it doesn't exist, we create a new entry here with the frequency one because it is seen
for the first time.
If it exists, already exists.
We just increase the frequency of that element by one.
That's it.
This is what we are doing.
And at the end, at the end, what we are doing is we are scanning through this table.
We are scanning through this table to find the number of the maximum frequency.
## [16:30]
Now, when you have this table, it's very simple, right?
You just have to find the number with the maximum frequency.
Okay.
I see there are a lot of doubts.
Okay.
I think first let me talk about this pair class.
See, in Java, this I wanted to cover in the oops class, but this class pair is a made-up class
that I just made, right?
So in Java, you can create classes and you can instantiate those classes as objects, right?
So for example, let's say we have these data types, right?
Double, int, float, double, right?
## [17:00]
So now I want a new case, for example, pair, right?
Where I want to store something very similar to this.
Where I want to store the elements and its corresponding frequency, right?
But do I have any data type for that?
Like, do I have any data type out of the box that will give me such a class?
No, right?
So for that, I'm creating a new class.
Let's say class pair or let's say class record.
Anything you can name.
So this is basically the name, right?
So now, what are we doing is, we haven't started or we haven't dealt into HashMap yet.
Okay.
We are just trying to solve the problem with whatever logic or concepts we know.
Okay.
So now let's say we have this class pair, right?
## [17:30]
So this, now in this class, we want to store two things.
One is an element, right?
And we want to store its frequency.
Let's say you have another use case where you want to create a class, let's say an employee,
right?
And its corresponding ID and its corresponding salary.
So how will you do this is, you would create a class employee.
You would store its name, string name, right?
You would store its ID, int ID, right?
And you would store a salary, maybe double salary.
I mean, of type, double, right?
How do you access this?
First of all, let's see how can, so this is a class, right?
Now I have to create the new objects of the class.
## [18:00]
This is a blueprint.
This is a blueprint, okay?
But there is no physical representation of employee.
Like if I just say employee, I give you a blueprint where I say, okay, an employee will have these
properties.
For example, it will have a name, it will have an ID, it will have a salary.
But there is, there is no physical instantiation of an employee until and unless I say, okay,
Rakesh is an employee.
Rakesh is an employee.
Okay.
Also let's say Riddhi is an employee, right?
So this Rakesh, Riddhi, okay.
These are the physical instantiation of this blueprint that is employee.
Okay.
So if this employee is basically the class and Rakesh, Riddhi, these are all objects.
## [18:30]
So now how would I create a new object from a class, right?
So this would be basically done by writing employee.
Riddhi is equals to new employee.
Where new is the keyword that would instantiate this class or give this class a physical representation,
right?
New employee, where basically you will, let's say new employee like this.
Okay.
And then Riddhi will set the values.
Riddhi dot.
Dot means that you are accessing these individual fields.
So these all are fields in that class, right?
Again, we will recap this later, but just for the sake of this problem, I'm explaining it.
So Riddhi dot name is equals to let's say Riddhi.
## [19:00]
Riddhi dot ID is let's say one.
And Riddhi dot salary is equals to something two, three, zero, zero, something like that.
Okay.
So, and so, okay.
Just a second.
Yeah.
So here also you can see that using this object's name and you put a dot, you can access and
change the values of these fields.
So basically that's exactly what we were doing in this pair class, right?
So this is the concept of oops.
So what we did, we created a class called pair.
This pair class stores the element and its frequency.
And what we did over here is we created a new pair here.
We created a new pair, right?
## [19:30]
What?
Okay.
Let me write it like this.
Since I haven't taught you constructors, I think we've got a bit confused here.
So let me just simplify it a bit even further.
So let me write, I'm trying to keep things as simple as possible, right?
I'm writing, I might be writing bad code, but for you, it's very important for you to understand
first what's happening.
So let's say pair record or entry, new entry, right?
So new pair, entry dot element is equals to this current element and entry dot frequency
## [20:00]
is equals to one because it's a new element.
So that's what I did.
And then what I'm going to do is I'm going to add this new pair or new entry that I just
created into this list, into this record table, table dot add entry.
Does this solve few issues of which you were facing with this pair class?
Because I can understand that you were having a lot of issues.
Yeah.
So for an error list.
So in the last class, we saw that we created a list of integers, right?
I also told you, remember that this list class takes an, it's a type object.
## [20:30]
That is why I told you that we can't do something like this.
We can't do list of int.
We can't do list of float.
If you have to create a list of float, we have to do list of F capital F F L O O T float,
which is basically nothing but an object representation of this unit data float,
which we call that class that we covered in the very first class itself, right?
So similarly, since this list takes a type objects, we can also create a list of employee.
Okay.
You can create a list of employee.
You can create a list of, you know, despair that we just did.
And you can create any class, right?
You can create a class.
I mean, get any random class and you can create a list of that.
No, no, no.
Okay.
Okay.
Similarly, see, forget about hash maps.
Just forget about hash maps and assets and whatever I just, Francis, whatever I just
## [21:00]
discussed or whatever names I just propped up during the initials of the class, right?
Just think of the problem.
Nothing else.
You are given a problem where you are given an array, right?
So again, let me go back to the problem.
You are given an array and all you need to do is you need to calculate the frequency of
all the elements in the array.
And at the end, you need to return the number that comes the highest, that comes the most
number of times in the array.
Just focus on this.
Nothing else.
You will slowly build up this problem to come up with something fascinating.
But for now, let us understand the problem that we are trying to solve.
That we are given an array.
We are counting that a particular element appears.
## [21:30]
How many times we are tracking that using this table that we just discussed, right?
And at the end, we want to find or return the element that appeared the most number of
times in the array.
So if you see over here for this array, you see two appears thrice, three appears thrice,
five appears once and so on.
And you see, when you scan through this table, you see that two is a number which appears
the most number of times because it appeared three times.
No other number appeared as many number of times as two did.
And that is why we are returning two, right?
So for that, what we did is we created a list of pairs, right?
So basically we are, this individual entries appear, this individual entries appear.
And this contains all the list of unique elements.
## [22:00]
We are keeping a track of all the unique elements that comes in the array.
And for all the unique elements, we are keeping a track of the frequency that how many times
this number came in this array.
For example, we are saying, okay, this two came thrice, three came twice.
So by traversing through this array, what we did was we built this table where basically
this table is being maintained in a list data structure.
It's basically a list of pairs where basically you can consider like this.
This is one pair and this is a list of pairs, right?
Where your pair contains the element and its corresponding frequency.
So for that, what we did is we traversed to each element in the array.
We traversed to each element in this array.
## [22:30]
That is what the outer fall loop was doing.
And we first saw, okay, we traversed to this pair.
Now for each element, we traversed to this list of pairs.
Then we saw, do we have an element in this list?
No.
If not, then what we did was we added a new pair.
That's what we were doing here.
If the record was not found in the table, we created a new entry, right?
We created a new entry.
We created a new pair.
We set its frequency to one and we added it to the table.
However, if the record was found in the table, then we simply increase its frequency and
we set the flag to true, okay?
Because just in case, if it comes out of the fall loop, it doesn't enter here and creates
a new record.
At the end, what we did was we traversed to that table and found out the element, which
has the maximum frequency, recorded it and returned the maximum entry.
## [23:00]
So now let's take a quick poll and see if things are clear.
Again, don't worry about anything else apart from this.
Just focus on the problem, the things that we just used to solve this problem.
That's it.
Okay, 96%.
That's a hooping response.
Very glad.
So now let's move forward.
Okay.
So understand this.
The time complexity for this is O of n square.
Again, is this clear?
Why?
Because for every element, we have to scan to the table again.
Okay.
So let's understand this.
## [23:30]
Consider an array.
Consider an array, which is all unique elements.
Let's say 1, 2, 3, 4, 5, 6, 7.
There might be a possibility where all the numbers are appearing exactly once.
And you are being told, okay, you can just return.
If there are elements, let's say there are two elements.
Take care.
Let's see this.
Let's say 2, 2, 3, 3, 5.
Here we see two appears twice, three appears twice, and five appears once.
So you can clearly see that two and three are the numbers which appears the most number
of times.
So now the question tells you if such a case happens where you have more than one number
which is appearing maximum number of times, you can just return any number.
Okay.
So in this case, for example, you see all the numbers are appearing once.
So since all the numbers are appearing once, you can just return any number.
## [24:00]
Right?
Because every number is appearing once.
So which one is the maximum?
Right?
No one is the maximum.
You can just return any number.
Now this is a case.
Right?
The list.
The list.
The list of pair that you would be building.
The size of this list.
The size of this list.
The size of this list.
The size of this list will be equal to the length or the size of this array.
Right?
Because all the elements are unique.
There is no reputation.
So therefore, the list, the size of this array in the worst case can be equal to the
size of this record table that you would be creating.
Now, try to analyze the complexity that what you are doing.
You are traversing.
## [24:30]
There is one fall loop.
One fall loop that traverses each element in the array.
Traverses each element in the array.
In the main array.
In the original array.
So this is overfin.
Right?
Already.
And inside this fall loop, what we are doing is we are again traversing this table.
We are traversing this table.
This table.
Right?
To find out whether the record exists or not.
And while doing so, we just saw in the worst case, there are all unique elements.
The size of this array.
The size of this array.
And this array.
Can be.
And then this table.
This list.
Can be the same.
So in the worst case, this size can also be O of n.
So how many.
## [25:00]
What is going to be the time complexity?
The time complexity would be O of n.
Into O of n.
Because for each.
Each element in the array.
You are.
You.
At max.
You might have to traverse all the elements.
So it is O of n into O of n.
That is O of n square.
And the space complexity.
This is the time complexity.
And the space complexity is O of n in the worst case.
Because the length of this array.
As I just told you.
Can be equal to the size of the array.
Right.
So the time complexity is coming out to be O of n square.
And the space complexity is coming out to be O of n.
Again.
A quick poll.
If any doubts.
You can write it down in chance.
If you have got it.
Just type a poll.
Just answer the poll.
Okay.
I think this is clear.
## [25:30]
Though participation of this poll is very less.
But.
I hope this is clear.
Right.
Okay.
Now.
This is a very bad solution.
Because obviously.
We are getting into the time complexity of O of n square.
We are also taking up extra space to build this problem.
But.
At least we are able to solve this problem.
So that is a good start.
But we have to optimize it.
Okay.
Now.
How can we optimize it?
O 1 space complexity.
We will come to that.
We will come to that.
Okay.
But I don't think O 1 space complexity.
Is doable.
But we will see to that.
Okay.
Because anyway we have to store.
Right.
The frequency.
## [26:00]
Okay.
Now.
To optimize this problem.
Let us try to understand.
Where we are taking this extra time.
Okay.
So let me again.
Draw this table.
Because that has got a bit missing.
So let's say.
That this is the element.
And this is the frequency.
Right.
And let's say.
2 has appeared thrice.
5 has appeared twice.
7 has appeared once.
And so on.
Right.
8 has appears.
Once.
Right.
Once.
Right.
And what we have to do is.
What we are doing is.
We are traversing all the elements in the array.
One by one.
Right.
And we are scanning through this entire table.
And since we are scanning through this entire table.
## [26:30]
So.
See.
You have to traverse this array.
Right.
That is for sure.
You cannot neglect that.
Because that is your input array.
And if you don't traverse the input array.
You won't be able to come up with the answer.
Right.
Because you have to know how many elements are appearing.
Exactly.
How many times.
So this is something that is.
This traverser of the array.
That is O N.
Right.
So this is something that is.
This is something that is.
This traverser of the array.
That is O N.
Which takes O of time.
Is something that is.
That is unavoidable.
Right.
The extra time that is coming up.
Is.
From the fact.
That to check whether an element exists or not.
## [27:00]
In this particular table.
Right.
We have to traverse through this entire table.
To understand.
That.
Hey.
Does that record exist or not.
And if it does.
If it does.
What is the.
What is the current value.
So that.
Because I need to know the current value.
Because I need to increase this value.
By one.
Right.
So what is the current frequency.
So in order to come up.
Is.
Is that element.
Or.
Does that element.
Does that element.
Exist.
In.
My table.
If yes.
What is.
Its current.
What is its current.
## [27:30]
Frequency.
I need to know the current frequency.
Because I need to increase this value.
By one.
And.
In order to do so.
And this is for each.
Element.
In the array.
In order to do so.
In order to perform this operation.
We are taking o of n time.
And since.
And that is the reason.
That is the reason.
Our complexity is coming out to be o of n square.
Now if we can better it.
If we can better this time complexity.
Our overall time complexity.
Will come down.
Now.
The next goal is.
To come up.
Instead of taking o of n time.
Can we come up with a constant approach.
To answer this question.
And if we come up.
With a constant time complexity approach.
In o of one approach.
## [28:00]
To answer this question.
We know.
That our time complexity.
That was coming out to be o of n square.
Would reduce to o of n.
Because previously.
O of n.
Into n.
Because of this.
To answer this question.
We were taking an extra o of n operation.
But now.
If we take.
Constant time.
If we take constant time.
To answer this question.
Our time complexity.
Would be reduced to o of n.
Okay.
So now.
This problem is clear.
That all we need to do is.
In order to answer this particular question.
That does this element.
Does this element.
Does this element.
Exists in the table.
If we are able to solve it.
In constant time.
We are able to.
We would be able to.
## [28:30]
Bring this down.
Into o of n.
Okay.
Okay.
So an interesting way.
Interesting way.
To solve this problem.
That is.
We will take an array.
Instead of taking a list of pairs.
And stuff.
Okay.
Let's forget about the list of pairs.
That we created.
We will create a new array.
Right.
And we know.
That each of these arrays.
Have indices.
Okay.
We know that.
Right.
An array is denoted by the indices.
And so on.
Right.
And so on.
Right.
Now.
What are we going to do is.
Let's say this is the array.
## [29:00]
This is to.
We will take the same example.
Two.
What was the example.
Okay.
Let's check out.
We will take a new example.
Okay.
So now.
What we will do is.
Instead of maintaining that table.
Instead of maintaining that table.
That we were just doing.
Using the list of pairs.
What we will do is.
We will traverse each element.
Right.
And this is going to be a new array.
Let's say.
The table array only.
Right.
So instead of creating a list of pairs.
We create an array.
That is.
Table.
Right.
We will come to this later.
But for now.
Let's say.
That we have created an array.
## [29:30]
Of some size.
Okay.
So what we will do is.
For each element.
Let's say.
We encountered two.
We would simply go to this index two.
And initially.
Another thing.
In Java.
plus plus.
The initial.
Values of the array.
Or the default values of the array.
Are all zeros.
This I told in the very first day of the class.
Okay.
So let's say.
You create an array.
Int arr.
Equals to new.
Int of five.
Right.
So your array.
Would be created.
Where all the elements.
Would be filled with zeros.
In C plus plus also.
I think it's the same.
In C it's default value.
## [30:00]
But we are not dealing with C.
So forget about that.
Right.
So let's say.
Now.
Similarly.
You create an array.
Of.
Let's say.
You create an array.
In Java.
You do this initialization.
You're all the arrays.
All the array.
Like all the elements in the array.
Is initially filled with zeros.
Now what you do with the array is different.
You change the values and whatever.
But initially.
The value would be zero.
And I already had talked about it.
In the previous classes.
So initially.
Now.
When I had this table array.
This is filled with zeros.
Okay.
Now.
When I encountered two.
All I would do is.
I would go to this index two.
## [30:30]
And increment its value.
So currently.
It is zero.
So it will.
Get incremented to one.
Okay.
So two is done.
And this denotes.
We'll go to this three index.
We'll increase its value.
By one.
We'll go to five.
So three is done.
We'll go to five.
We'll go to the fifth index.
We'll go to the fifth index.
And we'll increase its value.
By one.
Next.
We have three again.
So we'll go to three.
So three is done.
Three is done.
Okay.
Five is done.
We'll increase its value.
Two.
Two.
So five is done.
Three is done.
## [31:00]
Now we'll go to seven.
So we go to seven index.
We increase its value by one.
Next seven is done.
So now we again encounter three.
So what we'll do is.
We'll go to the third index.
Right.
And we increase its value.
We increase its value.
By one.
And now three becomes three.
Okay.
Three becomes three.
So three is done.
And now we encountered one.
One.
Do you understand what we're doing over here?
Basically.
What we are doing is.
This table array.
Is now.
Storing.
The frequency of each number.
The frequency of each number.
Where.
Just let me delete this.
Yeah.
## [31:30]
Where.
This index.
The index.
Of the array.
Is now.
Denoting.
My element.
Or my key.
This element is basically.
Exactly.
Equals to.
This part.
This left hand part.
This is just what we are calling.
The key.
Right.
Or the element.
Of the array.
Would define my element.
And.
The value.
Or whatever.
Like error of index.
Error of index.
Would basically denote.
The.
Frequency.
Of.
Just a second.
What happened.
Yeah.
## [32:00]
Sorry about it.
And.
That.
Error of index.
Or error of element.
Right.
Whatever I want to term it.
Will give me the frequency.
Of.
That.
Element.
Again.
You see.
You go to this index.
You get the frequency of two.
You go to three.
And what are we ideally doing is.
For every element.
For every element.
From our original array.
We are simply going.
To the index.
To the index of the particular element.
Right.
To that index.
To that index.
That whatever is the element.
Consider it as the index.
And just increases value.
When you are done that.
## [32:30]
When you are done with that.
So this will be the table. Yeah, so table of element++. So what this table is doing? This table is keeping the frequency of the individual elements where the index is my element and my element and the value at that particular index is my frequency. Now, what does this achieve? Okay, first of all, is this clear? Whatever we just did, is this clear?
## [33:00]
Okay, for the notes, I would prefer someone can volunteer, right? Someone can volunteer to create notes. It would be better and then share with the class. For the list of the homework problems, I would anyway keep homework, so that is sorted. And I would give you a syllabus for this course in due course of time within the next one or two weeks. Yeah. Amul, you can go and check the recordings now for how you can continue the class. Yeah, that's a good question. Who asked this? Yeah, we will come to that. We will come to that. But for now, let's consider that this array contains only positive elements, 0 and positive elements. Yes, yes, this is frequency array. This is exactly what you call frequency array.
## [33:30]
I don't, let's say, I like giving names to this. I take a problem and I try to show you that, hey, this is the problem. And then I show you that how can you solve this problem. Yeah, frequency counter, whatever name, fancy name you come up with, but this is exactly right.
I don't know whether you, whether I pronounce the name correctly. Sorry about that. So, you can find a sheet topic-wise on my YouTube channel. So, we will share that sometime later, right? Okay.
Okay, so, I'm sorry, I lost the poll. Okay, so, I think this is clear, right, what we are doing. So,
## [34:00]
So, what problem does this solve? Okay, what problem does this solve? This basically solves the problem of accessing a particular record in this table, because we know that whenever we access an element or an index of an array, it takes constant time, right? So, therefore, whenever, so this question, the question that we were trying to solve, that does this element exist in the table? This we don't have to check. This problem is solved because let's say we already created this array of that size, right?
And even if it doesn't exist, its value is set to zero, right? So, by Java default compiler, right? So, this question is done. We don't need you to think about it. If, yes, what is the current frequency of it? It's very simple. Go to that index, ar of element, and you get the frequency of that element, and increase the counter by one, increase the value frequency by one. That's it. That's what you have to do.
## [34:30]
And therefore, since you're directly accessing the array index, this complexity comes down from O of n to O of 1. And as a result, your time complexity comes out to be O of n into 1, that is O of n, that is exactly, that is exactly what we were trying to achieve. So, time complexity-wise, we did a great job, right?
Now, let's look at the space complexity. Can anyone tell me, can anyone tell me that what is going to be the size of the table array? Like, this part is clear. I traverse each element in the array, and I increase, I do table of element plus plus. But I also have to create this, this table, right? So, I have to do something like int of table is equals to new int of some size, and what is going to be the size of the table? Yes, someone answered it correctly. It's going to be the maximum or element that exists in this array.
## [35:00]
Why? Because, let's say, 1, 3, 8, 18, 23, let's say, let's say, 2, 3, 18, and random stuff like that. And here, we need, in this table array, in this table array that we are creating, right, we are treating an element as the index, right? So, whatever the maximum element, whatever the maximum element of this original array would be, that would be the size of the table, right?
## [35:30]
So, this will be the max element of the array plus 1 because of 0 based indexing. So, max element of the array plus 1. So, find the max element of the array plus 1, whatever it can be, plus 1, right?
But even to find the max element of the array, we will just require to traverse the array 1. So, that will also be done in O of n. So, O of n plus O of n. So, that the complexity would still be O of n, but the space complexity will come out to be O of the max element, the max element of the array.
I hope this is clear. This is straightforward. But, now, we have a problem. One is, let's say, the size of the array, let's say, is n, and that is 10 to the power 5, okay?
## [36:00]
But, and let's say, we have some number of elements. Let's say, there's a 5-sized array. That is also fine. But, let's say, the maximum element of the array is huge. Let's say, we have an array like this, 1, 2, 15, 100, and let's say, 10 to the power 7 something, 10 to the power 7 or something, or 10 to the power 8, or let's say, 10 to the power 12, like, in long, right?
So, we have a value like that, right? In that case, we cannot create such a big array, right? So, again, we understood that time complexity-wise, we did a good job than the previous solution, but space complexity-wise, it's iffy, right?
## [36:30]
Because, if the max element of the array is in long, integer, I mean, it's very, very big, and that size is something that we cannot create, I mean, we can create an array of size max 10 to the power 6, right?
So, if it is greater than that, if the maximum element of the array is greater than that, then we are going to run out of space.
Like, the compiler won't even allow us to create an array in the first place.
Then, this solution would fail because this array is not going to be created, right?
Also, do you understand another drawback of this?
Let's say that this is 10 to the power 6 only.
This is 10 to the power 6 only.
## [37:00]
And let's say you are able to create, like, 10 to the power 6, this is the maximum number, and still you are able to create an array of size 10 to the power 6.
That is also fine.
But imagine this array table, which is going to be of size 10 to the power 6, that is around 1 million, right?
The 1 million would be the size of the array, but you've only got 5 elements.
So, just understand, you have 0, 1, and like this.
So, 1 is 1, 2 is 1, 15, let's say 15 is 1, 15th index is 1, then 100th index is 1, and then maybe somewhere down the line, 10 to the power 6 is 1, right?
But all these spaces are getting wasted.
All these spaces are getting wasted.
So, the first drawback of this approach is, first drawback.
## [37:30]
So, let's take a look at the drawbacks of these approaches.
Like, we did better in terms of time complexity, right?
Okay, one thing which I also missed out.
One thing which I missed out.
First, let me clarify that.
I don't know why my iPad is working so slow today.
So, the time complexity is going to be not just O of N.
Because, remember, we also have to traverse this array.
We also have to traverse this array, right?
To find out that which is the maximum, which is the element with the maximum frequency.
Because we have to traverse this table to find out, right?
The time complexity would be either O of N or the maximum element of the array, whichever number is greater.
If N is greater, then the time complexity will be O of N.
If the max element of the array is greater, then the max element of the array is greater, then the max element of the array, right?
## [38:00]
So, again, if the max element is 10 to the power 8, 9, then again, you can also run into a time limit exceeded error as well, right?
So, we understand there are some drawbacks, right?
So, let's look at the drawbacks of this approach.
Though it solves the problem of answering that particular question we asked in O1, but there are drawbacks.
One drawback is it can run into time complexity error if the maximum element that exists in the array is huge, right?
Similar is space complexity out of space issues, like the maximum element of the array is huge, similar thing.
Third is we can, we just saw that a lot of space wastage, a lot of space wastage.
## [38:30]
Let's say there are only five numbers, but the maximum element is a huge number.
Then we are creating an array of such a larger size, but other elements in space are just not getting used.
Also, space wastage as well.
Another one is negative numbers.
Though I still feel, just think about it.
I mean, if there are negative numbers, you cannot directly use the solution because if you do, let's say there is a negative number, right?
Let's say this array contains negative numbers, let's say minus two.
And if you do, error of element of plus plus, what we are doing, error of minus two will give you an out of bounds exception error.
I mean, an index out of bounds or whatever.
## [39:00]
They will give a combined error, right?
So even if there are negative numbers in the array, this is also a drawback.
However, however, there is a tweak to this.
You can still handle that.
But let's not get there.
I mean, that would make things too complicated for now.
So negative numbers is not exactly a drawback.
But for now, we can understand if there are negative numbers, then the solution is definitely not going to be as straightforward where we are doing this table of element plus plus.
There are tweaks that need to be done, but yeah, the solution is not going to be straightforward, that's for sure.
So these are the four drawbacks that we see.
And most importantly, focus on these three drawbacks because there is something that can be done with this, but there is absolutely nothing that can be done with this, right?
## [39:30]
So now, so far, we saw two approaches to solve this problem.
One by using a list of pairs, right?
And other is creating a frequency array, right?
Something which you call a frequency array, which your friend termed.
So are things clear till now?
Let's take a quick poll.
Let's take a quick poll, guys.
Whoever's taking the poll.
## [40:00]
And just a quick tip, whatever I'm teaching in the class, just because I'm saying it, don't take it for granted.
Like, go and give it a thought and try to break whatever I'm saying, right?
That we would learn.
So after the class, like, try to question a lot of stuff that I'm saying.
Sometimes also it might happen that I'm wrong as well.
It might happen, right?
So question stuff and question whatever I'm trying to say and try to break it.
And then only you would, you know, learn a lot of stuff.
That's how I develop the, like, my problem solving skills, right?
These are the tips that will help you to increase the problem solving skills.
Spend a lot of time with one particular problem.
## [40:30]
Fair enough.
But try to understand the problem in and out because if there comes a slight variation of the problem,
we'll be able to solve it easy.
Okay, 92% says everything is clear so far.
So now, we want to come up with a time complexity of O n.
Time complexity of O n.
Space complexity, we cannot do much because anyway, we somehow have to maintain a table sort of data structure
that we are sure about.
So space complexity is fine to be open, right?
We cannot do much with that space because anyway, we have to keep the numbers and its corresponding frequency.
We need to store that somewhere.
Otherwise, we won't be able to deal with it.
So space complexity-wise, O n is fine.
But time complexity-wise, we definitely want to do it in O n.
And we came up with an approach.
We just came up with an approach where we would use this frequency array, voila, concept to use that index as the element
## [41:00]
and the corresponding value at the index as the frequency, right?
But again, there are drawbacks to that approach that we just saw, right?
But one of the major drawback is we have a lot of space wastage
and we have to basically create the frequency array to be the maximum number of that array, right?
But the main focus is focus on this third point.
There are a lot of space wastage.
There are a lot of elements that are going to be an array which are not going to be a table array
which are not going to be a part of the original array.
And therefore, if you solve that problem, if you come up, so now, let's think about this.
## [41:30]
If you come up with an approach very similar to the frequency array that we just saw.
So frequency array, what we are doing is, if we simply go to ar of element plus plus,
if we simply do this, we are able to access this element in constant time and increase this value.
And that is why our time complexity was coming to be 0 of 1.
The only drawback was this thing.
Again, this is stable.
Very sorry.
This is stable.
Now, the error is the original array.
Okay?
So table of element plus plus and that is why your time complexity was coming to be 0 of 1.
But now, can we, like, but the problem was this table array's size had to be defined a huge number
## [42:00]
and that huge number is the maximum size of the array.
We ideally want to come up to a solution where it's accessing an element or accessing the frequency,
accessing the frequency or the question that we were just trying to answer here, right?
That, what was the question we were trying to answer?
Yeah.
Does that element exist in the table?
If yes, what is the current value, right?
So this question, this question or accessing the frequency waller question, these are both the same.
This would be done in constant time, right?
And, and the second problem that we're trying to address is, in order to do so, we don't take any unnecessary space.
## [42:30]
Unnecessary space.
I mean, don't, by saying that, I mean that don't take, in this table, in this area of table, right?
Those indices, those indices shouldn't exist, which is not yet recorded in this particular table, right?
So, for example, you see that we saw 1, so 1 should exist.
There should, there should be nothing called 0 that should exist.
There should be nothing called 5 that should exist or 4 that should exist, because 4 and 5 are not even present in the table, right?
So, therefore, but an array cannot do that, a general array cannot do that, right?
## [43:00]
Because an array is basically an ordered stream, right?
So, we have to come up with a data structure, which doesn't take any extra space, but again, accessing the frequency or accessing a particular element and its corresponding value should be done in one time.
Again, we need a data structure.
We need a data structure where, in order to access an element, it should take constant time, right?
And in doing so, we don't, we only store that element and don't store any unnecessary element that we were storing in the array, right?
So, to solve these two problems, this data structure gets introduced.
## [43:30]
That is something we call an hash map, right?
And in C++, it is called an unordered map.
I would show you both the things.
It's just a syntactical difference.
Though I'm out of touch with C++, so still I will just show, I will show you, right?
I mean, it's not a problem.
Okay, so what does this hash map do?
Let's see how can we define a hash map.
So, you can, similar to a list, it's a map.
So, map, it stores a key-value pair, similar to a record that we are storing the element and its frequency, right?
So, it stores a key and a value.
So, what is going to be the key in this case?
What is the type of the key in this case?
In this case, our type is going to be an integer because we are storing an element.
## [44:00]
And for each of the element, the corresponding value is a frequency, which is again an integer, right?
Map, let's name this table.
Let's keep the naming consistent so that you don't guess up things.
Table.
Again, if you're editing this class, make sure you don't miss the next class because in the next class, we're actually going to see how this map is working behind the scenes.
It's going to be a very interesting class.
And it is a question which I got asked in one of my interviews.
And it is a question that a lot of companies will ask you during your placements.
I won't say key fang type of companies when we ask you that question, but it is very important for you to know how a national work works behind the scenes.
## [44:30]
Plus, there are a lot of other companies who are going to ask you that question, right?
And not many people know about that.
So I don't want to cover that in this current class because you would get confused, right?
But you're definitely going to cover it in the next class, okay?
So new hash map.
For now, let's try to treat it as a black box.
See what's happening and what's not happening.
So similar to a list, we are creating a map called table, right?
Which is a new hash map, right?
Similar to what we are doing with a list of an integer, list is equals new array list, right?
Again, and I told that array list is a type of list.
Hash map is a type of map.
There are different other types of map as well.
## [45:00]
We are not going to look into that.
For now, we are looking into hash maps.
Later on, we will learn about remaps and other stuff, right?
In C++, this is basically you can define as an unordered map of int n.
You define like this.
That's it, okay?
So this is C++.
This is Java.
Okay.
Now, let's say you want to, let's go back to another question.
Let's say you want to store that for a particular employee.
What is, let's say, what can we store for that particular employee?
## [45:30]
What is this last working date?
Or let's say, you know, let's store its ID only.
Let's say for a particular employee, what is this ID, right?
In that case, we will take a map of an employee.
We created an employee class.
And just forget that in that employee class, let's say we are not, for some reason, for
some reason, we are not storing this ID here.
Let's say for some reason, we are not storing this ID inside that employee class.
We are not storing it here.
It just contains the name and it contains the cell.
Okay.
And now you're saying that we want a table where this employee will map to a corresponding
ID.
So for that, it will be a map of an employee and an integer where the employee is going
to be the key.
## [46:00]
This is what you call a key.
This is what you call a key.
And this is what you call a value map is equals to new hash map, right?
Now, so you have created a map.
So a map exists, right?
Now, at this stage, if you try to print the map, if you try to print the map, it will print
nothing because there is no record in this map.
Now, you want to put elements in the map, right?
And you also want to check whether that element exists or not, okay?
So we'll come back to the same problem of counting frequencies in an area.
## [46:30]
And what we'll do?
Yeah, use of dictionaries also.
So basically, dictionary isn't as a concept in Python.
So C++ is unordered map, for Java it's map, and for Python it's a dict.
Yeah, so I haven't touched Python for a long time, but yeah, this is what it is.
And see, this concept of map data structure is there in every, just like list, map is there
in every programming language, it's just the syntax is different, right?
But in C, you don't have something out of the box as map.
So that is why I tell you that don't at least use C in a coding interview.
Don't even think about it because if you're using C to solve a coding interview, then
imagine you have to create a map, an error list out of the box.
## [47:00]
So it would be a nightmare.
Anyway, you will slowly get that as we move forward.
Okay, so now let us traverse the elements one by one.
So first line of code would be this.
The second line of the code would be this.
You only want to code it out as well.
For int element from the original array.
So now what we are checking is whether that element exists or not, right?
So whether that element exists in the table or not.
Sorry, this would be the first line.
This is for the mt, forget about this.
This would be the first line that we have created a new table, right?
So now for each element from that array, right?
What we're going to do is we have to check whether that element exists in the table
or that element exists in the map or not.
There are two ways of doing that, like two syntaxes of doing that.
## [47:30]
One is either you can do like this.
If table dot contains key of element, this returns a boolean value.
This function takes the element, takes the key, right?
Takes the key as value and it checks whether the entry for that particular key is there
inside the map or not, right?
So map is basically a key value here.
You are that, right?
So map is basically exactly the table that we were trying to build using the list data structure.
It is exactly what the map will do it for you.
The only thing is here to access a particular element, we have to traverse this entire list
and that was taking a linear time, O of n time.
## [48:00]
Map will directly go to that particular index just like an array and hence it will be O of
one time.
Average time complexity is O of one time.
Don't like average for each other though, don't get confused.
Just remember it will take O one time complexity just to access a particular element, but underlying
structure is going to be like this only.
Okay.
Okay.
Now, one way of checking is if that table contains that key.
The other way of checking is if table dot get element not equals to null.
So basically what it does is this table dot get element, this map object dot get and when
## [48:30]
you pass the key, right, what it does is it gives you, it returns you a value if there
is a corresponding value present for that element.
But let's say that element is not, doesn't exist, right?
Then it returns a value that is basically a null.
Null I think I'm very aware, like in C++ is also there, I guess.
Yeah, I think C++ is there, but definitely there is a null, right?
So if it is not equal to null, then it means that a value for that particular table exists.
But let's say we'll go with contains key for now.
We'll keep it simple and we will go with this.
So what we'll do is we'll check that if the table dot contains key and the element, then
## [49:00]
what we'll do is we have to update, we have to update the elements frequency by one.
So for that, we will use this method table dot put, we are putting element into the map,
right, where element is going to be the key and what is going to be the value?
The value is going to be the current value that you will get by calling this method get.
This is the put method to put element in the map.
This is the value to get current element in the map, the current frequency, the current
value of the element or the current frequency of the element.
So table dot get element, that will give us the current frequency plus one, right?
Now, if it doesn't contain, then what we'll do?
Table dot put element and simply one, right?
## [49:30]
At the end, at the end, we are going to iterate over this map, right?
We are going to iterate over this map and it's going to be very simple, like just calculate
the max frequency and not doing this, right?
So, yeah.
So that is basically what a map is.
So map.
So let's take a look at the operations or time complexity of the operations.
A contains key takes a time complexity of O of one.
Put O of one average, get O of one average, but forget the word average, consider it as
## [50:00]
O of one.
All these operations in the map is O of one.
Is this clear?
Now I'm going to code it.
I'm going to show it by coding a few things, but is this clear?
You open up a Java ID.
I can share the notes, but the problem is my handwriting is so bad in this iPad.
I'm not sure whether you'll be able to figure it out.
What I would suggest is anyone with a good handwriting or a good note-taking capability can
fabricate this out.
But the best way is try to understand the things.
## [50:30]
If there's any issue in a few areas and you missed it out, go and rewatch that part of
the lecture and practice problems.
That way it would be better.
Okay.
So 95% is clear.
Now let's code things out.
C++ returns last index element is not present in what if it is actually in the last index.
## [51:00]
We didn't get your question.
What do you mean by the last index?
Okay.
Let's code this out.
Let's see things working in action to give you a...
So I will just now, anyway, my battery's down on the iPad.
I will just share the screen from here and code it out.
So I've got an online Java compiler.
I don't know how it works.
Anyone has any better suggestions for a good online Java compiler can send it to me right
now or you can continue with whatever I just want on the internet.
Reptile, right?
Reptile it is.
## [51:30]
Login.
Reptile it is.
What do you mean by the next index?
What do you mean by the next index?
What do you mean by the next index?
What do you mean by the next index?
## [52:00]
What do you mean by the next index?
What do you mean by the next index?
What do you mean by the next index?
What do you mean by the next index?
What do you mean by the next index?
Okay, someone tell me how to make this dark.
What do you mean by the next index?
## [52:30]
Anyway, so, the algorithm is there.
Okay, so let us see this.
So let me run this and see how it works.
Okay, so what we'll do is, we'll take an array, right?
So, let us first check out a map again, which is a map character.
So we'll take a map of integer, integer, okay?
And we'll say a map.
We have to import a map, Java.util.
Usually Java.util is imported, but yes.
Okay, import Java.util.star.
You have to import this package to use a map, okay?
But in lead code and all these things are taken care of.
## [53:00]
We don't need to import this.
I don't know why it is asking here.
Okay, cause to new hash map.
Okay.
Now, what we can do is, util.star.tuk, yeah, yeah.
Okay, it is 1.7.
Okay.
Why is this 1.7 unless?
So ideally what happens is, the problem that we're facing is, before 1.7, we had to type
like this.
On the left hand side and the right hand side, the type had to match, right?
Now, after Java 1.7, they told E, you can omit this part and what the compiler would do
is, they would take this right part, sorry, left part and put this right part here as well.
## [53:30]
So this is like a syntax of sugar, nothing else.
Now this compiler seems to be using, seems to be using an older version.
See?
That is what they're saying.
So I'm not allowed for source level below 1.7.
I don't know why it is using a lower version.
Maybe you can change it.
But sure, that is not important.
But this is optional.
After 1.7, so when you would be doing it in lead code or not, lead code or lead code compilers
or lead service compiler would see that this thing is not required.
Even if you give it on the right hand side, this is completely fine.
Okay.
Okay.
Now let's say, let's put some elements in the map.
It's already giving us some map.put12.
Okay.
Let's take a string.
That would be better.
Let's take a different data.
Let's take a string integer.
And this is string integer.
Let's say, let's put with D. And let's say.
## [54:00]
Okay.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
## [54:30]
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's say, let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
## [55:00]
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
Let's put some elements in the map.
## [55:30]
Let's put some elements in the map.
of this map, this entire map.
Let's print out this map and see how it is.
See, it is stored as a key value pair,
where Akash's value is 5, Riddhi's value is 6,
and Ranjit's value is 7.
Okay.
Now, one thing to note over here,
since this is a hash map,
so the elements are going to be in an unordered form.
Now, what do I mean when I say unordered form?
Unordered form means that it doesn't follow any specific order.
## [56:00]
See, I inserted Riddhi first.
Okay, then I inserted Akash,
and then I inserted Ranjit.
But here, Akash was printed first,
and then Riddhi was printed,
and then Ranjit was printed.
So there is no specific ordering when you're trying to iterate over the map,
or when you're trying to print the values of the map one by one.
And that is why it is called an unordered map in C++.
In Java, the same thing is called in HashMap.
But always remember,
in a HashMap,
you cannot rely on the order of the elements in which you are inserting it,
or you cannot rely that the,
you know,
there is going to be practically no order,
it's going to be completely random.
And when I talk about the order,
it's the ordering of the keys.
So here, you see,
this ordering,
like the Akash pair was printed first,
## [56:30]
then Riddhi,
and then Ranjit.
So there is no ordering, right?
Okay.
Now let's say if you need an ordered map,
where, let's say,
you want this map to be sorted according to its keys,
then the map would come into picture, right?
Now let's say you want a map where,
which will behave as a HashMap,
but it will be ordered according to the insertion order.
For example,
I added Riddhi.
So Riddhi should come first,
then Akash should come,
and then Ranjit should come.
So for that, there is something called a linked HashMap,
if I remember it correctly, right?
So if you now print it,
you would see that Riddhi was inserted first,
Akash was inserted second,
and Ranjit was inserted third, right?
## [57:00]
And therefore,
they were printed in the same order as they were inserted.
However,
since if it's a normal HashMap,
if it's a normal HashMap,
then this will depend.
So for now,
just stick to this.
This was just an extra knowledge,
but always remember,
HashMap is something where you don't have any order.
Okay?
Cool.
So we created the map.
Now we want to get an individual element of the map.
Let's say we want to get the value of Akash.
So this should be 5.
So it is 5, right?
So now let's say we want to create a value,
which is non-existent.
So it will get null.
So we get null.
Okay?
Now we want to put a new element that we've already done.
## [57:30]
Right?
We have covered get put.
Okay.
Now let us see key whether this key is there,
contains key.
Right?
So this particular value.
So this should print false.
And if the key is present,
that will print true.
So if you print Akash,
this will give you a value of true,
which I'm not showing.
Okay?
Now,
there's one other interesting method,
which I won't show you now,
which I will show you when I will be doing the problem.
Okay?
Another thing is,
let's say you want to iterate the map.
Iterate the map one by one.
How do you do this?
This is a very,
## [58:00]
it's a very crazy code that I have,
that you have to iterate over the map.
So what you do is,
this is a very crazy code.
Okay?
Don't get into this.
What exactly it is.
If you want to understand why this code is crazy,
go and check my collection framework video
that I have on YouTube channel.
There you will get a feel
at what exactly that is.
Why we write like this to iterate over the map.
Okay?
But for now,
you can just mug it up.
Just a syntactical thing.
Okay?
So,
we have a set of map.entry.
Let me,
I also forgot in the syntax.
Map.
In Java.
Map.
Entry.
Entry.
Entry.
## [58:30]
Entry.
Yeah.
Same, right?
It's a right foot what is on.
Why is this?
This is exactly the map, right?
Oh, sorry.
This is free.
Okay?
So what it does is basically it asks the map to give an entry set.
Right?
So basically given set.
We haven't covered set yet, but we will see that as well.
And what it would do is it would return this set and we have to traverse, iterate this through
the set.
We cannot iterate a map directly because map is not iterable.
Again, I don't want to talk about all this because this will go above your head.
So that is the reason I don't want to talk about it.
I just want, for now, I just want you to mug up, mug this one line up.
## [59:00]
Very simple.
Okay?
So we are going to simply iterate one by one from the set.
Where?
This is an entry.
And, and it's fine.
Like even when I first saw this code, I was also a bit flower casted.
It's fine.
Just remember to iterate a map, you need to call this method map.entryset.
Right?
Where you would get a, where you would get a set.
Right?
And then you need to iterate to the set.
Okay?
Where each of the set will have these values.
So this, this set is a type map.entry of string slash integer.
So what are we doing is we are traversing each set.
And this is a, this is this type.
Right?
Again, you don't need to bother too much about it.
Okay?
## [59:30]
So system.out.print again.
Entry.getKey.
That will give you the key.
System.out.print.get value.
Okay.
So let's write like this.
Has.
Number of letters.
Okay?
Entry.get value.
So this will give you the key.
This will give you the value.
And in this way, you can iterate a map.
So remember these two lines of code.
Okay?
Done this.
You would see Akash has five number of letters.
Okay?
Entry.get value.
So this will give you the key.
This will give you the value.
## [60:00]
And in this way, you can iterate a map.
So remember these two lines of code.
Okay?
Done this.
You would see Akash has five number of letters.
Okay?
I think I missed a space.
And in this way, you can iterate a map.
So remember, these two lines of code.
Okay.
Done this.
You would see Akash has five number of letters.
Okay, I think I missed a space.
So this is the...
Why is this so slow?
Not sure why this is so slow.
Yeah.
So Akash, this is the key.
This is the value.
This is the key.
This is the value.
This is the value.
Right?
Any doubts so far in a map?
## [60:30]
Yeah, yeah, you are true.
That's what I just said.
Any doubts, sir, with this?
Yeah, you can remove elements in a map as well by using a remove method.
But it is not really required.
Like, you hardly require to remove an element from map.
But that is also in a one constant time operation.
## [61:00]
Any doubts?
Default value in map.
Okay.
What do you mean by default value?
Do you want to understand key?
No, I mean, okay.
I think there's some logical...
You have some logical misunderstanding.
## [61:30]
See, when you put an element into a map, you're putting a key and its corresponding value.
Right?
So you are forced to put a value.
Right?
When you're adding a key.
In arrays, when you're creating an array, you're creating the indices because you're creating
the array of that size.
But you're not putting any elements in that index.
So that is why there's a concept of default value is coming into the picture.
Right?
But in map, you're forced to put a value.
Right?
So where does this default value concept comes here from maps?
Ask this to yourself.
Yeah, yeah, Moola.
Yeah, same.
But again, I haven't worked with JavaScript much in that depth.
So, yeah, just double check stuff.
But I'm very sure maps is there in every year reprogramming language.
## [62:00]
So, mutability in HashMap.
Good question.
So, maps are mutable.
But let's not get there right now.
I don't want you guys to get confused with a lot of stuff.
Again, there is a very comprehensive video.
I keep on posting this video every day.
So, if we're a little bit conversing with Java, this is a nice video from Collection Framework
which will teach you everything in depth.
All the questions that you have is going to be solved.
Even if you're not watching it now, go and watch it later.
There is a separate video on maps that I also have.
We'll share that as well.
Java maps.
## [62:30]
See, this is a video.
But this is like more of a revision video which we just did.
This is like working of maps.
And if you want to know the internal working of a HashMap which we will anyway discuss in
the next few classes, then this is the video.
If you want to understand how are HashMaps implemented in Java and how can you implement
your own HashMap from scratch, this is what this exact video is for.
So, this is a one-hour video, a very comprehensive video.
If you're a little bit confident, you can go and check this out.
These are good videos to watch.
But again.
## [63:00]
Yeah, you can change the keys, right?
Vinas, no.
I was planning to cover maps and sets.
I mean, we are going to solve actual maps problems.
We are going to actually solve maps problems.
Because see, data structure have covered lists.
We have covered maps.
Next, we are going to cover sets a bit.
Sets is very easy to, very simple.
You will take hardly 15-20 minutes.
If you understand HashMaps, you will understand sets within 15-20 minutes.
See.
So, okay.
Set says nothing, okay?
Here, map contains a key value pair.
Set only contains a key.
That's it.
So, set will be basically like an integer.
Set.
## [63:30]
Equals to new has set.
Okay?
And what it does is, set contains all the unique elements.
Okay.
So, set contains only the unique elements.
So, for example, let's give an array.
Okay?
And let's give an array.
And you have this array of 1, 2, 2, 2, 3, 3, 3, 4.
Right?
Now, you put this into a set.
Okay?
So, you add all the elements of this array into a set.
So, what happens is, set.add x.
## [64:00]
You put all the elements of the array.
Add works behind the scenes.
That is why it has it.
There's a HashMap.
Okay?
So, it is work 1.
You can also remove, set.remove x.
If you want to remove, set.remove some value.
Right?
If you want to remove that element, that is also 1.
Similarly, it has an element.
Similar function that is there in set is set.containsKey that we just saw.
Okay?
But let's first print the set.
Let's first print the set.
So, let's say, let's comment this out.
So, set, you can consider, set keeps all the unique elements.
## [64:30]
So, an array can contain duplicate elements, but a set will always contain unique elements.
Map.
The only difference between map and a set is, map will contain the unique keys, but it will
also contain a corresponding value to a set.
When you solve a few problems, this would get clear.
But set would be utilized.
So, when you want to store a unique element, when you want to only extract the unique elements
from a list or an array.
Right?
And map is useful when you not only, when you don't want, not only want to store the unique
elements, but you also want to store this corresponding value.
Just like an element with this corresponding frequency.
Right?
But, inherently, inherently, all the keys of the map, all the keys of the map are unique.
## [65:00]
Okay?
First, let's print the set.
Okay?
Let's print the set and see.
See?
So, we had an array.
Right?
Where we had one, couple of twos, couple of threes, seven, one, five.
You see, when you print the set, it only prints the unique values.
That is, one, two, three, five.
Okay?
So, this is basically the logic of set.
So, now, again, set can be of two types.
One is a hash set and one is a tree set.
Right?
So, just very similar to this hash map, a hash set, again, has no particular order.
Right?
So, I mean, if you try to print a set, there is no guarantee that it is going to be printed
in any particular order.
## [65:30]
In any particular order, I mean, I might talk about the order in which they were inserted
or I might talk about the order in some sorted order.
Right?
So, similar to a hash set, similar to a hash map, a hash set is also something that works
exactly behind the scenes, just like a hash map does.
But, again, it has no specific order.
So, when you try to print a set, hash set, it can get printed in any particular.
So, now, similar to this hash map, a set will have this add method, which is a time complexity
of one.
It will also have a method set.remove, let's say, one, two, remove this element five.
So, this also has some time complexity, O of one.
If I go and print this, you will see the element would be removed, five would be removed and
## [66:00]
it would be only left with one, two, three.
Right?
So, add and remove.
Similarly, set also has an method called contains.
Instead of contains key that we just saw in hash map, here, it is only contains.
Right?
Contains, let's say, five or let's say two.
Okay?
So, you will see, this will return true because it contains the element true.
Right?
Okay.
So, yeah, add is O of one, remove is O of one, two, contains is also O of one.
So, these are the three important methods of set.
Also, there is another method in set, that is set dot size.
Okay, set dot size is O of N because we are trying to find a set of the elements.
And there is also another method, set dot is empty, which determines whether the set
is empty or not.
So, this is also O of one.
## [66:30]
In this case, it will return false because the set is not empty.
Right?
Okay.
I think this is basically a set.
So, set is basically an data structure that will store only the unique elements from a list
or from an array.
Now, what you can also do is, let's say you can add a list.
Okay?
So, let's say, you can add a list.
List of integer.
LSD, new array list.
Okay?
And you add a few elements.
Let's say you can add one.
Let me copy this.
## [67:00]
Let's say you add five, four, let's say.
So, just to show that you can, that this contains duplicate elements.
Now, what you can do is, you can directly pass this list as a parameter inside this set
while creating the set.
So, previously what we were doing is, we were traversing the array, any element in the array,
we were putting into the set.
Instead of doing that, we can directly do a shortcut here.
We can just pass this list into this constructor of this headset itself.
And this would give you the set.
So, let me remove this.
Let me just print the set.
And you will see, all the unique elements in that set will be printed.
## [67:30]
Yeah, one, four, five.
Right?
So, this is the set.
Now, one last thing we want to cover.
That is, see, I just told you that the keys of the map are invariably going to be unique.
Right?
Remember, the table that we were doing is what we were doing.
We were trying to track the frequency of all the elements.
Right?
And that is why I told you that at max, the space of the table will be the number of unique
elements in that array.
Right?
So, one thing is for sure that the keys of the map is unique.
So, can we say that the keys of the map is actually a set?
Right?
And that is why, when you are iterating through that map, see this, when you are iterating
through the map, and you are calling this map.entry set, because each element in the
map, or each entry in the map, is basically a set.
## [68:00]
Or, you can say, all the keys in the map are basically in the set.
That is why you see that you are using a set.
So, that is why you are doing this map.entry set.
That gives us a set of all the entries.
Okay?
So, this map.entry is basically the individual entries of the map.
So, what we are doing is, we were taking the entry set from the map.
Okay?
And we got the set, which contains a set of entries.
And then, sets in set, see, map is not iterable.
You cannot do a fall loop from a map like this.
You cannot do for map of something, you know, map or something.
You cannot use a fall loop to iterate over a map, because the map is not iterable.
## [68:30]
But sets are iterable.
Lists are iterable.
So, what you need to do is, you need to convert this map into some iterable sort of area structure.
And for that, set comes into picture.
So, what set does is, what map does is,
it calls map.entry set.
That gives you the set, right?
And why set?
You just saw, because the keys of the map is going to be unique.
So, every entry, since the key of the map is going to be unique.
So, every entry of the map is going to be unique, right?
So, therefore, it gives us a set of map.entry, right?
And then, we traverse this set that we got from this entry set.
And we are traversing this set as each individual entry.
And they are getting the key.
And they are getting its corresponding value.
So, this is all about it.
Is this clear?
I said, hash maps.
## [69:00]
Any doubts?
Let's take a quick poll.
Before we will just solve that question.
And in the class.
The initial question that we were trying to solve.
90% of you up here.
Yeah, map.termove.key, right?
Lost it as sets.
Why?
Sets are very easy, right?
Sets.
Consider you have a list.
And a list contains duplicate elements.
## [69:30]
You put that element, you put that elements of the array into a set.
What that set would do is, it will remove the duplicate elements.
It will just keep the elements.
A set is a mathematical concept.
It keeps, just keeps the track of all the unique elements in the array.
That's it.
No, sets are not unique maps.
Sets are sets.
Maps are maps.
But, you can consider it like this.
That map contains a key value pair.
A set contains a list of elements which are unique.
So, again, to sum it up, we have a list.
Again, list contains and a list of elements.
That's the name of the list.
Set, but a list can contain duplicate elements.
## [70:00]
Duplicates.
Set is also like a list.
And that is why you can also iterate a set using a 42, just like you do for a list, right?
So, it is also a list of elements, but it cannot contain duplicates.
So, the moment you try to put a duplicate element into a set, it discards it, right?
What is a map?
I mean, a hash set and a hash map.
What is a hash map?
It contains a key value pair, a list of key value pair, where the keys are unique.
So, therefore, if you just separate, so, if you separate the key value, let's say this
## [70:30]
is a map and the map will have a key and its corresponding value, right?
So, these keys, if you want to get the list of the keys in the map, they are basically nothing
but sets because each of the keys in the map are going to be unique.
So, there's also a function in the map that is map.getKeySet, something like that.
I just remember, forgot.
GetKeys, all these from map.java.
Yeah, this is a function, keyset.
So, this is a function.
Map.keyset would return you the list of keys.
But, see that this returns a set.
## [71:00]
So, let me do this, map.set.
Yeah.
So, this would return you a set of integers, set of string.
Consider this map, consider this map, this map, map.
Yeah.
So, this, if you want to do this, map.keyset, it will give you a set, not a list, because
it only contains the unique elements, right, set of string, names, is equals to map.keyset.
And now, go and print an element, print.set, same.println names, you would see, you would
## [71:30]
see that this would bring the names.
What is the issue?
Okay, let me count it down.
Yeah.
See, it prints the names, right?
So, again, list, a list of elements, button, content, duplicates, has set, a list of elements,
but cannot, content, duplicates, a hash map, a list of key value pair, but the keys are
unique, and therefore, if you want to return the list of keys, or rather, a set of keys,
it will return you a set, because the list of keys is going to be unique.
The more problems you solve, this will get clear.
## [72:00]
So, in Amazon, when I was interviewing, there was, in this one of these rounds, they had
asked me a question, which I would solve in the later classes.
So, there, ideally, I was asked to, you know, so I had to solve it using, so, basically,
I had to solve it using hash sets, right?
So, I gave up a solution using hash maps, which was correct, which was not wrong, okay?
But then they told me any optimizer, and then I pulled the concept of hash sets, and then
they were happy, right?
So, what was that?
We'll see that later, but there is some sort of correlation.
## [72:30]
We'll see that.
Anyway, we used much of this.
Yeah.
So, let us now quickly code that, code that count of elements, all the problem, and we
will end the class, okay?
So, let me create a main new tab.
Okay, here I go.
Okay.
Let me comment on this.
So, let us take a map.
So, what was the initial problem?
We would be given a map or an array.
List of integer.
## [73:00]
End of rr, equals new int, let's say 10, new int, put some elements, put some values
in the map.
1, 5, 5, 11, 12, 12, 12, 12, 12, 12, 12, 12, 12, 13, 13, 14, 14, 14, 14, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15
## [73:30]
And you have to check key if map frequency map dot contains key element then frequency
map dot put element comma frequency map dot get element plus one.
Okay.
Else if that is not present frequency map dot put element one.
## [74:00]
Okay.
At the end, once you're done with this, once you're done with this, what we'll do is we'll
traverse the map.
Right.
So we'll use this.
We'll use this code to traverse the map.
So we'll first get the set that is frequency map dot and preset.
Right.
And this will give us a set.
What is the, this is integer.
Now we will unlock up this integer from the set and we will get key.
## [74:30]
Okay.
We need two values.
The max number.
This is something minus one and mass week is equal to zero.
Now we'll check if this entry dot get value is greater than the max frequency that we have
in so far then update the same same logic max frequency is equal to entry dot get value and
max number is going to be empty dot get key.
And at the end, we are going to return the max number.
## [75:00]
That is it.
Right.
So let me quickly run this.
Return max number.
No, sorry.
So let me just go to the next one.
So let me just go to the next one.
So let me just go to the next one.
So let me just go to the next one.
So let me just go to the next one.
So let me just go to the next one.
So let me just go to the next one.
So let me just go to the next one.
So let me just go to the next one.
So let me just go to the next one.
So let me just go to the next one.
So let me just go to the next one.
So let me just go to the next one.
So let me just go to the next one.
So let me just go to the next one.
So let me just go to the next one.
So let me just go to the next one.
So let me just go to the next one.
I hope this is clear.
There's nothing much to it.
Only one small syntactical trick I will show you.
Instead of writing this AFL's four lines of code,
## [75:30]
the way that I prefer is doing it in one line.
So here what we are doing is we are first checking
whether that element is present or not.
If it is present, then get an element plus one.
Else put that element to be one.
So what I generally do is I do,
instead of writing this piece of code,
I write it in one line.
This will impress the anterior.
What I would do is exactly this.
That's what the compiler helped me to get that.
So what it does is frequency map.put element
that you want to put and use this function called get or default.
Now, what this get or default does is,
it says that, okay, you give me this element, right?
So it takes two parameters.
The first parameter is the key.
## [76:00]
And the second parameter is the value which it will return,
which this function will return if that element doesn't exist.
So let's say if that element doesn't exist,
it will return zero.
So let's say there's a number that is not yet there in the map.
So, and that is not found.
So instead of returning null,
what it will return is it will return zero.
And therefore, since this returns zero,
you would add one to it
and the new elements value will be set to one.
Now, for example, that element exists.
So in that case, this zero would be discarded.
This default value would be discarded.
And whatever the current value of the element is there in the map,
that will return.
And then one will be added.
So instead of adding this four lines of code,
## [76:30]
you can just use this one line of code,
one get or default method, right?
That would, well,
it would be easier for you to get the current value of the element.
And if the current value of the element is not there,
it will simply turn the default value that you're passing here.
So in that way,
you don't need to check whether that exists or not.
If it exists or not,
if it exists,
you know,
all these sort of things you don't need to do.
So yeah.
Remember this,
this method is going to be extremely useful.
Cool.
So the homework would be to obviously read about the hash maps a bit.
Go,
go through the C++.
If you're interested in C++,
go and read about an order map.
## [77:00]
If you're interested to continue it in Java,
you can go and read the Java docs.
Watch a couple of my videos,
which I just sent.
Go and read the internal implementation of the hash map,
which I also sent a video.
I don't want you to give any questions as of now,
because we just solved one question
and we're actually going to start solving interview problems
in the next class based on hash maps and assets.
But before that,
make sure you're very conversant with the hash maps and assets,
the time complexities and everything.
So in the next class,
when I actually start solving questions from hash maps and assets,
you are not facing any issues.
And at least from the syntax perspective,
from the time complexity perspective,
the basic things that we just covered during the class
are extremely clear.
In the next class,
we are going to cover problems,
## [77:30]
actual interview problems,
asking interviews,
covering hash maps and assets,
and then also I'm going to give you a lot of homework.
So probably next two classes,
I'm going to deal with hash maps and assets,
actual problems,
actual interview based problems,
medium based problems,
hard based problems.
We'll see if that time permits.
And then again,
we will come back to two pointers from the third class.
And because the reason I delayed was,
there were a couple of important two pointers questions
which needed the concept of hash maps.
So yeah.
So next couple of classes would be,
because hash map is an important concept,
which also covers another programming pattern called the sliding window approach.
So sometimes the sliding window approach,
you also need hash maps.
So that's why it's very important that you understand.
Today's class is going to be extremely important.
## [78:00]
If you haven't understood anything,
please go and rewatch the lectures,
practice hash maps,
read about hash maps as much as you can,
solve basic problems based on hash maps.
So one is like counting frequency.
One homework which I would give you is,
try to think about this,
find the maximum occurring character in a string.
Use hash map to solve this problem.
Also,
don't use hash map to solve this problem.
Come up with both the approaches.
We will discuss this in the next class.
Okay.
This is the homework.
Find the max occurring character in a string.
We solve this in an array.
Use hash map and don't use hash map.
And yeah.
So let's take a last quick poll
## [78:30]
before ending this class.
Are you comfortable with what I thought?
Are things clear?
Yeah.
Get element gets you the value of that particular key.
So we are maintaining a table live elements as frequency.
So it gives you the frequency of the element.
Ishika,
we will check that.
File matrix tree.
We'll check the homework problems later on.
I mean,
if I start solving all the homework problems,
then the class won't progress.
So don't worry.
## [79:00]
We'll get there.
Some,
some,
some,
some class we'll just use to solve the backlog problems.
But anyway,
nowadays you have resources,
right?
You can just go straight to the editorials and stuff.
You also have to come to a point where I have taught you to a certain level.
You are able to understand the solutions on your own by reading to editorials and YouTube
videos.
Yes.
Yes.
And then the right path.
Once you are done with this V6,
things would get more interesting.
You're already past that phase.
Almost past that phase.
Uh,
we'll probably need to cover oops one day.
So that.
Yeah.
## [79:30]
Oops.
I need to cover oops and intense these things.
And,
uh,
yeah,
I think then within the next couple of classes we will come.
Okay.
Also one thing probably this Wednesday,
I might not be available because I'm traveling back to my hometown.
So probably I will let you know,
but most probably the class next,
this class or this week would be on Friday,
same time nine to 11,
but I would let you know.
Okay.
Cause probably on Wednesday,
I will be traveling back.
I will be able to take the class,
but I will let you know by tomorrow,
tomorrow evening.
And never get known as well.
Cool.
Any further questions or we can end it here.
Yeah.
Good night.
Good night.
Bye.
Take care.
Bye.
## [80:00]
Bye.
Bye.
