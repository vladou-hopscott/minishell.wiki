
***
Welcome to the minishell wiki!

## Minishell docs

### Shell Command Language

https://pubs.opengroup.org/onlinepubs/9699919799/idx/shell.html?fbclid=IwAR1bLxjKo60t3dmsqpSop76TcxuQEBtATU-txE-gCvYU1tiI_-T14xTUgY8

### Découpage des étapes du projet

https://harm-smits.github.io/42docs/projects/minishell

https://www.cs.purdue.edu/homes/grr/SystemsProgrammingBook/Book/Chapter5-WritingYourOwnShell.pdf

Github avec un readme tres documente sur les etapes, les regles dans bash : https://github.com/iciamyplant/Minishell

https://www.lamsade.dauphine.fr/~bnegrevergne/ens/Unix/static/projet.pdf

Vidéo 42 introduction projet minishell : https://elearning.intra.42.fr/notions/minishell/subnotions/minishell/videos/introduction-0b4c7dd3-678b-4c3b-8400-cc0da0f52bb7

### Les redirections | < > << >>

Maîtriser les redirections Bash : https://putaindecode.io/articles/maitriser-les-redirections-shell/

### Man Bash

http://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Redirections


## Pipex docs

https://csnotes.medium.com/pipex-tutorial-42-project-4469f5dd5901


## Structure

https://drive.google.com/file/d/1cU3UctnHD2Mmhc1ymyeFXS8CuwxEa189/view?usp=sharing

t_sh -> t_token *token_lst 
-> conversion entre pipes a une liste chainee de t_cmd struct (redirections pour les fds in/out + indications append/here_doc)
-> char *str is expanded ($ABC is NULL is not found in char **env)
-> each t_cmd struct is executed one by one along liste chainee = enables pipes to dup2() fd_out from previous to fd_in of next t_cmd