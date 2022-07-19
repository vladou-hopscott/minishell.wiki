# Still reachable leaks

- What still reachable leaks mean : https://stackoverflow.com/questions/3840582/still-reachable-leak-detected-by-valgrind/3857638#3857638
- IMO they must be dealt with

# Check child processes and fds

- valgrind --track-fds=yes --trace-children=yes ./minishell