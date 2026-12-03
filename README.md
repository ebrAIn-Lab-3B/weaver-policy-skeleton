# Weaver policy skeleton

A starting point for an organization to create its own development policy repository and onboard projects to [ebrAIn.lab Weaver](https://github.com/ebrAIn-Lab-3B/Weaver). This repository is a template, not an active policy until an organization adopts and completes it.

1. Create an organization-owned repository from this skeleton; see [organization onboarding](onboarding/organization.md).
2. Decide the rules in [policy](policy/) and adapt the starting [process](.weaver/process.yaml).
3. Onboard each project using [project onboarding](onboarding/project.md).
4. Review the [worked example](examples/minimal-project/README.md) and [Weaver contract](docs/weaver-contract.md).

The organization owns its policy. Each project owns its requirements, tasks, source code and process file. Project boards, Issues and CI provide collaboration and execution evidence. Never store credentials in this repository.

## Template and organization policy repositories

This repository is a GitHub template because organizations can use its files to create their own independent policy repositories. A policy repository that an organization actively maintains does not need to be a GitHub template: it can simply be the guideline that its projects reference.

An organization may also publish its own policy as a template when it intends other teams to adopt that policy as a starting point. Review organization-specific names, roles, service details, and examples first; a separate reusable template may make that intent clearer. GitHub templates start a new repository with a new history, and later template changes do not automatically update repositories already created from it. Each policy owner reviews and applies desired updates. See [GitHub's template documentation](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template).
