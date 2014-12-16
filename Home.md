<img src="https://raw.githubusercontent.com/marckunze/rancor/master/public/images/logo_cbg_100x100.png?token=AJCL9EOpTQswQiR_FsoQlXwhuB6DH10Fks5UkMxCwA%3D%3D">

# rancor
The Ranked Choice voting tool. Because sometimes you need the computer to help make these kinds of decisions for you.

A project for City College of San Francisco (CCSF) CS 177 (Software Engineering).

## Full Documentation
See the [Wiki](https://github.com/marckunze/rancor/wiki) for the functional spec, and other information.

## User Documentation
### Getting Started

**Registering for an Account**

At www.rancor.com click the Register button in the upper-left corner. Enter your preferred username, email address, and password. If either the username or email address is already in use, you will receive an error. Please change the required field and try again.

**Logging In**

In the top bar, enter your username or email address and password in the indicated text boxes and press sign in. This will take you to your home page, which displays polls you have created (**My Polls**) and polls which you have been invited to vote on (**Polls Invited To**).

### Using Rancor

**Creating A New Poll**
While logged in, click the button labeled New Poll in the top menu bar. You will see the following options:
* **Poll Question** - The question that you are asking with your poll - _Where should we get dinner tonight? - What kind of dog do you like best?_
* **Poll Description** - A description of the poll to provide more information to your pollees - _It’s time for the annual holiday party! We will be meeting at the winning restaurant at 6:00 p.m. on Friday! - I am getting a new puppy and looking for suggestions, thanks everyone!_
* **Poll Closing Date/Time** - The point at which the poll will no longer accept new votes. You also have the option to close a poll early from your Home page (see below).
* **Options** - Enter the “candidates” for your poll. To add more options, press the plus sign (+) above **# of Options**.
* **Participants** - Enter the email addresses of anyone who you want to vote in the poll. Rancor will send an invitation to that user, and they will be prompted to sign up for an account if they don’t already have one.

When you’ve filled out all the fields, click on **Create** and your new poll will be posted!

**Home Screen**

Your account home page shows the polls that you have created and been invited to, and provides several options for working with your polls. 

This page shows the polls that you have created, and provides links to the **Results** page, the **Voting** page and to a pop-up box showing the poll description. It also displays the status of the poll - either _Poll is Closed_, or the closing time for the poll. If you are the owner of the poll, there will also be a **Close Poll** button that lets you end the voting early.

## Communication
* Google Group: [ranked-chooser-ccsf-cs177](groups.google.com/forum/#!forum/ranked-chooser-ccsf-cs177)
* Oh, and we've got issues , [GitHub Issues](https://github.com/marckunze/rancor/issues), but who doesn't

## What does it do?
Resolves the restaurant choice dilemma. Create a poll, invite who you need to pick. They vote, you go to figure out lunch without spending all morning on it. Then it solves what bar to go at the end of the day.

## Data definition
Polls and data are structured as below.

![rancor-erd-2014-12-14](https://cloud.githubusercontent.com/assets/1037136/5431373/847cc8f4-83dc-11e4-8022-785042604b7b.png)


## Build & run
To build and run a local copy

```
$ git clone git@github.com:marckunze/rancor.git
$ cd rancor
$ bundle install
$ rackup
```

## Bugs and feedback
* For bugs, questions, feedback, and discussion please use the [GitHub Issues](https://github.com/marckunze/rancor/issues)
