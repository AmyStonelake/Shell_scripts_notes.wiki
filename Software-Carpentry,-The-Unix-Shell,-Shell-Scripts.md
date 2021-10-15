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

Now we're going to add some content:
```
$ head -n 15 octane.pdb | tail -n 5
```

