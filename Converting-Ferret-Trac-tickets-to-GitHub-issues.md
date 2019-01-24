Links to each Ferret trac ticket on dunkel and corresponding GitHub issue can be found on the Ferret wiki page [Ferret Trac Ticket to GitHub Issue Numbers](https://github.com/NOAA-PMEL/Ferret/wiki/Ferret-Trac-Ticket-to-GitHub-Issue-Numbers) or downloaded as a file from [ferret_trac2github_issue_links.txt](https://github.com/NOAA-PMEL/Ferret/files/1522938/ferret_trac2github_issue_links.txt)

A simple text file with format Trac:### => GitHub:### can be downloaded as a file from [ferret_trac2github_issue_numbers.txt](https://github.com/NOAA-PMEL/Ferret/files/1522928/ferret_trac2github_issue_numbers.txt)

Note that this transfer did have some flaws.  Most notable, the original script that performed this translation used a far-too-generic regular expression to convert Trac links to markdown links.  The regular expression replacement performed was:
```
    '\[([^ ]+) ([^\]]+)\]'  =>  '[$2]($1)'
```
Which in English means something:
```
    starting with [, followed by
    non-space stuff (group 1), then a
    space, then
    non-] stuff (group 2), and finally a
    ]
```
was changed into:
```
    [, followed by
    group 2 stuff, then
    ](, then
    group 1 stuff, and finally a
    )
```
So something like:
```
    a[1] b[2]
```
was changed into:
```
    a[b[2](1])
```
where group 1 stuff is `1]` and group 2 stuff is `b[2`.

Many of these mistakes have been caught and corrected, but there probably are more.
