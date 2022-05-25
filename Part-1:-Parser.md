# Summary

1. Input: fd stream from command line (StdIn = fd 0 ?)
2. Converts string -> "Command Table" data structure
3. Command Table stores commands to be executed in order

# Lexical Analysis / Lexer / Tokenization

What is a lexer : https://en.wikipedia.org/wiki/Lexical_analysis

Tokens with lexers : https://www.univ-orleans.fr/lifo/Members/Mirian.Halfeld/Cours/TLComp/l3-0708-LexA.pdf

LExer by hand: https://stackoverflow.com/questions/5491775/how-to-write-a-shell-lexer-by-hand

Explains basics - flick through: https://www.youtube.com/watch?v=TG0qRDrUPpA&ab_channel=AndyBalaam

Great details on how tokens are used in compilers - good video : https://www.youtube.com/watch?v=eF9qWbuQLuw&ab_channel=Bisqwit

13:45 - parser func

Great video explaining parse trees - https://www.youtube.com/watch?v=QXjU9qTsYCc&ab_channel=FrameofEssence

How to build a parser from scratch series - https://www.youtube.com/watch?v=4m7ubrdbWQU&list=PLGNbPb3dQJ_5FTPfFIg28UxuMpu7k0eT4&ab_channel=DmitrySoshnikov

### Finite state machine
- What it is : https://isaaccomputerscience.org/concepts/dsa_toc_fsm?examBoard=all&stage=all

## Separators

Only process `| < > << >>` NOT `;`

## Quotes

### Required in subject

- Your shell should not interpret unclosed quotes => so how should we handle unclosed quotes ?
- Your shell should Handle ’ (single quote) which should prevent the shell from interpreting the meta-
characters in the quoted sequence.
- Your shell should Handle " (double quote) which should prevent the shell from interpreting the meta-
characters in the quoted sequence except for $ (dollar sign).
- DONT HANDLE `\`

### Bash man

There are three quoting mechanisms: the escape character, single quotes, and double quotes.

- the escape character : A non-quoted backslash ‘\’ is the Bash escape character. ==> on s'en occupe pas ?
- Single Quotes

Enclosing characters in single quotes (‘'’) preserves the literal value of each character within the quotes. A single quote may not occur between single quotes, even when preceded by a backslash. 

- Double Quotes

Enclosing characters in double quotes (‘"’) preserves the literal value of all characters within the quotes, with the exception of ‘$’, ‘`’, ‘\’, and, when history expansion is enabled, ‘!’. When the shell is in POSIX mode (see Bash POSIX Mode), the ‘!’ has no special meaning within double quotes, even when history expansion is enabled. The characters ‘$’ and ‘\`’ retain their special meaning within double quotes (see Shell Expansions). The backslash retains its special meaning only when followed by one of the following characters: ‘$’, ‘`’, ‘"’, ‘\’, or newline. Within double quotes, backslashes that are followed by one of these characters are removed. Backslashes preceding characters without a special meaning are left unmodified. A double quote may be quoted within double quotes by preceding it with a backslash. If enabled, history expansion will be performed unless an ‘!’ appearing in double quotes is escaped using a backslash. The backslash preceding the ‘!’ is not removed.

The special parameters ‘*’ and ‘@’ have special meaning when in double quotes


### Documentation
- tableau recap d'amyplant (attention pas sur que tout soit juste ni requis) : https://github.com/iciamyplant/Minishell#quotes
- Regles d'utilisation des quotes : https://github.com/vportens/minishell#11-quote-close-quoting-rules



# Shell Tokenization principle
https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html#tag_18_02

- 2 types of parsing modes : 
1) Ordinary token recognition
2) Processing of heredocs ==> il faut traiter les heredocs à part dans le parsing

## Token recognition

1st step : the tokens are exactly those in the input, including any quoting characters ==> on ne retranche rien aux tokens dans un 1er temps

### Rules
A) If the end of input is recognized, the current token (if any) shall be delimited.

B) If the previous character was used as part of an operator and the current character is not quoted and can be used with the previous characters to form an operator, it shall be used as part of that (operator) token.

C) If the previous character was used as part of an operator and the current character cannot be used with the previous characters to form an operator, the operator containing the previous character shall be delimited.

D) If the current character is single-quote or double-quote and it is not quoted, it shall affect quoting for subsequent characters up to the end of the quoted text. During token recognition no substitutions shall be actually performed, and the result token shall contain exactly the characters that appear in the input unmodified, including any enclosing quotes between the <quotation-mark> and the end of the quoted text. The token shall not be delimited by the end of the quoted field.

E) If the current character is not quoted and can be used as the first character of a new operator, the current token (if any) shall be delimited. The current character shall be used as the beginning of the next (operator) token.

F) If the current character is an unquoted <blank>, any token containing the previous character is delimited and the current character shall be discarded.

G) If the previous character was part of a word, the current character shall be appended to that word.

Once a token is delimited, it is categorized as required by the grammar in Shell Grammar.

## Word Expansions
This section describes the various expansions that are performed on words. Not all expansions are performed on every word, as explained in the following sections.

parameter expansion & quote removals that occur within a single word will expand to a single field. It is only field splitting or pathname expansion that can create multiple fields from a single word.

The order of word expansion shall be as follows:

1) parameter expansion shall be performed, beginning to end.

2) Field splitting shall be performed on the portions of the fields generated by step 1, unless IFS is null.

3) Pathname expansion (see Pathname Expansion) shall be performed, unless set -f is in effect.

4) Quote removal shall always be performed last.

If the complete expansion appropriate for a word results in an empty field, that empty field shall be deleted from the list of fields that form the completely expanded command, unless the original word contained single-quote or double-quote characters.

The '$' character is used to introduce parameter expansion. If an unquoted '$' is followed by a character that is not a valid first character of a variable name, the result is unspecified. ==> à nous de décider comment traiter ces cas
EXCEPT : need to handle "$?" which should expand to the exit status of the most recently executed foreground pipeline.


2.6.5 Field Splitting ==> je comprends pas tout
2.6.6 Pathname Expansion
2.6.7 Quote Removal (vient à la fin de toutes les autres expansions) ==> The quote characters that were present in the original word shall be removed unless they have themselves been quoted.

## 2.7 Redirection
Redirection is used to open and close files for the current shell execution environment or for any command.

To open files for input and output redirection, read carefully man open fct : https://man7.org/linux/man-pages/man2/open.2.html

The overall format used for redirection is: `redir-op word`

Open files are represented by decimal numbers starting with zero. The largest possible value is implementation-defined. These numbers are called "file descriptors". The values 0, 1, and 2 have special meaning and conventional uses and are implied by certain redirection operations; they are referred to as standard input, standard output, and standard error, respectively. Programs usually take their input from standard input, and write output on standard output. Error messages are usually written on standard error.

If the redirection operator is "<<" the word that follows the redirection operator shall be subjected to quote removal; it is unspecified whether any of the other expansions occur. For the other redirection operators, the word that follows the redirection operator shall be subjected to parameter expansion and quote removal.

**If more than one redirection operator is specified with a command, the order of evaluation is from beginning to end.**

**A failure to open or create a file shall cause a redirection to fail.**

### 2.7.1 Redirecting Input
`<word` Input redirection shall cause the file whose name results from the expansion of word to be opened for reading on the standard input (fd 0)

### 2.7.2 Redirecting Output
`>word` : redirection shall cause the file whose name results from the expansion of word to be created and opened for output on standard output (fd 1). If the file does not exist, it shall be created; otherwise, it shall be truncated to be an empty file after being opened.

### 2.7.3 Appending Redirected Output
`>>word` : Appended output redirection shall cause the file whose name results from the expansion of word to be opened for output on standard output (fd 1). The file is opened as if the open() function as defined in the System Interfaces volume of POSIX.1-2017 was called with the O_APPEND flag. If the file does not exist, it shall be created.

### 2.7.4 Here-Document
The redirection operators "<<" allows redirection of subsequent lines read by the shell to the standard input (fd 0) of a command. The redirected lines are known as a "here-document".

The here-document shall be treated as a single word that begins after the next <newline> and continues until there is a line containing only the delimiter and a <newline>, with no <blank> characters in between. Then the next here-document starts, if there is one. The format is as follows:

<<word
    here-document
delimiter

If any part of word is quoted, the delimiter shall be formed by performing quote removal on word, and the here-document lines shall not be expanded. Otherwise, the delimiter shall be the word itself.

If no part of word is quoted, all lines of the here-document shall be expanded for parameter expansion. However, the double-quote character ( ' )' shall not be treated specially within a here-document, except when the double-quote appears within "$()", "``", or "${}".

ATTENTION on peut enchainer plusieurs heredocs à la suite. Il faut les traiter et les fermer les uns après les autres

#### Other useful docs
- https://tldp.org/LDP/abs/html/here-docs.html

## 2.8 Exit Status and Errors

==> il faut vraiment regarder en détail cette partie

## 2.9 Shell Commands
Pour l'exécution des commandes, voir la rubrique détaillée https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html#tag_2_9
