# Getting started
##Installing and Setting up Ruby Version Manager
If you are missing some of the dependencies, follow the suggestions given by the OS.

1. Update installed software.

        $ sudo apt-get update

2. Install Ruby Version Manager(RVM).

        $ \curl -sSL https://get.rvm.io | bash -s stable

3. Put the following line in the terminal.

        $ source ~/.rvm/scripts/rvm

4. Install and set what version of Ruby to use.

        $ rvm install 2.0.0
        $ rvm use 2.0.0

##Building
 Enter the following in the terminal.

        $ bundle install

##Running
Enter the following in the terminal.

        $ rackup

You will see something like this.

        OUTPUT: INFO  WEBrick::HTTPServer#start: pid=4333 port=9292

Open a browser and enter the following. The 9292 is from port=9292.

        localhost:9292