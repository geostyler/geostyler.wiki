# Project Graduation Checklist

Based on the [OSGeo Project Graduation Checklist version 2.0](https://www.osgeo.org/resources/project-graduation-checklist/).

# Overview

This checklist is based on the GeoStyler main branch at https://github.com/geostyler/geostyler/tree/main)

# Incubation Checklist

## Open

The project has demonstrated that it has an open, active and healthy user and developer community:

- [x] Open: projects are expected to function in an open and public manner and include:
  - [x] Open source license(s),
    - [x] code: [BSD-2-Clause License](https://github.com/geostyler/geostyler/blob/main/LICENSE)
- [x] Open communication channels,
  - Discord: https://discord.gg/yrXHDpcFcB
  - GitHub Discussions: https://github.com/orgs/geostyler/discussions
  - GitHub Issues: https://github.com/geostyler/geostyler/issues
- [x] Open decision making process.
  - A [Project Steering Committee](https://github.com/geostyler/geostyler/wiki/Steering-Committee) exists.
- [x] Active and healthy community:
  - [x] The project should have a community of developers and users who actively collaborate and support each other in a healthy way. Eg. collaboration on project activities such as testing, release and feature development.
    - [x] See [distributed maintenance of different repositories](https://github.com/orgs/geostyler/discussions/2661) and [list of contributors](https://github.com/geostyler/geostyler/graphs/contributors)
    - [x] Bugs and features on GitHub at https://github.com/geostyler/geostyler/issues
  - [x] Long term viability of the project is demonstrated by showing participation and direction from multiple developers, who come from multiple organizations.
    - [x] description of the developers 
      - [x] List of contributors: https://github.com/geostyler/geostyler/graphs/contributors
      - [x] Supported by multiple organizations and individuals, e.g. terrestris, IGN France, camptocamp, Kanton Aargau, ...
    - [x] Decisions are made openly via GitHub discussions and issues as well as discord
    - [x] Monthly meetings that are open to everyone: https://github.com/orgs/geostyler/discussions?discussions_q=is%3Aopen+monthly
    - [x] In support of an inclusive and welcoming community: the GeoStyler code of conduct can always be found at https://github.com/geostyler/geostyler/blob/main/CODE_OF_CONDUCT.md

## Copyright and License

We need to ensure that the project owns or otherwise has obtained the ability to release the project code by completing the following steps:

- [x] All project source code is available under an Open Source license
  - Link to license: https://github.com/geostyler/geostyler/blob/main/LICENSE
- [x] Project documentation is available under an open license (e.g. Creative Commons)
  - Link to license: https://github.com/geostyler/geostyler?tab=readme-ov-file#license
- [x] The project code, documentation and data has been adequately vetted to assure it is all properly licensed, and a copyright notice
- [ ] The project maintains a list of all copyright holders identified in the Provenance Review Document
  - Link to contributors: https://github.com/geostyler/geostyler/issues/2746
- [x]  All code contributors have agreed to abide by the project's license policy, and this agreement has been documented and archived
  - Contributors & Contribution agreement: https://github.com/geostyler/geostyler/issues/2746
  - All time contributors: https://github.com/geostyler/geostyler/graphs/contributors

## Processes

- [x] The project has code under configuration management (Eg, subversion, git.)
 - Git: https://github.com/geostyler/geostyler, github organization: https://github.com/geostyler/
- [x] The project uses an issue tracker and keeps the status of the issue tracker up to date
 - GitHub issues: https://github.com/geostyler/geostyler/issues
- [x] The project has documented its management processes.
 - Developer's guide at https://github.com/geostyler/geostyler/blob/main/DEVELOPING.md
- [x] The project has a suitable open governance policy ensuring decisions are made, documented and adhered to in a public manner.
   - Policies: https://github.com/geostyler/geostyler/wiki/Steering-Committee
 - [x] The project uses public communication channels for decision making to maintain transparency.  
   - Decisions are made openly [Github issues](https://github.com/geostyler/geostyler/issues), [discussions](https://github.com/orgs/geostyler/discussions)

## Documentation

- [x] The project has user documentation:
  - Link: https://geostyler.github.io/geostyler/latest/index.html
  - [x] Including sufficient detail to guide a new user through performing the core functionality provided by the application.
    - Getting started guide on: https://geostyler.github.io/geostyler/latest/index.html
- [x] The project has developer documentation:
  - https://geostyler.github.io/geostyler/latest/index.html
  - https://github.com/geostyler/geostyler/blob/main/DEVELOPING.md
  - [x] Including checkout and build instructions. 
    - https://github.com/geostyler/geostyler/blob/main/DEVELOPING.md#developing-geostyler-ui-components
  - [x] Including commented code, ideally published for developer use. Examples: Sphinx documentation for Python. 
    - Interactive documentation with code examples: https://geostyler.github.io/geostyler/latest/index.html
  - [x] Providing sufficient detail for an experienced programmer to contribute patches or a new module in accordance with the project's programming conventions.  
    - https://geostyler.github.io/geostyler/latest/index.html
    - automated linting: https://github.com/geostyler/geostyler/blob/main/eslint.config.mjs
    - commit message formatting: https://github.com/geostyler/geostyler/blob/main/CONTRIBUTING.md#committing
    - automated pipelines for checking commit message formatting and linting rules: https://github.com/geostyler/geostyler/blob/main/.github/workflows/on-pull-request.yml, https://github.com/geostyler/geostyler/blob/main/.github/workflows/commitlint.yml

## Release Procedure
In order to maintain a consistent level of quality, the project should follow defined release and testing processes.

- [x] The project follows a defined release process:
 - Links:
   - [automated release pipeline](https://github.com/geostyler/geostyler/blob/main/.github/workflows/release.yml)
 - [x] Which includes execution of the testing process before releasing a stable release
   * Using [GitHub Actions](https://github.com/geostyler/geostyler/actions) for CI testing on commits and pull requests to ensure proper testing and functionality*
- [x] The project follows a documented testing process. Ideally, this includes both automated and manual testing. Ideally this includes documented conformance to set quality goals, such as reporting Percentage Code. 
  - Yes, automated testing through GitHub Actions
  - Unit tests exist
  - Code Coverage documented at: https://coveralls.io/github/geostyler/geostyler?branch=main
- [x] Release and testing processes provide sufficient detail for an experienced programmer to follow
  - Automated release process: https://github.com/geostyler/geostyler/blob/main/.github/workflows/release.yml, https://github.com/geostyler/geostyler/blob/main/.releaserc
  - Command for running tests locally at: https://github.com/geostyler/geostyler/blob/main/package.json#L52


# OSGeo Committees and Community
The OSGeo Foundation is made up of a number of committees, projects and local chapters. This section gathers up information these groups have requested from OSGeo projects. These expectations are not mandatory requirements before graduation, but a project should be prepared to address them in order to be considered a good OSGeo citizen.

## Board
The OSGeo Board holds ultimate responsibility for all OSGeo activities. The Board requests:

- [x] A project provide a Project Officer as primary contact 
 - [x] Select a project officer: Jan Suleiman (@jansule)
   - Motion: https://github.com/orgs/geostyler/discussions/2727
 - [ ] The Project Officer should be listed at Officers and Board of Directors and Contacts
 - [ ] This person is established when the incubation committee recommends the project for graduation
 - [x] Your community can change the project officer as needed

## Marketing
Access to OSGeo's Marketing_Committee and associated Marketing Pipeline is one of the key benefits of joining the OSGeo foundation. The Marketing Committee requests:

- [x] Marketing artefacts have been created about the project in line with the incubation criteria listed in the OSGeo Marketing Committee's Marketing Artefacts. This lists the documentation requirements for OSGeo-Live. Marketing Artefacts include:
  - https://geostyler.org/
  - Application 
  - Application Quick Start
  - Logo
  - Graphical Image

- [x] Ideally, stable version(s) of executable applications are bundled with appropriate distributions.  In most cases, this will at least include OSGeoLive, but may also include DebianGIS, UbuntuGIS, and/or osgeo4w, ms4w, etc.)
  - OSGeoLive
    - https://live.osgeo.org/en/overview/geostyler_overview.html
    - https://live.osgeo.org/en/quickstart/geostyler_quickstart.html
  - GeoStyler CLI executables for linux, windows, macos: https://github.com/geostyler/geostyler-cli/releases

## Projects

- [x] Projects do not exist in isolation; and are expected to communicate and collaborate on key issues.
  - We communicate with OpenLayers and others
  - GeoStyler has a plugin with QGIS (https://github.com/geostyler/geostyler-qgis-plugin) and GeoServer (https://github.com/geostyler/geostyler-geoserver-plugin)

## SAC

The System Administration Committee is available to help with infrastructure and facilities. Information for this committee is collected as part of the Project Graduation Checklist.

- The following should be set up:
  - [ ] A https://geostyler.osgeo.org domain name: **the osgeo.org website should link to <https://geostyler.org/>**

- A project may optionally request SAC help to make use 
  - [x] OSGeo issue tracker: **Not requested**
  - [x] OSGeo mailing list: **Not requested**
  - [x] OSGeo svn: **Not requested**
  - [x] https://downloads.osgeo.org: **Not requested**