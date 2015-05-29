## Tips
To stop ESS from autoformatting _ as &lt;-, put the following in your .emacs file after you require ess-site:  
`(ess-toggle-underscore nil)`

Lots of good tips from Vanderbilt:  
http://biostat.mc.vanderbilt.edu/wiki/Main/EmacsEss

## Commands
From the Vanderbilt site above. I can't believe I didn't know some of these:

### ESS Edit Buffer Keystrokes
`C-c TAB`: object completion.  
`~C-M-a`: goto beginning of function.  
`~C-M-e`: goto end of function.  
`C-c C-z`: jump to ESS buffer.  
`C-\``: jump to location of syntax error.  
`C-c C-v`: get help for a R function.  

### ESS Evaluation Keystrokes.
`C-c C-j`: evaluate line.  
`C-c C-n`: evaluate line and step.  
`C-c C-b`: evaluate buffer.  
`C-c C-f`: evaluate function.  
`C-c C-r`: evaluate region.  
For each evaluate command if you replace the last CTL with ALT the command will jump to the ESS buffer.  
`C-c M-f`: evaluate function and jump to ESS process buffer.  
`C-c M-b`: evaluate buffer and jump to ESS process buffer.  

### ESS Process Buffer Keystrokes.
In general the process buffer's keystrokes are the edit buffer's keystrokes while holding CTL.  
~C-END: go to end of buffer.  
~C-HOME: go to begining of buffer.  
~C-UP: previous command in history.  
~C-DOWN: goto begining of word.  
~C-LEFT: goto end of word.  
~C-RIGHT: goto end of word.  
C-c C-w: backward kill word.  
C-c C-u: delete everything from prompt to point.  
TAB: object and filename completion.  