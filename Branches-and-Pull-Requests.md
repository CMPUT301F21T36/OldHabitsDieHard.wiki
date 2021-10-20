Whenever you make changes, you should be working on a branch.

**NEVER PUSH CHANGES TO THE MAIN BRANCH!!**

You should create a new branch for every issue that you work on. Issues can be found in the Issues tab of Github. Name the branch something similar to the issue name so that it is easily identifiable. To create a branch:

git branch branch_name

This will create a local branch with the given name. You can then go about editing your files and making changes by moving to the branch:

git checkout branch_name

To check which branch you are on, type:

git status

Make sure you are on your branch before pushing any changes!

Once you believe you are done and want to push your changes, you will need to add your changes using:

git add filenames
OR
git add --all

The first option will add any files you list, the second option will add all files that were changed. Then, you need to commit your changes.

git commit -m "comment"

Finally, you can push your changes to the remote branch by using:

git push origin branch_name

DO NOT PUSH CHANGES TO MAIN BRANCH!

Once you have pushed your changes to the branch, go onto the github website and create a pull request using the 'pull requests' section. Two other group members will need to review and test your code before merging it into the main branch. Once a branch is merged into main, it will be automatically deleted. A branch can still be restored after this point if needed.