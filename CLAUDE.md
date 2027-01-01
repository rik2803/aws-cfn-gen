# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

An Ansible playbook (`CreateOrUpdateEnv.yml`) that renders the Jinja2 templates in `templates/` into CloudFormation templates, driven by an external per-environment config file, and deploys them to AWS. Users pin a git tag of this repo per environment, so a template change can alter or replace live resources when they upgrade.

## Commands

```bash
pip install -r requirements.txt
```

The playbook also uses modules and filters outside `ansible-core` (`cloudformation`, `cloudformation_info`, `json_query`), which need the corresponding Ansible collections and `jmespath`. It needs the `aws` CLI too.

```bash
# Deploy everything defined in the config
ansible-playbook CreateOrUpdateEnv.yml -e configfile=/path/to/config.yml

# One module only: render, lint and deploy
ansible-playbook CreateOrUpdateEnv.yml -e configfile=... --tags vpc

# One module only: render and lint, no stack changes
ansible-playbook CreateOrUpdateEnv.yml -e configfile=... --tags vpc --skip-tags deploy

# Create change sets instead of applying, and print a report
ansible-playbook CreateOrUpdateEnv.yml -e configfile=... -e create_changeset=yes
```

- **No run is offline or read-only.** The `pre_tasks` are tagged `always`: they require `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_SESSION_TOKEN`, and they create and configure the `<project>-cfn-templates` buckets, even with `--skip-tags deploy`. If the config sets `referenced_stacks.VPCStackName`, that stack's outputs are also read from AWS.
- `--tags linter` does not render anything (the render tasks are not tagged `linter`). Use the module tag as above.
- There is no test suite. Verification is `cfn-lint` on the rendered files, plus reviewing a change set. To lint one already rendered file: `cfn-lint generated-files/<file>.yml`. The playbook ignores the checks listed in its `cfn_lint_ignore_list` fact.
- Skip linting with `--skip-tags linter`, or per module with `linter-<module>`. Check the exact tag in the playbook, as some differ from the module name (`linter-cloudwatch`, `linter-secretemanager`).
- The playbook runs `git describe --tags`, so the checkout needs tags.

### Releasing

`create_release.bash` creates the `vM.m.p` tag and GitHub release from an up-to-date `master` with no uncommitted changes to tracked files. It needs an authenticated `gh`. Notes come from the version's section in `RELEASES.md`, otherwise GitHub generates them.

```bash
./create_release.bash --dry-run        # preview
./create_release.bash                  # next patch version
./create_release.bash M.m.p            # a specific version

# Move an existing tag and release to the current commit; affects anyone pinned to it
./create_release.bash --recreate M.m.p
```

## Architecture

### Playbook structure

Each module is a block with the same steps:

1. Render `templates/X.yml` to `generated-files/cfn-<project>-x.yml` (override with `generated_files_dir`)
2. `cfn-lint` it
3. Upload it to the `<project>-cfn-templates` bucket (`deploy` tag)
4. Presign the URL
5. Create or update the stack with the `cloudformation` module
6. If `create_changeset == 'yes'`, append the change set to `changeset_report.txt`

These steps are copied per block, not shared, so a change to the deploy flow has to be repeated in every block. A new module needs all of them, with its tag and `when:` guard.

Things that differ between blocks:

- Most blocks run only when their config key is defined. `cw` has no guard; `Loadbalancers` and `Route53Delegation` loop over lists that default to empty.
- `rds`, `loadbalancers` and `route53_delegation` produce one template and stack per list item.
- `ECRPublic` and `LambdaCloudfront` deploy to `us-east-1` through the `-us-east-1` bucket.
- Tags overlap: `--tags ecs` also runs the ALB and Route53 blocks, and `--tags rds` also runs the RDS parameter groups.
- `stack_deletion_order` is written as a stack tag on some stacks, and forced to `0` when `env == 'prd'`.

### Order and cross-stack dependencies

Block order in the playbook is the dependency order; do not reorder without checking. VPC comes first, then the playbook reads the outputs of `referenced_stacks.VPCStackName` into `vpc_*` facts that later templates use. Other stacks are linked by CloudFormation exports and `!ImportValue`, so renaming an export or logical ID breaks consumers.

Stack names are mostly `<cfn_project><Module>`, where `cfn_project` is `project.name` in CamelCase. The exceptions are the VPC (`vpc.stackname`) and Route53 delegation (`route53-delegation-tooling-<domain>`). The `project` fact is overwritten with the string `project.name` early in the play, so templates use `{{ project }}`, not `{{ project.name }}`.

### Templates and configuration

- Templates mix two syntaxes: Jinja2 (resolved at render time) and CloudFormation intrinsics (resolved at deploy time).
- The config file is loaded as `vars_files`, after `vars/`. Its top-level keys are the template variables. `applicationconfig` is the central list of services, shared by the ECS, ALB and related templates. `ecs2` with `loadbalancers2` is a separate, second ECS module (`templates/ECS2.yml`).
- `cfn_name` values become CloudFormation logical IDs, so they must be alphanumeric.
- `templates/ECSMgmt_IxorTalk.yml` and `templates/ElasticBeanstalkIAM.yml` are not used by the playbook.

## Documentation

The config schema is documented in `README.md`, with per-module pages in `docs/`. Update these when adding or changing options, and add a `RELEASES.md` entry. The version scheme is `M.m.p`: an `m` release may cause service interruption, a `p` release normally needs no resource rebuild.
