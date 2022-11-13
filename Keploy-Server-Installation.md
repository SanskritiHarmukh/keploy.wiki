# Installation Methods 🌐

There are two ways to quickly install and run the Keploy Server:

- [Helm Charts](#helm-charts): Deploying the Server to [Kubernetes](https://kubernetes.io/) is an easy way to improve collaboration amongst test QAs, SDEs, SDETs.
- [Binary](#binary): Install Keploy as a binary and run the server with just one command `keploy`. 

We do not recommend using any of these methods in a full (production) environment.

## 1️⃣ Helm Charts

Keploy can also be installed to your Kubernetes cluster using the Helm chart. It automatically deploys a mongo instance using the [Bitnami Mongo Helm chart](https://github.com/bitnami/charts/tree/master/bitnami/mongodb)


<details>
<summary><b>Installation</b></summary>


```shell
helm upgrade -i keploy .
```

#### Access via kube proxy

```shell
export POD_NAME=$(kubectl get pods --namespace default -l "app.kubernetes.io/name=keploy,app.kubernetes.io/instance=keploy" -o jsonpath="{.items[0].metadata.name}")
export CONTAINER_PORT=$(kubectl get pod --namespace default $POD_NAME -o jsonpath="{.spec.containers[0].ports[0].containerPort}")
kubectl --namespace default port-forward $POD_NAME 6789:$CONTAINER_PORT
```

Then the keploy service should be accessible on http://127.0.0.1:6789

#### Access via ingress

To access Keploy though ingress, please add information about ingress in the [values.yaml](https://github.com/keploy/keploy/blob/main/deployment/keploy/values.yaml) file.

</details>


## 2️⃣ Install Binary

### Prerequisites

🛳️ [Install Docker](https://docs.docker.com/engine/install)

### Start MongoDB
Spin up MongoDB to store the test-runs results

```shell
docker container run -it -p27017:27017 mongo
```

> Note that Testcases are exported as files in the repo by default


<details>
<summary><b>MacOS</b></summary>

```shell
curl --silent --location "https://github.com/keploy/keploy/releases/latest/download/keploy_darwin_all.tar.gz" | tar xz -C /tmp

sudo mv /tmp/keploy /usr/local/bin && keploy
```
</details>

<details>
<summary><b>Linux AMD</b></summary>

```shell
curl --silent --location "https://github.com/keploy/keploy/releases/latest/download/keploy_linux_amd64.tar.gz" | tar xz -C /tmp


sudo mv /tmp/keploy /usr/local/bin && keploy
```

</details>

<details>
<summary><b>Linux ARM</b></summary>

```shell
curl --silent --location "https://github.com/keploy/keploy/releases/latest/download/keploy_linux_arm64.tar.gz" | tar xz -C /tmp


sudo mv /tmp/keploy /usr/local/bin && keploy
```
</details>

Voilà! 🧑🏻‍💻 We have the server running!

Now open the Keploy Console at [http://localhost:6789](http://localhost:6789)

# Quick Start
The fastest way to start with Keploy is the Gitpod-hosted version. When you're ready, you can install locally or host yourself.

One-click deploy sample URL Shortener application sample with Keploy using Gitpod 

[![Open in Gitpod](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io/from-referrer)