### SignIn

**参数列表**

参数 | 类型 | 备注
----|------|----
用户名 | string | -
密码 | string | -

**介绍**

该方法被Invoke时，服务端将使用Identity为其登录，如果登录成功，将回调客户端的[OnLoginSucceeded](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/SignalR-APIs-For-Server/###OnLoginSucceeded)方法。若失败，则回调客户端的[ShowMessage](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/SignalR-APIs-For-Server/###OnMessage)方法反馈错误原因。