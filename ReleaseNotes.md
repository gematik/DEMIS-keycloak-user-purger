<div style="text-align:right"><img src="https://raw.githubusercontent.com/gematik/gematik.github.io/master/Gematik_Logo_Flag_With_Background.png" width="250" height="47" alt="gematik GmbH Logo"/> <br/> </div> <br/> 
 
# Release notes

## Release 1.2.2
- added prometheus pod annotations to helm chart
- arranged jvm options and resource limits
- optimized custom environment variables handling in helm chart
- updated dependencies
- fixed handling of falsy custom environment variables (false, 0) in helm chart
- updated docker base image to gematik1/osadl-alpine-openjdk25-jre:1.1.4
- updated spring-parent to 4.1.19
- added vex documents
- Updated minor/patch versions of dependencies

## Release 1.2.1
- updated keycloak to 26.0.9
- updated to SpringBoot 4
- web service profile removed

## Release 1.2.0 
- updated base-image and updated from java 21 to java 25
- Removed istio helm chart
- Fixed resource definition indent in helm chart

## Release 1.1.7
- Updating dependencies and plugins

## Release 1.1.6
- fixed job annotations in helmchart

## Release 1.1.5
- Updated the dependencies

## Release 1.1.4
- Update dependencies and spring-parent to 2.12.12
- Fix dockerhub publish pipeline

## Release 1.1.3
- Update dependencies and spring-parent to 2.12.0

## Release 1.1.2
- Update dependencies and spring-parent to 2.10.0
- Add paging to determine all users

## Release 1.1.1
- Updated ospo-resources for adding additional notes and disclaimer
- setting new ressources in helm chart
- setting new timeouts and retries in helm chart
- change base chart to istio hostnames
- updating dependencies

## Release 1.1.0
- First official GitHub-Release
- Update Base-Image to OSADL
- Dependency-Updates (CVEs et al.)