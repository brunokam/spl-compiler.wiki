### Content

1. Scanner 

    a. General description

    b. Algorithm

    c. Automaton

    d. Post processing

2. Parser

    a. General description

    b. Grammar and automaton

    c. Post processing

3. Pretty-printer

    a. General description

### Scanner

a. General description

Scanner goal is to tokenize the SPL program into tokens defined by regular expressions:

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

a. General description

Parser goal is to create the Abstract Syntax Tree of a given program. Tokens previously created by scanner are now an input to the parser.

b. Grammar and automaton

Parser automaton is created from modified version of original SPL grammar. For this language we have created the LL(0) parser. Modified grammar and other useful information for parser automaton can be found
[here](https://docs.google.com/document/d/1hp2WS8EDkV_txArnVo0v3uSEMpGXafwhNhwvKvo2bQA/edit?usp=sharing).

### Pretty printer

a. General description

Pretty printer goal is to create new version of user's program which is nicely formatted and free of comments.