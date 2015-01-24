## Versions at a glance

**Current API version:** 1.0

**Deprecated API versions:** none

**Obsolete API versions:** none

## Introduction

SAAS uses [GitHub Flow][1] as a development methodology. Therefore, because we consider changing the API "breakage", SAAS makes every effort to keep a consistent API across commits. Since we use GitHub Flow, we don't version our libraries. You should be able to upgrade to a newer commit of the library without fear of serious breakage (although we still recommend against doing this at inconvenient times, just in case).

Instead of versioning the library, we version our API. Details below.

## API minor versions

Occasionally, we will bump the API number by a minor version (for example, 1.0 to 1.1). This is to indicate that some large, useful feature has landed.

We may not always do this for new features. Just because the API version hasn't changed doesn't mean that there isn't new stuff available.

Even if the API changes a minor version, it is still backwards-compatible and thus, it is safe to update your library.

## API migration process

Occasionally, we may want to change the API in such a way that it is backwards-incompatible. This type of breakage is an annoying but necessary part of moving our stack forward. When we do this type of transition, we will try to make sure that the transition is easy. Here are the steps that we will take:

1. Cause all deprecated libraries to throw warnings when built.
2. Introduce the new API in a feature branch, and perform all standard development and QA on that branch.
3. If possible, we will introduce a wrapper [shim][2] into the new API branch that allows you to continue using the old, deprecated API, even after the new one is enabled. This shim will be in a separate file, `#include`d from the main interface file, and will fail to build unless you `#define SAAS_LIBRARIES_USE_DEPRECATED` (or something similar). This is to prevent you from ignoring the deprecation warning. That all being said, we cannot guarantee that we will be able to write and support such a shim, so consider this step optional.
4. We will use a [Git tag][3] to mark the latest commit on `master`. The tag will be called something like `vX`, to indicate that this is the last release of API version `X`.
5. We will merge the API feature branch into `master`. If we have decided not to write and support a shim, we will defer this step until some reasonable date. You will have ample time to migrate, if desired. (Of course, your old code will continue to work as long as you don't upgrade.)
6. Eventually, we will tag the latest commit on `master` with something like `vX-final`, to indicate that this is the final commit which supports API version `X` consumers. Then we will remove the shim. This will also happen at a reasonable date.

 [1]: http://scottchacon.com/2011/08/31/github-flow.html
 [2]: https://en.wikipedia.org/wiki/Shim_%28computing%29
 [3]: http://git-scm.com/book/en/Git-Basics-Tagging
