# Language design and implementation overview

## Language design

Give a high-level overview of your language. Be sure to answer the following questions and note any changes from your original design:

The user will input their program by typing into a text file.  In particular, they will type in a structured format, with blocks representing each day from the beginning to the end of the range of interest.

The essential computational model is one combining data interpretation with constraint satisfaction, since a user of the language will be entering text which represents the data of how free they are for each time slot.  Once there are multiple users of the language whose input is provided simultaneously, when a program runs, the constraint satisfaction problem is applied to the interpreted data.

The essential data structure will be a matrix which holds times in one dimension, individuals in another dimension, and a spectrum data point representing how good or bad that particular time is for that particular individual.

There are no control flow structures, the user is simply expressing how free they are.  While there is no **control flow** exactly, there are elements of the language that represent conditionals.  That is conditional freedom.  The most important of these (as a design decision, since I myself have so often needed this option) is the `free_subset_of(range, duration)` which says that the user if free for a certain `duration` within the given `range` of times, but not for the entire `range` at once.  There may be more complicated conditionals which are more stretch goals, such as `busy_iff_free(times)` which could link times together in more complicated chains.  I do not have these as essential, since I fear they could induce unnecessary complexity.

The input to the DSL will be a text file formatted by the days and times of interest.  The output (for now) will be a simple ascii art of when the user if free (for confirmation that data was input correctly) if there is only one schedule as input.  If multiple schedules are input, the output will be a schedule that optimally satisfies the constraints of all the users -- maximizing the number of individuals who can be present and minimizing the badness for them.

If there are parse errors, we will try to return helpful errors to the users.  I aim to provide accurate line numbers to where the parsing failed, but this may be dependent upon the parsing library used and its error reporting facilities.

Yes, as mentioned before, the apps WhenIsGood and When2Meet are both DSLs in this area, but they have less expressiveness (availability is binary, and no conditional availability) and do not include constraint satisfaction in their running.

## Example computations

Three different individuals fill out a text file which lists for each day from December 5 until February 20, using patterns to fill out their preferences / availability for this window.

The individuals each run the text file through their own program, verifying that the language was interpreted correctly.  If it all looks good, the individuals can all email their text files to the organizer, who will invoke the program once more, but now will all the text files at once.  When the program runs this time, it will determine each individuals' availability and solve the constraint satisfaction problem.  In the event of a non-perfect match it will provide a "best guess" solution and several heuristics as well as the full matrix of availability spectra.

## Language implementation

So far, the design decisions I have made are:
 * The language will be an external DSL because I want to have a lot of freedom for the user's syntax.
 * I am pretty sure I'm going with Rust, but I'm keeping Scala in my back pocket for emergency rescue.
 * I am still pretty happy with my original syntax design, since I think it is pretty clear and did not think of any improvements for it.
 * I have experimented with nom, a macro parsing library for Rust.  It will parse (from the input text stream) a sequence of availability structures, in which each availability struct is associated with a person and encapsulates the data about how free that person is and any conditional relations.
