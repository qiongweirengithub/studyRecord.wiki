# native 实现

     1. java代码 无法直接访问系统层(硬件)
     2. native方法扩展java程序的功能
     3. native方法是java程序的c语言接口
     4. 
  


# Unsafe

      1. 内存任意位置的读写数据
      2. CAS操作

## 获取方式 : 

     1.  UNSAFE = sun.misc.Unsafe.getUnsafe();

## 常用函数: 
 
    1. UNSAFE.putObject(this, itemOffset, item);
    2. UNSAFE.compareAndSwapInt()



