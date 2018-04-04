# synchronized

## 使用方法: 
### 加在方法上或者代码段上

     1. 
     public void test() {
        synchronized(this) {

        }
     }   
     2. 
     public void synchronized test() {
     }
     
   
     3. public static void synchronized test() {
     }
   
     4. public static void synchronized test() {
          synchronized (Sync.class) { }
     }       


     1,2 是是对象锁.  3,4 是class锁

   
### 对象锁与类锁

      synchronized 加在 static方法上, 是类锁  
      synchronized 加在 普通方法上,   是对象锁
      

# 单例模式的锁问题: 
  

