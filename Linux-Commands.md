### Common Unix Shell / Linux Commands

Unix shell or Linux commands are essential tools for interacting with your system's operating system. Here are some basic commands to get you started:

```
* `ls` : Lists the files and directories in the current directory.
  
  ```sh
  ls
  ```

* `pwd` : Displays the current working directory.
  
  ```sh
  pwd
  ```

* `cd` : Changes the current directory.
  
  ```sh
  cd /path/to/directory
  ```

* `cat` : Concatenates and displays the content of files.
  
  ```sh
  cat filename
  ```

* `mv` : Moves or renames files and directories.
  
  ```sh
  mv oldfilename newfilename
  ```

* `cp` : Copies files and directories.
  
  ```sh
  cp sourcefile destinationfile
  ```

* `mkdir` : Creates a new directory.
  
  ```sh
  mkdir newdirectory
  ```

* `rm` : Removes files or directories.
  
  ```sh
  rm filename
  ```
  To remove a directory and its contents:
  
  ```sh
  rm -r directoryname
  ```

* `wc` : Prints newline, word, and byte counts for each file.
  
  ```sh
  wc filename
  ```

* `sort -n` : Sorts lines of text files numerically.
  
  ```sh
  sort -n filename
  ```

* `head -n` : Outputs the first `n` lines of a file.
  
  ```sh
  head -n 10 filename
  ```
```

### Operators

Operators are used to manipulate data and files in Unix/Linux.

```
* `>` : Redirects the output of a command to a file, overwriting the existing content.
  
  ```sh
  command > outputfile
  ```

* `|` : The pipe operator, used to pass the output of one command as input to another command.
  
  ```sh
  command1 | command2
  ```
```
