[模式: 研究], [AI 模型: Auto]

梳理 VFS 相关代码和文档位置，给出学习路径。


[4 tools called]


查看关键文件和文档，整理学习路径：


[3 tools called]


整理 VFS 学习路径：

## 建议的学习路径

### 第一步：阅读官方文档
建议从 `Documentation/filesystems/vfs.rst` 开始，概述了 VFS 的核心概念和数据结构。

### 第二步：核心数据结构
先理解 VFS 的四个核心对象：

1. **super_block**（超级块）- `include/linux/fs.h` 第1445行
   - 表示一个已挂载的文件系统

2. **inode**（索引节点）- `include/linux/fs.h` 第793行
   - 表示文件系统中的对象（文件、目录等）

3. **dentry**（目录项）- `include/linux/dcache.h`
   - 目录项缓存，用于路径名查找

4. **file**（文件对象）- `include/linux/fs.h` 第1211行
   - 表示打开的文件

### 第三步：核心实现文件
按以下顺序阅读：

#### 基础文件（fs/目录下）：
- `fs/super.c` - 超级块管理
- `fs/inode.c` - inode 管理
- `fs/dcache.c` - 目录项缓存（dcache）
- `fs/file_table.c` - 文件对象管理
- `fs/namei.c` - 路径名解析（open、mkdir 等）
- `fs/namespace.c` - 挂载命名空间管理

#### 系统调用接口：
- `fs/open.c` - open/close 系统调用
- `fs/read_write.c` - read/write 系统调用
- `fs/stat.c` - stat 系统调用
- `fs/fcntl.c` - fcntl 系统调用

### 第四步：操作结构体
理解 VFS 的操作接口：

1. `struct super_operations` - 超级块操作
2. `struct inode_operations` - inode 操作
3. `struct file_operations` - 文件操作
4. `struct dentry_operations` - dentry 操作
5. `struct address_space_operations` - 地址空间操作（页缓存）

### 第五步：深入学习
- `fs/mount.h` 和 `fs/fs_context.c` - 挂载 API
- `fs/fs_parser.c` - 挂载选项解析
- `fs/posix_acl.c` - POSIX ACL 支持
- `fs/xattr.c` - 扩展属性支持

### 推荐阅读顺序
```
1. Documentation/filesystems/vfs.rst (完整阅读)
2. include/linux/fs.h (核心数据结构定义)
3. fs/super.c (理解超级块管理)
4. fs/inode.c (理解inode生命周期)
5. fs/dcache.c (理解目录项缓存)
6. fs/namei.c (理解路径解析)
7. fs/open.c (理解文件打开流程)
8. fs/read_write.c (理解读写流程)
```
