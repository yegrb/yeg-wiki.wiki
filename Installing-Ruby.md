## Installing Ruby on OSX

The Ruby Version Manager, or RVM, is by far the best way to install Ruby on your Apple computer. RVM allows you to quickly install multiple versions of Ruby on your computer and can be installed with one command:

    bash < <( curl http://rvm.beginrescueend.com/releases/rvm-install-head )

If you run into problems consult their detailed [RVM installation guide](http://rvm.beginrescueend.com/rvm/install/).

After you've installed RVM, you can install Ruby 1.9.2 with:

    rvm install 1.9.2

This will download the source code for Ruby, compile and install it. Be prepared to wait a few minutes if you're using a slower computer. That's it, you're ready to go!

### RVM Support
If you run into errors while installing RVM, first run a Google search. Chances are there others who have run into the same problem. If your Google searches don't resolve your problem, ask a Ruby friend. If that still leaves you high and dry, you can ask Wayne E Seguin (the creator of RVM). Visit [[http://rvm.beginrescueend.com/support/irc/]] for more information. Wayne is a very friendly guy who is actually on IRC constantly and loves helping people install and use RVM. If your problem ends up being with the RVM source code, he will (usually) fix it and push up new source code to Git while he talks to you on RVM. Awesome. 

## Installing Ruby on Ubunutu Linux



## Installing Ruby on Windows

Installing Ruby on Windows used to be a challenge, however there any now two excellent options that make this process painless.

 * [RubyInstaller.org](http://rubyinstaller.org/)
 * [jRuby](http://jruby.org/download)

Note that one of the jRuby installers also includes Java if you don't have it already installed.

### Windows Rails Installer: install Ruby, Rails, Git, and SQLite together

 * [RailsInstaller.org](http://railsinstaller.org)

You can also use the Rails Installer for Windows. This is a new project headed up by the folks at Engine Yard - particularly by Wayne E Seguin (the creator of RVM for OSX) and Dr. Nic. Rails Installer for Windows will get you quickly setup with:

 * Ruby 1.8.7
 * Rails 3.0.3
 * Git 1.7.3.1
 * SQLite 3.7.3
 * DevKit