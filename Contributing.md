If you want to contribute to our project, please follow these guidelines:

1. Fork the repo
2. Choose the correct branch to base your contribution (see details bellow)
3. Implement and test your code
4. Submit a pull request

We use different branches for different purposes. Our master branch is for [evolutive maintenance](http://www.bradapp.com/acme/branching/branch-structs.html#LagLine), where [feature branches emerge for major tasks](http://www.bradapp.com/acme/branching/branch-creation.html#BranchPerMajorTask). Moreover, we create branches named M.m.x (e.g., 2.4.x) as release branches, where [corrective maintenance related to a specific release are coded](http://www.bradapp.com/acme/branching/branch-structs.html#ParallelMaintDev). So, choose the correct branch depending on the issue type:

* Evolutive: all new features should be coded in a feature branch based on the master branch.
* Corrective: all bug fixes should be coded in the corrective branch related to the current production version (we do not support old versions). For example, if the current (most recent) production version is 2.4, all bug fixes should be coded in branch 2.4.x.
