# Branch Creation

## What Is a Branch in Git?

**A branch is a version of your repository, or in other words, an independent line of development**. A repository can contain multiple branches, which means there are multiple versions of the repository. Branches allow you to work on different parts of a project without impacting the main branch. You can even switch between branches and work on different projects without them interfering with each other. When the work is complete, a branch can be merged with the main project.

## When To Make a Branch

Whenever a developer wants to work on an issue/feature, a new branch must be created. The feature shall be developed within that branch and finally be merged with the main after review and testing. **Each branch should correspond to only one issue/feature.**

## Branch Creation

A branch can be made by navigating to the main page of the Carduino project on GitLab. There, by clicking on the plus and then selecting "New branch," the user can enter the information to create the branch. **Typically, the branch should be created from the main**, but you may have to create a branch from another branch.

## Branch Naming

**The branch name should correspond to the name of the issue(s) that the branch will focus on.** For example, a branch that is meant for solving an issue titled "Auto-Turn-Off" should be named "Auto-Turn-Off."


***

# CI/CD

## CI
The CI is split into two parts, namely the NPM and the arduino CLI.

## NPM

NPM is the build tool used to manage and install libraries for Vue. To download dependencies from Vue, you simply run the command NPM install inside of the web_app folder.

## Arduino CLI

The Arduino CLI is the build tool we use for managing libraries. If you use a library in the project that is not added to the setup build, you will fail the job build_hardware_component. To fix this issue you simply have to add in the line
`arduino-cli lib install "<library@version>"` in the setup-build-env.sh file.
If you fail for any other reason you can view the reason in the job description.

***

# Commit Guidelines

## What Is a Commit?

**A Git commit is like a snapshot of your project at a specific point in time**. When you make a commit, Git saves the state of your project, including all tracked files, and assigns a unique identifier (a commit hash) to this snapshot. It is important for recording changes to a repository and forms the backbone of version control, allowing history tracking, collaboration, and reversibility.

To read learn more about Git commits, refer to the following website: https://www.geeksforgeeks.org/what-is-git-commit/

## When To Create a Commit

**Git commits should be small, relevant, complete, and serve a single responsibility**. Rather than being time-based, **commits should be made on a feature basis**: when a working method is made, a typo/bug is fixed, indentation is corrected, etc...

Commits **should NOT** include a huge number of modifications that are unrelated. Instead, **each commit should only serve a single responsibility**, having related modifications only.

## Creating a Commit

A Git commit can be made either through the IDE or through the terminal.

#### 

## Commit in the IDE

You can create a Git commit by navigating to the "source control" tab within your IDE. If you are connected to the remote repository and have made any changes within the project, you may create a commit by entering a commit message and pressing the commit button. You may stage/unstage modified files depending on which modifications you wish to commit.

## Commit in Terminal

If you are connected to the remote repository and have made any changes within the project, you may use the command **git status**, in the terminal to view the current status of the repository. This will indicate which modifications are staged/unstaged. You may stage files individually with the command **git add fileName**, where fileName is the name of the modified file to be staged. You may also stage all modified files using the command **git add .** You may unstage modified files by using the command **git rm --cached fileName**. Use the command **git status** one last time to ensure all of the modified files you intend to commit are staged. Once you have verified, use the command **git commit -m "commit message"** to commit your modifications to your local repository.

**Make sure to pull every time before you commit!**

## Commit Messages

A Git commit message is a short note with each commit in a Git repository. It **shows what was changed and explains why those changes were made**, serving as an important piece of documentation in your version control process.

All Commits should follow the following naming convention: **#Related Issue number - Imperative statement describing the commit**

**Example**: "#11 - write helper function"

***

# Issue Creation

## When To Create An Issue

An issue must be created to encapsulate a **user story**, a **bug**, or a **task** to be completed. Issues help us track work and collaborate as a team.

## Issue Creation

In order to create a new issue, go to the main page of the project. Under "Plan," select Issues, and select the "New Issue" button in the top right corner of the screen.

## Title

The title should be a short text indicating what the issue is about. If the title consists of multiple words, the words should be **capitalized** **and separated by '-'**. Example: "Auto-Turn-Off"

## Description

* **User Story**: The first line of the description should be the user story that the issue concerns. It should follow the following format: "As a \<user\>, I want to \<feature\>, so that I can \<traceability\>"
* **Acceptance Criteria**: After the user story is written properly, create a "details block" from "more options" and name it acceptance criteria. Each of the acceptance criteria should be written in a checklist format in the detail block.

## Assignee

The issue should be assigned to the member(s) who will be responsible for completing the issue.

## Labels

The issue should be tagged with the appropriate label(s) that best characterize the issue. A number of labels have already been created; if none are suitable, create a new one accordingly.

## Traceability

Once all of the requirements above have been fulfilled, the issue can be created. Once created, copy the issue's reference by clicking on the three dots in the top right and then "Copy Reference." Navigate to the wiki under system requirements and paste under the corresponding requirement in checklist format.

***

# Iteration Planning

## What Is An Iteration Plan?

Iteration planning is an event in the Scrum framework where the team determines the product backlog items they will work on during that iteration and discusses their initial plan for completing them. The meeting will take no more than an hour, and it will include issue assignment, date assignment, and any other information necessary for completing the issues.

## When Do We Hold Iteration Planning Sessions?

Our Iteration plans will take place **every Monday**, right after the review and retrospective for the iteration from the week before, from **16:30 to 17:30**. The meeting will be in person on campus, and the location for the meeting will be revealed on the day of the meeting.

## When Can I Start Working?

Members can start working on their assigned issues/tasks right after the iteration planning meeting. They must work on delivering their assigned issues before the designated deadline. Members can ask for help either through the communication networks or during the standup meetings held on Wednesdays.

[Iteration Planning Template](https://docs.google.com/spreadsheets/d/1MUZfBgc5ZaMfEOtY21KRUcBhBrfPe5txc02yZ8z8Bss/edit?usp=sharing)

***

# Iteration Retrospective

## What Is An Iteration Retrospective?

Iteration retrospective is an event in the Scrum framework where the team reflects on the previous iteration to identify issues/strengths within the SCRUM management of the previous iteration. The meeting will take no more than 45 minutes, and it will include a discussion about what went well, what could be improved, and action items to improve the SCRUM Team for the next iteration. This meeting will focus on the SCRUM Team only.

## When Do We Hold Iteration Retrospective Sessions?

Our Iteration retrospectives will take place **every Monday**, right after the iteration review for the previous iteration, from **15:50 to 16:30**. The meeting will be in person on campus, and the location for the meeting will be revealed on the day of the meeting.

[Iteration Retrospective Template](https://docs.google.com/spreadsheets/d/1SCNGCfAtsZUElG7b7jKdS5dQuUFynVOoGCph7ZnGM6k/edit?usp=sharing)

***

# Iteration Review

## What Is An Iteration Review?

Iteration review is an event in the Scrum framework where the team demos the deliverables achieved during the iteration to the Product Owner. The meeting will take no more than 20 minutes, and it will include a demonstration of deliverables, providing feedback for the deliverables, and identifying any action items for the next iterations. **This meeting will focus on the product only.**

## When Do We Hold Iteration Review Sessions?

Our Iteration review will take place **every Monday**, from **15:30 to 15:50**. The meeting will be in person on campus, and the location for the meeting will be revealed on the day of the meeting.

[Iteration Review Template](https://docs.google.com/spreadsheets/d/1OX5jPVoWCbkYTBYzkHkEsP-Lfq4Rvo-p61njBOE7UVA/edit?usp=sharing)