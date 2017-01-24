# 1、注册
<p>注册成功后，返回token、user 与 emsg 服务器信息；</p>
<p>app端注册成功后，直接变为已登陆状态，否则提示用户异常信息；</p>
<pre><code>输入参数
{
  "sn": "sn_1",
  "service": "user",
  "method": "register",
  "params": {
    "username":"*登录帐号",
    "nickname":"*昵称",
    "gender":"*男/女",
    "birthday":"*yyyy-mm-dd 用来计算年龄",
    "email":"*邮箱",
    "password":"*密码",
    "geo":"坐标格式：lat,lng",
    "device_token":"ios 设备id，android 不用传"
  }
}

输出参数：
成功：
{
  "sn":"sn_1",
  "success":"true",
  "entity":{
    "token":"用户身份凭证",
    "user":{
      "id":"userid",
      "icon":"用户头像 url", //注册时不必上传头像，可等到注册成功后单独编辑
      ...
    },
    "emsg_server":{
      "host":"消息服务器 ip 或 域名",
      "port":"消息服务器端口",
      "domain":"jid中的域信息,jid=uid@domain/resource"
    }
  }
}
失败：统一按照此方式返回失败信息，下文将不再单独撰写此段落
{
  "sn":"sn_1",
  "success":"false",
  "entity":{
    "code":"错误码",
    "reason":"错误原因,提示给用户即可"
  }
}
</code></pre>


# 2、登陆
<pre><code>输入参数
{
  "sn": "sn_2",
  "service": "user",
  "method": "login",
  "params": {
    "username":"登录帐号",
    "password":"密码",
    "geo":"坐标",
    "device_token":"ios 设备id，android 不用传"
  }
}

输出参数：
{
  "sn":"sn_2",
  "success":"true",
  "entity":{
    "token":"用户身份凭证",
    "user":{
      "id":"userid",
      "icon":"用户头像 url", //注册时不必上传头像，可等到注册成功后单独编辑
      ...
    },
    "emsg_server":{
      "host":"消息服务器 ip 或 域名",
      "port":"消息服务器端口",
      "domain":"jid中的域信息,jid=uid@domain/resource"
    }
  }
}

</code></pre>


# 3、获取用户信息
<pre><code>输入参数
{
  "sn": "sn_3",
  "service": "user",
  "method": "get_user_info",
  "token": "用户身份凭证，如果不传 params 参数，则获取当前用户自己的信息，否则按照 params 获取",
  "params":{
    "userid":"根据用户id获取指定用户信息"
  }
}

输出参数：
{
  "sn":"sn_3",
  "success":"true",
  "entity":{
    "user":{
      "id":"userid"
      "icon":"用户头像 url", //注册时不必上传头像，可等到注册成功后单独编辑
      ...
    }
  }
}

</code></pre>

# 4、修改用户信息
<pre><code>输入参数
{
  "sn": "sn_4",
  "service": "user",
  "method": "update_user_info",
  "token":"用户身份标示",
  "params": {
    "nickname":"昵称",
    "gender":"男/女",
    "birthday":"yyyy-mm-dd 用来计算年龄",
    "email":"邮箱",
  }
}

输出参数：
{
  "sn":"sn_4",
  "success":"true"
}
</code></pre>

# 5、上传头像
<pre><code>输入参数
{
  "sn": "sn_5",
  "service": "user",
  "method": "set_icon",
  "token":"用户身份标示",
  "params": {
    "icon_url":"头像图片url，app先将图片上传文件服务器再拿url调用此接口"
  }
}

输出参数：
{
  "sn":"sn_5",
  "success":"true"
}
</code></pre>

# 6、修改密码
<pre><code>输入参数
{
  "sn": "sn_6",
  "service": "user",
  "method": "update_password",
  "token":"用户身份标示",
  "params": {
    "old_password":"旧的密码",
    "new_password":"新的密码"
  }
}

输出参数：
{
  "sn":"sn_6",
  "success":"true"
}
</code></pre>



# 7、联系人（添加、拒绝、接受、删除、联系人列表）
<pre><code>输入参数
{
  "sn": "sn_7",
  "service": "user",
  "method": "contact",
  "token":"用户身份标示",
  "params": {
    "action":"add / reject / accept / delete /list",
    "contact_id":"列表时不传此属性，其余动作时此属性表示目标人的userid"
  }
}

输出参数 ：
当 action ＝ list 时

{
  "sn":"sn_7",
  "success":"true",
  "entity":{
    "contacts":[
      {"id":"用户id","icon":"头像","nickname":"昵称"},
      ...
    ]
  }
}

当 action = add / reject / accept / delete 时
{
  "sn":"sn_7",
  "success":"true"
}
当 action = add / reject / accept / delete 接口调用成功时，
content_id 对应的 app 用户会收到 emsg_server 推来的 “添加、拒绝、接受、删除” 好友消息，格式如下：
{
  "envelope":{
    "id":"xxxx",
    "type":1,
    "from":"发起人jid",
    "to":"content_id@domain",
    "ack":1
  },
  "payload":{
    "attrs":{
      "message_type":"contact",
      "action":"add/reject/accept/delete",
      "contact_icon":"好友的头像",
      "contact_nickname":"好友昵称",
      "contact_id":"好友的用户id"
    }
  }
}
</code></pre>



# 8、查找用户
<pre><code>输入参数
{
  "sn": "sn_8",
  "service": "user",
  "method": "find_user",
  "token":"用户身份标示",
  "params": {
    "email":"按邮箱查找，两个条件二选一，如果都传，则以 email 为主",
    "nickname":"按昵称模糊查找"
  }
}

输出参数：
{
  "sn":"sn_8",
  "success":"true",
  "entity":{
    user_list:[
      {
        "id":"userid"
        "icon":"用户头像 url",
        "nickname":"昵称",
        ...
      },
      ...
    ]
  }
}
</code></pre>


# 9、退出登陆
<pre><code>输入参数
{
  "sn": "sn_9",
  "service": "user",
  "method": "logout",
  "token":"用户身份标示",
  "params": {}
}

输出参数：
{
  "sn":"sn_9",
  "success":"true"
}
</code></pre>

# 10、坐标同步
<pre><code>输入参数
{
  "sn": "sn_10",
  "service": "user",
  "method": "set_geo",
  "token":"用户身份标示",
  "params": {
    "geo":"坐标格式: lat,lng"
  }
}

输出参数：
{
  "sn":"sn_10",
  "success":"true"
}
</code></pre>

# 11、查找附近的人
<pre><code>输入参数
{
  "sn": "sn_11",
  "service": "user",
  "method": "find_user_by_geo",
  "token":"用户身份标示",
  "params": {
    "geo":"坐标格式: lat,lng",
    "gender":"性别：男／女，如果传空则忽略此条件",
    "page_size":"每页几条，默认20",
    "page_no":"第几页，从0开始"
  }
}

输出参数：
{
  "sn":"sn_11",
  "success":"true",
  "entity":{
    user_list:[
      {
        "id":"userid"
        "icon":"用户头像 url",
        "nickname":"昵称",
        "gender":"性别",
        "dist":"距离，单位公里",
        "last_time":"YYYY-MM-dd HH:mm:ss",
        "ts":"10位int时间戳，精确到秒",
        ...
      },
    ...
    ],
    "page_size":"每页多少条",
    "page_no":"当前页",
    "total_count":"总数"
  }
}

-----------
实例
-----------

{
    "sn": "sn_11",
    "success": true,
    "entity": {
        "page_no": "0",
        "total_count": 7,
        "user_list": [
            {
                "dist": 0,
                "icon": null,
                "gender": "女",
                "last_time": null,
                "nickname": "hhhd",
                "ts": null,
                "id": "20"
            },
            {
                "dist": 0,
                "icon": "http://fileserver.qiuyouzone.com/fileserver/get/fad2b14eaacb4947897f3027eb3506b6",
                "gender": "男",
                "last_time": "2016-05-10 21:52:48",
                "nickname": "111",
                "ts": 1462888368,
                "id": "7"
            },
            {
                "dist": 0.08527150740839747,
                "icon": null,
                "gender": "男",
                "last_time": null,
                "nickname": "zzss",
                "ts": null,
                "id": "32"
            },
            {
                "dist": 0.1111950797340789,
                "icon": "http://fileserver.lczybj.com/fileserver/get/2360fb4f10e244e097c23bc7d8b8b124",
                "gender": "女",
                "last_time": null,
                "nickname": "公仆",
                "ts": null,
                "id": "28"
            },
            {
                "dist": 0.14012737756792645,
                "icon": null,
                "gender": "男",
                "last_time": null,
                "nickname": "测试2",
                "ts": null,
                "id": "16"
            },
            {
                "dist": 0.23817813800827262,
                "icon": null,
                "gender": "男",
                "last_time": null,
                "nickname": "阿布",
                "ts": null,
                "id": "33"
            },
            {
                "dist": 0.24327041480796135,
                "icon": null,
                "gender": "男",
                "last_time": null,
                "nickname": "测试号",
                "ts": null,
                "id": "15"
            }
        ],
        "page_size": "20"
    }
}
</code></pre>


