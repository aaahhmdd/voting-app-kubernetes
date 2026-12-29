# Voting App on Kubernetes

Kubernetes manifests for the Docker example voting app: five deployments and four services running in one namespace. I built this as a hands-on challenge on [KodeKloud](https://kodekloud.com).

Users vote on one web page and see the live results on another. Votes go through a Redis queue and are saved in Postgres by a background worker.

## Architecture

```mermaid
flowchart LR
    voter([Voting user])
    viewer([Results user])

    subgraph ns["namespace: vote"]
        voteSvc["vote service<br/>NodePort 31000"]
        voteDep["vote deployment"]
        redisSvc["redis service<br/>ClusterIP 6379"]
        redisDep["redis deployment"]
        workerDep["worker deployment"]
        dbSvc["db service<br/>ClusterIP 5432"]
        dbDep["db deployment"]
        resultDep["result deployment"]
        resultSvc["result service<br/>NodePort 31001"]
    end

    voter --> voteSvc --> voteDep --> redisSvc --> redisDep
    redisDep --> workerDep --> dbSvc --> dbDep
    dbDep --> resultDep --> resultSvc --> viewer
```

The arrows show how the vote data moves. The worker pulls votes from Redis, and the result app reads the totals from Postgres. Both connect through the `redis` and `db` services.

## Components

| Component | Image | Service | Purpose |
|---|---|---|---|
| vote | `dockersamples/examplevotingapp_vote` | NodePort `31000` | Web page for voting |
| redis | `redis:alpine` | ClusterIP `6379` | Queue for new votes |
| worker | `dockersamples/examplevotingapp_worker` | none | Moves votes from Redis to Postgres |
| db | `postgres:15-alpine` | ClusterIP `5432` | Stores the votes |
| result | `dockersamples/examplevotingapp_result` | NodePort `31001` | Web page for the results |

The worker has no service because nothing connects to it.

## Files

- `dep-*.yml`: one deployment for each component
- `service-*.yml`: one service for each component that receives connections

## How to run

You need a Kubernetes cluster and `kubectl`.

```bash
kubectl create namespace vote
kubectl apply -f . -n vote
kubectl get deployments,pods,svc -n vote
```

The worker may restart a few times until Redis and Postgres are ready.

Then open:

- Voting page: `http://<node-ip>:31000`
- Results page: `http://<node-ip>:31001`

On Minikube, use `minikube service vote -n vote` and `minikube service result -n vote`.

## Clean up

```bash
kubectl delete namespace vote
```

## Limitations

This is a learning setup, not a production one:

- Redis and Postgres use `emptyDir`, so their data is lost when the pod is deleted. A real setup would use a PersistentVolumeClaim.
- Postgres uses `POSTGRES_HOST_AUTH_METHOD=trust`, which allows connections without a password. A real setup would use a password stored in a Secret.
