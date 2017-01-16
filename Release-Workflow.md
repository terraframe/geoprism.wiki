This document describes how to perform a Geoprism release.

Follow the steps for Runway release:
https://github.com/terraframe/Runway-SDK/wiki/Runway-Release

Then update the version numbers in the ansible scripts. You can do this by searching for your old version number in (*.ini, *.net) on the `geoprism-platform/ansible` directory and then intelligently updating the version number in inventory files where it makes sense.