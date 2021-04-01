## Concept
### The target of a repository
* A folder which includes files and sub-folders 

![](https://drive.google.com/uc?id=17tmPhKeVP96qw3JzI6T0Yx_Oby1zxn33)

### Local and Remote repository - A typical model

![](https://drive.google.com/uc?id=1_FrG66EetlVd9zPVynJbf_GtrVJBcIwV)

* local repository could be located under various account, instance and folder.

### A typical working flow
![](https://drive.google.com/uc?id=1VXmgEUeCfVIVXUC3DP5Wff5QE7J1tFdo)

#### [Head, Master and Origin](https://stackoverflow.com/questions/8196544/what-are-the-git-concepts-of-head-master-origin)
* **HEAD** is the current revision. Usually, it's the latest revision of the current branch, but it doesn't have to be.
* **master** is a name commonly given to the main branch
* **origin** is a name commonly given to the main remote. remote is another repository that you can pull from and push to. Usually it's on some server, like github.

## [Quick command tips](https://venraas.gitbooks.io/wiki/content/git.html)
`git status`  
`git add ${FILENAME}`  
`git commit`  
`git push`  
`git log -${N} --oneline`  
`git branch`  
### sync a file from the specific branch (${BRANCH})
`git checkout ${BRANCH} -- ${PATH_TO_FILE}`
### create the branch `v1.0` on your local machine and switch in the new branch
`git checkout -b 'v1.0'`
### push the new branch to remote repo
`git push -u origin ${BRANCH}`  
`git diff origin/master`
### compare the ${FILEPATH} between local branch and remote master branch
`git diff origin/master -- ${FILEPATH}`
### unset global user name and user email
`git config --global --unset-all user.name`  
`git config --global --unset-all user.email`

### commit code as a different user
#### [config user name and email](https://stackoverflow.com/questions/3696938/how-do-you-commit-code-as-a-different-user)
* config user name and email in every commit command  
`git -c user.name='UserName' -c user.email='UserMail@email.com' commit -m "Custom message"`

* config commit user name and email within `.git/config`   
```
...
[alias]
  commit-a = -c user.name='A Name' -c user.email='A@email.com' commit
  commit-b = -c user.name='B Name' -c user.email='B@email.com' commit
``` 
usage: `git commit-a -m "commit message"`

#### [specify author](https://stackoverflow.com/questions/11579311/git-commit-as-different-user-without-email-or-only-email)
`git --author='UserName <User@email.com>'`
`git --author='UserName <>'` without email


## Let's Git with a scenario
1.   Initial commit

2.   add **index.html** with `<h1>hello world</h1>`

3.1.  add **robin.html** with `<h1>hello world</h1>` @Robin  

3.2.  add **index.html** with `<h2>hello world</h2>`  
Merge *Local/Remote* of the master branch

4.1. add `<h3>hi robin</h3>` into **index.html** in remote @Robin

4.2. add `<h3>hi eric</h3>` into **index.html** in local  
Merge *Local/Remote* of the master branch and Solve conflict

5.   create a branch *dev* in remote

6.   add `<h4>hi General</h4>` into **index.html** under *dev* @Chin-Sheng

6.1  add `<h5>eric again</h5>` into **index.html** under local *master*  
Merge *master/dev* branches and Solve conflict


## Reference
* [Git Branching - Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
* [Reset, Checkout, and Revert](https://www.atlassian.com/git/tutorials/resetting-checking-out-and-reverting)
* [Got 15 minutes and want to learn Git](https://try.github.io/levels/1/challenges/1)
* [Top 5 Free Courses to Learn Git and Github](https://hackernoon.com/top-5-free-courses-to-learn-git-and-github-best-of-lot-2f394c6533b0)

