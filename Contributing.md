Is this your first time contributing here? Try some [good first issues](https://github.com/gems-uff/sapos/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22good%20first%20issue%22) to start. But remember to post your intended solution in the issue to discuss with the team before starting coding.

If you want to contribute to our project and **DO NOT BELONG TO THE MAIN TEAM**, follow these steps:

1. Fork the repo
2. Choose the correct branch to base your contribution (see details below)
3. Implement and test your code
4. Submit a pull request

If you **DO BELONG TO THE MAIN TEAM**, just follow steps 2 and 3.

We use different branches for different purposes. Our _develop_ branch is for [evolutive maintenance](http://www.bradapp.com/acme/branching/branch-structs.html#LagLine), where [feature branches emerge for major tasks](http://www.bradapp.com/acme/branching/branch-creation.html#BranchPerMajorTask). Moreover, we have a _main_ branch for [corrective maintenance](http://www.bradapp.com/acme/branching/branch-structs.html#ParallelMaintDev). So, choose the correct branch depending on the issue type:

* Evolutive: all new features should be coded in a feature branch based on the _develop_ branch.
* Corrective: all bug fixes and dependencies updates should be coded in the _main_ branch. As we do not support old versions, these fixes will be released only for the most recent version.