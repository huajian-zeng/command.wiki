# MMU的想法

- CPU以同一个虚拟地址(VA)去运行所有的应用程序APP，但在内存上所有APP们的物理地址(PA)都不同,这个转换单元就是MMU(Memory Management Unit)。

- 为什么我们需要虚拟地址(VA)
1. 让APP以同样的链接地址来编译  
2. 内存有限，但是通过置换，重新映射等运行大内存要求的程序  
3. 权限管理，让APP只能修改自己的内存

- 页表 page table

  - 页表存储PA，每个PA对应固定范围的虚拟地址，如 0-1MB  
  **需要将页表的base address 传给MMU**
  - 页表的每个项目称为描述符/条目 Sektionseintrag (描述见课件)
  - 

- 怎么使用MMU
1. 在内存中创建页表
2. 把页表基址告诉MMU
3. 设置CP15，启动MMU


***

- 创建页表
1. 设置内存映射
2. 设置stack 映射
3. 设置register 映射  
4. 将section的起始地址修改为虚拟地址，映射实际的起始地址

**创建页表就是把预订的Eintrag填充好**

- 用 #define 宏 先定义好Sektionseintrag各个位的位置/值
- 再 #define 定义section e.g. for IO/MEM
- 设置页表
1. 页表在哪（L1: 16KB - 4GB, je 4 Byte - 1 MB) --> 选择一个没人用的地址占据16KB
2. 根据VA, PA设置页表条目

- 把页表基址告诉CP15
- (设置不进行权限检查？)
- 设置MMU enable
