# rancor

## Functional Specification
By the _rancor Team_

# Overview

__rancor__ is a ranked choice service that allows people to coordinate basic voting to based on ranked choice voting.

__This spec tries to keep up with the project, but will never be complete.__ All of this information will need to be revised several times over the lifetime of the project, and will evolve as needed. The graphics and layout are merely guidelines and might not match the final product.

This spec will not go into technical detail. That will be covered in another documents. It simply discusses the way the end user is meant to experience and interact with rancor.

# Scenarios
These are a few of the stories of how we imagine some people would use rancor.

## Scenario 1: Lunch run with Melissa, Bob, Junior, and Gilda
Melissa is in charge of coordinating lunch for her office. She has other responsibilities, but those aren't as fun as lunch runs. But since the people in her department can turn decisions into lengthy gripe sessions she needs a workaround. Junior suggests rancor since he saw it when he was futzing around on the internet. Melissa goes to rancor, and starts by entering in the restaurant choices she was thinking of. Once she's keyed those in she adds the email addresses of the people who she is inviting. She doesn't think she wants to create a log-in, which is okay, because since she just has a due date she can just access the results once they're closed. Once the form is completed she hits create poll and the invites automagically go out to all the people she wants to vote.

Bob, Junior, and Gilda all receive the emails from rancor letting them know that Melissa has invited them to a poll on what to get for lunch. They select where they want to go based on order of preference by typing in the number from one for their primary choice all the way down through the full list. (_Note: this might change based on what we're able to implement (dragging and dropping or other methods_). Once they've selected their choices they hit submit. From there they are able to see their selections sorted by rank so that they can confirm this is what they want. Once they confirm they are shown what the results are so far.

Finally once the poll is closed Melissa and her department get confirmation emails showing them what the results were. Everyone gets a basic summary showing what the top choice was. But Melissa since she is the organizer also gets a more detailed result showing what the votes were for every user so if their are any complaints saying that she just picked and this was all a scam she has the numbers to back it up.

## Scenario 2: Programming language selection with the Foo Project
Project Foo has an idea for a possibly interesting web application. But since the team comes from a variety of backgrounds and programming language familiarities they have a hard time deciding how to implement it all. So one of them who has used rancor in the past decides to go to their account and create a new poll. They fill in all of the various options for the new poll but they set it to limit to the top two choices since they don't want everyone to plow in every possible language like PERL or PHP.

The organizer doesn't set the poll to close by time since they don't have a fixed deadline. But this is okay since the have an account that they can get back in and manually close the poll once everyone has sent in their decisions on it.

# Non Goals
- Automatic allocation based on voting (group project assignment). It might be a bit too involved to have voters assigned to a ranked vote based on maximum users allowed per group. This might be a bit involved with the algorithm when you limit it to top two, and have to assign them into the groups based on a member cap.
- Facebook oauth, since none of us have familiarity this may be a bit too much to implement.
- Countdown timers? This would be on the pages to show how long the users have until the polls close.
- User menu, once a user creates an account they would be shown a list of polls and votes.

# Screen by screen specification
## Home page
This will be a simple page welcoming users and leading them to their two options. _Are you a voter?_ will lead to a voter options page where they can perform the various options allowed them. The _Are you organizing a vote?_ would lead to a page with poll creation links.

__Open Issue__
If we can get accounts working (not just tokens), this page as well as all others should probably include a link in the upper right to just log-in directly and access all of your options that you've participated in.That would include both any votes they have organized as well as any that they have only been a voter(participant) in.

## Organizer poll creation page
This will be what the organizer uses to create a poll. It will first prompt for the [poll criteria and tie breaking method](https://en.wikipedia.org/wiki/Instant-runoff_voting). It will also number of selections possible, and if the user will be able to select either all, a maximum number of votes, or simply a minimum number of votes. Then it will have a list of voting options/candidates that the organizer will enter for what voters choices will be. Below the candidates you will have a list of voter e-mail addresses (or unique user names or user IDs if that is possible). A closing time is required if they are not tied to a user account(to avoid polls that go on forever).

Once the organizer has entered all of the options they will then click a validate button which will perform some basic form and data validation. If the organizer is ok it will display their selections and allow them confirm/cancel, once they are ok with all options, they submit the poll for creation. If the form does not validate they are re-prompted for whatever is missing, and if they cancel they are allowed to modify the selections and hit submit again. 
[id:enwp-IRV]:https://en.wikipedia.org/wiki/Instant-runoff_voting

## Organizer creation page/email
This will be a basic successful creation page(or email) that will show them the confirmation that they have created a poll with name _foo_, set to close at _date-time_, and can be revisited with access key _blahblahblah_.

## Voter invitation page/email
Similar to the organizer creation page, but with an invitation to participate by user named _someuser_ in poll _foo_ with description _bar_, set to close at _date-time_ and can be accessed by _somelink_ or using access key _blahblahblah_.

## Voter(respondent) menu page
This would be the main screen for voters if they aren't accessing via direct links. So if they have been invited to a poll they will click on the link to access it, be prompted for their access key (assuming they aren't logged in) and be taken to the pollon in question. If they've voted it will take them to their personal results page for whichever poll the access key is tied to.

## Voting page
This will be the probably be the page most users encounter on the site. It will allow them to access the polls that have been set up for them by the organizer to vote on. They would have ea list of choices with a text box to allow them to number their choices from one until the length of the list on their preference (This might be displayed in Random order, or alphabetical to avoid bias). If the organizer has set this to cap out the number of choices they make it will limit their choices to a set limit. Once they have entered all of their choices into the poll they will then click a validate link. The validate link will display a confirmation box with the votes they have selected ordered by their rank. This would give them the ability to confirm their selections before finally submitting them. From there, they will be linked to the confirmation/results page.

## Results/status
This will be a pair of pages that are similar, but will show additional options for organizers. These will also be mirrored in emails that will present the same data, but without the need to access the site.

### Results page (voter)
This will be page will show anonymized individual votes. This would be in addition to the same overall results seen by voters (either in progress or final).

### Results page (organizer)
This will be the similar to the voter results screen, but with additional option. It will show the overall results and their individual votes. But it will also show how many voters have invited/voted/not-voted. It will also show the full list of selections by voter so that the organizer can use that data to validate against any voters who may have issues with the final outcome. Additionally this will allow them to close a poll if it has been left open-ended on time. (Not sure if we want to allow them to warn that the polls will be closing in x minutes/hours).

## Registration
A few possible scenarios on registration. Trying to clear things up.

### Vote once, never register
A voter responds to a poll based on an invite, they don't have an account, but they can still click on the link all the same. They submit their vote but don't register which is fine. 

### Vote mutliple times, eventually register
A voter would respond to multiple independent polls. After the third or fourth poll they finally cave and want to see what the hell they've voted on in one place instead of going through old emails. So they create an account which shows them their old polls, which allow them to revisit what they've worked on.

__Technical note__
It would probably be easiest if we tied votes/invites to their email, then on account creation link the account to past actions.

### Voting when already registered (non-goal)
This would be similar to what already happens with poll organizers when they create an account. Since the user has an account they would have a list of all of their created polls and votes they participated in (both open and closed).
