* ### 配置连接

Vasily中封装的链接是基于读写分离操作的，使用key-value进行链接管理，并统一为IDbConnection提供实例。  

配置代码如下：
```C#
    
    //统一配置，读写一样
    Connector.Add<SqlConnection>("key1", "连接字符串");

    //统一链接类型，读写分离
    Connector.Add<SqlConnection>("key2", "写-连接字符串","读-连接字符串");

    //读写连接类型分离，读写分离
    Connector.Add<SqlConnection,MySqlConnection>("key:sql2", "写-连接字符串", "读-连接字符串");

```
补充配置：

```C#

   //补充读链接
   Connector.AddWrite<MySqlConnection>("key1", "连接字符串");
   Connector.AddWrite("key1", "连接字符串", typeof(MySqlConnection));

   //补充写链接
   Connector.AddRead<MySqlConnection>("key1", "连接字符串");
   Connector.AddRead("key1", "连接字符串", typeof(MySqlConnection));

```

* ### 链接委托

Vasily将链接字符串和类型封装成了委托,为了保证性能，委托采用Emit方式动态生成链接实例，依据如下：
 ![VasilyNormal](https://github.com/NMSAzulX/Vasily/blob/master/Image/CtorTest.png)  




配置完成后，Vasily会将链接封装成委托(DbCreator)并写入内存，若要获取链接委托则需要使用如下方法：

```C#

   //获取读写委托
   (DbCreator Read, DbCreator Write) dbDelegate = Connector.Initor(key);
   //创建实例
   IDbConnection readConn = dbDelegate.Read();
   IDbConnection writeConn = dbDelegate.Write();

   //获取读委托
   DbCreator readDelegate = Connector.ReadInitor(key);

   //获取写委托
   DbCreator writeDelegate = Connector.WriteInitor(key);

```


