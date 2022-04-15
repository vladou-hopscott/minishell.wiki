# Summary

## Environment Variables

1. Expressions of form ${VAR} -> expanded with corresponding environment variable
2. Shell needs to -> SET + EXPAND + PRINT environment variables

### Récupérer les variables d'environnement
- à faire au tout début du main ? https://github.com/iciamyplant/Minishell#ii---avant-le-parsing-1
- Créer une structure par variable d'environnement, et les stocker dans une liste chainée ou bien un array ? https://github.com/mathias-mrsn/minishell/blob/master/includes/minishell_s.h

## Wildcards

1. Args of form a*a -> expanded to all files that match in local dir + subdirectories

## Subshells

1. Args between `` (backticks) -> executed
2. Output sent as input to shell