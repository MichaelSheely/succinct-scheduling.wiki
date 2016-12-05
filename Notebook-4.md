# Design notebook entry

## Last week's critique

Sam critiqued my work during the previous week of DSLs.  I absolutely agree with the point about printing out the user's schedule rather than simply printing out the items that I am adding to my data structure.  I worked on some improvements to my data structure (including changing my a rust `BTreeMap` to a simple `Vec` data structure) and worked on storing the values.  I finished formalizing my pseudo code for the schedule intersection operation.

I appreciated the feedback on my decision to attempt to brute force the solution.  I think the runtime will be fine, since it is a linear time algorithm with a modest constant.  I am essentially performing the intersection of schedules greedily, one at a time, so the iteration through the vector at the end involves nothing more than a boolean check.

If, somehow (due perhaps to my supporting minute level granularity for scheduling) I hit a performance bottleneck -- I find this unlikely, for the record -- the problem is still embarrassingly parallel, we could simply split up the vector and have one thread take each chunk, and aggregate the results.

One of the great points that Sam brought up that I will definitely be incorporating into my language is the idea of matched parenthesis.  As I transitioned from requiring parenthesis no having them be optional, Sam noted that making them both optional would mean that the user could use one parenthesis and not the other, but the expression would still be accepted.

## Description

I wrote a test suite of unit tests for different components of my project and figured out the rust module system as it relates to testing.

I also worked on adding a new component to the language, in that the user can write `except` and specify a date at which they are not free.  Since my algorithm is not very sophisticated right now, I have chosen to ignore this data that the user may provide, but the idea is to provide a more full feature set so that the user might be able to express themselves more fully.

I worked on the "leader" script, which the organizer can run to establish the reasonable times for meetings.  It turned out there was much less to go into it than anticipated, at least at this point, so it's essentially done unless I decide to add the capability to describe more than just the plausible meeting hours.

I also fixed the issue of matching parentheses, so now both `free(1pm - 3pm)` and `free 1pm - 3pm` are valid, but `free(1pm - 3pm` is not.

I spent the classtime and a little time outside of class working on designing a logo for my DSL.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

The most pressing issue for me is to fix the bug in my vector assignment code
and make sure the executable I generate is portable enough to be run on different
platforms, since I don't want to make my users download rust!

**What questions do you have for your critique partners? How can they best help
you?**

The only question that I think would really be appropriate for critique partners
(rather than rust experts and some debugging help) would be if it seems okay to
only have users input their schedules through the text file rather than also being
able to provide a google calendar.  I had originally hoped to do both, but due to time
it was one of the features that I thought I would cut.  Does this make the DSL completely
undesirable, or still usable?

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

I didn't really keep track of hours well over the last too weeks since the inclusion
of Thanksgiving break has made things more interesting.  Since my last Notebook I've spent
at least 7 hours, but probably not more than 12 working on coding up my DSL.
