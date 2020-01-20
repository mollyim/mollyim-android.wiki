# Reproducing identical binary APK

This page contains instructions for verifying that Molly's source code is exactly the same as the code that is used to build the APK distributed on the website.

The [Reproducible Builds project](https://reproducible-builds.org/) has more information about this general topic.

## Prerequisites

- Docker
- Docker Compose
- Python 3

## Build and Verify

You can compile you own version of Molly inside a Docker container and compare the resulted APK to the APK that is officially distributed. To do so, execute the following:

```shell
# Set the release version you want to check
export VERSION=v4.52.4-1rc4

# Download the official APK
wget https://github.com/mollyim/mollyim-android/releases/download/$VERSION/Molly-production-release-$VERSION.apk

# Clone the source code repository
git clone https://github.com/mollyim/mollyim-android.git && cd mollyim-android

# Check out the release tag
git checkout $VERSION

# Create output directory
mkdir -p reproducible-build

# Build the APK using the Docker environment
docker-compose up --build

# Run the diff script to compare the APKs
python apkdiff/apkdiff.py \
    reproducible-build/outputs/apk/production/release/Molly-production-release-unsigned-$VERSION.apk \
    ../Molly-production-release-$VERSION.apk

# Clean up the Docker environment
docker-compose down
```

If you get `APKs match`, you have **successfully verified** that the official release matches with your own self-built version of Molly. Congratulations! 🎉

If you get `APKs don't match`, please [report the issue](https://github.com/mollyim/mollyim-android/issues). Most likely, the [software installed in the GitHub-hosted  runners](https://help.github.com/en/actions/automating-your-workflow-with-github-actions/software-installed-on-github-hosted-runners) have been updated, and the SDK or NDK defined in the Dockerfile no longer matches.
