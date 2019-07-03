This wiki collects Ben's proposed practices for collaborating on a project. These practices generally follow [Hunt Allcott's proposed workflow](https://github.com/huntallcott/lab/wiki/Overview) — if there is a question about a procedure that is not outlined below, check that resource first, and if necessary we will include a link or an overriding procedure.

Please see the [[Project organization]] page for an overview of the tools and directory organization we generally use for projects. 

## Collaboration tools and organization
Each project will use three primary collaboration tools: GitHub, Dropbox, and Google Docs. GitHub is used things which require version control—primarily code and the paper/slides writeups. We will also use GitHub Issues for tracking tasks (see details below). The GitHub directory structure will be:
* GITHUB/ *(Throughout, "GITHUB" is a stand-in for the name of the actual GitHub repo, such as "bblockwood/parking" or "bblockwood/lotteries".)*
  * build/
    * code/
      * SetGlobals.do 
        * *This file automatically sets filepaths so that scripts will run properly on each user’s system. Manually running this prior to any other script should ensure that each collaborator can run any analysis file.* 
      * This folder also contains scripts which clean and format raw data. 
  * analysis/
    * *This folder contains analysis scripts used in the final paper.*
    * code/
    * output/
      * tables/
      * figures/
      * numbersintext/
  * issues/
    * *This folder contains scripts and results used to explore particular github issues, when those issues require their own analysis. Each subfolder should be named with the number of its associated issue.*
    * 15/ *for example*
      * code/
      * output/
        * tables/
        * figures/
  * writeup/
    * code/
      * *Contains .lyx or .tex files for paper and slide decks.*
    * output/
      * Save .pdf output from paper or slide decks here.

Dropbox is used for sharing notes, records, background literature, and other shared reference material which doesn’t require version control. Directory structure is:
* DROPBOX/ *(Throughout, "DROPBOX" is a stand-in for the name of the actual Dropbox shared folder, such as "Parking" or "Lotteries", which may have a different path or folder name on different systems.)*
  * admin/
    * *Contains grant and funding information, this collaboration guide and other reference material.* 
  * data/
    * input/
      * Contains all raw data, including a file README.txt which lists all data and sources for replicability.
    * intermediate/
  * literature/
    * *Contains papers for shared reference, please use the naming convention “Authors_Date_AbbreviatedJournal.pdf” such as “Saez_2001_ReStud.pdf”.* 
  * notes/
    * Contains notes from meetings and other reference material. I prefer to use Google Docs for these, to allow remote contemporaneous editing. In that case, a web bookmarklet can be placed in the folder. 

# Task management
We use GitHub issue tracking to document and discuss project-related tasks. Whenever there is a new task to be done, one can create a new GitHub issue for that task, where progress, comments, and discussion can be posted. Each user can maintain their preferred notification settings—personally, I (Ben) set GitHub to email me each time a comment is logged. I can respond to the comment by replying to the email directly. Moreover, GitHub supports markdown with formatting and linking, which can be used to link to dropbox files, google docs, other supporting documentation, etc. Issues can be easily viewed, searched, and filtered via the GitHub site.

# Shared documents
Projects often spawn a great deal of documentation (meeting notes, draft surveys, lit reviews, etc.). We will use Google Docs for such documentation. Please use [this template](https://docs.google.com/document/d/1-LR3A2JFhklWdeNislNsY_s_j4P0ovQrYIyHX5ctKCk/edit#) for all gdoc notes. 

Google docs should be saved in dropbox (typically dropbox/notes) as web locations. On a Mac, you can just drag the web address into a folder and it auto-generates a .webloc bookmark link. However, PCs cannot open .webloc files, so if working with PC users, instead use the cross-platform filetype .url.

A shell script to convert .webloc -> .url is available [here](https://github.com/flagsoft/webloc2url). Drop the folder in Applications, then in Terminal, cd to the desired high-level directory, then execute webloc2url.sh and all the .webloc files contained in that directory (or subdirectories) will be duplicated to .url files. For example: 
```
cd "/Users/benlo/Dropbox/..."
/Applications/webloc2url-master/webloc2url.sh
```