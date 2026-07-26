# Contributing

1. Create a branch from current `main`.
2. Keep each pull request limited to one operational intent.
3. Update the relevant architecture, security, or operations document with the code change.
4. Run the repository validation checks locally.
5. Complete every section of the PR template and obtain the required three approvals.
6. Never add secrets or production inventory. If a credential is exposed, revoke it in OpenBao first and notify SecOps.

Production deployment is executed only by AWX after the protected-main merge. Do not deploy from a laptop or CI runner.
