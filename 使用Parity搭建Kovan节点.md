# 使用Parity搭建Kovan节点（CentOS)

## 下载Parity镜像

```bash
docker pull parity/parity:stable
```

## 命令行参数

```bash
docker run -ti --name help parity/parity:stable --help
```
## 启动
```bash
docker run -ti -d -p 0.0.0.0:8545:8545 -p 0.0.0.0:8546:8546 --name kovan parity/parity:stable --chain kovan --jsonrpc-interface all --jsonrpc-hosts all --ws-apis all --ws-origins all --ws-hosts all
```