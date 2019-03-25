## Configure DNS Resolution with DNSMASQ

Steps to be carried out on master and node1

```
yum install -y dnsmasq bind-utils
hostname
cp /etc/dnsmasq.conf /etc/dnsmasq.conf.orig
vi /etc/dnsmasq.conf
address=/ocp.master.zoomer/<master node IP>
resolv-file=/etc/resolv.dnsmasq
:x
vim /etc/resolv.dnsmasq
nameserver <gateway IP>
:x
vim /etc/resolv.conf
search zoomer
nameserver 127.0.0.1
:x
systemctl stop firewalld && systemctl disable firewalld
systemctl enable dnsmasq && systemctl start dnsmasq
vim /etc/hosts
<ip master> master master.zoomer
<ip node1> node1 node1.zoomer
:x

```

Test

```
host $(hostname)
ping -c1 test.ocp.master.zoomer
ping -c1 www.google.com
```


## Configuring Docker For OpenShift Container Platform

On master
```
ssh root@192.168.11.185
ssh-keygen -f /root/.ssh/id_rsa -t rsa -N ''
ll .ssh/
ssh-copy-id master.zoomer
ssh-copy-id root@node1
ssh root@node1
exit
```

On node1
```
ssh root@192.168.11.141
ssh-keygen -f /root/.ssh/id_rsa -t rsa -N ''
ll .ssh/
ssh-copy-id root@master
ssh root@master
exit
```

Setup docker on master and node1
```
yum -y install docker
cp /etc/sysconfig/docker-storage-setup /etc/sysconfig/docker-storage-setup.orig
vim /etc/sysconfig/docker-storage-setup
DEVS=vdb
VG=docker-vg
:x
lvmconf --disable-cluster
clear
docker-storage-setup
```
Confirm
```
lvs
cat /etc/sysconfig/docker-storage
```
Enable and start docker
```
systemctl enable docker
systemctl start docker
```


## Installing OpenShift with atomic-openshift-installer

On master and node1
- Install ansible 2.6.5
```
yum remove ansible -y
yum install -y python-pip python-devel python
/usr/bin/pip install pip --upgrade
pip install ansible==2.6.5
```
- Install remaining pre-requisites
```
yum -y install bridge-utils bind-utils git iptables-services net-tools wget pyOpenSSL
yum -y install centos-release-openshift-origin39 centos-release-paas-common
wget http://download-ib01.fedoraproject.org/pub/epel/7/x86_64/Packages/p/python2-click-6.7-7.el7.noarch.rpm
rpm -ivh python2-click-6.7-7.el7.noarch.rpm 
yum -y install epel-release
yum -y install atomic-openshift-utils

```

On master
```
vi /etc/yum.conf
exclude= docker*1.20* docker*1.19* docker*1.18* docker*1.17* docker*1.16* docker*1.15* docker*1.14*
:x
yum -y install openshift-ansible 
vi /etc/ansible/hosts
[OSEv3:children]
masters
nodes
etcd

[OSEv3:vars]
# admin user created in previous section
ansible_ssh_user=root
ansible_become=true
openshift_deployment_type=origin
openshift_disable_check=memory_availability

# use HTPasswd for authentication
openshift_master_identity_providers=[{'name': 'htpasswd_auth', 'login': 'true', 'challenge': 'true', 'kind': 'HTPasswdPasswordIdentityProvider'}]

# define default sub-domain for Master node
openshift_master_default_subdomain=ocp.master.zoomer

# allow unencrypted connection within cluster
openshift_docker_insecure_registries=172.30.0.0/16

[masters]
master.zoomer openshift_schedulable=true containerized=false

[etcd]
master.zoomer

[nodes]
master.zoomer openshift_node_group_name='node-config-master-infra'
node1.zoomer openshift_node_group_name='node-config-compute'
:x

ansible-playbook /usr/share/ansible/openshift-ansible/playbooks/prerequisites.yml

PLAY RECAP *******************************************************************************************************************************************
localhost                  : ok=11   changed=0    unreachable=0    failed=0   
master.zoomer              : ok=83   changed=19   unreachable=0    failed=0   
node1.zoomer               : ok=57   changed=15   unreachable=0    failed=0   


INSTALLER STATUS *************************************************************************************************************************************
Initialization  : Complete (0:02:55)

systemctl enable NetworkManager
systemctl start NetworkManager

ansible-playbook /usr/share/ansible/openshift-ansible/playbooks/deploy_cluster.yml

NO MORE HOSTS LEFT ***********************************************************************************************************************************
	to retry, use: --limit @/usr/share/ansible/openshift-ansible/playbooks/deploy_cluster.retry

PLAY RECAP *******************************************************************************************************************************************
localhost                  : ok=11   changed=0    unreachable=0    failed=0   
master.zoomer              : ok=311  changed=137  unreachable=0    failed=1   
node1.zoomer               : ok=107  changed=50   unreachable=0    failed=0   


INSTALLER STATUS *************************************************************************************************************************************
Initialization              : Complete (0:01:38)
Health Check                : Complete (0:01:36)
Node Bootstrap Preparation  : Complete (0:11:08)
etcd Install                : Complete (0:03:03)
Master Install              : In Progress (0:39:53)
	This phase can be restarted by running: playbooks/openshift-master/config.yml


Failure summary:


  1. Hosts:    master.zoomer
     Play:     Configure masters
     Task:     Wait for all control plane pods to become ready
     Message:  All items completed


```
Requirements
- removed dnsmasq config from /etc/resolv.conf and re-ran deploy-cluster.yml to get install to work
- reran failed compenent as below

```
ansible-playbook /usr/share/ansible/openshift-ansible/playbooks/openshift-master/config.yml
.
.
TASK [Set Master install 'Complete'] *****************************************************************************************************************
ok: [master.zoomer]

PLAY RECAP *******************************************************************************************************************************************
localhost                  : ok=11   changed=0    unreachable=0    failed=0   
master.zoomer              : ok=301  changed=90   unreachable=0    failed=0   
node1.zoomer               : ok=16   changed=1    unreachable=0    failed=0   


INSTALLER STATUS *************************************************************************************************************************************
Initialization  : Complete (0:00:33)
Master Install  : Complete (0:05:33)
```

Misfit
- Need more RAM

Check
```
systemctl status | grep openshift
oc whoami
oc get pods
oc get nodes
```
Re-add exclusions
(get a list of these)