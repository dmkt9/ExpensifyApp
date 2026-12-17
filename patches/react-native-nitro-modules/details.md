# `react-native-nitro-modules` patches

### [react-native-nitro-modules+0.37.2+001+private-version-header.patch](react-native-nitro-modules+0.37.2+001+private-version-header.patch)

- Reason:

    ```
    With React Native 0.88 built from source and use_frameworks!, importing NitroModules
    from Swift also imports cxxreact through its public headers. That module fails to
    find jserrorhandler/ErrorUtils.h. Only RawPropsCompat.cpp needs the version macros.
    This backport keeps the version include there. Remove it when the installed Nitro
    release includes upstream PR #2046.
    ```

- Upstream PR/issue: https://github.com/margelo/nitro/pull/2046 and https://github.com/margelo/nitro/issues/2052
- E/App issue: None. Standalone simulator build on the fork: https://github.com/dmkt9/ExpensifyApp/actions/runs/49989136430/job/154088269142
- PR introducing patch: None. This patch is local to the fork's CI branch.
