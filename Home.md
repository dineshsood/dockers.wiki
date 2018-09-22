## Steps to Install Docker on RHEL 7.5

1. sudo yum update -y

2. sudo yum install -y yum-utils device-mapper-persistent-data lvm2

3. sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

4. sudo yum install -y http://mirror.centos.org/centos/7/extras/x86_64/Packages/container-selinux-2.55-1.el7.noarch.rpm

5. sudo yum install docker-ce

6. sudo systemctl start docker

### To test
sudo docker run hello-world