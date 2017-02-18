SubText tries to process keys in an Emacs-inspired fashion.  

Currently, GTK keys are assembled with their modifiers into a single fixnum (see src/eli/) and processed by a state machine search algo as follows:
* C-g at any point resets the state machine;
* Key is looked up in current map;
* If found, key is consumed and:
 ** If state machine active, key processed
 ** If state machine inactive, new state indicated
* If not found and
 ** If state machine active, state reset and error indicated;
 ** If state machine inactive, key passed on

For keys that are found, the binding decides on the next state.  If it is another keymap, the search continues.  If it is a function binding, function is executed.