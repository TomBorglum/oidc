# oidc

Provisioning and maintenance of the cloud trust a repository's release workflow needs: the
GitHub OIDC provider, a role per repository that trusts one SHA-pinned reusable workflow,
and the reconciliation that keeps that trust following the workflow's releases.

Two layers. The core knows about GitHub OIDC, AWS and SHA-pinned reusable workflows, and
nothing else. A target profile supplies what is specific to one publishing destination, so
a second destination is a profile rather than a rewrite. AWS is one directory; Google Cloud
workload identity federation, Azure federated credentials and HashiCorp Vault would be
siblings.

Nothing here is a reusable workflow, so no caller pins this repository.

## The account baseline

`aws/baseline.yaml` holds what every per-repository stack depends on. Deploy it once per
AWS account, from a clone:

```sh
aws cloudformation deploy \
  --template-file aws/baseline.yaml \
  --stack-name oidc-baseline \
  --capabilities CAPABILITY_NAMED_IAM
```

Deploying it needs credentials that may create an OIDC provider and named IAM roles. They
are the operator's own, assumed through an IAM Identity Center permission set and
short-lived. No role a workflow can assume carries them, and no access key is issued. An
AWS account federates with one provider per issuer, so an account already trusting
`token.actions.githubusercontent.com` imports the existing provider into the stack instead
of deploying over it.

| Object | What it is for |
| --- | --- |
| The `token.actions.githubusercontent.com` provider | Every role in the account that a GitHub workflow assumes federates with it, including roles no stack here owns. It survives deletion of this stack. |
| `oidc-cloudformation-service` | Each `gha-<repo>-release` stack is created with this role attached and runs every later update as it. It may rewrite the trust policy of a `gha-*-release` role and read the role back, which is all that trust maintenance needs. |
| `oidc-trust-maintenance` | What `maintain-trust.yml` assumes from `main` of this repository to reconcile those stacks. It may update a `gha-*-release` stack's trusted set, and read stacks and roles to decide what that set is. |

The service role is the account's security boundary for release trust. CloudFormation
neither attaches a service role to an existing stack nor detaches one, so the permissions
above are what any future version of a per-repository template can do, whoever triggers the
update. Widening them widens every consumer role with them.

## What the trust policy does not bound

The trust policy bounds which workflow may assume a consumer's role, from which repository, and
at which ref pattern. It does not bound who in that repository may produce such a ref. The role
is granted to the repository rather than to a person, so whoever can create a `v*` tag chooses
the commit that is built and pushed.

Closing that is the consumer owner's, and several mechanisms do it:

| Mechanism | Effect |
| --- | --- |
| A tag ruleset carrying the `creation` rule on `refs/tags/v*`, bypassed by the release App | Only the release automation creates a version tag, so a tag points at a commit that reached the default branch |
| Restricting who holds write access | A repository with one maintainer has no gap to close |
| A deployment environment with required reviewers on the release job | The release waits for approval after the tag exists |
| An organisation-level ruleset | The first mechanism, administered outside the repository |

`bin/provision` applies none of them and reports on none of them. A check for the ruleset alone
would report a repository closing the gap by another mechanism as exposed. Rulesets also need
GitHub Pro on a private repository.

## Repository configuration

| Secret | Read by |
| --- | --- |
| `AUTOMATION_APP_CLIENT_ID` | `release-please.yml`, `update-pixi-dependencies.yml`, `update-direnv-dependencies.yml` |
| `AUTOMATION_APP_PRIVATE_KEY` | `release-please.yml`, `update-pixi-dependencies.yml`, `update-direnv-dependencies.yml` |
| `SONAR_TOKEN` | `sonarcloud.yml` |

The `oidc-bot` GitHub App (App ID `6342757`) has to be installed on this repository:
releases are cut as it, and the `version-tags` ruleset names it as its only bypass actor,
so no release tag is created without it. It is a dedicated App rather than the one
`TomBorglum/workflows` uses. That repository's releases define what consumers trust, and
write access to `main` here repoints any consumer's trust policy, so one key authorised on
both would reach both halves of the boundary at once. `TomBorglum/workflows`' README states
where an App's Client ID is read.

`main-protection` requires `Tests pass` and `SonarCloud Code Analysis` and permits no
bypass actor. That is what makes `oidc-trust-maintenance` safe to pin to `refs/heads/main`
rather than to a commit.
