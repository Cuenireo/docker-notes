# Docker：inspect 看容器的元信息

```bash
docker inspect myapp                 # 全部信息（JSON，很长）
docker inspect -f '{{.State.Status}}' myapp  # 只看状态
docker inspect -f '{{.NetworkSettings.IPAddress}}' myapp  # 容器 IP
docker inspect -f '{{json .Mounts}}' myapp | python3 -m json.tool
```

- `inspect` 输出是 JSON，`-f` 用 Go 模板取字段，写脚本很好用。
- 查挂载、查 IP、查启动命令，`inspect` 比翻配置文件快。
- 镜像也能 inspect：`docker inspect nginx:1.25` 看层和配置。
