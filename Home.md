目录
1.数据库基本结构
2.注册API
3.登录API

### 1.数据库基本结构
### 2.注册API
* Http协议地址：http://qpp.fengdukeji.com/api/register  
* 方法：POST  
* 传入参数：  
* 返回数据：  
*    格式：JSON  
*    result: 0->注册成功 1->传入参数为空! 2->Email格式错误! 3->密码长度错误（6~30）! 4->Email已经被注册  
*    备注：  
*    示例：  
* `{`  
*     `"result": 4,`  
*     `"data": "This email has been registered!"`  
* `}`