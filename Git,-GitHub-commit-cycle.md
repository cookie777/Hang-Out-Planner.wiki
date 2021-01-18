# Git cycle

### Update latest remote repository(origin/main) to your current branch. Before push, you must do this.

1. At local, at your branch(not main), commit your current code. (add, commit)
2. At local, check out to main branch : `git checkout main`
3. At local, pull latest remote repository(main) commit by `git pull origin main`
4. At local, checkout to your own branch again: `git checkout your-branch`
5.  At local, merge local main to your current branch: `git merge main`
    1. Usually, it will automatically merge.
    2. But sometime, it occurs conflict and you have to fix by yourself.
6. Now your current branch include update main!

### Push your current branch to your remote repository (origin/your-branch)

1. Do previous process
2. At local, git commit if needed.
3. At local, push to remote repo by `git push origin your-branch`
4.  At GitHub, it will display like this green button. By pressing this, you can create pull request.  You can select your brach. Try to select [main] ← [your-branch]

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a67ed5b2-ea72-4819-ba02-000238750908/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a67ed5b2-ea72-4819-ba02-000238750908/Untitled.png)

# When you mistaked

### Oh! I added redundant files at `git add " "`

- try to use `git reset`
- it will reset your git add

### Oh! I edited code at main(local) branch !

- don't worry, first add and commit your current file to main
- then checkout to another branch.
- but never push that main branch to remote repository

### Oh! something is wrong... I want to go back to previous commit

- `git reset --hard HEAD`
- You can go back previous commit. (but if you do this, current change will vanish!)
- If you want to keep current changes, first add+commit current changes or create new branch
    - then `git reset --soft HEAD`