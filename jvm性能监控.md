* 重要的垃圾收集数据
  * 当前使用的垃圾收集器
  * java堆大小
  * 新生代、老年代大小
  * 永久代大小
  * minor GC 的持续时间
  * minor GC 频率
  * minor GC 空间回收量
  * Full GC 持续时间
  * Full GC 频率
  * 每个并发垃圾收集周期内的空间回收量
  * 垃圾收集前后java堆的占用量
  * 垃圾收集前后新生代和老年代的占用量
  * 垃圾收集前后永久代的占用量
  * 是否老年代或永久代的占用出发了Full GC
  * 应用是否显示调用了 system.gc()
* 相关指令
  * -XX:+PrintGCDetails 打印GC信息
  * -XX:+PrintGCTimeStamps 输出jvm启动以来到垃圾收集之间流逝的秒数
  * -XX:+PrintGCDateStamps 时间戳
  * -XX:+UseConcMarkSweepGC 使用 CMS
  * -Xloggc:<filename> 输出到文件
  * -XX:+PrintGCApplicationConcurrentTime -XX:+PrintGCApplicationStoppedTime 应用停止时间 和 应用并发时间
* sudo java -XX:+PrintGCDetails Test(system.gc()) <br/>  命令注意大小写-XX 大写
`[GC` //说明是minor GC <br/>
`[PSYoungGen: 307K->304K(17920K)] `//[新生代:GC之前新生代的占用量->GC后新生代的占用量(eden和一个survivor正被占用量只和)] <br/>
` 307K->304K(58944K), `// GC前java堆占用量->GC后java堆占用量(java堆总量) <br/>
` 0.0022570 secs]` //垃圾收集花费的时间 <br/>
`[Times: user=0.00 sys=0.01, real=0.00 secs] `//cpu使用时间 user=GC执行非操作系统调用指令耗费的CPU时间 sys=GC执行操作系统调用所耗费的cpu时间 real=GC的实际时间 <br/>
` [Full GC`  // Full GC <br/>
` (System)` // system.gc()? <br/>
` [PSYoungGen: 304K->0K(17920K)]` //[新生代:GC之前新生代的占用量->GC后新生代的占用量(eden和一个survivor正被占用量只和)] <br/>
` [ParOldGen: 0K->197K(41024K)]` // [老年代：GC前老年代占用量->GC后老年代占用量(老年代的大小)]  <br/>
` 304K->197K(58944K)` //GC前java堆占用量->GC后java堆占用量可看作FullGC的实时数据(java堆总量) <br/>
` [PSPermGen: 2524K->2523K(21248K)],` //[永久代：GC前永久带占用量->GC后永久带占用量(永久代大小)] <br/>
` 0.0077910 secs]`  // full gc 花费的时间 <br/>
` [Times: user=0.01 sys=0.00, real=0.01 secs]`  // 同 minor GC  <br/>
//在非system出发的情况下，主要看老年代|永久代 GC前占用量接近总量，就是本次出发fullGC的原因；  <br/>

* CMS   sudo java -XX:+PrintGCDetails -XX:+UseConcMarkSweepGC Test <br/>
  ParNew 多线程GC DefNew 串行GC <br/>
  java堆总量-新生代总量=老年代总量 <br/>
  清除开始和结束时，java堆的占用几乎没有怎么降低；或者对象以不小于CMS并行清除垃圾对象的速度被提升到了老年代；说明JVM需要优化；

  

