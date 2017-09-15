Warning: Keep a local copy of your current version or commit it to your personal repository as this method will overwrite all files in your local repository.

***

Whether you are using Github desktop or git, if you ever come across situations where you cannot fetch the origin as the master branch files were updated, here is a simple method you can use if you simply want to get the latest files from any branch in your Github repository without saving your local changes.

# Sample error message with git checkout on Mac Terminal
![](http://andrealaw.me/wp-content/uploads/Screen-Shot-2017-09-15-at-2.41.38-PM.png)

# Steps to replace all local files
1. Install Git on your computer
2. Go to the directory of the Github folder
3. Run the following commands (replace your-branch-name with the real branch name)
`git stash`
`git stash drop`
`git checkout your-branch-name`
4. Now, you will have the latest files downloaded from your branch on Github. All the old files are overwritten.

# Reference: Screen capture of the above steps with Mac Terminal
* Sample repository name: FreeCodeCampHongKong.github.io
* Sample branch name: issue-17-andrealaw
![](http://andrealaw.me/wp-content/uploads/Screen-Shot-2017-09-15-at-2.41.38-PM-2.png)