This document describes how to perform a Geoprism release.

Follow the steps for Runway release except perform them on the Geoprism project:
https://github.com/terraframe/Runway-SDK/wiki/Runway-Release

In addition:

When you perform the geoprism release MAKE SURE YOU HAVE : -P package-deployable   or the properties files will be screwed up.

1. Update the version numbers in the ansible scripts. You can do this by searching for your old version number in (*.ini, *.net) on the `geoprism-platform/ansible` directory and then intelligently updating the version number in inventory files where it makes sense.
2. Update the geoprism version numbers in AIP or any other dependent client source projects. This version number is found in the root pom for that project. (i.e. the AIP root pom)