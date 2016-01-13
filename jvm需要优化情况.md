* CMS
  1. 清除开始和结束时，java堆的占用几乎没有怎么降低；或者对象以不小于CMS并行清除垃圾对象的速度被提升到了老年代；说明JVM需要优化；
  2. 初始标记(Initial Mark) 和 重新标记 (Remark) 发现这两个停顿超过minorGC；说明需要优化
* java堆大，降低垃圾收集开销机会月大；

* 当GC日志出现OutOfMenmeryErro时：
  1. 可以尝试增加JVM的物理内存；老年代引起的：增加-Xms -Xmx值；永久代引起的：增加-XX:PermSize和-XX:MaxPermSize

* 计算活跃数据大小
  1. 应用程序处于稳定态，老年代、永久代占用java堆大小；
  2. 确保FullGC时系统在稳定态；
  注： 可以使用VisualVM 和 JConsole 人工触发full GC: 命令：jvisualvm  jconsol