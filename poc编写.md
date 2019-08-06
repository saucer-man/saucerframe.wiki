框架与POC的接口调用位于/lib/controller/engine.py，POC接收目标url，返回`Retry(2)`|`True(1)`/`False(0)`，当return其他内容时，则直接输出该内容。

**注意：poc中的函数命名必须为`poc`，或者在/lib/core/setting中修改/增加支持的函数命名**

**程序封装了requests模块，可以添加代理和随机ua，所以需要用到requests时请使用from lib.core.Request import request**

示例:

1、编写一个简单POC验证是否存在git信息泄露，这里我们验证目录下是否存在`/.git/config`。

```python
from lib.core.Request import request 
def poc(target_url):
    url = 'target_url'+'/.git/config'
    try:
        r = requests.get(url)
        if r.status_code == 200 and 'repository' in r.text: # 如果在git信息泄露
            return True # 也可以返回1
        else: # 不存在信息泄露
            return Flase #也可以返回0
    except ConnectionError:
        return 2     # 把target_url再次加入任务队列重新验证(本次验证作废)
```

2、编写爆破脚本，指定目标为爆破密码

```python
def poc(target_password):
    url = 'http://xxx.com/login.php?pass=' + target_password
    try:
        r = requests.get(url)
        if 'success' in r.text:
            return True  # 验证成功，屏幕结果输出为123456
            # return url   # 返回其他字符串，屏幕结果输出为"http://xxx.com/login.php?pass=123456"
            else
        return False # 验证失败，无输出
        return 0     # 同上
    except ConnectionError:
        return 2     # 把target_url再次加入任务队列重新验证(本次验证作废)
```

**建议在脚本中增加错误处理，否则发生错误，整个程序则会停止。**

```python
def poc(url)
    try:
    # 这里写脚本
    except:
        return False
```

扩展：
如果想不仅仅是简单的返回true/false，目前还支持返回字符串和数组结果。比如poc可直接检测漏洞并getshell，那么可以返回shell地址，程序接收到字符串会直接作为信息打印并保存日志。也可以返回多个shell地址组成的数组，效果同上。


# 关于POC库

目前程序暂时由一人维护，因为精力能力有限，如果您在利用本框架中编写了POC，欢迎贡献出您的POC，可以邮箱联系我(我的邮箱w502325@qq.com)。我会在[wiki](https://github.com/saucer-man/saucerframe/wiki/%E6%B5%8B%E8%AF%95%E8%84%9A%E6%9C%AC)贴出插件信息和作者。