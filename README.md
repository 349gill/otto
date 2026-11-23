# Otto Documentation

Otto is an application security tool that inspects repositories for code vulnerabilities, suggests fixes, and audits network ports and API specifications.

## CLI Setup

### Installation

Clone the repo and install the CLI:

```bash
git clone https://github.com/349gill/otto && cd otto/cli
npm install && npm link
```

### Running Scans

Scan the repository in your current directory:

```bash
otto scan
```

Scan a specific git repository (`-b` selects the branch):

```bash
otto scan https://github.com/org/repo -b main
```

Output raw JSON results for scripting:

```bash
otto scan --json
```

## GitHub Integration & Rich PR Annotation

To scan pull requests automatically and receive review comments with findings and fixes, first install the GitHub App: https://github.com/apps/otto-security

### Setup

Use the CLI to generate the workflow file (`-e` sets the environment name):

```bash
otto setup -e production
```

This writes `.github/workflows/production.yml`. Commit and push this file to your repository.

When a new pull request is opened, Otto triggers a scan and posts review comments with detected vulnerabilities and suggested fixes directly on the pull request.
