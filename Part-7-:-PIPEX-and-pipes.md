// https://stackoverflow.com/questions/7656549/understanding-requirements-for-execve-and-setting-environment-vars

// char *argv[] = { "/bin/sh", "-c", "env", 0 };

// char	*env[] =
// {
// 	"HOME=/",
// 	"PATH=/bin:/usr/bin",
// 	"TZ=UTC0",
// 	"USER=beelzebub",
// 	"LOGNAME=tarzan",
// 	0
// };

// {"HOME=/root", "PATH=/bin:/sbin", NULL},

// https://jameshfisher.com/2017/02/05/how-do-i-use-execve-in-c/
// https://www.youtube.com/watch?v=6xbLgZpOBi8&ab_channel=CodeVault

// cmd type -a ls
// /usr/bin/ls -l /usr/bin/cat -e

// Access types
// 	R_OK	4		/* Test for read permission.  */
// 	W_OK	2		/* Test for write permission.  */
// 	X_OK	1		/* Test for execute permission.  */
// 	F_OK	0		/* Test for existence.  */

// http://codewiki.wikidot.com/c:system-calls:open

=========================================

./pipex infile "grep H" "wc -w" outfile -> 5 IN FILE

➜  pipex git:(pipes) ✗ < infile grep H | wc -w       
5



## Interesting ressources to understand use of pipes and redirections

- https://stackoverflow.com/questions/47478392/redirection-at-the-end-of-the-pipe-c-shell
- man pipe() : http://manpagesfr.free.fr/man/man2/pipe.2.html AND http://manpagesfr.free.fr/man/man7/pipe.7.html