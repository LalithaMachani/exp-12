# exp-12


12.Git revert

S1.Display commit history.

git log --oneline

S2.Select the commit you want to undo. S3.Inspect that commit.

git show COMMIT_ID

S4.Revert selected commit

git revert COMMIT_ID

S5.If an editor opens, save and close it to complete the revert. S6.Check status

git status

S6.Verify the new revert commit.

git log --oneline

S7.Inspect the revert commit if needed.

git show REVERT_COMMIT_ID
