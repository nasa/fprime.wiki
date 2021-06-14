F´ releases need to happen in a particular order to ensure that things are handled correctly.

1. Ensure that `fprime-tools` and `fprime-gds` releases have been conducted such that any version support has been provided.
2. Manually create the documentation for the given release, autodocs only keeps "devel" documentation the latest
3. PR to master and **rebase** when possible. A rebase prevents the need to merge the merge commit back into devel
4. Release from master using the Github release mechanism