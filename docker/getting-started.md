# Docker：第一个容器

```bash
docker run -d --name web -p 8080:80 nginx   # 后台跑一个 nginx
docker ps                                    # 看正在跑的容器
curl http://localhost:8080                   # 访问它
docker stop web && docker rm web             # 停掉并删掉
```

- `-d` 后台跑，`-p 宿主机:容器` 映射端口，`--name` 起名字。
- 第一次 `run` 会先拉镜像，慢是正常的，之后就用本地缓存。
- 容器删了里面的数据就没了，要持久化用 `-v` 挂目录或 volume。
