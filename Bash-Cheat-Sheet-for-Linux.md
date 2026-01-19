> [!NOTE]
> - Bash is case-sensitive.
> - A forward slash (`/`) appended to the end of a name signifies that the item is a directory rather than a file.
>   - Use the command `ls -F` to verify.
> - Any file or directory that starts with a dot (.) is considered hidden.
> - Most Linux/Unix commands allow you to collect multiple single-letter flags under a single hyphen (`-`).
> - Adding `--help` flag after any command will display a built-in manual or "cheat sheet" for a specific command.

* `> mkdir dir_name` # Make a directory (create a folder)
* `> rmdir dir_name` # Removes a directory only if it’s empty
* `> rm -rf path_to_dir` # Delete a directory even if it has files/subfolders
* `> touch file_name` # Creates the file if missing, or updates its timestamps if it exists
* `> echo "any_string_to_be_written" > file_name` # Write (overwrite) a file
* `> echo "any_string_to_be_written" >> file_name` # Append to a file i.e write it in newline
* `> echo 'PS1="> "'  > ~/.bashrc` # Overwrites your entire bash configuration and simplifies your terminal prompt 
* `> mv old_dir_name new_dir_name` # Renames the directory with everything inside it

| Command | Description |
| :---:  | --- |
| `pwd` | Displays the full, absolute path of the directory you are currently in |
| `ls` | list the only visible files and folders inside the directory<br>- Adding `-a` will reveal "hidden" items within a directory |
| `clear` | Completely wipes the text from your current terminal window |
| `cd` | Used to navigate between folders in your file system<br>- `cd [folder_name]`: Moves you forward into a specific directory<br>- `cd ..`: Moves you backward one level to the parent directory<br> - `cd (by itself)`: Instantly returns you to your Home directory from anywhere in the system<br> -  `cd ~`: Also returns you to your Home directory<br> - `cd -`: Moves you back to the previous directory you were in|


| Shortcut | Description |
| :---:  | --- |
| `Ctrl + Alt + T` | Instantly open a new Terminal or Command Prompt window |
| `Ctrl + L` | Clears the visible terminal screen |
