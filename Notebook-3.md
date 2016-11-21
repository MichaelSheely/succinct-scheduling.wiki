# Design notebook entry

Good feedback from 11/14 studio:
 * Checking days, too many keypresses
 * Partially overlapping times
 * Busy for an entire day shorthand
 * Space tolerance / sensitivity

## Last week's critique

Last week's critique was by Julien and focused primarily on improving the usability
of my DSL. This focus had two components, in changing both how a program is written
and the error reporting for an incorrect program.

The advice for how to write a program was along the lines of succinctness, holding
me true to my proposed project name.  I had also requested resources about error
reporting in general when using parser combinators.  It does indeed seem to be a
difficult problem, since (unlike recursive descent parsers) they are assembled
into one parser before running on input, making it hard to tell exactly which
parser failed.  Julien linked to several articles which attempt to tackle this
problem in general, and I will see what I can do to apply these solutions to my
rust implementation.

In terms of the ease of use, I think I will continue iterating on my design with
the suggestions in mind, aiming to make more of the repetitive elements optional
so that users may use them initially to get comfortable with the language structure,
but omit them once they are comfortable.  This includes parenthesis and certain commas.

## Description

I worked a bit more on polishing up the parser so that it is able to parse multiple copies
of everything (that is, multiple entries in such a way that each entry can contain multiple
time slots that are good and bad).  I have continued to delay the implementation of a
graduated "badness" rating for days, so everything is still currently binary free or not.

I have managed to integrate rust's file I/O with the program's structure so that I can now
read a schedule from a file in addition to the read-eval-print-loop that I was working with
before for testing.  I also worked on a bit more infrastructure for the algorithm which finds
an optimal schedule, choosing a data structure (a map from days to a vector of times for that
day) and preparing for the final deployment of the language. I also found an article of my own
which deals with [error management in nom.](https://github.com/Geal/nom/blob/master/doc/error_management.md)

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

I think the most pressing decision is currently how to integrate the "planner"
into the DSL. Currently, I'm just about done with the section in which
users describe their availability, what remains is how the leader will describe
the domain of potential times, during which the meeting(s) could feasibly take
place.  I also need to implement the algorithm for finding the best time(s)
to meet given the inputs and the overall constraints.

**What questions do you have for your critique partners? How can they best help
you?**

I am curious if there seems like an obviously better algorithm than what I'm planning
for my first attempt to reconcile schedules: brute force iterate over each time slot
in the accepted range, and keep track of those for which the greatest number of potential
participants are free, then return the time slots during which the most participants are
free.

I'm also curious if you agree with my general premise that the best way to get around the
issue of redundant code that the user needs to write without sacrificing the learning phase
is to make certain "filler" elements optional, so that the user can use them as scaffolding 
as they are learning, but can leave them out once they gain experience.

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

8 - 10 hours.