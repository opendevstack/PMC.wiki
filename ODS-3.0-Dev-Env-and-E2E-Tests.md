**Owners(s):** @stitakis and @georgfedermann / **Size:** L / **Benefit:** High increase of consistency & developerment productivity / **Status:** upcoming

**Goal**: Full automated creation of a virtual machine with full installed ODS version + dependencies (Atlassian stack) E2E Tests will assure that the ODS installation is done properly and is fully functional

**Roadmap**:
- [#510](https://github.com/opendevstack/ods-core/issues/510): ODS Dev Env automated installation on centos (script installation of ODS in a centos 7.7+ VM w/o Atlassian stack, nexus and sonarqube) for local E2E Test "Create project" 
- Scripted creation of VM Ware image (to considers alternatively VirtualBox, AMI, Vagrant, etc...)
- Setup minimal CI infrastructure (in AWS) that integrates with github (polling strategy), creates VM images of ODS Dev Env and publish to S3.
- Automated scripted installation of Atlassian stack (docker images bitbucket, jira, confluence and crowd) in ODS image (resolve licenses installation)
- Automated scripted installation of Sonarqube in ODS image
- Automated scripted installation of Nexus in ODS image
- Update of ProvApp in ODS configuration for ODS image (=ODS Dev Env)
- E2E Tests for provision of components (quickstarters E2E tests)
- etc...




