There are multiple ways to sync the fork up with the r-lib upstream. This is one method. 

Viewing the changes in `NEWS` is the easiest and most important step to ensure any new linters do not conflict with our lab standards. 

## Resync Steps
1. go to `r-lib_upstream` branch on our `uclahs-cds/lintr` repo.
2. click "sync fork"
3. checkout the `r-lib_upstream` branch if it isn't checked out already on GitHub.
4. create a branch off of `r-lib_upstream` branch where your updates to configuration will be made.
5. compare changes or create PR based off `uclahs-cds/lintr` `master` (`main`) branch and your new resync branch.
6. View important changes in `NEWS`, as described below.
7. Pull `uclahs-cds/lintr` `master` (`main`) changes into your resync branch.
8. Update your resync branch configs to account for any changes since the fork was last synced.
9. Merge branch into `master` (`main`)


### Check News
_Please check `NEWS` from r-lib to see what configuration changes you may need to make to the `.lintr` configuration files._

From the `NEWS` file, please note if:
1. any new "defaults" were added. 
<br>&emsp;_Note: "defaults" in r-lib are things that conform to the tidyverse style guide._

2. any new linters were added that the lab might want to enable outside of the defaults.

3. any other changes to linters that might change how to specify them in the config.
<br>&emsp;_e.g. name changes, parameter changes/additions, etc._