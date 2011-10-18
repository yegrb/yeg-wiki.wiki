     _______  _____   ______ _______ _______ _______ __   _          
      |______ |     | |_____/ |______ |  |  | |_____| | \  |          
      |       |_____| |    \_ |______ |  |  | |     | |  \_|          

The foreman gem was designed by David Dollar ([@ddollar](http://twitter.com/ddollar)) from Heroku. Foreman allows you to describe a set of processes required to run your application. You can then run these processes in development, on Heroku, or when deployed to your own servers.

## Installation

Installing foreman is easy. You can add it to your Gemfile:

    source "http://rubygems.org"
    gem "foreman"

Then `bundle install`. You can also install Foreman manually using:

    gem install foreman

## The Procfile

Your application processes are defined in a Procfile. A Procfile has a very simple format. Each line begins with the process name, followed by a colon, then the command required to execute the process.

A simple Procfile looks like this:

    greeter: ruby greeter.rb
    terminator: ruby terminate.rb

Now let's write those ruby files we're executing. In `greeter.rb` save:

    while true do
      sleep 1
      puts "Greetings!"
    end

And save in `terminate.rb`:

     sleep 5
     puts "I'll be back!"

We interact with foreman using the `foreman` command line interface. Verify the contents of your Procfile by entering:

    foreman check

If all goes well you'll see the message:

    valid procfile detected (greeter, time)

This indicates Foreman processed your Procfile and found two processes called greeter and time.

## Starting your application processes

Launching the processes defined in your Procfile is easy. Just type:

    foreman start

Each process in the Procfile will spin up and output to the console in a different color. I can't show you the colours in this wiki but trust me this is colourful on the console:

    15:16:08 greeter.1  | started with pid 2156
    15:16:08 time.1     | started with pid 2157
    15:16:08 time.1     | Tue 18 Oct 2011 15:16:08 MDT
    15:16:08 greeter.1  | Hello
    15:16:08 time.1     | process terminated
    15:16:08 system     | sending SIGTERM to all processes

The output of the processes is interleaved together but the colours make them easy to distinguish.

## Exporting your 