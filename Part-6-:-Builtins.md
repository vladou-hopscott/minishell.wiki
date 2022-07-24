## cd

### mans and minishell instructions

- For minishell subject : cd with only a relative or absolute path

see mans : 
- man chdir : https://linux.die.net/man/2/chdir
- man path resolution : https://linux.die.net/man/7/path_resolution
- man getcwd : https://linux.die.net/man/3/getcwd

### how to proceed
A priori il y a tout simplement à utiliser les fonctions chdir et getcwd
- chdir interprete le path donné en argument
- Si succès : renvoie 0 et change le current working directory
- Si erreur : renvoie -1 et donne le type d'erreur a récupérer
- récupérer le nouveau working directory avec getcwd
- changer la variable env pwd ? 

### Description of man below : https://www.man7.org/linux/man-pages/man1/cd.1p.html

       The cd utility shall change the working directory of the current
       shell execution environment (see Section 2.12, Shell Execution
       Environment) by executing the following steps in sequence. (In
       the following steps, the symbol curpath represents an
       intermediate value used to simplify the description of the
       algorithm used by cd.  There is no requirement that curpath be
       made visible to the application.)

        1. NOT ASKED IN MINISHELL SUBJECT : If no directory operand is given and the HOME environment
           variable is empty or undefined, the default behavior is
           implementation-defined and no further steps shall be taken.

        2. NOT ASKED IN MINISHELL SUBJECT ? : If no directory operand is given and the HOME environment
           variable is set to a non-empty value, the cd utility shall
           behave as if the directory named in the HOME environment
           variable was specified as the directory operand.

        3. ABSOLUTE PATH : If the directory operand begins with a <slash> character, set
           curpath to the operand and proceed to step 7.

        4. RELATIVE PATH : If the first component of the directory operand is dot or
           dot-dot, proceed to step 6.

        5. NOT ASKED IN MINISHELL SUBJECT ? : Starting with the first pathname in the <colon>-separated
           pathnames of CDPATH (see the ENVIRONMENT VARIABLES section)
           if the pathname is non-null, test if the concatenation of
           that pathname, a <slash> character if that pathname did not
           end with a <slash> character, and the directory operand names
           a directory. If the pathname is null, test if the
           concatenation of dot, a <slash> character, and the operand
           names a directory. In either case, if the resulting string
           names an existing directory, set curpath to that string and
           proceed to step 7. Otherwise, repeat this step with the next
           pathname in CDPATH until all pathnames have been tested.

        6. Set curpath to the directory operand.

        7. If the -P option is in effect, proceed to step 10. If curpath
           does not begin with a <slash> character, set curpath to the
           string formed by the concatenation of the value of PWD, a
           <slash> character if the value of PWD did not end with a
           <slash> character, and curpath.

        8. The curpath value shall then be converted to canonical form
           as follows, considering each component from beginning to end,
           in sequence:

            a. Dot components and any <slash> characters that separate
               them from the next component shall be deleted.

            b. For each dot-dot component, if there is a preceding
               component and it is neither root nor dot-dot, then:

                i.  If the preceding component does not refer (in the
                    context of pathname resolution with symbolic links
                    followed) to a directory, then the cd utility shall
                    display an appropriate error message and no further
                    steps shall be taken.

               ii.  The preceding component, all <slash> characters
                    separating the preceding component from dot-dot,
                    dot-dot, and all <slash> characters separating dot-
                    dot from the following component (if any) shall be
                    deleted.

            c. An implementation may further simplify curpath by
               removing any trailing <slash> characters that are not
               also leading <slash> characters, replacing multiple non-
               leading consecutive <slash> characters with a single
               <slash>, and replacing three or more leading <slash>
               characters with a single <slash>.  If, as a result of
               this canonicalization, the curpath variable is null, no
               further steps shall be taken.

        9. If curpath is longer than {PATH_MAX} bytes (including the
           terminating null) and the directory operand was not longer
           than {PATH_MAX} bytes (including the terminating null), then
           curpath shall be converted from an absolute pathname to an
           equivalent relative pathname if possible. This conversion
           shall always be considered possible if the value of PWD, with
           a trailing <slash> added if it does not already have one, is
           an initial substring of curpath.  Whether or not it is
           considered possible under other circumstances is unspecified.
           Implementations may also apply this conversion if curpath is
           not longer than {PATH_MAX} bytes or the directory operand was
           longer than {PATH_MAX} bytes.

       10. The cd utility shall then perform actions equivalent to the
           chdir() function called with curpath as the path argument. If
           these actions fail for any reason, the cd utility shall
           display an appropriate error message and the remainder of
           this step shall not be executed. If the -P option is not in
           effect, the PWD environment variable shall be set to the
           value that curpath had on entry to step 9 (i.e., before
           conversion to a relative pathname). If the -P option is in
           effect, the PWD environment variable shall be set to the
           string that would be output by pwd -P.  If there is
           insufficient permission on the new directory, or on any
           parent of that directory, to determine the current working
           directory, the value of the PWD environment variable is
           unspecified.

       If, during the execution of the above steps, the PWD environment
       variable is set, the OLDPWD environment variable shall also be
       set to the value of the old working directory (that is the
       current working directory immediately prior to the call to cd).

- STDIN : Not used.
- INPUT FILES : None.
- STDOUTI : there shall be no output.
- STDERR : The standard error shall be used only for diagnostic messages.
- OUTPUT FILES : None.
- EXIT STATUS : The following exit values shall be returned:

    0 : The directory was successfully changed.
    `>0 : An error occurred.

- CONSEQUENCES OF ERRORS : The working directory shall remain unchanged.
- APPLICATION USAGE : Since cd affects the current shell execution environment, it is always provided as a shell regular built-in. If it is called in a subshell or separate utility execution environment it does not affect the working directory of the caller's environment.
- The user must have execute (search) permission in directory in order to change to it.

## EXPORT

- Est ce qu'on doit ajouter la concatenation pour EXPORT ? https://stackoverflow.com/questions/4181703/how-to-concatenate-string-variables-in-bash

## EXIT

### args allowed
- long long int in arg ok check long long max and min + overflow

### error too many arguments
- if the first argument is a numeric value AND nb args > 1 THEN
A) print "exit"
B) print "error too many arguments"
C) DO NOT EXIT
D) exit status = 1



- if no number arguments, whatever the number of args then ==> EXIT and error "numeric arg needed", code exit 2

