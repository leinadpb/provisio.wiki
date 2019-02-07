Before doing any change to the project (once you have it cloned in your computer):

1. Update your local repository with this one: `git pull origin master`.
2. If there are any conflicts in files, fix them.
3. Create a new branch `git checkout -b my-branch-name`. You'll be automatically switched to that branch
4. Make your desired changes
5. Save all files
6. Add and commit your changes: `git commit -am "Description of my code changes here."`
7. Push your branch to the repository: `git push -u origin my-branch-name`. The **-u** argument creates the branch in the repository if it doesn't exists.
8. Now, reviewers can review your PR and merge it with master (if it's okey 👍)