

# **Section-1: Sanity Check**
![Static Badge](https://img.shields.io/badge/Modules%20-%203-green)
![Static Badge](https://img.shields.io/badge/​Beginner's_Guide-green?)

This is an introductory section part of the Beginner's library. The purpose of this library to get comfortable using the infrastructure part of CyLab Academy, as well as getting familiarized with the format of the flags.
<br>

For the challenges, you will be working with files.
While you can download the file directly and view the contents in any text editor, it is usually not recommended due to security risks. Available for use is CyLab's built in terminal called Workspace! 

**To get started for any challenge, click on Open in Workspace icon found below the flag submission box.** 

For a beginner, an important command which you need to be familiar it is the following:
```
wget [link to artifact]
```
which allows you to download files into your workspace. (Retreive the link of the file found in the description of the challenges.)

## Module 1: Obedient Cat 

![Static Badge](https://img.shields.io/badge/Difficulty-Easy%20-green)
![Static Badge](https://img.shields.io/badge/Domain-General_Skills%20-black)<br>
Description from the site:<br>
*This file has a flag in plain sight (aka "in-the-clear").*

The hint(s) provided are:
> 1. Any hints about entering a command into the Terminal (such as the next one), will start with a '$'... everything after the dollar sign will be typed (or copy and pasted) into your Terminal.
> 2. To get the file accessible in your shell, enter the following in the Terminal prompt: $ wget and a link to the flag. The link can be copied from the details section.
> 3. $ man cat

Using the following command, the file in the description was downloaded by copying the link:
```
wget [link to artifact]
```

Using the ```man cat``` command given in the hint outputs a list of commands used with the keyword ```cat```. <br> Part of the ouutput, was something of interest. 
```
EXAMPLES
       cat f - g
              Output f's contents, then standard input, then g's contents.

       cat    Copy standard input to standard output.
```

Thus to use it against the ```flag``` file, simply write;
```
cat flag
```
The output on the terminal is as follows;
```
picoCTF{some flag content}
```


## Module 2: Super SSH

![Static Badge](https://img.shields.io/badge/Difficulty-Easy%20-green)
![Static Badge](https://img.shields.io/badge/Domain-General_Skills%20-black)<br>
Description from the site:<br>
*Using a Secure Shell (SSH) is going to be pretty important.*

The hint(s) provided are: 
> 1. https://linux.die.net/man/1/ssh
> 2. You can try logging in 'as' someone with <user>@titan.picoctf.net
> 3. How could you specify the port?
> 4. Remember, passwords are hidden when typed into the shell
>

In addition, after launching the instance, revealed some more information.

> 1. Can you ssh as ctf-player to titan.picoctf.net at port 62914 to get the flag?<br>
>2. You'll also need the password 83dcefb7. If asked, accept the fingerprint with yes.<br>
> 3. If your device doesn't have a shell, you can use:
https://webshell.picoctf.org<br>
> 4. If you're not sure what a shell is, check out our Primer:
https://primer.picoctf.com/#_the_shell
 
Understanding what SSH is helped in solving this challenge. <br>
For reference, this is the definition of Secure Shell (SSH): <br>
> *SSH or Secure Shell is a type of secure communication protocol that allows for the control of a remote system. It does so by establishing an encrypted connection.* <br>
> **You can see why it is important!**

The syntax for `ssh` is given below;

```
ssh [username]@[hostname or IP address] 
```


`ssh` has other important commands. One of the commands relevant to the challenge was the `-p` which allows the user to specify the port number. <br>

The overall syntax comes out to be;
```
ssh [username]@[hostname or IP address] - p [port number]
```

*Note: Looking up at documentation for this, use* `/help` *to list out commands in Workspace.*

The challenge has provided the hostname, username and the port number. And after applying the command correctly, revealed the flag.
```
picoCTF{some flag content}
```


## Module 3: what is a netcat?
![Static Badge](https://img.shields.io/badge/Modules%20-%203-green)
![Static Badge](https://img.shields.io/badge/​Beginner's_Guide-green?)<br>
Description from the site: <br>
*There is no description provided*

The hint(s) provided are:
> nc tutorial

Additional details appear after launching the instance, which are:<br>
> Using netcat (nc) is going to be pretty important. Can you connect to fickle-tempest.picoctf.net at port 56637 to get the flag?

For this challenge, external sources were used to understand the workings for netcat. It somewhat resembles ```ssh``` which was seen in the previous module. 

Consider this definition for understanding netcat; <br>
> *Net cat is a utility command that allows the read and write of data to occur across networks on remote hosts. It can be used for both malicious and non-malicious purposes.* 

The keyword when using netcat commands is ```nc```. Similar to ```ssh```, the command used for ```nc``` is:
```
nc [hostname] [port number]
```

Use the details provided in the updated description to retreive the flag.
```
picoCTF{something about being a netcat mastery}
```

<hr>

**<p style='text-align:center;'>ooo {This is the end of Section 1} ooo </p>**