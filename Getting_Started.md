# Getting started
The following is to install and run a local copy or Rancor.  

##Cloning the Repository
1. Install git locally.

1. Set up git including user.name and user.email (See https://help.github.com/articles/set-up-git/).

1. Generate SSH key and add to your github account.(Optional but recommended)  (See https://help.github.com/articles/generating-ssh-keys/)

1. Clone repository:  
    via SSH:

        git clone git@github.com:marckunze/rancor.git

    or via HTTP:

        git clone https://github.com/marckunze/rancor.git

    That should copy the repository to a directory named rancor into your working directory.

1. cd to your rancor/ directory. Do another clone, but with the wiki.  
    via SSH:

        git clone git@github.com:marckunze/rancor.wiki.git

    or via HTTP:

        https://github.com/marckunze/rancor.wiki.git

    You should have a new rancor.wiki/ directory.


##Installing and Setting up Ruby Version Manager
If you are missing some of the dependencies, follow the suggestions given by the OS.

Install Ruby Version Manager(RVM).

    $ \curl -sSL https://get.rvm.io | bash -s stable

Put the following line in the terminal.

    $ source ~/.rvm/scripts/rvm

Install and set what version of Ruby to use.

    $ rvm install 2.0.0
    $ rvm use 2.0.0


##Building
Go to the rancor directory. Enter the following in the terminal.

    $ bundle install

OR

    $ bundle install --without production

A build(without production) should look like this:

    Using rake 10.4.2
    Using addressable 2.3.6
    Using bcrypt 3.1.9
    Using bcrypt-ruby 3.1.5
    Using bond 0.5.1
    Using dm-core 1.2.1
    Using dm-aggregates 1.2.0
    Using dm-constraints 1.2.0
    Using dm-migrations 1.2.0
    Using fastercsv 1.5.5
    Using json 1.8.1
    Using json_pure 1.8.1
    Using multi_json 1.10.1
    Using dm-serializer 1.2.2
    Using dm-timestamps 1.2.0
    Using dm-transactions 1.2.0
    Using stringex 1.5.1
    Using uuidtools 2.1.5
    Using dm-types 1.2.2
    Using dm-validations 1.2.0
    Using data_mapper 1.2.0
    Using data_objects 0.10.14
    Using dm-do-adapter 1.2.0
    Using do_sqlite3 0.10.14
    Using dm-sqlite-adapter 1.2.0
    Using excon 0.41.0
    Using humanize 1.1.0
    Using mime-types 2.4.3
    Using mail 2.6.3
    Using mandrill-api 1.0.53
    Using ordinalize 0.0.3
    Using pony 1.11
    Using rack 1.5.2
    Using rack-protection 1.5.3
    Using rack-test 0.6.2
    Using ripl 0.7.1
    Using ripl-multi_line 0.3.1
    Using ripl-rack 0.2.1
    Using tilt 1.4.1
    Using sinatra 1.4.5
    Using sinatra-flash 0.3.0
    Using sqlite3 1.3.10
    Using tux 0.3.0
    Using warden 1.2.3
    Using bundler 1.7.7


##Running
Go to the rancor directory. Enter the following in the terminal.

    $ rackup

You will see something like this.

    INFO  WEBrick 1.3.1
    INFO  ruby 2.0.0 (2014-11-13) [i686-linux]
    INFO  WEBrick::HTTPServer#start: pid=4333 port=9292

Open a browser and enter the following. The 9292 is from port=9292.

    localhost:9292