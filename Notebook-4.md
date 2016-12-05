# Design notebook entry

## Last week's critique

This looks like it's coming along really well and it's great to be able to watch a program run! As we talked about in class, it might be better to have the output from loading the file be the user's week chronologically instead just having the program print out when lines from the file are being loaded in to the data structure. This will probably come as you start working more with your data structure for the schedules.

In terms of the algorithm you mentioned, we talked about the benefits and drawbacks with regards to using your algorithm or an algorithm that merges schedules together. We seemed to think that your algorithm would work best because, even though it would have to go through every single possible time, the typical use-case of this language would be looking at one or two weeks, where looking through every single hour block is not unreasonable. With that, it might be important or interesting to think about how fine-grained you want the meeting times to be. In the notebook, you mentioned that you want to allow for greater granularity. When you allow for this granularity, would the meeting times also have this specific granularity? Would it make sense to schedule a meeting for 1:05 pm - 2:05 pm or is that too specific? If you allow for more specificity, I think you might want to consider merging user's schedules instead of looking at every possible free time because looking every 5 minutes for a potential start time may be overkill depending on how long each query takes. This will be design decision of whether you think having a meeting at 1:05 pm would be a reasonable suggestion as well as how long the querying actually takes.

In terms of the "filler" elements, I definitely agree that it's good to have them as optional to help the learning curve of your language. One question is whether users must be consistent about using filler elements or not. Specifically, if a user uses a left parentheses, would it be required that they also use a right parentheses? If a user used on comma, would they be expected to always use commas on that line? It feels like both of these would probably result from typos, so maybe they shouldn't be errors (which is how it seems like it is in your design right now).

**TODO:** Fill in this part with a summary and reflection on the critque you
received for last week's work. Answer questions such as:  How, specifically, did
the feedback help improve the project? Did the feedback point out or offer
something you hadn't considered? Did it help you make a design decision? Was it 
helpful in addressing the most pressing issues in your project? How will you
incorporate the feedback into your work? Will you change something about the 
design, implementation, or evaluation as a result?

Sam critiqued my work during the previous week of DSLs.  I absolutely agree with the point about printing out the user's schedule rather than simply printing out the items that I am adding to my data structure.  I worked on some improvements to my data structure (including changing my a rust `BTreeMap` to a simple `Vec` data structure) and worked on storing the values.  I finished formalizing my pseudo code for the schedule intersection operation.

I appreciated the feedback on my decision to attempt to brute force the solution.  I think the runtime will be fine, since it is a linear time algorithm with a modest constant.  I am essentially performing the intersection of schedules greedily, one at a time, so the iteration through the vector at the end involves nothing more than a boolean check.

If, somehow (due perhaps to my supporting minute level granularity for scheduling) I hit a performance bottleneck -- I find this unlikely, for the record -- the problem is still embarrassingly parallel, we could simply split up the vector and have one thread take each chunk, and aggregate the results.

## Description

**TODO:** Fill in this part with information about your work this week:
important design decisions, changes to previous decisions, open questions,
exciting milestones, preliminary results, etc. Feel free to include images
(e.g., a sketch of the design or a screenshot of a running program), links to
code, and any other resources that you think will help clearly convey your
design process.

I wrote a test suite of unit tests for different components of my project and figured out the rust module system as it relates to testing.

I also worked on adding a new component to the language, in that the user can write `except` and specify a date at which they are not free.  Since my algorithm is not very sophisticated right now, I have chosen to ignore this data that the user may provide, but the idea is to provide a more full feature set so that the user might be able to express themselves more fully.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

**What questions do you have for your critique partners? How can they best help
you?**

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
