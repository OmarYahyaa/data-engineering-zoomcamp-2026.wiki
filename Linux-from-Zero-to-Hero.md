---
### Quick rules (Bash/Linux)

 
 - Bash is case-sensitive `A` ≠ `a`.
 - Linux (and macOS) uses the forward slash (`/`) as the separator between directories in a file path, while Microsoft Windows traditionally uses the backslash (`\`).
 - A forward slash (`/`) appended to the end of a name signifies that the item is a directory rather than a file.
   - Use the command `ls -F` to verify.
 - Any file or directory that starts with a dot (.) is considered hidden.
 - Most Linux/Unix commands allow you to collect multiple single-letter flags under a single hyphen (`-`).
 - Adding `--help` flag after any command will display a built-in manual or "cheat sheet" for a specific command.
---
### Commands Cheat Sheet

| Command | Description |
| ---  | --- |
| `whoami` | Displays the username of the person currently logged into the shell session |
| `hostname` | Displays the name of the computer or server you are currently using |
| `pwd` | Displays the full, absolute path of the directory you are currently in |
| `ls` | list the only visible files and folders inside the directory<br>- `-a` will reveal "hidden" items within a directory<br>- `-l` displays detailed information about each file and directory in a structured table rather than just a simple list of names |
| `clear` | Completely wipes the text from your current terminal window |
| `cd` | Used to navigate between folders in your file system<br>- `cd [folder_name]`: Moves you forward into a specific directory<br>- `cd ..`: Moves you backward one level to the parent directory<br>- `cd .`: Moves you into the current directory<br> - `cd (by itself)`: Instantly returns you to your Home directory from anywhere in the system<br> -  `cd ~`: Also returns you to your Home directory<br> - `cd -`: Moves you back to the previous directory you were in|
| `type -a [command]` | Identifies the nature of a command—whether it is an alias, a shell built-in, a function, or a standalone executable file on your disk |
| `man [command]` | Opens the official, comprehensive reference manual for any command. It is much more detailed than `--help` |
| `history` | Displays a numbered list of your past commands, allowing you to recall, reuse, or edit them without retyping<br> - `-c`: Clears the entire history list for the current session |
| `mkdir [folder_name]` | Creates a single folder in your current directory<br>- `mkdir [folder1] [folder2]`: Creates multiple folders at once by separating names with a space<br>- `-p` (Parents): This is the most powerful flag for mkdir. It allows you to create a "nested" path of folders all at once<br>- `-v` (Verbose): Prints a message to the screen for every folder it creates, confirming the action was successful<br>- You can create a directory starting with a dot to make it a hidden directory |
| `touch [file_name]` | Creates the file if missing, or updates its timestamps if it exists |
| `rm [filename]` | Deletes a single file<br>- `-rf`: A powerful and dangerous combination used to delete a directory and all its contents |
| `rmdir [dir_name]` | Removes a directory only if it’s empty |
|  |  |

> [!WARNING]
> In Linux, there is typically no Trash or Recycle Bin when using this command. Once you run `rm`, the data is generally unrecoverable.

> [!TIP]
> Use `rm -i` for confirmation before every deletion. This is highly recommended to prevent accidental data loss. 

|  |  |
| ---  | --- |
| `cat [filename.txt]` | Primarily used to read the content of files and print them directly to the terminal screen (standard output)<br>- `cat > [newfile.txt]`, then type your content. Press `Ctrl + D` to save and exit<br>- `cat >> [existingfile.txt]` to start typing text that will be added to the end of the file without deleting current data<br>- `cat [file1 file2] > [merged_file.txt] combines several files into a new one` |
| `echo "Welcome Habibi"` | Display any string to the screen<br>- Use the `>` operator to save text into a file. If the file exists, it will be wiped and replaced<br>- Use the `>>` operator to add text to the bottom of a file without deleting the current content<br>- You can quickly empty a file by echoing nothing into it: `echo "" > [file.txt]` |
| `sudo [command]` | Allows a permitted user to execute a command with the security privileges of the Superuser (also known as the root user) |
| `cp` | Stands for "Copy." It is used to create a duplicate of a file or directory in a new location while keeping the original version intact<br>- Copy a file: `cp [source.txt] [destination.txt]` (This creates a second file with the new name)<br>- Copy to another folder: `cp [file.txt] [Documents/]` (This places a copy of the file inside the Documents folder)<br>- Copy and Rename: `cp [file.txt] [Documents/new_name.txt]` (Copies the file into a new folder and changes its name at the same time)<br>- `-r` (Recursive): Essential for copying directories.  |
| `which [command]` | Used to identify the exact file system location of an executable program |
---
### Shortcut Cheat Sheet

| Shortcut | Description |
| ---  | --- |
| `Up Arrow (↑)` | Scrolls backwards through your history (shows the most recent command first) |
| `Ctrl + A` | Instantly moves your cursor to the beginning of the line you are currently typing |
| `Ctrl + E` | Instantly moves your cursor to the very end of the current line |
| `Ctrl + K` | Deletes (or "kills") all text from the current cursor position to the end of the line |
| `Tab` | Automatically completes the names of commands, files, or directories as you type |
| `Ctrl + L` | Clears the visible terminal screen |
| `Ctrl + Alt + T` | Instantly open a new Terminal or Command Prompt window |
| `Ctrl + L` | Clears the visible terminal screen |
| `Ctrl + D` | - It tells a program that you have finished entering data<br>- Log you out of the current shell session or close the terminal window entirely |

---


