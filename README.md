# AWS Claude Skill — Scripps Hackathon

A Claude Code slash command that gives Claude full context on the Scripps
Research 2026 Hackathon AWS account so it can help execute common workflows
without needing to re-explain the infrastructure each session.

## What it does

Invoking `/hackathon-aws` loads Claude with:

- All account, VPC, subnet, and security group IDs
- EICE SSH workflow (no key pair or bastion needed)
- EC2 launch commands with correct networking
- S3 bucket creation and data transfer patterns
- Amazon Open Data access (unsigned requests)
- Bedrock inference profile IDs and Python templates

## Installation

Copy the command file into your project's Claude commands directory:

```bash
cp .claude/commands/hackathon-aws.md <your-project>/.claude/commands/
```

Or install it globally for all projects on your machine:

```bash
cp .claude/commands/hackathon-aws.md ~/.claude/commands/
```

## Usage

In any Claude Code session:

```
/hackathon-aws Launch a t3.xlarge and run my analysis script on the SEA-AD dataset
```

```
/hackathon-aws What instance is still running and how do I SSH into it?
```

```
/hackathon-aws Create a bucket and upload my results from /data/output.png
```

Anything you type after `/hackathon-aws` becomes `$ARGUMENTS` and is appended
as the current task at the bottom of the skill — Claude reads the full
infrastructure context first, then addresses your specific request.

## Account details

- **Account:** `127696279288` (Scripps Research Hackathon)
- **Region:** `us-west-2`
- **SSO start URL:** `https://d-9267e96a16.awsapps.com/start`

See `aws-access-setup.md` in the hackathon event directory for CLI setup
instructions and a full networking walkthrough.
