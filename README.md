个人主页 Docker 部署实践
本项目是个人简介静态网页的 Docker 部署实践作业。通过本项目，我完成了从编写 HTML、构建单容器镜像，到使用 Docker Compose 构建反向代理双容器的完整流程。
运行方式方式一：单容器运行
bash
 1. 构建镜像
docker build -t my-page:v1 .
 2. 运行容器 (注：作业要求的 123456 端口超出 TCP 端口合法上限 65535，因此改用 12312)

docker run -d -p 12312:80 --name mypage-container my-page:v1
1. Dockerfile 里需要哪些指令？每一行分别做什么？

· FROM nginx:1.27-alpine：指定基础镜像，使用 Alpine 版本的 Nginx 1.27。
· COPY index.html /usr/share/nginx/html/index.html：将宿主机的网页文件复制到容器内 Nginx 的默认网页目录下。
· EXPOSE 80：声明容器内部监听的端口是 80。

2. 为什么选 nginx 作为基础镜像？页面文件应该放进容器里的哪个目录？
选 nginx 是因为它是高性能的静态 Web 服务器，轻量且稳定。页面文件应该放在 /usr/share/nginx/html/ 目录下。

3. EXPOSE 声明的端口，和运行时把端口映射到宿主机，有什么区别？
EXPOSE 只是声明容器打算使用哪个端口，属于“元数据”提示，不会真正暴露给宿主机。运行时使用 -p 宿主端口:容器端口 才会真正在宿主机和容器之间建立端口映射，让外部可以访问。

4. 修改页面后为什么要重新构建镜像？只重启容器行不行？
不行。镜像构建完成后，内部的网页文件是只读的静态快照。修改宿主机上的文件不会改变已经生成的镜像。必须重新执行 docker build 将新文件打包进新镜像，再用新镜像启动新容器才能生效。

5. Dockerfile 里的 ENV 是什么？如何指定环境变量？什么情况下需要设置环境变量？
ENV 用于在镜像中设置环境变量。语法是 ENV KEY=value。当应用需要动态配置（如数据库地址、密码、运行环境）且不希望硬编码在代码里时，需要设置环境变量。

1. nginx:1.27-alpine 和 nginx:latest 有什么区别？
latest 是浮动标签，每次拉取可能得到不同版本的 Nginx，容易导致构建结果不可复现。1.27-alpine 是固定版本，保证每次构建的环境一致。

2. alpine、slim、bookworm 这些后缀代表什么？

 alpine：基于 Alpine Linux，体积极小，启动快。
 slim：基于 Debian，是精简版，去除了不常用的工具，体积适中。
 bookworm：Debian 12 的代号，代表完整的 Debian 环境，兼容性最好但体积最大。

3. library/nginx 和 bitnami/nginx 不同命名空间下的镜像有什么区别？
library/nginx 是 Docker 官方维护的基础镜像，最纯净、标准；bitnami/nginx 是第三方公司构建的，可能修改了默认配置或预装了额外工具。

1. docker-compose 是什么？和手动起单个容器相比有什么好处？
它是用于定义和运行多容器 Docker 应用程序的工具。好处是可以把复杂的启动参数固化在 yml 文件中，一条命令就能按顺序启动、停止、管理多个相关联的容器。

2. Compose 文件里怎么定义两个服务？哪个服务需要发布端口？
在 services 下定义 web 和 proxy 两个服务。只有 proxy 服务需要发布端口（如 12312:80），因为它负责接收外部流量。

3. proxy 如何用服务名访问 web？为什么 web 不需要发布端口？
Compose 启动时会在内部创建一个默认的桥接网络，并将 web 和 proxy 加入该网络。内部 Docker DNS 会自动将服务名 web 解析为对应的容器 IP。web 只需在内部网络中被 proxy 访问，不需要暴露给宿主机。

4. 两个容器默认在什么网络里？服务名是怎么解析成 IP 的？
默认在 项目名_default 的桥接网络里。由 Docker 内部的 DNS 服务器负责将服务名解析成容器的内部 IP 地址。

5. depends_on 能保证 web 已经准备好接收请求吗？
不能。depends_on 只能保证容器的启动顺序，但不能保证 web 容器内部的应用已经完全启动并处于可接收请求的状态。如果需要严格保证，需要结合 healthcheck 健康检查机制。

注意：原作业要求访问 localhost:123456，但 TCP 端口最大合法值为 65535，123456 属于非法端口。因此在实际部署中，我将宿主机端口映射调整为合法的 12312，并通过 http://localhost:12312 成功访问。




