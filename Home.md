
***
Welcome to the minishell wiki!

## Minishell docs

### Découpage des étapes du projet

https://harm-smits.github.io/42docs/projects/minishell

https://www.cs.purdue.edu/homes/grr/SystemsProgrammingBook/Book/Chapter5-WritingYourOwnShell.pdf

https://github.com/iciamyplant/Minishell

https://www.lamsade.dauphine.fr/~bnegrevergne/ens/Unix/static/projet.pdf

Vidéo 42 introduction projet minishell : https://elearning.intra.42.fr/notions/minishell/subnotions/minishell/videos/introduction-0b4c7dd3-678b-4c3b-8400-cc0da0f52bb7

### Les redirections | < > << >>

Maîtriser les redirections Bash : https://putaindecode.io/articles/maitriser-les-redirections-shell/

### Man Bash

http://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Redirections


## Pipex docs

https://csnotes.medium.com/pipex-tutorial-42-project-4469f5dd5901


## Subject

### readline

* char *readline (const char *prompt);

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

* pid_t fork(void);

fork() creates a new process by duplicating the calling process. The new process, referred to as the child, is an exact duplicate of the calling process, referred to as the parent, except for the following points:

* The child has its own unique process ID, and this PID does not match the ID of any existing process group (setpgid(2)).
* The child's parent process ID is the same as the parent's process ID.
* The child does not inherit its parent's memory locks (mlock(2), mlockall(2)).
* Process resource utilizations (getrusage(2)) and CPU time counters (times(2)) are reset to zero in the child.
* The child's set of pending signals is initially empty (sigpending(2)).
* The child does not inherit semaphore adjustments from its parent (semop(2)).
* The child does not inherit record locks from its parent (fcntl(2)).
* The child does not inherit timers from its parent (setitimer(2), alarm(2), timer_create(2)).
* The child does not inherit outstanding asynchronous I/O operations from its parent (aio_read(3), aio_write(3)), nor does it inherit any asynchronous I/O contexts from its parent (see io_setup(2)).

The process attributes in the preceding list are all specified in POSIX.1-2001. The parent and child also differ with respect to the following Linux-specific process attributes:

* The child does not inherit directory change notifications (dnotify) from its parent (see the description of F_NOTIFY in fcntl(2)).
* The prctl(2) PR_SET_PDEATHSIG setting is reset so that the child does not receive a signal when its parent terminates.
* The default timer slack value is set to the parent's current timer slack value. See the description of PR_SET_TIMERSLACK in prctl(2).
* Memory mappings that have been marked with the madvise(2) MADV_DONTFORK flag are not inherited across a fork().
* The termination signal of the child is always SIGCHLD (see clone(2)).
* The port access permission bits set by ioperm(2) are not inherited by the child; the child must turn on any bits that it requires using ioperm(2).

Note the following further points:

* The child process is created with a single thread--the one that called fork(). The entire virtual address space of the parent is replicated in the child, including the states of mutexes, condition variables, and other pthreads objects; the use of pthread_atfork(3) may be helpful for dealing with problems that this can cause.

* The child inherits copies of the parent's set of open file descriptors. Each file descriptor in the child refers to the same open file description (see open(2)) as the corresponding file descriptor in the parent. This means that the two descriptors share open file status flags, current file offset, and signal-driven I/O attributes (see the description of F_SETOWN and F_SETSIG in fcntl(2)).
* The child inherits copies of the parent's set of open message queue descriptors (see mq_overview(7)). Each descriptor in the child refers to the same open message queue description as the corresponding descriptor in the parent. This means that the two descriptors share the same flags (mq_flags).
* The child inherits copies of the parent's set of open directory streams (see opendir(3)). POSIX.1-2001 says that the corresponding directory streams in the parent and child may share the directory stream positioning; on Linux/glibc they do not.

Return Value -> On success, the PID of the child process is returned in the parent, and 0 is returned in the child. On failure, -1 is returned in the parent, no child process is created, and errno is set appropriately.

       #include <stdio.h>
       #include <sys/types.h>
       #include <unistd.h>

       int main(void)
       {
              pid_t process_id;
              pid_t p_process_id;

              process_id = getpid();
              p_process_id = getppid();

              printf("The process id: %d\n",process_id);
              printf("The process id of parent function: %d\n",p_process_id);

              return 0;
       }

### wait

* pid_t wait(int *status);

* All of these system calls are used to wait for state changes in a child of the calling process, and obtain information about the child whose state has changed. A state change is considered to be: the child terminated; the child was stopped by a signal; or the child was resumed by a signal. In the case of a terminated child, performing a wait allows the system to release the resources associated with the child; if a wait is not performed, then the terminated child remains in a "zombie" state (see NOTES below).

* If a child has already changed state, then these calls return immediately. Otherwise they block until either a child changes state or a signal handler interrupts the call (assuming that system calls are not automatically restarted using the SA_RESTART flag of sigaction(2)). In the remainder of this page, a child whose state has changed and which has not yet been waited upon by one of these system calls is termed waitable.

* Return Value -> wait(): on success, returns the process ID of the terminated child; on error, -1 is returned.

### waitpid

* pid_t waitpid(pid_t pid, int *status, int options);

* Return Value -> waitpid(): on success, returns the process ID of the child whose state has changed; if WNOHANG was specified and one or more child(ren) specified by pid exist, but have not yet changed state, then 0 is returned. On error, -1 is returned.

* If WNOHANG was specified in options and there were no children in a waitable state, then waitid() returns 0 immediately and the state of the siginfo_t structure pointed to by infop is unspecified. To distinguish this case from that where a child was in a waitable state, zero out the si_pid field before the call and check for a nonzero value in this field after the call returns.

       wait() and waitpid()

       The wait() system call suspends execution of the calling process until one of its children terminates. 
       The call wait(&status) is equivalent to:

       waitpid(-1, &status, 0);

       The waitpid() system call suspends execution of the calling process until a child specified by pid argument has changed state. 
       By default, waitpid() waits only for terminated children, but this behavior is modifiable via the options argument, as described below.
       The value of pid can be:

              < -1

       meaning wait for any child process whose process group ID is equal to the absolute value of pid.

              -1

       meaning wait for any child process.

              0

       meaning wait for any child process whose process group ID is equal to that of the calling process.

              > 0

       meaning wait for the child whose process ID is equal to the value of pid.

### wait3, wait4

* pid_t wait3(int *status, int options, struct rusage *rusage);

* pid_t wait4(pid_t pid, int *status, int options, struct rusage *rusage);

* These functions are obsolete; use waitpid(2) or waitid(2) in new programs.

* The wait3() and wait4() system calls are similar to waitpid(2), but additionally return resource usage information about the child in the structure pointed to by rusage.

       Other than the use of the rusage argument, the following wait3() call:

              wait3(status, options, rusage);

              is equivalent to:

              waitpid(-1, status, options);

       Similarly, the following wait4() call:

              wait4(pid, status, options, rusage);

              is equivalent to:

              waitpid(pid, status, options);

       In other words, wait3() waits of any child, while wait4() can be used to select a specific child, or children, on which to wait. 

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