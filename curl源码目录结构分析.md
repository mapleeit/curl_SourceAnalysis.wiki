下面是用tree命令列出的curl目录结构

<pre><code>curl-7.22.0
├── CMake                                                 # CMake文件
│   └── Platforms                                        # 平台相关的CMake文件
├── docs                                                  # 文档和示例代码
│   ├── examples                                         # 主要是libcurl的使用示例代码
│   └── libcurl                                          # libcurl的原始文档，用于生成可读格式的文档
├── include                                               # 头文件
│   └── curl
├── lib                                                   # libcurl的源码
├── m4                                                    # autoconf需要的GNU M4文件
├── packages                                              # 各个平台打包二进制或源码包的相关文件
│   ├── AIX                                              # 每个OS都有一个子目录
│   │   └── RPM                                         # OS目录下则是当前OS支持打包的格式
│   ├── DOS                                              # 如Linux下的RPM，Win32下的Cygwin exe等
│   ├── EPM
│   ├── Linux
│   │   └── RPM
│   ├── NetWare
│   ├── OS400
│   ├── Solaris
│   ├── Symbian
│   │   ├── bwins
│   │   ├── eabi
│   │   └── group
│   ├── TPF
│   ├── vms
│   └── Win32
│       └── cygwin
├── src                                                   # curl的源码
│   └── macos
│       └── src
├── tests                                                 # 测试相关的文件
│   ├── certs                                            # 证书、认证相关的测试
│   │   └── scripts
│   ├── data                                             # 测试相关的数据
│   ├── libtest                                          # 库测试
│   ├── server                                           # 服务器测试
│   └── unit                                             # 单元测试
└── winbuild                                              # Windows构建
</pre></code>
由于水平有限，对项目测试以及项目构建不甚了解，所以我们主要针对/src和/lib两个文件进行分析<br/>
下面一节将详细分析[main函数][1]

[1]: https://github.com/mapleeit/curl_SourceAnalysis/wiki/main函数