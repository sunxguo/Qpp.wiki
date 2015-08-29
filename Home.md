### 目录
1. 数据库基本结构  
2. 注册API  
3. 登录API  
4. 添加好友API  
5. 获取某用户信息API    
6. 获取全部联系人API  
7. 分享朋友圈  
8. 获取某人分享的朋友圈列表  
9. 获取我的朋友圈列表  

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
    result: 0->注册成功 1->传入参数为空! 2->Email格式错误! 3->密码长度错误（6~30）! 4->Email已经被注册 5->云通讯子账号注册失败  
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
      备注：登录成功会返回token，之后和服务器的交互一般都要传入此token作为身份标识;登陆成功后需要使用子账号和密码登录“云通讯”服务器    
      “云通讯IM” 文档地址：http://www.yuntongxun.com/api/im/readyJob#point_box  
>       可能用到的配置信息：    
>  
>       ACCOUNT SID：aaf98f8944f35b130144f3b5412b0076  
>       AUTH TOKEN：f708d6bf0d33463bac5313571e91cbe9  
>       (开发) Rest URL：https://sandboxapp.cloopen.com:8883  
>       (生产) Rest URL：https://app.cloopen.com:8883  
>       APP ID  8a48b5514ecd7fa8014edc9c8ade1530  
>       APP TOKEN  698e8062488dcd0f9ac6e9f5db5cddbf  
  

      示例：  
        {  
           "result": 0,     
           "data": {     
               "token": "2952594bbc00e388905bb195f0321633",     
               "username": null,//Qpp号/用户名     
               "avatar": null,//头像     
               "signature": null,//签名     
               "email": "sunxguo@163.com",//邮箱     
               "phone": null,//手机号     
               "name": null,//名字     
               "gender": null,//性别     
               "contacts": null,//     
               "time": "2015-07-31 11:44:44",//注册时间     
               "device": "11",//设备唯一标识号   
               "subAccountSid": "7b66c5f8373611e58b68ac853d9d52fd", //子账户Id。由32个英文字母和阿拉伯数字组成的子账户唯一标识符   
               "subToken": "ea19e12f6c83d792ceddb76c05c532c3",//子账户的授权令牌。由32个英文字母和阿拉伯数字组成   
               "dateCreated": "2015-07-31 11:44:44",//子账户的创建时间   
               "voipAccount": "88750900000003",//VoIP号码。由14位数字组成，用于客户端SDK登录，作为语音通话及IM功能的唯一标识帐号   
               "voipPwd": "VQhIAA1e"//VoIP密码。由8位数字和字母组成   
           }   
       } 
### 4.添加好友API
 Http协议地址：http://qpp.fengdukeji.com/api/addContact    
 方法：POST  
 传入参数：1) token（登录时获取的身份认证token）  2) contactId（要添加好友的id）   
 返回数据：  
      格式：JSON  
      result: 0->添加成功 1->传入参数错误! 2->token 错误或超时! 3->该好友不存在! 4->该好友已经添加过!   
      备注：   

      示例：  
        {  
           "result": 0,     
           "data": "Added successfully!"  
       } 

### 5.获取某用户信息API
 Http协议地址：http://qpp.fengdukeji.com/api/getUser  
 方法：GET  
 传入参数：1) token  2) id(用户id)
 返回数据：  
      格式：JSON  
      result: 0->获取成功 1->传入参数错误! 2->token 错误或超时! 3->该用户不存在!   
      备注：   

      示例：
      http://qpp.fengdukeji.com/api/getUser?id=24&token=eb5de0806b857b34e3ec7ce2c1f55be9
        {  
    "result": 0,  
    "data": {  
        "id": "24",  
        "username": null,  
        "avatar": null,  
        "signature": null,  
        "password": "2368afef033200664937bac5b7d2f679",  
        "email": "sunxguo@163.com",  
        "phone": null,  
        "name": null,  
        "gender": "2",  
        "time": "2015-07-31 14:37:17",  
        "device": "11",  
        "token": "eb5de0806b857b34e3ec7ce2c1f55be9",  
        "token_exptime": "1440920793",  
        "subAccountSid": "966d754e374e11e58b68ac853d9d52fd",  
        "subToken": "d0bda265a941fc858740eefe2ab45192",  
        "dateCreated": "2015-07-31 14:37:17",  
        "voipAccount": "88750900000004",  
        "voipPwd": "1ls5WhnW"  
    }}  


### 6.获取全部联系人API
 Http协议地址：http://qpp.fengdukeji.com/api/getAllContacts  
 方法：GET  
 传入参数：1) token
 返回数据：  
      格式：JSON  
      result: 0->获取成功 1->传入参数错误! 2->token 错误或超时!   
      备注：   

      示例：
      http://qpp.fengdukeji.com/api/getAllContacts?token=eb5de0806b857b34e3ec7ce2c1f55be9
  
    {
    "result": 0,
    "data": [
        {
            "id": "25",
            "note": null,
            "username": null,
            "name": null,
            "email": "1220959492@qq.com",
            "signature": null,
            "avatar": null
        },
        {
            "id": "26",
            "note": null,
            "username": null,
            "name": null,
            "email": "******@qq.com",
            "signature": null,
            "avatar": null
        }
    ]}
### 7.分享到朋友圈
 Http协议地址：http://qpp.fengdukeji.com/api/share  
 方法：POST  
 传入参数：1) token 2）moment（例如{"type":1, "text":"测试", "images":['','']}）  

 返回数据：  
      格式：JSON  
      result: 0->获取成功 1->传入参数错误! 2->token 错误或超时!   
      备注：   

      示例：
      http://qpp.fengdukeji.com/api/share  
### 8.获取某人分享的朋友圈
 Http协议地址：http://qpp.fengdukeji.com/api/getMonments    
 方法：GET  
 传入参数：1) token 2）userId（要获取人的Id）
 返回数据：  
      格式：JSON  
      result: 0->获取成功 1->传入参数错误! 2->token 错误或超时! 3->用户不存在   
      备注：   

      示例：
      http://qpp.fengdukeji.com/api/getMonments?token=21f0511884461a35130503e2d046d91d&userId=24  
  
    {
    "result": 0,
    "data": [
        {
            "id": "3",
            "userId": "24",
            "content": "{\"text\":\"\\u6d4b\\u8bd5\",\"images\":[]}",
            "time": "2015-08-26 17:31:10"
        },
        {
            "id": "1",
            "userId": "24",
            "content": "{\"text\":\"\\u6d4b\\u8bd5\",\"images\":[]}",
            "time": "0000-00-00 00:00:00"
        },
        {
            "id": "2",
            "userId": "24",
            "content": "{\"text\":\"\\u6d4b\\u8bd5\",\"images\":[]}",
            "time": "0000-00-00 00:00:00"
        }
    ]
}
### 9.获取我的朋友圈
 Http协议地址：http://qpp.fengdukeji.com/api/getAllMonments    
 方法：GET  
 传入参数：1) token  [可选 2)limit 数量,默认10 3)offset 偏移位置,默认0]
 返回数据：  
      格式：JSON  
      result: 0->获取成功 1->传入参数错误!    
      备注：   

      示例：
      http://qpp.fengdukeji.com/api/getAllMonments?token=21f0511884461a35130503e2d046d91d&limit=12&offset=0  
  
{
    "result": 0,
    "data": [
        {
            "id": "24",
            "userId": "24",
            "name": null,
            "avatar": null,
            "content": {
                "text": "测试",
                "images": [
                    "https://gravatar.com/avatar/98aab0827aad9d1d51d06591bf8ab9fb?size=48",
                    "https://gravatar.com/avatar/98aab0827aad9d1d51d06591bf8ab9fb?size=48"
                ]
            },
            "time": "2015-07-31 14:37:17"
        },
        {
            "id": "24",
            "userId": "24",
            "name": null,
            "avatar": null,
            "content": {
                "text": "测试",
                "images": [
                    "https://gravatar.com/avatar/98aab0827aad9d1d51d06591bf8ab9fb?size=48",
                    "https://gravatar.com/avatar/98aab0827aad9d1d51d06591bf8ab9fb?size=48"
                ]
            },
            "time": "2015-07-31 14:37:17"
        },
        {
            "id": "24",
            "userId": "24",
            "name": null,
            "avatar": null,
            "content": {
                "text": "测试",
                "images": []
            },
            "time": "2015-07-31 14:37:17"
        }
    ]
}