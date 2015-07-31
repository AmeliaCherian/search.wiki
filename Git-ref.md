###### For everybody
  - workflow
    - `git add blahblah.py, *.c`
    - `git commit -m "beep"`
      (or, `git commit -am "swept all"`, to add and commit all changes in one go.)
    - `git push`
  - working from another machine
    - Create and keep private key in place in home dir
    - Upload public key to github
    - `git clone <url>`
    - follow the workflow as usual
    - WARNING: Before switching to another machine, make sure your `commit` and `push`.
  - undoing ([Details here](https://git-scm.com/book/en/v2/Git-Basics-Undoing-Things))
    - `git commit --amend`
      (undos a commit, so that you can go back and add a file, or rewrite the message)
    - `git reset HEAD unwanted_file.txt`
      (excludes the file added before, do a git status before and after to see how the file no longer shows up)

###### For the fork owner:
  - syncing
    - `git checkout master`
    - `git fetch upstream/master`
    - `git rebase upstream/master`
  - pull requests
    - Use the web interface on Github