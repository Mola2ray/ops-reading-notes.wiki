Readings: Installing Virtualbox with Linux Terminal
Below you will find some reading materials and videos that support today’s topic and the upcoming lecture.

Reading
[Linux command line for beginner](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview): Read parts 1-3. The rest is a how-to guide; skim as time allows.

1. Explain the terms “shell”, “terminal”, “cli”, and “command prompt”. 

First is that when you type a command it appears on the same line as the odd text. That text is there to tell you the computer is ready to accept a command, it’s the computer’s way of prompting you. In fact it’s usually referred to as the prompt, and you might sometimes see instructions that say “bring up a prompt”, “open a command prompt”, “at the bash prompt” or similar. They’re all just different ways of asking you to open a terminal to get to a shell.

On the subject of synonyms, another way of looking at the prompt is to say that there’s a line in the terminal into which you type commands. A command line, if you will. Again, if you see mention of “command line”, including in the title of this very tutorial, it’s just another way of talking about a shell running in a terminal

**Why are these still used today, when we have graphical interfaces?** 

Compared with graphics, text is very light on resources. Even on machines from the 1970s, running hundreds of terminals across glacially slow network connections (by today’s standards), users were still able to interact with programs quickly and efficiently. The commands were also kept very terse to reduce the number of keystrokes needed, speeding up people’s use of the terminal even more. This speed and efficiency is one reason why this text interface is still widely used today.



2. What are the commands to change directories, list the file’s contents and rename/move files?
Each of these tasks required its own program or command: one to change directories (cd), another to list their contents (ls), a third to rename or move files (mv), and so on.


3. What are relative and absolute paths? 
Relative path: That is, the place you end up at depends on your current working directory
Absolute paths: But we have seen two commands that are absolute. No matter what your current working directory is, they’ll have the same effect. The first is when you run cd on its own to go straight to your home directory. The second is when you used cd / to switch to the root directory. In fact any path that starts with a forward slash is an absolute path


**What is special about starting with a ~ (tilde) or a ‘/’ character in the path?**

The “/” directory, often referred to as the root directory, is the base of that unified file system. From there everything else branches out to form a tree of directories and subdirectories


4. Explain what Linux is, using anything except English. Baraka