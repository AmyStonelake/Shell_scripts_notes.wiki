[https://swcarpentry.github.io/shell-novice/06-script/index.html](https://swcarpentry.github.io/shell-novice/06-script/index.html)

Questions

How can I save and re-use commands?

Objectives

1. Write a shell script that runs a command or series of commands for a fixed set of files.

1. Run a shell script from the command line.

1. Write a shell script that operates on a set of files defined by the user on the command line.

1. Create pipelines that include shell scripts you, and others, have written.

Start here:
/home/username/Desktop/shell-lesson-data/molecules

We are going to create a shell script (middle.sh) with the "nano" editor.
```
nano middle.sh
```

Now we're going to add some content. This grabs the last 5 lines from the first 15 lines of the file "octane.pdb".

```
head -n 15 octane.pdb | tail -n 5
```

Now we're going to run the script.

```
$ bash middle.sh
```

**Note about editor programs:** Be sure to use a plain text editor, like nano (Unix) , TextEdit (MacOS) or Notepad (Windows PC) to create text files that you will want to run in a Unix system. Programs like MS Word add extra formatting and characters that will cause problems in a Unix environment. 

Now we're going to modify "middle.sh" to take input from the command line by adding a variable "$1".

```
$nano middle.sh
```

Replace "octane.pdb" with the special variable "$1". 

```
head -n 15 "$1" | tail -n 5
```

Now we can run the script like this:

```
$bash middle.sh octane.pdb
```

and get the same output as before.

Or try a different file as input.

```
$bash middle.sh pentane.pdb
```

**Why do we use double-quotes around arguments?**

In case the file name happens to contain any spaces. 

Now we are going to modify the "middle.sh" script to add more special variables for taking input from the command line.

```
$nano middle.sh
```

Make these changes.

```
head -n "$2" "$1" | tail -n "$3"
```

Let's add some comments to the script to explain its' behavior.

```
$nano middle.sh
```
# Select lines from the middle of a file.
# Usage: bash middle.sh filename end_line num_lines
head -n "$2" "$1" | tail -n "$3"
```





