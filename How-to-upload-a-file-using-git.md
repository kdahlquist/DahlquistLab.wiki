0. On the command line, navigate to the directory that will contain your incoming clone of the repository. Create folders as usual, as needed.

1. Clone the repository:

        git clone <URL of repository> <local folder name for repository>

2. Create the file/folder as you normally would on a regular file system.

3. Look at what files `git` has identified as being new/added:

        git status

4. "Stage" the new files for committing:

        git add <file or files to add>

   (you can `git add` a directory, and all files underneath will be added; you can also use wildcards)

5. Feel free to type `git status` again to verify that files are staged for commit.

6. Commit the file(s):

        git commit -m "<commit message>"

7. Typing `git status` will show that the files are no longer listed, indicating that they are committed (locally).

8. Send the new commits to the server:

        git push

9. Verify successful push by looking at the website.
