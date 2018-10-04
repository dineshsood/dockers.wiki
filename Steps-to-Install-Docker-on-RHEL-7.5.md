1. sudo yum update -y

2. sudo yum install -y yum-utils device-mapper-persistent-data lvm2

3. sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

4. sudo yum install -y http://mirror.centos.org/centos/7/extras/x86_64/Packages/container-selinux-2.55-1.el7.noarch.rpm

5. sudo yum install docker-ce

6. sudo usermod -a -G docker ec2-user

7. sudo systemctl start docker

### To test
sudo docker run hello-world

## Steps to Install Docker Compose on RHEL 7.5
[install-compose](https://docs.docker.com/compose/install/#install-compose)
To ensure you have the latest version, check the above install-compose link.
1. sudo curl -L "https://github.com/docker/compose/releases/download/1.22.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
2. sudo chmod +x /usr/local/bin/docker-compose
3. sudo usermod -a -G docker-compose ec2-user
4. docker-compose --version