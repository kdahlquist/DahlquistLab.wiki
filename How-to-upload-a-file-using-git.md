1. To change to a branch the command is:

        git checkout <branch name>

3. On the command line, navigate to the directory that will contain your incoming clone of the repository. Create folders as usual, as needed.

2. Clone the repository (suggest that make a different clone for every branch you want to work with):

        git clone <URL of repository> <local folder name for repository>

4. Create the file/folder as you normally would on a regular file system.

6. Look at what files `git` has identified as being new/added:

        git status

7. "Stage" the new files for committing:

        git add <file or files to add>

   (you can `git add` a directory, and all files underneath will be added; you can also use wildcards)

8. Feel free to type `git status` again to verify that files are staged for commit.

9. Commit the file(s):

        git commit -m "<commit message>"

10. Typing `git status` will show that the files are no longer listed, indicating that they are committed (locally).

11. Send the new commits to the server:

        git push

12. Verify successful push by looking at the website.
