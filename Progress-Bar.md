_I started out writing a Bug Report for the broken progress bar, trying to document whatever I've seen. But I figure, a Wiki page is a better location for this._

We already know that the progress bar in Wget2 is broken. However, there seem to be quite a few issues in the code relating to it. I'll try and list them down here, so we can keep striking them off.

1. Wget2 fires `config.num_threads` number of downloader threads, irrespective of the actual number of files to download.
2. The `bar_init` method will try to create `config.num_thread` progress bars. But if `number_of_files_download < config.num_thread`, then there are extra progress bars with no data. Also Wget2 will have spawned extra threads that do nothing.
3. *NO* file is downloaded when the command line used is `$ wget2 --progress www.example.com`. I'm still investigating this issue.
3.a. Setting the `config.num_threads` to a default value of `1` does not help. However, the command line `$ wget2 --progress --num-threads=1 www.example.com` works. The two should be equivalent, but they're not. I will look into this issue in a while. Should solve point 3.
4. The progress bar does not account for any other output that Wget2 may produce. As a result, it always overwrites whatever log messages are output. Implementing this correctly will be hard. Unless a progress bar is allowed only in a quiet mode where there is no other text being printed to `stdout`.
5. The %age calculation of the progress bar is broken too. The command line `$ wget2 --progress --threads=1 www.example.com www.google.com` produces the following output:
```
378% [=====================================================================>]
     [Files: 3/3  Bytes: 155168                                             ]
```
This is wrong. The %age completed should be for the total download. However, this is impossible to implement in a recursive download, and hence we should have a progress bar per file in that case and not a single cumulative one.
6. Also, not related to the progress bar, but why is Wget2 reporting that it downloaded 3 files, when in reality it only downloads 2? It is reporting the 302 Found response by Google as a file downloaded. This counter should be fixed.
