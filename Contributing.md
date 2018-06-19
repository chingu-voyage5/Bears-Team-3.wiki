## Best practice to contribute as a teammate: 

### On your local machine: 
* On `master`, use `git pull origin master` to get the most updated version of master.
* From `master`, make a new branch (according to the issues)
* Make the changes on the new branch
* When ready to create a pull request: 
- `git status`: to make sure that the files that have been changed are included
- `git add .`: to add the files (if would like to push all of the files, if not use `git add name-of-file`) 
- 'git commit -m 'message with a clear and short explanation of the changes'`
* _before pushing_: 
- `git checkout master`: go back to master
- `git pull origin master` to make sure that you have the most updated version of master
- `git checkout your-branch`: to go back to your local branch
- `git merge master`: to merge the latest changes to your branch
(at this point, if there is a conflict git will inform about that, and you can solve the conflict locally)
- `git push origin name-of-branch`: to push the changes to the remote repository

### On Github:
- Go to `code` and open a new pull request
- Add a description
- Add reviewers 

If you have changes to make on the same branch, **before** the PR is merged - 
Make the changes and repeat the steps of `add`, `commit`, `pull master`, `merge master`, and `push` 

**Done :)**  

