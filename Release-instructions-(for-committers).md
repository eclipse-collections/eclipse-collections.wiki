Eclipse Collections project follows [Semantic Versioning](http://semver.org/), as described in the [guidelines for contributing](https://github.com/eclipse/eclipse-collections/blob/master/CONTRIBUTING.md). You should not need to change version numbers in pom files. This is taken care of by the Jenkins release build.

Pre-requisites 
1. Prepare release notes ("RELEASE_NOTE_DRAFT.md") and create PR for review
1. [Subscribe to PMC](https://accounts.eclipse.org/mailing-list/technology-pmc)
1. [Sonatype Permissions](#how-to-get-sonatype-permissions)

The release workflow involves the below steps:  
_Reference: https://www.eclipse.org/projects/handbook/#release-review_
1. Create a release in [project page](https://projects.eclipse.org/projects/technology.collections)
2. Send an email to EMC to create the release review, make it public and schedule a review. [Example](https://www.eclipse.org/lists/collections-dev/msg00045.html). They will create a GitLab issue. [Example](https://gitlab.eclipse.org/eclipsefdn/emo-team/emo/-/issues/110)
3. Initiate PMC review by sending an email to PMC. [Example](https://www.eclipse.org/lists/technology-pmc/msg11143.html)
4. Initiate IP review from [here](https://www.eclipse.org/projects/handbook/#ip-request). It will create an IPZilla. [Example](https://dev.eclipse.org/ipzilla/show_bug.cgi)

Once steps from 1 through 4 are done and complete then follow the below steps:

5. Update p2 versions: [Update p2 versions](#Update-p2-versions)
6. Trigger Jenkins Release build. Refer to one of the variants of the release: [Regular Release](#regular-release-from-master), [Service Release](#service-patch-release-from-branch)
7. Trigger Jenkins Deploy builds to push to Sonatype: [Sonatype Deploy](#deploy-artifacts-to-sonatype-for-maven-central)
8. Trigger Jenkins Deploy builds to publish artifacts to p2 Repo: [Publish p2 Repo](#publish-artifacts-to-p2-repo)
9. Trigger Jenkins Javadoc builds to create Javadoc: [Javadoc](#create-javadoc)
10. [Publish to Maven Central](#publish-to-maven-central)
11. [Publish Javadoc](#publish-javadoc)
 
12. Trigger Jenkins build for the new version: [Start a new release](#start-a-new-release-version-development-aka-snapshot-version)
13. [Publish release notes on GitHub](#publish-release-notes-on-GitHub)

### Update p2 versions

Set the version which will be published to Maven Central that you want to consume and integrate into the p2 repository. This version needs to be changed every time you do a release. So every time a new milestone or release version is published and you want to provide the matching p2 update site, the update needs to be done. This _needs_ to be done before triggering the release builds as we create a tag on GitHub and the entire release happens from that tag.

- https://github.com/eclipse-collections/eclipse-collections/blob/master/p2-feature/pom.xml#L46
- https://github.com/eclipse-collections/eclipse-collections/blob/master/p2-feature/pom.xml#L51


### Regular release from master

##### Jenkins Build: [release](https://ci.eclipse.org/collections/job/release/)

###### Parameters 

`NEW_VERSION`: The version number for this release, e.g. `7.0.0`, `7.1.0`

This build will invoke the steps below internally (assuming `NEW_VERSION` is `7.1.0`).

1. Clone `master` from GitHub.
2. Update version number in the pom files, e.g. from `7.1.0-SNAPSHOT` to `7.1.0`.
3. Commit and push the version number changes to `master`.
4. Tag the previous commit, e.g. annotated tag `7.1.0`.

### Service (patch) release from branch

##### Jenkins Build: [service-release](https://hudson.eclipse.org/collections/job/service-release/)

###### Parameters

`NEW_VERSION`: The version number for this release, e.g. `7.0.1`, `7.0.2`

`SERVICE_RELEASE_BRANCH`: The name of the branch for the current service release, e.g. `7.0.x`

This build will invoke the steps below internally (assuming `NEW_VERSION` is `7.0.1` and SERVICE_RELEASE_BRANCH is `7.0.x`).

1. Clone branch from GitHub, e.g. `7.0.x`.
2. Update version number in the pom files, e.g. from `7.0.1-SNAPSHOT` to `7.0.1`.
3. Commit and push the version number changes to branch, e.g. `7.0.x`.
4. Tag the previous commit, e.g. annotated tag `7.0.1`.

### Deploy artifacts to Sonatype for Maven Central
#### Jenkins Build: [deploy](https://ci.eclipse.org/collections/view/all/job/deploy/) build for the new tag.

This build will invoke the steps below internally.
1. Clone the annotated tag.
2. Run the build (clean, install)
3. Sign the jar
4. Deploy to [Sonatype](https://oss.sonatype.org/#welcome)

### Publish artifacts to p2 Repo
#### Jenkins Build: [publish-p2-repo](https://ci.eclipse.org/collections/view/all/job/publish-p2-repo/) build for the new tag.

This build will invoke the steps below internally.
1. Clone the annotated tag.
2. Run the build (clean, install)
3. Create a zip artifact
4. Create a folder with the release tag in `/home/data/httpd/download.eclipse.org/collections`
5. Move the zip artifact to the folder

### Create Javadoc
#### Jenkins Build: [Javadoc](https://hudson.eclipse.org/collections/job/javadoc/) build for the new tag.

This build will invoke the steps below internally.
1. Clone the annotated tag.
2. Run the build (clean, install, javadoc)
3. javadocs will be available in workspace

### Publish to Maven Central
#### Sonatype Repo: [Sonatype Repo](https://oss.sonatype.org/#stagingRepositories) search for eclipse-collections.

_You need permissions to perform this step. Refer to [How to get Sonatype Permissions](#how-to-get-sonatype-permissions)_
1. Once deploy to Sonatype finishes, go to Sonatype Repo and search for eclipse-collections. Sometimes it can take a while for the artifacts to be available on Sonatype.
2. Verify the artifacts and the contents. Generally check the version numbers, if jars, javadoc, etc are present. Maven Central is immutable so be careful.
3. Close the artifact
4. Release and drop the Repo
5. Sonatype will push the artifacts to Maven Central. It takes up to 6 hours for the artifacts to be available

### Publish Javadoc

1. Once the Javadoc build finishes download the Javadoc artifacts from the [workspace](https://hudson.eclipse.org/collections/job/javadoc/ws/target/).
2. Add it to the Eclipse Collections Website repo. It is hosted at the Eclipse Foundation. Repo Link:`[ssh://<EclipseId>@git.eclipse.org:29418/www.eclipse.org/collections]`
3. Update all the index.html using the site folder in the Eclipse Collections GitHub Repo as reference.
4. Commit and push
5. Changes should reflect within a few minutes. Do a hard refresh of the website on your browser to verify.

### Start a new release version development (a.k.a. SNAPSHOT version)

##### Jenkins Build: [new-version](https://hudson.eclipse.org/collections/job/new-version/)

###### Parameters: 

`NEXT_VERSION`: The planned next release version number, e.g. `7.1.0`, `8.0.0`. No need to add `-SNAPSHOT` which is appended by the job automatically.

`RELEASE_BRANCH`: Default is `master`. Use a branch name for service releases, e.g. `7.1.x`, `8.0.x`.

This build will invoke the steps below internally (assuming `NEW_VERSION` is `8.0.0`).

1. Clone `master` from GitHub.
2. Update version number in the pom files, e.g. from `7.1.0` to `8.0.0-SNAPSHOT`.
3. Commit and push the version number changes to `master`.
4. Update version to `{version}-SNAPSHOT` version needed for the p2 version formatting. Basically the p2 build parent pom version. You can stick here with the current 12.0.0-SNAPSHOT, as 12.0.0 is the upcoming release. Once that is done and you do the update for the next release (bugfix or minor) you need to update the version part once. There are three locations to update the snapshot.

    - https://github.com/eclipse-collections/eclipse-collections/blob/master/p2-feature/pom.xml#L15
    - https://github.com/eclipse-collections/eclipse-collections/blob/master/p2-feature/org.eclipse.collections.feature/pom.xml#L18
    - https://github.com/eclipse-collections/eclipse-collections/blob/master/p2-feature/org.eclipse.collections.repository/pom.xml#L18



### Publish Release Notes on GitHub 

1. Open [releases page](https://github.com/eclipse/eclipse-collections/releases) on GitHub 
2. Click on "Draft a new release" 
3. Choose an existing tag (latest release)
4. Add the release version or tag (example 11.0.0 or 10.4.0) for "Release title" 
5. Copy raw contents from "RELEASE_NOTE_DRAFT.md" and paste them into the description box
6. Review the changes (ensure formatting looks good, no typos, and release notes are accurate), click on "Save draft" 
7. Preview changes from the [releases page](https://github.com/eclipse/eclipse-collections/releases)
8. Click on the release version. Scroll down and click on "Publish release"


## How to get Sonatype Permissions

1. Create an id in Sonatype by visiting the [Jira](https://issues.sonatype.org/secure/Dashboard.jspa). Click on Sign up for Account.
2. After you have created the id, ask another committer to raise a Jira to get permission. [Example](https://issues.sonatype.org/browse/OSSRH-28882)
3. Once permissions are created you are set for [OSS Sonatype](https://oss.sonatype.org/#welcome)