# SPL Documentation

### Content
I. Scanner
    a. General target
    b. Algorithm
    c. Automaton
II. Parser
    a. 
III. Pretty-printer

### Scanner
a. General target of scanner
    Scanner work is to tokenize the SPL program into tokens defined by regular expressions:
    < id, ….> - alpha (‘_’, alphaNum)*
    < int, ….> - [-] (digit)+
    < char, ….> \’ alpha \’
    < op, ….> - ‘+’, ‘-‘, ‘*’, ‘/‘, ‘%’, ‘==‘, ‘<’, ‘>‘, ‘<=’, ‘>=‘, ‘!=’, ‘&&‘, ‘||’, ‘:’
    < br, ….> - ‘(’, ‘)‘, ‘[’, ‘]‘, ‘{’, ‘}‘
    < pnc, ….> - ‘,’, ‘;’
    < fld, ….> - ‘.’
	
b. Algorithm
    Symbols are being read one by one, added to string and changing state of the scanner automata. In the moment of transition from one final state k1 to another final state k2 where k1 is different than S, tuple <k1, string> is created and added to list of tokens. String is then cleared and algorithm follows until end of input.

c. Automaton
    Automaton can be found
[here](https://docs.google.com/spreadsheets/d/16bCeiGWaN-9hQKO--PP3hkWgq5dxPG57J4Tcq9HOkFQ/edit?usp=sharing).

### Parser
a. 