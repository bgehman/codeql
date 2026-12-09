# codeql

## Security scanning

- CodeQL analyzes GitHub Actions workflows on pushes, pull requests, weekly,
  and when manually dispatched. Add the appropriate CodeQL languages and build
  steps when application code is introduced.
- TruffleHog scans the checked-out Git history for potential secrets on the same
  events. Findings are not verified against external services and may include
  false positives. A finding or scan error fails the job.
- Dependency review checks pull requests for vulnerable dependency changes.
  Enable the dependency graph in repository settings; private repositories also
  require the appropriate GitHub security license.

CodeQL requires code scanning to be available for the repository and advanced
setup to be enabled instead of default setup. Enable GitHub's native secret
scanning and push protection in repository security settings where available;
the workflow does not enable these features or create secret-scanning alerts.
Scheduled workflows run on the default branch. Review security alerts and
workflow results in the repository's Security and Actions tabs.