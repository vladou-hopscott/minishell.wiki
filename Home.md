
***
Welcome to the minishell wiki!

## Minishell docs

### Découpage des étapes du projet

https://harm-smits.github.io/42docs/projects/minishell

https://www.cs.purdue.edu/homes/grr/SystemsProgrammingBook/Book/Chapter5-WritingYourOwnShell.pdf

https://github.com/iciamyplant/Philosophers

https://www.lamsade.dauphine.fr/~bnegrevergne/ens/Unix/static/projet.pdf

### Les redirections | < > << >>

Maîtriser les redirections Bash : https://putaindecode.io/articles/maitriser-les-redirections-shell/

### Man Bash

http://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Redirections


## Pipex docs

https://csnotes.medium.com/pipex-tutorial-42-project-4469f5dd5901


## Subject

### readline

* char *readline (const char *prompt);

#include <stdio.h>
#include <readline/readline.h>
#include <readline/history.h>

* gnl -> https://tiswww.case.edu/php/chet/readline/readline.html -> https://web.mit.edu/gnu/doc/html/rlman_2.html


       The function readline () prints a prompt and then reads and returns a single line of text from the user. 
       The line readline returns is allocated with malloc (); you should free () the line when you are done with it. 
       The declaration for readline in ANSI C is

       char *readline (char *prompt);

       So, one might say

       char *line = readline ("Enter a line: ");

       in order to read a line of text from the user. The line returned has the final newline removed, so only the text remains.
       If readline encounters an EOF while reading the line, and the line is empty at that point, then (char *)NULL is returned. 
       Otherwise, the line is ended just as if a newline had been typed.



### rl_clear_history

* void rl_clear_history (void)

* Clear the history list by deleting all of the entries, in the same manner as the History library's clear_history() function. This differs from clear_history because it frees private data Readline saves in the history list.


### rl_on_new_line

* int rl_on_new_line (void)

* Tell the update functions that we have moved onto a new (empty) line, usually after outputting a newline.


### rl_replace_line

* void rl_replace_line (const char *text, int clear_undo)

* Replace the contents of rl_line_buffer with text. The point and mark are preserved, if possible. If clear_undo is non-zero, the undo list associated with the current line is cleared.

### rl_redisplay

* void rl_redisplay (void)

* Change what's displayed on the screen to reflect the current contents of rl_line_buffer.

### add_history

* add_history (line);

* If you want the user to be able to get at the line later, (with C-p for example), you must call add_history () to save the line away in a history list of such lines.

* It is preferable to avoid saving empty lines on the history list, since users rarely have a burning need to reuse a blank line. Here is a function which usefully replaces the standard gets () library function, and has the advantage of no static buffer to overflow:

       /* A static variable for holding the line. */
       static char *line_read = (char *)NULL;

       /* Read a string, and return a pointer to it.  Returns NULL on EOF. */
       char *
       rl_gets ()
       {
       /* If the buffer has already been allocated, return the memory to the free pool. */
       if (line_read)
       {
              free (line_read);
              line_read = (char *)NULL;
       }

       /* Get a line from the user. */
       line_read = readline ("");

       /* If the line has any text in it, save it on the history. */
       if (line_read && *line_read)
              add_history (line_read);

       return (line_read);
       }

### (printf, malloc, free, write)

### access

* int access(const char *pathname, int mode);

* access() checks whether the calling process can access the file pathname. If pathname is a symbolic link, it is dereferenced.

* The mode specifies the accessibility check(s) to be performed, and is either the value F_OK, or a mask consisting of the bitwise OR of one or more of R_OK, W_OK, and X_OK. F_OK tests for the existence of the file. R_OK, W_OK, and X_OK test whether the file exists and grants read, write, and execute permissions, respectively.

* If the calling process is privileged (i.e., its real UID is zero), then an X_OK check is successful for a regular file if execute permission is enabled for any of the file owner, group, or other.

* Return Value -> On success (all requested permissions granted), zero is returned. On error (at least one bit in mode asked for a permission that is denied, or some other error occurred), -1 is returned, and errno is set appropriately.

### (open, read, close)

### fork



### wait


### waitpid


### wait3


### wait4
### signal,
### sigaction, 
### sigemptyset, 
### sigaddset, 
### kill, 
### exit,
### getcwd, 
### chdir, 
### stat, 
### lstat, 
### fstat, 
### unlink, 
### execve,
### dup, 
### dup2, 
### pipe, 
### opendir, 
### readdir, 
### closedir,
### strerror, 
### perror, 
### isatty, 
### ttyname, 
### ttyslot, 
### ioctl,
### getenv, 
### tcsetattr, 
### tcgetattr, 
### tgetent, 
### tgetflag,
### tgetnum, 
### tgetstr, 
### tgoto, 
### tputs