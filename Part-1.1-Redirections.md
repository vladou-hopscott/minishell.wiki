Redirection is used to open and close files for the current shell execution environment or for any command.

To open files for input and output redirection, read carefully man open fct : https://man7.org/linux/man-pages/man2/open.2.html

The overall format used for redirection is: `redir-op word`

Open files are represented by decimal numbers starting with zero. The largest possible value is implementation-defined. These numbers are called "file descriptors". The values 0, 1, and 2 have special meaning and conventional uses and are implied by certain redirection operations; they are referred to as standard input, standard output, and standard error, respectively. Programs usually take their input from standard input, and write output on standard output. Error messages are usually written on standard error.

If the redirection operator is "<<" the word that follows the redirection operator shall be subjected to quote removal; it is unspecified whether any of the other expansions occur. For the other redirection operators, the word that follows the redirection operator shall be subjected to parameter expansion and quote removal.

**If more than one redirection operator is specified with a command, the order of evaluation is from beginning to end.**

**A failure to open or create a file shall cause a redirection to fail.**

# 2.7.1 Redirecting Input
`<word` Input redirection shall cause the file whose name results from the expansion of word to be opened for reading on the standard input (fd 0)

# 2.7.2 Redirecting Output
`>word` : redirection shall cause the file whose name results from the expansion of word to be created and opened for output on standard output (fd 1). If the file does not exist, it shall be created; otherwise, it shall be truncated to be an empty file after being opened.

# 2.7.3 Appending Redirected Output
`>>word` : Appended output redirection shall cause the file whose name results from the expansion of word to be opened for output on standard output (fd 1). The file is opened as if the open() function as defined in the System Interfaces volume of POSIX.1-2017 was called with the O_APPEND flag. If the file does not exist, it shall be created.

# 2.7.4 Here-Document
The redirection operators "<<" allows redirection of subsequent lines read by the shell to the standard input (fd 0) of a command. The redirected lines are known as a "here-document".

## Generic processing
The here-document shall be treated as a single word that begins after the next <newline> and continues until there is a line containing only the delimiter and a <newline>, with no <blank> characters in between. Then the next here-document starts, if there is one. The format is as follows:

<<word
    here-document
delimiter

If any part of word is quoted, the delimiter shall be formed by performing quote removal on word, and the here-document lines shall not be expanded. Otherwise, the delimiter shall be the word itself.

If no part of word is quoted, all lines of the here-document shall be expanded for parameter expansion. However, the double-quote character ( ' )' shall not be treated specially within a here-document, except when the double-quote appears within "$()", "``", or "${}".

## Enchainer les heredocs
ATTENTION on peut enchainer plusieurs heredocs à la suite. Il faut les traiter et les fermer les uns après les autres

## Quotes and expansion

### Tests to pass

    bash: cat << del
    > $USER
    > del
    vnafissi
 
    bash: cat << "del"
    > $USER
    > del
    $USER

    bash: cat << ''del
    > $USER
    > del
    $USER
 
    bash: cat << del
    > "$USER"''
    > del
    "vnafissi"''

    bash: cat << del
    > '$USER'"$USER"
    > del
    'vnafissi'"vnafissi"

    bash: cat << del
    > $USER$USER
    > del
    vnafissivnafissi

    bash: cat << del
    > $USER1$USER
    > del
    vnafissi

    bash: cat << del
    > $USERIII
    > del
    
    bash: cat << $USER
    > vnafissi
    > $USER
    vnafissi

    bash: cat << $USER
    > coucou
    > $USER
    coucou

    bash: cat << "$USER"
    > coucou
    > $USER
    coucou

