# Tricky cases to check

Toujours verifier qu'on est bien sous bash `bash --posix` pour voir le comportement a obtenir

## Syntax errors

### NO ERRORS
- starting with redirection : no error 
`> file.txt`, `< file.txt`, `<< file.txt`, `>> file.txt` : in bash, no error
- starting with pipe generates error : ` | echo coucou` 
- `| >`, `| <`, `| >>`, `| <<` : no error

### 2nd stack of errors
- redirection followed by pipe => error 
- `< |`, `> |`, `>> |`, `<< |` : error
- 2 pipes qui s'enchainent : error `| |`
msg : `bash: syntax error near unexpected token `|'`

### 3rd stack of errors
- redirection without any string afterwards => error
- `echo < `, `echo >`, `echo >> `, `echo << ` : error
msg : `bash: syntax error near unexpected token `newline'`

### 4th stack of errors
- redirection following another redirection => error
- msg : depends on the 2nd redirection token
- `echo < >>`, `echo > >>`, `echo >> >>`, `echo << >>` : all have same error msg : bash: syntax error near unexpected token `>>'

## Parsing

- `export TEST="ls -la"` puis `echo $TEST`, `echo "$TEST"`, `echo "'$TEST'"`, 

- `> file.txt cat`
- Heredocs : `<< $LS cat` different from `<< "$LS" cat`

## Execution

- `cat | cat | ls` : dans bash on attend d'appuyer 2x sur enter

## Test gestion / protection des fd
- Avant d'utiliser un fd, verifier si il est disponible (par exemple si on bloque l'entree ou la sortie standard, il faudrait pouvoir gerer) : isatty(0); -> 0 | 1 -> errno (x2)
- Verifier qu'on close les fd generees par les redirections et les pipes : lsof -c minishell



