### Bugs in open source code
Our goal is to create a tool that can be applied to any open source Java or Scala project.

Here are some examples of bugs or issues that we have found:
* [Tomcat](https://github.com/apache/tomcat/pull/13).
* [Bouncy Castle](https://github.com/bcgit/bc-java/pull/87).
* Soot: [here](https://github.com/Sable/soot/pull/244), [here](https://github.com/Sable/soot/pull/261), and [here](https://github.com/Sable/soot/pull/260).
* More bugs and issues can be found on the [Bixie](http://www.csl.sri.com/bixie-ws/) tool website.

We found a lot more things where code was plain unreachable, but we don't report them because it would generate a lot of spam. We only report bugs if we believe that they can actually cause a problem and if there is no comment nearby indicating that it is a known problem.