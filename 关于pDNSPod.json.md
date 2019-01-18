运行后如果程序没有检测到配置文件将会自动创建
**pDNSPod.json**
```json
{
    "Login": { #账号认证和Token认证，其中Token是肯定可以用的，账号密码还没测试过，欢迎测试；如果两个都启用则优先使用Token
        "Account": {
            "enable": false,
            "username": "用户名",
            "password": "密码"
        },
        "Token": {
            "enable": false,
            "ID": "5位ID",
            "Token": "Token"
        }
    },
    "Domains": [# 如有多个域名请将下面的内容再复制一份
        {
            "enable": false,
            "domain": "域名",
            "sub_domain": "子域名，如是一级域名填@即可",
            "record_type": "记录类型，默认为A",
            "record_line": "域名线路，默认或电信或联通等等，中文即可",
            "value": "记录内容,如需自动获取请输入auto"
        },
        {
            "enable": false,
            ......
        },
        ......
    ]
}
```