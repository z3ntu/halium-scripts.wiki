**These commands were used to configure a fresh Ubuntu 14.04 install. It can be used as a reference for other Ubuntu versions.**

## Install Docker
###commands### see https://docs.docker.com/engine/installation/linux/ubuntu/

## Configure jenkins user
```
useradd -m jenkins
mkdir /home/jenkins/.ssh/
echo "ssh-rsa SSH PUBLIC KEY OF JENKINS HOST jenkins@jenkins" > /home/jenkins/.ssh/authorized_keys
chown -R jenkins:jenkins /home/jenkins/
```
## Install Java 8
```
add-apt-repository ppa:openjdk-r/ppa
apt-get update
apt-get install openjdk-8-jre-headless
```
## Install dependencies
```
curl https://storage.googleapis.com/git-repo-downloads/repo > /usr/local/bin/repo
chmod +x /usr/local/bin/repo
```
## Set up the source tree
```
mkdir -p /build/halium/android
git clone https://github.com/z3ntu/halium-scripts.git /build/halium/scripts -b python34
cd /build/halium/android
repo init -u https://github.com/Halium/android -b halium-5.1
```
## Finish setup
```
git clone https://github.com/z3ntu/local_manifests /build/halium/android/.repo/local_manifests
chown -R jenkins:jenkins /build/halium/android/
mkdir -p /build/halium/out
chown -R jenkins:jenkins /build/halium/out
gpasswd -a jenkins docker
```