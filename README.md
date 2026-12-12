<h1 align="center">ManagedDatabase Operator</h1>

<p align="center">
  <strong>Order a database with <code>kubectl apply</code>. Never get two, even when the API behind it loses the response.</strong>
</p>

<p align="center">
  <a href="controller/go.mod"><img src="https://img.shields.io/badge/Go-1.26-00ADD8?logo=go&logoColor=white" alt="Go 1.26"></a>
  <a href="controller/go.mod"><img src="https://img.shields.io/badge/controller--runtime-0.25-326CE5?logo=kubernetes&logoColor=white" alt="controller-runtime 0.25"></a>
  <a href="controller/config/crd.yaml"><img src="https://img.shields.io/badge/CRD-demo.example.com%2Fv1alpha1-5B6B7F" alt="CRD demo.example.com/v1alpha1"></a>
  <a href="#quick-start"><img src="https://img.shields.io/badge/runs%20on-kind-2E7D6B?logo=docker&logoColor=white" alt="Runs on kind"></a>
</p>

<p align="center">
  <a href="#see-it-work">See it work</a> ·
  <a href="#the-problem">The problem</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#the-manageddatabase-resource">Resource</a> ·
  <a href="#try-to-break-it">Try to break it</a> ·
  <a href="#design-decisions">Decisions</a> ·
  <a href="#limitations">Limitations</a>
</p>

This is a Kubernetes operator written in Go. You describe the database you want in a short YAML file. The operator orders
it from an external provisioning API, reports progress and the connection address in the resource's `status`, and deletes
the database when you delete the resource.

The difficult part is the API. It rejects calls at random, sometimes creates a database and then loses the response, and
can't look a database up by name. The operator is built around one rule: **one resource must never turn into two
databases**, even if the controller is killed halfway through a create.

> [!NOTE]
> This is a take-home exercise, not a production operator. The provisioning API in [`provisioner/`](provisioner) is a
> fake that came with the task: it keeps records in memory and starts no real databases. The original brief is in the
> [first version of this README](https://github.com/RodionShapoval5758/k8s-db-operator/blob/b0640645101b31ddba2109b457210fdda006d412/README.md).

## See it work

```yaml
apiVersion: demo.example.com/v1alpha1
kind: ManagedDatabase
metadata:
  name: orders
spec:
  engine: postgres
  sizeGB: 20
```

```console
$ kubectl apply -f controller/config/sample.yaml
manageddatabase.demo.example.com/orders created

$ kubectl get manageddatabase
NAME     ENGINE     SIZE   STATE          AGE
orders   postgres   20     Provisioning   10s

$ kubectl get manageddatabase
NAME     ENGINE     SIZE   STATE   AGE
orders   postgres   20     Ready   51s

$ kubectl get manageddatabase orders -o jsonpath='{.status.endpoint}'
db-364a259d.db.internal:5432
```

`kubectl delete manageddatabase orders` then removes the resource and the external database together.

## The problem

A simple controller would call the API, and call it again if something went wrong. With this API, that creates
duplicates nobody knows about.

| What the API does | What a simple retry would cause | What this operator does |
|---|---|---|
| Creates the database, then loses the response (~15% of creates) | A second database. The first one is never tracked | Treats the outcome as unknown, stops, and reports `Orphaned` |
| Has no idempotency: the same `POST` twice makes two databases | A duplicate after every badly timed restart | Records `Creating` in the resource **before** the `POST`, so a restarted controller knows not to repeat it |
| Can't find a database by name, only by id | No way to check whether the first attempt worked | Saves the id in `status` as soon as it arrives |
| Rejects any call with `503` before processing it (~10%) | Nothing bad: retrying is safe here | Tries again automatically |
| Takes 20–60 seconds, and sometimes fails (~5%) | A resource that looks ready too early | Checks every 10 seconds, then reports `Ready` or `Failed` |

## How it works

```mermaid
flowchart LR
    user(["You, with kubectl"])
    subgraph cluster["Kubernetes cluster (kind)"]
        api["API server<br/>stores ManagedDatabase"]
    end
    subgraph machine["Your machine"]
        ctl["Controller<br/>go run ./cmd"]
        prov["Provisioning API<br/>Docker container, unreliable"]
    end
    user -->|"apply, get, delete"| api
    api -->|"change events"| ctl
    ctl -->|"finalizer and status"| api
    ctl -->|"POST, GET, DELETE"| prov
```

The controller keeps no state of its own. Everything it needs after a restart is in the resource, which is what makes
crash recovery possible.

### Creating without duplicates

The claim is written first and the request is sent second. Only two answers are clear enough to act on: `201`, which
carries the id, and `503`, which the API promises to send before doing any work.

```mermaid
sequenceDiagram
    participant K as Kubernetes API
    participant C as Controller
    participant P as Provisioning API
    C->>K: add finalizer
    C->>K: state = Creating
    Note over K,C: The claim is saved before anything is created
    C->>P: POST /databases
    alt 201 Created
        P-->>C: id
        C->>K: save databaseID, state = Provisioning
    else 503, nothing was created
        P-->>C: unavailable
        C->>K: state = Pending, retry with backoff
    else any other error or a timeout
        C->>K: state = Orphaned, never POST again
    else controller dies before saving the answer
        Note over K,C: After a restart it finds Creating<br/>and sets Orphaned, without a POST
    end
```

Kubernetes helps here too. Every write carries the version of the resource it was based on, so a controller working from
an outdated copy gets a conflict before it reaches the `POST`.

### Life of a resource

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Creating: claim saved
    Creating --> Pending: 503
    Creating --> Provisioning: 201, id saved
    Creating --> Orphaned: outcome unknown
    Provisioning --> Ready: READY
    Provisioning --> Failed: FAILED
    Provisioning --> Orphaned: 404, id unknown
```

| State | Meaning | What you do |
|---|---|---|
| `Pending` or empty | Nothing has been created yet | Wait |
| `Creating` | A create request may be in flight | Wait |
| `Provisioning` | The database exists and is being set up | Wait |
| `Ready` | Finished. `status.endpoint` holds the address | Connect |
| `Failed` | The API could not provision the database | Delete the resource and create it again |
| `Orphaned` | The operator can't tell whether a database exists, or the API no longer knows its id | Read `status.message`, look for a leftover database, then delete the resource and create it again |

A resource can be deleted in any state. The [full state machine](controller/docs/reconcile-state-machine.md) also covers
deletion.

### Deleting

A [finalizer](https://kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/) keeps the resource in
Kubernetes until the external database is gone. If the API keeps refusing, the controller tries again every 10 seconds.
After 5 minutes it gives up, writes the id of the leaked database to its log and lets the resource go, so a broken API
can't block deletion forever.

## Quick start

You need [Go](https://go.dev/dl/) 1.26+, Docker, [kind](https://kind.sigs.k8s.io/), `kubectl` and `make`.

**1. Start the cluster and the fake API, then run the controller.**

```sh
git clone https://github.com/RodionShapoval5758/k8s-db-operator.git
cd k8s-db-operator

make up               # kind cluster "take-home" + provisioning API on :8080
make check            # both should say "ok"
make controller-run   # installs the CRD and runs the controller in this terminal
```

**2. In a second terminal, order a database.**

```sh
make sample-create    # apply controller/config/sample.yaml
make sample-check     # repeat until STATE is Ready, usually within a minute
make debug            # what the API really holds
make sample-delete    # delete the resource and its database
```

**3. Clean up.** Stop the controller with <kbd>Ctrl</kbd>+<kbd>C</kbd>, then run `make down`.

> [!TIP]
> **Got `Orphaned` on the first try?** Nothing is broken. The fake API loses about one create response in seven, and you
> hit one. Run `make sample-delete` and `make sample-create` again. For a calm API with no failures:
>
> ```sh
> docker rm -f provisioner
> docker run -d --name provisioner -p 8080:8080 provisioner:latest \
>   -unavailable-rate=0 -lost-response-rate=0 -provision-fail-rate=0
> ```

If port 8080 is taken, add the same `PORT` to each command that uses it: `make up PORT=18080`,
`make controller-run PORT=18080`, `make debug PORT=18080`.

## The ManagedDatabase resource

`ManagedDatabase` is namespaced and belongs to `demo.example.com/v1alpha1`. The schema is in
[`crd.yaml`](controller/config/crd.yaml).

**`spec`: what you ask for**

| Field | Type | Required | Rules |
|---|---|---|---|
| `engine` | string | yes | At least one character. Passed to the API as is |
| `sizeGB` | integer | yes | 1 or more |

Both fields are read once, when the database is created. [Later edits have no effect](#limitations).

**`status`: what the operator reports**

| Field | Type | Meaning |
|---|---|---|
| `state` | string | One of the [states above](#life-of-a-resource) |
| `databaseID` | string | Id in the provisioning API, for example `db-364a259d` |
| `endpoint` | string | `host:port`, set only when the state is `Ready` |
| `message` | string | Why the resource is `Orphaned` |

`kubectl get` shows engine, size, state and age. Use `kubectl describe manageddatabase <name>` for the endpoint and the
message.

## Try to break it

Start each experiment without the sample resource: run `make sample-delete` while the controller is running. Keep the
controller running for the first two.

**Lose every create response.** The state becomes `Orphaned`, and `make debug` shows one database, not a growing pile:

```sh
docker rm -f provisioner
docker run -d --name provisioner -p 8080:8080 provisioner:latest -lost-response-rate=1
make sample-create
```

**Order 30 databases from the unreliable API,** then look for names that appear twice. The last command should print
nothing. It needs [`jq`](https://jqlang.org/):

```sh
make reset
for i in $(seq 1 30); do
  sed "s/name: orders/name: orders-$i/" controller/config/sample.yaml | kubectl apply -f -
done
curl -s localhost:8080/_debug/databases | jq -r '.databases[].name' | sort | uniq -d
```

One such run ended with 20 `Ready`, 8 `Orphaned` and 2 `Failed`: 30 resources, 30 databases, no duplicates.

**Crash in the middle of a create.** The real window lasts milliseconds, so recreate what a crash leaves behind. Stop
the controller, then run:

```sh
make sample-create
kubectl patch manageddatabase orders --subresource=status --type=merge -p '{"status":{"state":"Creating"}}'
make controller-run
```

The controller finds the unfinished claim and marks the resource `Orphaned` without calling the API.

To clean up, run `kubectl delete manageddatabase --all` while the controller is running. `make reset` empties the API and
returns it to the default failure rates.

## Tech stack

| Technology | Why it is here |
|---|---|
| **Go** | The language of the Kubernetes ecosystem, and what the task asked for |
| **[controller-runtime](https://github.com/kubernetes-sigs/controller-runtime)** | Watches, caching, the work queue and retries with backoff, so the repository holds mostly decision logic |
| **CustomResourceDefinition** | Makes `ManagedDatabase` a normal Kubernetes object with validation and `kubectl` columns |
| **`net/http`** | The API has three calls, so a [small client](controller/internal/provisioner/client.go) is enough. Its main job is to sort errors into "safe to retry" and "unknown" |
| **testify** and controller-runtime's **fake client** | Test the decisions without a cluster |
| **kind** and **Docker** | A disposable local cluster and the fake API, both started by `make up` |

## Project layout

```text
.
├── controller/                   the operator
│   ├── api/v1alpha1/             Go types for ManagedDatabase
│   ├── cmd/main.go               entry point
│   ├── config/                   CRD and a sample resource
│   ├── internal/controller/      reconcile logic and its tests
│   ├── internal/provisioner/     HTTP client for the provisioning API
│   └── docs/                     state machine, CRD gaps, ADR
├── provisioner/                  the fake API that came with the task
├── DECISIONS.md                  answers to the task's design questions
└── Makefile                      every command used above
```

To understand the operator, start with
[`manageddatabase.go`](controller/internal/controller/manageddatabase.go). It is about 200 lines and holds all the
decisions.

## Development

```sh
cd controller
go test ./...
go vet ./...
```

The unit tests need no cluster. They cover the decisions that matter most:

- the finalizer is saved before anything is created;
- an unclear create response is never retried;
- a restart during `Creating` never sends a second `POST`;
- an `Orphaned` resource is never created again;
- deletion gives up after the deadline.

The controller has one setting of its own, `-provisioner-url` (default `http://localhost:8080`). The 10-second check, the
5-minute deletion deadline and the limit of 5 resources processed at once are constants in the code.

<details>
<summary><strong>All <code>make</code> targets</strong></summary>

| Target | What it does |
|---|---|
| `make up` | Creates the kind cluster and starts the provisioning API |
| `make check` | Tells you whether both are running |
| `make controller-run` | Installs the CRD and runs the controller |
| `make crd-install` | Installs only the CRD |
| `make sample-create` | Applies the sample resource |
| `make sample-check` | Shows the sample resource |
| `make sample-delete` | Deletes the sample resource and waits for it to go |
| `make debug` | Prints every database the API holds |
| `make logs` | Follows the API's log |
| `make reset` | Restarts the API with an empty store |
| `make provisioner-local` | Runs the API from source, without Docker |
| `make down` | Deletes the cluster and the API container |

</details>

The fake API's endpoints and failure settings are described in [`provisioner/README.md`](provisioner/README.md).

## Design decisions

- **Stop rather than guess.** When a create has an unknown outcome, the operator asks for a human. The price is that some
  databases that were created successfully end up `Orphaned`. A duplicate would be worse, because nobody would know
  about it.
- **Give up on deletion after 5 minutes.** About 30 attempts are enough to get through random failures. If all of them
  fail, the API is down, and blocking the resource forever wouldn't fix that.
- **Keep the controller's memory in `status`.** There is no extra database or local file to lose.
- **Write the scaffold by hand.** kubebuilder would generate about 30 files, mostly for things this project doesn't do.
  [ADR 0001](controller/docs/adr/0001-manual-scaffolding-over-kubebuilder.md) has the full reasoning and the trade-offs.

The best fix belongs in the API itself: an idempotency key on `POST /databases` would make retries safe and remove the
need for `Orphaned`. [`DECISIONS.md`](DECISIONS.md) argues for it and answers the task's other questions.

## Limitations

- **`Orphaned` needs a person.** The operator has no id, so it can't delete the database that may exist. Deleting the
  resource leaves that database in the API, where only `make debug` can show it.
- **Edits to `spec` are ignored.** The API can't resize. `kubectl get` shows the new `SIZE` next to `Ready`, although the
  real database hasn't changed.
- **`Ready` is final.** The operator stops checking at that point, so it won't notice if the database disappears later.
- **A leaked database is only logged.** When deletion gives up, the id goes to the controller's log and nowhere else.
- **It runs only on your machine.** There is no controller image, Deployment, RBAC or leader election. Run one copy.
- **No Events, conditions or metrics.** `status.message` holds only the latest reason.

Missing schema features, such as field descriptions and immutable fields, are listed in
[CRD known gaps](controller/docs/crd-gaps.md).
