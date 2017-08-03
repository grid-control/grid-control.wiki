# Branches

* The stable version of grid-control is managed in the **master** branch.
* The latest official development version is managed in the **testing** branch, and users are invited to test this version if they want to give feedback. In general, pull requests should be performed against this branch.
* Source code contributions should be done in a dedicated feature branch (eg. **fixing_xyz** or **new_feature_abc**). In order to add the new feature to the central repository, please create a pull request against the **testing** branch.
* All other branches in the official repository are private branches and should not be used in general.

# Deployment (for developers)

In order to check out a **complete** development environment for grid-control, the following steps need to be taken:

* `git clone https://github.com/grid-control/grid-control.git -b testing`
* `cd grid-control`
* `git clone https://github.com/grid-control/testsuite.git -b testing`
* `cd testsuite`
* `git clone https://github.com/grid-control/source_check.git -b master`

# Pull request checklist

* check out the **grid-control/testsuite** repository into the grid-control source directory and run the `test_testsuite.sh` script with python2, python3 at the very least and with pypy/pypy3 if available:
  * `test_testsuite.sh python2`
  * `test_testsuite.sh python3`
* check out the **grid-control/source_check** repository into the testsuite directory and run the script `prepare_commit.sh` to check the source code and update some auxiliary files
* go to github and create the pull request against the **testing** branch

# Debug mode

grid-control contains some very useful debugging tools to diagnose a "stuck" program.

* The debug console provides commands to inspect the active threads, their calls stacks and the local variables. It can trigger a tracing mode to inspect function calls (filter options are available) or resume the program flow (for a specified time or indefinitely). There are two ways to enter the debug console:
  * calling grid-control with the hidden `--debug-console` option will enter the debug console at the start, when the command line options are parsed
  * sending the SIGURG signal (`kill -SIGURG <pid>`)

* The tracing mode can be enabled using two different ways:
  *  from the debug console with the `trace` command
  *  with the hidden `--debug-trace` command line option, that allows to specify filter options (eg. `--debug-trace filename=xyz --debug-trace lineno=123`)

* If grid-control is not responding to signals, the current function call stack can be requested by creating a file called `gc_debug_stack.log` in the current directory of the grid-control process. A watchdog thread will check for this file every minute and fill it with the stack.

# Release checklist

* Run prepare_commit.sh (see above) to update version / NOTICE / docs / etc - and fix all  issues
* Create signed tag: `git tag -s r12345 -u 90C0F1B5214EFC867CDA2E4970DC5B60A4D0311D`
* Push tags with: `git push --tags`
* Upload _source distribution_ to pypitest / pypi: `python setup.py sdist upload -r pypitest -s -i 90C0F1B5214EFC867CDA2E4970DC5B60A4D0311D`
* Upload _binary distribution_ to pypitest / pypi: `python setup.py bdist_wheel upload -r pypitest -s -i 90C0F1B5214EFC867CDA2E4970DC5B60A4D0311D`
* Create the release [on github](https://github.com/grid-control/grid-control/releases/new)
