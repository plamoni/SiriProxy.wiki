This page might be useful for storing common errors and their solutions that people find:


**Useful tip**

If you are getting any strange error having to do with a specific gem like libxml or CFPropertyList, simply use Sudo gem uninstall *plugin* and run bundle install. Using rvm seems to get some gem versions mixed up sometimes!



**Starting SiriProxy on port 443.. (...)/siriproxy.rb:26:in 'rescue in block in initialize': Cannot start the server on port 443 - are you root, or have another process on this port already? (RuntimeError) from (...)/siriproxy.rb:17:in 'block in initialize' from (...)/.rvm/gems/ruby-1.9.3-p0/gems/eventmachine-0.12.10/lib/eventmachine.rb:256:in `call' from (...)**

Cause: Either you are running something else on port 443, or you're not running as root.

Solution: 

Start by making sure you're using rvmsudo to start SiriProxy. You should be using the following command to start SiriProxy:

	rvmsudo siriproxy server

If you are using the above command to start SiriProxy and still getting that error, then you probably have another process occupying port 443. You can identify this process by running the following command:

	sudo lsof -i :443 | grep LISTENING

This will reveal the process that's listening on port 443. Just run `sudo killall X` where `X` is the name of the process -- probably `ruby` or `httpd` (Apache).


**git://github.com/chendo/cora.git (at master) is not checked out. Please run `bundle install**

Cause: Installed bundler before rvm and ruby 1.9.3

Solution: Update bundler for ruby 1.9.3(`gem install bundler`), and try `bundle install` again. Also make sure rvm is setup correctly and that you are NOT running `bundle install` as root.



**-bash: rvm: command not found**

Cause: You didnt follow the instructions for install! Shame

Solution: Go back and make sure you follow install instructions about adding bash/profile connections



**~/siriproxy_new/siri_proxy/plugin_manager.rb:23:in `initialize': wrong number o f arguments(1 for 0) (ArgumentError)**

Cause/Solution(parm289): "the error came because i accidentally deleted the initialize method for my plugin class"



**~/.rvm/rubies/ruby-1.9.3-p0/lib/ruby/site_ruby/1.9.1/rubygems/dependency.rb:247:in `to_specs': Could not find siriproxy (>= 0) etc.**

Cause: You didnt follow the readme instructions! (maybe)

Solution: Go through the steps again and make sure you run "rake install"



**On Bundle Install: Config.yml not found, copy config.example.yml to config.yml. and modify it etc.**

Cause: There is a new directory system with the Gemify version of SiriProxy. 

Solution: Your config(.example).yml and your Certificates(.key and .pass) are stored in ~/.siriproxy/ instead of in your actual siriproxy folder. This allows the project to be global and a gem. Modify the config.yml in that directory and rerun bundle install
