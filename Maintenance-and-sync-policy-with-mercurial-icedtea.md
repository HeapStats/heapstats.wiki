# Maintenance and sync policy

***NOTE***: This page shows how maintainers maintain and sync the codes between github and icedtea.
If you are contributor, you do not need to read this. If you are maintainer, you MUST read.

## Repository and Branching model

Repository and Branching flow chart is as below.
We use several repositories and branches as master, develop, release and feature branches.

 * **master**: [heapstats@icedtea](http://icedtea.classpath.org/hg/heapstats)
 * **release**: [heapstats-2.0@icedtea](http://icedtea.classpath.org/hg/release/heapstats-2.0)
 * **develop**: [master@github](https://github.com/HeapStats/heapstats)
 * **feature branches**: topic-branch@github, someone's awesome-featured-branch.

![Repository and Branching model](https://github.com/HeapStats/heapstats/wiki/images/repos.png)

### merge from topic-branches

0. Install [hub](https://github.com/github/hub) and alias it.
1. Report to [bugzilla](http://icedtea.classpath.org/bugzilla/) and get Bug ID.
2. Review, comment and test to ready merging.
3. Get a URL of Pull Request, e.g., https://github.com/HeapStats/heapstats/pull/1
4. `git am -3 <above URL>` at your local repository of `master`. If you get a conflict, fix it and `git am -continue`.
5. Add a small fixes at local repository.
 * ChangeLog
6. Commit the fixes and modify commit-message(s) to follow the icedtea format style[1].
 1. PR have a single commit: `git commit --amend`
 2. PR have multiple commits: commit the change of 5. and `git rebase -i origin/master`
7. `push -u origin master`

[1]: Example of icedtea formatted message.
```txt
Bug 2797: Sync docs and config between icedtea and github
Reviewed-by: yasuenag
http://icedtea.classpath.org/bugzilla/show_bug.cgi?id=2797
Closes #<Number of issue on github>
```
