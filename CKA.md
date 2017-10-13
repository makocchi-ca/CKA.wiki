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

NAME                 VERSION   NODE-IP     ROLE      ALLOCATABLE-CPU   ALLOCATABLE-MEMORY   OS-IMAGE                KERNEL-VERSION               READY
hoge5-ake-m0iqzzca   v1.6.10   10.8.2.33   master    2                 3263408Ki            CentOS Linux 7 (Core)   3.10.0-514.26.2.el7.x86_64   KubeletReady
hoge5-ake-nhoyaca    v1.6.10   10.8.2.55   node      4                 6875816Ki            CentOS Linux 7 (Core)   3.10.0-514.26.2.el7.x86_64   KubeletReady
hoge5-ake-nifrruy    v1.6.10   10.8.2.15   node      4                 6875816Ki            CentOS Linux 7 (Core)   3.10.0-514.26.2.el7.x86_64   KubeletReady
hoge5-ake-nmzmwwe    v1.6.10   10.8.2.29   node      4                 6875816Ki            CentOS Linux 7 (Core)   3.10.0-514.26.2.el7.x86_64   KubeletReady

calico master 10.8.2.17
```

# run busybox

`kubectl run busybox --rm -ti --image=busybox /bin/sh`


# other docs

- bgp uses TCP port 179
- https://docs.projectcalico.org/v2.4/getting-started/kubernetes/installation/hosted/
- https://docs.projectcalico.org/v2.4/usage/configuration/bgp
- https://docs.projectcalico.org/v2.4/reference/cni-plugin/configuration
- https://docs.projectcalico.org/v2.4/reference/public-cloud/aws
- https://docs.projectcalico.org/v2.4/usage/troubleshooting/

# Appendix

- kublet
```
KUBELET_KUBECONFIG_ARGS='--kubeconfig=/etc/kubernetes/kubernetes.conf --require-kubeconfig=true --node-status-update-frequency=10s --feature-gates=ExperimentalCriticalPodAnnotation=true'
KUBELET_NETWORK_ARGS="--network-plugin=cni --cni-conf-dir=/etc/cni/net.d --cni-bin-dir=/opt/cni/bin"
KUBELET_DNS_ARGS='--hostname-override=hoge5-ake-m0iqzzca --cluster-dns=10.111.254.254 --cluster-domain=ake.local'
KUBELET_EXTRA_ARGS="--v=4 --cloud-provider=openstack --cloud-config=/etc/kubernetes/openstack.conf --allow-privileged"
KUBELET_LOG="--log-dir=/var/log/kubelet --logtostderr=false"
KUBELET_ROLE_ARGS='--register-node=true --register-with-taints=node-role.kubernetes.io/master=true:NoSchedule --node-labels=ake-cluster/role=master,ake-cluster/version=17.09.0'
KUBERNETES_LEAVE_HOST='hoge5-ake-m0iqzzca'
```

- kube-apiserver
```
KUBEAPI_EXTRA_ARGS='--v=2 --runtime-config=batch/v2alpha1=true --apiserver-count=1 --feature-gates=ExperimentalCriticalPodAnnotation=true'
KUBEAPI_BIND_ADDRESS="--insecure-bind-address=127.0.0.1"

# recommended by https://kubernetes.io/docs/admin/admission-controllers/
KUBEAPI_ADMISSION_CTL="--admission-control=NamespaceLifecycle,LimitRanger,ServiceAccount,PersistentVolumeLabel,DefaultStorageClass,ResourceQuota,DefaultTolerationSeconds"
KUBEAPI_SVC_CLS_IP="--service-cluster-ip-range=10.96.0.0/12 --service-node-port-range=0-65535"
KUBEAPI_KEYS="--service-account-key-file=/etc/kubernetes/pki/apiserver-key.pem --client-ca-file=/etc/kubernetes/pki/ca.pem --tls-cert-file=/etc/kubernetes/pki/apiserver.pem --tls-private-key-file=/etc/kubernetes/pki/apiserver-key.pem"
KUBEAPI_OS_ARGS='--cloud-provider=openstack --cloud-config=/etc/kubernetes/openstack.conf --authorization-mode=ABAC,RBAC --authorization-policy-file=/etc/kubernetes/policy.jsonl --experimental-keystone-url=https://openstack-izanami.cyberagent.io:5555/v2.0'
KUBEAPI_SECURITY="--secure-port=443 --allow-privileged"
KUBEAPI_ETCD='--etcd-servers=http://10.8.2.33:2379'
KUBEAPI_LOG="--log-dir=/var/log/kube-apiserver --logtostderr=false"
```

- kube-controller-manager
```
KUBECONTMNG_EXTRA_ARGS='--v=2 --node-monitor-period=10s --pod-eviction-timeout=10s --node-monitor-grace-period=40s --root-ca-file=/etc/kubernetes/pki/ca.pem --feature-gates=ExperimentalCriticalPodAnnotation=true'
KUBECONTMNG_ADDR='--address=0.0.0.0 --leader-elect --kubeconfig=/etc/kubernetes/kubernetes.conf'
KUBECONTMNG_CLUSTER='--cluster-cidr=10.96.0.0/12 --cluster-name=hoge5'
KUBECONTMNG_INSECURE="--insecure-experimental-approve-all-kubelet-csrs-for-group=system:kubelet-bootstrap"
KUBECONTMNG_SVCKEY="--service-account-private-key-file=/etc/kubernetes/pki/apiserver-key.pem"
KUBECONTMNG_OS_ARGS="--cloud-provider=openstack --cloud-config=/etc/kubernetes/openstack.conf"
KUBECONTMNG_LOG="--log-dir=/var/log/kube-controller-manager --logtostderr=false"
```

- kube-scheduler
```
KUBESCHEDULER_EXTRA_ARGS='--v=2 --leader-elect --kubeconfig=/etc/kubernetes/kubernetes.conf --feature-gates=ExperimentalCriticalPodAnnotation=true'
KUBESCHEDULER_ADDR="--address=0.0.0.0"
KUBESCHEDULER_LOG="--log-dir=/var/log/kube-scheduler --logtostderr=false"
```

- kube-proxy
```
KUBEPROXY_EXTRA_ARGS='--v=2 --cluster-cidr=10.96.0.0/12 --hostname-override=hoge5-ake-m0iqzzca --feature-gates=ExperimentalCriticalPodAnnotation=true'
KUBEPROXY_CONFIG='--kubeconfig=/etc/kubernetes/kubernetes.conf'
KUBEPROXY_LOG="--log-dir=/var/log/kube-proxy --logtostderr=false"
```

