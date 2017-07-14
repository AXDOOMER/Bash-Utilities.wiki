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

#### REVERT UNCOMMITTED CHANGES

git checkout .

#### AVOID "MERGE BRANCH MASTER" COMMITS WHEN PULLING CHANGES

git fetch origin master

git rebase origin master

