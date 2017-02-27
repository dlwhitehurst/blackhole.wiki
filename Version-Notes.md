# Introduction

I plan to use a modified version of semantic versioning [http://semver.org/](http://semver.org/). I like the use of dash(-) SNAPSHOT for development, then dash(-) RC for release candidate, and then dash(-) RELEASE for the publicly tagged and downloadable code-base

# Latest News

Blackhole is currently set at v0.1.0-SNAPSHOT. This version will remain until all associated issues (related to Milestone) are complete. At that time, the POM version will be updated to v0.1.0-RC, committed, and the project will be packaged and deployed to an EC2 instance (using production data) for user acceptance testing (UAT). After UAT, bugs may be recorded as new issues, fixed, and then once everything has been fixed, the POM will be updated to v0.1.0-RELEASE, committed, packaged, and deployed to production EC2 for use.

If during UAT, bugs are found, a branch will be created e.g. v0.1.0-RELEASE and development will proceed on branch until all associated issues are complete. At that time, the branch will be merged with Master, tagged, and a release of v0.1.0 will formally occur (again as v0.1.0-RELEASE).