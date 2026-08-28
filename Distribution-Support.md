The whole feature sits behind the `:enhanced_distribution_support` feature toggle.

# Architectural overview

![Distribution Support architecture](assets/distribution-support-architecture.png)

---

# Components

## [Vendor](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/models/vendor.rb)

The organisation that publishes distributions — openSUSE, SUSE, Debian.

A `Vendor` **belongs to exactly one `Project`**, and a `Project` has at most one `Vendor`. That project is the vendor's home in OBS and the source of all authorization for the subtree beneath it.

## [Distro](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/models/distro.rb)

Distro is a product line published by a vendor. For example Leap, Tumbleweed, SLES, Debian.

Names are unique per vendor, not globally, so two vendors may both ship something called "Micro".

## [DistroRelease](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/models/distro_release.rb)

A distro release is a specific shipped version of a distro. For example Leap 15.6, SLES 15 SP6, Debian 13.

## [DistroReleaseRepositoryArchitecture](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/models/distro_release_repository_architecture.rb)

The join model that says *what a release is actually made of*. A release links to many `RepositoryArchitecture's`, and one `RepositoryArchitecture` may serve many releases.

---
# Some design decisions

## Why not the existing `Distribution` model?

OBS already has a [`Distribution`](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/models/distribution.rb) model, and the new hierarchy deliberately does not reuse or extend it. The two solve different problems:

| | `Distribution` (legacy) | Distribution Support |
|---|---|---|
| Shape | Flat — `vendor` is a `string` column on each row | Three linked models |
| Ownership | Admin-only (`DistributionsController` restricts create/update/destroy) | Project maintainers, via the policy chain |
| Purpose | Populates the "Add repository" wizard | Describes what a vendor ships, and what it is built from |

Note the naming: the new model is `Distro`, not `Distribution`, precisely so the two can coexist. There is no namespace involved; the class names are distinct.

---

## Why `RepositoryArchitecture` and not `Project` or `Repository`?

This is easy to get wrong in either direction.

**Not projects.** The obvious framing is "a release is a set of projects". This cannot express reality, because projects are shared across releases. `openSUSE:Maintenance` feeds several Leap versions simultaneously. Given only a project, there is no way to say which release a given piece of content belongs to.

**Not repositories alone.** Repository is still a set of architectures, and a release does not necessarily ship all of them. A repository may build `x86_64`, `aarch64` and `i586` while the release in question only ships the first two.
