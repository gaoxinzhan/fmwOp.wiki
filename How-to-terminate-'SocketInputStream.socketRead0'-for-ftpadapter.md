##Quesion
in a composite,we use ftpadapter to read file in a remote ftpserver; 
when the network is not well,the bpel is blocked, 
if there is an option for ftpadapter to set,when this situation occour, the thread can auto terminate in due time ,ex:5min; 

`thread dump info : `
`orabpel.invoke.pool-4.thread-1" prio=10 tid=0x00007fe2f4013000 nid=0x38ad runnable [0x00007fe1f66aa000] `
`java.lang.Thread.State: RUNNABLE `
`at java.net.SocketInputStream.socketRead0(Native Method) `
`at java.net.SocketInputStream.read(SocketInputStream.java:129) `
`at java.io.BufferedInputStream.read1(BufferedInputStream.java:256) `
`at java.io.BufferedInputStream.read(BufferedInputStream.java:317) `
`- locked <0x0000000420612150> (a java.io.BufferedInputStream) `

##Answer
 tune the Connection Pool clean-up properties which are documented in: 
Fusion Middleware Programming Resource Adapters for Oracle WebLogic Server - Chapter 5: Connection Management 
[http://docs.oracle.com/cd/E23943_01/web.1111/e13732/toc.htm ](http://docs.oracle.com/cd/E23943_01/web.1111/e13732/toc.htm)

Steps (Bad FTP Adapter Connections Are Not Removed From The JNDI Connection Pool ( Doc ID 1309155.1 )): 

1. Log on to the Weblogic Admin console and navigate to: 
- Domain -> Deployments -> <adapter name> -> Configuration Tab -> Outbound Connection Pools Tab -> Under Groups and Instances expand the javax.resource.cci.ConnectionFactory 
2. Locate and select the adapter JNDI and click on the Connection Pool Tab 
3. Modify the following: 
- Test Frequency Seconds: was 0, alter it to: 2 
- Test Connections On Reserve: was false, set it to: true 
- Test Connections On Release: was false, set it to: true 
