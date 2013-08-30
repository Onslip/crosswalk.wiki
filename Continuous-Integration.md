# Continuous Integration

## About:
The Continuous Integration is very important to keep Crosswalk's high quality.<br>
From overall perspective, a patch’s life cycle could be:<br>
![patch life cycle](https://raw.github.com/crosswalk-project/crosswalk/master/wiki/images/patch_life_cycle.png?login=cmarcelo&token=b284847d6c2bbc7f9a803266363b4b0c) <br>
Style bot is for coding style checking. It can be combined with trybot.

Try bot mainly focuses whether coming patch set will break any build, might run some essential test cases as well. The purpose is to provide reviewer some additional information beyond code.<br>
Build bot will run plenty of test cases including functional tests(unit tests/ui tests/etc.) and performance tests(memory/binary size/start up time/etc.). Therefore, we can detect regression at the very beginning.<br>
Build bot will notify Reviewer and Contributor when it fails.

Code for build infrastructure is hosted at [https://github.com/crosswalk-project/build-infrastructure/tree/1469_work](https://github.com/otcshare/build-infrastructure/tree/1469_work).
## Build Bot:
### Status:
An initial build master is setup at [here](http://wrt-build.sh.intel.com/buildbot/waterfall).<br>
As the first step, Windows/Linux slaves are added to track [crosswalk's downstream chromium](https://github.com/crosswalk-project/chromium-crosswalk). They will automatically detect the change and do compiling/testing upon it.<br>
For now, it's building content shell and running webkit layout tests.
### Next:
Setup build bot for Crosswalk after the first buildable code base is ready.<br>
Integrate with Crosswalk's test framework.

## Try Bot/Style Bot:
### Status:
An initial prototype is hosted at [here](http://wrt-buildbot.bj.intel.com/buildbot/waterfall).<br>
It supports trying a patch based on the previous content shell based prototype.
### Next:
Integrate try bot with github's pull request.<br>
Setup try bot for content shell build, to try chromium/blink patches.<br>
Add style check step before trying to build and test.
