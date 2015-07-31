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
*     格式：JSON  
*     result: 0->登录成功 1->传入参数错误! 2->Email格式错误! 3->密码长度错误（6~30）! 4->Email不存在! 5->密码错误!  
*     备注：登录成功会返回token，之后和服务器的交互一般都要传入此token作为身份标识;登陆成功后需要使用子账号和密码登录“云通讯”服务器，“云通讯IM” 文档地址：http://www.yuntongxun.com/api/im/readyJob#point_box
*     示例：  
     ` {  `  
          `"result": 0,  `  
          `"data": { `   
             ` "token": "2952594bbc00e388905bb195f0321633",  `  
              `"username": null,  `  
              `"avatar": null,  `  
              `"signature": null,  `  
              `"email": "sunxguo@163.com",  `  
              `"phone": null,  `  
              `"name": null,  `  
              `"gender": null,  `  
              `"contacts": null,  `  
              `"time": "0000-00-00 00:00:00",  `  
              `"device": "11",`  
              `"subAccountSid": "7b66c5f8373611e58b68ac853d9d52fd", //子账户Id。由32个英文字母和阿拉伯数字组成的子账户唯一标识符`  
              `"subToken": "ea19e12f6c83d792ceddb76c05c532c3",//子账户的授权令牌。由32个英文字母和阿拉伯数字组成`  
              `"dateCreated": "2015-07-31 11:44:44",//子账户的创建时间`  
              `"voipAccount": "88750900000003",//VoIP号码。由14位数字组成，用于客户端SDK登录，作为语音通话及IM功能的唯一标识帐号`  
              `"voipPwd": "VQhIAA1e"//VoIP密码。由8位数字和字母组成`  
          `}  `
      `}`