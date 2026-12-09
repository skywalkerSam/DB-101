# [introduction To Databases](https://www.freecodecamp.org/learn/relational-databases-v9/)

w/ freeCodeCamp.org

&nbsp;

## Code Editors & IDEs

### Code Editor

A _code editor_ is **any application that allows you to edit code files**.

- **Visual Studio Code**
  - A **lightweight**, **_open-source_ code editor** by Microsoft that supports a wide range of programming languages and provides features like **debugging**, **syntax highlighting**, and **version control** through _extensions_.
    - Highly **extensible** and can work with **many project types and languages**.
      - Live Server
      - ESLint
      - Prettier
      - Auto Rename Tag
      - Better Comments
      - Code Spell Checker
      - Error Lens
      - Pretty TypeScript Errors
      - Indent Rainbow
      - Colorize

  `Note`: You can download the PDF of _keyboard shortcuts_ for your specific operating system by going to the `Help` menu on the top left corner, and clicking `Keyboard Shortcuts Reference`.

- **Sublime Text**
  - For a **fast** and **versatile editing experience**, _Sublime Text_ offers _a sleek interface_ and support for a wide range of programming languages through customizable **syntax highlighting** and **plugins**.

- **Notepad++**
  - Windows users can also use _Notepad++_, **a free**, **open-source text and source code editor** that offers **syntax highlighting**, **code folding**, and a range of **plugins** to enhance productivity and customization.

&nbsp;

#### _Cloud-based_ Editor

A _cloud-based_ editor is an online tool that allows users to **write**, **edit**, and **manage** code or text directly **through a web browser** without needing to install software locally.

- **Replit**
  - An _online platform_ that provides a **collaborative environment** for coding, allowing users to **write**, **run**, and **share code** in various programming languages directly from a web browser.

- **GitHub Codespaces**
  - A _cloud-based development environment_ that provides instant access to **a fully configured code editor** and **development tools** directly from GitHub, enabling seamless coding and collaboration.

- **StackBlitz**
  - Another _cloud-based editor_ that runs directly in the browser and lets you **build**, **test**, and **share** web projects without any local setup.

&nbsp;

### IDE

An _IDE_, or _integrated development environment_, is **a full application that allows you to compile**, **run**, and **debug** your code while you edit it.

- **Visual Studio**
  - An _integrated development environment_ by Microsoft that provides **a comprehensive suite of tools for building**, **debugging**, and **deploying** applications across various platforms.

- **Xcode**
  - An _integrated development environment_ by Apple designed for **creating**, **coding**, and **debugging** applications for _macOS_, _iOS_, _watchOS_, and _tvOS_.

- **Android Studio**
  - Developed by Google, is an _integrated development environment_ specifically designed for **building**, **debugging**, and **testing** _Android_ applications.

&nbsp;

_Code editors_ focus primarily on the **text contents** of the _file_, whereas the _IDEs_ expose various **tools to manage your code**.

&nbsp;

## Bash Fundamentals

### The Command Line

A basic text interface where users type commands.

CLIs _usually_ exist within a terminal.

### Terminal

The application that provides access to the command line.

- Windows
  - Microsoft Terminal

- Mac
  - Terminal
  - iTerm2

- Linux
  - gnome-terminal
  - ptyxis
  - yakuake

### Terminal Emulator

Offers **additional features** and **functionalities** to a terminal.

- kitty
- terminator
- tmux (multiplexer)
- Ghostty

### Shell

interprets the commands entered into a terminal or a command line.

- bash
- zsh
- Powershell
- fish

&nbsp;

`Note`: All these terms are used interchangibily.)

&nbsp;

## Basic Keyboard Shortcuts

For _Linux_ and _macOS_, which can both trace their roots to **Unix**, many of these shortcuts will be the same.

But for _Windows_, there will be some differences.

&nbsp;

### Arrow Keys

These two keys (_Up Arrow key_ & _Down Arrow key_) allow you to quickly **cycle through the commands you've previously run**.

- To run the **last executed command** once again, use two exclamation points (`!!`).

- To run a specfic _command_ you've executed in the past, type `history`, and run the number associated with that paticular _command_ along with one exclamation point (`!`).
  - `!6`
  - `!9`
  - `!69`

&nbsp;

### The `Tab` Key

The `Tab` key can be used to **fill in the rest of the suggestion**, quickly populating your command line with the full syntax.

However, suggestions will vary from shell to shell.

- if you're using `zsh`, you can install `zsh-autosuggestions` for better suggestions.

&nbsp;

### `Control + L`

To clear the terminal.

You can also type `clear` to clear the terminal.

- if you're using _command prompt_ for some reason, you can type `cls` to clear the screen.

&nbsp;

### `Control + C`

This will **terminate execution** of the currently running _command_ and create a _new prompt_.

- For _PowerShell_ users, `Control + C` is also used to copy text - and will only work to terminate a process when the context is not ambiguous (such as when there is no text selected to copy).

`NOTE`: inside _linux_ terminals, you must use `Control + Shift + C` to **copy text** from the terminal to the clipboard. And `Control + Shift + V` to paste.

&nbsp;

### `Control + Z` & `fg` (\*nix based terminals only)

There may be times when you need to _multitask_, allowing a process or command to run in the background while you work on another.

Pressing `Control + Z` places the current process in a background task and returns you to the command line, where you can continue your work.

When you need to shift focus back to the background task, you can use `fg` to restore it.

- However, in some operating systems like _fedora_, it tends to **suspend** the process instead.

&nbsp;

### `Control + D`

To exit the terminal.

- Or you can just type `exit`

&nbsp;

For more shortcuts, read the documentation for your particular OS/Application.

&nbsp;

## Basic Bash Commands

Bash stands for **Bourne Again SHell**, and is arguably the _most common shell_ you will encounter in _Unix-like_ environments.

- `pwd`: Prints the **current working directory** to the terminal.
  - The "working directory" refers to the directory the terminal is currently _pointed at_.

&nbsp;

- `cd`: Allows you to **change directories**.

  ```bash
  cd ./to-another-folder
  ```

  - The single dot(`.`) represents the current directory.

  - You can use the double-dot (`..`) syntax to **move up to the parent** directory.
    - `../..`: Go back 2 directories.
    - `../../..`: Go back 3 directories.

  - You can use dash (`-`) to **go back** to the previous working directory.

  - You can specify an **absolute path**, prefixed with a forward slash (`/`)
    - Or a **relative path** with _no prefix_.

  - `~`: Represents the **home** folder.

&nbsp;

- `ls`: **Lists the contents** of your _current working directory_.
  - `-a` Flag: To see **hidden files**.

    ```bash
    ls -a
    ```

  - `-l` Flag: To see files and folder in a **long list format**.

    ```bash
    ls -l
    ```

    Or,

    ```bash
    ls -la
    ```

&nbsp;

- `find`: To view the current folder **structure**.

  ```bash
  find
  ```

  - To view the structure of a specific folder.

    ```bash
    find folder-name
    ```

  - To find a specific file or folder by its name.

    ```bash
    find -name file-or-folder-name
    ```

  - Search for files by name _pattern_.

    ```bash
    find . -name "*.txt"
    ```

    - `*` is a wildcard for _all_.

  `NOTE:` You can also use `locate` or `plocate` to search for files and folders.

  `NOTE:` Use `tree` for a better looking structure.

&nbsp;

- `more`: Display file contents **one screen at a time**, with _limited backward scrolling_ and _basic navigation_.

  ```bash
  more Readme.md
  ```

  - Use the Spacebar key to see more.
  - Press `q` to quit.

&nbsp;

- `less`: View file contents **one page at a time** with _navigation_ options, including _scrolling_ backward and _searching_.

  ```bash
  less Readme.md
  ```

  - Use the Spacebar key to see more.
  - Press `q` to quit.

&nbsp;

- `cat`: Show the **entire file content at once** without scrolling or navigation.

  ```bash
  cat Readme.md
  ```

  - Useful for smaller files.

&nbsp;

- `mkdir`: **Creates a new directory**/folder.

  ```bash
  mkdir directory-one
  ```

  - To create a new directory inside an existing directory.

    ```bash
    mkdir existing-dir/new-dir-name
    ```

&nbsp;

- `rmdir`: Remove an empty directory.

  ```bash
  rmdir directory-one
  ```

&nbsp;

- `touch`: **Creates a new file**.

  ```bash
  touch Readme.md
  ```

  - To create a file inside an existing directory.

    ```bash
    mkdir existing-dir/new-file-name
    ```

&nbsp;

- `mv`: Allows you to **move a file** _or_ **directory** (_rename_, too.)
  - it takes the _old file name_ followed by the _new file name_.

    ```bash
    mv redme.md Readme.md
    ```

    Or,

    ```bash
    mv old-folder to-the-new-folder
    ```

&nbsp;

- `cp`: To **copy a file** _or_ **directory** to a new location.
  - it takes the _file name_ followed by _a path to the new location_.

    ```bash
    cp this-file ./to-this-folder
    ```

    Or,

    ```bash
    cp this-file ../to-a-parent-folder
    ```

  - `-r` Flag (recursively): Use this flag to ensure that every single file is copied.

&nbsp;

- `rm`: Allows you to **remove a file** (_delete_).

  ```bash
  rm Readme.md
  ```

  - `-r` Flag (recursively): **Removes a directory** along with its contents.

    ```bash
    rm -r this-folder
    ```

  - `-f` Flag (forcefully): Sometimes a _file_ or _folder_ _might be protected_, and you'll need to include this flag in order to remove a _file_ or _directory_.

  `NOTE`: Use `rm -fr` **very carefully!!**

&nbsp;

- `echo`: Bash equivalent of a `console.log()` _or_ the `print()` function.
  - it takes a _string argument_, wrapped in quotes, and prints it to the terminal.

  - `>` Symbol: it allows you to _specify a filename_ to **create or overwrite with the new string**.

    ```bash
    echo "i, existed." > readme.md
    ```

    - `>>` Symbol: Use it to **append to a file**.

&nbsp;

- `man`: To see the **manual** for nearly any command.

  ```bash
  man whoami
  ```

  - Press `q` to quit.

&nbsp;

- `--help` Flag: For **quick help** with any command.

  ```bash
  whoami --help
  ```

&nbsp;

## Command Options & Flags

Options, or flags, are **special arguments** you can pass to a command that **affect the way it behaves**.

The two terms are used _interchangeably_.

- Though "flags" tends to be used more specifically for options that serve as an _on/off_ toggle.

&nbsp;

### Command Options

Options are typically prefixed with one(`-`) or two hyphen (`--`) symbols, which helps provide a visual distinction between an **option** and an **argument**.

&nbsp;

#### Long Form Syntax(`--`)

Many applications, such as `ls`, accept a `--version` flag, which prints the current version of the application to the terminal instead of running the application's commands.

Many applications also offer a `--help` flag, which prints instructions on how to use the application.

&nbsp;

#### The Short Form Syntax(`-`)

The _one-hyphen_, or "_short-form_", syntax typically **uses options that are _a single letter_**.

- For example, the `-a` flag with `ls` _lists all files_, including hidden files that start with a dot (`.`), like `.env`.

The advantage of these short options is that you can **chain multiple flags together**.

instead of `ls --all --human-readable --size` you can use the single letters all at once with `ls -ahs`.

&nbsp;

#### Passing Values to Command Options

Some options expect a value to be passed to them.

How you pass that value _depends_ on whether the option **_requires_ a value**, _or_ only **accepts one _optionally_**.

&nbsp;

When a _short-form_(`-`) option **requires** a value, you typically _separate the value_ with a space(` `).

- For example, here is the _short-form_ option for setting the `width` of the `ls` result:

  ```bash
  ls -w 50
  ```

&nbsp;

When a _long-form_(`--`) option **requires** a value, GNU tools like ls accept the value **either** after an equal(`=`) symbol, _or_ separated by a space(` `).

- Both of these commands set the same width:

  ```bash
  ls --width=50

  ls --width 50
  ```

&nbsp;

Some _long-form_(`--`) options only accept a value **optionally**.

For these, the **value must be attached to the option** with an equal(`=`) symbol.

- For example, the `--color` option of `ls` can be used on its own, _or_ with a value that includes or excludes colors:

  ```bash
  ls --color=never
  ```

  - if you wrote `ls --color never` instead, `ls` would treat `never` as a **positional argument**, the name of a file to list, rather than as the _value_ of `--color`.

This distinction is important to know, to **avoid passing an _option value_ as a _positional argument_** by _mistake_.

&nbsp;

if you are ever unsure, remember you can usually use the `--help` flag to see the expected syntax for options.

Or, just use the equal(`=`) symbol to pass in the _option value_ in _long-form_(`--`) options.

&nbsp;

## System Language & Keyboard Settings

Many programming tools expect commands to use standard **English keyboard characters**.

in _Bash_ and _PostgreSQL_, this is especially important for symbols like semicolons (`;`), quotation marks, slashes, and other special characters.

if your operating system or keyboard layout uses a _non-English_ language configuration, some characters may behave differently than expected.

This can lead to confusing errors when entering SQL commands or terminal commands.

Characters to look out for:

```pseudo
; : / \ | ' " $ { } [ ] ( )
```

Switch to the **English (US)** keyboard layout for a frictionless experience.

`NOTE:` Some non-English layouts treat characters like `'` and `"` as **dead keys**, meaning they wait for a _follow-up_ keystroke instead of typing immediately.

&nbsp;

##

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;
