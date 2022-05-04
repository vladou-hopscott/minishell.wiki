# Tricky cases to check

Toujours verifier qu'on est bien sous bash `bash --posix` pour voir le comportement a obtenir

## Parsing

- `export TEST="ls -la"` puis `echo $TEST`, `echo "$TEST"`, `echo "'$TEST'"`, 

- `> file.txt cat`
- Heredocs : `<< $LS cat` different from `<< "$LS" cat`

## Execution

- `cat | cat | ls` : dans bash on attend d'appuyer 2x sur enter