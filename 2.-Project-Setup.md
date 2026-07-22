This section will provide setup as well as extremely important details for all members of the team. This is **must read** before starting work. A couple of new features have been added to this repository as well, so make sure to read everything.

## Initial setup

### VSCode setup
we usually use Visual Studio Code for software development. You may download VSCode [here](https://code.visualstudio.com/download?_exp_download=fb315fc982). Make sure you download VScode for the right operating system and architecture (MacOS, Linux, Windows). Once installed, you can clone the repository from any directory by running:

````
git clone git@github.com:mcgill-robotics/drone-2027.git
````
Once cloned, there are a couple of new features that have been implemented.

### Pre-commits and GitHub Actions (CI/CD)
The .pre-commit-config.yaml is a yaml file that defines the configuration of the pre-commit hook we will use. This hook formats any code that will be pushed into development branches, just to keep code consistency across the repository. This file is not to be touched and requires two minor steps to set up. These commands need to be run in the same directory path as the yaml file.
````
pip install pre-commit
pre-commit install
````
Its usage is pretty evident after writing code. When pushing to branches, the commit may get refused, as the hook will catch the modified files and run formatters on them, creating new changes. All that needs to be done is to re-add those files to the commit and push the changes. The hook will mainly fix indentations, extra spaces, unused imports, and other minor things.

Right next to the main bar, a yellow dot, red cross, or checkmark will show up. This is the result of GitHub Actions running checks on the code. If a red cross appears, clicking on it will bring you to the logs, in which you can inspect the errors and correct them before doing pull requests.

### Pipeline for developing features
The feature development is as follows:
````
1. After discussion, an Issue will be created and assigned to members. These Issues can be found on github's issues page.


2. The issue will have a rundown of what needs to be implemented and tested.


3. The issue will have a number associated with it. Branches can be created by forking from
 `develop`, and the branch name must contain that number. For example: an issue $8 may be named
 as 8-fix-mavros-fcu-url. This is to provide consistency across development.


4. Within your branches, you can do anything you want (you can create any amount). 
After pushing changes to your branch, a pull request must be created with the issue number. 
Provide a rundown of what the changes accomplish.


4.5 The pre-commit hooks will run over the files before pushing code.


5. If any merge conflicts show up, fix the conflicts manually. It is highly suggested to do a `git rebase develop` and push again.
````
This workflow should be replicated for all development branches. 

## Virtual Machines and Docker



 