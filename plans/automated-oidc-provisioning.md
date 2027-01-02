# Automated OIDC provisioning

## Context

`docs/docker-hub-publish.md` §"The AWS objects" is a manual runbook: an SSM SecureString, an IAM
role, a trust policy and an inline policy created by hand in the console, plus a repository secret
and two variables, for every repository that publishes to Docker Hub. It is performed rarely enough
to be forgotten between uses.

The trust policy admits `job_workflow_ref` at `...@refs/tags/v*.*.*` because maintaining an exact
pin by hand is impractical. That is a standing grant to every future release of
`TomBorglum/workflows`, including releases the consumer has never adopted.

Automating provisioning removes the runbook. Automating maintenance removes the reason for the
wildcard: the trust policy can name exact commits and follow releases without intervention.

New repository `TomBorglum/oidc` holds both, in two layers. The **core** knows about GitHub OIDC,
AWS and SHA-pinned reusable workflows, and nothing else. A **target profile** supplies what is
specific to one publishing destination. Docker Hub release publishing is the first profile; the
core is not shaped by it.

The name is provider-neutral and use-case-neutral: AWS is one directory, and Google Cloud workload
identity federation, Azure federated credentials or HashiCorp Vault would be siblings.

## Decisions

Settled in the interview:

| Decision | Value |
| --- | --- |
| Vehicle | Workstation script plus CloudFormation, in AWS's always-free tier throughout |
| Location | New public repository `TomBorglum/oidc`, created with `gh repo create` |
| Layout | Provider-scoped (`aws/`) and target-scoped (`targets/<name>/`) |
| Trust claim | `StringEquals` on `job_workflow_ref` carrying a 40-character commit SHA |
| Consumer pin | `@<sha>`, replacing the `@vX.Y.Z` exception in README's pinning table |
| `sub` | Unchanged: `repo:<owner>@<owner-id>/<repo>@<repo-id>:ref:refs/tags/v*`, immutable form |
| Transition | Trust the outgoing and incoming values together, never a gap |
| PAT input | Silent interactive prompt; never an argument, a file or an environment variable |
| Docs | §"The AWS objects" rewritten to contract and rationale, linking to `TomBorglum/oidc` |
| Plan file | `TomBorglum/oidc`, from Phase 1 |

Settled on best-practice grounds at the user's instruction, after they declined to adjudicate
further mechanics:

| Decision | Value | Why |
| --- | --- | --- |
| Core versus target | The core templates and `bin/provision` take the workflow ref, the `sub` context and the secret paths as parameters. A target profile is a schema-validated `targets/<name>/target.yaml`, and a destination needing work the core cannot express gets a `post-provision` script called by name. None is built: Docker Hub needs none, and a hook with no profile behind it is untested code in the script that holds the credential | Docker Hub is one destination. Hard-coding it into the role template or the reconciler would make a second destination a rewrite rather than a file |
| Generic grant | The core role template grants `ssm:GetParameter` on a parameterised list of paths and `kms:Decrypt` via `ssm` only | That is the generic shape of "AWS holds a credential for a provider that has no OIDC", which is why AWS is in this picture at all |
| Trust set source | `workflows`' release history alone | A policy computed from consumer pins would let consumer write access widen trust; computed from releases it cannot |
| Predecessor removal | On observed adoption, 30-day calendar backstop | Credential-rotation practice is verify-then-deactivate; the backstop forces an unmaintained consumer to move. Floor is the 7-day Dependabot cooldown plus a weekly cycle |
| Drift handling | None needed | The policy names only SHAs, so a consumer reverting to a tag pin stops matching. Enforcement is structural, not a check |
| Trigger | Workflow-repository release, plus daily reconcile | Event-driven with a converging backstop |
| Maintenance privilege | `cloudformation:UpdateStack` and `iam:GetRole` on `gha-*-release`. The attached service role holds `iam:UpdateAssumeRolePolicy` on `role/gha-*-release` and nothing else — specifically not `iam:PutRolePolicy` or `iam:AttachRolePolicy` | `iam:CreateRole` never reachable from GitHub. `iam:PassRole` is not a control here: CloudFormation states that anyone able to operate a stack uses its service role whether or not they hold `iam:PassRole`, and the role cannot be detached once attached. The service role's own permission set is therefore the whole boundary, and withholding the policy-writing actions is what stops a modified template attaching `AdministratorAccess` to a consumer role |
| Maintenance role trust | Both claims: `sub` equal to `repo:TomBorglum@<owner-id>/oidc@<repo-id>:ref:refs/heads/main` and `job_workflow_ref` equal to `TomBorglum/oidc/.github/workflows/maintain-trust.yml@refs/heads/main` | A SHA pin here would need a mechanism to update itself. `main-protection` with no bypass actors is the control. Both claims are pinned because either alone admits more than intended |
| Consumer repository settings | `bin/provision` writes the repository secrets and variables the role requires, and nothing else. It creates no ruleset, and reports nothing about the consumer's governance | `oidc` is public and may be run against repositories its operator does not own, so enforcing repository policy there is not its authority. Tag authority still matters, because the trust policy grants the repository rather than a person: whoever can create a `v*` tag chooses the commit that is built and pushed. A ruleset is one of several ways to close that — restricted write access, a reviewed deployment environment, an organisation-level ruleset — so a check for the ruleset alone reports a correctly governed repository as exposed. An unsound line printed beside sound ones devalues all of them, which is the reasoning Decision "Drift handling" already applies. `README.md` names the mechanisms without choosing among them |
| Reporting | Issue on the consumer within 7 days of the backstop | An opaque `sts:AssumeRoleWithWebIdentity` refusal at release time is the alternative |
| Role creation | `bin/provision` creates the `gha-<repo>-release` role and its inline policy with workstation credentials, then imports it into the stack with `create-change-set --change-set-type IMPORT` | The service role is attached at create time and cannot be attached later, so a stack that creates the role needs `iam:CreateRole` and `iam:PutRolePolicy` on that role. Importing leaves the service role at `iam:UpdateAssumeRolePolicy` alone, which is what makes a modified template unable to widen a consumer role |
| Phase 1 breadth | Shipped as one pull request at 13 changed files, against the ten-file cap for a feature phase | The user's decision, taken after the three-way split in Phase 1's `Notes` was put to them |
| Release App | `oidc-bot`, App ID `6342757`, registered for `TomBorglum/oidc` and installed on it alone | `version-tags` needs a bypass actor that exists on the repository. The interview chose to share `tomborglum-workflows-bot` to avoid a second key; a dedicated App is better, because `oidc` is the trust anchor rather than an ordinary repository. The maintenance role trusts `refs/heads/main` of `oidc` and holds `iam:UpdateAssumeRolePolicy` on every `gha-*-release` role, so write access to that branch is the power to repoint any consumer's trust policy. One key authorised on both `workflows`, whose releases define what consumers trust, and `oidc`, which decides who is trusted, would reach both halves of the boundary at once. `require_extra_approval_for_unattributed_changes` is what keeps an App-authored change from merging on the status checks alone, and it is a single setting. The App carries Contents, Pull requests and Issues read/write, the last for the `autorelease:*` labels |
| Drift detection | The daily reconcile diffs each role's live assume-role policy against the stack's `TrustedWorkflowRefs` and fails the run on a mismatch, reporting and never correcting | Free forever, reusing a schedule and credential that already exist. CloudTrail's free management events are the 90-day Event history, not an event source; durable delivery to EventBridge needs a trail, a trail needs an S3 bucket, and S3 Standard has no perpetual free tier. Correcting silently would erase the evidence of what changed |
| Operator identity | An AWS Organization with an organization instance of IAM Identity Center, a dedicated member account for this plan's objects, and a permission set scoped to provisioning. No IAM user is created and no access key is issued | IAM's guidance is that human users federate for temporary credentials and that IAM users are for cases federation does not cover. The workstation holds `iam:CreateRole` and `iam:PutRolePolicy` by design, so it is the most privileged identity in the system and the one least suited to a static key. Organizations and Identity Center carry no charge |
| Shell validation | SonarCloud's Shell analyzer alone; no `shellcheck` pin | It analyses Bash and POSIX Shell, is not Enterprise-gated, and `sonar.sources=.` already reaches `bin/`. No other repository in this ecosystem pins `shellcheck`, `workflows` included, which carries more shell than this one will. The trade accepted: Sonar's shell rules are fewer and less idiom-specific than ShellCheck's |
| Schema validation | `check-jsonschema` in CI for both the schema and its instances, and a `# yaml-language-server: $schema=` modeline in each `target.yaml` | A schema that is not a valid schema accepts anything, so the metaschema check is what makes the instance check mean something. The modeline is how `workflows` gives `.github/fixtures/docker-hub-publish.yml` completion, and it reaches any editor driving `yaml-language-server` rather than Zed alone |
| Verification 13's credential | A second Identity Center permission set, `organizations:DescribeOrganization` alone, assigned to the management account | The provisioning permission set reaches the member account only, so the organization's feature set is unreadable from it. A read-only set keeps the check on short-lived credentials and keeps the management account's root user out of routine use. `iam:ListUsers` stays in the provisioning set, because Verification 14 reads the member account |
| Identity Center Region | `eu-north-1` | The instance cannot be moved, only deleted and recreated, so the choice is permanent. Nearest Region to the operator, and the one Verification 7 already names for a stack deployment |
| Member account root access | Centralized root access enabled on the organization, both capabilities, with no delegated administrator | An account created through Organizations has no root password, but the forgot-password flow could create one from the root email alias, with no MFA to pass. The mailbox was therefore an unbounded path into the account that holds every `gha-*-release` role and the CloudFormation service role, bypassing the trust policies, the service role's withheld `iam:PutRolePolicy` and the import that keeps it withheld. Nothing in the account lists the gap and `iam:ListUsers` reads `0` either way, so no verification in this plan would have caught it. A delegated administrator is withheld because the only member account is the one being protected, and delegating to it would give it root authority over the organization |
| Which account | A member account, never the management account | The management account runs no workload, and a service control policy cannot restrict it. A new member account also has no `token.actions.githubusercontent.com` provider, so the baseline deploys rather than needing an import |

Settled at Phase 4, when the implementation reached it:

| Decision | Value | Why |
| --- | --- | --- |
| Docker Hub repository creation | `oidc` creates none, and `targets/dockerhub/` declares no `post-provision`, so provisioning makes no Docker Hub call | Creating a repository in the operator's namespace is a write the provisioner does not need, and it carried a visibility policy belonging to whoever owns the namespace. It was also wrong: `docker-hub-publish.yml` composes each name as `<namespace>/<repository>-<directory>`, so the `<namespace>/<project>` repository the profile created was never pushed to. The directories are filled by the consumer's maintainer after provisioning, so no name a gate could check is knowable at provisioning time |
| Where the precondition is enforced | `.github/workflows/docker-hub-publish.yml` refuses the release when any repository its tags name is absent from Docker Hub, checked before an image is downloaded | Docker Hub creates a repository on first push and offers no account setting to refuse, so the only place the creation can be prevented is the job that would cause it. The consumer's own caller workflow cannot host the check: the trust policy pins `job_workflow_ref` to the reusable workflow, so no job outside it can assume the role and read the PAT |
| What the precondition checks | Existence alone, for every image and compose repository the release will push to | Visibility is the namespace owner's, declared at Docker Hub rather than inferred from the source repository; checking it would give `oidc` an opinion about the destination again. Both directory sets are covered because both are pushed |

Immaterial choices made without asking: `/home/tombo/projects/oidc` as the workstation clone,
mirroring `/home/tombo/projects/workflows`; `aws/baseline.yaml` and `aws/role.yaml` as template names,
`bin/provision` and `bin/teardown` as command names, `TrustedWorkflowRefs` as the trust parameter
name, `cfn-lint` from conda-forge as the template validator, mirroring how `workflows` pins
`check-jsonschema`.

## Approach

### Which account, and who deploys into it

Everything in this plan lives in a dedicated member account of an AWS Organization whose management
account holds Organizations and IAM Identity Center alone. The OIDC provider, the service role, the
maintenance role and every `gha-<repo>-release` role are in the member account. That account is
new, so `aws/baseline.yaml` meets no existing `token.actions.githubusercontent.com` provider and
needs no import; the hand-provisioned objects stay in the account that holds them until a migration
retires them.

The operator reaches the member account through Identity Center and a permission set scoped to what
the baseline deploy and `bin/provision` call. The credentials are short-lived and nothing is stored
on the workstation.

An account instance of Identity Center would avoid AWS Organizations and is rejected: AWS scopes it
to application deployments in one account and Region, and it cannot be converted or merged into an
organization instance afterwards.

Nothing here leaves the always-free tier. Organizations and Identity Center carry no charge, and
IAM, STS, CloudFormation on `AWS::*` resources, SSM Parameter Store Standard and the `alias/aws/ssm`
managed key are free in perpetuity rather than for twelve months, so no allowance is consumed and
none has to be apportioned across the organization's accounts. Apportionment is the thing to rule
out, because AWS applies the free tier to an organization's total usage rather than to each account:
a quota-based tier would be shared, and an unmetered one cannot be drawn down. Consolidated billing
itself carries no fee.

### What the trust policy becomes

`StringEquals` takes an array, which is an OR, so the transition needs no second statement:

```json
"Condition": {
  "StringEquals": {
    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
    "token.actions.githubusercontent.com:job_workflow_ref": [
      "TomBorglum/workflows/.github/workflows/docker-hub-publish.yml@b1fc1cea3e9a178c4920991f22a661d8238d7d86",
      "TomBorglum/workflows/.github/workflows/docker-hub-publish.yml@<predecessor sha>"
    ]
  },
  "StringLike": {
    "token.actions.githubusercontent.com:sub":
      "repo:TomBorglum@<owner-id>/<repository>@<repository-id>:ref:refs/tags/v*"
  }
}
```

Nothing in `aws/role.yaml` names Docker Hub or `docker-hub-publish.yml`. The ref strings are passed
whole as a `CommaDelimitedList` stack parameter and used with `!Ref`: CloudFormation cannot map a
prefix over a list, so the caller composes them, and a ref string contains no comma. `v2.1.1` of
`TomBorglum/workflows` is `b1fc1cea3e9a178c4920991f22a661d8238d7d86`, the current newest release.

### What a target profile declares

`targets/dockerhub/target.yaml`, validated against `schema/target.json` by `check-jsonschema`, the
same validator and the same pattern `workflows` already uses for its config file. The modeline is
part of the file, not decoration: it is what gives an editor driving `yaml-language-server`
completion against the schema, and a profile authored without it validates in CI while editing
blind.

```yaml
# yaml-language-server: $schema=../../schema/target.json
workflow-repository: TomBorglum/workflows
workflow-path: .github/workflows/docker-hub-publish.yml
sub-context: 'ref:refs/tags/v*'
secrets:
  - path-template: /{project}/release/dockerhub-pat
    description: Docker Hub personal access token, Read & Write
repository-variables:
  - AWS_REGION
  - DOCKERHUB_NAMESPACE
repository-secrets:
  - AWS_RELEASE_ROLE_ARN
```

`targets/dockerhub/` is `target.yaml` and `scaffold/` alone. Provisioning makes no Docker Hub call,
and the repositories a release pushes to are not named until the consumer's maintainer fills
`<directory>` in `.github/docker-hub-publish.yml`, so this profile needs no `post-provision` and
`bin/provision` carries no hook to call one. The hook arrives with the first profile that has work
for it, which is also the first thing that would exercise it.

The caller scaffold `targets/dockerhub/scaffold/` holds the two files written into the consumer,
fixed here rather than left to the implementer:

```yaml
name: Release

on:
  release:
    types: [published]
  pull_request:

permissions:
  contents: read
  id-token: write

concurrency:
  group: release-${{ github.ref }}
  cancel-in-progress: false

jobs:
  publish:
    uses: TomBorglum/workflows/.github/workflows/docker-hub-publish.yml@<sha> # <version>
    with:
      aws-region: ${{ vars.AWS_REGION }}
      aws-ssm-parameter: /<project>/release/dockerhub-pat
      dockerhub-namespace: ${{ vars.DOCKERHUB_NAMESPACE }}
    secrets:
      aws-role-arn: ${{ secrets.AWS_RELEASE_ROLE_ARN }}
```

`docker-hub-publish.yml` declares neither triggers nor concurrency, so both are the caller's. The
`config` input is omitted because its default is already `.github/docker-hub-publish.yml`.
`pull_request` is included because every event but `release` builds, scans and gates while
publishing nothing.

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/TomBorglum/workflows/<version>/schema/docker-hub-publish.json
images:
  directories:
    <directory>:
```

### What the publishing workflow refuses

Docker Hub creates a repository on first push and has no account setting to refuse, so
`.github/workflows/docker-hub-publish.yml` refuses instead. Its `push` job already derives every
repository the release will push to from one composition step, as
`<namespace>/<repository>-<directory>` per image directory and per compose directory, and carries
them as the `image-list` and `compose-list` outputs of `meta`. The gate reads both, skipping an
empty one, and for each name calls:

```
HEAD https://hub.docker.com/v2/namespaces/<namespace>/repositories/<repository>
```

`200` passes. `404` fails the release naming the repository. Any other status fails naming the
status: an unproven precondition is a refusal, not a pass.

The gate goes in `Read the Docker Hub PAT and log in`, the first step of the trusted job, so a
missing repository fails before an image is downloaded, for the reason the SSM path check is
already first. That step's standing constraint is that the PAT occupies no variable, output or
file, and the gate keeps it: a second `aws ssm get-parameter` pipes into
`jq -Rn --arg identifier "$DOCKERHUB_NAMESPACE" '{identifier: $identifier, secret: input}'`, whose
output goes to `curl --data @-`, and the bearer token from `POST /v2/auth/token` reaches `curl`
through `--header @-`. Neither secret reaches a command line.

A consumer adopting the release that carries the gate needs its trust policy repointed at that
commit, which is what Phase 5 already does for every release.

### What CloudFormation holds, and what it does not

The stack holds the IAM role, its trust policy and its inline policy, plus the `WorkflowRepository`
and `WorkflowPath` parameters that tell the reconciler whose releases to follow. It does not hold
the SSM parameter: `AWS::SSM::Parameter` does not create a `SecureString`, and routing a credential
through a stack parameter would place it in stack events regardless. `bin/provision` writes it with
`aws ssm put-parameter --type SecureString --tier Standard`, and `bin/teardown` deletes it
explicitly, because `delete-stack` will not.

Two values cannot be resolved inside a template and are passed as parameters: the `alias/aws/ssm`
key ARN, since an IAM `Resource` must name a key ARN rather than an alias, and the owner and
repository ids the immutable `sub` form carries.

**The service role is attached at create time and never afterwards.** A stack created without one
performs updates under the caller's own credentials, which would force the maintenance role to hold
the IAM write directly, and a service role cannot be attached to an existing stack. Updates then run
as that role whoever triggers them, so the trusted set can be rewritten and nothing else can: an
update carrying an altered template that tries to write the role's inline policy fails with
`AccessDenied` and rolls back.

That holds only because the stack never creates the role. Creating an `AWS::IAM::Role` that carries
`Policies` calls `iam:CreateRole` and `iam:PutRolePolicy`, which the service role does not hold, so
the first `create-stack` would fail under it. `bin/provision` instead creates the role and writes its
inline policy with the workstation's own credentials, then brings it under the stack with
`create-change-set --change-set-type IMPORT --role-arn <service role>`. An import reads the resource
and writes the stack's record of it; it calls neither action. The role therefore carries
`DeletionPolicy: Retain`, which import requires, and `bin/teardown` deletes the role itself after
`delete-stack`, as it already must for the SSM parameter.

The residual risk is bounded and inherent — whoever controls maintenance can repoint any
`gha-*-release` trust policy, and each of those roles can read the parameters its own profile
declared.

### What provisioning does

`bin/provision --target dockerhub --repo <owner>/<repo> --project <name> --region <region>`, with
any variable the profile declares passed as `--var NAME=value`:

1. Reads and validates `targets/<target>/target.yaml`.
2. Resolves `owner.id` and `id` with `gh api repos/<owner>/<repo>`, and the key ARN with
   `aws kms describe-key --key-id alias/aws/ssm`.
3. Resolves the newest released SHA of the profile's `workflow-repository` with
   `gh api repos/<repo>/releases/latest`.
4. Prompts with `read -rs` for each secret the profile declares, writes it with
   `aws ssm put-parameter`, and clears it.
5. Puts `aws/role.yaml` behind stack `gha-<repo>-release`. Where the stack does not exist, creates
   the role and its inline policy with `aws iam create-role` and `aws iam put-role-policy`, then
   imports it with `create-change-set --change-set-type IMPORT --role-arn <service role>` followed by
   `execute-change-set`. Where it does, `aws cloudformation deploy --role-arn <service role>`
   converges it. The service role is bound by the import and is never passed again.
6. Writes the repository secrets and variables the profile names, with `gh secret set` and
   `gh variable set`.
7. Opens a pull request on the consumer adding the profile's scaffold, pinned to the SHA from
   step 3. A pull request rather than a push, which `main-protection` forbids on a public consumer
   and which would bypass review on a private one.
8. Prints what it established: the role, both trust claims, the pinned workflow ref and the
   parameter paths the role may read. Nothing about the
   consumer's own governance, which it neither set nor can soundly observe.

`--dry-run` performs steps 1 to 3 and renders every artefact to stdout without writing anything,
which is what the phase verifications diff against committed fixtures.

### What maintenance does

`.github/workflows/maintain-trust.yml`, on `repository_dispatch` and on a daily schedule:

1. Lists its own stacks matching `gha-*-release` and reads each one's `WorkflowRepository`,
   `WorkflowPath` and `TrustedWorkflowRefs`.
2. For each distinct workflow repository, lists released SHAs with their publication dates.
3. Computes each stack's trusted set: the newest released SHA, plus each predecessor both within 30
   days of its supersession and not yet confirmed superseded by the consumer's pin. Reading the
   consumer's pin can only remove a value, never add one. A SHA enters the set only when an exact
   `v*.*.*` tag of that repository points at the commit, so no branch head or unreleased commit can
   become a trust target.
4. Calls `aws cloudformation update-stack --use-previous-template` with the new
   `TrustedWorkflowRefs`. The service role is already bound, so no role and no template are sent.
5. Opens or updates an issue on any consumer whose pinned SHA falls inside 7 days of its backstop,
   skipping with a note where the App is not installed.
6. Reads each role's live assume-role policy with `iam:GetRole` and diffs it against the set the
   stack records. A mismatch fails the run and names the role, the unexpected value and the expected
   one. Reported, never corrected.

## Files

In `TomBorglum/oidc`, created by Phase 1:

| Path | Holds |
| --- | --- |
| `aws/baseline.yaml` | The `token.actions.githubusercontent.com` OIDC provider, the CloudFormation service role, the maintenance role and its trust policy |
| `aws/role.yaml` | The generic per-repository role, trust policy and SSM and KMS inline policy. Names no target |
| `schema/target.json` | What a `target.yaml` may declare |
| `targets/dockerhub/target.yaml`, `scaffold/` | The first profile |
| `bin/provision`, `bin/teardown` | The workstation commands |
| `.github/workflows/maintain-trust.yml` | Release-triggered and scheduled stack updates, and the drift diff |
| `test/fixture-*` | Rendered artefacts the `--dry-run` output is diffed against |
| `pixi.toml`, `.envrc` | `cfn-lint` and `check-jsonschema` pinned exactly, `use pixi 0.86.0` |
| `.github/workflows/release-please.yml`, `sonarcloud.yml`, `test.yml`, `.github/dependabot.yml`, `release-please-config.json`, `.release-please-manifest.json`, `sonar-project.properties` | Copied from `TomBorglum/workflows` and adjusted for `TomBorglum_oidc`. The `_` prefix is dropped: it distinguishes an internal workflow from a reusable one in a repository that publishes both, and every workflow here executes |
| `.github/workflows/update-pixi-dependencies.yml`, `update-direnv-dependencies.yml` | Scheduled callers of the reusable updaters in `TomBorglum/workflows`, which cover the two ecosystems Dependabot has none for. Every input left at its default; both pass `AUTOMATION_APP_CLIENT_ID` and `AUTOMATION_APP_PRIVATE_KEY` |

Scaffolding follows `TomBorglum/workflows`: `main-protection` requiring `Tests pass` and
`SonarCloud Code Analysis` with no bypass actors, `version-tags` with Integration `6342757` as its
only bypass actor, `released-versions` with none. `.github/dependabot.yml` keeps the `deps` prefix,
the `actions` group and the 7-day cooldown; its reasoning about a shared `.github/workflows`
directory does not apply, since `oidc` publishes no reusable workflow, so that comment is rewritten
rather than copied. Dependabot's `github-actions` ecosystem is what keeps the `uses:` pin in the two
updater callers current, so the three exact pins in `pixi.toml` and the one in `.envrc` are reached
by the updaters and the updaters themselves by Dependabot.

In `TomBorglum/workflows`, Phases 8 and 9:

| Path | Change |
| --- | --- |
| `docs/docker-hub-publish.md` | §"The AWS objects" loses the policy JSON, the wizard steps and the Access Analyzer notes, and keeps what a caller provides, why `sub` and `job_workflow_ref` are a boundary only together, the rename warning, the claim-dump diagnosis and the verification commands. §"Restricting who can create tags" states what a private repository cannot enforce |
| `README.md` | Pinning table: `@<sha>` becomes the rule for `docker-hub-publish`, replacing the `@v1.2.3` exception |
| `.github/workflows/docker-hub-publish.yml` | `Read the Docker Hub PAT and log in` gains the existence gate of §"What the publishing workflow refuses". No input, no permission and no other step changes |

`schema/docker-hub-publish.json` is unchanged, and neither file is renamed. Renaming either breaks
every consumer, since the profile's `workflow-path` names it; Phase 5 asserts it still resolves at
the pinned SHA.

Authoring rules: `~/.claude/rules/authored-documents.md` for every markdown file, and
`~/.claude/rules/code-comments.md` for the templates, the shell, the workflow YAML and the JSON
schema. No departures.

## Verification

Baselines were taken at `b1fc1ce` on branch `worktree-automate-oidc`. Steps 3 to 7 were
retaken at `68e2932`, the base Phase 3 was cut from, because Phase 1 added the validators that
step 3's original baseline reported missing. Steps 4 to 7 were retaken again at `8db8cca`, the
base Phase 4 was cut from, because Phase 3 added `schema/target.json` and `bin/provision`.
Steps 17 to 19 were added at Phase 4's gate: step 17 against `8db8cca`, step 18 against
`b1fc1ce` of `TomBorglum/workflows`. Steps 3, 4 and 6 were retaken at `0c206f3`, the base Phase 5
was cut from, because Phase 3 added `aws/role.yaml`, which step 3's previous baseline reported
missing.

1. `gh api repos/TomBorglum/oidc --jq .full_name` prints `TomBorglum/oidc`.
   Unchanged tree: `gh: Not Found (HTTP 404)`.
2. `gh api repos/TomBorglum/oidc/rulesets --jq '[.[].name] | sort'` prints
   `["main-protection","released-versions","version-tags"]`. Unchanged tree: `404`, as above.
3. `pixi run cfn-lint aws/baseline.yaml aws/role.yaml` exits 0 with no finding.
   Unchanged tree: no output, exit 0. Phase 3 added `aws/role.yaml`, so this step holds at
   Phase 5's base and Phase 5 keeps it from regressing.
4. `pixi run check-jsonschema --check-metaschema schema/target.json` exits 0. A schema that is not
   a valid schema accepts anything, so the instance check in step 5 proves nothing without this one.
   Unchanged tree: `ok -- validation done`, exit 0. Phase 3 added the schema, so this step holds
   at Phase 4's and Phase 5's base alike, and each keeps it from regressing.
5. `pixi run check-jsonschema --schemafile schema/target.json targets/*/target.yaml` exits 0.
   Unchanged tree: `no matches found: targets/*/target.yaml`, exit 1, the glob never reaching the
   command.
6. `grep -ciE 'docker[ -]?hub|dockerhub' aws/role.yaml aws/baseline.yaml
   .github/workflows/maintain-trust.yml` prints `0` for each file. The core is target-agnostic, and
   this is what proves it rather than asserts it. Unchanged tree: `0` for `aws/role.yaml` and
   `aws/baseline.yaml`, with a `No such file or directory` warning for
   `.github/workflows/maintain-trust.yml`, which is Phase 5's.
7. `bin/provision --dry-run --target dockerhub --repo TomBorglum/stock-picker --project
   stock-picker --region eu-north-1 --var DOCKERHUB_NAMESPACE=tomborglum` renders the trust policy,
   the inline policy and both scaffold files, and each matches its `test/fixture-*` byte for byte
   under `diff`. Unchanged tree: `no target profile at targets/dockerhub/target.yaml`, exit 1.
8. `grep -cE 'PutRolePolicy|AttachRolePolicy|PutUserPolicy|CreateRole' aws/baseline.yaml` prints
   `0`. The service role's permanent attachment makes its permission set the boundary, so an added
   policy-writing action here would silently reopen the escalation path.
   Unchanged tree: no such file.
9. `grep -c '"Version": "2012-10-17"' docs/docker-hub-publish.md` prints `0`. Unchanged tree: `2`.
10. `grep -c 'TomBorglum/oidc' docs/docker-hub-publish.md README.md` prints a non-zero count for
    each file. Unchanged tree: `docs/docker-hub-publish.md:0 README.md:0`.
11. `grep -c 'pin it to an exact `@v1.2.3`' README.md` prints `0`. Unchanged tree: `1`.
12. Judgement: `docs/docker-hub-publish.md` §"The AWS objects" and §"Restricting who can create
    tags" state that `sub` and `job_workflow_ref` bound the role only together, that renaming the
    workflow file breaks every caller, how to read the claim dump when the exchange is refused, and
    what a private repository without rulesets does not guarantee. None of the removed JSON is
    paraphrased back into prose.
13. `aws organizations describe-organization --query 'Organization.FeatureSet' --output text`,
    run under the organization-read profile, prints `ALL`. Unchanged tree: `Unable to locate credentials`, since no credential is configured on the
    workstation and the account is in no organization.
14. `aws iam list-users --query 'length(Users)' --output text`, run against the member account,
    prints `0`. The permission set is the only way in, and this is what proves no IAM user was
    created alongside it. Unchanged tree: `Unable to locate credentials`.
15. `aws sts get-caller-identity --query Arn --output text` prints an
    `arn:aws:sts::<member-account>:assumed-role/AWSReservedSSO_*` ARN, not an `:user/` one.
    Unchanged tree: `Unable to locate credentials`.

16. `grep -c 'rulesets' bin/provision` prints `0`. Provisioning writes the secrets and variables
    the role requires; a ruleset call here would make `oidc` an enforcer of repository policy on
    repositories its operator may not own. Unchanged tree: `0`, the invariant holding before the
    step that could have broken it was written.
17. `grep -rl 'hub.docker.com\|post-provision' bin targets` prints nothing and exits 1.
    Provisioning reaches Docker Hub not at all: the precondition is the publishing workflow's, and
    a call from here would be the creation this plan removed returning by another route. The
    second pattern holds the hook out with it, since a hook no profile declares is untested code
    in the script that handles the credential. Unchanged tree:
    `ugrep: warning: targets: No such file or directory`, exit 2, `targets/` being Phase 4's.
18. In `TomBorglum/workflows`,
    `awk '/- name: Read the Docker Hub PAT and log in/{f=1;next} f&&/^      - name:/{exit} f&&/v2\/namespaces/{c++} END{print c+0}' .github/workflows/docker-hub-publish.yml`
    prints a non-zero count. The gate is worthless in a later step, because `docker login` is what
    the creation follows from, and worthless in a job the trust policy does not pin. Unchanged
    tree: `0`, at `b1fc1ce`.
19. Judgement: in `TomBorglum/workflows`, the `Read the Docker Hub PAT and log in` step of
    `.github/workflows/docker-hub-publish.yml`. Every name in `image-list` and `compose-list` is
    checked, an empty list is skipped rather than iterated as one empty name, a status that is
    neither `200` nor `404` fails the job, and no refusal message carries the PAT or the bearer
    token. The PAT still occupies no variable, output or file.

## Phases

### Phase 1 — Account baseline
- Status: awaiting gate
- Kind: feature
- Deliverable: `TomBorglum/oidc` exists, conforms to this ecosystem's CI, and the shared AWS objects — OIDC provider, CloudFormation service role, maintenance role — deploy from a released template.
- Complexity: complex — the phase defines the permission surface every later phase assumes, including the role that may write trust policies.
- Agent: implement-complex
- Gate: PR
- Branch: feat/automated-oidc-provisioning-phase-1
- PR: 1 — https://github.com/TomBorglum/oidc/pull/1
- Scope: Create the repository with `gh repo create TomBorglum/oidc --public`, apply the three rulesets, copy and adjust the release-please, Dependabot, SonarCloud, pixi and direnv scaffolding, wire the two reusable dependency updaters Dependabot cannot cover, write `aws/baseline.yaml` and the README section that deploys it, and move this plan to `plans/automated-oidc-provisioning.md`. Covered by Verification 1, 2, 3, 8.
- Notes: **Stopped at the thin-phase check: 13 changed files, plan excluded, against a cap of ten. The user then directed that the phase ship as one pull request, so the split below was declined and the work committed at 13 files.** Round trips: 0. Proposed narrower boundary, declined: split this phase in three, each independently shippable and each inside the cap. **1a Toolchain and gates** (7 files) — `.envrc`, `.gitignore`, `pixi.toml`, `pixi.lock`, `.github/workflows/test.yml`, `.github/workflows/sonarcloud.yml`, `sonar-project.properties`. Deliverable: the repository has its validators pinned and both checks `main-protection` requires report, so any pull request can merge. **1b Release automation** (4 files) — `.github/workflows/release-please.yml`, `release-please-config.json`, `.release-please-manifest.json`, `.github/dependabot.yml`, plus creating the `version-tags` ruleset. Deliverable: a merge to `main` cuts a release and dependencies are updated. **1c Account baseline** (2 files) — `aws/baseline.yaml`, `README.md`. Deliverable: the OIDC provider, the CloudFormation service role and the maintenance role deploy from a released template. A two-way split does not fit: toolchain plus release automation is 11 files, and pairing release automation with the AWS baseline groups unrelated work. Verification 3 and 8 move to 1c, Verification 1 and 2 to 1b; 1a carries none of the four and is judged by its own checks reporting.
  Verified before the stop, by this session: Verification 1 prints `TomBorglum/oidc`; Verification 3, run as `pixi run cfn-lint aws/baseline.yaml` because `aws/role.yaml` is Phase 3's, exits 0 with no finding; Verification 8 prints `0`. Verification 2 prints `["main-protection","released-versions","version-tags"]`. All four pass.
  All three rulesets applied, matching `TomBorglum/workflows` except `version-tags`' bypass actor, which is `oidc-bot` (`6342757`) rather than `tomborglum-workflows-bot` (`5286825`). A PAT cannot read a privately listed App's id (`GET /apps/oidc-bot` is `404`) or change an installation (`user/installations` is `403`), so both came from the user. `oidc-bot` carries Contents, Pull requests and Issues read/write, which release-please needs for the `autorelease:*` labels. `TomBorglum_oidc` also needs onboarding on SonarCloud, because `main-protection` requires the `SonarCloud Code Analysis` check with no bypass actors.
  Carried from the implementation, none of it settled by the plan: `release-please.yml` drops the source file's major and minor moving-tag steps and its bot-identity step, since `oidc` publishes no reusable workflow and nothing pins it by a moving tag; the service role's trust policy carries no `aws:SourceAccount` condition, because a stack's service role is always in the stack's own account and a condition on a key CloudFormation may not supply would deny every operation; `cfn-lint` is pinned `==1.64.0` and `check-jsonschema` `==0.40.0`. Two permission-surface questions are deferred to the phase that meets them: an `IMPORT` change set may need `iam:GetRolePolicy` and `iam:ListRolePolicies` on the service role if CloudFormation reads the imported role's inline policy, which is Phase 3's to settle; and the maintenance role already carries the `iam:GetRole` that Phase 7's Scope says Phase 7 adds, so that clause of Phase 7 is already satisfied.
  Added at the gate, on the user's instruction: `update-pixi-dependencies.yml` and `update-direnv-dependencies.yml`, scheduled Monday and Tuesday so their pull requests do not open together, both calling `TomBorglum/workflows` at `b1fc1cea3e9a178c4920991f22a661d8238d7d86` (`v2.1.1`, confirmed still newest). Without them nothing moved `cfn-lint ==1.64.0`, `check-jsonschema ==0.40.0` or `use pixi 0.86.0`, and `pixi.toml`'s comment named an updater the repository did not call. This takes the phase to 15 changed files, plan excluded; Decision "Phase 1 breadth" records the 13 the user ruled on.
  Dropped at the gate, on the user's instruction: the `shellcheck ==0.11.0` pin, and `pixi.lock` re-locked with `pixi lock`. SonarCloud's Shell analyzer covers Bash and POSIX Shell and is not Enterprise-gated, confirmed against its language documentation, and no other repository in this ecosystem pins `shellcheck`. Verification 4 was the `shellcheck` step and now carries `check-jsonschema --check-metaschema`, which keeps the numbering and every `Covered by Verification …` citation valid; `check-jsonschema ==0.40.0` was already pinned, so nothing was added for it here. The CI job that runs it belongs to Phase 3, which is the first phase where `schema/target.json` exists. `pixi run cfn-lint aws/baseline.yaml` and `pixi run check-jsonschema --version` both exit 0 against the re-locked environment.
  Renamed at the gate, on the user's instruction: the three workflows lose the `_` prefix the copies carried. It marks an internal workflow in a repository that publishes reusable ones too, which `oidc` does not. No status check context changes, because `main-protection` requires the job `name:` `Tests pass` and SonarCloud's own `SonarCloud Code Analysis`, neither derived from a filename.

### Phase 2 — Account and operator identity
- Status: awaiting gate
- Kind: —
- Deliverable: a dedicated member account holds the baseline, and the operator reaches it with short-lived credentials from IAM Identity Center rather than an access key.
- Complexity: —
- Agent: —
- Gate: runbook
- Branch: docs/automated-oidc-provisioning-phase-2
- PR: 4 — https://github.com/TomBorglum/oidc/pull/4
- Scope: Performed in the AWS console and with the AWS CLI, which is already `aws-cli/2.31.35` on the workstation and so supports `configure sso`. Creates and changes nothing in this repository. Covered by Verification 13, 14, 15.
- Steps:
  1. Create an AWS Organization from the account that holds today's hand-provisioned objects, with
     all features enabled. That account becomes the management account. Performed in the console:
     the CLI path needs a credential in that account, which the workstation does not hold. The
     account only gains objects: the `AWSServiceRoleForOrganizations` service-linked role, service
     control policies enabled on the root, and a default SCP attached there. The existing OIDC
     provider, roles, SSM parameters and IAM user are unmodified, and the publishing they serve
     keeps working. That default SCP cannot reach them: an SCP never applies to the management
     account, and the policy's two controls stop a member account leaving the organization and
     closing itself.
     1. Confirm the account belongs to no organization. `https://console.aws.amazon.com/organizations/v2`
        shows the introduction page for a standalone account and an accounts list for one that is
        already a member. An account in an organization cannot create one.
     2. Sign in to that account as its existing administrator IAM user, the one that created
        today's hand-provisioned objects. Nothing is created by hand in this step. The console
        creates the organization, AWS creates the `AWSServiceRoleForOrganizations` service-linked
        role, and Organizations creates and attaches the default SCP. The sign-in identity has to
        hold five permissions for that to succeed: `organizations:CreateOrganization` and
        `iam:CreateServiceLinkedRole` for the call, and `organizations:EnablePolicyType`,
        `organizations:CreatePolicy` and `organizations:AttachPolicy` for the default security
        controls substep 6 keeps. `AdministratorAccess` covers all five, so the list is what
        diagnoses an access-denied failure rather than work to do. That IAM user is outside this
        plan's inventory, and Verification 14 counts users in the member account alone, so it does
        not fail it.

        The console's top-right account menu names the signed-in identity, on a second line under
        the account name and id. An IAM user's name appears there; a root session shows no such
        line. Running
        `aws sts get-caller-identity --query Arn --output text` in CloudShell settles it, printing
        an `:user/` ARN or a `:root` one. Either identity creates the same organization, with the
        same feature set, service-linked role and default SCP, so a session that turns out to be
        root is a preference to correct rather than a result to undo.
     3. Open the Organizations console. Organizations is a global service with its endpoint in
        `us-east-1`, so the console's Region selector does not apply.
     4. Choose **Create an organization**. That button is all features, and the panel's own text
        under it says so. The **consolidated billing features** link below the button creates the
        other feature set, and converting afterwards needs every member account to accept a
        handshake. The page that follows lists the AWS accounts, holding this account alone in the
        root organizational unit. A wrong choice is undone on the console's
        **Settings** page with **Delete organization**, which is clean only while the organization
        holds no member account.
     5. Verify the management account's email address within 24 hours, if Organizations sends a
        verification mail. An account that verified before is not asked again. Verification gates
        inviting an existing account, not creating one, so runbook step 3 does not wait on it.
     6. Leave the service control policy Organizations attaches to the root in place. It stops a
        member account leaving the organization and closing itself. `aws organizations list-roots`
        reports `SERVICE_CONTROL_POLICY` as `ENABLED`, and
        `aws organizations list-policies-for-target --target-id <root id> --filter
        SERVICE_CONTROL_POLICY` lists what is attached, `FullAWSAccess` among it. The substep
        confirms and changes nothing, and an absent leave-and-close policy breaks nothing: no part
        of this plan rests on an SCP, whose reach is the member accounts rather than the trust
        policy that is the actual boundary.
     7. Confirm the feature set before going further, from CloudShell in this account:
        `aws organizations describe-organization --query 'Organization.FeatureSet' --output text`
        prints `ALL`. This is Verification 13's evidence, and taking it here rather than after
        step 4 is what makes it actionable: `CONSOLIDATED_BILLING` is corrected by deleting the
        organization and repeating substep 4, which costs nothing while no member account exists.
     8. Record the organization id, which starts `o-`, and the root organizational unit id, which
        starts `r-`. Both stay outside this repository, as the member account id does.
     9. Enable MFA on the management account's root user. That root user can create, change and
        delete every object this plan provisions, and no service control policy restricts the
        management account. `aws iam get-account-summary --query 'SummaryMap.AccountMFAEnabled'`
        returns `1` where it is already on. Assigning a device requires signing in as the root
        user; an administrator IAM user cannot do it on root's behalf.
     10. Expect no charge. The management account becomes the payer for every member account, and
        the payment method already on it covers the account runbook step 3 creates.
  2. Enable an organization instance of IAM Identity Center in the management account. Record the
     Region: an instance cannot be moved, only deleted and recreated. Identity Center brings its own
     identity store, whose MFA configuration is separate from the account's root and IAM user MFA,
     so neither one satisfies the other.
     1. Set the console's Region selector to `eu-north-1` before opening the service. The instance
        is created in whichever Region is current at that moment, and everything it holds — users,
        groups, permission sets and assignments — is stored there.
     2. Open the IAM Identity Center console, signed in to the management account as the
        administrator IAM user.
     3. Where a single-Region or multi-Region instance choice appears, take single-Region. Nothing
        in this plan reads Identity Center from a second Region.
     4. Choose **Enable**. Called from the management account of an existing organization, this
        creates the organization instance, of which a management account holds at most one.
     5. Record the AWS access portal URL, of the form `https://d-xxxxxxxxxx.awsapps.com/start`,
        alongside the Region. Runbook step 5 passes both to `aws configure sso`.
     6. Create a user in the Identity Center directory, which is the default identity source.
        Runbook step 4 assigns the permission sets to this user. It is a separate identity from the
        administrator IAM user the console is signed in as, and from the root user.
     7. Turn MFA on for that directory. The account's root and IAM user MFA does not reach it.
  3. Create a member account for this plan's objects and remove its root credentials. The
     management account keeps no workload.
     1. Create the account from the Organizations console, under **Add an AWS account** >
        **Create an AWS account**. Its root email address must be one no other AWS account uses,
        so the management account's address cannot be reused; a Gmail `+` alias is distinct to AWS
        and delivers to the same mailbox. Leave the IAM role name at
        `OrganizationAccountAccessRole`, which is how the management account reaches the new
        account before a permission set exists. Record the account id and the alias.
     2. Enable centralized root access from the management account, in IAM under **Root access
        management**, taking both root credentials management and privileged root actions, and
        leaving the delegated administrator empty. The member account's root user credentials read
        `Not present` before and after, and nothing is deleted: the enable is what blocks the
        forgot-password flow from creating one. Re-enabling a member account's root credentials is
        itself a privileged action, so the step is reversible. `sts:AssumeRoot` cannot be called
        with root credentials, so the administrator IAM user performs any such action.
  4. Create two permission sets and assign each to your user for one account. Provisioning goes to
     the member account alone and grants what the baseline deploy and `bin/provision` call, plus
     `iam:ListUsers`, which Verification 14 calls and no other step does. Organization read goes to
     the management account alone, which the provisioning set cannot reach, and grants
     `organizations:DescribeOrganization` for Verification 13.
     1. Sign in to the management account and set the console's Region to `eu-north-1`. A permission
        set is stored with the instance and is invisible from any other Region.
     2. Create the provisioning set under **Multi-account permissions** > **Permission sets**, as a
        custom permission set carrying this inline policy and no managed policy. Name it
        `oidc-provisioning` and leave the session duration at one hour. The name becomes the
        member account's `AWSReservedSSO_oidc-provisioning_<suffix>` role, which Verification 15
        reads.

        ```json
        {
          "Version": "2012-10-17",
          "Statement": [
            {
              "Sid": "Stacks",
              "Effect": "Allow",
              "Action": [
                "cloudformation:CreateStack",
                "cloudformation:UpdateStack",
                "cloudformation:DeleteStack",
                "cloudformation:DescribeStacks",
                "cloudformation:DescribeStackEvents",
                "cloudformation:ListStacks",
                "cloudformation:GetTemplateSummary",
                "cloudformation:CreateChangeSet",
                "cloudformation:DescribeChangeSet",
                "cloudformation:ExecuteChangeSet",
                "cloudformation:DeleteChangeSet"
              ],
              "Resource": "*"
            },
            {
              "Sid": "GitHubProvider",
              "Effect": "Allow",
              "Action": [
                "iam:CreateOpenIDConnectProvider",
                "iam:GetOpenIDConnectProvider",
                "iam:TagOpenIDConnectProvider"
              ],
              "Resource": "arn:aws:iam::*:oidc-provider/token.actions.githubusercontent.com"
            },
            {
              "Sid": "ReadRoles",
              "Effect": "Allow",
              "Action": [
                "iam:GetRole",
                "iam:GetRolePolicy",
                "iam:ListRolePolicies",
                "iam:ListRoleTags",
                "iam:ListUsers"
              ],
              "Resource": "*"
            },
            {
              "Sid": "WriteOwnRoles",
              "Effect": "Allow",
              "Action": [
                "iam:CreateRole",
                "iam:PutRolePolicy",
                "iam:UpdateAssumeRolePolicy",
                "iam:DeleteRole",
                "iam:DeleteRolePolicy",
                "iam:TagRole",
                "iam:UntagRole"
              ],
              "Resource": [
                "arn:aws:iam::*:role/oidc-cloudformation-service",
                "arn:aws:iam::*:role/oidc-trust-maintenance",
                "arn:aws:iam::*:role/gha-*-release"
              ]
            },
            {
              "Sid": "PassServiceRole",
              "Effect": "Allow",
              "Action": "iam:PassRole",
              "Resource": "arn:aws:iam::*:role/oidc-cloudformation-service",
              "Condition": {
                "StringEquals": { "iam:PassedToService": "cloudformation.amazonaws.com" }
              }
            },
            {
              "Sid": "Parameters",
              "Effect": "Allow",
              "Action": [
                "ssm:PutParameter",
                "ssm:GetParameter",
                "ssm:DeleteParameter"
              ],
              "Resource": "*"
            },
            {
              "Sid": "DescribeDefaultKey",
              "Effect": "Allow",
              "Action": "kms:DescribeKey",
              "Resource": "*"
            },
            {
              "Sid": "EncryptThroughSsm",
              "Effect": "Allow",
              "Action": ["kms:Encrypt", "kms:Decrypt"],
              "Resource": "*",
              "Condition": {
                "StringLike": { "kms:ViaService": "ssm.*.amazonaws.com" }
              }
            }
          ]
        }
        ```

        Entries this step adds to the Scope's enumeration, each needed by a call that enumeration
        already implies: `cloudformation:GetTemplateSummary`, which `aws cloudformation deploy`
        calls before it creates a change set; `iam:UpdateAssumeRolePolicy`, `iam:ListRolePolicies`
        and the role tag actions, which CloudFormation calls when an update changes a role the
        stack owns; and `kms:Encrypt` through SSM, without which a `SecureString` cannot be written
        under `alias/aws/ssm`. `kms:DescribeKey` carries no `kms:ViaService` condition because
        `bin/provision` calls it directly rather than through SSM. `iam:PassRole` names the service
        role with the account wildcarded, since the set reaches one account and the account id
        stays outside this repository.

        The role-writing actions name the three roles this plan creates rather than every role in
        the account, which keeps `OrganizationAccountAccessRole` and the Identity Center roles out
        of reach. Naming them also clears Access Analyzer's
        `IamPermissionsManagementWithStarInResource` finding, which `iam:PutRolePolicy` on `*`
        raises; the `gha-*-release` wildcard inside a role ARN does not raise it.
     3. Create the organization-read set the same way, named `organization-read`:

        ```json
        {
          "Version": "2012-10-17",
          "Statement": [
            {
              "Effect": "Allow",
              "Action": "organizations:DescribeOrganization",
              "Resource": "*"
            }
          ]
        }
        ```
     4. Assign `oidc-provisioning` to the directory user on the member account, under
        **Multi-account permissions** > **AWS accounts**. Identity Center provisions the reserved
        role into that account on submission.
     5. Assign `organization-read` to the same user on the management account.
     6. A missing action surfaces as an `AccessDenied` naming it, from the CLI directly or in
        `aws cloudformation describe-stack-events`. Add it to the permission set's inline policy,
        then confirm the set reports no pending provisioning, re-provisioning it from its own page
        where the console asks.
  5. Configure a CLI profile per permission set with `aws configure sso`, and confirm Verification
     15 names the provisioning role in the member account.
     1. Run `aws configure sso` and answer with the session name `oidc`, the portal URL and
        `eu-north-1` recorded in step 2, the default registration scope, the member account, the
        `oidc-provisioning` role, `eu-north-1` as the client Region, `json` as the output format
        and `oidc-provisioning` as the profile name. Authorising the device needs a browser; where
        the command cannot open one it prints the URL and the code to enter.
     2. Run it again for the second profile, giving the same session name so one sign-in covers
        both, then the management account, the `organization-read` role and `organization-read` as
        the profile name.
     3. Verification 15, which is also what proves the assignment reached the member account:

        ```sh
        aws sts get-caller-identity --query Arn --output text --profile oidc-provisioning
        ```

     4. Verification 14:

        ```sh
        aws iam list-users --query 'length(Users)' --output text --profile oidc-provisioning
        ```

     5. Verification 13, taken again under the profile its Decision names rather than from
        CloudShell:

        ```sh
        aws organizations describe-organization --query 'Organization.FeatureSet' \
          --output text --profile organization-read
        ```

     6. An expired session is renewed with `aws sso login --profile <name>`. What the workstation
        holds afterwards is `~/.aws/config` and a cached token that expires; no access key is
        written.
  6. Deploy `aws/baseline.yaml` into the member account under the provisioning profile, with
     the command `README.md` gives.
  7. Report the member account id and the Region. Neither is committed: `aws/baseline.yaml` resolves both with `!Sub` and names no account.
  8. After the first full billing day, confirm Cost Explorer shows no charge for Organizations or
     Identity Center. Performed in the management account as the administrator IAM user: it is the
     payer under consolidated billing, so the member account holds no billing data of its own, and
     neither permission set grants a Cost Explorer action. Substep 1.10 is the same check.
- Abort: steps 1 and 2 are reversible and step 3 is not, so the clean abandonment point is before a
  member account exists. With the organization empty, **Settings** > **Delete organization** and the
  organization id returns the management account to a standalone account, closing nothing and leaving
  the hand-provisioned objects as they are. Once step 3 has run, deleting the organization first
  requires removing every member account, and an account created through Organizations carries none
  of the standalone information that removal needs: a support plan, verified contact details and a
  payment method must be supplied first, or the call fails with `ConstraintViolationException`.
  Closing the member account instead imposes a 90-day post-closure period before the organization can
  be deleted. Supplying that standalone information needs a root sign-in, so substep 3.2's deletion
  has to be undone first by re-enabling the member account's root credentials.
- Progress: runbook steps 1 and 2 are done. The organization exists with the management account
  alone in the root organizational unit, created by the account's existing administrator IAM user
  rather than its root user. Substep 7 prints `ALL`, so Verification 13 passes and the feature set
  needs no correction. The email is verified, the root carries `FullAWSAccess` with the default
  `DenyLeaveAndCloseAccount`, and the root user and the administrator IAM user both already hold
  MFA. Step 1 is complete but for substep 10, the billing check a day after.
  Step 2 enabled a single-Region organization instance in `eu-north-1` with no additional Region.
  The Enable page carried no instance-type control and no account-instance link, so substep 4's
  check is read from the absence of the choice: from the management account of an existing
  organization the organization instance is the only kind the console will create. Permission set
  support and the primary Region are both marked unchangeable later. The portal URL and the Region
  are recorded outside the repository, as substep 5 requires. The directory user carries a `+`
  alias of the operator's mailbox; the identity store enforces email uniqueness within itself
  alone, so the address the root and administrator IAM users hold would also have been accepted.
  MFA is always-on, device registration is required at
  sign in, and emailed verification codes are left unselected, because that mailbox also receives
  root-account recovery mail and an emailed code from it is not a second factor. The directory
  user's address was afterwards changed to the operator's plain mailbox, since only an AWS account
  root email has to be unique and the alias bought nothing.
  Step 3 is done. The member account is named for its purpose and carries a `+` alias as its root
  email, the management account's address being taken. Its id stays outside the repository, as
  step 7 requires. Its root user credentials read `Not present` before and after substep 3.2, which
  enables centralized root access with both capabilities and no delegated administrator. The
  organization is past the clean abandonment point the Abort note describes.
  Step 4 is done. Both permission sets carry one inline policy and no managed policy, and each is
  assigned to the directory user on one account: `oidc-provisioning` on the member account,
  `organization-read` on the management account. The member account is itself named
  `oidc-provisioning`, which the permission set shares; a permission set's name cannot be changed
  after creation. Access Analyzer raised `IamPermissionsManagementWithStarInResource` against
  `iam:PutRolePolicy` on `*`, which naming the three roles cleared.
  Step 5 is done. Both profiles share the `oidc` session, so one device authorisation covers them,
  and each names one account and one role. Verification 15 prints
  `arn:aws:sts::<member>:assumed-role/AWSReservedSSO_oidc-provisioning_<suffix>/tombo-org`,
  Verification 14 prints `0`, and Verification 13 prints `ALL` under the `organization-read`
  profile. All three pass. The directory user holds both assignments, so the account picker offers
  both accounts and the account chosen is what separates the profiles.
  Step 6 is done. `oidc-baseline` is `CREATE_COMPLETE` in the member account, exporting the
  provider, `oidc-cloudformation-service` and `oidc-trust-maintenance` ARNs. The deploy raised no
  `AccessDenied`, so the permission set as substep 4.2 writes it covers a create of this template;
  whether it covers an update of one is untested until a later deploy changes it. Step 7 is done
  with it: the account id and the Region were reported in the session and committed nowhere.
  Step 8 is outstanding and is the only step left. The organization was created on 2026-12-27, so
  the first full billing day closes on 2026-12-28 and the check can be taken on or after
  2026-12-29. It gates nothing: the objects this phase provisions are in services that carry no
  charge, and a charge appearing would be a fact to act on rather than a defect in what was built.
- Notes: `README.md`'s account-baseline section now names the Identity Center permission set as the deploy credential, corrected on Phase 1's pull request because no later phase owns `oidc`'s README. Still wrong there and in `aws/baseline.yaml`: both say an account already trusting `token.actions.githubusercontent.com` imports the existing provider into the stack, which no command in this repository performs. Step 3 makes it moot here by deploying into a new member account, and it stays wrong for a reader deploying into an occupied one.

### Phase 3 — Generic role provisioning
- Status: awaiting gate
- Kind: feature
- Deliverable: any repository can be given a role that trusts one SHA-pinned reusable workflow and reads the SSM parameters a target declares, with no target built yet.
- Complexity: complex — composes a trust policy that is the whole security boundary, and handles a credential.
- Agent: implement-complex
- Gate: PR
- Branch: feat/automated-oidc-provisioning-phase-3
- PR: 7 — https://github.com/TomBorglum/oidc/pull/7
- Scope: `aws/role.yaml`, `schema/target.json` carrying `"$schema": "https://json-schema.org/draft/2020-12/schema"`, `bin/provision` steps 1 to 6, `bin/teardown`, and the `test/fixture-*` files for the trust and inline policies. Adds a `Schemas` job to `.github/workflows/test.yml` running Verification 4, and extends `tests-pass`'s `needs:` and its env assertions to it — a job left out of `needs` reports its own context but does not gate the merge, since `Tests pass` is the only context `main-protection` requires. Covered by Verification 3, 4, 5, 6, 7.
- Notes: Round trips: 0. Seven changed files, plan excluded, inside the ten-file cap.
  Verification 3, 4 and 6 pass against the committed tree. Verification 5 and the two scaffold
  renderings Verification 7 names need `targets/dockerhub/`, which is Phase 4's, so they are first
  exercisable there; the plan's Phase 4 Scope already says so of Verification 5. Verification 7's
  trust and inline policy artefacts were exercised here against a `targets/dockerhub/target.yaml`
  transcribed from §"What a target profile declares", run, diffed identically against both
  `test/fixture-*.json`, and removed; the profile is not in the branch.
  Phase 1 deferred to this phase whether an `IMPORT` change set needs `iam:GetRolePolicy` and
  `iam:ListRolePolicies` on the service role. It does not. AWS documents that import validates only
  that the resource exists and that the template's properties satisfy the resource type schema, and
  states that "CloudFormation doesn't check that the template configuration matches the actual
  configuration of resource properties". The `iam:GetRole` the service role already holds covers it,
  so `aws/baseline.yaml` is unchanged and the deployed baseline needs no redeploy.
  Settled in implementation, none of it fixed by the plan: `--dry-run` makes no AWS call and renders
  `<account-id>` and `<ssm-key-arn>` in place of the AWS-derived values, because the fixtures must be
  diffable byte for byte and the member account id is committed nowhere; `aws cloudformation deploy`
  on an existing stack omits `--role-arn`, resolving step 5 against §"What CloudFormation holds",
  which says the service role is never passed again, and the bound role governs the update either
  way; `schema/target.json` requires `workflow-repository`, `workflow-path`, `sub-context` and
  `secrets` alone, the two repository-name lists being legitimately absent from a profile that writes
  none; `check-jsonschema` output goes to stderr so `--dry-run`'s stdout carries artefacts alone;
  `create-change-set` takes its parameters as JSON because the shorthand parser reads a comma inside
  a value as a field separator, while `deploy --parameter-overrides` takes `Key=Value` arguments.
  Carried forward: `bin/provision` and `bin/teardown` parse `target.yaml` with PyYAML from the pixi
  environment, where it is present only as a transitive dependency of `cfn-lint`. `pixi.toml` pins no
  `pyyaml`. A `cfn-lint` bump that drops it breaks both scripts, and the pin belongs to whichever
  later phase next edits `pixi.toml`.

### Phase 4 — Docker Hub target
- Status: awaiting gate
- Kind: feature
- Deliverable: one command takes a repository from nothing to publishable on Docker Hub, the Docker Hub repositories excepted, which their owner creates.
- Complexity: standard
- Agent: implement-standard
- Gate: PR
- Branch: feat/automated-oidc-provisioning-phase-4
- PR: 8 — https://github.com/TomBorglum/oidc/pull/8
- Scope: `targets/dockerhub/` entire — `target.yaml` with its `# yaml-language-server: $schema=../../schema/target.json` modeline and `scaffold/` — plus `bin/provision` steps 7 and 8 and their fixtures, and the `README.md` section naming the consumer-side controls the trust policy does not bound. Adds Verification 5 to the `Schemas` job Phase 3 created, which is the first phase at which `targets/*/target.yaml` matches anything. Covered by Verification 4, 5, 6, 7, 16, 17.
- Notes: Round trips: 0. Eight changed files, plan excluded, inside the ten-file cap.
  Verification 3, 4, 5, 6, 7, 16 and 17 all pass against the committed tree. Verification 7's four
  sections were split from the `--dry-run` output on their `===== <path> =====` headers and each
  diffed identically against its fixture; the two Phase 3 fixtures are unchanged.
  Settled at the gate, after the plan's old step 8 was put to the user: `oidc` enforces no
  repository policy on a consumer. The ruleset step is gone, the report claims nothing about
  governance, and Decision "Consumer repository settings", Verification 16 and the `README.md`
  section carry the reasoning. The tag-authority gap is real and stated; a check for a tag ruleset
  alone would report a repository closing it by restricted write access or a reviewed deployment
  environment as exposed, and an unsound line printed beside sound ones devalues all of them.
  Settled at the gate, second round: the profile no longer creates the Docker Hub repository.
  `targets/dockerhub/post-provision` is deleted and the three Decisions at the end of that table
  carry the reasoning. The repository it created, `<namespace>/<--project>`, was a name
  `docker-hub-publish.yml` never pushes to, which composes `<namespace>/<repository>-<directory>`
  from `meta`'s one step, so the creation was wrong as well as presumptuous. Phase 8 now enforces
  what it was reaching for, in the only place that can. `bin/provision`'s hook for calling a
  `post-provision` went with the script: with no profile declaring one it was committed
  unexercised, which "Nothing lands without its caller" forbids and which would have put
  seventeen untested lines in the script that handles the credential. The steps renumber to 1
  through 8.
  Settled in implementation, none of it fixed by the plan: the scaffold's substituted values are
  brace tokens (`{project}`, `{workflow-repository}`, `{workflow-path}`, `{workflow-sha}`,
  `{workflow-version}`) while `<directory>` stays angle-bracketed, which is what distinguishes
  what provisioning fills from what the maintainer does; `bin/provision`'s step 7 passes five
  `TARGET_*` environment variables and returns the hook's stdout into step 9's report, so a profile
  reports its destination without the core knowing it; `released_commit` now prints `<sha> <tag>`,
  the scaffold needing the tag for the `uses:` comment and the schema URL.
  Carried forward: `bin/provision` names `.github/docker-hub-publish.yml` twice — in
  the `--dry-run` fixture mapping and in the consumer pull request's body — so the core carries two
  Docker Hub literals. Verification 6 covers the templates and `maintain-trust.yml` rather than
  `bin/provision`, so nothing fails, and a second target degrades gracefully: its scaffold renders
  under the default branch of that `case` and no fixture is claimed. The clean fix is a fixture
  name derived from the scaffold path and a pull request body the profile supplies. For Phase 8:
  `curl --header @<(…)` was confirmed against a real request during this phase, before the deletion
  — the bearer token reaches the wire and never a command line. Also untested against live
  services: steps 7 and 8 ran against stubbed `aws` and `gh` alone, so the first real run is the
  first exercise of the contents API rerun path.

### Phase 5 — Trust maintenance
- Status: in progress
- Kind: feature
- Deliverable: a release of a target's workflow repository reaches every consumer's trust policy without intervention, and superseded commits leave it.
- Complexity: complex — writes the security boundary from CI, under the narrow role Phase 1 created.
- Agent: implement-complex
- Gate: PR
- Branch: feat/automated-oidc-provisioning-phase-5
- PR: —
- Scope: `maintain-trust.yml` steps 1 to 4, the released-SHA validation, the trusted-set computation with its fixtures, and the assertion that each stack's `WorkflowPath` still resolves at the pinned SHA. Covered by Verification 3, 4, 6.
- Notes: —

### Phase 6 — Expiry reporting
- Status: not started
- Kind: feature
- Deliverable: a consumer lagging within 7 days of its backstop is told so in its own repository, before a release is refused.
- Complexity: standard
- Agent: implement-standard
- Gate: PR
- Branch: feat/automated-oidc-provisioning-phase-6
- PR: —
- Scope: `maintain-trust.yml` step 5, the issue body, the App-not-installed skip, and the fixtures for 25 and 31 days. Covered by Verification 3, 4.
- Notes: —

### Phase 7 — Drift detection
- Status: not started
- Kind: feature
- Deliverable: a trust policy changed outside the pipeline is reported within a day, naming the role and both values.
- Complexity: standard
- Agent: implement-standard
- Gate: PR
- Branch: feat/automated-oidc-provisioning-phase-7
- PR: —
- Scope: `maintain-trust.yml` step 6, `iam:GetRole` added to the maintenance role in `aws/baseline.yaml`, and fixtures for a matching and a diverged policy. Covered by Verification 3, 4, 8.
- Notes: —

### Phase 8 — Push-time repository precondition
- Status: not started
- Kind: feature
- Deliverable: a release refuses to publish to a Docker Hub repository that does not already exist, so no push creates one.
- Complexity: complex — changes the one step of the trusted job that handles the credential, in the repository every consumer pins.
- Agent: implement-complex
- Gate: PR
- Branch: feat/automated-oidc-provisioning-phase-8
- PR: —
- Scope: the existence gate of §"What the publishing workflow refuses", inside `Read the Docker Hub PAT and log in` in `TomBorglum/workflows/.github/workflows/docker-hub-publish.yml`, and nothing else in that file. Opens its pull request in `TomBorglum/workflows`; its plan status commit goes to `TomBorglum/oidc`. Covered by Verification 18, 19.
- Notes: —

### Phase 9 — Documentation in workflows
- Status: not started
- Kind: docs
- Deliverable: a reader of `TomBorglum/workflows` learns what the workflow requires, why the trust conditions are shaped as they are, and where the objects are provisioned, with no superseded runbook left to follow.
- Complexity: standard
- Agent: implement-standard
- Gate: PR
- Branch: docs/automated-oidc-provisioning-phase-9
- PR: —
- Scope: Rewrite `docs/docker-hub-publish.md` §"The AWS objects" and §"Restricting who can create tags", and `README.md`'s pinning table. §"The AWS objects" states the precondition Phase 8 added: the repositories a release pushes to must already exist at Docker Hub, named `<namespace>/<repository>-<directory>`, and the release refuses rather than creating them. §"Restricting who can create tags" states what `sub` does and does not bound: it keeps other contexts in the same repository away from the role, and where a ruleset restricts tag creation it also keeps a writer away from release authority, which a private repository on a free plan cannot do. Opens its pull request in `TomBorglum/workflows`; its plan status commit goes to `TomBorglum/oidc`. Covered by Verification 9, 10, 11, 12.
- Notes: —

## Out of scope

- Any provider but AWS. The layout admits a sibling directory; nothing is built for one.
  `schema/target.json` is target-agnostic but not provider-agnostic: `path-template` enforces an
  SSM Parameter Store path, which an Azure Key Vault secret name does not match, and three
  `description` strings name `AWS_REGION` and `AWS_RELEASE_ROLE_ARN`. Splitting the
  provider-specific part into a schema `target.json` references waits for a second provider to
  validate the abstraction against. A second provider would be added to support both rather than
  to migrate off AWS, so the trust-maintenance loop stays single and the providers become a
  called-by-name boundary, as `targets/<name>/post-provision` is specified to be one level down.
- Any target but Docker Hub. The profile mechanism admits more; only `targets/dockerhub/` is built.
- A target needing native AWS permissions rather than a brokered credential, such as pushing to ECR.
  `aws/role.yaml` grants SSM reads and KMS decrypt, which is the shape of standing in for a provider
  that has no OIDC. A different grant is a different template.
- Replacing the AWS hop. Docker Hub supports no OIDC for personal accounts; if that changes, the
  provider directory and the per-repository role both become unnecessary.
- Changing `schema/docker-hub-publish.json`, or anything in
  `.github/workflows/docker-hub-publish.yml` beyond the existence gate of Phase 8.
- The provenance `mode=max` concern for private callers, which `docs/docker-hub-publish.md` already
  records.
- Migrating already-provisioned consumers. `bin/provision` is idempotent and converges an existing
  stack, so migration is running it against the member account; step 6 rewrites the consumer's role
  ARN variable with it. No separate path is built.
- Retiring the hand-provisioned provider, roles and SSM parameters left in the management account
  once consumers have moved. A separate plan, and it cannot start until the migration above has.
- Docker Hub's account-scoped personal access tokens. A personal-account token's scope is the
  account, so any role reading one can push anywhere in that namespace. A Docker Hub limitation, not
  an OIDC one; separate paths per project are available without being enforced.
- The number of approving reviews `TomBorglum/oidc` requires to merge. Repository access control,
  not a trust-policy concern.
- Configuring a consumer repository, beyond the secrets and variables the role requires, and
  reporting on its governance. Who holds write access, what review a merge takes and who may
  create a `v*` tag are the consumer owner's, and `oidc` is public enough to be run against
  repositories its operator does not own. `README.md` states the tag-authority property and the
  mechanisms that close it.
- Alerting outside AWS's always-free tier. CloudTrail trails, EventBridge delivery of API-call
  events and SNS beyond its free allowance are excluded by the free-forever constraint; the daily
  reconcile covers the one signal that matters without them.

## Open questions

None.
