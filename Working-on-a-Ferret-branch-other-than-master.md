Example demonstrating using the dsg branch of the Ferret GitHub repository for development

Clone the Ferret GitHub repository to some local directory (in this case ```~/git/ferret_dsg```) specifying the branch you want to work in (in this case, ```dsg```):
```code
<~/git> % git clone --branch dsg git@github.com:NOAA-PMEL/Ferret.git ferret_dsg
```
This clones the repository as usual, but instead of checking out the master branch, it checks out the specified branch.  The only local branch will be the specified branch (```dsg```), although the other remote branches are known.
```code
<~/git> % cd ferret_dsg
<~/git/ferret_dsg> % git branch
* dsg
<~/git/ferret_dsg> % git branch -a
* dsg
  remotes/origin/HEAD -> origin/master
  remotes/origin/aggaxes
  remotes/origin/dsg
  remotes/origin/master
```

> One can checkout and switch (in place) between any of the branches in a clone of the repository.
So one could have a single clone of the GitHub Ferret repository and use that for all branches,
which is probably more typical for GitHub users.
But (at this time) I prefer keeping separate clones (more like subversion) to ensure I do not
get things mixed up; such as thinking I am working on the dsg branch and then realize I am still
using the master branch - hopefully before I have committed anything.

From this point, work as usual: edit your files, ```git add```, ```git commit```.
When you execute ```git push``` (without any other arguments), it will by default push to the
corresponding branch in the remote repository (and the branches must have the same base name;
e.g., ```dsg``` and ```remotes/origin/dsg```).
Then you execute ```git pull```, it updates all information about the repository (so it might
show updates from the master of other branches), but only changes applicable to your branch 
will be seen and you will still be in your branch.

If you wish to incorporate new changes in the master branch into your branch, first
```code
<~/git/ferret_dsg> % git pull
```
to update your local repository so it knows about any changes in the master branch, then
```code
<~/git/ferret_dsg> % git merge origin/master
```
to merge in the changes in the master branch into your current (dsg) branch.
If there are any incompatibilities, you will need to resolve those issues and commit the changes.
If there the merge went cleanly, it will automatically go to the commit 
(add ```--no-commit``` if you want look at the results on the merge before committing them).
Periodically merging from master will reduce the amount of work required when you are done with 
your changes and want to merge your branch back into master.
(You will have to merge the master branch into your branch, just to be sure you have all the
latest changes, before you can merge your branch back into the master branch.)
