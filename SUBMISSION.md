# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `deploy.sh`: your deployment script, committed to the repo

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Walk through your script step by step. Which part guarantees the site never serves a half-copied release, and why does swapping a symlink do that?

**Your answer:**

Blocks 3 and 4 guarantee that the site never serves a half-copied release. 

Block 3 copies the new release into a temporary directory and renames it only after copying is complete. 

Block 4 atomically replaces the current symlink using `mv -T`.

Swapping a symlink is an atomic operation in this case because both symlinks are located on the same filesystem. 

The `current` symlink therefore points either to the old release or to the fully prepared new release, with no intermediate state.

### Q2. Paste what your script printed when it deployed the broken version v1.2.0. How did it detect the problem and what exactly did it do to recover?

**Your answer:**

```console
16:44:52 deploy v1.2.0 (previous: v1.1.0)
16:44:52 switching current -> v1.2.0
16:45:03 health check FAILED — rolling back
16:45:05 rollback to v1.1.0 successful
exit code: 1
/home/dev-delorian/deploy-lab/releases/v1.1.0
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.14.4
Date: Fri, 04 Dec 2026 15:45:05 GMT
Content-Length: 33

{"status":"ok","version":"1.1.0"}
```

The script detected the problem when all ten health check attempts failed with HTTP 500. 

It restored the `current` symlink to v1.1.0, restarted the application, 
confirmed its health with HTTP 200 OK, and exited with code 1.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

```
== The script ==
PASS  deploy.sh exists and is executable
PASS  valid bash syntax
PASS  uses strict mode (set -euo pipefail)
PASS  uses a trap for cleanup
PASS  has a usage message
== Bad input ==
PASS  no arguments: usage and exit code 2
PASS  unknown version: exit code 2, nothing deployed
== First deploys ==
PASS  v1.0.0 deploys (exit 0)
PASS  current points at releases/v1.0.0
PASS  the app answers with version 1.0.0
PASS  v1.1.0 deploys (exit 0) and is live
== The broken release ==
PASS  v1.2.0 is unhealthy: the script exits non-zero
PASS  ...and rolled back: current is still v1.1.0
PASS  ...and the site is up and serving 1.1.0
PASS  ...and the output says what happened (rollback)
== Repeat, prune, log ==
PASS  deploying the current version again is harmless (exit 0)
PASS  v1.5.0 is live after three more deploys
PASS  at most 3 release directories are kept
PASS  no temp or half-copied directories are left behind
PASS  the current release was never pruned
PASS  deploy.log has timestamped lines for every step

ALL CHECKS PASSED (21/21)
```

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

```console
$ ./verify-teardown.sh
PASS  /home/dev-delorian/deploy-lab is gone
PASS  the app is stopped (nothing listens on 8090)
PASS  no 'python3 app.py' process is left

TEARDOWN VERIFIED (3/3
```
