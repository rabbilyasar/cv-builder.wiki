### Steps to do before starting work everyday.

Step 1.
Make sure you are on the main branch 
```
git pull
```
Step 2.
From there go to the current working sprint branch for e.g. `sprint1`
```
git pull
```

### Starting working with tickets

Step 1.
Go to your assigned ticket and create a new branch from the sprint branch. for e.g. `git checkout -b "CU-93wwt8_dockerize-react-and-drf_Rabbil-Yasar"`.This will create a branch and checkout to that new branch.

Step 2.
Once you are done creating the branch you can start working on your current ticket.

Step 3. 
Once done working make sure to commit with the `ticket-id` in the front. It can be found on the top of the ticket in the github logo. Convention: `CU-93wwt8 - This is a commit`. Make sure the commit is to the point and short. If you think there are lots of files and one commit is not enough, separate the files and make small commits.

Step 4.
Before pushing it try to merge it with the parent branch (in our case sprint branch) `git merge <parent_branch`, to see if there's any conflict. Resolve it if there's any. Then perform `git push`

### Creating a pull request
Once you are done pushing your code. Go to the repo and visit the pull request section. Then click `New pull request`. Select your designated base branch and compare branch and click `Create pull request`