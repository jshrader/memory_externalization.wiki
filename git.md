!! Using Git
In general, I am now following the instructions found on the [[git website|http://git-scm.com/book/en/Git-Basics-Getting-a-Git-Repository]]. Much of what is below is just a copy of that site.

!! Handling Icon? Files
Icon files can interact badly with git on google drive. You can (dangerously) delete these files by navigating to the relevant directory and running
{{{
find . -name 'Icon*' -type f -delete
}}}
You can get your .gitignore file to ignore them with Ruby
{{{
f = File.open(".gitignore", "a+") 
f.write("Icon\r\r")  
f.close
}}}
Or use Emacs to add "Icon(C+q,C+m)(C+q,C+m)".

!!! Getting a Git Repo


!!! Making local copies of the production code:

To work with the files, type the following on your local machine’s command line:
{{{
$ cd <path one level above where you want the code to go>
$ git clone <your user name>@<server name>:<path to master git repo> <name of the directory you want the code to go into>
}}}

These commands will create a local copy of the production code on your local machine (if there are outstanding changes to a different local copy of the code that you want to keep, commit those first). If you want the directory to be called the same thing as the production location, then leave off the last part of the command. To use this method, make sure that the target directory does not yet exist.

On a local machine, you don't need to specify the server information or user name. So, for instance, in the [[data management work-flow]] you can just type:
{{{
$ cd ~/projects/example/bin
$ git clone production/ working/
}}}

!!! Committing your own changes:

If you want to commit your local changes, type the following on the command line, then fill out your commit comments in the text editor that pops up:

{{{
$ cd /your/working/bin/folder
$ git add . # This adds all files; to add a subset, specify 
            # each file, separated by a space
$ git commit
}}}

Or, if you are an Emacs user like me, you can just type {{{C-x v v}}}, which will open up a buffer for you to write your commit comments, then type {{{C-c C-c}}} to save the commit.  Remember to write good commit comments to help other coders out.  From the git manual:

>Though not required, it’s a good idea to begin the commit message with a single short (less than 50 character) line summarizing the change, followed by a blank line and then a more thorough description. Tools that turn commits into email, for example, use the first line on the Subject line and the rest of the commit in the body.

!!! Updating production code:

Finally, to push your commits to the production code, run the following commands on the local and remote command lines:

{{{
local$ cd /path/where/working/files/live
local$ git push origin master:refs/head/upload
remote$ cd /path/where/production/files/live
remote$ git merge refs/head/upload
local$ git pull # might need to specify paths
}}}

Typing git status on the local and remote machines should now show that neither one has pending commits.

!!! Other Git info:
!!!! Git workflow
Related to the [[data management work-flow]], there are some great examples of using git as a regular part of your project workflow. My favorite example is [[this git branching model| http://nvie.com/posts/a-successful-git-branching-model/]].

!!!! Git Configuration
Git configuration is handled by the .gitconfig file in your home directory.  This file can set the email address used when making commits, change the default editor for command line commits, and much more.
An important file for controlling what is put in the Git repository is the .gitignore file.  You can read more about this file here.  You can have a separate gitignore file for each git repo you use.  My file contains the following lines:
{{{
# Jeff Shrader’s .gitignore file
# Ignore all .Rout and Rhistory files
*.Rout
*.Rhistory
# Ignore objects and archives.
*.[oa]
# Ignore emacs working files
*~
# Ignore other files that I tend to make as tests
*.out
*temp*
*.txt
}}}

!!!! References
A good Git reference (used by Vance) is here:
http://progit.org/book/

!!!! Handling deleted or renamed files in git
Check out [[this|http://stackoverflow.com/questions/1402776/how-do-i-commit-all-deleted-files-in-git]] stackoverflow exchange for two methods.  You can either use git rm to just remove the file from the commit (thereby deleting it upon push) or you can delete the file manually and then use {{{git add –u}}} to tell git to also include deletions in the next commit.
