# 部署

## 阿里云全新部署（CentOS 7.4 64位）

1. 安装Go
下载Go安装包，具体版本参考<https://golang.org/dl/>
```bash
wget https://dl.google.com/go/go1.12.3.linux-amd64.tar.gz
tar -C /usr/local -xzf go$VERSION.$OS-$ARCH.tar.gz
```
设置环境变量
```shell
# /etc/profile
export PATH=$PATH:/usr/local/go/bin
```
```shell
# ~/.bash_profile
export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin
```