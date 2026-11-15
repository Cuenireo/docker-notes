# Docker：Dockerfile 的四个基本指令

```dockerfile
FROM python:3.12-slim   # 基础镜像
WORKDIR /app            # 工作目录
COPY . .                # 把源码拷进去
RUN pip install -r requirements.txt  # 构建时执行
CMD ["python", "app.py"] # 容器启动时执行
```

- `RUN` 是构建时执行（装依赖），`CMD` 是启动时执行（跑程序）。
- 每一行是一个层，变化慢的放前面（依赖安装），变化快的放后面（源码）。
- `.dockerignore` 和 `.gitignore` 一样重要，别把无关文件打进镜像。
