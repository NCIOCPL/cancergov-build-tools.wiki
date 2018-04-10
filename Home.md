The build tools repository is a [Git submodule](https://git-scm.com/docs/git-submodule) containing scripts which are shared between projects.

# Branches

Each project which uses the tools has its own branch in the build tools repository. This allows the build tools to be modified during a project release without causing confusion as to which version other tools are using. (At the end of a release, any changes to the tools should, of course, be merged to master so other projects may benefit from the new functionality.)

* **cde** - tracking branch for the [Content Delivery Engine](https://github.com/nciocpl/wcms-cde).