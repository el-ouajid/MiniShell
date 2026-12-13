# MiniShell

A Unix shell in C built as a collaborative 42 project. It reads and tokenizes commands, expands environment variables, and executes external programs and built-ins.

## Build and run

On Linux, install a C compiler, Make, and the GNU Readline and ncurses development libraries. On Debian or Ubuntu, the package names are `build-essential`, `libreadline-dev`, and `libncurses-dev`.

```sh
make -C minishell
./minishell/minishell
```

Type these commands at the MiniShell prompt to try a built-in, a pipeline, and a redirection:

```sh
pwd
echo hello world | wc -w
echo hello > /tmp/minishell-demo.txt
cat /tmp/minishell-demo.txt
exit
```

## Code tour

- [Parsing](minishell/parsing/) handles tokenization, quoting, and environment expansion.
- [Execution](minishell/execution/) handles processes, pipes, redirections, heredocs, and signals. Built-ins include `cd`, `echo`, `env`, `exit`, `export`, `pwd`, and `unset`.
- [Commit history](https://github.com/el-ouajid/MiniShell/commits/main/) records contributions to the collaborative project.
