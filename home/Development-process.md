The application is developed using modified Feature model. Developers cannot commit to **master** branch.  All features are developed in feature branches. A feature can then be merged into master using Pull/merge request.

### All branches must be named using the following conventions :
 - `{issueId}-{issueName}` : use for application new features
 - `test-{issueId}-{issueName}` : use for test cases

 examples :
 - `14-fix-readme-md-pipeline-status-display`
 - `test-75-write-test-cases-for-gameplay`

 ### Developers should follow the following steps :
1. Create an issue.
2. Locally create feature branch : <br>
`git chekout -b {branch name}` like `git chekout -b 14-fix-readme-md-pipeline-status-display` for issue #14.
3. Develop the specified requirements
4. Set time estimate and keep track of the hours spent.
5. Before committing, clean up dead code, duplicated and useless comment.
- Commit regularly. Each commit should be small, self-contained, and it should not break any of the test cases.
- Keep your git commits organised - make it tell a story. Follow the team's reading recommendations:
    [Write Better Commits, Build Better Projects](https://github.blog/2022-06-30-write-better-commits-build-better-projects/)
6. Before submitting a merge request, maintain a semi-linear git history with git fetch && git rebase origin/main
7. Create the merge request (MR) title identical to the issue title.
  - link it to the issue by typing `Closes #14` in the description
  - Assign yourself as the Assignee and one of the peer as the Reviewer.


### Useful commands
**Sync change from main branch :** <br>
`git checkout main`<br>
`git pull`<br>

**Remember to run this every time before push:** <br>
`git fetch`<br>
`git rebase origin/main`<br>

**For committing your codes:** <br>
`git add path/to/your/file`<br>
`git commit -m "commit messages`<br>
`git push`<br>

**For the first push:** <br>
`git push --set-upstream origin {branch name}`<br>

**Make commit history clean and organized:** <br>
*1. reset*
- create new commit and push again<br>
`git reset HEAD~n`<br>

*2. rebase*
- use git interactive rebase to edit old commits

`git rebase -i HEAD~n`<br>
`git add -A`<br>
`git rebase --continue`<br>

- to undo rebase

`git rebase --abort`<br>

*3. after reset or rebase use this to push commits*

`git push --force-with-lease`<br>



###  PR Checklist :
- code done as per the requirements. It should meet the acceptance criteria.
- unit tests is passing
- Integration test done the specified REST APIs
- Build is passing

