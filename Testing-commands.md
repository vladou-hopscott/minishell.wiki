# Tricky cases to check

Toujours verifier qu'on est bien sous bash `bash --posix` pour voir le comportement a obtenir

## Parsing

- `export TEST="ls -la"` puis `echo $TEST`, `echo "$TEST"`, `echo "'$TEST'"`, 
- `export t="ls -l"` puis `echo $t`, `$t`, `"$t"`, `"$t"a`

- `> file.txt cat`

- `export OUI="s -lA"` puis `l$OUI`


### Redirections

Test all redirections with files which 
- Already exist
- Do not exist
- Files with no permission to read, write or execute

Test commands (non built in) with redirections
- `cat < Makefile` 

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

## Execution autres fonctions
- `ls > txt` : envoie tous les éléments de ls dans le fichier txt
- `cat < txt`

- `cat | cat | ls` : dans bash on attend d'appuyer 2x sur enter

## Builtins

### cd
- `cd ..` should work

## Test gestion / protection des fd
- Avant d'utiliser un fd, verifier si il est disponible (par exemple si on bloque l'entree ou la sortie standard, il faudrait pouvoir gerer) : isatty(0); -> 0 | 1 -> errno (x2)
- Verifier qu'on close les fd generees par les redirections et les pipes : lsof -c minishell

## Exit status code and error handling

    true
    echo $?
    false
    echo $?

    bash-5.1$ echo < >
    >>bash: erreur de syntaxe près du symbole inattendu « > »
    bash-5.1$ echo $?
    >>2

    bash-5.1$ echo < lol
    >>bash: lol: Aucun fichier ou dossier de ce type
    bash-5.1$ echo $?
    >>1

    bash-5.1$ coucou
    >>bash: coucou : commande introuvable
    bash-5.1$ echo $?
    >>127

    bash-5.1$ ^C
    bash-5.1$ echo $?
    >>130

    bash-5.1$  $? |echo $?
    >>0
    >>bash: 0 : commande introuvable
