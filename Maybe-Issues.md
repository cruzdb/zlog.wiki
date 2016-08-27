This is a list of bugs, enhancements, clean-ups, etc... that are not yet ready to become well-defined issues or todo items.

* tracking the description of a transaction should be an option because performance
* the database should hold a reference to the intention rather than the node in the intention?
* create named snapshot manager
* create an intention cache. when an intention is generated it is added to the cache either locally or from a broadcast. this lets the log processor avoid always having to read from the log.