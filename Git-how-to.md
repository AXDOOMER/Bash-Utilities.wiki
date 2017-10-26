#### GIT CLONE BRANCH

git clone "address" -b "branch"

#### RESET ONE COMMIT BEHIND

git reset HEAD~

#### RESET TWO COMMITS BEHIND

git reset --hard HEAD~2

#### SYNC ON GITHUB

git push --force

#### ADD FILE FOR COMMIT

git add "filename"

#### ADD EVERY MODIFIED FILE FOR COMMIT

git commit -am "My head line"

#### CHANGE COMMIT MESSAGE AND COMMIT DESCRIPTION

git commit -m "My head line" -m "My content line."

#### ADD ONLY A CHUCK OF A FILE FOR COMMIT

git add --patch "filename"

#### SEE CHANGES ADDED FOR COMMIT

git diff --cached

#### FORGET UNCOMMITTED CHANGES

git stash -u

#### AVOID "MERGE BRANCH MASTER" COMMITS WHEN PULLING CHANGES

git fetch origin master

git rebase origin master

#### See changes that were already added

git diff --staged

#### Add some changes rather than every changes

git add -p

#### Remove changes from file

git checkout filename

#### Change current branch

git checkout branch

#### Merge branch into the current branch

git merge branch