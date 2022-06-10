# Tricky cases to check

Toujours verifier qu'on est bien sous bash `bash --posix` pour voir le comportement a obtenir

## Parsing

- `export TEST="ls -la"` puis `echo $TEST`, `echo "$TEST"`, `echo "'$TEST'"`, 

- `> file.txt cat`
### Heredocs

- See list of tests to pass here : https://github.com/vladou-hopscott/minishell/wiki/Part-1.1-Redirections#tests-to-pass

### dollars : $, $$
- echo $USER$'$'
- echo $USER'$'$
- echo $
- echo $$
- echo '$'$
- echo $''
- echo $USER$^
- echo 1"2$"4
- echo $USER$*

## Execution

- `cat | cat | ls` : dans bash on attend d'appuyer 2x sur enter

## Test gestion / protection des fd
- Avant d'utiliser un fd, verifier si il est disponible (par exemple si on bloque l'entree ou la sortie standard, il faudrait pouvoir gerer) : isatty(0); -> 0 | 1 -> errno (x2)
- Verifier qu'on close les fd generees par les redirections et les pipes : lsof -c minishell

## Exit status code and error handling

    true
    echo $?
    false
    echo $?
    