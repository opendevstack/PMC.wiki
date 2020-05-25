# Ownership Overview

Every quickstarter should have at least one owner. There could be more owners, and owners might rotate for every ODS release cylce (half-year). An owner should:

* ensure that used dependencies are up-to-date
* ensure that all features (e.g. SonarQube) work out-of-the-box
* ensure that Nexus is configured correctly as a proxy if applicable
* ensure completeness of documentation
* keep an eye on issues on GitHub related to the quickstarter

Owners should refer to https://www.opendevstack.org/ods-documentation/opendevstack/3.x/quickstarters/authoring-quickstarters.html for information in regards to quickstarter authoring.

**Being an owner does not mean that you are expected to provide support to users! Users needing help need to ask the general community on GitHub.**

Having no owner for a quickstarter means that this quickstarter is not suitable to be shipped with ODS. As a consequence, that quickstarter should not be part of `ods-quickstarters` going forward, and will have to be moved to some other repository which users of ODS may still use in their installation, but at their own risk.

# Owners for 3.0 cycle

* airflow-cluster: @hugowschneider @gerardcl
* be-gateway-nginx: @gerardcl
* be-golang-plain: @michaelsauter, @henrjk
* be-java-springboot: @stitakis
* be-python-flask: @buegelbeatz, @henrjk
* be-scala-play: @oalyman
* ds-jupyter-notebook: @hugowschneider @gerardcl
* ds-ml-service: @sklingel @hugowschneider @gerardcl
* ds-rshiny: @gerardcl
* e2e-cypress: @herrkoch
* fe-angular: @cschweikert
* fe-ionic: @rianet, @bljubisic
* release-manager: @metmajer
* docker-plain: does not need a specific owner
* be-typescript-express: @sino92
* fe-react: @m-apsolon


# Quickstarters WITHOUT owner so far for 3.0 cycle

* fe-react
* fe-vue

These will be moved to the `extra-quickstarters` repository if no owner updates them for 3.0.
