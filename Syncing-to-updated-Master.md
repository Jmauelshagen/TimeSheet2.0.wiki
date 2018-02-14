# Merging
When a major pull is accepted that updates the master branch you may need to merge the changes to your branch to stay up to date. The simplest and easiest way to accomplish this is a Branch Merge. To perform a branch merge you open the team explorer window and go to home **(house)**. Next his the Branches button and hit Merge at the top. In the "merge form branch" choose master and in the "into current branch" make sure it says your branch. This should automatically commit all changes from master but if not it may ask you to review the changes. Next you need you to push the updated branch to the remote repository.

_Notice!_ Doing a merge may override or remove commit to your branch! Do a merge only if it is relevant to what you are working on.

# Rebase
Another alternative to sync/merge your branch to the master is Rebasing. A rebase will update all changes but allow you to choose what commits to accept to avoid overriding your previous commits. First you go to the team explorer and hit the home button **(house)**. Then hit the branches button and click rebase at the top.