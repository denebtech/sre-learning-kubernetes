# Introduction to Containers and Kubernetes

## Lab

Minikube kubernetes cluster with 3 nodes, 2 CPU and 4GB memory.

```sh
minikube start --driver=virtualbox --cpus=2 --memory=4096 --nodes=3 --kubernetes-version=v1.37.2 --extra-config=kubelet.cgroup-driver=systemd
minikube addons enable metrics-server
```
