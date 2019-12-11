# Welcome to the k3s-experiments wiki!
Here, I'd like to document my journey to container land using only freely available tools.

My aim is building lightweight Kubernetes clusters using amd64 and arm cpus.

[Rancher Labs](https://rancher.com/) have built a slimmed down version of Kubernetes, called [k3s](https://k3s.io/), that is using only a fraction of the resources of a full blown K8s distribution.
And they have built a tiny Linux distribution, called [k3os](https://k3os.io/), that is just enough OS to run the K3s kubernetes environment.
For me, both are the ideal tools to learn about Kubernetes and containerized applications.

## 01 rancher2
[Recipes](https://github.com/pagong/k3s-experiments/wiki/cluster01:-manage-k8s-clusters-with-Rancher-2.3) for installing the [Rancher 2.3](https://github.com/rancher/rancher/releases/tag/v2.3.3) cluster management application on [k3OS](https://github.com/rancher/k3os/releases/tag/v0.7.1).

## 02 mosquitto
[Recipes](https://github.com/pagong/k3s-experiments/wiki/cluster02:-run-a-MQTT-broker-in-k3s) for installing the MQTT broker [Mosquitto](https://github.com/eclipse/mosquitto/tree/master/docker/1.6) on [k3OS](https://github.com/rancher/k3os/releases/tag/v0.7.1).

1. run a standalone MQTT broker for experiments with **smart devices** \
   (e.g. ESP8266 chips, IOT gadgets, ...)
2. create a **home cloud**, using mosquitto, node-red and home-assistant

## 04 dokuwiki

## 05 nextcloud
