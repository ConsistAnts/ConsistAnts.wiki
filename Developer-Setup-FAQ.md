### The installer doesn't finish and shows me a lot of error messages

It is possible that you accidentally selected too many setup tasks to execute. Go back to step 6 of the [Developer Setup](https://github.com/ThottChief/consistency-checking-dev-project/wiki/Developer-Setup) and make sure that in the bottom list in dialog you only see the *Consistency Checking Framework* entry. 

### After merging master or switching to a different branch I have a lot of unresolved-dependency-issues in my workspace. What's the problem?

Sometimes when we merge a branch that adds new dependencies to the project, you will have to re-execute the Oomph setup. (The file you initially downloaded in the [Developer Setup](https://github.com/ThottChief/consistency-checking-dev-project/wiki/Developer-Setup)). This is usually always done at the Eclipse launch. 

**So restarting the IDE should resolve this issue.** 

Alternatively, you can also perform the setup manually: Help > Perform Setup Tasks...