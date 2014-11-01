#Rancor
##Functional Specification
By the _Rancor Team_

#Overview
__Rancor__ is a ranked choice service that allows people to coordinate basic voting to based on ranked choice voting.

__This spec tries to keep up with the project, but will never be complete.__ All of this information will need to be revised several times over the lifetime of the project, and will evolve as needed. The graphics and layout are merely guidelines and might not match the final product.

This spec will not go into technical detail. That will be covered in another documents. It simply discusses the way the end user is meant to experience and interact with rancor.

#Scenarios
These are a few of the stories of how we imagine some people would use rancor.

##Scenario 1: Lunch run with Melissa, Bob, Junior, and Gilda
Melissa is in charge of coordinating lunch for her office. She has other responsibilities, but those aren't as fun as lunch runs. But since the people in her department can turn decisions into lengthy gripe sessions she needs a workaround. Junior suggests rancor since he saw it when he was futzing around on the internet. Melissa goes to rancor, and starts by entering in the restaurant choices she was thinking of. Once she's keyed those in she adds the email addresses of the people who she is inviting. She doesn't think she wants to create a log-in, which is okay, because since she just has a due date she can just access the results once they're closed. Once the form is completed she hits create poll and the invites automagically go out to all the people she wants to vote.

Bob, Junior, and Gilda all receive the emails from rancor letting them know that Melissa has invited them to a poll on what to get for lunch. They select where they want to go based on order of preference by typing in the number from one for their primary choice all the way down through the full list. (_Note: this might change based on what we're able to implement (dragging and dropping or other methods_). Once they've selected their choices they hit submit. From there they are able to see their selections sorted by rank so that they can confirm this is what they want. Once they confirm they are shown what the results are so far.

Finally once the poll is closed Melissa and her department get confirmation emails showing them what the results were. Everyone gets a basic summary showing what the top choice was. But Melissa since she is the organizer also gets a more detailed result showing what the votes were for every user so if their are any complaints saying that she just picked and this was all a scam she has the numbers to back it up.

##Scenario 2: Programming language selection with the Foo Project
Project Foo has an idea for a possibly interesting web application. But since the team comes from a variety of backgrounds and programming language familiarities they have a hard time deciding how to implement it all. So one of them who has used Rancor in the past decides to go to their account and create a new poll. They fill in all of the various options for the new poll but they set it to limit to the top two choices since they don't want everyone to plow in every possible language like PERL or PHP.

The organizer doesn't set the poll to close by time since they don't have a fixed deadline. But this is okay since the have an account that they can get back in and manually close the poll once everyone has sent in their decisions on it.

#Non Goals
- Authentication of any kind, this may be a bit much to implement, may have to use token method for now.
- Automatic allocation based on voting (group project assignment). It might be a bit too involved to have voters assigned to a ranked vote based on maximum users allowed per group. This might be a bit involved with the algorithm when you limit it to top two, and have to assign them into the groups based on a member cap.
- Facebook oauth, since none of us have familiarity this may be a bit too much to implement.

#Rancor flowchart
#Screen by screen specification
