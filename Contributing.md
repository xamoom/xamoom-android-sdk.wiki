If you're a developer who wants to work on the xamoom-android-sdk source code and submit your changes for consideration to be merged into the master branch, here's how.  

_Thanks to ["RestKit"](https://github.com/RestKit/RestKit) for their developer guide, which was the basis for ours._

# Step-by-step

1. Fork on GitHub (click Fork button)
2. Clone to computer ``` git clone git@github.com:you/xamoom-android-sdk.git ```
3. Set up remote upstream ``` git remote add upstream git://github.com/xamoom/xamoom-android-sdk.git ```
4. Create a branch for new issue based on the dev branch ``` git checkout -b 100-new-feature development ```, if you don't have a bug report no worries just skip the number 
5. Develop on issue branch.
6. Commit changes to issue branch. ``` git add . ; git commit -m 'commit message' ```
7. Fetch upstream ``` git fetch upstream ```
8. Update local master ``` git checkout master; git pull upstream master ```
9. Repeat steps 6–9 till dev is complete
10. Rebase issue branch ``` git checkout 100-new-feature; git rebase master ```
11. Push branch to GitHub ``` $ git push origin 100-new-feature ```
12. Issue pull request Click Pull Request button