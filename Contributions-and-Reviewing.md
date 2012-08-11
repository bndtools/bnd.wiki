## Motivation
After going through a new and rather painful contribution/review process last week I decided to write down the contribution rules for bnd. Since bnd work is unpaid and I am quite busy with another endeavor I have to optimize the process for me so I can be able to continue my work on bnd. Therefore, the purpose of this process is egoistically to minimize _my_ work when other people want to contribute or help reviewing while at the same time providing structure for people to participate.

> Peter Kriens

## Benevolent Dictator
bnd is managed with the _benevolent dictator_ model_, in this case Peter Kriens. That is, he is the final arbiter and "owns" the source tree. In this article, that person is called the pip (primes inter pares).

## Branches
There are the following primary branches. 

* **master** - The _master_ branch is the current working version in the field. Bug fixes are done in this branch, this is the branch that must be used in the maven bundle plugin and in bndtools.
* **next** - This is the branch for the next release. Code in this branch can be experimental and should not be considered fully stable. This branch is baselined against the _latest_ master version and changes in the master branch are used to rebase the next branch. Whenever next is pushed it must be a complete superset of the current master branch.

## Contributions
Committers to bnd are free to make minor bug fixes or small enhancements on the master or next branch. Use your judgement to file a bug first to notify others. The pip will rebase the next branch regularly on master to capture these changes. If there is any doubt if the change might raise contention, raise a bug and discuss the issue first.

People without commit rights can raise a pull request for a fix on master which will be merged with the master branch and used to rebase next. Committers may merge the request if they have time and deem the request worthwhile and not contentious. These pull requests **must** contain a test case that verifies that the bug is solved.

Major new functionality that cannot be written as a plugin or has a huge advantage to be in bnd can be proposed in an issue. This issue can be used to discuss the function and provides the place for a pull request. Pull requests **must** contain extensive test cases to verify the new functionality and to understand the impact. Only in rare cases must they change other test cases. Only the pip must merge this functionality with the next branch. Please indicate in the issue if you're working on a solution so that others can also take up the issue if they want.

Though some promote small commits, this pip prefers complete commits over many small changes to prevent [loosing the sight of the forest for the trees](http://en.wiktionary.org/wiki/see_the_forest_for_the_trees). It is understood that this is not mainstream.

## Review
Since bnd is used in more and more places there is a need to make sure that it remains backward compatible and no unwanted code creeps into it. 

The review process is therefore broken into two phases.

* continuous - Anybody, and you're urged to do this, can follow the issues and commits to the master and next branch. There is no a priori approval process but anybody can raise issues if they so desire.
* review period - When a next branch is deemed ready the pip announces a review period with a release document and a merging master with next. The master branch is continuously built and the binaries are staged so anybody can test and review them.

## Versioning
bnd uses the OSGi defined semantic versioning as it is embedded in its own code. The next and review branch must track changes in master since the master can change with micro releases for bug fixes. Minor or major changes are **not** allowed for master. Both review and next must be baselined on the latest master whenever they are pushed.

bnd will also use the staging model. The continuous built will stage the binaries until the master is approved manually. Masters cannot be overwritten.

## Micro Release
Micro changes in the master branch are only staged, they never become master. That is these releases reuse the same version number with a different qualifier. The major.minor.micro must, however, always be larger than the last released version which is read-only.

## Major Release
A major release can be done after the review period. At this point the last built binaries are no long staged and become "master". The pip will announce this on the mailing list with the shas of the binaries and the tag of the git repository that was used to built them.


