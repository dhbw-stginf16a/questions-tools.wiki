As decided in the first meeting, the questions will be managed and stored with git using GitHub as plattform provider to collaborate.

# Preparations

Git can be downloaded from the official [Webpage](https://git-scm.com/).

# Usage

All works takes place on the **master** Branch. We won't hazzle with different branches and merge request and simply push everything into a single branch.

## How to create questions

Questions should only be edited using the [Editor](https://github.com/dhbw-stginf16a/questions-tools/releases). The editor supports all types of supported questions and offers a three-state-approval system. Every question, which is work in progress should be in the draft state. Once a question is finished it can be set into review-state so someone else could review and approve it.
Only approved questions, which have been approved will be included in a release.

## Builds and Releases

Every time new commits are pushed into the GitHub repository Travis will be triggered to automatically test and build the project using a self-written [Parser](https://github.com/dhbw-stginf16a/questions-tools/blob/master/parseQuestion.py).
This ensures the integrity of the questions and generates one large file, as specified in the [[Filestructure|Datastructure-for-Questions--JSON]], to share it with the other teams.

A question with errors in draft-state will only trigger warnings. Everything broken in review or approved state will make the script fail (The current build status is visible in the small icon on top of the Readme or on Travis).

If a commit is tagged the single file with all questions will also be [released](https://github.com/dhbw-stginf16a/questions/releases).
 

