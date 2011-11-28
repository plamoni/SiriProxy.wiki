This page might be useful for storing common errors and their solutions that people find:


**Useful tip**

If you are getting any strange error having to do with a specific gem like libxml or CFPropertyList, simply use Sudo gem uninstall *plugin* and run bundle install. Using rvm seems to get some gem versions mixed up sometimes!


**git://github.com/chendo/cora.git (at master) is not checked out. Please run `bundle install**

Cause: Installed bundler before rvm and ruby 1.9.3

Solution: Update bundler for ruby 1.9.3(`gem install bundler`), and try `bundle install` again. Also make sure rvm is setup correctly and that you are NOT running `bundle install` as root.

**-bash: rvm: command not found**

Cause: You didnt follow the instructions for install! Shame

Solution: Go back and make sure you follow install instructions about adding bash/profile connections

**~/siriproxy_new/siri_proxy/plugin_manager.rb:23:in `initialize': wrong number o f arguments(1 for 0) (ArgumentError)**

Cause/Solution(parm289): "the error came because i accidentally deleted the initialize method for my plugin class"
