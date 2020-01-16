Release timeline: May 2020. Theme: Quality

# Work Packages for OpenDevStack 3.0 with owners

### Project Provisioning Testing
**Owner(s):** @hugowschneider, ? / **Size:** M / **Benefit:** Reliable provisioning, more confidence in changes / **Ticket(s):** [#342](https://github.com/opendevstack/ods-core/pull/342), [#343](https://github.com/opendevstack/ods-core/issues/343), [#341](https://github.com/opendevstack/ods-core/issues/341)

Write automated tests for project creation. Should probably be E2E tests mostly. Run e.g. in Travis or Github Actions.

### Quickstarter Provisioning Testing
**Owner(s):** @hugowschneider, ? / **Size:** M / **Benefit:** Reliable quickstarters, more confidence in changes / **Ticket(s):** ?

Write automated tests for each quickstarter creation. Should probably be E2E tests mostly, ideally all the way from provisioning through to running component. Run e.g. in Travis or Github Actions.

### Image Building Testing
**Owner(s):** @henrjk / **Size:** S / **Benefit:** Reliable images, more confidence in changes / **Ticket(s):** ?

Write automated tests for all images (Jenkins master/slave/webhook-proxy, SonarQube). Ideally for CentOS and RHEL. Run e.g. in Travis or Github Actions.

### SonarQube Pull Request integration
**Owner(s):** @michaelsauter / **Size:** M / **Benefit:** Improve code quality, bring SonarQube closer into feedback loop / **Ticket(s):** [#174](https://github.com/opendevstack/ods-jenkins-shared-library/issues/174)

Annotate pull requests with feedback from SonarQube.

### Refactor provisioning app authentication
**Owner(s):** @oalyman, @stitakis / **Size:** L / **Benefit:** Better security / **Ticket(s):** ?

Users should not need to enter their password in the prov-app, but rather authenticate via OpenID Connect. Further, the prov-app should use a technical user to communicate with other services such as Jira, Bitbucket, etc. if possible

### Gateway quickstarter
**Owner(s):** @gerardcl / **Size:** M / **Benefit:** Plug-and-play gateway quickstarter / **Ticket(s):** [#56](https://github.com/opendevstack/ods-quickstarters/issues/56)

Investigate multiple options (e.g. Kong, Gloo, Nginx, ...) and provide one good default.

### Good Scala quickstarter
**Owner(s):** @oalyman / **Size:** S / **Benefit:** More useful Scala quickstarter / **Ticket(s):** ?

Using Play framework. Retirement of Akka based quickstarter.

# Suggested Work Packages for OpenDevStack 3.0 which did NOT find a owners yet

### Shared Library Testing
**Owner(s):** ? / **Size:** M / **Benefit:** Reliable pipelines, more confidence in changes / **Ticket(s):** [#149](https://github.com/opendevstack/ods-jenkins-shared-library/issues/149), [#146](https://github.com/opendevstack/ods-jenkins-shared-library/issues/146)

Write automated tests for the shared library. Could be a mixed of tests with mocks and E2E tests. Run e.g. in Travis or Github Actions.

### Proper templating for quickstarters
**Owner(s):** ? / **Size:** S / **Benefit:** Easier to write and modify quickstarters / **Ticket(s):** [#15](https://github.com/opendevstack/ods-quickstarters/issues/15)

Instead of `sed` replacements, use a proper templating approach to render e.g. `Jenkinsfile.template` or `sonar-project.properties.template`.

### GitHub Changelog Automation
**Owner(s):** ? / **Size:** S / **Benefit:** Quicker to create a release / **Ticket(s):** [#197](https://github.com/opendevstack/ods-core/issues/197)

The changelog should be auto-generated from pull requests so that no manual process is required.

### Move provisioning app to central CD namespace
**Owner(s):** ? / **Size:** M / **Benefit:** Simplify ODS installation / **Ticket(s):** ?

Most ODS users do not develop on the provisioning app, therefore ODS should ship with just one provisioning app, located in the central CD namespace by default. That would also mean we have one running Jenkins in the central CD namespace which will make it easier to build custom images (such as docgen) easily. Users who also want to develop the provisioning app should be provided an alternative way to still develop on the prov app. This change requires a modification of the shared library as well to allow deployment into the `cd` namespace.

### Component Health Checks
**Owner(s):** ? / **Size:** M / **Benefit:** Zero-downtime rolling deployments / **Ticket(s):** [#11](https://github.com/opendevstack/ods-quickstarters/issues/11)

Add a `/health` endpoint to each quickstarter and configure a readiness check against it.

### Documentation re-organisation, extension, cleanup ...
**Owner(s):** ? / **Size:** M / **Benefit:** Easier to find relevant information; clearer for contributors / **Ticket(s):** [#20](https://github.com/opendevstack/ods-documentation/issues/20), [#25](https://github.com/opendevstack/ods-documentation/issues/25), [#24](https://github.com/opendevstack/ods-documentation/issues/24), ...

The documentation has actually three main target groups: users (people who create projects and build components using quickstarters), administrators (maintaining an OpenDevStack installation) and contributors (developers working on OpenDevStack itself). The documentation should reflect this. Further, where documentation is written (location of the files, how they are linked etc.) is still a bit unclear and can be improved.


# Completed Work Packages for OpenDevStack 3.0

### Proper Quota Support for build environment pods
**Owner(s):** @michaelsauter / **Size:** S / **Benefit:** Less resources used, easier to adapt to different needs for users / **Ticket(s):** [#173](https://github.com/opendevstack/ods-jenkins-shared-library/issues/173)

Build slaves should have CPU and memory constraints assigned (fitting to the requirements of the language/framework used). The shared library should expose an easy way to customise those constraints.


# Quickstarter ownership and quality improvements

Every quickstarter should have at least one maintainer. There could be more maintainers, and maintainers might rotate for every ODS release cylce (half-year). A maintainer should:

* ensure that used dependencies are up-to-date
* ensure that all features (e.g. SonarQube) work out-of-the-box
* ensure that Nexus is configured correctly as a proxy if applicable
* ensure completeness of documentation
* keep an eye on issues on GitHub related to the quickstarter, and answer questions as much as possible

**Being an owner does not mean that you need to provide support to users! Users needing help need to ask on GitHub and/or within BI platforms**

Having no maintainer for a quickstarter means that this quickstarter is not suitable to be shipped with ODS. As a consequence, that quickstarter should not be part of `ods-quickstarters` going forward, and will have to be moved to some other repository which users of ODS may still use in their installation, but at their own risk.

Owners:

* airflow-cluster: @hugowschneider @gerardcl
* be-golang-plain: @michaelsauter, @henrjk
* be-java-springboot: @stitakis
* be-python-flask: @buegelbeatz, @henrjk
* be-scala-akka: discontinued, will be replaced with be-scala-play (owned by @oalyman)
* be-typescript-express:
* docker-plain: does not need a specific owner
* ds-jupyter-notebook: @hugowschneider @gerardcl
* ds-ml-service: @sklingel @hugowschneider @gerardcl
* ds-rshiny:
* e2e-cypress: @herrkoch
* fe-angular: @cschweikert
* fe-ionic: @rianet, @bljubisic
* fe-react:
* fe-vue:
* release-manager: @metmajer


# Horizon / Other potential topics

- Refactoring of provisioning app frontend (unclear what it should be, might depend on BE refactor)
- Image Scanning and runtime protection (Aqua Security?) -> @rdupont
- Installation automation (might be easier after testing is complete)
- OpenShift 4 support (should come, but no urgent need right now, maybe in second half of 2020)
- Project specific Nexus and SonarQube access (currently feels like it needs more time/input)
- Tailor deploy (depending on MRO input concept and general approach to infrastructure-as-code approach for OpenShift)
