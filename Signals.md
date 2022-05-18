Handle ctrl-C, ctrl-D and ctrl-\ which should behave like in bash.
• In interactive mode:
◦ ctrl-C displays a new prompt on a new line.
◦ ctrl-D exits the shell.
◦ ctrl-\ does nothing.

## list of terminal generated signals
- https://unix.stackexchange.com/questions/362559/list-of-terminal-generated-signals-eg-ctrl-c-sigint
- https://superuser.com/questions/343031/sigterm-with-a-keyboard-shortcut

## Useful mans
- overview of signals : https://man7.org/linux/man-pages/man7/signal.7.html
- function signal() : http://manpagesfr.free.fr/man/man2/signal.2.html
- fct sigaction() : http://manpagesfr.free.fr/man/man2/sigaction.2.html

## ctrl-C
See functions rl_on_new_line, rl_replace_line and rl_redisplay to ignore printing of action and display a new line

## ctrl-D
ctrl-D is not a signal, it sends EOF. it has to be processed with the readline() return value https://www.man7.org/linux/man-pages/man3/readline.3.html