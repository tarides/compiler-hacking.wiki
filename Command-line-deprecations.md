> 💡 If you're working on this project at a hacking event,
> please put your name here: **xxx**
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* What needs to be done:
Currently, the spec type used to specify options is not very rich. In particular, we have no way to express e.g. when an option has been introduced or deprecated as we have with the `@since`
attribute in ocamldoc docstrings. It would be good to have a way to annotate each option with this kind of information, so that a warning can be printed when a deprecated option is used. This may involve augmenting the `Arg` module in addition to the driver.
