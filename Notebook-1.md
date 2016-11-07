# Design notebook entry

## Last week's critique

I worked a bit on getting both Prolog and Rust up and running so I could do some 
preliminary work for testing the IR and parsing respectively.

I found the critique very useful, since it is tempting to change the design according
to the whims of feedback, but it is good to be reminded that my somewhat simple
design of `day` `:` `freedoms` is clear and concise and would be a shame to lose.
Thus I think I have scaled back the extent to which my user testing will affect
my redesign, setting it primarily as a place to expose glaring flaws in my design
or to find usability issues, rather than a place to perfect the existing design.

## Description

It was also helpful to hear that I had not clearly described the two steps of
what happens when a program runs.  There are two modes in which the input of
users can be interpreted.  The input can be provided in a purely data-interpretation
context, in which it is simply the part of the implementation to parse
the input of the user into a schedule of availabilities. This could allow them
to share their schedule, or to simply verify that the program is parsing the
correct results from their input file.  The second thing which happens when a
program runs is that it can be used to aggregate the schedules from multiple individuals
and solve the constraint satisfaction problem to find an optimal time for the meeting.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

**What questions do you have for your critique partners? How can they best help
you?**

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
