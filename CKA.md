# Links
- https://medium.com/@walidshaari/kubernetes-certified-administrator-cka-43a25ca4c61c
- https://github.com/kelseyhightower/kubernetes-the-hard-way/tree/master/docs
- https://github.com/walidshaari/Kubernetes-Certified-Administrator
- https://kubernetes.io/docs/tasks/debug-application-cluster/debug-application/

# k8s binary

- https://dl.k8s.io/v{{ version }}/kubernetes-server-linux-amd64.tar.gz
  - https://dl.k8s.io/v1.6.2/kubernetes-server-linux-amd64.tar.gz
- https://dl.k8s.io/v{{ version }}/kubernetes-client-linux-amd64.tar.gz
  - https://dl.k8s.io/v1.6.2/kubernetes-client-linux-amd64.tar.gz

# bash completion

```
kubectl completion bash >> /etc/bash_completion.d/kubectl
```

# secret permission

- mode 0400 `256`
- mode 0600 `384`
- mode 0777 `511`


# calico

## install

```
$ wget https://docs.projectcalico.org/v2.4/getting-started/kubernetes/installation/hosted/calico.yaml
$ vi calico.yaml
```
modify
- `etcd_endpoints`
- `CALICO_IPV4POOL_CIDR`
  - `--cluster-cidr (pre 1.6)` or `--pod-network-cidr (1.6+)` must match the Calico
  - The CIDR specified with the kubeadm flag `--service-cidr` should not overlap with the Calico IP Pool
- `K8S_API` (if needed)

```
$ wget https://docs.projectcalico.org/v2.4/getting-started/kubernetes/installation/rbac.yaml

$ kubectl apply -f rbac.yaml
$ kubectl apply -f calico.yaml
```

also

```
$ cat /etc/cni/net.d/10-calico.conf
```

adding `--network-plugin=cni` and `--cni-conf-dir=/etc/cni/net.d`
```
$ sytemctl restart kubelet
```


## client

```
$ wget https://github.com/projectcalico/calicoctl/releases/download/v1.6.1/calicoctl
$ chmod +x calicoctl

$ ./calicoctl node status
$ ./calicoctl get pool
```

# Security

CFSSL
- https://coreos.com/os/docs/latest/generate-self-signed-certificates.html
- https://kubernetes.io/docs/tasks/tls/managing-tls-in-a-cluster/
- https://kubernetes.io/docs/tasks/administer-cluster/declare-network-policy/
- https://kubernetes.io/docs/concepts/services-networking/network-policies/

# kubectl custom columns

```
$ cat kubectl-nodeip.txt
NAME          VERSION                         NODE-IP                      ROLE                             ALLOCATABLE-CPU         ALLOCATABLE-MEMORY         OS-IMAGE                 KERNEL-VERSION                 READY
metadata.name .status.nodeInfo.kubeletVersion .status.addresses[0].address metadata.labels.ake-cluster/role .status.allocatable.cpu .status.allocatable.memory .status.nodeInfo.osImage .status.nodeInfo.kernelVersion {.status.conditions[?(@.type=="Ready")].reason}

alias kubeinfo='kubectl get nodes -o custom-columns-file=/etc/kubernetes/kubectl-nodeip.txt'
```

## other docs

- bgp uses TCP port 179
- https://docs.projectcalico.org/v2.4/getting-started/kubernetes/installation/hosted/
- https://docs.projectcalico.org/v2.4/usage/configuration/bgp
- https://docs.projectcalico.org/v2.4/reference/cni-plugin/configuration
- https://docs.projectcalico.org/v2.4/reference/public-cloud/aws
- https://docs.projectcalico.org/v2.4/usage/troubleshooting/