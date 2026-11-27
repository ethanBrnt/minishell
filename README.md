# Minishell — Interpréteur de Commandes Unix

Création d'un shell Unix inspiré de `bash` en langage **C**, gérant l'analyse lexicale, l'exécution de pipelines complexes, les redirections et les signaux POSIX.

### Fonctionnalités principales
- **Parsing & Expansion :** tokenisation, gestion des quotes simples et doubles, expansion des variables d'environnement (`$VAR`) et du code de retour (`$?`).
- **Exécution & Redirections :** création de processus (`fork`, `execve`), pipes multiples (`pipe`, `dup2`), redirections d'entrée/sortie (`<`, `>`, `>>`) et *heredoc* (`<<`).
- **Commandes internes (Built-ins) :** `echo` (`-n`), `cd`, `pwd`, `export`, `unset`, `env`, `exit`.
- **Signaux :** gestion interactive de `SIGINT` (`Ctrl+C`), `SIGQUIT` (`Ctrl+\`) et `EOF` (`Ctrl+D`).

### Compilation & Lancement

```bash
make
./minishell
```

### Stack
<kbd>C</kbd> <kbd>Syscalls POSIX</kbd> <kbd>fork / execve / pipe</kbd> <kbd>Signaux</kbd> <kbd>Makefile</kbd>
