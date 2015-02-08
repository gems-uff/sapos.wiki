If you want to contribute to our project, and **DO NOT BELONG TO THE MAIN TEAM**, follow these steps:

1. Fork the repo
2. Choose the correct branch to base your contribution (see details bellow)
3. Implement and test your code
4. Submit a pull request

If you **DO BELONG TO THE MAIN TEAM**, just follow steps 2 and 3.

We use different branches for different purposes. Our _master_ branch is for [evolutive maintenance](http://www.bradapp.com/acme/branching/branch-structs.html#LagLine), where [feature branches emerge for major tasks](http://www.bradapp.com/acme/branching/branch-creation.html#BranchPerMajorTask). Moreover, we have a branch named _bugfixes_ for [corrective maintenance](http://www.bradapp.com/acme/branching/branch-structs.html#ParallelMaintDev). So, choose the correct branch depending on the issue type:

* Evolutive: all new features should be coded in a feature branch based on the _master_ branch.
* Corrective: all bug fixes should be coded in the _bugfixes_ branch. As we do not support old versions, these fixes will be released only for the most recent version.