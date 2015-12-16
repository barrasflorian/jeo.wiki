_Common_ contains classes that are used by all the JEO modules. The packages are listed and described below.

* **Exception** contains custom exceptions.
* **IO** contains I/O handlers. Particulary, _FileHandler_ handles the creation and the deletion of any files (adding extra features like the creation of all the directories of an input path or the deletion of a non-empty input directory). _ConsoleHandler_ handles any console implementing _IConsole_ (e.g. _SystemConsole_) and _LogHandler_ handles the logs.
* **Math** contains number and object comparators, simple structures like _IGroup_ or _Interval_, basic mathematical functions in _Maths_ (like the factorial or the sum of an array) and basic statistical functions in _Statistics_ (including functions related to the normal distribution).
* **Model** contains useful interfaces like _Copyable_, which specifies the type of the copy (unlike _Cloneable_).
* **Structure** contains simple structures like _Pair_ or _Triplet_ and more complex structures like _ExtendedList_ that extends _ArrayList_ with extra functionalities, _Table_ that handles a two-dimensional array or custom tree maps (using AVL and Red Black trees).
* **Thread** contains _Agent_ which is a thread that handles a task received as input, _WorkQueue_ which is a generic pool of threads that contains a queue of tasks and a stack of workers and _Worker_ which is a thread that is used in _WorkQueue_ to process tasks. Version 1.8.0 includes an implementation of _AbstractExecutorService_ that accepts tasks only if some threads are available.
* **Util** contains a chronometer, a generator of numbers and several utility classes that handle arguments, date times, formats, lists and strings.
