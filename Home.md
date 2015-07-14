### 目录
1. 数据库基本结构  
2. 注册API  
3. 登录API  

### 1.数据库基本结构
用户  
![user](http://qpp.fengdukeji.com/uploads/wiki/user.png)  
消息  
![message](http://qpp.fengdukeji.com/uploads/wiki/message.png)  
朋友圈  
![moment](http://qpp.fengdukeji.com/uploads/wiki/moment.png)  
有声图片  
![soundimage](http://qpp.fengdukeji.com/uploads/wiki/soundimage.png)  
赞  
![like](http://qpp.fengdukeji.com/uploads/wiki/like.png)  
评论  
![comment](http://qpp.fengdukeji.com/uploads/wiki/comment.png)  

### 2.注册API
 Http协议地址：http://qpp.fengdukeji.com/api/register  
 方法：POST  
 传入参数：1) email 2) password  
 返回数据：  
    格式：JSON  
    result: 0->注册成功 1->传入参数为空! 2->Email格式错误! 3->密码长度错误（6~30）! 4->Email已经被注册  
    备注：  
    示例：  
     `{`  
         `"result": 4,`  
         `"data": "This email has been registered!"`  
     `}`  

### 3.登录API
 Http协议地址：http://qpp.fengdukeji.com/api/login
 方法：POST  
 传入参数：1) email 2) password 3) device(设备唯一标识号)  
 返回数据：  
    格式：JSON  
    result: 0->登录成功 1->传入参数错误! 2->Email格式错误! 3->密码长度错误（6~30）! 4->Email不存在! 5->密码错误!  
    备注：登录成功会返回token，之后和服务器的交互一般都要传入此token作为身份标识  
    示例：  
    {  
        "result": 0,  
        "data": {  
            "token": "2952594bbc00e388905bb195f0321633",  
            "username": null,  
            "avatar": null,  
            "signature": null,  
            "email": "sunxguo@163.com",  
            "phone": null,  
            "name": null,  
            "gender": null,  
            "contacts": null,  
            "time": "0000-00-00 00:00:00",  
            "device": "11"  
        }  
    }