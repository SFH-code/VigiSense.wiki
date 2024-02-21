# Commit messages
Please try to use the following guideline and format message when pushing to the repository:
1. Always commit to a branch and not to the main 
2. Try using the VS code extension when committing

Steps to push to the repo:

    git pull
    git add [files]
    git commit -m "[message]"
    git push

[Message] (commit message) shown on the commit line should follow the following convention:

    [Type] Message Issues(if applicable)
[Type] should state a single word explaining what the commit does. For example: [Functionality], [Bug], [Documentation]
Message should give further details of what has been changed (high level), try to keep it within 20 words. For example: Added functionality for bluetooth communication.

Commit message [issues](https://github.com/2468513H/VigiSense/issues) on the project.
It can be done by including one of the following keywords:

`close, closes, closed, fix, fixes, fixed, resolve, resolves, resolved` 

followed by a #number.

For example:

    [Functionality] Added sensor system implementation for an oximeter. Fixed #12, Fixed #13
- this commit would automatically close issues 12 and 13. 

## Branches
Before committing: you can check the branch you are on using:

    git branch -v -a

![image](https://github.com/2468513H/VigiSense/assets/77401199/bd9c97c1-0cab-4597-bc9d-22b66fd00fbc)

The branch is highlighted in green. 

To go to the branch you want to commit and push to, just:

    git checkout [Branch Name]

You can then follow the pull, add, commit and push steps mentioned above.


