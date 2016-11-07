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

This does, of course beg the question, what exactly **is** optimal, see the questions below.

## Questions

**What is the most pressing issue for your project? What design decision do you need to make, what implementation issue are you trying to solve, or how are you evaluating your design and implementation?**

One of the most pressing concerns for my project right now is that I need to make sure 
I understand exactly what will be happening during the constraint satisfaction section
of the program's run.  I think it is clear that if there are sufficient time slots to
satisfy the number of meeting times requested by the organizer, it should present those
times.

However, in the case of no clear meeting time that everyone can make, it should also
be able to provide a reasonable meeting time, one definition of optimality would be to minimize
the badness of meeting times over all individuals, however this does not account for the "spoiler
effect" in which someone overstates the badness of all of their times.  So perhaps we should
optimize to minimize badness for the individuals with a lower total "badness".  This may be 
spending too much time considering the best way to do constraint satisfaction though, so I may
just cut this consideration in favor of more complete implementation of the desired syntax.

**What questions do you have for your critique partners? How can they best help
you?**

I am hoping they can determine if I have any areas that seem vague or not fully sketched out in
terms of actual implementation.  One of the ones I am thinking of is how to best represent
conditional freedom.  Is there a way to fit this into the matrix themed internal representation?
I haven't been able to figure it out so far, but I think if I can use references to other times,
it will be doable.

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

This week was a bit light, I probably only spent 4 - 6 hours working on the project this week.