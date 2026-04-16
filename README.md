# Minishell

A miniature shell implementation in C that mimics the behavior of a Unix/Linux shell with support for pipes, redirections, environment variable expansion, and built-in commands.

**Authors:** acan & uarslan

---

## Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Built-in Commands](#built-in-commands)
- [Architecture](#architecture)
- [Signal Handling](#signal-handling)

---

## Overview

Minishell is a simplified shell implementation designed to understand and demonstrate core shell functionality. It processes user input through multiple stages:

1. **Lexing** - Tokenizing input into commands and metacharacters
2. **Expanding** - Variable and environment variable expansion
3. **Parsing** - Building command structures with redirections and pipes
4. **Executing** - Running commands with proper I/O handling

The shell supports:
- Command execution with arguments
- Pipes (`|`) for command chaining
- Input/Output redirections (`<`, `>`, `<<`, `>>`)
- Environment variable expansion (`$VAR`)
- Built-in commands (`exit`, `export`, `env`, `echo`, `cd`, `pwd`)
- Quote handling (single `'` and double `"` quotes)
- Signal handling (Ctrl+C, Ctrl+D)

---

## Project Structure

```
minishell/
├── MAIN/               # Main entry point and signal handling
│   ├── main.c         # Shell loop and initialization
│   ├── signal_init.c  # Signal handlers setup
│   └── errors.c       # Error handling and output
├── LEXER/             # Tokenization phase
│   ├── lexer.c        # Main lexer logic
│   ├── lexer_metachars.c  # Metacharacter parsing
│   ├── lexer_operations.c # Lexer utilities
│   └── lexer_add.c    # Token addition
├── EXPANDER/          # Variable and environment expansion
│   ├── expander.c     # Main expansion logic
│   ├── expander_operations.c # Variable substitution
│   ├── expander_controls.c   # Expansion control flow
│   └── expander_utils.c      # Helper functions
├── PARSER/            # Syntax analysis and command structure building
│   ├── parser.c       # Main parser logic
│   ├── parser_init.c  # Parser initialization
│   ├── parser_operations.c # Parsing utilities
│   ├── file_operations.c   # File I/O handling
│   ├── file_inits.c   # File descriptor initialization
│   └── heredoc.c      # Heredoc (<<) implementation
├── EXECUTER/          # Command execution
│   ├── executer.c     # Main execution engine
│   ├── builtins.c     # Built-in command dispatcher
│   ├── execute_utils.c # Execution utilities
│   ├── fd_utils.c     # File descriptor management
│   ├── export_cmd.c   # Export command
│   ├── export_cmd2.c  # Export utilities
│   ├── echo_cmd.c     # Echo command
│   ├── cd_cmd.c       # Change directory command
│   ├── cd_cmd2.c      # CD utilities
│   └── pwd_cmd.c      # Print working directory command
├── ENV/               # Environment variable management
│   ├── env_get.c      # Environment initialization
│   ├── env_operations.c    # Environment utilities
│   ├── export_operations.c # Export list management
│   └── path_get.c     # PATH parsing
├── EXTRA_UTILS/       # General utilities
│   ├── utils.c        # Common utility functions
│   ├── utils2.c       # Additional helpers
│   └── gnl.c          # Get next line implementation
├── INCLUDES/          # Header files
│   ├── minishell.h    # Main header with struct definitions
│   ├── metachars.h    # Metacharacter constants
│   └── libft/         # Custom C library
└── Makefile          # Build configuration
```

---

## Features

### Command Execution
- Execute external commands with arguments
- Support for absolute and relative paths
- PATH resolution for executable lookup
- Process forking with proper exit code handling

### Pipes
- Chain multiple commands with the pipe operator (`|`)
- Automatic file descriptor management between piped commands
- Support for multiple sequential pipes

### Redirections
- **Input redirection** (`<`): Read from file
- **Output redirection** (`>`): Write to file (truncate)
- **Append redirection** (`>>`): Append to file
- **Heredoc** (`<<`): Read multi-line input until delimiter

### Variable Expansion
- Environment variable expansion (`$VAR`)
- Special variable `$?` for last command exit status
- Variable expansion in double quotes
- No expansion in single quotes

### Built-in Commands
- `exit [code]` - Exit the shell with optional exit code
- `env` - Display all environment variables
- `export [var=value]` - Set environment variables
- `echo [-n] [text]` - Print text with optional newline suppression
- `cd [path]` - Change directory (supports `.`, `..`, `~`)
- `pwd` - Print current working directory

### Quote Handling
- **Single quotes** (`'`): Literal string (no expansion)
- **Double quotes** (`"`): String with variable expansion

### Signal Handling
- **Ctrl+C** (SIGINT): Interrupt current command
- **Ctrl+D** (EOF): Exit shell cleanly
- **Ctrl+\** (SIGQUIT): Quit signal handling

---

## Requirements

- GCC compiler (with `-Wall -Wextra -Werror` flags)
- GNU Readline library (automatically downloaded and compiled)
- POSIX-compliant Unix/Linux system
- Make utility

### System Packages (Ubuntu/Debian)
```bash
sudo apt-get install build-essential curl tar
```

---

## Installation

### Build Minishell

```bash
cd minishell
make
```

This will:
1. Download and compile GNU Readline 8.2
2. Compile the internal libft library
3. Compile all source files
4. Link everything together to create the `minishell` executable

### Clean Build

```bash
# Remove object files and executables
make clean

# Complete cleanup (includes readline)
make fclean

# Rebuild everything
make re
```

---

## Usage

### Starting the Shell

```bash
./minishell
```

The shell prompt will display: `minikshell$ `

### Basic Commands

```bash
# Simple command execution
minikshell$ ls -la

# Command with pipes
minikshell$ cat file.txt | grep "search_term" | wc -l

# Output redirection
minikshell$ echo "Hello World" > output.txt

# Append to file
minikshell$ date >> log.txt

# Input redirection
minikshell$ grep "pattern" < input.txt

# Heredoc
minikshell$ cat << EOF
> This is a heredoc
> Press Enter after 'EOF' to finish
> EOF

# Environment variable usage
minikshell$ echo $HOME
minikshell$ export MY_VAR="value"
minikshell$ echo $MY_VAR

# Change directory
minikshell$ cd /tmp
minikshell$ pwd
minikshell$ cd -

# Exit shell
minikshell$ exit 0
```

### Command Combinations

```bash
# Multiple pipes
minikshell$ cat data.txt | sort | uniq | wc -l

# Redirections with pipes
minikshell$ ls -la | grep ".c" > c_files.txt

# Complex pipeline
minikshell$ find . -name "*.c" | xargs wc -l | sort -rn

# Using variables
minikshell$ export MYDIR="/tmp"
minikshell$ cd $MYDIR
minikshell$ ls -la
```

---

## Built-in Commands

### exit
Terminates the shell with an exit code.

```bash
minikshell$ exit
minikshell$ exit 42
```

### env
Displays all environment variables in the format `VAR=value`.

```bash
minikshell$ env
PATH=/usr/local/bin:/usr/bin:...
HOME=/home/user
SHELL=/bin/bash
...
```

### export
Sets or modifies environment variables. Variables persist during the shell session and are passed to child processes.

```bash
minikshell$ export PATH="/usr/bin:/bin"
minikshell$ export MY_VAR="Hello"
minikshell$ export COUNTER=42

# View export list (without arguments, similar to declare -x)
minikshell$ export
```

### echo
Prints text to standard output.

```bash
minikshell$ echo "Hello World"
Hello World

# Suppress newline
minikshell$ echo -n "No newline"
No newline

# Variable expansion
minikshell$ echo $HOME
/home/user

# Literal output (no expansion)
minikshell$ echo '$HOME'
$HOME
```

### cd
Changes the current working directory.

```bash
# Change to specific directory
minikshell$ cd /tmp

# Change to home directory
minikshell$ cd ~
minikshell$ cd

# Go to parent directory
minikshell$ cd ..

# Go to previous directory
minikshell$ cd -

# Change via environment variable
minikshell$ cd $HOME/Documents
```

### pwd
Prints the current working directory (with real path, not symlink).

```bash
minikshell$ pwd
/home/user/projects/minishell
```

---

## Architecture

### Pipeline Overview

```
Input String
    ↓
LEXER (Tokenization)
    ↓
EXPANDER (Variable Expansion)
    ↓
PARSER (Syntax Analysis)
    ↓
EXECUTER (Command Execution)
```

### Data Structures

#### `t_minishell` (Main Shell Context)
```c
typedef struct s_minishell
{
    t_env         *m_env;        // Environment variables linked list
    t_lexer       *m_lexer;      // Lexer tokens linked list
    t_expander    *m_expander;   // Expanded tokens linked list
    t_parser      *m_parser;     // Parsed commands linked list
    t_export      *m_export;     // Export list
    int           errorcode;     // Last command exit status
    int           cmd_count;     // Number of commands in pipeline
    int           **fd;          // File descriptor array for pipes
    char          **path;        // PATH environment split
    char          *line;         // Current input line
}               t_minishell;
```

#### `t_lexer` (Tokenized Input)
```c
typedef struct s_lexer
{
    char        *command;   // Token string
    int         type;       // Token type (TEXT_NUM, PIPE, IF, OF, etc.)
    struct s_lexer *next;   // Next token
}             t_lexer;
```

#### `t_parser` (Parsed Command)
```c
typedef struct s_parser
{
    char        **command;  // Command with arguments (NULL-terminated)
    char        *heredoc;   // Heredoc content (if applicable)
    int         infile;     // Input file descriptor
    int         outfile;    // Output file descriptor
    pid_t       pid;        // Process ID (after fork)
    t_files     *file;      // Redirection files list
    struct s_parser *next;  // Next command in pipeline
}             t_parser;
```

### Lexer (Tokenization Phase)

The lexer breaks the input string into tokens, identifying:
- **TEXT_NUM (0)** - Regular command/argument text
- **PIPE_NUM (1)** - Pipe operator `|`
- **IF_NUM (2)** - Input redirection `<`
- **OF_NUM (3)** - Output redirection `>`
- **HEREDOC (4)** - Here-document `<<`
- **DOF_NUM (5)** - Append redirection `>>`

Features:
- Handles quoted strings (single and double quotes)
- Preserves quoted content as single tokens
- Separates whitespace-delimited tokens
- Tracks quote context to prevent premature token splitting

### Expander (Variable Expansion Phase)

Expands variables within tokens:
- Processes `$VARIABLE_NAME` patterns
- Handles `$?` (exit status of last command)
- Respects quote context (no expansion in single quotes)
- Handles undefined variables (replaces with empty string)

### Parser (Syntax Analysis Phase)

Builds command structures:
- Validates syntax (no pipes at start/end, no consecutive pipes)
- Creates parser nodes for each command in the pipeline
- Associates redirections with appropriate commands
- Initializes file descriptors for pipe communication
- Handles heredoc special case (reads content until delimiter)

### Executer (Command Execution Phase)

Executes parsed commands:
- Detects built-in commands and dispatches to handlers
- Forks processes for external commands
- Sets up file descriptor redirections
- Manages pipes between processes
- Waits for process completion and captures exit codes
- Handles command not found errors (exit code 127)

---

## Signal Handling

The shell installs signal handlers for interactive usage:

### SIGINT (Ctrl+C)
- During readline: Cancels current input line
- During command execution: Terminates the command
- During heredoc input: Aborts heredoc entry

### SIGQUIT (Ctrl+\)
- Generally ignored

### SIGCHLD
- Manages child process cleanup
- Updates wait status for command tracking

---

## Error Handling

The shell provides clear error messages for common issues:

```bash
minikshell$ unknown_command
minikshell: command not found

minikshell$ ./not_executable
minikshell: Permission denied

minikshell$ cat << 
minikshell: syntax error

minikshell$ exit abc
minikshell: exit: abc: numeric argument required
```

Error codes follow Unix conventions:
- **0** - Success
- **1** - General error
- **127** - Command not found
- **126** - Permission denied

---

## Development Notes

### Memory Management
- Custom memory allocation wrappers ensure cleanup
- All dynamic memory is freed at shell exit
- Lexer, expander, and parser use linked lists for automatic cleanup

### Code Organization
- Modular design with clear separation of concerns
- Each stage (lexer, expander, parser, executer) is independent
- Utility functions grouped in EXTRA_UTILS and ENV directories

### Custom Library (libft)
- Implements standard C library functions
- Includes list manipulation functions for token management
- String processing and memory utilities

---

## Compilation Details

### Compiler Flags
The project uses strict compilation flags:
- `-Wall` - Enable all warnings
- `-Wextra` - Additional warnings
- `-Werror` - Treat warnings as errors

### Dependencies
- **Readline Library** - Provides interactive line editing and history
- **libft** - Internal custom C library functions
- **System libraries** - Standard C library, POSIX system calls

### Linking
```bash
gcc -Wall -Wextra -Werror libft.a src_files -L./readline/lib -I./readline/include -lreadline -o minishell
```

---

## Known Limitations

- Does not implement advanced shell features (job control, backgrounding, etc.)
- Limited set of built-in commands compared to bash/zsh
- No script file support (non-interactive mode)
- No command history persistence between sessions
- No file globbing (wildcards like `*` are not expanded)
- No parameter expansion beyond simple `$VAR`

---

## Testing Suggestions

Test various aspects of the shell:

```bash
# Basic commands
ls
pwd
echo "test"

# Pipes
ls | grep ".c"
cat file.txt | wc -l

# Redirections
echo "data" > test.txt
cat << EOF > file.txt
line 1
line 2
EOF

# Variables
export TEST="hello"
echo $TEST
echo $?

# Built-ins
cd /usr
pwd
cd -
export MY_VAR="value"
env | grep MY_VAR

# Error cases
./nonexistent
badcommand
exit abc
cat <<
```

---

## Future Enhancements

Potential features for extension:
- Job control and background processes (`&`)
- Command history with editing
- File globbing support (`*`, `?`, `[...]`)
- More built-in commands (`unset`, `alias`, `type`)
- Script/file input support
- Advanced parameter expansion
- Here-string (`<<<`)
- Process substitution

---

## References

- [POSIX Shell Specification](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sh.html)
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/)
- [Unix System Calls](https://man7.org/linux/man-pages/)

---

## License

This project was created as an educational exercise at 42 School.

---

**Last Updated:** January 2024
