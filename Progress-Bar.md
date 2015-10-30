_I started out writing a Bug Report for the broken progress bar, trying to document whatever I've seen. But I figure, a Wiki page is a better location for this._

We already know that the progress bar in Wget2 is broken (so far it is simply a show-case how it could look... maybe some other approach is better !?). However, there seem to be quite a few issues in the code relating to it. I'll try and list them down here, so we can keep striking them off.

_Just removed the points that are already done (Tim)_

1. *NO* file is downloaded when the command line used is `$ wget2 --progress www.example.com`. I'm still investigating this issue. <br>
_Explanation: --progress expects an argument, which is www.example.com. So no URL is given. I changed the code to print out a message 'nothing to do'. But since there is nothing supported but 'bar', Wget2 should also print out an error in the above case._

2. The progress bar does not account for any other output that Wget2 may produce. As a result, it always overwrites whatever log messages are output. Implementing this correctly will be hard. Unless a progress bar is allowed only in a quiet mode where there is no other text being printed to `stdout`.<br>
_Logging and Errors could go above the current progress bars - not sure if this is possible with ANSI codes. Ncurses could solve the problem, but introduces another dependency + CPU load when starting and not using progress bar at all (Debian tends to non-lazy linking)_

3. The %age calculation of the progress bar is broken too. The command line `$ wget2 --progress --threads=1 www.example.com www.google.com` produces the following output:
```
378% [=====================================================================>]
     [Files: 3/3  Bytes: 155168                                             ]
```
This is wrong. The %age completed should be for the total download. However, this is impossible to implement in a recursive download, and hence we should have a progress bar per file in that case and not a single cumulative one.<br>
_We have one bar for each file. The wrong %age is technically correct with respect to uncompressing (gzip Content-Encoding). It just means e.g., Content-Length was 100 but Content-Encoding was gzip and after unpacking the file is 378 bytes long. The uncompressing takes place async to downloading (at the same time). A change in the callback API should allow to display the 'correct' value._
