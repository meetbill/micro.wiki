Welcome to the micro wiki!
```
micro/micro和go-micro/go-micro是两个不同的项目。

go-micro是一个基于Go语言的可插拔RPC微服务开发框架，包含服务发现、RPC客户/服务端、广播/订阅机制等功能。它是构建微服务的插件化基础框架，具有可插拔的插件化架构。在go-micro中，可以实现自动服务注册和名称解析，这是微服务开发的核心。同时，它还具备负载均衡的功能，能够基于服务发现构建的客户端进行负载均衡。此外，go-micro还提供了多种插件，如etcd、kubernetes、nats、rabbitmq、grpc等，以支持各种服务集成和通信需求。

而micro是基于go-micro开发的运行时工具集，它包含了用于查询和访问微服务的工具集，如API网关、CLI、Slack Bot、代理及Web UI等。它的主要作用是辅助微服务开发，帮助开发者快速构建、调试和管理微服务环境。例如，开发者可以使用micro快速生成服务模板，进行快速开发，同时也可以通过Web Dashboard进行可视化管理微服务。

综上所述，go-micro更侧重于提供微服务开发的框架和基础功能，而micro则是基于go-micro的扩展工具集，提供了一套方便易用的微服务开发和管理工具。两者相互补充，共同为微服务开发提供了强大的支持。
```

# 1 启动时报 sqlite3 相关错误
```
[error] failed to initialize database, got error Binary was compiled with 'CGO_ENABLED=0', go-sqlite3 requires cgo to work. This is a stub panic: Binary was compiled with 'CGO_ENABLED=0', go-sqlite3 requires cgo to work. This is a stub
```
## 1.1 解决方案：更换GORM默认的SQLite驱动
在GORM官方的Issues发现也有人反馈此类问题，于是顺藤摸瓜，找到了github.com/glebarez/sqlite这个库，该库使用纯go实现，不依赖CGO，地址是：https://github.com/glebarez/sqlite

于是将官方的驱动：

import (
    "gorm.io/driver/sqlite"
    "gorm.io/gorm"
)
更换为：

import (
    "github.com/glebarez/sqlite"
    "gorm.io/gorm"
)
这样就可以在不依赖CGO的情况下编译出静态二进制文件，从而解决跨平台依赖动态链库的问题。

## 1.2 代价
glebarez/sqlite性能不及官方驱动，但牺牲少部分性能来换取方便个人觉得还是值得的，如果没有跨平台需求，使用官方默认驱动即可
静态编译打包后的文件体积明显增加

# 2 启动时报某个服务一直在重启
```
$ ./micro server
2024-04-27 17:39:50  file=server/server.go:74 level=info Starting server
2024-04-27 17:39:50  file=server/server.go:129 level=info Registering registry
2024-04-27 17:39:50  file=server/server.go:129 level=info Registering broker
2024-04-27 17:39:50  file=server/server.go:129 level=info Registering network
2024-04-27 17:39:50  file=server/server.go:129 level=info Registering runtime
2024-04-27 17:39:50  file=server/server.go:129 level=info Registering config
2024-04-27 17:39:50  file=server/server.go:129 level=info Registering store
2024-04-27 17:39:50  file=server/server.go:129 level=info Registering events
2024-04-27 17:39:50  file=server/server.go:129 level=info Registering auth
2024-04-27 17:39:50  file=server/server.go:139 level=info Starting runtime
2024-04-27 17:39:50  file=grpc/grpc.go:993 level=info Server [grpc] Listening on 0.0.0.0:8081
2024-04-27 17:39:50  file=http/http.go:93 level=info HTTP Server Listening on 0.0.0.0:8080
2024-04-27 17:39:50  file=local/service.go:276 level=error Service auth terminated with error exit status 1
2024-04-27 17:39:50  file=local/service.go:162 level=info Service auth has stopped with status: error
2024-04-27 17:39:50  file=local/service.go:173 level=info Restarting service auth
```
## 2.1 方案
看是否有占用此端口的服务运行
> cmd/client/util/util.go
```
		"network",  // :8085 (peer), :8443 (proxy)
		"runtime",  // :8088
		"registry", // :8000
		"config",   // :8001
		"store",    // :8002
		"broker",   // :8003
		"router",   // :8084
		"auth",     // :8010
		"proxy",    // :8081
		"api",      // :8080
```
# 3 service 依赖 go 1.23 版本
```
$ ../micro run .
Exit status 1: go: errors parsing go.mod:
/micro-4.6.0/helloworld/go.mod:3: invalid go version '1.19.3': must match format 1.23
```
