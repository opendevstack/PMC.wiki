## Issue #2

Hi OpenDevStack folks,
 
Welcome to the second edition of the ODS bulletin! Lots has happened in the last two weeks, so let's get right to it.
 
**What happened lately?**
 
_Ongoing work for release 2_

As mentioned last time, one major goal is to get rid of Rundeck. Now there is a first implementation to create projects and components via Jenkins pipelines. The PR for the provisioning app is https://github.com/opendevstack/ods-provisioning-app/pull/265, and the corresponding change that adds the project creation resources to ods-core is in https://github.com/opendevstack/ods-core/pull/227. The new component quickstarters live in https://github.com/opendevstack/ods-quickstarters. Browse through the code, provide feedback!
 
_Centralised configuration_

To make it easier to setup and configure ODS, we are reducing the number of required configuration files, which also prevents that parameters have to be duplicated. Further, the sample params are now part of ods-core to remove the need for a separate ods-configuration-sample repository. See PR https://github.com/opendevstack/ods-core/pull/93, which adds the new sample files and a script to manage them. Now there will be a few follow-up PRs that adapt the rest of ODS to point to the new configuration. Once that is done, the ods-configuration-sample repository will be removed.
 
**Noteworthy issues and pull requests**
 
- Replacing the Nginx-based auth proxy for RShiny with a more OpenShift-native solution: https://github.com/opendevstack/ods-project-quickstarters/issues/424
- A discussion about how testing of ODS quickstarters / shared library etc. could work: https://github.com/opendevstack/ods-jenkins-shared-library/issues/149. Share your thoughts!
- A couple of suggestions to improve the code quality: using Sonar (https://github.com/opendevstack/ods-provisioning-app/issues/187) and Snyk (https://github.com/opendevstack/ods-provisioning-app/issues/269). These might be good candidates for your first contribution to ODS :)
 
That's it for today, see you again in two weeks with an update!


***
## Issue #1

Hi OpenDevStack folks,
 
Welcome to the ODS bulletin 😊 I’ll try to send an email like this (roughly) every two weeks now, summarizing what happens in OpenDevStack land!
 
**What happened lately?**
 
_2.0 release update_

We finalized the scope for version 2.0 and narrowed down the release date to the week of 9th December. All issues that are part of the release are tracked in the 2.0 project on Github (https://github.com/orgs/opendevstack/projects/6). 2.0 will focus around 3 topics:
1.  Rundeck removal (to be replaced with a central Jenkins instance in the cd namespace)
2.  New quickstarter architecture (cleanup; allowing multiple repos to have e.g. private quickstarters; execution via Jenkins Pipelines within each initiative)
3.  Security improvements: no shared technical users (cd_user et al) anymore, and OAuth for SonarQube and Nexus
To find out more about (1) and (2), check out https://github.com/opendevstack/ods-project-quickstarters/issues/283, which also links to a PoC.
 
_Versioning_

We are revising the versioning scheme and release management. We will move away from SemVer, which we anyway never really followed, to a simple version number which increases with every version. The next version (currently known as “2.0”) will simply be “2”, followed by “3”, then “4” and so on. A new major version is expected every half year (likely in May and November). Patch releases are made as necessary. Further, all pointers (e.g. to the shared library, Jenkins master and agents) will target those major versions to ensure stability for projects.
 
**Noteworthy issues and pull requests**
 
- A discussion about a new “API Gateway” quickstarter: https://github.com/opendevstack/ods-project-quickstarters/issues/427
- A suggestion to improve the memory quota situation: https://github.com/opendevstack/ods-project-quickstarters/issues/423
- A PR to centralise configuration and remove the ods-configuration-sample repository: https://github.com/opendevstack/ods-core/pull/93
- A PR to bake naming conventions into the provisioning app: https://github.com/opendevstack/ods-provisioning-app/pull/234
 
See you again in two weeks with an update!
