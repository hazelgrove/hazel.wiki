This merge brings a implementation of Livelits, with some constant examples.

Examples:
1. [Emotion](https://hazel.org/build/livelit/?SAVE_SCRATCH=let%2520emotion%2520%253D%2520%28%255Eemotion%28100%29%29%2520in%250Acase%2520%28emotion%29%250A%257C%2520%2522happy%2522%2520%253D%253E%2520%2522Hooray%21%2520What%2520a%2520pleasant%2520day%21%2522%250A%257C%2520%2522neutral%2522%2520%253D%253E%2520%2522Things%2520are%2520medium%252C%2520I%2520suppose.%2522%250A%257C%2520%2522sad%2522%2520%253D%253E%2520%2522Sorrow%2520sorrow%252C%2520today%2520and%2520tomorrow.%2522%250A%257C%2520_%2520%253D%253E%2520%2522You%2520have%2520broken%2520my%2520trust%252C%2520and%2520frankly%252C%2520our%2520friendship%2522%2520%2520%2520%2520%2520%250Aend) (smile flashing bug?)
2. [Timestamp](https://hazel.org/build/livelit/?SAVE_SCRATCH=let%2520timestampt%2520%253D%2520%28%255Etimestamp%28%29%29) (Can't keep up)
3. [Slider](https://hazel.org/build/livelit/?SAVE_SCRATCH=(%255Eslider(10))%2520*%25204)
4. [JS](https://hazel.org/build/livelit/?SAVE_SCRATCH=%28%255Ejs%28%25221%2520%252B%25201%2522%252C%2520%2522%2522%29%29) (Can't save result?)


Issues:
1. ~~CRITICAL: Crash on reload: https://github.com/hazelgrove/hazel/issues/1440~~
2. Cannot define Livelits during runtime, Livelits don't have access to context -- this needs to be revealed to projectors
3. Cannot implement splices, similarly, requires context
4. Livelit invocation must be directly surrounded by a parenthesis in order to be grouped in InfoExp; example: `(^emotion(100))` -- this is a limitation of projectors
5. Cannot define Livelit model, projector requires model type to be constant
