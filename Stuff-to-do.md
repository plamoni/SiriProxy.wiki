This list of stuff that's still left to do assumes you're using the refactored version of SiriProxy, which can be found on the  [refactored branch](https://github.com/plamoni/SiriProxy/tree/refactored).

* Finish refactoring
  * Refactor Siri data objects (currently subclasses of `SiriObject`, defined in `siriObjectGenerator.rb`)
  * Refactor `interpretSiri.rb` (move code to `SiriProxy::Connection::Iphone#received_object` ?)
* Make sure plugins don't interfere with conversations with Guzzoni, like "Send a text to my girlfriend", "What should it say?", "Hey!", "Shall I send it?", "Yes.", "OK.". Don't let plugins respond to recognized snippets of speech while such a conversation is going on.
* Don't pass every recognized snippet of speech to every plugin. Loop through the plugins, asking if they want to accept it, and break of out the loop after the first "yes".
* Keep track of conversations with plugins. Allow plugins to indicate to SiriProxy they're handling this "stream of recognized snippets of speech". This way, when a user says "Send a tweet" and a plugin responds "What should it say?", other plugins won't interfere when the user starts dictating the tweet's content and says something that would normally trigger the other plugin.
* Perhaps remove the `unknown_command` method on `SiriProxy::Plugin`? Having two ways to respond to commands (we also have `speech_recognized`) might be a bit pointless.