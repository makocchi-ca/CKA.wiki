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

```
# Create files containing the username and password:
echo -n "admin" > ./username.txt
echo -n "1f2d1e2e67df" > ./password.txt

# Package these files into secrets:
kubectl create secret generic user --from-file=./username.txt
kubectl create secret generic pass --from-file=./password.txt
```

- mode 0400 `256`
- mode 0600 `384`
- mode 0777 `511`

# Liveness and Readiness Probes

- https://v1-6.docs.kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-probes/

# Init Container

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-demo
spec:
  containers:
  - name: nginx
    image: nginx
    ports:
    - containerPort: 80
    volumeMounts:
    - name: workdir
      mountPath: /usr/share/nginx/html
  # These containers are run during pod initialization
  initContainers:
  - name: install
    image: busybox
    command:
    - wget
    - "-O"
    - "/work-dir/index.html"
    - http://kubernetes.io
    volumeMounts:
    - name: workdir
      mountPath: "/work-dir"
  dnsPolicy: Default
  volumes:
  - name: workdir
    emptyDir: {}
```

# Job

- https://v1-6.docs.kubernetes.io/docs/tasks/job/parallel-processing-expansion/

# DNS

- https://v1-6.docs.kubernetes.io/docs/concepts/services-networking/dns-pod-service/

# Ingress

- https://v1-6.docs.kubernetes.io/docs/concepts/services-networking/ingress/

```yaml
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  annotations:
    ingress.kubernetes.io/rewrite-target: /
  name: rewrite
  namespace: default
spec:
  rules:
  - host: rewrite.bar.com
    http:
      paths:
      - backend:
          serviceName: nginx
          servicePort: 80
        path: /something
---
kind: Deployment
apiVersion: extensions/v1beta1
metadata:
  name: ingress-nginx
  labels:
    k8s-addon: ingress-nginx.addons.k8s.io
spec:
  replicas: 1
  template:
    metadata:
      labels:
        app: ingress-nginx
        k8s-addon: ingress-nginx.addons.k8s.io
    spec:
      terminationGracePeriodSeconds: 60
      containers:
      - image: gcr.io/google_containers/nginx-ingress-controller:0.9.0-beta.13
        name: ingress-nginx
        imagePullPolicy: Always
        volumeMounts:
        - mountPath: /etc/kubernetes
          name: kubeconfig
        ports:
          - name: http
            containerPort: 80
            protocol: TCP
          - name: https
            containerPort: 443
            protocol: TCP
        livenessProbe:
          httpGet:
            path: /healthz
            port: 10254
            scheme: HTTP
          initialDelaySeconds: 30
          timeoutSeconds: 5
        env:
          - name: POD_NAME
            valueFrom:
              fieldRef:
                fieldPath: metadata.name
          - name: POD_NAMESPACE
            valueFrom:
              fieldRef:
                fieldPath: metadata.namespace
        args:
        - /nginx-ingress-controller
        - --default-backend-service=$(POD_NAMESPACE)/nginx-default-backend
        - --configmap=$(POD_NAMESPACE)/ingress-nginx
        - --kubeconfig=/etc/kubernetes/kubernetes.conf
      volumes:
      - name: "kubeconfig"
        hostPath:
          path: "/etc/kubernetes/"
---
kind: Deployment
apiVersion: extensions/v1beta1
metadata:
  name: nginx-default-backend
  labels:
    k8s-addon: ingress-nginx.addons.k8s.io
spec:
  replicas: 1
  template:
    metadata:
      labels:
        k8s-addon: ingress-nginx.addons.k8s.io
        app: nginx-default-backend
    spec:
      terminationGracePeriodSeconds: 60
      containers:
      - name: default-http-backend
        image: gcr.io/google_containers/defaultbackend:1.0
        livenessProbe:
          httpGet:
            path: /healthz
            port: 8080
            scheme: HTTP
          initialDelaySeconds: 30
          timeoutSeconds: 5
        resources:
          limits:
            cpu: 10m
            memory: 20Mi
          requests:
            cpu: 10m
            memory: 20Mi
        ports:
        - name: http
          containerPort: 8080
          protocol: TCP
---
kind: ConfigMap
apiVersion: v1
metadata:
  name: ingress-nginx
  labels:
    k8s-addon: ingress-nginx.addons.k8s.io
---
kind: Service
apiVersion: v1
metadata:
  name: nginx-default-backend
  labels:
    k8s-addon: ingress-nginx.addons.k8s.io
spec:
  ports:
  - port: 80
    targetPort: http
  selector:
    app: nginx-default-backend
```

# Network policy
- https://v1-6.docs.kubernetes.io/docs/tasks/administer-cluster/declare-network-policy/
- https://v1-6.docs.kubernetes.io/docs/concepts/services-networking/network-policies/

# Volume

## non persistent

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: redis
spec:
  containers:
  - name: redis
    image: redis
    volumeMounts:
    - name: redis-storage
      mountPath: /data/redis
  volumes:
  - name: redis-storage
    emptyDir: {}
```

## hostPath

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hostp
spec:
  containers:
  - name: hostp
    image: nginx
    volumeMounts:
    - name: hostvol
      mountPath: /data
  volumes:
  - name: hostvol
    hostPath:
      path: /data
```


# debug service

- https://v1-6.docs.kubernetes.io/docs/tasks/debug-application-cluster/debug-service/

# ETCD

## snapshot

`ETCDCTL_API=3 etcdctl --endpoints http://127.0.0.1:2379 snapshot save snapshot.db`

also

```
   --cert-file value                identify HTTPS client using this SSL certificate file
   --key-file value                 identify HTTPS client using this SSL key file
   --ca-file value                  verify certificates of HTTPS-enabled servers using this CA bundle
```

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

# kubectl custom columns

```
$ cat kubectl-nodeip.txt
NAME          VERSION                         NODE-IP                      ROLE                             ALLOCATABLE-CPU         ALLOCATABLE-MEMORY         OS-IMAGE                 KERNEL-VERSION                 READY
metadata.name .status.nodeInfo.kubeletVersion .status.addresses[0].address metadata.labels.ake-cluster/role .status.allocatable.cpu .status.allocatable.memory .status.nodeInfo.osImage .status.nodeInfo.kernelVersion {.status.conditions[?(@.type=="Ready")].reason}

alias kubeinfo='kubectl get nodes -o custom-columns-file=/etc/kubernetes/kubectl-nodeip.txt'
```

# run busybox

`kubectl run busybox --rm -ti --image=busybox /bin/sh`


# other docs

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

