This is developer documentation about the various version control repositories the OBS backend exposes.

It helps to realize that many things in the OBS Backend are a directory/file based because the OBS Backend SCM is a [Content Addressable Filesystem (CAS)](https://en.wikipedia.org/wiki/Content-addressable_storage).

## Package Sources

The most obvious on of them. A `Package` has a bunch of source files and each time one those files changes content you have a source revision.

## Package Configuration/Meta

## Project Configuration/Meta