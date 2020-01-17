1. Before creating a new branch, pull the changes from upstream. Your master needs to be up to date.

   $ git pull

2. Create the branch on your local machine and switch in this branch :

  $ git checkout -b [name_of_your_new_branch]

3. Push the branch on GitHub :

  $ git push origin [name_of_your_new_branch]

4. list of all branches 

  $ git branch -a

5. Add a new remote for your branch 

  $ git remote add [name_of_your_remote] [name_of_your_new_branch]

6. Push changes from your commit into your branch :

  $ git push [name_of_your_new_remote] [url]

7. Update your branch when the original branch from official repository has been updated :

  $ git fetch [name_of_your_remote]

8. Then you need to apply to merge changes:

  $ git merge [name_of_your_remote]/develop

9. Delete a branch on your local file system :

  $ git branch -d [name_of_your_new_branch]

10. To force the deletion of local branch on your file system :

  $ git branch -D [name_of_your_new_branch]

11. Delete the branch on GitHub :

  $ git push origin :[name_of_your_new_branch]

12. If you want create a new branch:

  $ git branch <name_of_your_new_branch>

13. Initialize a local Git repository

 $ git add .

14. Commit changes

  $ git commit -m "  "

15. Push changes to remote repository

  $ git push 