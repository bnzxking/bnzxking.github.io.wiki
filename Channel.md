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

ByteChannel 接口，该接口引申出了 ReadableByteChannel 和WritableByteChannel 两个接口。ByteChannel 接口本身并不定义新的 API 方法，它是一种用来聚集它自己以一个新名称继承的多个接口的便捷接口。根据定义，实现 ByteChannel 接口的通道会同时实现 ReadableByteChannel 和 WritableByteChannel 两个接口，所以此类通道是双向的;

通道会连接一个特定 I/O 服务且通道实例（channel instance）的性能受它所连接的 I/O 服务的特征限制.

 参考
```
com.bnzxking.learning.nio.java.BufferCopy
```
这个实例中充分说明了读写怎么处理缓冲区的问题，一种是使用compact保证数据不丢失，另外一种是使用hasRemaining保证读取了所以的缓冲区数据。

### 关闭通道

```
package java.nio.channels;
public interface Channel
{
public boolean isOpen( );
public void close( ) throws IOException;
}
```
调用通道的close( )方法时，可能会导致在通道关闭底层I/O服务的过程中线程暂时阻塞 ，哪怕该通道处于非阻塞模式。通道关闭时的阻塞行为（如果有的话）是高度取决于操作系统或者文件系统的。在一个通道上多次调用close( )方法是没有坏处的，但是如果第一个线程在close( )方法中阻塞，那么在它完成关闭通道之前，任何其他调用close( )方法都会**阻塞**。后续在该已关闭的通道上调用close( )不会产生任何操作，只会立即返回。

如果一个通道实现 InterruptibleChannel 接口它的行为以下述语义为准：如果一个线程在一个通道上被阻塞并且同时被中断（由调用该被阻塞线程的 interrupt( )方法的另一个线程中断），那么该通道将被关闭，该被阻塞线程也会产生一个 ClosedByInterruptException 异常。此外，假如一个线程的 interrupt status 被设置并且该线程试图访问一个通道，那么这个通道将立即被关闭，同时将抛出相同的 ClosedByInterruptException 异常。

***这种类似于传染的处理方式，就是可能通道的访问线程有很多，但是当其中一个线程被设置了中断状态，那么被他访问的通道都会被关闭。***

可中断的通道也是可以异步关闭的。实现 InterruptibleChannel 接口的通道可以在任何时候被关，即使有另一个被阻塞的线程在等待该通道上的一个 I/O 操作完成。当一个通道被关闭时，休眠在该通道上的所有线程都将被唤醒并接收到一个 AsynchronousCloseException 异常。接着通道就被关闭并将不再可用。

查看实例
```
com.bnzxking.learning.nio.java.CloseTest
```

### Scatter/Gather

通道提供了一种被称为 Scatter/Gather 的重要新功能。Scatter/Gather是一个简单却强大的概念，它是指在多个缓冲区上实现一个简单的 I/O 操作。对于一个 write 操作而言，数据是从几个缓冲区按顺序抽取（称为 gather）并沿着通道发送的。缓冲区本身并不需要具备这种 gather 的能力（通常它们也没有此能力）。该 gather 过程的效果就好比全部缓冲区的内容被连结起来，并在发送数据前存放到一个大的缓冲区中。对于 read 操作而言，从通道读取的数据会按顺序被散布（称为 scatter）到多个缓冲区，将每个缓冲区填满直至通道中的数据或者缓冲区的最大空间被消耗完。

大多数现代操作系统都支持本地矢量 I/O（native vectored I/O）。当您在一个通道上请求一个Scatter/Gather 操作时，该请求会被翻译为适当的本地调用来直接填充或抽取缓冲区。这是一个很大的进步，因为减少或避免了缓冲区拷贝和系统调用。Scatter/Gather 应该使用直接的 ByteBuffers 以从本地 I/O 获取最大性能优势。

```
public interface ScatteringByteChannel extends ReadableByteChannel{
   public long read (ByteBuffer [] dsts) throws IOException;
   public long read (ByteBuffer [] dsts, int offset, int length) throws IOException;
}
public interface GatheringByteChannel extends WritableByteChannel{
   public long write(ByteBuffer[] srcs) throws IOException;
   public long write(ByteBuffer[] srcs, int offset, int length)throws IOException;
}
```

数据从缓冲区阵列引用的每个缓冲区中 gather 并被组合成沿着通道发送的字节流。

