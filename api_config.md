## Radius 设置

### API URL路径

/admin/config/radius/update

### 请求参数

* radiusInterimIntelval: 记账间隔（秒）
* radiusTicketHistoryDays: 上网日志保存天数
* radiusIgnorePassword: 是否免密码认证 disabled - 否  enable - 是
* radiusExpireAddrPool: 过期下发地址池

例子： 

    /admin/config/radius/update?radiusInterimIntelval=15&radiusTicketHistoryDays=180&radiusIgnorePassword=disabled&radiusExpireAddrPool=pool


### 响应结果

    {"code":0,"msg":"update radius config done","msgtype":"info","data":null}





