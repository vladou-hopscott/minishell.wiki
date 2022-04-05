
***
Welcome to the minishell wiki!

## Minishell docs

https://harm-smits.github.io/42docs/projects/minishell
https://www.cs.purdue.edu/homes/grr/SystemsProgrammingBook/Book/Chapter5-WritingYourOwnShell.pdf

## Pipex docs

https://csnotes.medium.com/pipex-tutorial-42-project-4469f5dd5901

## Subject

### readline

DESCRIPTION
>        readline will read a line from the terminal and return it, using
>        prompt as a prompt.  If prompt is NULL or the empty string, no
>        prompt is issued.  The line returned is allocated with malloc(3);
>        the caller must free it when finished.  The line returned has the
>        final newline removed, so only the text of the line remains.

>        readline offers editing capabilities while the user is entering
>        the line.  By default, the line editing commands are similar to
>        those of emacs.  A vi-style line editing interface is also
>        available.

>        This manual page describes only the most basic use of readline.
>        Much more functionality is available; see The GNU Readline
>        Library and The GNU History Library for additional information.

RETURN VALUE 

>        readline returns the text of the line read.  A blank line returns
>        the empty string.  If EOF is encountered while reading a line,
>        and the line is empty, NULL is returned.  If an EOF is read with
>        a non-empty line, it is treated as a newline.

* gnl 
* char *readline (const char *prompt);

### rl_clear_history, 
### rl_on_new_line,
### rl_replace_line, 
### rl_redisplay, 
### add_history,

### (printf)
### (malloc, free, write)

### access, 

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