Critique by: Julien Chien

I thought the demo was really cool and gave us a great option on trying out your DSL. That said, I wonder if you have any thoughts about the DSL's verbosity? I feel like if I had to write this down often, it would not be super "fun" to use as I have to list every day. I think my usage pattern would devolve into just listing free time for all weekdays, i.e. "weekdays: free(7pm-10)" and stop there. Have you thought of that? I realize this tool is good for year-long planning for weekly meetings, so the upfront "cost" is doable. 

How do you encourage the majority of the users to put in that effort to list everyday? Although thinking about it, I did do that for my interviews, so it is probably do able. Maybe you can distribute a template? List all weekdays "Monday... Tuesday...", then list the "Weekdays" or something so all the user needs to do is fill in "busy()" and "free()" - just a thought!

Parsing error feedback: I am not personally user knowledgeable. Just doing some cursory research, [this post](http://stackoverflow.com/questions/4418975/returning-meaningful-error-messages-from-a-parser-written-with-scala-parser-comb) seems to suggest adding some kind of tracking to the last position at which the parser failed. [This post] (https://www.scheidecker.net/2012/12/03/parser-combinators/) also has a section on reporting errors. I hope these two things can be of help!

Internal data structure-wise, I don't have too many suggestions. You mentioned maybe using a map, how would a map be used? I'm thinking about the information you want to present and it seems like a map isn't the best to show intersection of data. Maybe you can use a map to store info about weekdays, so you can just query "Monday" and pull all the free/busy info for Monday and go from there. However, that still seems like a very under-powered map. Perhaps you can talk to Prof Ben?  

