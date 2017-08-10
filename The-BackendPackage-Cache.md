Each `Package` has one `BackendPackage` which serves as cache for additional backend `Package` data (srcmd5, verifymd5 etc.). For invalidating/refreshing this cache there are several jobs

## UpdatePackageMetaJob
* Refreshes BackendPackages of all Packages that are links
* Deletes BackendPackages of all Packages that are *not* links
* Schedules an UpdatePackagesIfDirtyJob for all Projects that contain Packages without BackendPackages

## PackageUpdateIfDirtyJob(package)
Calls update_if_dirty on a `Package` if it's sources changed. Basically if the frontend changed the `Package` somehow.

## UpdateBackendInfosJob(package)
Calls `Package.update_backendinfo` everytime a new package revision is created or a service ran. Basically when the Backend changed the package somehow.

## UpdatePackagesIfDirtyJob(project)
Calls `Package.update_if_dirty` for all Packages without BackendPackages