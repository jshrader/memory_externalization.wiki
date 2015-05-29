## Links
[[Emacs To Do]]  
[[.emacs]]  
[[ESS]]  

## Customization
I current perform most of my customization in my a series of files called by my [[.emacs]] file. 

### Color Themes
http://jblevins.org/projects/emacs-color-themes/

To get help, look here:

http://www.emacswiki.org/emacs/ColorTheme

To match your terminal colors, type `xterm-color` in the terminal.

## Using Emacs for LaTeX
### Spell Checking
I had a difficult time getting spell checking to work in emacs on my mac, so here is what I eventually did to get it to work. Right now, I am running Mac OS 10.8.2 and GNU emacs 24.1 (I think aquamacs wouldn't have had this problem, but whatever).

1. Download [[cocoaspell| http://cocoaspell.leuski.net/]]
1. Download the english dictionaries (even though they are included)
1. Install the disk image of cocoaspell
1. Go into system preferences and select "Spelling" on the bottom
1. Activate one of the dictionaries
     1. At this point, you should have the ability to run aspell in non-emacs programs, even if you get a dictionary error
1. Follow the readme instructions to install the dictionaries you downloaded, since somehow aspell is keeping its dictionaries in two places or something
    1. Unzip the dicts
    1. make sure you have `aspell` and `prezip-bin` commands running on the command line (i.e. they are installed and in the path)
    1. navigate to the dict directory
    1. Run `./configure`
    1. Note that these lines appear
        ```
        Finding Dictionary file location ... /usr/local/lib/aspell
        Finding Data file location ... /usr/local/share/aspell
        ```
    1. run {{{make}}}
    1. run {{{sudo make install}}}
    1.  run {{{make clean}}}
1. Now, everything should be working with aspell, so we just need to tell emacs that aspell should be its spell checking program rather than ispell
    1. Edit your .emacs file (or whatever config file you want) to include the following lines:
    ```
(setq-default ispell-program-name "/usr/local/bin/aspell")
(setq-default ispell-list-command "list")
    ```
1. Now, running `M^x ispell-buffer` should run spell checking!

### Where might emacs be saving my personal dictionary?
Try this `aspell --lang=en dump config | grep home-dir`.



I have looked in:
`~/Library/Preferences/cocoAspell/` -- Nothing but config
`~/Library/Spelling/` -- there is a file "LocalDictionary" that seems to save things from non-emacs programs
`~` -- This is where I would expect it to be, but there is nothing
`~/Library/Application Support/` -- Nothing
`~/Library/Services/` -- Nothing
`~/Library/Preferences/aspell/` -- This didn't exist until I created it
`/usr/local/etc` -- There is a config file here that seems to be the default one, but changing things doesn't make the dictionary save in a new place.

Ok, so I looked in all of the above places for my personal dictionary and couldn't find it. Eventually, I did the following to fix the issue and set my own personal dictionary file:
* From the above, I learned that my general aspell config file lives in `/usr/local/etc`. I originally thought it lived in `~/Library/Prefereces/cocoAspell`, but by repeatedly changing files in there then running queries like `aspell config personal` (after changing the entry for `personal` in various specific .config files) I realized that none of these `~/Library/...` files were doing anything.
* Following [[this guide|http://www.mail-archive.com/lyx-users@lists.lyx.org/msg70987.html]] I edited my overall aspell config file:
```
$ cd /usr/local/etc
$ sudo emacs aspell.conf
```
* Once inside the file, I edited line 38 to comment out the {{{home-dir}}} setting
* Now, the {{{home-dir}}} should be the same as {{{~/}}}
* In emacs, either select Tools -> Spell Checking -> Customize and edit the entry for personal or go to [[.emacs]] and add the line:
```
'(ispell-personal-dictionary ".aspell.en_US.pws"))
```
Where you can specify whatever name you want for your personal dictionary here.


### Where is my personal dictionary on my work computer?
After installing aspell from [[here|http://aspell.net/win32/]] and following [[these|http://www.emacswiki.org/emacs/AspellWindows]] instructions, I still don't know where my personal dictionary is. I would like to make it reference the same place as my mac aspell verion (come to think of it, I should just make the both reference a cloud storage location). To reset my personal dictionary location, I did the following:


## Helpful links
* From the emacs documentation: 
**All window parameters are given [[here| http://www.gnu.org/software/emacs/manual/html_node/elisp/Window-Frame-Parameters.html#Window-Frame-Parameters]].
** Names for different operating systems: http://www.gnu.org/software/emacs/manual/html_node/elisp/System-Environment.html
** Check out {{{M-x gdb}}} to make Emacs have more of the properties of an IDE
* [[Restoring session| http://stackoverflow.com/questions/3792449/emacs-remember-all-opened-files-with-splitted-windows-and-their-positions]] stack overflow discussion
* [[Rattlesnake| http://www.rattlesnake.com/intro/Emacs-Initialization.html#Emacs-Initialization]] has lots of good thoughts on organizing emacs
* [[Steve Yegge|http://sites.google.com/site/steveyegge2/my-dot-emacs-file]] has an example of moving everything to .el files
* I basically took all of my [[LaTeX]] and AUCTeX setup from [[J.T. Halbert|http://www-users.math.umd.edu/~halbert/getcontent.cgi?code+emacs]]