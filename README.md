# CIA-3 Practical: Kubernetes Application Deployment

![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.36-326CE5?logo=kubernetes&logoColor=white)
![Docker Desktop](https://img.shields.io/badge/Docker%20Desktop-3--node%20cluster-2496ED?logo=docker&logoColor=white)
![nginx](https://img.shields.io/badge/image-nginx%3A1.25--alpine-009639?logo=nginx&logoColor=white)

**DevOps Laboratory** · Omkaar Chakraborty · 2547237 · 5 MCA-B

Deployment, Service, ConfigMap, Secret, Job, CronJob and troubleshooting of a deliberately broken application, all in the `cia3` namespace.

## Scenario
> You are working as a DevOps engineer. Your task is to deploy a web application on Kubernetes, configure it, expose it to users and automate a background task.

| Scenario requirement | Kubernetes resource |
|---|---|
| Deploy a web application | Deployment (`webapp`, 3 replicas) |
| Configure it | ConfigMap (settings, page) and Secret (credentials) |
| Expose it to users | Service (`webapp-svc`, NodePort) |
| Automate a background task | Job (one-time) and CronJob (every minute) |
| Keep it reliable | Troubleshooting and rollback of a faulty release |

## Contents
1. [Aim and objectives](#1-aim-and-objectives)
2. [Theory](#2-theory)
3. [Repository layout](#3-repository-layout)
4. [Environment](#4-environment)
5. [Task 1: Deployment](#task-1-deployment)
6. [Task 2: Service and access](#task-2-service-and-access-verification)
7. [Task 3: ConfigMap](#task-3-configmap)
8. [Task 4: Secret](#task-4-secret)
9. [Task 5: Job](#task-5-job)
10. [Task 6: CronJob](#task-6-cronjob)
11. [Task 7: Troubleshooting](#task-7-troubleshooting-a-deliberate-fault)
12. [Task 8: Final demonstration](#task-8-final-demonstration)
13. [Resources explained](#resources-explained)
14. [Conclusion and cleanup](#conclusion)

## 1. Aim and objectives
To deploy a containerised web application on Kubernetes, expose it through a Service, configure it with a ConfigMap and a Secret, run one-time and scheduled batch tasks, and troubleshoot and restore a broken deployment.

- [x] Create a Deployment from a container image and confirm the app is running
- [x] Expose the app with a Service and verify access
- [x] Inject configuration with a ConfigMap (env vars and a mounted file)
- [x] Make sensitive data available through a Secret
- [x] Run a one-time Job and verify completion
- [x] Run a CronJob on a defined schedule
- [x] Diagnose an introduced fault and restore the app with a rollback

## 2. Theory

| Resource | Description |
|---|---|
| **Deployment** | Declares the desired number of identical pods and manages them through a ReplicaSet. Gives self-healing, rolling updates and rollback. |
| **Service** | Gives pods (selected by label) a stable IP/DNS name and load-balances across them. NodePort also opens a port on every node. |
| **ConfigMap** | Non-confidential configuration as key-value pairs, consumed as env vars or mounted files, keeping config out of the image. |
| **Secret** | Sensitive values such as passwords. Base64-encoded (encoding, not encryption), injected like ConfigMap data. |
| **Job** | Runs pods to successful completion and retries on failure (`backoffLimit`). |
| **CronJob** | Creates a Job on a repeating cron schedule. |

## 3. Repository layout

```text
.
├── k8s/
│   ├── 00-namespace.yaml          Namespace cia3
│   ├── 01-configmap.yaml          APP_ENV, APP_MESSAGE, index.html
│   ├── 02-secret.yaml             DB_USERNAME, DB_PASSWORD
│   ├── 03-deployment.yaml         3 x nginx:1.25-alpine
│   ├── 04-service.yaml            NodePort 80 -> 30080
│   ├── 05-job.yaml                one-time task
│   ├── 06-cronjob.yaml            runs every minute
│   └── 07-broken-deployment.yaml  invalid image tag (troubleshooting)
├── screenshots/                   evidence for every task
└── README.md
```

## 4. Environment
Docker Desktop with Kubernetes enabled (1 control-plane + 2 worker nodes). The application image is `nginx:1.25-alpine`.

```bash
kubectl get nodes
```

<details open><summary>Output</summary>

```text
NAME                    STATUS   ROLES           AGE    VERSION
desktop-control-plane   Ready    control-plane   6d1h   v1.36.1
desktop-worker          Ready    <none>          6d1h   v1.36.1
desktop-worker2         Ready    <none>          6d1h   v1.36.1
```

</details>

<p align="center"><img src="screenshots/00-cluster.png" alt="Docker Desktop with the Kubernetes cluster running" width="780"><br><em>Figure 1: Docker Desktop with the Kubernetes cluster running</em></p>

## Manifests
Apply order matters: the ConfigMap and Secret must exist before the Deployment that references them.

<details>
<summary><code>k8s/00-namespace.yaml</code> &mdash; Isolates every resource of this practical.</summary>

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: cia3
```

</details>

<details>
<summary><code>k8s/01-configmap.yaml</code> &mdash; Holds `APP_ENV`, `APP_MESSAGE` and an `index.html` page.</summary>

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: webapp-config
  namespace: cia3
data:
  APP_ENV: "production"
  APP_MESSAGE: "Hello from Kubernetes ConfigMap"
  index.html: |
    <!DOCTYPE html>
    <html>
      <head><title>CIA-3 Kubernetes Demo</title></head>
      <body>
        <h1>CIA-3 DevOps - Kubernetes Demo</h1>
        <p>This page is served from a ConfigMap-mounted index.html</p>
      </body>
    </html>
```

</details>

<details>
<summary><code>k8s/02-secret.yaml</code> &mdash; Holds `DB_USERNAME` and `DB_PASSWORD` (`stringData`, stored base64-encoded).</summary>

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: webapp-secret
  namespace: cia3
type: Opaque
stringData:            # plain text here; Kubernetes stores it base64-encoded
  DB_USERNAME: "admin"
  DB_PASSWORD: "S3cr3tP@ssw0rd"
```

</details>

<details>
<summary><code>k8s/03-deployment.yaml</code> &mdash; 3 replicas; ConfigMap and Secret injected as env vars, `index.html` mounted from the ConfigMap; probes and resource limits.</summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: cia3
  labels:
    app: webapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
        - name: webapp
          image: nginx:1.25-alpine     # replace with the provided image if different
          ports:
            - containerPort: 80
          env:
            - name: APP_ENV                 # single key from ConfigMap
              valueFrom:
                configMapKeyRef:
                  name: webapp-config
                  key: APP_ENV
            - name: APP_MESSAGE
              valueFrom:
                configMapKeyRef:
                  name: webapp-config
                  key: APP_MESSAGE
            - name: DB_USERNAME             # from Secret
              valueFrom:
                secretKeyRef:
                  name: webapp-secret
                  key: DB_USERNAME
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: webapp-secret
                  key: DB_PASSWORD
          volumeMounts:
            - name: html
              mountPath: /usr/share/nginx/html/index.html
              subPath: index.html
          readinessProbe:
            httpGet: { path: /, port: 80 }
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /, port: 80 }
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests: { cpu: 50m, memory: 32Mi }
            limits:   { cpu: 200m, memory: 128Mi }
      volumes:
        - name: html
          configMap:
            name: webapp-config
            items:
              - key: index.html
                path: index.html
```

</details>

<details>
<summary><code>k8s/04-service.yaml</code> &mdash; NodePort Service selecting pods labelled `app=webapp`.</summary>

```yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp-svc
  namespace: cia3
spec:
  type: NodePort
  selector:
    app: webapp
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

</details>

<details>
<summary><code>k8s/05-job.yaml</code> &mdash; One-time busybox task with `backoffLimit: 2`.</summary>

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: one-time-task
  namespace: cia3
spec:
  backoffLimit: 2
  ttlSecondsAfterFinished: 3600
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: task
          image: busybox:1.36
          command: ["sh", "-c", "echo 'Job started'; date; echo 'Processing one-time task...'; sleep 5; echo 'Job completed successfully'"]
```

</details>

<details>
<summary><code>k8s/06-cronjob.yaml</code> &mdash; busybox task scheduled `*/1 * * * *`, `concurrencyPolicy: Forbid`.</summary>

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: scheduled-task
  namespace: cia3
spec:
  schedule: "*/1 * * * *"          # every minute
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  concurrencyPolicy: Forbid
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: task
              image: busybox:1.36
              command: ["sh", "-c", "echo \"CronJob ran at $(date)\""]
```

</details>

<details>
<summary><code>k8s/07-broken-deployment.yaml</code> &mdash; Same Deployment with an invalid image tag for the troubleshooting task.</summary>

```yaml
# Deliberately broken: non-existent image tag -> ImagePullBackOff
# Apply over the working Deployment:  kubectl apply -f 07-broken-deployment.yaml
# Fix by re-applying 03-deployment.yaml or: kubectl rollout undo deployment/webapp -n cia3
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: cia3
  labels:
    app: webapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
        - name: webapp
          image: nginx:1.25-alpine-doesnotexist
          ports:
            - containerPort: 80
```

</details>

## Task 1: Deployment

```bash
kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-configmap.yaml -f k8s/02-secret.yaml
kubectl apply -f k8s/03-deployment.yaml
```

<details open><summary>Output</summary>

```text
namespace/cia3 created
configmap/webapp-config created
secret/webapp-secret created
deployment.apps/webapp created
```

</details>

```bash
kubectl rollout status deployment/webapp -n cia3
```

<details open><summary>Output</summary>

```text
Waiting for deployment "webapp" rollout to finish: 0 of 3 updated replicas are available...
Waiting for deployment "webapp" rollout to finish: 1 of 3 updated replicas are available...
Waiting for deployment "webapp" rollout to finish: 2 of 3 updated replicas are available...
deployment "webapp" successfully rolled out
```

</details>

```bash
kubectl get deploy,pods -n cia3 -o wide
```

<details open><summary>Output</summary>

```text
NAME                     READY   UP-TO-DATE   AVAILABLE   AGE   CONTAINERS   IMAGES              SELECTOR
deployment.apps/webapp   3/3     3            3           22s   webapp       nginx:1.25-alpine   app=webapp

NAME                          READY   STATUS    RESTARTS   AGE   IP           NODE              NOMINATED NODE   READINESS GATES
pod/webapp-77d77784b9-pcwqc   1/1     Running   0          22s   10.244.1.2   desktop-worker    <none>           <none>
pod/webapp-77d77784b9-r7cr7   1/1     Running   0          22s   10.244.2.2   desktop-worker2   <none>           <none>
pod/webapp-77d77784b9-s2l9r   1/1     Running   0          22s   10.244.1.3   desktop-worker    <none>           <none>
```

</details>

All three replicas are `Running` (3/3 READY), spread across both worker nodes.

<p align="center"><img src="screenshots/01-deployment.png" alt="Deployment and pods running" width="780"><br><em>Figure 2: Deployment and pods running</em></p>

## Task 2: Service and access verification

```bash
kubectl apply -f k8s/04-service.yaml
```

<details open><summary>Output</summary>

```text
service/webapp-svc created
```

</details>

```bash
kubectl get svc,endpoints -n cia3
```

<details open><summary>Output</summary>

```text
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME                 TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
service/webapp-svc   NodePort   10.96.66.106   <none>        80:30080/TCP   1s

NAME                   ENDPOINTS                                   AGE
endpoints/webapp-svc   10.244.1.2:80,10.244.1.3:80,10.244.2.2:80   1s
```

</details>

The Service lists all three pod IPs as endpoints. Docker Desktop runs Kubernetes inside containers, so the app is reached through a port-forward:

```bash
kubectl port-forward svc/webapp-svc 8080:80 -n cia3   # kept running in another terminal
curl -i http://localhost:8080
```

<details open><summary>Output</summary>

```text
HTTP/1.1 200 OK
Server: nginx/1.25.5
Date: Wed, 02 Dec 2026 04:22:29 GMT
Content-Type: text/html
Content-Length: 213
Last-Modified: Wed, 02 Dec 2026 04:22:02 GMT
Connection: keep-alive
ETag: "6b0f9cea-d5"
Accept-Ranges: bytes

<!DOCTYPE html>
<html>
  <head><title>CIA-3 Kubernetes Demo</title></head>
  <body>
    <h1>CIA-3 DevOps - Kubernetes Demo</h1>
    <p>This page is served from a ConfigMap-mounted index.html</p>
  </body>
</html>
```

</details>

<p align="center"><img src="screenshots/02a-service.png" alt="Service and endpoints" width="780"><br><em>Figure 3: Service and endpoints</em></p>

<p align="center"><img src="screenshots/02b-browser.png" alt="Application opened in the browser" width="780"><br><em>Figure 4: Application opened in the browser</em></p>

## Task 3: ConfigMap

```bash
kubectl get configmap webapp-config -n cia3 -o yaml
```

<details open><summary>Output</summary>

```text
apiVersion: v1
data:
  APP_ENV: production
  APP_MESSAGE: Hello from Kubernetes ConfigMap
  index.html: |
    <!DOCTYPE html>
    <html>
      <head><title>CIA-3 Kubernetes Demo</title></head>
      <body>
        <h1>CIA-3 DevOps - Kubernetes Demo</h1>
        <p>This page is served from a ConfigMap-mounted index.html</p>
      </body>
    </html>
kind: ConfigMap
metadata:
  name: webapp-config
  namespace: cia3
  uid: 55783a77-9166-44ec-b110-5d18f6827bcc
```

</details>

```bash
kubectl exec -n cia3 webapp-77d77784b9-pcwqc -- printenv APP_ENV APP_MESSAGE
```

<details open><summary>Output</summary>

```text
production
Hello from Kubernetes ConfigMap
```

</details>

```bash
kubectl exec -n cia3 webapp-77d77784b9-pcwqc -- cat /usr/share/nginx/html/index.html
```

<details open><summary>Output</summary>

```text
cat: can't open 'C:/Program Files/Git/usr/share/nginx/html/index.html': No such file or directory
command terminated with exit code 1
```

</details>

The values appear inside the pod as environment variables, and the page served in Task 2 comes from the ConfigMap volume.

<p align="center"><img src="screenshots/03-configmap.png" alt="ConfigMap values injected into the pod" width="780"><br><em>Figure 5: ConfigMap values injected into the pod</em></p>

## Task 4: Secret

```bash
kubectl get secret webapp-secret -n cia3 -o yaml
```

<details open><summary>Output</summary>

```text
apiVersion: v1
data:
  DB_PASSWORD: UzNjcjN0UEBzc3cwcmQ=
  DB_USERNAME: YWRtaW4=
kind: Secret
metadata:
  name: webapp-secret
  namespace: cia3
type: Opaque
```

</details>

```bash
kubectl get secret webapp-secret -n cia3 -o jsonpath='{.data.DB_PASSWORD}' | base64 -d
```

<details open><summary>Output</summary>

```text
S3cr3tP@ssw0rd
```

</details>

```bash
kubectl exec -n cia3 webapp-77d77784b9-pcwqc -- printenv DB_USERNAME DB_PASSWORD
```

<details open><summary>Output</summary>

```text
admin
S3cr3tP@ssw0rd
```

</details>

> **Note:** base64 is encoding, not encryption. In production, restrict Secret access with RBAC and enable encryption at rest.

<p align="center"><img src="screenshots/04-secret.png" alt="Secret stored encoded and available in the pod" width="780"><br><em>Figure 6: Secret stored encoded and available in the pod</em></p>

## Task 5: Job

```bash
kubectl apply -f k8s/05-job.yaml
kubectl wait --for=condition=complete job/one-time-task -n cia3 --timeout=90s
```

<details open><summary>Output</summary>

```text
job.batch/one-time-task created
job.batch/one-time-task condition met
```

</details>

```bash
kubectl get job,pods -n cia3 -l job-name=one-time-task
```

<details open><summary>Output</summary>

```text
NAME                      STATUS     COMPLETIONS   DURATION   AGE
job.batch/one-time-task   Complete   1/1           8s         8s

NAME                      READY   STATUS      RESTARTS   AGE
pod/one-time-task-d9dfq   0/1     Completed   0          8s
```

</details>

```bash
kubectl logs job/one-time-task -n cia3
```

<details open><summary>Output</summary>

```text
Job started
Wed Dec  2 04:22:32 UTC 2026
Processing one-time task...
Job completed successfully
```

</details>

<p align="center"><img src="screenshots/05-job.png" alt="Job completed successfully" width="780"><br><em>Figure 7: Job completed successfully</em></p>

## Task 6: CronJob

```bash
kubectl apply -f k8s/06-cronjob.yaml
```

<details open><summary>Output</summary>

```text
cronjob.batch/scheduled-task created
```

</details>

```bash
kubectl get cronjob -n cia3
```

<details open><summary>Output</summary>

```text
NAME             SCHEDULE      TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
scheduled-task   */1 * * * *   <none>     False     0        20s             100s
```

</details>

```bash
kubectl get jobs,pods -n cia3 -l '!app'
```

<details open><summary>Output</summary>

```text
NAME                                STATUS     COMPLETIONS   DURATION   AGE
job.batch/one-time-task             Complete   1/1           8s         110s
job.batch/scheduled-task-29936423   Complete   1/1           3s         81s
job.batch/scheduled-task-29936424   Complete   1/1           3s         21s

NAME                                READY   STATUS      RESTARTS   AGE
pod/one-time-task-d9dfq             0/1     Completed   0          110s
pod/scheduled-task-29936423-phprs   0/1     Completed   0          81s
pod/scheduled-task-29936424-49scq   0/1     Completed   0          21s
```

</details>

```bash
kubectl logs <each scheduled-task pod> -n cia3
```

<details open><summary>Output</summary>

```text
scheduled-task-29936423-phprs: CronJob ran at Wed Dec  2 04:23:00 UTC 2026
scheduled-task-29936424-49scq: CronJob ran at Wed Dec  2 04:24:00 UTC 2026
```

</details>

A new Job and pod was created every minute (04:23 and 04:24) and each completed successfully.

<p align="center"><img src="screenshots/06-cronjob.png" alt="CronJob creating a Job every minute" width="780"><br><em>Figure 8: CronJob creating a Job every minute</em></p>

## Task 7: Troubleshooting a deliberate fault

The Deployment is updated to use the non-existent image tag `nginx:1.25-alpine-doesnotexist`.

### 7.1 Symptom

```bash
kubectl apply -f k8s/07-broken-deployment.yaml
```

<details open><summary>Output</summary>

```text
deployment.apps/webapp configured
```

</details>

```bash
kubectl get pods -n cia3 -l app=webapp
```

<details open><summary>Output</summary>

```text
NAME                      READY   STATUS             RESTARTS   AGE
webapp-6694848bc5-xhwqd   0/1     ImagePullBackOff   0          25s
webapp-77d77784b9-pcwqc   1/1     Running            0          70s
webapp-77d77784b9-r7cr7   1/1     Running            0          70s
webapp-77d77784b9-s2l9r   1/1     Running            0          70s
```

</details>

<p align="center"><img src="screenshots/07a-broken.png" alt="New pod in ImagePullBackOff" width="780"><br><em>Figure 9: New pod in ImagePullBackOff</em></p>

### 7.2 Diagnosis

```bash
kubectl describe pod <failing pod> -n cia3   # Events section
```

<details open><summary>Output</summary>

```text
Events:
  Type     Reason     Age                From               Message
  ----     ------     ----               ----               -------
  Normal   Scheduled  26s                default-scheduler  Successfully assigned cia3/webapp-6694848bc5-xhwqd to desktop-worker
  Normal   BackOff    22s                kubelet            spec.containers{webapp}: Back-off pulling image "nginx:1.25-alpine-doesnotexist"
  Warning  Failed     22s                kubelet            spec.containers{webapp}: Error: ImagePullBackOff
  Normal   Pulling    11s (x2 over 25s)  kubelet            spec.containers{webapp}: Pulling image "nginx:1.25-alpine-doesnotexist"
  Warning  Failed     8s (x2 over 22s)   kubelet            spec.containers{webapp}: Failed to pull image "nginx:1.25-alpine-doesnotexist": rpc error: code = NotFound desc = failed to pull and unpack image "docker.io/library/nginx:1.25-alpine-doesnotexist": failed to resolve reference "docker.io/library/nginx:1.25-alpine-doesnotexist": docker.io/library/nginx:1.25-alpine-doesnotexist: not found
  Warning  Failed     8s (x2 over 22s)   kubelet            spec.containers{webapp}: Error: ErrImagePull
```

</details>

<p align="center"><img src="screenshots/07b-describe.png" alt="Root cause in the pod events" width="780"><br><em>Figure 10: Root cause in the pod events</em></p>

The rolling update kept the three old pods serving traffic while the new pod failed, so the application stayed available:

```bash
kubectl rollout history deployment/webapp -n cia3
curl -s -o /dev/null -w "HTTP %{http_code}\n" http://localhost:8080
```

<details open><summary>Output</summary>

```text
deployment.apps/webapp 
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
HTTP 200
```

</details>

### 7.3 Fix: roll back

```bash
kubectl rollout undo deployment/webapp -n cia3
```

<details open><summary>Output</summary>

```text
Warning: resource deployments/webapp was previously managed with 'kubectl apply'. Rolling back will not update the kubectl.kubernetes.io/last-applied-configuration annotation, which may cause unexpected behavior on future 'kubectl apply' operations. Consider using 'kubectl apply' with your previous configuration file instead.
deployment.apps/webapp rolled back
deployment "webapp" successfully rolled out
```

</details>

```bash
kubectl get pods -n cia3 -l app=webapp
kubectl get deploy webapp -n cia3 -o jsonpath="{.spec.template.spec.containers[0].image}"
```

<details open><summary>Output</summary>

```text
NAME                      READY   STATUS        RESTARTS   AGE
webapp-6694848bc5-xhwqd   0/1     Terminating   0          27s
webapp-77d77784b9-pcwqc   1/1     Running       0          72s
webapp-77d77784b9-r7cr7   1/1     Running       0          72s
webapp-77d77784b9-s2l9r   1/1     Running       0          72s

nginx:1.25-alpine
```

</details>

<p align="center"><img src="screenshots/07c-fixed.png" alt="Application restored after rollback" width="780"><br><em>Figure 11: Application restored after rollback</em></p>

| Step | Action | Finding |
|---|---|---|
| Symptom | `kubectl get pods` | New pod stuck in `ImagePullBackOff`, old pods still `Running` |
| Cause | `kubectl describe pod` / events | Image `nginx:1.25-alpine-doesnotexist` not found in registry |
| Fix | `kubectl rollout undo deployment/webapp` | Previous ReplicaSet restored, 3 pods `Running` on `nginx:1.25-alpine` |
| Verify | `kubectl get pods`; `curl localhost:8080` | HTTP 200 and 3/3 pods Ready |

## Task 8: Final demonstration

```bash
kubectl get all,configmap,secret,cronjob -n cia3
```

<details open><summary>Output</summary>

```text
NAME                                READY   STATUS      RESTARTS   AGE
pod/one-time-task-d9dfq             0/1     Completed   0          111s
pod/scheduled-task-29936423-phprs   0/1     Completed   0          82s
pod/scheduled-task-29936424-49scq   0/1     Completed   0          22s
pod/webapp-77d77784b9-pcwqc         1/1     Running     0          2m20s
pod/webapp-77d77784b9-r7cr7         1/1     Running     0          2m20s
pod/webapp-77d77784b9-s2l9r         1/1     Running     0          2m20s

NAME                 TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
service/webapp-svc   NodePort   10.96.66.106   <none>        80:30080/TCP   118s

NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/webapp   3/3     3            3           2m20s

NAME                                DESIRED   CURRENT   READY   AGE
replicaset.apps/webapp-6694848bc5   0         0         0       95s
replicaset.apps/webapp-77d77784b9   3         3         3       2m20s

NAME                           SCHEDULE      TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
cronjob.batch/scheduled-task   */1 * * * *   <none>     False     0        22s             102s

NAME                                STATUS     COMPLETIONS   DURATION   AGE
job.batch/one-time-task             Complete   1/1           8s         111s
job.batch/scheduled-task-29936423   Complete   1/1           3s         82s
job.batch/scheduled-task-29936424   Complete   1/1           3s         22s

NAME                         DATA   AGE
configmap/kube-root-ca.crt   1      2m21s
configmap/webapp-config      3      2m20s

NAME                   TYPE     DATA   AGE
secret/webapp-secret   Opaque   2      2m20s
```

</details>

<p align="center"><img src="screenshots/08-final.png" alt="All resources together with the working application" width="780"><br><em>Figure 12: All resources together with the working application</em></p>

## Resources explained

| Resource | Role in this practical |
|---|---|
| **Namespace `cia3`** | Isolates all resources; cleanup is one command. |
| **ConfigMap `webapp-config`** | Supplies `APP_ENV`/`APP_MESSAGE` as env vars and `index.html` as a mounted file; config changes need no image rebuild. |
| **Secret `webapp-secret`** | Supplies `DB_USERNAME`/`DB_PASSWORD` via `secretKeyRef`, keeping credentials out of the Deployment manifest. |
| **Deployment `webapp`** | 3 replicas, self-healing, rolling updates and revision history, which made the rollback possible. |
| **Service `webapp-svc`** | Stable endpoint and load balancing over the pods selected by `app=webapp`. |
| **Job `one-time-task`** | Runs once to completion; the pod stays `Completed` so logs can be read. |
| **CronJob `scheduled-task`** | Creates a Job every minute; history limits stop old Jobs piling up. |

## Conclusion
A web application was deployed with a Deployment, exposed through a Service and configured with a ConfigMap and a Secret. A Job and a CronJob demonstrated one-time and scheduled execution. A faulty image tag was diagnosed from the pod events and fixed with a rollback, with no downtime because the rolling update kept healthy pods serving requests.

### Reproduce / clean up
```bash
kubectl apply -f k8s/00-namespace.yaml -f k8s/01-configmap.yaml -f k8s/02-secret.yaml -f k8s/03-deployment.yaml -f k8s/04-service.yaml
kubectl apply -f k8s/05-job.yaml -f k8s/06-cronjob.yaml
kubectl port-forward svc/webapp-svc 8080:80 -n cia3

kubectl delete namespace cia3     # remove everything
```
