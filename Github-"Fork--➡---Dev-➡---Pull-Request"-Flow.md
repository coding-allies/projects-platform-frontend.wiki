# TLDR; How to do code contribution
This will be the main flow for open source contributions.

### Fork
1. Fork the repo by clicking "Fork" on the top right of this page.
1. This will start a flow of creating the repo under *your* Github account. This is what we **need** to happen, even if it might seem odd the first time. This is just the traditional way to contribute to open source.
![Screen Shot 2020-09-20 at 4 36 04 pm](https://user-images.githubusercontent.com/3733773/93724837-73b61880-fb5f-11ea-9ebb-31381706ab47.png)
1. Clone your GitHub to your locale machine.
1. In your local machine, navigate to the GitHub repo for the project. 
1. From this folder do the following steps:
1. `git remote add upstream https://github.com/shescoding/projects-platform-frontend.git`
1. `git fetch upstream`
1. `git checkout master`
1. `git merge upstream/master`
1. `git remote -v` should show (NOTE: nurmerey is example username. This should be your username in the console instead):
```
origin	https://github.com/nurmerey/projects-platform-frontend.git (fetch)
origin	https://github.com/nurmerey/projects-platform-frontend.git (push)
upstream	https://github.com/shescoding/projects-platform-frontend.git (fetch)
upstream	https://github.com/shescoding/projects-platform-frontend.git (push)
```

### Dev
1. Clone the forked repo to your local machine. 
2. Follow the installation guide in the [wiki](https://github.com/shescoding/projects-platform-frontend/wiki).
3. Create a feature branch with the appropriate name, ex: "feature-filter-api" and go ahead and code up the solution for the issue at hand.
![Screen Shot 2020-09-20 at 4 13 22 pm](https://user-images.githubusercontent.com/3733773/93724819-410c2000-fb5f-11ea-8706-6d7a5ad0c9c3.png)


### Create a Pull Request (aka PR)
1. One way to create a PR is to just use Github App interface "Branch -> Create Pull Request" from the branch you have worked on. [Here is another way of doing it](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request-from-a-fork).  
  
![Screen Shot 2020-09-20 at 4 10 49 pm](https://user-images.githubusercontent.com/3733773/93724847-8f212380-fb5f-11ea-8cca-f3abce77dfcb.png)
![Screen Shot 2020-09-20 at 5 49 06 pm](https://user-images.githubusercontent.com/3733773/94865941-4e44cc80-03f3-11eb-9d11-5b29cce227ad.png)  

 Example PR from fork: https://github.com/shescoding/projects-platform-frontend/pull/129   

2. In the pull request interface that you see in Github:
   - Make sure to look into 2 tabs - **"Conversations"** and **"File Changes"**. 
   - In "File Changes" - make sure all the diffs (red and green changes) look correct. This is a good opportunity to catch extra "console.log" or wrong file or variable names. 
   - In "Conversations":
     - If this PR is has a frontend change - please attached a screenshot that demonstrates it.
     - `yarn test -u` update snapshot test
     - Shortly summarize the impact of this change, and how you tested it.
     - As someone to review this pull request.  
![Screen Shot 2020-09-20 at 4 19 05 pm](https://user-images.githubusercontent.com/3733773/93724766-eecaff00-fb5e-11ea-98bd-9a3fa9560cdc.png)

  - It is ok to get a PR when it is not yet ready. This provides visibility to your work and might help you discuss a solution with other collaborators. If this is a case add a "WIP" (Work In Progress) label to it. Remember to remove it when this is over.  
3. Go ahead and click "Publish".

#### Useful materials:
- [Configuring a git remote for a fork](https://garygregory.wordpress.com/2016/11/10/how-to-catch-up-my-git-fork-to-master/#:~:text=Catching%20up%20a%20git%20fork,the%20local%20branch%20upstream%2Fmaster.&text=Check%20out%20the%20master%20branch%20from%20your%20local%20fork.&text=Now%20merge%20the%20changes%20from,into%20your%20local%20master%20branch.)
- [Syncing a fork](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork)