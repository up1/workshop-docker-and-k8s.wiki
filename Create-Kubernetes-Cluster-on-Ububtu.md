## Steps
* ติดตั้ง Docker และ Kubernetes ในทุก ๆ  node ทั้ง Master และ Worker node
* สร้าง Master node และ Cluster
* สร้าง Worker node และทำการ join เข้า Cluster

## 1. ติดตั้ง Docker บน Ubuntu
* [Reference](https://docs.docker.com/engine/install/ubuntu/)

Check docker
```
$docker version
```

## 2. ติดตั้ง Kubernetes บน Ubuntu

Pre-installation
```
$sudo swapoff -a
$sudo vi /etc/fstab  

#/swap.img  none    swap    sw  0    0 

$sudo apt-get update
$sudo apt install -y apt-transport-https

$curl -s \
    https://packages.cloud.google.com/apt/doc/apt-key.gpg |\
    sudo apt-key add -

$sudo touch /etc/apt/sources.list.d/kubernetes.list
$echo \
    "deb http://apt.kubernetes.io/ kubernetes-xenial main" |\
    sudo tee -a /etc/apt/sources.list.d/kubernetes.list

```

Installation
```
$sudo apt update   
$sudo apt install -y kubeadm  
```

Check
```
$kubeadm --help
$kubectl --help 
$kubelet --help

```