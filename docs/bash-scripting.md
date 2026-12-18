---
title: "Bash scripting"
description: "Shebangs, operators, lists, loops and variables."
---

# Bash scripting

Shebangs, operators, lists, loops and variables.

## The shebang line

For example, the following shebang line tells the operating system to use the Bash shell to run the script:

```bash
#!/bin/bash
```

The shebang line is a very important part of a script. If it is not present, the operating system will not know how to run the script.

The shebang line is also known as a hashbang line because of the # character that appears at the beginning of the line. The # character is used in Unix-like operating systems to mark a line as a comment. However, in the case of a shebang line, the # character is not interpreted as a comment. It is used to tell the operating system which interpreter to use.

The shebang line is a very useful feature of Unix-like operating systems. It makes it easy to run scripts without having to know the specific interpreter that is required.

## Comparison operators

**Explanations of these operators:**

- = : Checks if two strings are equal. For example, the following expression will evaluate to True:
- "hello" = "hello"
- != : Checks if two strings are not equal. For example, the following expression will evaluate to True:
- "hello" != "world"
- -eq : Checks if two integers are equal. For example, the following expression will evaluate to True:
- 10 -eq 10
- -ne : Checks if two integers are not equal. For example, the following expression will evaluate to True:
- 10 -ne 11
- -gt : Checks if one integer is greater than another. For example, the following expression will evaluate to True:
- 0 -gt 9
- -lt : Checks if one integer is less than another. For example, the following expression will evaluate to True:
- 10 -lt 11
- -d /path_to/directory : Checks for existence of a directory. For example, the following expression will evaluate to True if the directory "/tmp" exists:
- -d /tmp
- -f /path_to/file : Checks for existence of a file. For example, the following expression will evaluate to True if the file "/tmp/myfile.txt" exists:
- -f /tmp/myfile.txt

## Your first script

The required boiler plate line to add to the top of a bash script so that your computer knows it's a bash script is:

```bash
#!/bin/bash
```

This line tells the computer that the file is a bash script and that it should be executed using the bash shell.

Here is an example of a bash script with the required boiler plate line at the top:

```bash
#!/bin/bash
# This is a simple bash script that prints "Hello, world!"
echo "Hello, world!"
```

This script will print the following output to the console:

```bash
Hello, world!
```

## Lists and arrays

In bash, a list is a sequence of values that are enclosed in square brackets. For example, the following is a list of three strings:

```bash
["a", "b", "c"]
```

You can access the individual values in a list by using their index. The index starts at 0, so the first value in the list is at index 0, the second value is at index 1, and so on. For example, the following command will print the first value in the list:

```bash
echo "${list[0]}"
```

This will print the following output:

```bash
a
```

You can also use the for loop to iterate over a list. The following command will print each value in the list, one per line:

```bash
for i in "${list[@]}"; do
echo $i
done
```

This will print the following output:

```bash
a
```

b c

In bash, you can also create variables that contain lists. To do this, you use the declare keyword. For example, the following command will create a variable called my_list that contains the list of strings ["a", "b", "c"]:

```bash
declare -a my_list=( "a" "b" "c" )
```

You can then access the values in the list using the variable name. For example, the following command will print the first value in the list:

```bash
echo "${my_list[0]}"
```

This will print the following output:

```bash
a
```

You can also use the for loop to iterate over a list that is stored in a variable. The following command will print each value in the list, one per line:

```bash
for i in "${my_list[@]}"; do
echo $i
done
```

This will print the following output:

```bash
a
```

b c

## Command lists (&& and ||)

In shell scripting, a list is a sequence of commands that are executed sequentially. Lists allow you to control the flow of execution and perform multiple operations based on certain conditions. There are two types of lists: AND lists and OR lists.

1. AND Lists:
   - Syntax: `command1 && command2`
   - The commands in an AND list are executed sequentially.
   - The subsequent command (`command2`) is executed only if the preceding command (`command1`) succeeds (returns a zero exit status).
   - If any command in the list fails (returns a non-zero exit status), the subsequent commands are not executed.

2. OR Lists:
   - Syntax: `command1 || command2`
   - The commands in an OR list are executed sequentially.
   - The subsequent command (`command2`) is executed only if the preceding command (`command1`) fails (returns a non-zero exit status).
   - If any command in the list succeeds (returns a zero exit status), the subsequent commands are not executed.

Lists are commonly used in conditional statements and control structures to perform different actions based on the success or failure of preceding commands.

**Example:**

```bash
# AND list example
command1 && command2 && command3

# OR list example
command1 || command2 || command3
```

In the above examples, `command2` and `command3` are executed only if `command1` succeeds in the case of an AND list, or if `command1` fails in the case of an OR list.

## Wildcards and variables

Yes, in bash, the symbols @ and * can be used to represent all. For example, the following command will print the names of all files in the current directory:

```bash
ls *
```

This will print the following output:

```bash
file1
```

file2 file3

You can also use the @ symbol to represent all the files in a list. For example, the following command will print the names of all the files in the list my_list:

```bash
ls "${my_list[@]}"
```

This will print the same output as the previous command.

The * symbol can also be used to represent all the files in a directory that match a certain pattern. For example, the following command will print the names of all the files in the current directory that end in .txt:

```bash
ls *.txt
```

This will print the following output:

```bash
file1.txt
```

file2.txt file3.txt

Yes, the dollar sign ($) is used to access a variable in bash. For example, if you have a variable called my_variable that is set to the value "hello", then the following command will print the value of the variable:

```bash
echo $my_variable
```

This will print the following output:

```bash
hello
```

You can also use the dollar sign to access the value of a variable in a command. For example, the following command will create a new file called hello.txt and write the value of the variable my_variable to the file:

```bash
echo $my_variable > hello.txt
```

This will create a new file called hello.txt in the current directory and write the value of the variable my_variable to the file.

## Indexes and ranges

In bash, an index is a number that is used to access a value in a list. The index starts at 0, so the first value in the list is at index 0, the second value is at index 1, and so on. For example, if you have a list called my_list that contains the values "a", "b", and "c", then the following command will print the first value in the list:

```bash
echo "${my_list[0]}"
```

This will print the following output:

```bash
a
```

You can also use the for loop to iterate over a list and access the values in the list by their index. The following command will print each value in the list, one per line:

```bash
for i in "${my_list[@]}"; do
echo $i
done
```

This will print the following output:

```bash
a
```

b c

To convert the range 0..5 to a list 0-5, you can use the following bash command:

```bash
list=(0 1 2 3 4 5)
```

This will create a list called list that contains the values 0, 1, 2, 3, 4, and 5.

You can also use the following bash command to create a list from a range:

```bash
list=( $(seq 0 5) )
```

This will create a list called list that contains the values 0, 1, 2, 3, 4, and 5.

## Loops over files

Both scripts below create one directory per item in the current folder. They differ only in where the list of names lives.

Loop over a wildcard (glob) directly. The shell expands `*` into the matching names:

```bash
for file in *; do mkdir "$file.d"; done
```

Store the names in an array first, which is useful when you need to count, sort or reuse them:

```bash
#!/bin/bash
files=( * )
echo "Found ${#files[@]} items"
for file in "${files[@]}"; do
  mkdir "$file.d"
done
```

**Command substitution** is a different feature: `$(command)` runs a command and inserts its output. For example, this loops over the lines of a file, one word at a time:

```bash
for user in $(cut -d: -f1 /etc/passwd); do echo "$user"; done
```

Always quote variables (`"$file"`) so names containing spaces are handled as one item.

## Sources

Primary references for this page. When a note here disagrees with one of these, the source wins.

- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/)
- [Linux man pages](https://man7.org/linux/man-pages/)
