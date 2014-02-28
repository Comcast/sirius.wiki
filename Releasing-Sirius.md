####1. Make a Release Branch

Create a separate branch for the release.

```bash
git branch release-x.x.x
git checkout release-x.x.x
```

Only two files should change in a release commit, `pom.xml` and `build.sbt`.  Also only the version number of the project should change in these files.

The commit message should contain every commit from the last release, which should be the output from

```bash
git log --pretty --oneline
```

The commits should be organized into three sections:
* New Features
* Bugfixes
* Documentation/Project Maintenance

See [1bda7c9c](https://github.com/Comcast/sirius/commit/1bda7c9cebb3e6a0b76f61d6fec08581272ac289) for an example.

Once everything has been committed to your fork, send in a pull request for review.
####2. Increment Version and Tag
####3. Build and Deploy Scala Docs
####4. Deploy Scala Artifacts
####5. Increment Version to Next Snapshot