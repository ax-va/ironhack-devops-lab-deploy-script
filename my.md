### Part 0

Terminal A

```console
$ ./setup.sh
Ready in /home/dev-delorian/deploy-lab
  incoming/   the built releases waiting to be deployed: v1.0.0 v1.1.0 v1.2.0 v1.3.0 v1.4.0 v1.5.0 
  releases/   where deployed releases live (empty)
  app-ctl.sh  start/stop/restart/status of the app that runs from the 'current' symlink
Your task: write deploy.sh in this repository. See README.md.
```

```console
$ ls -l ~/deploy-lab
ls -l ~/deploy-lab/incoming
ls -l ~/deploy-lab/incoming/v1.2.0
total 12
-rwxrwxr-x 1 dev-delorian dev-delorian  787 Dec  4 08:33 app-ctl.sh
drwxrwxr-x 8 dev-delorian dev-delorian 4096 Dec  4 08:33 incoming
drwxrwxr-x 2 dev-delorian dev-delorian 4096 Dec  4 08:33 releases
total 24
drwxrwxr-x 2 dev-delorian dev-delorian 4096 Dec  4 08:33 v1.0.0
drwxrwxr-x 2 dev-delorian dev-delorian 4096 Dec  4 08:33 v1.1.0
drwxrwxr-x 2 dev-delorian dev-delorian 4096 Dec  4 08:33 v1.2.0
drwxrwxr-x 2 dev-delorian dev-delorian 4096 Dec  4 08:33 v1.3.0
drwxrwxr-x 2 dev-delorian dev-delorian 4096 Dec  4 08:33 v1.4.0
drwxrwxr-x 2 dev-delorian dev-delorian 4096 Dec  4 08:33 v1.5.0
total 8
-rw-rw-r-- 1 dev-delorian dev-delorian   0 Dec  4 08:33 UNHEALTHY
-rw-rw-r-- 1 dev-delorian dev-delorian   6 Dec  4 08:33 VERSION
-rw-rw-r-- 1 dev-delorian dev-delorian 824 Dec  4 08:33 app.py
```

### Part 1: Recon

Terminal B

```console
$ cd ~/deploy-lab
$ cp -r incoming/v1.0.0 releases/v1.0.0
```

#### Symlink-based Deployment (Good Practice)

`app-ctl.sh` uses a symbolic link `current` for a version.

Create the symbolic link for `v1.0.0`

```console
$ ln -s ~/deploy-lab/releases/v1.0.0 current
```

Restart the app

```
$ ./app-ctl.sh restart
```

Health Check

```console
$ curl http://127.0.0.1:8090/healthz
{"status":"ok","version":"1.0.0"}
```

#### Inspect the release

```console
 ls -l ~/deploy-lab
total 16
-rwxrwxr-x 1 dev-delorian dev-delorian  787 Dec  4 08:33 app-ctl.sh
-rw-rw-r-- 1 dev-delorian dev-delorian    0 Dec  4 08:42 app.log
-rw-rw-r-- 1 dev-delorian dev-delorian    5 Dec  4 08:42 app.pid
lrwxrwxrwx 1 dev-delorian dev-delorian   45 Dec  4 08:41 current -> /home/dev-delorian/deploy-lab/releases/v1.0.0
drwxrwxr-x 8 dev-delorian dev-delorian 4096 Dec  4 08:33 incoming
drwxrwxr-x 3 dev-delorian dev-delorian 4096 Dec  4 08:40 releases
```

```console
$ ls -l releases/v1.0.0
total 8
-rw-rw-r-- 1 dev-delorian dev-delorian   6 Dec  4 08:40 VERSION
-rw-rw-r-- 1 dev-delorian dev-delorian 824 Dec  4 08:40 app.py
```

```console
$ cat releases/v1.0.0/VERSION
1.0.0
```

```console
$ cat releases/v1.0.0/app.py
import http.server, os, socketserver, sys
here = os.path.dirname(os.path.abspath(__file__))
version = open(os.path.join(here, "VERSION")).read().strip()
healthy = os.path.exists(os.path.join(here, "UNHEALTHY")) is False
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/healthz":
            code = 200 if healthy else 500
            body = ('{"status":"%s","version":"%s"}' % ("ok" if healthy else "error", version)).encode()
        else:
            code = 200; body = b"Clippy " + version.encode()
        self.send_response(code); self.send_header("Content-Length", str(len(body))); self.end_headers(); self.wfile.write(body)
    def log_message(self, *a): pass
socketserver.TCPServer.allow_reuse_address = True
http.server.HTTPServer(("127.0.0.1", 8090), H).serve_forever(
```

- The application reads its version from the `VERSION` file located in the release directory. 
- The version is loaded at application startup and returned in the `/healthz` response.

#### Deploy broken release v1.2.0

Terminal B

```console
$ cp -r incoming/v1.2.0 releases/
ln -sfn ~/deploy-lab/releases/v1.2.0 current
./app-ctl.sh restart
curl -i http://127.0.0.1:8090/healthz
HTTP/1.0 500 Internal Server Error
Server: BaseHTTP/0.6 Python/3.14.4
Date: Fri, 04 Dec 2026 13:36:38 GMT
Content-Length: 36

{"status":"error","version":"1.2.0"}
```

#### Manual Rollback

Terminal B

```console
$ ln -sfn ~/deploy-lab/releases/v1.0.0 current
./app-ctl.sh restart
curl -i http://127.0.0.1:8090/healthz
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.14.4
Date: Fri, 04 Dec 2026 13:42:41 GMT
Content-Length: 33

{"status":"ok","version":"1.0.0"}
```

### Part 2: Build `deploy.sh`

#### Remember which version is live now

Terminal B

```console
$ readlink ~/deploy-lab/current
/home/dev-delorian/deploy-lab/releases/v1.0.0
```

Extract the last component of path (basename)

```console
$ basename "$(readlink ~/deploy-lab/current)"
v1.0.0
```

Open and change `deploy.sh` in VS Code.

#### Block 2

Change to and save

```
previous=""

if [ -L "$DEPLOY_HOME/current" ]; then
    previous="$(basename "$(readlink "$DEPLOY_HOME/current")")"
fi

log "deploy $VERSION (previous: ${previous:-none})"

if [ "$previous" = "$VERSION" ] && [ -d "$DEST" ] && healthy; then
    log "$VERSION is already deployed and healthy"
    exit 0
fi
```

Terminal A

Syntax Check (`-n` = noexec)
```console
$ bash -n deploy.sh
```

Execute the Bash script
```console
$ ./deploy.sh v1.0.0
15:47:45 deploy v1.0.0 (previous: v1.0.0)
15:47:45 v1.0.0 is already deployed and healthy
```

Exit Code of the last executed command
```console
echo "exit code: $?"
exit code: 0
```

Better
```console
$ bash -n deploy.sh && ./deploy.sh v1.0.0
echo "exit code: $?"
15:51:02 deploy v1.0.0 (previous: v1.0.0)
15:51:02 v1.0.0 is already deployed and healthy
exit code: 0
```

#### Block 3: Atomic Release Preparation

Add and save

```
if [ ! -d "$DEST" ]; then
    log "copying $VERSION"
    cp -r "$SRC" "$TMP"
    mv -T "$TMP" "$DEST"
fi
```

- Recursively copy: `cp -r`
- Rename (move with `--no-target-directory`): `mv -T`

```console
$ bash -n deploy.sh && ./deploy.sh v1.1.0
echo "exit code: $?"
ls -la ~/deploy-lab/releases/
16:27:43 deploy v1.1.0 (previous: v1.0.0)
16:27:43 copying v1.1.0
exit code: 0
total 20
drwxrwxr-x 5 dev-delorian dev-delorian 4096 Dec  4 16:27 .
drwxrwxr-x 4 dev-delorian dev-delorian 4096 Dec  4 15:47 ..
drwxrwxr-x 2 dev-delorian dev-delorian 4096 Dec  4 08:40 v1.0.0
drwxrwxr-x 2 dev-delorian dev-delorian 4096 Dec  4 16:27 v1.1.0
drwxrwxr-x 2 dev-delorian dev-delorian 4096 Dec  4 14:36 v1.2.0
```

#### Block 4: Atomic Symlink Switch

Add

```
log "switching current -> $VERSION"
switch_to "$VERSION"
```

```
bash -n deploy.sh && ./deploy.sh v1.1.0
echo "exit code: $?"
readlink ~/deploy-lab/current
curl -i http://127.0.0.1:8090/healthz
```

```console
$ bash -n deploy.sh && ./deploy.sh v1.1.0
echo "exit code: $?"
readlink ~/deploy-lab/current
curl -i http://127.0.0.1:8090/healthz
16:35:59 deploy v1.1.0 (previous: v1.0.0)
16:36:00 switching current -> v1.1.0
exit code: 0
/home/dev-delorian/deploy-lab/releases/v1.1.0
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.14.4
Date: Fri, 04 Dec 2026 15:36:01 GMT
Content-Length: 33

{"status":"ok","version":"1.1.0"}
```

#### Block 5: Health Check & Automatic Rollback

Add

```
if healthy; then
    log "health check passed"
else
    log "health check FAILED — rolling back"

    if [ -n "$previous" ]; then
        switch_to "$previous"

        if healthy; then
            log "rollback to $previous successful"
        else
            log "rollback health check FAILED"
        fi
    else
        log "no previous release available for rollback"
    fi

    exit 1
fi
```

- Non-zero string lenght: `[ -n "$previous" ]`

```console
$ bash -n deploy.sh && ./deploy.sh v1.2.0
echo "exit code: $?"
readlink ~/deploy-lab/current
curl -i http://127.0.0.1:8090/healthz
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

#### Block 6: Release Retention & Cleanup

```
for old in $(ls -1t "$DEPLOY_HOME/releases" | tail -n +$((KEEP + 1))); do
    if [ "$old" != "$VERSION" ]; then
        log "removing old release $old"
        rm -rf "$DEPLOY_HOME/releases/$old"
    fi
done

log "deploy of $VERSION finished"
```

- `ls -1` means one name per line
- `tail -n +4` means "from 4 inclusive to the last"

```console
$ ls -1t ~/deploy-lab/releases/
v1.1.0
v1.2.0
v1.0.0
```

```console
$ ls -1t ~/deploy-lab/releases/ | tail -n +4
```

```console
$ bash -n deploy.sh && ./deploy.sh v1.3.0n deploy.sh && ./deploy.sh v1.3.0
echo "exit code: $?"
ls -la ~/deploy-lab/releases/
readlink ~/deploy-lab/current
curl -i http://127.0.0.1:8090/healthz
17:01:49 deploy v1.3.0 (previous: v1.1.0)
17:01:49 copying v1.3.0
17:01:49 switching current -> v1.3.0
17:01:50 health check passed
17:01:50 removing old release v1.0.0
17:01:50 deploy of v1.3.0 finished
exit code: 0
total 20
drwxrwxr-x 5 dev-delorian dev-delorian 4096 Dec  4 17:01 .
drwxrwxr-x 4 dev-delorian dev-delorian 4096 Dec  4 17:01 ..
drwxrwxr-x 2 dev-delorian dev-delorian 4096 Dec  4 16:27 v1.1.0
drwxrwxr-x 2 dev-delorian dev-delorian 4096 Dec  4 14:36 v1.2.0
drwxrwxr-x 2 dev-delorian dev-delorian 4096 Dec  4 17:01 v1.3.0
/home/dev-delorian/deploy-lab/releases/v1.3.0
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.14.4
Date: Fri, 04 Dec 2026 16:01:50 GMT
Content-Length: 33

{"status":"ok","version":"1.3.0"}
```

### Part 3: Break it on purpose

#### Block 5

Change to and save

```
if [ ! -d "$DEST" ]; then
    log "copying $VERSION"
    cp -r "$SRC" "$TMP"
    sleep 30
    mv -T "$TMP" "$DEST"
fi
```

Press Ctrl+C after "copying ..." -> trap cleanup EXIT``

```console
echo "exit code: $?"
ls -la ~/deploy-lab/releases/
readlink ~/deploy-lab/current
curl -i http://127.0.0.1:8090/healthz
```

Delete `sleep ...`

- `trap <function> <EVENT>` is like `finally` for the whole Bash script in `try ... finally` in Python

### Part 3: Remaining Tests

#### Invalid Version

Terminal A

```console
$ ./deploy.sh v9.9.9
echo "exit code: $?"
17:39:11 ERROR: version v9.9.9 not found in incoming/
exit code: 2
```

#### Missing Argument

```console
$ ./deploy.sh
echo "exit code: $?"
usage: ./deploy.sh <version>   for example: ./deploy.sh v1.2.0
exit code: 2
```

#### Repeated Deployment (Idempotency)

```console
$ ./deploy.sh v1.3.0
echo "exit code: $?"

./deploy.sh v1.3.0
echo "exit code: $?"
17:41:04 deploy v1.3.0 (previous: v1.3.0)
17:41:04 v1.3.0 is already deployed and healthy
exit code: 0
17:41:04 deploy v1.3.0 (previous: v1.3.0)
17:41:04 v1.3.0 is already deployed and healthy
exit code: 0
```

#### Final State

```console
$ readlink ~/deploy-lab/current
curl -i http://127.0.0.1:8090/healthz
/home/dev-delorian/deploy-lab/releases/v1.3.0
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.14.4
Date: Fri, 04 Dec 2026 16:42:05 GMT
Content-Length: 33

{"status":"ok","version":"1.3.0"}
```

### Part 4: Prove it

```console
$ bash -n deploy.sh && ./verify.sh
echo "exit code: $?"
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
exit code: 0
```

### Teardown

```console
$ ./teardown.sh
echo "exit code: $?"
Lab environment removed.
exit code: 0
$ ./verify-teardown.sh
PASS  /home/dev-delorian/deploy-lab is gone
PASS  the app is stopped (nothing listens on 8090)
PASS  no 'python3 app.py' process is left

TEARDOWN VERIFIED (3/3
```




