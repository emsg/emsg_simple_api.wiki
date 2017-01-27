# 1、创建群聊
<p>最简单的方式，演示群聊功能，功能类似于讨论组</p>
<p>没有群主这个概念，任何群成员都可以拉联系人到组内</p>
<pre><code>输入参数
{
  "sn": "sn_1",
  "service": "group",
  "method": "create",
  "token":"token",
  "params": {
    "name":"群名称，默认由两个群成员名组成，例如：'田总、萧总、...'",
    "comment":"描述",
    "users":["uid",...]
  }
}

输出参数：
成功：
{
  "sn":"sn_1",
  "success":"true",
  "entity":{
    "gid":"群id,得到群id才算创建成功"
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

--------------------
群成员会收到如下推送：
--------------------
{
  "envelope":{
    "id":"xxxx",
    "type":2,
    "gid":"群id",
    "from":"创建人jid",
    "to":"群成员jid",
    "ack":1
  },
  "payload":{
    "attrs":{
      "message_type":"notify",
      "action":"create"
    }
  }
}
</code></pre>

# 2、添加群成员
<pre><code>输入参数
{
  "sn": "sn_1",
  "service": "group",
  "method": "add",
  "token":"token",
  "params": {
    "gid":"群id",
    "users":["新成员列表",...]
  }
}

输出参数：
成功：
{
  "sn":"sn_1",
  "success":"true",
  "entity":{
    "users":["全部成员列表",...]
  }
}

--------------------
群成员会收到如下推送：
--------------------
{
  "envelope":{
    "id":"xxxx",
    "type":2,
    "gid":"群id",
    "from":"添加人jid",
    "to":"群成员jid",
    "ack":1
  },
  "payload":{
    "attrs":{
      "message_type":"notify",
      "action":"add",
      "members":["新成员uid",...]
    }
  }
}
</code></pre>


# 3、获取群成员
<pre><code>输入参数
{
  "sn": "sn_1",
  "service": "group",
  "method": "get_user_list",
  "token":"token",
  "params": {
    "gid":"群id"   
  }
}

输出参数：
成功：
{
  "sn":"sn_1",
  "success":"true",
  "entity":{
    "users":["全部成员列表",...]
  }
}

</code></pre>



# 4、退出群
<pre><code>输入参数
{
  "sn": "sn_1",
  "service": "group",
  "method": "unsubscribe",
  "token":"token",
  "params": {
    "gid":"群id"   
  }
}

输出参数：
成功：
{
  "sn":"sn_1",
  "success":"true"
}

--------------------
群成员会收到如下推送：
--------------------
{
  "envelope":{
    "id":"xxxx",
    "type":2,
    "gid":"群id",
    "from":"退出成员的jid",
    "to":"群成员jid",
    "ack":1
  },
  "payload":{
    "attrs":{
      "message_type":"notify",
      "action":"del"
    }
  }
}
</code></pre>

# 5、与我相关的群
<p>通过 token 获取与我相关的群</p>
<pre><code>输入参数
{
  "sn": "sn_1",
  "service": "group",
  "method": "get_my_group",
  "token":"token"
}

输出参数：
成功：
{
  "sn":"sn_1",
  "success":"true",
  "entity":{
    "groups":[
      {"gid":"1","icon":["群头像","多图"],"name":"群名称","comment":"群描述","users":["1","2"]}
    ]
  }
}

</code></pre>

