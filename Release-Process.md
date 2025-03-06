During builds for releases, the following environment variables should be defined:

- ``PLATFORM`` The target platform.
- ``BUILD_DATETIME`` The date and time of the build.
- ``BUILD_BRANCH`` The branch this release is built from.
- ``BUILD_COMMIT`` The latest commit the release is built from.

For example:

``flutter build windows --release --dart-define=PLATFORM=Windows BUILD_DATETIME=2025-05-15T23:33:38Z BUILD_BRANCH=master BUILD_COMMIT=b4dec66``