See [here](https://git-scm.com/book/en/v2) for the digital version of *Pro Git* by Scott Chacon and Ben Straub, which contains everything you need to know to use Git like a pro.

See [here](https://www.sourcetreeapp.com/) to download the Sourcetree Git GUI for Windows and Mac.

---

In addition to using GitHub issues for managing tasks (as described on the Task Management [page](https://github.com/bblockwood/lab/wiki/Task-Management)), we use GitHub for version control and project management in general.

## Version Control

We use Git to save and share versions of our code (and other files) with others as projects progress. After cloning a repository onto your local system, there are three main actions involved in this process:
- Creating a commit: This packages and makes a record of the changes you've made on your local system. Note that all of the changes that you've made locally do *not* have to go into your latest commit--you can choose which changes to add to the commit.
- Pushing a commit: This pushes your changes from your local system onto the remote version of the codebase. You may encounter conflicts at this stage if something you're trying to push conflicts with something someone else has recently pushed (but that you hadn't pulled yet).
- Pulling a commit: This brings others' changes from the remote version of the codebase onto your local system.

It's a good practice to commit your in-progress work at the end of each workday, so it's accessible to collaborators (which also helps in pre-empting conflicts) and so it's stored remotely where it's safe from potential loss. Adding descriptive messages to your commits and tagging issues in your commit messages may also help you (and others) down the line when reviewing past versions of your code.

## Working from the Command Line

See [here](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes) for "Chapter 2.5 Git Basics - Working with Remotes" from *Pro Git* for an introduction to managing remote repositories via the command line. Below, a few key commands are summarized, with a link to the full documentation of the command in parentheses:

- `git clone url` ([doc](https://git-scm.com/docs/git-clone)): Copies the contents of a remote repository at `url` onto your local system.
- `git fetch origin branchname` ([doc](https://git-scm.com/docs/git-fetch)): Downloads branch `branchname` from the remote version of the repository onto your local system.
- `git pull` ([doc](https://git-scm.com/docs/git-pull)): Brings pushed changes from the remote version of the repository onto your current local branch.
- `git commit -m "message"` ([doc](https://git-scm.com/docs/git-commit)): Creates a commit with the message `"message"`.
- `git push origin branchname` ([doc](https://git-scm.com/docs/git-push)): Updates the remote version of the branch `branchname` of the repository with your latest commits.

## Working with Branches

Branches are often helpful for testing changes to code while avoiding conflicts and preserving versions of the codebase. Below are three types of branches we commonly use:

- `master`: This is the main branch, which includes the current state of the working project, with all completed work from recent issues.
- `release`: This branch preserves the codebase that corresponds to the version of the project that is currently being circulated.
- `iss###`: Branches of this form are created for working on in-progress issues (with corresponding numbers ###) to avoid conflicts. Once all tasks relating to the issue are complete, we first merge `master` into the branch for the issue (to bring it up to date with `master`) and then merge the branch into `master`. Finally, we delete the branch for the issue.

## Tips for Collaboration

**Creating issues**: When creating issues on the GitHub website, remember to tag everyone who might want to see comments relating to the issue. If not specifically addressed in the description of the issue, you can add "cc @user1 @user2 ..." to the end of the description for the issue to automatically subscribe them to updates.

**Closing issues**: When closing an issue, add a "Summary: ..." message in your closing comments that briefly describes what changes and decisions were made in the issue with stable links to relevant code and files (i.e., not a link to the version on the `master` branch, but to a version associated with a certain commit related to the issue). 

**Editing LyX files**: While conflicts in many files can be resolved manually by, e.g., using a code editor like Atom, resolving such conflicts in LyX files can cause unintended changes, such as the deletion of spaces. To avoid encountering conflicts, communicate with collaborators to avoid editing the same sections of a LyX file at the same time.

