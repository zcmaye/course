# Docker 概述

![在这里插入图片描述](./assets/format,png#pic_center.png)

## 为什么需要Docker

### 部署程序面临的问题

部署引用程序可能会面临着如下一些问题。

#### 1. 环境一致性问题

**开发场景**：

- 开发环境："在我电脑上是好的啊！"
- 测试环境：测试人员发现 bug
- 生产环境：运维部署时各种报错

**根本原因**：操作系统版本、依赖库版本、环境变量等差异

#### 2. 依赖冲突

- 应用 A 需要 Python 2.7
- 应用 B 需要 Python 3.8
- 应用 C 需要特定版本的 Node.js，在同一台服务器上部署时会产生冲突

#### 3. 资源隔离

传统部署方式难以实现：

- 精确的资源限制（CPU、内存）
- 完全的文件系统隔离
- 网络端口管理

### 没有Docker之前部署

在没有docker之前，我们需要手动解决上述所有问题，主要有两个方式。

**1. 物理机直接部署**

直接在物理机上部署，面临着环境污染、依赖冲突、难以迁移等问题。

**2. 虚拟机部署**

也可以通过虚拟机来部署，同一台物理机可以安装多态虚拟机，以实现隔离，不同的引用程序可以有不同的依赖。

> VMware/VirtualBox -> 安装完整OS -> 部署应用

**优点**：

- 环境隔离性好
- 可以打包成镜像

**缺点**：

- 资源占用大（每个VM包含完整OS）
- 启动慢（分钟级）
- 性能开销大

### 拥有Docker之后部署

1.标准化：通过dockerfile脚本文件可以用统一的方式描述、构建、分发和运行应用程序。

2.一次构建到处运行：在任何支持 Docker 的环境都能运行

3.轻量级：与传统VM对比：

- **VM**：GB级，启动分钟级
- **Docker**：MB级，启动秒级

4.完整的生态系统：丰富的工具链和社区支持

## Docker 简介

**[Docker](https://www.docker.com/) 是一个开源的容器化平台**，允许开发者将应用程序及其所有依赖项打包到一个标准化的单元中，这个单元称为"容器"。

Docker提供了一个轻量级的虚拟化解决方案。由于运行在同一计算机上的所有容器共享同一个操作系统内核，避免了启动与维护虚拟机的开销。因此相比于传统的虚拟机，Docker容器更加轻便、快速、容易部署。使用Docker，开发者可以避免在两台计算机上运行效果不一致的问题，容器提供了一致的行为，进而使得应用程序在不同环境的计算机上有相同的运行效果。

## Docker原理

![image-20251009213217627](./assets/image-20251009213217627.png)



Client：操作Docker主机的客户端(命令行、Ui)

Docker Host：安装Docker的主机

+ Docker Daemon：**Docker 守护进程（dockerd）** 是 Docker 架构中的核心组件，是一个常驻后台的系统服务，负责管理 Docker 的所有核心操作。
+ Containers：**容器是镜像的运行实例**，包含运行中的应用程序及其运行环境。
+ Images：镜像，**镜像是只读的模板**，包含创建 Docker 容器所需的所有文件和配置信息。

Registry：镜像仓库，**镜像仓库是存储和分发 Docker 镜像的中心化服务**，类似于代码仓库（如 GitHub）但对于 Docker 镜像

+ 公共仓库：
  + Docker Hub(官方的)国内访问不了。
  + 可以使用国内其他镜像仓库(后面会介绍)。
+ 私有仓库：
  + 自建私有仓库
  + 云提供商仓库

# 安装Docker

## ubuntu

### 设置apt存储库

```shell
# 更新软件包索引（软件源列表）
sudo apt-get update
# 添加Docker的官方GPG密钥
sudo apt-get install ca-certificates curl
# 以 root 权限创建一个目录 /etc/apt/keyrings，并设置其权限为 0755
sudo install -m 0755 -d /etc/apt/keyrings
# 使用curl下载docker官方GPG秘钥
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
# 若果上面的报错，下载阿里云 Docker 密钥（替代官方）
sudo curl -fsSL https://mirrors.aliyun.com/docker-ce/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
# 给秘钥添加所有用户可读权限
sudo chmod a+r /etc/apt/keyrings/docker.asc

# 将存储库添加到Apt源：
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://mirrors.ustc.edu.cn/docker-ce/linux/ubuntu/ \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null  
# 再次更新软件包索引（软件源列表）
sudo apt-get update
```

### 安装Docker包

```shell
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 运行hello-world镜像来验证Docker是否安装成功

```shell
sudo docker run hello-world
```

> docker: Error response from daemon: Get "https://registry-1.docker.io/v2/": context deadline exceeded

本地是没有`hello-world`镜像的，docker会尝试从docker官方镜像仓库拉取，但是国内是访问不了的，所以需要配置国内镜像源。

```shell
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json << 'EOF'
{
	"registry-mirrors":[
		"https://docker.1ms.run",
		"https://docker.xuanyuan.me",
		"https://docker.m.daocloud.io",
		"https://docker-0.unsee.tech",
		"https://docker.1panel.live",
		"https://func.ink",
		"https://lispy.org",
		"https://docker.xiaogenban1993.com"
	]
}
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```

> 配置的镜像加速源在`/etc/docker/daemon.json`文件中，可以手动修改。

使用如下命令，查看所有镜像源：

```shell
docker info | grep -A 5 "Registry Mirrors"
```

**停止docker服务**

```shell
sudo systemctl stop docker
```

**开启docker服务并保持开机自启**

```shell
sudo systemctl enable docker --now
```


> 如果使用命令`sudo systemctl stop docker`停止docker，出现如下提示：`Stopping 'docker.service', but its triggering units are still active:docker.socket`。
>
> 1. 先使用命令`sudo systemctl stop docker.socket`停止socket服务
> 2. 再使用命令`sudo systemctl stop docker.service`停止docker服务
> 3. 最后运行命令`docker images`，出现这个提示`Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?`说明服务器已经停止！



# 镜像操作

> 启动一个nginx，并将他的首页改为自己的页面，发布出去。

## 搜索镜像

搜索Docker镜像是日常使用Docker时一项基础且重要的操作。接下来我们来学习搜索镜像的命令、技巧以及一些注意事项。

`docker search`命令允许你从仓库(默认为Docker Hub)查找镜像。其基本语法如下：

```shell
sudo docker search [nginx]
```

**值得注意的是**，国内访问不了Docker的官方镜像仓库，所以搜索会出现如下错误：

```css
Error response from daemon: Get "https://index.docker.io/v1/search?q=nginx&n=25": dial tcp 108.160.165.139:443: connect: connection refused   
```

此时，我们可以在搜索时加上国内镜像仓库域名：

```shell
sudo docker search docker.1ms.run/nginx
```

搜索结果如下：

```css
NAME                                     DESCRIPTION                                      STARS     OFFICIAL
nginx                                    Official build of Nginx.                         21015     [OK]
nginx/nginx-ingress                      NGINX and  NGINX Plus Ingress Controllers fo…   110       
nginx/nginx-prometheus-exporter          NGINX Prometheus Exporter for NGINX and NGIN…   50        
nginx/unit                               This repository is retired, use the Docker o…   66  
```

搜索结果通常会包含镜像的**NAME（名称）**、**DESCRIPTION（描述）**、**STARS（星数）**、**OFFICIAL（是否官方）** 以及 **AUTOMATED（是否自动构建）**。

> + **优先选择官方镜像**：在搜索结果的`OFFICIAL`列标记为`[OK]`的为官方镜像。**优先选择官方镜像**，因为它们通常更安全、稳定。对于非官方镜像，务必谨慎使用，注意潜在的安全风险。
>
> - **留意镜像星数和描述**：`STARS`数可以作为社区认可度的参考。仔细阅读`DESCRIPTION`，判断镜像是否符合需求。

除了通过命令行搜索，还可以直接访问<https://docker.1ms.run>，通过web界面搜索和浏览惊喜那个，通常更直观。

## 下载镜像

当在镜像仓库找到所需镜像之后，可以使用`docker pull`命令进行拉取。

```shell
sudo docker pull [nginx]				#下载latest版本
sudo docker pull [nginx:1.27.4]			#下载1.27.4版本
sudo docker pull docker.1ms.run/nginx 	#从指定仓库拉取
```

> 如果配置的docker镜像源没有问题，但是还是拉取失败，可以尝试重启一下网络
>
> `sudo systemctl restart NetworkManager`

## 本地镜像列表

当镜像拉取完成后，可以使用`docker images`命令查看本地所有镜像列表。

```shell
sudo docker images
```

列表如下：

```css
REPOSITORY             TAG       IMAGE ID       CREATED        SIZE
docker.1ms.run/nginx   latest    07ccdb783875   41 hours ago   160MB
mysql                  8.4       69cf2b3f8428   2 weeks ago    785MB
hello-world            latest    1b44b5a3e06a   2 months ago   10.1kB
```

搜索结果通常会包含镜像的**REPOSITORY（镜像名称）**、**TAG（标签，镜像版本）**、**IMAGE ID（镜像唯一ID）**、**CREATED（创建时间）** 以及 **SIZE（镜像大小）**。

## 镜像别名

在上面的镜像列表中，`docker.1ms.run/nginx`名字带仓库名，用起来很别扭，所以我们可以使用`docker tag`来给镜像取别名。

```shell
sudo docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
```

- **`SOURCE_IMAGE[:TAG]`**: 源镜像名称和标签，标签默认为 `latest`。
- **`TARGET_IMAGE[:TAG]`**: 目标镜像名称和标签，标签默认为 `latest`。

比如给`docker.1ms.run/nginx`取个`nginx`别名，如下：

```shell
sudo docker tag docker.1ms.run/nginx nginx
```

>+ 标签只是镜像的别名，不会创建新的镜像层，因此不会占用额外的存储空间。
>
>- 标签应该简洁且具有描述性，以便于识别和管理镜像版本。

## 删除镜像

如果某个镜像不需要再使用了，或者有多个别名，想要删除，可以使用`docker rmi`来删除镜像。

```shell
sudo docker rmi [nginx:1.27.4] | [nginx:latest]		#按名称删除
sudo docker rmi [IMAGE ID]							#按ID删除
```

比如删除`docker.1ms.run/nginx`镜像，只保留别名。

```
sudo docker rmi docker.1ms.run/nginx
```

**删除镜像出现错误**

> 当我们执行命令sudo docker rmi hello-world删除`hello-world`镜像时，出现了报错：Error response from daemon: conflict: unable to remove repository reference "hello-world" (must force) - container 25d9ad03eb4d is using its referenced image 74cc54e27dc4
>
> 问题原因：该错误表明你尝试删除的 Docker 镜像（ID: `74cc54e27dc4`）被一个已停止的容器（ID: `25d9ad03eb4d`）引用，因此 Docker 阻止了删除操作以保护数据完整性。

+ 查看所有容器，包括已经停止的

  ```shell
  sudo docker ps -a
  ```

  > CONTAINER ID   IMAGE         COMMAND    CREATED          STATUS                      PORTS     NAMES
  > 7ea1d875bff5   hello-world   "/hello"   25 minutes ago   Exited (0) 25 minutes ago             gracious_jackson

我们发现hello-world存在一个已经退出的容器，我们需要把这个容器删掉，才能删除镜像！

+ 删除关联的已停止的容器

  ```shell
  # 删除指定容器（替换为你的容器ID）
  sudo docker rm 7ea1d875bff5
  
  # 如果容器较多，可批量删除所有已停止的容器（谨慎操作！）
  docker container prune
  ```

+ 再次尝试删除镜像

  ```shell
  sudo docker rmi hello-world
  ```

+ **如果删除了容器依然无法删除镜像，则使用以下命令强制删除**

  ```shell
  sudo docker rmi -f hello-world
  ```

  > **注意**：强制删除可能导致数据不一致，仅在其他方法无效时使用。

# 容器操作

容器就是运行中的镜像，从一个镜像可以运行多个容器。

> 镜像的一个可运行实例。你可以创建、启动、停止、移动或删除容器。它是轻量级和可隔离的。

## 基本操作

### 运行容器

当有了一个可用镜像之后，就可以运行容器了。

```shell
sudo docker run nginx 		#运行容器,会阻塞终端
```

启动容器之后，会阻塞终端，重新打开一个终端进行操作。

### 查看容器

想要查看当前启动了哪些容器，可以使用`docker ps`命令。

```shell
sudo docker ps
```

输出如下：

```css
CONTAINER ID   IMAGE     COMMAND                   CREATED         STATUS         PORTS     NAMES
f4479d7b7eda   nginx     "/docker-entrypoint.…"   2 minutes ago   Up 2 minutes   80/tcp    loving_franklin
```

结果通常会包含容器的**CONTAINER ID（容器ID）**、**IMAGE（镜像名）**、**COMMAND（运行容器使用的命令）**、**CREATED（容器创建时间）** 、**STATUS（容器状态）**、**PORT（容器端口）**以及**NAMES（容器名-没有指定会随机生成一个）**。

> 容器状态：
>
> + UP 表示容器正在运行
> + Exited 表示容器已停止

然后在启动容器的终端中键入`Ctrl+C`中断掉容器，会发现没有运行中的容器！可以使用`docker ps -a`查看包含已停止的容器。

```shell
sudo docker ps -a
```

输入如下：

```css
CONTAINER ID   IMAGE       COMMAND                   CREATED         STATUS                      PORTS     NAMES
f4479d7b7eda   nginx       "/docker-entrypoint.…"   9 minutes ago   Exited (0) 51 seconds ago             loving_franklin
```

### 启动容器

对于已经停止的容器(处于Exited状态)，可以使用`docker start`重新启动。

```shell
sudo docker start [ID | NAME]
```

> 可以根据容器ID或者容器名称进行启动。
>
> + 容器ID可以只写前几个字符，只需要保证能识别唯一容器即可。
> + 名称必须是全称。

重新启动nginx：

```shell
sudo docker start f44
sudo docker start loving_franklin
```

> 还可以使用`docker restart`命令进行重启。

### 停止容器

当需要停止运行容器时，可以使用`docker stop`命令。

```shell
sudo docker stop f44
sudo docker start loving_franklin
```

### 运行状态

有时候我们想实时监控容器的资源使用情况，那么我们需要使用`docker stats`命令。

```shell
sudoc docker stats [ID | NAME]
```

查看nginx的运行状态：

```shell
sudo docker stats f44
```

输出如下：

```css
CONTAINER ID   NAME              CPU %     MEM USAGE / LIMIT     MEM %     NET I/O         BLOCK I/O    PIDS 
f4479d7b7eda   loving_franklin   0.00%     3.367MiB / 3.777GiB   0.09%     3.47kB / 126B   0B / 4.1kB   3 
```

结果通常会包含容器的**CONTAINER ID（容器ID）**、**NAME（容器名）**、**CPU %（CPU占用率）**、**MEM USAGE / LIMIT（内存使用量 / 内存限制）** 、**MEM %（内容使用率）**、**NET I/O（网络输入/输出流量）**、**BLOCK I/O （磁盘块设备输入/输出）**以及**PIDS（进程数）**。

> 要退出 `docker stats` 的实时监控模式，只需按Ctrl+C即可。

### 容器日志

要获取 Docker 容器的日志信息，需要使用`docker logs` 命令。这些日志主要来自容器的标准输出（STDOUT）和标准错误输出（STDERR）。

```shell
sudo docker logs [OPTIONS] CONTAINER
```

常用选项（OPTIONS）包括：

| 选项                 | 说明                                           |
| :------------------- | :--------------------------------------------- |
| `-f`, `--follow`     | 实时跟踪（跟随）日志输出                       |
| `--tail <数字>`      | 仅显示日志末尾的指定行数（例如 `--tail 100`）  |
| `-t`, `--timestamps` | 在日志行前显示时间戳                           |
| `--since <时间>`     | 显示自指定时间之后的日志（例如 `--since 30m`） |
| `--until <时间>`     | 显示自指定时间之前的日志                       |
| `--details`          | 显示更详细的信息                               |

> 日志默认以JSON格式存放在 `/var/lib/docker/containers` 目录下，其生命周期与容器相同，删除容器时对应日志文件也会被删除。

### 删除容器

如果想要把容器删掉，可以使用`docker rm`命令。

```shell
docker rm loving_franklin	#根据容器名删除容器
docker rm f44				#根据容器ID删除容器
```

当删除的容器正在运行时，则会报如下错误：意思是，不能删除正在运行的容器，你可以先停止容器再删除或者使用**强制删除**。

> Error response from daemon: cannot remove container "f44": container is running: stop the container before removing or force remove   

强制删除容器加上`-f`选项即可！

```shell
docker rm -f 152			#强制删除容器，即使容器正在运行
```

如果启动了多个容器，想要一次性删除所有容器可以使用如下命令：

```shell
docker rm -f $(docker ps -aq)
```



## 启动和执行

### 启动容器细节

#### 指定容器名

如果不指定容器名称，则会自动随机生成容器名，使用起来非常不方便，在运行容器时可以使用`--name 容器名`给容器取名字。

```shell
sudo docker run --name mynginx nginx
```

#### 后台启动

在上面我们使用run启动容器，容器会阻塞终端，当我们需要在启动时直接在后台运行容器，可以加上`-d`选项。

```shell
docker run -d nginx		#运行容器,不会阻塞终端，在后台运行
```

#### 自动重启

在创建新的容器时，可以通过添加*--restart=always*参数来设置容器为自动重启。

```shell
docker run -d --restart=always nginx	
```

Docker提供了多种重启策略，可以根据需要选择合适的策略：

- `no`：默认策略，容器退出时不重启容器。
- `on-failure`：在容器非正常退出时（退出状态非0）才重新启动容器。
- `on-failure:3`：在容器非正常退出时重启容器，最多重启3次。
- `always`：无论退出状态如何，都重启容器。
- `unless-stopped`：在容器退出时总是重启容器，但不考虑在Docker守护进程启动时就已经停止了的容器。

通过以上设置，可以确保Docker容器在服务或服务器重启时自动启动，从而提高系统的可靠性和可用性。

```shell
docker run -d --name mynginx nginx 	#运行容器并给终端取个名字
docker run -d --name mynginx -p 88:80 nginx 	#加入端口映射，在外部才能访问80是容器中nginx的默认端口号，88是映射到的主机端口号
```

#### 端口映射

Docker 端口映射是将主机的端口与容器的端口进行绑定，使得外部网络能够通过访问主机的端口来访问容器内运行的服务。这是 Docker 中最核心的网络功能之一。

##### 端口映射核心概念

- **容器**：拥有自己独立的网络命名空间和端口（如容器内 Nginx 运行在 80 端口）。
- **主机**：宿主机有自己独立的 IP 和端口。
- **端口映射**：在主机和容器之间建立一条网络通路。

> 外部请求 → 主机IP:主机端口 → 映射 → 容器IP:容器端口

##### 实现端口映射

端口映射主要通过 `docker run` 命令的 `-p` 或 `-P` 参数实现。

###### 随机端口映射 `-P`（大写）

Docker 会随机选择一个主机上的**空闲端口**（通常范围在 32768-60999），映射到容器暴露的端口。

```shell
# 将容器暴露的端口（EXPOSE）随机映射到主机的高端口
docker run -d -P --name my-nginx nginx

# 查看映射关系
docker port my-nginx
# 输出示例：80/tcp -> 0.0.0.0:32768
```

**说明**：此时，访问 `http://主机IP:32768` 就能访问到容器的 80 端口。

###### 指定端口映射 `-p`（小写）

这是最常用、最灵活的方式，可以精确控制映射关系。

```shell
-p [主机IP:][主机端口:]容器端口[/协议]
```

比如将主机的8080端口映射到容器的80端口。

```shell
# 将主机的 8080 端口映射到容器的 80 端口
docker run -d -p 8080:80 --name mynginx nginx
```

### 进入容器内部

有时候我们需要进入容器进行操作，那么就可以使用`docker exec`命令。

```shell
docker exec -it mynginx /bin/bash #进入容器内部，使用bash进行交互
#使用exit退出容器
```

进入后就可以执行基本的Linux命令：

+ ls查看文件

  ```shell
  root@7451848a83d5:/# ls
  ```

  会发现和Linux目录结构一样，因为容器就可以理解为一台linux机器。

  > bin  boot  dev  docker-entrypoint.d  docker-entrypoint.sh  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var   

+ 修改nginx主页文件，进入`/usr/share/nginx/html/`目录，仓库<https://1ms.run/r/library/nginx>首页有介绍。

+ 修改`index.html`文件。

  + 注意不能使用vi命令，因为容器中的系统为了保持轻量级，只系统了核心功能。

  + 直接使用echo命令把内容重定向到文件中

    ```html
    echo "<h1>Hello! I'm Docker nginx</h1>" > index.html
    ```

# 保存/加载镜像

咱们上面进入docker容器内部，修改了主页，那么如果想要将修改后的容器打包成镜像，怎么办呢?

## 提交镜像

当修改了容器之后，可以使用`docker commit`命令提交修改，并创建一个新镜像。

```shell
docker commit -m "update index.html" mynginx mynginx:1.0
```

保存之后可以使用`docker images`命令查看镜像。

> ```
> REPOSITORY    TAG       IMAGE ID       CREATED         SIZE
> mynginx       1.0       3bc2b8aa022e   6 seconds ago   160MB 
> ```

## 保存镜像

`docker save` 命令用于将一个或多个Docker镜像打包成tar归档文件，非常适合用于镜像的备份、迁移或离线分发。

```shell
docker save -o mynginx.tar mynginx:1.0
```

保存之后执行`ls`命令，会在当前目录看到一个名为`mynginx.tar`的包。

> 保存并压缩：sudo docker save mynginx:1.0 | gzip > mynginx.tar.gz

## 加载镜像

`docker load` 命令用于从通过 `docker save` 命令生成的 `.tar` 归档文件中将镜像加载到本地 Docker 环境。这个命令在**离线环境部署**、**镜像备份恢复**和**批量迁移镜像**时非常有用。

```shell
docker load -i mynginx.tar
```

> 解压并加载：gunzip -c mynginx.tar.gz |  sudo docker load

# 上传镜像

使用腾讯云[容器镜像服务](https://console.cloud.tencent.com/tcr/repository)。

## 登录镜像仓库

+ 要上传镜像，先要在腾讯云镜像服务器中创建容器镜像[**个人实例**]( https://cloud.tencent.com/document/product/1141/63910?from=copy)。

![image-20251011163514193](./assets/image-20251011163514193.png)

+ 然后创建命名空间

> 命名空间用于管理实例内的镜像仓库，不直接存储容器镜像，可映射为企业内团队、项目或是其他自定义层级。



+ 最后使用docker登录个人版实例：

```shell
sudo docker login ccr.ccs.tencentyun.com --username=username
```

回车之后输入密码即可。

## 推送拉取镜像

+ 将要推送的镜像打标签

  ```shell
  sudo docker tag nginx:latest ccr.ccs.tencentyun.com/zcmaye/nginx:latest
  ```

+ 然后推送镜像

  ```shell
  sudo docker push ccr.ccs.tencentyun.com/zcmaye/nginx:latest
  ```

+ 然后就可以拉取镜像了

  ```shell
  sudo docker pull ccr.ccs.tencentyun.com/zcmaye/nginx:latest
  ```

# 目录挂载

Docker 目录挂载，这是一个非常重要且常用的功能。它允许在容器和主机之间共享数据。

比如前面我们运行的nginx容器，如果想要修改`/usr/share/nginx/html`中的`index.html`，必须要先使用`docker exec`命令进入容器进行修改，这样太麻烦。而且，当容器删除之后，修改的内容会丢失，我们需要持久化！也就是说将修改保存到主机中。

如果能将容器中的`index.html`挂载到主机上，那么需要修改时，直接修改主机上的文件即可，nginx会自动读取主机的文件。这样就方便多了。

```shell
docker run -d --name mynginx -p 80:80 -v /app/nghtml:/usr/share/nginx/html nginx:latest
```

+ `/app/nghtml`不需要提前创建，docker会自动创建这个目录。
+ 需要手动在nghtml目录中创建`index.html`文件。
+ 容器`/usr/share/nginx/html`的内容和主机`/app/nghtml`中一模一样，是共享的，也就是说修改任何一个目录中的，另一个会同步改变(实际上就是同一份)。
+ 当容器删掉之后，启动容器时加上`-v /app/nghtml:/usr/share/nginx/html`，即可恢复。

# 卷映射

卷是由 Docker 完全管理的存储单元。它们不依赖于主机的目录结构，是 Docker 中**首选的持久化数据方式**。

卷映射能将容器中的目录或文件映射到主机上。

比如将nginx的配置文件（`/etc/nginx/nginx.conf`）映射到主机上：

```shell
docker run -d --name mynginx -p 80:80 -v ngconfig:/etc/nginx nginx:latest
```

> 映射的卷放在`/var/lib/docker/volumes`中。

+ 使用`docker volume ls`可以查看所有卷。
+ 使用`docker volume create <卷名>`可以创建卷
+ 使用`docker volume rm <卷名>`可以删除指定卷
+ 使用`docker volume inspect <卷名>`可以查看指定卷的细节(位置、创建时间等信息)

# 自定义网络

## docker虚拟网卡

为了让多个容器能相互之间访问网络，docker创建了一个虚拟网卡。

+ 输入如下命令，查看网卡信息

```shell
ip addr
```

输出如下:

```css
3: docker0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default 
    link/ether 9e:af:1f:85:cf:49 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
    inet6 fe80::9caf:1fff:fe85:cf49/64 scope link 
       valid_lft forever preferred_lft forever
```

docker0就是这个虚拟网卡名称。

## 从一个容器中访问另一个容器的网络

想要在容器中访问另外一个容器的网络，除了通过主机端口映射之外，还可以直接通过docker的网络。

```shell
docker inspect mynginx
```

能在最后看到`mynginx`容器的网络信息：

```css
"Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    "Links": null,
                    "Aliases": null,
                    "MacAddress": "d2:ea:5c:d0:76:a8",
                    "DriverOpts": null,
                    "GwPriority": 0,
                    "NetworkID": "bbd7f2e875e11f703889c9fbe3bbb37d839dc79bf2f3b01087f6dfd6b8d05f5a",
                    "EndpointID": "9066b82a84553f818101eb1f82a10fee7db5c15ccd64e780a826bd887bcc1143",
                    "Gateway": "172.17.0.1",
                    "IPAddress": "172.17.0.2",
                    "IPPrefixLen": 16,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "DNSNames": null
                }
            }
```

我们可以在另外一个容器中，直接使用容器的IP地址`172.17.0.2`进行访问。

使用curl命令获取另一个nginx容器的首页。

```shell
curl http://172.17.0.2:80
```

## 创建虚拟网卡

在上面，我们使用了容器的IP地址访问容器，但是由于某些原因(比如多个容器启动顺序)可能会导致每次容器启动后，ip地址不一样。所以使用ip地址不是很方便，如果能直接使用容器名作为域名访问就好了(容器名必须是唯一的)。

默认的`docker0`网卡并不支持容器名作为域名，所以我们需要自己创建网卡。

+ 创建网卡

  ```shell
  docker network create mynet
  ```

> 创建完网卡之后，启动容器需要使用指定的网卡，加上`--network mynet`即可！
>
> 另一个容器访问时直接使用容器名+端口号即可：`curl http://mynginx:80`

+ 查看所有网卡

  ```shell
  docker network ls
  ```

+ 查看网卡信息

  ```shell 
  docker network inspect mynet
  ```

+ 删除网卡

  ```shell
  docker network rm mynet
  ```


# Docker Compose

Compose 是用于定义和运行多容器 Docker 应用程序的工具。通过 Compose，您可以使用 YML 文件来配置应用程序需要的所有服务。然后，使用一个命令，就可以从 YML 文件配置中创建并启动所有服务。

## 为什么需要Docker Compose?

我们需要 Docker Compose 是因为它解决了多容器应用“编排”的复杂性问题。

接下来我们使用Docker搭建wordpress，从中感受有和没有Docker compose的区别。

**创建网络**

首先要创建一个共享网络（让容器能互相通信）。

```shell
docker network create blog
```

**Mysql容器**

启动数据库容器，并设置密码、卷挂载，加入到网络中。

```shell
docker run -d  -p 3306:3306 \
  --name mysql-8.4 \
  -e MYSQL_ROOT_PASSWORD=123456 \
  -e MYSQL_DATABASE=wordpress \
  -v mysql-data:/var/lib/mysql \
  -v /etc/mysql/my.cnf:/etc/mysql/my.cnf \
  --network blog \
  mysql:8.4
```

**WordPress容器**

启动wordpress容器，并设置数据库信息、卷挂载，加入到网络中。

```shell
docker run -d -p 8080:80 \
 --name wordpress-app \
 -e WORDPRESS_DB_HOST=mysql-8.4 \
 -e WORDPRESS_DB_USER=root \
 -e WORDPRESS_DB_PASSWORD=123456 \
 -e WORDPRESS_DB_NAME=wordpress \
 -v wordpress:/var/www/html \
 --restart always \
 --network blog \
 wordpress:latest
```

**访问workpress后台**

在浏览器中输入如下链接即可访问后台：

```shell
http://192.168.248.128:8080
```

在配置完之后，上面的链接就是访问正常网页，要访问后台，加上`/wp-admin`即可！

**这带来了几个大问题：**

- **命令冗长复杂**：你需要记住并输入一长串 `docker run` 参数。
- **难以管理**：启动、停止、重建整个应用需要按正确顺序执行多个命令。
- **缺乏整体视图**：你无法从一个文件中一眼看清整个应用由哪些服务构成，以及它们之间的关系。
- **依赖关系**：你必须手动确保数据库先于 wordpress启动，否则 wordpress 服务器会启动失败。

## Docker Compose如何解决这个问题？

[Docker Compose](https://docs.docker.com/reference/compose-file/) 通过一个名为 `docker-compose.yml` 的 **YAML 配置文件** 来定义和运行多容器的 Docker 应用。这个文件描述了整个应用栈（Stack）。

上面那个复杂的手动过程，可以用一个 `compose.yml` 文件来定义：

```yaml
name: myblog
services:
    mysql:
        container_name: mysql-8.4
        image: mysql:8.4
        ports:
            - "3306:3306"
        environment:
            - MYSQL_ROOT_PASSWORD=123456
            - MYSQL_DATABASE=wordpress
        volumes:
            - mysql-data:/var/lib/mysql
            - /etc/mysql/conf.d:/etc/mysql/conf.d
        restart: always
        networks:
            - blog
    wordpress:
        image: wordpress:latest
        ports:
            - "8080:80"
        environment:
            WORDPRESS_DB_HOST: mysql-8.4
            WORDPRESS_DB_USER: root
            WORDPRESS_DB_PASSWORD: 123456
            WORDPRESS_DB_NAME: wordpress
        volumes:
            - wordpress:/var/www/html
        restart: always
        networks:
            - blog
        depends_on:
            - mysql

volumes:
    mysql-data:   
    wordpress:

networks:
    blog:
```

使用`compose.yaml`文件**启动**容器。

```shell
docker compose -f compose.yaml up -d
```

## compose 其他功能

+ 使用`docker compose stop`命令停止所有运行中的容器。

+ 使用`docker compose start`命令停止所有运行中的容器。

+ 使用`docker compose logs`命令查看所有容器的日志。

+ 使用`docker compose down`停止并移除容器和镜像。

  + 只删除容器和网络

    ```shell
    docker compose down
    ```

  + 删除容器、网络、镜像以及数据卷和挂载

    ```shell
    docker compose down --rmi all -v
    ```

+ 如果想拉取compose中的镜像，不需要自己一个一个拉取，直接使用`docker compose pull`命令，即可拉取文件中的所有镜像

# Dockerfile

**Dockerfile** 是 Docker 生态系统的核心构建块。它是一个文本文件，包含了一系列用于自动构建 Docker 镜像的指令。

> 简单来说：
>
> - **Dockerfile** = **构建镜像的配方**
> - **Docker 镜像** = 只读的模板
> - **Docker 容器** = 镜像的运行实例

## 构建一个镜像

将自己写的[服务器程序](./assets)app打包成镜像，然后通过容器运行！

### 编写Dockerfile文件

```dockerfile
FROM ubuntu:24.04				#从ubuntu基础镜像构建

LABEL author=maye				#指定作者名称

COPY app /usr/local/bin/app		#将本地app拷贝到镜像中

WORKDIR /usr/local/bin			#设置工作目录

EXPOSE 8080						#对外暴漏的端口

ENTRYPOINT ["./app"]			#容器启动后执行的命令
```

### 构建镜像

```shell
sudo docker build -f dockerfile -t myapp:1.0 .
```

## 构建C/C++开发环境镜像

### 1. 准备 Dockerfile

创建一个 `Dockerfile` 文件，定义基础镜像和开发工具：

```dockerfile
FROM gcc:latest

LABEL author="zcmaye"
LABEL version="0.1"
LABEL description="这是用于C/C++开发的镜像"

# 拷贝镜像源
#RUN mv /etc/apt/sources.list.d/ubuntu.sources /etc/apt/sources.list.d/ubuntu.sources.bak
#COPY /etc/apt/sources.list.d/ubuntu.sources /etc/apt/sources.list.d/ubuntu.sources

#更新apt并安装必备软件
RUN apt update
RUN apt install -y g++ make gdb make cmake ninja-build
RUN rm -rf /var/lib/apt/lists/*         #清理缓存


#设置工作目录
WORKDIR /code-space

#启动时进入bash
CMD ["bash"]
```

+ 新版本，加入了openssh远程控制

```bash
FROM gcc:latest

LABEL author="zcmaye"
LABEL version="0.2"
LABEL description="这是用于C/C++开发的镜像"

# 更新 apt 并安装必备软件（加入 openssh-server）
RUN apt update && \
    apt install -y g++ make gdb cmake ninja-build openssh-server

# 配置 SSH：生成主机密钥、创建运行目录、允许 root 登录和密码认证
RUN ssh-keygen -A && \
    mkdir -p /var/run/sshd && chmod 0755 /var/run/sshd && \
    sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config && \
    sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config && \
    echo "root:你的密码" | chpasswd

# 设置工作目录
WORKDIR /code-space

# 前台启动 sshd，保持容器运行
CMD ["/usr/sbin/sshd", "-D"]
```

### 2. 构建镜像

在 `Dockerfile` 所在目录执行以下命令构建镜像（命名为 `cpp-dev`）：

```shell
sudo docker build -f Dockerfile -t cpp-dev:0.1 .
```

### 3. 运行容器并挂载代码目录

#### 命令行启动

```shell
sudo docker run -it --rm -v /mycode:/code-space cpp-dev:0.1
```

- `-it`：交互式终端
- `--rm`：容器退出后自动删除（可选，避免残留）
- `-v`：将本地目录挂载到容器的 `/workspace`

#### docker compose启动

```bash
services:
  cpp-dev:
    image: cpp-dev:0.2
    container_name: cpp-dev
    restart: unless-stopped
    tty: true          # 等价于 docker run 的 -t，分配伪终端
    stdin_open: true     #价于 docker run 的 -i，保持标准输入
    working_dir: /code-space
    ports:
      - "2222:22"        # 宿主机 2222 → 容器 22，避免和 NAS 已有的 22 冲突
      - "8000:8000"        # 将自己写的服务的端口暴漏出来
      - "8001:8001"        # 将自己写的服务的端口暴漏出来
    volumes:
      - /你的代码目录:/code-space
```

