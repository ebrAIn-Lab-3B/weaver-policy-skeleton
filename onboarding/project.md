# Onboard a project

## Prepare

- Identify the project repository, its owner, existing work and policy, GitHub Project, and access. Preserve existing history and review existing files before changing them.
- Install Weaver and authenticate as described in the [agent contract](https://github.com/ebrAIn-Lab-3B/Weaver/blob/main/docs/onboarding/agent-contract.md). Do not commit tokens.
- In the workspace's `fabric.yaml`, applicable parent `.weaver/config.yaml`, or personal `~/.weaver/config.yaml`, configure the Project. A parent or personal configuration can also declare the guideline:

```yaml
project:
  owner: your-org
  number: 1
guideline:
  repository: your-org/your-policy
  path: .weaver/process.yaml
```

Replace all examples with real values. A workspace `fabric.yaml` has configuration precedence; check `weaver list` for the effective source. The nearest guideline is the repository process, then parent root, then personal configuration. See [guideline configuration](https://github.com/ebrAIn-Lab-3B/Weaver/blob/main/docs/onboarding/operating-guidelines.md).

## Apply and verify

1. Run `weaver process --repository your-org/your-project` and `weaver reconcile`. Inspect the effective rules, Project options and any incomplete reads.
2. If no process file exists, run `weaver process start --repository your-org/your-project`, inspect the exact proposed file and approve the action to open its PR. Review and merge under the project's rules. If a process already exists, review it and make any changes through the project's normal review process; starting does not override it.
3. Adapt the [agent guidance](../templates/AGENTS.md), [requirement](../templates/requirement.md) and [task](../templates/task.md) to the project. Preserve existing instructions and link the organization's policy.
4. Create or map one real requirement, its acceptance criteria, and a small task. Follow the [registration, verification and recovery contract](https://github.com/ebrAIn-Lab-3B/Weaver/blob/main/docs/onboarding/agent-contract.md#register-verify-and-recover-a-task), including approval of planned writes.
5. Verify the merged files, Issue, Project membership and configured status; run `weaver reconcile` and investigate gaps and incomplete reads. Record owners, evidence and any unresolved decisions.

The offered process file is a copy. Policy updates do not automatically change existing project files; review and apply changes separately.
