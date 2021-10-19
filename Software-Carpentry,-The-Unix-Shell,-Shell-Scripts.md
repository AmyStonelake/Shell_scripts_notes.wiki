[https://swcarpentry.github.io/shell-novice/06-script/index.html](https://swcarpentry.github.io/shell-novice/06-script/index.html)

**Questions**

How can I save and re-use commands?

**Objectives**

1. Write a shell script that runs a command or series of commands for a fixed set of files.

1. Run a shell script from the command line.

1. Write a shell script that operates on a set of files defined by the user on the command line.

1. Create pipelines that include shell scripts you, and others, have written.

**Start here:/home/username/Desktop/shell-lesson-data/molecules**

We are going to create a shell script (middle.sh) with the "nano" editor.

```
$ nano middle.sh
```

Now we're going to add some content. Type this into the "nano" window you've opened up.

```
head -n 15 octane.pdb | tail -n 5
```

This grabs the last 5 lines from the first 15 lines of the file "octane.pdb".
Now we're going to run the script.

```
$ bash middle.sh
```

(OUTPUT)

How can we determine if we've produced the correct output? (look at the first 15 lines of octane.pdb)

**Note about editor programs:** Be sure to use a plain text editor, like nano (Unix) , TextEdit (MacOS) or Notepad (Windows PC) to create text files that you will want to run in a Unix system. Programs like MS Word add extra formatting and characters that will cause problems in a Unix environment. 

Now we're going to modify "middle.sh" to take input from the command line by adding a variable "$1".

```
$ nano middle.sh
```

Replace "octane.pdb" with the special variable "$1". 

```
head -n 15 "$1" | tail -n 5
```

Now we can run the script like this:

```
$ bash middle.sh octane.pdb
```

(OUTPUT)

and get the same output as before.

Or try a different file as input.

```
$ bash middle.sh pentane.pdb
```
(OUTPUT)

**Why do we use double-quotes around arguments?**

In case the file name happens to contain any spaces. 

Now we are going to modify the "middle.sh" script to add more special variables for taking input from the command line.

```
$ nano middle.sh
```

Make these changes.

```
head -n "$2" "$1" | tail -n "$3"
```


and run it like this.

```
$ bash middle.sh pentane.pdb 15 5
```

What is this script doing? (ask the class)

Let's add some comments to the script to explain its' behavior.

```
$ nano middle.sh
```
Add this.

```
# Select lines from the middle of a file.
# Usage: bash middle.sh filename end_line num_lines
head -n "$2" "$1" | tail -n "$3"
```

Comments start with the pound sign "#" (or hash tag for the kids). They are not read when the program is run.

(OUTPUT)

**We will create a new script to process many files.** 

Type this at the command line. It is doing a word count of all ".pdb" files and sorting them by the number of lines. 

```
$ wc -l *.pdb | sort -n
```

We'll create a new script using the special variable "$@" to capture all the file names that are input.

```
$ nano sorted.sh
```
Here's the content. 

```
# Sort files by their length.
# Usage: bash sorted.sh one_or_more_filenames
wc -l "$@" | sort -n
```

Now run the "sorted.sh" script at the command line.

```
$ bash sorted.sh *.pdb ../creatures/*.dat
```

So we are sorting all the ".pdb" files, and going up one directory (..), then into the creatures directory, and sorting all the "*.dat" files just like we did with the ".pdb" files. 

Output

```
9 methane.pdb
12 ethane.pdb
15 propane.pdb
20 cubane.pdb
21 pentane.pdb
30 octane.pdb
163 ../creatures/basilisk.dat
163 ../creatures/minotaur.dat
163 ../creatures/unicorn.dat
596 total
```

**First Exercise: List Unique Species**

1. To loop over all the files, we'll need a "for" loop.

```
for file in filename
do
something
done
```

2. To take in all values at the command line, use "$@".

```
for file in "$@"
```

3. To produce the unique species in "animals.txt". 

```
cut -d, -f 2 $file | sort | uniq
```

4. The "echo" statement is optional.

```
for file in $@
do
	echo "Unique species in $file:"
	# Extract species names
	cut -d , -f 2 $file | sort | uniq
done
```

**Second Exercise: Why Record Commands in the History Before Running Them?**

**Nelle's Pipeline: Creating a Script**

**Third Exercise: Variables in Shell Scripts**

**Fourth Exercise: Find the Longest File with a Given Extension**

**Fifth Exercise: Script Reading Comprehension**

**Sixth Exercise: Debugging Scripts**

**Key Points**

1. Save commands in files (usually called shell scripts) for re-use.

1. bash [filename] runs the commands saved in a file.

1. $@ refers to all of a shell script’s command-line arguments.

1. "$1", "$2", etc., refer to the first command-line argument, the second command-line argument, etc.

1. Place variables in quotes if the values might have spaces in them.

1. Letting users decide what files to process is more flexible and more consistent with built-in Unix commands.





