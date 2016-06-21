From @dondi:

By way of the beginnings of a protocol outline, the general approach is:


1. Make sure both branches are up-to-date:

        git checkout branch1
        git pull
        git checkout branch2
        git pull

2. Let's say you want to merge branch2 into branch1:

        git checkout branch1
        git merge branch2
        (this will trigger a commit window)
        git push

3. There is a possibility that you have conflicts.....that is another set of steps...

### If Checking Out a Remote Branch Does Not Seem to Work...

...Try this variant of the `checkout` command:

        git checkout -b <branch name> --track origin/<branch name>

For example:

        git checkout -b statistics --track origin/statistics
