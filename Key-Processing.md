SubText tries to process keys in an Emacs-inspired fashion.  

Currently, GTK keys are assembled with their modifiers into a single fixnum (see src/eli/) and processed by a state machine search algo as follows:
* C-g at any point resets the state machine with a quit message;
* Key is looked up in current map and a decision made based on whether lookup suceeded and state machine active (in the middle of a search).

| Lookup | SM Active | Result |
| ------ |:---------:| ------ |
| Found  |  ?  | Process key |
| Not Found | Active | Abort |
| Not Found | Inactive | Pass |

For keys that are found, the binding decides on the next state.  If it is another keymap, the search continues.  If it is a function binding, function is executed.