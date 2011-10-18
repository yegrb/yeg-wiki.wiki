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

    greeter: ruby -e "puts 'Hello'"
    time: date

We interact with foreman using the `foreman` command line interface. Verify the contents of your Procfile by entering:

    foreman check