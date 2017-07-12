# Branches

* The stable version of grid-control is managed in the **master** branch.
* The latest official development version is managed in the **testing** branch, and users are invited to test this version if they want to give feedback. In general, pull requests should be performed against this branch.
* Source code contributions should be done in a dedicated feature branch (eg. **fixing_xyz** or **new_feature_abc**). In order to add the new feature to the central repository, please create a pull request against the **testing** branch.
* All other branches in the official repository are private branches and should not be used in general.

# Pull request checklist

* check out the **grid-control/testsuite** repository into the grid-control source directory and run the `test_testsuite.sh` script with python2, python3 at the very least and with pypy/pypy3 if available:
  * `test_testsuite.sh python2`
  * `test_testsuite.sh python3`
* check out the **grid-control/source_check** repository into the testsuite directory and run the script `prepare_commit.sh` to check the source code and update some auxiliary files
* go to github and create the pull request against the **testing** branch