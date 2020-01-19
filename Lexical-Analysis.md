# Parser Construction
The parser is constructed using a [token](https://www.quora.com/What-are-tokens-in-compiler-design) [grammar](https://en.wikipedia.org/wiki/Formal_grammar) given as a configuration file. 

## Tokens vs SubTokens
Sub-tokens are non-terminals in the grammar that do not outline a full token specification; they are a  sub-set of a token. 

```
#subtoken A_OR_BE     <- Equivalent to A|B
A
B
```
#
Subtokens cannot self-reference.
```
#subtoken recursive
A $recursive
```
#
Tokens cannot lead to circular referencing. 
```
#subtoken A
$B

#subtoken B
$A
```
This helps keeps the token grammar regular.
#

Tokens are almost identical to subtokens, except they outline the grammar of a token.

```
#subtoken Letter        <- Letter is not a token
a-z

#token ID               <- ID is a token
$Letter $Letter*
```

## Parser Construction
Parser construction has several phases which result in a single semi-optimal Ɛ-NFA parser. For the sake of the following sample images, assume a grammar as below is being used.

```
#subtoken A_OR_B
$A
$B

#subtoken A
a

#subtoken B
b

#token t1
c $A_OR_B*
```

> Some of the accepted t1 tokens in this grammar would be c, cbbbbb, cbabababab, or caaaaa

## Stage 1: Ɛ-NFA SubToken Construction
The final parser is built in a bottom up manner. Since subtoken automata and the rules they specify are the smallest conceptual units in the parser, so they will be constructed first.

Multiple passes will be done over the subtokens outlined in the grammar. On each pass, the generator will attempt to construct an Ɛ-NFA of each or-branch of the subtoken. Unlike other NFA's and DFA's, the structure of these types of automata are extremely linear. This is a huge advantage because identifying a single starting and ending state is trivial. Once each or-branch of the subtoken is constructed, they are joined together with a new start and end state via an Ɛ-transition.

If the subtoken references another subtoken that has not yet been constructed, the generator will re-try in a later pass. Stage 2 begins when no more subtokens need to be constructed. If an entire pass of stage 1 occurs with no automata construction, it's a strong indicator that the grammar is not regular.


### Pass 1
![img](https://i.imgur.com/wKn5goR.png)
> Subtoken A_OR_B appears first in the grammar. Since subtoken A_OR_B depends on subtoken A and subtoken B, which have not yet been constructed, subtoken A_OR_B cannot be constructed. So only A and B will be constructed in this pass.

### Pass 2
![img](https://i.imgur.com/HtUi017.png)
> Now that A and B have been constructed, A_OR_B can construct its subtoken automata in the second pass. Note the merger of the two branches by Ɛ-transition.

## Stage 2: Ɛ-NFA Token Construction
Stage 2 in the construction process is even simpler than stage 1 because tokens have no inter-dependency between themselves. As such, token automata can be constructed in a single pass.

![img](https://i.imgur.com/d63pjKc.png)

## Stage 3: Ɛ-NFA to DFA Conversion
In practice, this approach to parser construction can lead to hundreds of states with empty transitions from one state to another for the most simplest of machines. In an attempt to remove these Ɛ-transitions, the Ɛ-NFA is converted into a DFA. Prior to conversion, the end-state of the Ɛ-NFA is marked as final and is tagged with the name of the token.

![img](https://i.imgur.com/LgpFMlx.png)

## Stage 4: DFA Minimization
Though (generally) the conversion from Ɛ-NFA to DFA yields a large reduction of states, the DFA is trimmed further by applying the Table Filling algorithm to yield a minimal DFA.

![img](https://i.imgur.com/QqHXQod.png)

## Stage 5: DFA to NFA
Since an optimal DFA has been constructed, the only improvement to be attained is by removing the trap states of the DFA, thus converting it back into an NFA.

![img](https://i.imgur.com/m7bKOjQ.png)

## Stage 6: NFA to Ɛ-NFA
To create the final token parser, the token NFA's taken from stage 5 are joined to a start state by an Ɛ-transition. This leads to an often large, but semi-optimal Ɛ-NFA parser.

> Note that yellow states are the final states
![img](https://i.imgur.com/X1e2tnV.png)

Additional steps _could_ be taken to further minimize and optimize the resulting parser. For example, the Ɛ-NFA to DFA conversion and minimization process could be applied to the final Ɛ-NFA parser rather than being applied to each individual token automata. But from experience, converting and minimizing a parser of larger sizes leads to longer periods of time needed for construction. The problem gets even worse the more terminals are introduced into the grammar. It was far more beneficial to convert and minimize early, rather than later. The accrued (minor) inefficiencies in the resulting parser is negligible when it comes to actual token parsing. Which is why I claim that the resulting parser is semi-optimal. 

# Token Parsing
Since the final parser is an Ɛ-NFA, the parsing process is similar to traversing through a normal Ɛ-NFA. The parser uses input from a scanner to transition from one state to another. The parser keeps track of the last final state that it has visited, as well as the content it has seen up until that point. The moment the parser is no longer in any state, it uses its last visited final state as the token extracted from the source, and backtracks if needed to continue parsing.