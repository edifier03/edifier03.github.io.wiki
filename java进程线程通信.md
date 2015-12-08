* Java 启动子进程方式 
  1. `Runtime rt = Runtime.getRuntime(); ` <br/>
     `Process process = rt.exec("java com.test.process.T3"); ` <br/>
  2. `ProcessBuilder pb = new ProcessBuilder("java", "com.test.process.T3"); `  <br/>
      `Process p = pb.start(); ` <br/>
  他们之间的不同只是传递参数的不同，通过查看JDK源码可知，Runtime.exec最终是通过调用ProcessBuilder来真正执行操作的。 
* Java 进程启动另一个java程序 路径设置 <br/>
  `java -classpath D:\\workspace\\thwxp2\\socketTest\\bin pip.ChildPro`  <br/>
* 进程之间的通信 pip(管道) & socket
  1. 管道只应用于父子进程之间；
     父进程使用：
     `out = new BufferedWriter(new OutputStreamWriter(p.getOutputStream())); `  <br/>
     ` out.write(msg + "\n");  `  传递msg 给子进程 <br/>
     `inp = new BufferedReader(new InputStreamReader(p.getInputStream()));  `  <br/>
     `inp.readLine();  ` 获取子进程的信息  <br/>
  2. socket应用于所有进城之间，原理利用网络间通信，将某一进程设置ip端口，另一个进程访问该ip端口 实现通信
     
* 进程&线程
  1. 进程系统资源独享；线程资源共享；
  2. 进程属性独享；线程属性共享；
  3. 进程挂了，其他进程照常使用；线程挂了整个线程所属进程的线程全部挂掉；