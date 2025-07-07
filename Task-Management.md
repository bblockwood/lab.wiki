We use GitHub issue tracking to document and discuss project-related tasks.

#### Table of contents

* [Creating issues](#creating-issues) 
* [Closing issues](#closing-issues) 
* [Posting results in issue threads](#posting-results-in-issue-threads) 
* [Writing with Markdown](#writing-with-markdown)
* [Linking to specific content](#linking-to-specific-content)
    * [Linking to a file](#linking-to-a-file)
    * [Linking to an issue post](#linking-to-an-issue-post)
    * [Linking to lines of code](#linking-to-lines-of-code)
* [Editing LyX files](#editing-lyx-files)
* [Further resources](#further-resources)

## Creating issues 

Issues should represent defined tasks, evident from the title, like “Standardize citation formatting” (rather than, say, “Citations”). The description should include a brief overview of the goal to be accomplished with this issue. Issues can be assigned to the person most directly responsible for carrying them out, and assignment can be changed over time to reflect whose court the ball is currently in. When creating issues on the GitHub website, remember to tag everyone who might want to see comments relating to the issue. If not specifically addressed in the description of the issue, you can add "cc @user1 @user2 ..." to the end of the description for the issue to automatically subscribe them to updates.

## Working on issues

Unless otherwise instructed, any code work pertaining to an issue should be performed on an issue-specific branch created for the purpose, with a name like `iss12-add-date-fixed-effects` or something similarly descriptive. 

Whenever some result (like a screenshot, regression, or a parameter estimate) is posted to a given issue *ZZ* on GitHub, the commit that produced that output should also be pushed to GitHub in the `issZZ` branch. The commit message should include the tag `#ZZ` at the end, with a brief descriptive message. If the output is something that does not otherwise appear in the paper—such as an experimental screenshot or parameter value—that output should be saved to the repository's subdirectory `issues/issZZ`. This procedure will make it easy to replicate the result and preserve access to it as the project progresses. The directory can be completely overwritten with new output for each subsequent post and deleted when closing the issue, because the output will be accessible via the version history from past commits, and via the links auto-posted on the github issue.

When the issue work is completed and ready to be merged into `main`, the assignee should create a pull request whose title tags the issue number (e.g., "Add date fixed effects (#12)") which will then automatically link that pull request to the issue where this work has been documented. Add a pull request memo very briefly summarizing what the PR accomplishes. Extensive documentation is not necessary, since one can always refer to the linked issue for more discussion and information. But if there are any specific things the PI should review when glancing at the pull request, that should be mentioned in the PR memo. The PI will then review the PR and merge into `main`. 


## Closing issues

When closing an issue, add a "Summary: ..." message in your closing comments that briefly describes what changes and decisions were made in the issue with stable links to relevant code and files (i.e., not a link to the version on the `main` branch, but to a version associated with a certain commit related to the issue). 


## Writing with Markdown

The easier your comments on an issue are to digest for the reader, the better. Creating lists, differentiating code from regular text, and including images can help. See the guide [here](https://guides.github.com/features/mastering-markdown/) to learn more about how to format text and media in using Markdown.

Markdown also supports LaTeX-style formatting for mathematical expressions, which is useful if you need to include equations or symbols in your comments. See the guide [here](https://ashki23.github.io/markdown-latex.html#latex) to learn how to denote LaTeX-style equations and mathematical notation in Markdown.

When adding images to a comment, it's typically better to drag and drop (i.e., upload) the file to your post rather than use copy and paste. When you upload the file, you can resize it by changing the "width" parameter in the link that's generated for displaying your file.

Note that in an ordered list (i.e., a list with numbers), Markdown automates the numbering so even if you don't type 1., 2., 3., your numbers may still render that way. So, preview your comment before posting and make adjustments if necessary. One way to get around this is to replace the periods after your numbers with another character (e.g., / or ,) since it won't be recognized as part of an ordered list.

Within a list, you may want to add another level to your list or a paragraph or image below the initial text in your list that's still aligned with the initial list text. In order to have this alignment, you need to precede the text creating the next level of your list, your paragraph, or your image with enough spaces to align the first character of your new list/paragraph/image under the text of the preceding list level, as in the example below.

Code:

```
1. The first level of the list

   1. The second level of the list

      - The third level of the list

        A paragraph under the list.
```

Display:

1. The first level of the list

   1. The second level of the list

      - The third level of the list

        A paragraph under the list.

Note that the second `1.` is under the `T` in `The` from the first list level. Similarly, `-` is under the `T` in `The` in the second list level. The `A` starting the paragraph under the third list level is also aligned under the `T` in `The` in the third list level. You can use the same method to align an image under list text.


## Linking to specific content

It is often useful to include in an issue post a link to a *very specific* bit of content. For example, instead of stating that you have added a new figure to the output folder, say that you have added a new figure `here`, with the word `here` perma-linked to that specific file on github. Then any future viewer can easily look at the exact output to which you are referring. Or, if asking a question like "what did you mean in your post above?" it is useful to perma-link the word "above" to the specific post in question. Or if asking about a specific section of code, it is useful to link to those precise lines of code for reference. Etc. Here, we describe a number of methods for linking to specific content. 

### Linking to a file

When closing an issue or referencing a version of a file related to a specific commit, you will often want to include a stable link to a file. You can link to any file on GitHub by simply copying and pasting the relevant link into your comment (you can use Command+K on a Mac or Ctrl+K on Windows to add a link to text -- see [here](https://docs.github.com/en/get-started/using-github/keyboard-shortcuts) for more keyboard shortcuts). 

To find the link to a file on `main`, you can go to the "<> Code" tab on the homepage of the repository on github.com, navigate to the file within the site, and then copy the URL once you've arrived at your target file. The link will have the following general form: https://github.com/user/repo/blob/main/path_to_file, where `user` is the owner of the repository, `repo` is the name of the repository, and `path_to_file` is the same path to the file that you would have on your local system from the relevant repository folder. 

For branches other than `main`, you can switch to viewing another branch on the repository homepage by clicking the button above the code that says `main` (the number of branches is listed beside this button) and choosing to view another branch. The link you find to the relevant file would have the name of the branch in place of `main` in the example URL in the preceding paragraph.

The versions of the files that are linked to in the preceding examples, however, will change as commits are made, since the link will always navigate to the most recent version of the file. You can, however, find a stable link to a specific version of a file that's associated with a particular commit. To find the link you need, click the text in the top right corner of the rectangle on the repository homepage that displays the code--the text will read "# commits" where `#` is the total number of commits that have been made. You will then see a list of all commits and can select the relevant one. Opposite of the commit message (on the right-hand side), there will be a "Browse Files" button. After pressing this button, you will be able to navigate through the codebase as it was after that commit was made. You can then find the stable URL associated with your chosen commit by navigating to your target file. In place of `main` or the name of a branch, the URL will have a series of numbers and letters to identify the commit.

Instead of pressing the "Browse Files" button, after clicking on the relevant commit, you will see all of the files changed in that commit and can click the three dots that appear opposite of the name of a file (on the right-hand side) and choose "View file" to navigate directly to a file. You can then copy the URL to obtain a stable link.

### Linking to an issue post

To link to a specific post in a github issue, click the `...` button in the top right corner of the post, and select "Copy link". 

### Linking to lines of code

You can also link to specific lines of code in a comment. To do so, you will need to generate a unique link that references those lines of code and then paste that link into your comment. To generate the link, navigate to the file of interest (see the "Linking to a file" section above for help with this). Then, highlight the lines of interest. To highlight one line, click on the number of the line on the left-hand side, as in the image below. To highlight a series of lines, click on the first line, hold down the Shift key, and click on the last line in the series. Next, click on the button with three dots that appears to the left of the first line you selected and click "Copy permalink." If you select "Copy lines," the code itself rather than a reference to the code will be copied. The link will have the following general form: https://github.com/user/repo/blob/branch/path_to_file#LXX-LYY, where `XX` is the number of the first selected line and `YY` is the number of the last selected line.

[[Images/Linking to Code.PNG]]

After pasting the copied link into your comment, the code will appear as in the file and serve as a link to the file (once commented or previewed), as in the example below.

[[Images/Example Code Reference.PNG]]

## Editing LyX files

Conflicts in many files can be resolved manually, using a code editor like BBEdit or Atom, or by using a merge resolution tool like DiffMerge. (Note that if using Atom, you should turn off the default setting to remove whitespace at the end of lines, as this corrupts LyX documents.) However, even under the best of circumstances, merges are annoying to resolve. To avoid encountering conflicts, it is best to communicate with collaborators to avoid editing the same sections of a file simultaneously.

## Further resources

Our issue management philosophy is drawn from the [GS Lab method](https://github.com/gslab-econ/ra-manual/wiki/Issues) for handling issues. When in doubt, consult that resource.