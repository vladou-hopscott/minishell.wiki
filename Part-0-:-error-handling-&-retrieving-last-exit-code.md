# Error handling

## Useful authorized functions and mans
- perror : https://www.man7.org/linux/man-pages/man3/perror.3.html
- errno.h : https://www.man7.org/linux/man-pages/man3/errno.3.html
- strerror : https://www.man7.org/linux/man-pages/man3/strerror.3.html

## perror, errno & strerror or ft_putstr_fd ?
- perror, errno & strerror are used to send to user detailed error messages if failure. 
- Je pense qu'on peut tout simplement les remplacer par des putrst_fd (en tout cas ça sert à rien de remplacer tous les messages d'erreur de putrstr_fd par strerror et errno et perror). ça aurait été plus simple / canonique de directement utiliser les bonnes fonctions

## Exit code of child process

- need to exit after execve if it fails : https://stackoverflow.com/questions/45350281/does-it-make-sense-to-exit0-after-a-call-to-execl
- https://www.geeksforgeeks.org/exit-status-child-process-linux/?ref=rp

## Why errno is useful

Errno is useful for some functions to identify which problem occured, for instance for functions 
- `open` : identify if there is a pb of file permission or file existence
- `close`

# Retrieving latest Exit Status

- Need to add a exit status error to global structure sh. This exit status error must not be wiped from a prompt to another. It must be updated if an error occurs or if execution went well. Need not to be reinitialized

- Need to define an ENUM with all the different exit codes to rightly qualify exit status

- Need to use this ENUM for the exit function too

## Get exit status when command performed with execve failed

the function waitpid enables to retrieve the exit status of a processus.
Check those 2 links : 
- https://linux.die.net/man/2/waitpid
- https://www.editions-eni.fr/open/mediabook.aspx?idR=6664718b251f34a9c78443edb8575fba

## $?
During parsing, need to add special rule if `$?` is met, to expand using `sh->exit_error_status`

- good article on exit status code and use of `$?` https://www.geeksforgeeks.org/exit-status-variable-in-linux/
- another article on the exit function : https://www.geeksforgeeks.org/exit-codes-in-c-c-with-examples/