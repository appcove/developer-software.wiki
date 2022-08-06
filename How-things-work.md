
- Source code is added to the `sources` directory via `git submodule add <github url>` or updated, then is committed to `master`
- When a push on master is detected a custom GitHub action `Build the sources` is activated

### How does `Build the sources` work?
1. It checkout the master branch and it also loads the submodules
2. Saves the private gpg locates in GitHub secrets in a file and imports it using `gpg --import`
3. Each script in the script folder is run (more about it later)
4. Targets of build are located in `temp/<project_name>` and each script constructs a dedicated `.deb` file in `temp`
5. .debs are copied to the `ubuntu` folder alongside the public key and necessary files, then a series of commands generate and sign all `apt` related files. At last `temp` is removed
6. A separate branch is created, rebased with master, and pushed. In this way, the master creates the `ubuntu` folder but it is then moved to the other branch, to be visible via the GitHub page (set on branch `website`)

## TO-DO !!
At the moment each script takes approximately 90 seconds. Not bad, but if there are many the build time get too long. The goal is to run all scripts in parallel to minimized build time.
 
  



