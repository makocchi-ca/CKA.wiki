

### binary
```bash
wget https://dl.k8s.io/v1.6.2/kubernetes-server-linux-amd64.tar.gz
gzip -dc kubernetes-server-linux-amd64.tar.gz | tar xvf -
mkdir -p /opt/kubernetes/{bin,cert}
for x in kube-apiserver kube-controller-manager kubelet kube-proxy kube-scheduler; do cp kubernetes/server/bin/${x} /opt/kubernetes/bin/.; chmod 755 /opt/kubernetes/bin/${x} ; done
```

### SSL

```bash
mkdir -p /var/tmp/ssl
cd /var/tmp/ssl
wget https://pkg.cfssl.org/R1.2/cfssl_linux-amd64
wget https://pkg.cfssl.org/R1.2/cfssljson_linux-amd64
mv cfssljson_linux-amd64 cfssljson
mv cfssl_linux-amd64 cfssl
chmod 755 cfssl cfssljson

echo '{"CN":"CA","key":{"algo":"rsa","size":2048}}' | ./cfssl gencert -initca - | ./cfssljson -bare ca -
echo '{"signing":{"default":{"expiry":"43800h","usages":["signing","key encipherment","server auth","client auth"]}}}' > ca-config.json

export ADDRESS=kubernetes,kubernetes.default.svc.cluster.local,10.8.2.15
export NAME=server
echo '{"CN":"'$NAME'","hosts":[""],"key":{"algo":"rsa","size":2048}}' | ./cfssl gencert -config=ca-config.json -ca=ca.pem -ca-key=ca-key.pem -hostname="$ADDRESS" - | ./cfssljson -bare $NAME
```

### etcd

```bash
wget https://storage.googleapis.com/etcd/v3.2.9/etcd-v3.2.9-linux-amd64.tar.gz
gzip -dc etcd-v3.2.9-linux-amd64.tar.gz | tar xvf -
cp etcd-v3.2.9-linux-amd64/etcd /opt/kubernetes/bin/etcd

cat <<EOF>/etc/systemd/system/etcd.service
[Unit]
Description=Etcd Server
After=network.target
After=network-online.target
Wants=network-online.target

[Service]
Type=notify
EnvironmentFile=-/etc/default/etcd
User=root
# set GOMAXPROCS to number of processors
ExecStart=/bin/bash -c "GOMAXPROCS=$(nproc) /opt/kubernetes/bin/etcd"
Restart=on-failure
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF

echo "ETCD_LISTEN_CLIENT_URLS=http://0.0.0.0:2379" >> /etc/default/etcd
echo "ETCD_ADVERTISE_CLIENT_URLS=http://127.0.0.1:2379" >> /etc/default/etcd

systemctl daemon-reload
systemctl enable etcd
systemctl restart etcd
```

### docker

```bash
apt-get install docker.io
systemctl enable docker
systemctl restart docker
```

### /opt/kubernetes/kubernetes.conf

```bash
cat <<EOF>/opt/kubernetes/kubernetes.conf
apiVersion: v1
clusters:
- cluster:
    server: https://10.8.2.15:6443
    certificate-authority: /opt/kubernetes/cert/ca.pem
  name: kubernetes
contexts:
- context:
    cluster: kubernetes
    user: admin
  name: admin@kubernetes
users:
- name: admin
  user:
    client-certificate: /opt/kubernetes/cert/server.pem
    client-key: /opt/kubernetes/cert/server-key.pem
current-context: admin@kubernetes
kind: Config
preferences: {}
EOF
```

### kube-apiserver

```bash
export ETCD=http://10.8.2.15:2379
```

```bash
mkdir -p /var/log/kube-apiserver

cat <<EOF>/etc/systemd/system/kube-apiserver.service
[Unit]
Description=kube-apiserver
Documentation=http://kubernetes.io/docs/
After=docker.service
Wants=docker.service

[Service]
ExecStart=/opt/kubernetes/bin/kube-apiserver --secure-port=6443 --log-dir /var/log/kube-apiserver  --etcd-servers=${ETCD} --v=2 --service-cluster-ip-range=10.96.0.0/12 --service-cluster-ip-range=10.254.0.0/16 --logtostderr=false --tls-cert-file=/opt/kubernetes/cert/server.pem --tls-private-key-file=/opt/kubernetes/cert/server-key.pem --client-ca-file=/opt/kubernetes/cert/ca.pem --admission-control=NamespaceLifecycle,LimitRanger,ServiceAccount,PersistentVolumeLabel,DefaultStorageClass,ResourceQuota,DefaultTolerationSeconds --service-account-key-file=/opt/kubernetes/cert/server-key.pem  

ExecReload=/bin/kill -HUP \$MAINPID

KillMode=process
Restart=always
StartLimitInterval=0
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable kube-apiserver
systemctl restart kube-apiserver
```

### kube-controll-manager

```bash
mkdir -p /var/log/kube-controller-manager

cat <<EOF>/etc/systemd/system/kube-controller-manager.service
[Unit]
Description=kube-controller-manager
Documentation=http://kubernetes.io/docs/
After=docker.service
Wants=docker.service

[Service]
ExecStart=/opt/kubernetes/bin/kube-controller-manager --kubeconfig /opt/kubernetes/kubernetes.conf --log-dir /var/log/kube-controller-manager --v=2 --service-cluster-ip-range=10.96.0.0/12 --logtostderr=false --service-account-private-key-file=/opt/kubernetes/cert/server-key.pem --root-ca-file=/opt/kubernetes/cert/ca.pem
ExecReload=/bin/kill -HUP \$MAINPID

KillMode=process
Restart=always
StartLimitInterval=0
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable kube-controller-manager
systemctl restart kube-controller-manager
```

### kube-scheduler

```bash
mkdir -p /var/log/kube-scheduler

cat <<EOF>/etc/systemd/system/kube-scheduler.service
[Unit]
Description=kube-scheduler
Documentation=http://kubernetes.io/docs/
After=docker.service
Wants=docker.service

[Service]
ExecStart=/opt/kubernetes/bin/kube-scheduler --kubeconfig /opt/kubernetes/kubernetes.conf --log-dir /var/log/kube-scheduler --v=2 --logtostderr=false
ExecReload=/bin/kill -HUP \$MAINPID

KillMode=process
Restart=always
StartLimitInterval=0
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable kube-scheduler
systemctl restart kube-scheduler
```

### flannel

(on master)
```bash
cat << _EOF_ > /tmp/flannel-config.json
{
 "Network": "10.100.0.0/16",
 "SubnetLen": 24,
 "SubnetMin": "10.100.50.0",
 "SubnetMax": "10.100.199.0",
 "Backend": {
   "Type": "vxlan",
   "VNI": 1
 }
}
_EOF_

cat /tmp/flannel-config.json | etcdctl set /coreos.com/network/config
```

```bash
cat << 'EOF' > /etc/cni/net.d/flannel.conf
{
    "name": "podnet",
    "type": "flannel",
    "delegate": {
        "isDefaultGateway": true
    }
}
EOF

mkdir -p /opt/cni/bin
cd /opt/cni/bin
wget https://github.com/containernetworking/cni/releases/download/v0.6.0/cni-amd64-v0.6.0.tgz
wget https://github.com/containernetworking/plugins/releases/download/v0.6.0/cni-plugins-amd64-v0.6.0.tgz
gzip -dc cni-amd64-v0.6.0.tgz | tar xvf -
gzip -dc cni-plugins-amd64-v0.6.0.tgz | tar xvf -

cd /var/tmp
wget https://github.com/coreos/flannel/releases/download/v0.9.0/flannel-v0.9.0-linux-amd64.tar.gz
gzip -dc flannel-v0.9.0-linux-amd64.tar.gz | tar xvf -
cp flanneld mk-docker-opts.sh /opt/kubernetes/bin/.

cat <<EOF>/etc/systemd/system/flanneld.service
[Unit]
Description=Flanneld overlay address etcd agent
After=network.target
After=network-online.target
Wants=network-online.target
After=etcd.service
Before=docker.service

[Service]
Type=notify
ExecStart=/opt/kubernetes/bin/flanneld -etcd-endpoints=${ETCD} -kubeconfig-file=/opt/kubernetes/kubernetes.conf 
ExecStartPost=/opt/kubernetes/bin/mk-docker-opts.sh -k DOCKER_NETWORK_OPTIONS -d /run/flannel/docker
Restart=on-failure

[Install]
WantedBy=multi-user.target
RequiredBy=docker.service
EOF

systemctl daemon-reload
systemctl enable flanneld
systemctl restart flanneld
```

### kubelet

```bash
mkdir -p /var/log/kubelet
mkdir -p /etc/cni/net.d

cat <<EOF>/etc/systemd/system/kubelet.service
[Unit]
Description=kubelet
Documentation=http://kubernetes.io/docs/
After=docker.service
Wants=docker.service

[Service]
ExecStart=/opt/kubernetes/bin/kubelet --kubeconfig /opt/kubernetes/kubernetes.conf --log-dir /var/log/kubelet --v=2 --logtostderr=false --network-plugin=cni --cni-conf-dir=/etc/cni/net.d --cni-bin-dir=/opt/cni/bin --register-node=true --require-kubeconfig=true
ExecReload=/bin/kill -HUP \$MAINPID

KillMode=process
Restart=always
StartLimitInterval=0
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable kubelet
systemctl restart kubelet
```

### kube-proxy

```bash
mkdir -p /var/log/kube-proxy

cat <<EOF>/etc/systemd/system/kube-proxy.service
[Unit]
Description=kube-proxy
Documentation=http://kubernetes.io/docs/
After=docker.service
Wants=docker.service

[Service]
ExecStart=/opt/kubernetes/bin/kube-proxy --kubeconfig /opt/kubernetes/kubernetes.conf --log-dir /var/log/kube-proxy --v=2 --logtostderr=false --cluster-cidr=10.96.0.0/12 --proxy-mode=iptables
ExecReload=/bin/kill -HUP \$MAINPID

KillMode=process
Restart=always
StartLimitInterval=0
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable kube-proxy
systemctl restart kube-proxy
```