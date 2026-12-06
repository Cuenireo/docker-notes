# Docker：prune 清理，磁盘满了先想它

```bash
docker container prune   # 删已停止的容器
docker image prune       # 删悬空镜像
docker volume prune      # 删没被用的 volume（小心数据！）
docker system prune      # 上面三个一起清
docker system prune -a   # 连没被容器用的镜像也清
docker system df         # 先看各项占了多少
```

- `docker system df` 先看，再决定清哪项，别上来就 `-a`。
- `volume prune` 会删数据，跑之前确认没有重要数据只存在 volume 里。
- CI 机器上定期跑 `docker system prune -f`，省得磁盘半夜报警。
