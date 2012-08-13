You only need to do this once:

    git remote add upstream git://git@github.com:robogals/myrobogals.git```

Then do this each time you want to update your fork of myRobogals from the real myRobogals

    git fetch upstream
    git checkout master
    git rebase upstream/master
