# Welcome to the k3s-experiments wiki!
Here, I'd like to document my journey to container land using only freely available tools.

My aim is building lightweight Kubernetes clusters using amd64 and arm cpus.

[Rancher Labs](https://rancher.com/) have built a slimmed down version of Kubernetes,
called [k3s](https://k3s.io/), that is using only a fraction of the resources of a full blown K8s distribution.
And they have built a tiny Linux distribution, called [k3os](https://k3os.io/),
that is just enough OS to run the K3s kubernetes environment.
For me, both are the ideal tools to learn about Kubernetes and containerized applications.


## 01 rancher2
[Recipes](https://github.com/pagong/k3s-experiments/wiki/cluster01:-manage-k8s-clusters-with-Rancher-2.4)
for installing the [Rancher 2.4](https://github.com/rancher/rancher/releases/tag/v2.4.2) cluster management application
on [k3OS](https://github.com/rancher/k3os/releases/tag/v0.9.1).


## 02 mosquitto
[Recipes](https://github.com/pagong/k3s-experiments/wiki/cluster02:-run-a-MQTT-broker-in-k3s)
for installing the MQTT broker [Mosquitto](https://github.com/eclipse/mosquitto/tree/master/docker/1.6)
on [k3OS](https://github.com/rancher/k3os/releases/tag/v0.9.1).

1. run a standalone MQTT broker for experiments with **smart devices** \
   (e.g. ESP8266 chips, IOT gadgets, ...)
2. create a **home cloud**, using mosquitto, node-red and home-assistant


## 03 jitsi-meet
[Recipes](https://github.com/pagong/k3s-experiments/wiki/cluster03:-run-video-conf-system-Jitsi-Meet-on-k3os)
for installing the video conference system [Jitsi Meet](https://github.com/jitsi/docker-jitsi-meet/tree/master/examples/kubernetes)
on [k3OS](https://github.com/rancher/k3os/releases/tag/v0.9.1).


## 04 harbor
[Recipes](https://github.com/pagong/k3s-experiments/wiki/cluster04:-run-registry-Harbor-on-k3os)
for installing the container image registry [Harbor](https://github.com/goharbor/harbor)
on [k3OS](https://github.com/rancher/k3os/releases/tag/v0.9.1).


## 05 netbox
[Recipes](https://github.com/pagong/k3s-experiments/wiki/cluster05:-run-IPAM-and-DCIM-tool-NetBox-on-k3os)
for installing the IPAM and DCIM management tool [NetBox](https://github.com/netbox-community/netbox)
on [k3OS](https://github.com/rancher/k3os/releases/tag/v0.9.1).


## 06 dokuwiki
[Recipes](https://github.com/pagong/k3s-experiments/wiki/cluster06:-run-personal-blog-DokuWiki-on-k3os)
for installing the lean blogging and documentation tool [DokuWiki](https://www.dokuwiki.org/dokuwiki)
on [k3OS](https://github.com/rancher/k3os/releases/tag/v0.9.1).


## 07 nextcloud
[Recipes](https://github.com/pagong/k3s-experiments/wiki/cluster07:-run-your-own-private-Nextcloud-on-k3os)
for installing the self-hosted private cloud [Nextcloud](https://nextcloud.com/athome/)
on [k3OS](https://github.com/rancher/k3os/releases/tag/v0.9.1).


