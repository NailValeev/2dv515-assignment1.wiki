## GitHub workflow:

1. checkout master branch

2. do `git pull` to get fresh origin/master

3. checkout new branch: `git checkout -b yourname/branch-name`

4. edit you code

5. bump the version at package.json in the appropriate directory (just now, backend/package.json), scripts will be edited later then new packages/directories will be added

6. stage your changed file(s)

7. commit

8. rebase on origin/master: `git rebase origin/master`

9. resolve possible conflicts, just follow git recommendations

10. run `npm precheck` (skip for now, this feature is under development)

11. if precheck failed, check the logs and fix the bugs (skip for now, this feature is under development)

12. do `git push` (if you already pushed this branch before) or  `git push --set-upstream origin yourname/branch-name` , shorthand is `git push origin -u yourname/branch-name`

13. ci-job will be triggered, check status of you commit on CircleCI or GitHub

14. red cross:  explore the logs and perform bug fixing

15. green checkmark: do `git checkout master` , `git rebase yourname/branch-name` , `npm precheck` , `git push`

16. cd-job will be triggered, check the status

17. If you have a lot of branches, kindly delete obsolete ones 
