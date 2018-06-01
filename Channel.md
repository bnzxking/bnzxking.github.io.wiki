# Channel

## 理解
channel理解为一种导管，他可以直接和底层的IO设备相连，channel的继承体系

![image](https://user-images.githubusercontent.com/10506633/40414290-6b682618-5eaa-11e8-9596-b58673e97de5.png)


```
package java.nio.channels;
public interface Channel
{
public boolean isOpen( );
public void close( ) throws IOException;
}
```

与缓冲区不同，通道 API 主要由接口指定。不同的操作系统上通道实现（Channel
Implementation）会有根本性的差异，所以通道 API 仅仅描述了可以做什么。因此很自然地，通道
实现经常使用操作系统的本地代码。通道接口允许您以一种受控且可移植的方式来访问底层的 I/O
服务。

InterruptibleChannel 是一个标记接口，当被通道使用时可以标示该通道是可以中断的
（Interruptible）。如果连接可中断通道的线程被中断，那么该通道会以特别的方式工作，关于这一
点我们会在 3.1.3 节中进行讨论。大多数但非全部的通道都是可以中断的。

从 Channel 接口引申出的其他接口都是面向字节的子接口，包括 Writable ByteChannel 和
ReadableByteChannel。

## 打开通道

I/O 可以分为广义的两大类别：File I/O 和 Stream I/O。
它们是文件（file）通道和套接字（socket）通道。
有一个 FileChannel 类和三个 socket 通道类：SocketChannel、ServerSocketChannel 和 DatagramChannel。

```
SocketChannel sc = SocketChannel.open( );
sc.connect (new InetSocketAddress ("somehost", someport));
ServerSocketChannel ssc = ServerSocketChannel.open( );
ssc.socket( ).bind (new InetSocketAddress (somelocalport));
DatagramChannel dc = DatagramChannel.open( );
RandomAccessFile raf = new RandomAccessFile ("somefile", "r");
FileChannel fc = raf.getChannel( );
```
### 使用通道
```
public interface ReadableByteChannel extends Channel{
      public int read (ByteBuffer dst) throws IOException;
}
public interface WritableByteChannel extends Channel{
      public int write (ByteBuffer src) throws IOException;
}
public interface ByteChannel extends ReadableByteChannel, WritableByteChannel{
}
```

通道可以是单向（unidirectional）或者双向的（bidirectional）。一个 channel 类可能实现定义
read( )方法的 ReadableByteChannel 接口，而另一个 channel 类也许实现 WritableByteChannel 接口以
提供 write( )方法。实现这两种接口其中之一的类都是单向的，只能在一个方向上传输数据。如果
一个类同时实现这两个接口，那么它是双向的，可以双向传输数据。