# Week 3.1 - Web Development | Map, Filter and Arrow functions ( Offline Video - Cohort 2 )

## [00:00]
Alright, let's understand a few extra concepts: map, filter and arrow functions.
Map and filter are sort of helper functions when it comes to arrays and arrow functions
are just another way to write functions like this.
Maybe let's start with the easy one which is arrow functions.
Until now, we have written functions like this: function AB return A+B and then I can
call constAnswer = sum12 console.logAnswer.
## [00:30]
This works, this is totally fine.
You can always write functions like this but a lot of times functions are written like this.
Now look at the syntax and how it changed from this to this: const sum = a function with these
arguments arrow and then curly braces.
Both are almost exactly the same.
They are not exactly the same.
They are the same in this context but eventually when you will write functions, whenever you're
passing things as callbacks, then the meaning can change from time to time.
Not worried about that yet.
## [01:00]
Right now, anytime you see this, don't get overwhelmed.
Anytime you see something like this, it is just another way to write functions.
You could totally write this as well.
Cool.
That's the first thing I wanted to cover.
I have functions.
Is there a real difference in this and this?
Yes.
There is a difference, specifically.
There is a difference how this gets binded in this and this.
Well, this gets binded in this and this.
But what is this?
We will get to eventually.
Don't worry about the real difference between them.
But do worry about the syntax so you understand how this is different from this structurally.
Cool.
## [01:30]
That's one.
Map and filter.
Let's get to the difficult ones now.
Here you go.
Let's say I give you a problem statement.
Always good to learn things by problem statement.
The problem statement is:
Given an array, give me back a new array in which every value is multiplied by 2.
Cool.
Which means if the input is 1, 2, 3, 4, 5, what is the output?
It is 2, 4, 6, 8, 10.
How do you convert this input to this output is the question.
## [02:00]
There are dumb ways of doing it.
There are normal ways of doing it.
I wouldn't call them dumb.
So this is where the standard solution that you think for this problem is the right solution.
Which is:
You can, you know, be like const input equal to 1, 2, 3, 4, 5.
And then from here onwards you start solving your problem.
You can be like const new array equal to empty array.
And then iterate over the initial array.
And be like new array dot push initial array of i into 2.
This totally works.
If I now log new array.
## [02:30]
Try to code this yourself as well.
Assuming you don't know what map is, what filter is.
How can you convert or what's called transform this input array to this output array.
Multiply every value by 2.
Cool.
If I change the problem checkpoint.
Can I multiply every value by 3?
Hopefully that's straightforward as well.
3, 6, 9, 12, 15.
So this is one way of solving this problem.
But the javascript heads not.
Can I name it?
This is very ugly.
So let's make it slightly cleaner.
Debatable if it is cleaner or not.
But here is another way to solve the same problem.
You know that the input is 1, 2, 3, 4, 5.
And you need to transform it into 2, 4, 6, 8, 10.
## [03:00]
We know one thing about javascript.
In javascript a function can actually take another function as input.
And then you can actually call this function.
This was a.
I can actually call a here.
So a function can take another function as input in javascript.
What if this transformation that we want, I define in a function.
I say, okay, by your function, give me an input i, which is a number.
## [03:30]
And I return back to you i into 2.
The transformation that we need to do, I wrote inside a function.
Let me call this function f or whatever.
You can call this function whatever you want.
I'm calling it f.
I defined a function.
I said, I take an input number and I return that number into 2.
Now that I have this, wouldn't it be nice if there was a function called,
map, let's say there was a global function, which took number 1, this array as an input.
Number 2, this function as an input f.
And the output that it gave me was this array right here.
Wouldn't that be nice, okay?
I can create an output array with the initial input and a transformation function.
## [04:00]
And then some other function, some global function called map, will worry about
how do I take each one of these values?
How do I put them in the transformation function?
And how do I create a new array from it?
That is what the map function lets you do.
The syntax you will see very soon.
But what is the goal?
The goal is given an initial array input.
1, 2, 3, 4, 5.
Given a transformation function f, which in our case is function, take a value as input,
return input.
Given these two things.
## [04:30]
Can we create this third function, which is just add f passed into a global function.
We don't have to create this.
This is provided to us.
We just have to give it two inputs.
The array and the transformation function.
And it gives us the final output, which is 2, 4, 6, 8, 10.
That is what maps you.
Rather than doing all these things that we have done here, I can simply be like via const,
let's just say other solution.
Let me just comment this whole solution out.
Another solution is function transform i, return i into 2.
## [05:00]
Just define a function.
I can call this function normally.
Transform to const answer equal to this.
If I log answer, what will I see?
I will see 4 on the screen.
So this is just a normal function.
Thankfully JavaScript said, if you have a transformation function and you have initial input,
give me both of them, I will transform each one of these values and give you the new output.
So now if I call map with add, transform, would be nice if this gave me the output of, you know, 2, 4, 6, 8, n.
This is not the right syntax.
## [05:30]
Would it be nice if this was the function?
But the function looks slightly different.
Map exists as a function on the array class.
So I can actually do something like this.
By the way, this should have been input, but you get the idea.
I can do something like this.
Input dot map transformation function.
And that's all.
const answer equal to this.
Console dot log answer.
And now if you look at the output, it says 2, 4, 6, 8, 10.
Which means in just one line of code, effectively four lines of code.
But assuming transform is a sandbox, which you cannot understand.
Okay, four lines of code.
In one, two, three, four, four lines of code.
## [06:00]
I was able to do the same thing that here took me, well, four lines of code.
But hopefully you get the answer.
This is slightly cleaner.
Now it's debatable what is more cleaner and what is not, but this is used.
Whenever you're being told to transform arrays, you use map.
And if you look at the syntax, what does it do?
Feel free to ignore this, feel free to ignore this.
Let's look at just this much.
It says, here input array is this.
Input array dot map dot map.
Convert every value, transform every value through this transformation function and give me the output.
So one will go through this transformation function and be put as the first element here.
Then two will go through this transformation function and be put as the second value here.
So on and so forth.
## [06:30]
One by one, all of these values will get transformed.
And by the end of it, you have the answer array that looks like this.
That is one.
One by one.
The other clear syntax to usually write this is.
You actually don't define your function separately.
You just put it here.
Okay.
Const answer equal to input dot map.
And then you just give the function here.
Okay.
This is my transformation function.
Please transform every value by passing it through this transformation function.
Every value individually goes into this.
How it happens is the implementation of map function.
You can actually write this yourself.
Take this as an assignment.
Create a map function that takes two inputs.
An array and a transformation callback or call it function.
## [07:00]
And transforms the array into a new one using the transformation function.
Cool.
Please do take this as an assignment.
You do it yourself.
But you don't have to.
Thankfully JavaScript just gives it to us.
We use it as a black box.
Yeah.
Input dot map transformation function gives me a transformed array output.
Cool.
That is one.
The second thing we need to discuss is filtering.
Let's again start with the problem.
What if I tell you.
Give me.
## [07:30]
Given an input array.
Give me back all the.
Even values from it.
So if the input is.
1, 2, 3, 4, 5.
The output should be.
2 and 4.
Cool.
What's the ugly way of doing it?
The ugly way is.
Const new are equal to empty array.
And then I just iterate over the array.
Add dot length.
I plus plus.
And then I'll be like.
If.
Air of i mod.
2 equal to 0.
Return.
Not return.
New air dot push.
Air of i.
## [08:00]
And if I now log.
New air.
I will urge you to do this yourself.
I see 2 and 4.
Again.
Forget about this.
Forget this exists.
Try to code it yourself.
Given this function.
You don't have to worry about filter and what it is.
Given this function.
How would you solve it?
Given this problem statement.
How would you, given an array.
Create a new array.
That only has even values from this.
This is one way of doing it.
There are multiple ways of doing it.
But what way are we learning?
We are learning.
The filter function.
The data provides you.
Let's see.
How that works.
What is the input?
One.
Two.
Three.
Four.
Five.
## [08:30]
What is the question?
Question is.
Only even values should stay.
Can I say.
I am going to create a function.
Call it.
Filtering.
Logic.
Which will take.
All of these as input.
One by one.
And it will return.
Either to.
Two.
Or two.
One by one.
And it will return.
Either two.
Or two.
Or false.
Based on.
What the input is.
So.
If.
Your filtering logic.
Wants to include something in the final array.
If.
N.
Modulo two.
## [09:00]
Equal to zero.
What does this mean?
If this is an even number.
Then return.
True.
Else.
Return.
False.
Wouldn't this be nice?
If I could create a filtering logic function.
That takes N as an input.
And returns.
True.
Or false.
Based on whether N is even.
I have created this function.
I have the input array.
Wouldn't it be nice?
If I can simply.
Call a function.
This is the input array.
This is the filtering function.
Please give me the final output.
Which has the.
Filtered values.
So the input was.
1, 2, 3, 4, 5.
The output would be.
## [09:30]
2 and 4.
Because.
This filtering logic.
Would tell.
Return true.
If it is an even value.
Return false return.
Odd value.
Might feel counterintuitive.
Why are we doing this?
Doesn't sound like.
This looks so much simpler to understand.
I agree.
But.
Especially in react.
You can always get by without it.
But.
This makes the syntax slightly cleaner.
So.
Would urge you to get comfortable with the syntax.
And.
Let's.
Do that.
For filtering now.
So.
First.
Let's.
Write a filtering logic function.
Or filtering logic.
You can call it whatever you want.
Let me call it filtering logic.
## [10:00]
What will it do?
Else.
Return false.
And then finally.
Const.
Answer equal to.
Filter logic.
Input array.
No.
Sorry.
That's not it.
Const answer equal to.
Air dot filter filtering logic.
Again.
There is no global filter function.
That was just.
A thing I was showing you.
Wouldn't it be nice.
If there is a global filter function.
But.
Global filter function.
Or.
Air dot filter.
Doesn't matter.
Either way.
There is a function that exists.
That.
Given an input array.
Some logic to filter out values.
## [10:30]
True or false.
Gives you the final filtered array.
If I now log.
Answer here.
And if I run this.
You will see the screen says.
2 comma 4.
So.
Just these.
Not two lines of code.
Of course.
There is more lines of code here.
But this is conventionally considered.
The more clean syntax to do this.
Versus.
You know.
Creating a new array like we did before.
And.
As I said.
Most of the times.
You will not be writing this outside.
You will pass the call back in like this.
And make it.
An anonymous function.
This is actually the right way to do filtering.
But again.
The problem statement is.
You know.
Given the input is.
## [11:00]
A lot of users.
A lot of genders.
A lot of users.
So.
Harkirath.
Animo Raman.
Animo.
Rat.
Brash.
Return me all the users.
Whose name starts with H.
Then your filtering logic would be like.
If N.
Starts with.
H.
Then return true.
Else.
Return false.
Now if I look at the output.
It gives me back Harkirath.
Given this input.
Harkirath what it starts with.
So.
Harkirath.
Starts with.
H.
Returns true.
No.
I haven't logged it.
But if I logged it.
## [11:30]
It will return me.
So it's just another helper function that.
Is present on the string class.
That starts with.
And.
If I look at the logic here.
Basically the thing to know is.
Here is.
It will be.
Anything.
It's what the.
Individual values of the array are.
If the individual values of the array are strings.
Then whenever this function is called.
To check.
Should this be filtered.
Should this be filtered.
Should this be filtered.
The input here will be a string.
And.
If the input array had numbers.
Then of course.
The filtering logic here will check.
Whether or not these are numbers.
Cool.
And then you can do like.
Number logic in there.
Cool.
So what have we learnt?
## [12:00]
We learnt three things.
Filter.
Map.
And.
Arrow functions.
Maybe another thing.
If you want to merge them all together.
Is something like this.
Okay.
Just syntactical difference for now.
No other difference at least.
Until this point.
Either write it like this.
Or write it like this.
Cool.
Filter we understand.
Map we understand.
And.
Arrow functions we understand.
Great starting point.
There are more such functions.
These are the important ones.
There's one called.
So as you can see.
There's so many shows.
Reduce.
For each.
Spread.
Not needed.
For the longest time if at all.
## [12:30]
Map is very necessary.
Filter also you can ignore.
Map.
Make sure you're comfortable with the syntax of map.
Understand how it works.
If you want to take the assignment.
Feel free to do it.
With that.
I think we've done for today.
And also.
AI gave me the answer.
So yeah.
This looks right.
But you should code it yourself.
I'm not using AI.
Let's end it.
I'll see you guys soon.
You.
Bye.
Bye.
Bye.
Bye.
Bye.
Bye.
Bye.
Bye.
