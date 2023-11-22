This document will record the steps necessary to perform an F´ release. This will include all the steps so that it is done correctly, in the right order, and captures the important details.  This can be done in parts by multiple users if necessary.

### Required Access

The access a user requires to release F´ includes:

1. Administrator access to this repo, [fprime](https://github.com/nasa/fprime.git)
2. Administrator access to the tools repo, [fprime-tools](https://github.com/fprime-community/fprime-tools)
3. Administrator access to the GDS repo, [fprime-gds](https://github.com/fprime-community/fprime-tools)
4. Administrator access to the fprime-fpp repo, [fprime-fpp](https://github.com/fprime-community/fprime-fpp)
5. Administrator access to the fpp repo, [fpp](https://github.com/fprime-community/fpp)
6. PyPi ownership of the following repos: fprime, fprime-tools, fprime-gds, and fprime-pip

### Required Tools 

In order to perform an F´ release the following tools are **strictly** required. 

0. Linux (e.g. Ubuntu) and macOS machine running x86_64 architecture
1. GraalVM Community Edition (https://www.graalvm.org/) with native-image installed (`gu install native-image`).
3. `java` and `sbt-1.5.5`
4. Python packages installed via `pip`:
  1. `setuptools_scm`
  2. `twine`
5. F´ requirements `git`, `python`, etc.
6. Github login and access as documented above.

**WARNING**: all tools **must** be on PATH.

## FPP Release

Run this section if the FPP tools need to be updated for a given release. This section can be skipped if FPP will remain at the current tag/version.

### Release FPP Tools with Native Image Builds

1. Release [fpp](https://github.com/fprime-community/fpp) using Github Release
  1. Select Releases and Draft new release
  2. Type in description of release
  3. Choose a tag and type in desired tag
  4. Save as Draft
2. Build Graal Native Images.  **Must be performed on all development architecture (currently Linux and macOS)**
```
git fetch upstream
git checkout <tag>
cd fpp/compilers
./release
```
3. Edit release on Github (click pencil icon)
  1. Attach artifacts and select: `native-fpp-Darwin-x86_64.tar.gz` from macOS build
  2. Attach artifacts and select: `native-fpp-Linux-x86_64.tar.gz` from Linux build
4. Publish/Update Release

### Release FPP Installation Package

**WARNING:** <tag> used below is the same tag used above when releasing FPP tools.

1. Update [fpp-pip](https://github.com/fprime-community/fpp-pip) version to match FPP tools version
```
git fetch upstream
git checkout upstream/devel
git clean -xdf .
git tag -a -m "updating FPP tools version to <tag>" <tag>
git push upstream <tag>
```
2. Build source distribution package. WARNING: `git clean -xdf .` above **must** have been run first. **Only** build source `sdist`.
```
python3 setup.py sdist
```
3. Publish source distribution package. WARNING: this **cannot** be undone
```
twine upload dist/*
```

## Release F´ Tools

Run this section if the F´ tools need to be released. This section can be skipped if F´ tools will remain at the current tag/version.

1. Release [fprime-tools](https://github.com/fprime-community/fprime-tools) using Github Release
  1. Select Releases and Draft new release
  2. Type in description of release
  3. Choose a tag and type in desired tag
1. Checkout new [fprime-tools](https://github.com/fprime-community/fprime-tools) tag
```
git fetch upstream
git checkout <tag>
git clean -xdf .

```
2. Build source and binary distribution package. WARNING: `git clean -xdf .` above **must** have been run first.
```
python3 setup.py sdist bdist_wheel
```
3. Publish source and binary distributions. WARNING: this **cannot** be undone
```
twine upload dist/*
```

## Release F´ GDS

Run this section if the F´ GDS need to be released. This section can be skipped if F´ GDS will remain at the current tag/version.

1. Release [fprime-gds](https://github.com/fprime-community/fprime-gds) using Github Release
  1. Select Releases and Draft new release
  2. Type in description of release
  3. Choose a tag and type in desired tag
1. Checkout new [fprime-gds](https://github.com/fprime-community/fprime-gds) tag
```
git fetch upstream
git checkout <tag>
git clean -xdf .

```
2. Build source and binary distribution package. WARNING: `git clean -xdf .` above **must** have been run first.
```
python3 setup.py sdist bdist_wheel
```
3. Publish source and binary distributions. WARNING: this **cannot** be undone
```
twine upload dist/*
```

## Release F´

This process will create and F´ release. Ensure that all necessary above releases have been accomplished. Ensure that **all** PRs have been merged into `devel` with the exception of those made in this section.

1. Updated `fprime/setup.py` to include updated versions of the three packages published with `twine` above
2. Create PR for step 1 and merge into `devel`
3. Create PR from `devel` into `master` and get it merged.
4. Repeat step 3 until CI passes and `master` is stable
6. Ensure clean `master` and `devel` branches by deleting local copies. This will scrub outstanding changes on `master` and `devel` branches.
```
git fetch upstream
git checkout upstream/master
git branch -d master devel
```
5. Update [FALLBACK_VERSION](https://github.com/nasa/fprime/blob/master/Autocoders/Python/src/fprime_ac/utils/version.py#L6) on `master` and commit
```
git checkout upstream/master
git checkout -b master
-- change version --
git commit -m "bumping fallback version to <tag>"
```
6. Tag master, and rebase `devel`. **WARNING:** only use **rebase** in this step. Using `merge` or `pull` will destroy F´.
```
git checkout master
git tag -a -m "fprime release <tag>`
git checkout upstream/devel
git checkout -b devel
git rebase upstream/master
```
7. Push coherent F´ repository state
```
git push upstream <tag> master devel
```
8. Release through Github UI selecting tag created here.
6. Build source and binary distribution package. WARNING: `git clean -xdf .` above **must** have been run first.
```
git checkout <tag>
python3 setup.py sdist bdist_wheel
```
3. Publish source and binary distributions. WARNING: this **cannot** be undone
```
twine upload dist/*
```

Hurrah!

## Release tutorial and reference repositories

Update the F´ submodule and release each of the tutorials and reference repositories

* https://github.com/fprime-community/fprime-tutorial-hello-world
* https://github.com/fprime-community/fprime-workshop-led-blinker
* https://github.com/fprime-community/fprime-tutorial-math-component
* https://github.com/fprime-community/fprime-system-reference
