# 目录
- [下载地址](#下载地址)
- [功能列表](#功能列表)
- [使用说明](#使用说明)
- [已知Bug](#已知Bug)
- [FAQ](#FAQ)

# 下载地址
[Github Release](https://github.com/shatyuka/Zhiliao/releases/latest)

[Xposed Repo](https://repo.xposed.info/module/com.shatyuka.zhiliao)

[蓝奏云](https://wwa.lanzous.com/b00tscbwd) 密码:1hax

# 功能列表
- 去启动页广告
- 去信息流广告
- 去回答列表广告
- 去评论广告
- 去分享广告
- 去回答底部广告
- 过滤视频
- 去信息流会员推荐
- 去回答圈子
- 去商品推荐
- 直接打开外部链接
- 禁止切换色彩模式
- 显示卡片类别
- 状态栏沉浸
- 解锁第三方登录
- 移除直播按钮
- 不显示小红点
- 隐藏会员卡片
- 隐藏会员按钮
- 隐藏热点通知
- 精简文章页面
- 左右划切换回答
- 移除下一个回答按钮
- 自定义过滤

# 使用说明
知了是知乎的一个Xposed模块，需要安装Xposed框架并激活知了。

~~太极·阴、Xpatch等需要重新打包的Xposed实现会破坏知乎的签名验证，导致知乎崩溃，暂时无解。~~

21.03.19更新：支持Xpatch，LSPatch。其他免root方式未测试。

# 已知Bug
- [x] ~~自定义过滤输入法不会自动收起~~ [#1](https://github.com/shatyuka/Zhiliao/issues/1)
- [x] ~~热更新可能会导致模块失效~~ [#2](https://github.com/shatyuka/Zhiliao/issues/2)
- [x] ~~最常访问去小红点失效~~ [#10](https://github.com/shatyuka/Zhiliao/issues/10)
- [x] ~~左右划切换回答失效~~ [#11](https://github.com/shatyuka/Zhiliao/issues/11)

# FAQ
- **知了主界面提示未激活？知乎看不到设置？功能无效？**
  - 确认Xposed功能正常，检查黑白名单、模块勾选状态。知乎和知了更新后可能需要重新勾选模块、重启手机以使模块生效。
- **支持哪些版本？**
  - 理论上自动兼容最新<u>官网渠道正式版</u>知乎，目前最低兼容版本为6.56.0。
  - 21.03.05更新：新增兼容play store版6.39.1，中间版本未做测试。
- **提示“知了初始化失败，可能不支持当前版本知乎”？**
  - 版本太低请更新，已是最新版可以先用回旧版本，然后等知了更新。
- **知乎放入太极崩溃**
  - 建议去找太极作者适配知乎，或者让知乎适配太极。
- **兼容play版知乎吗？**
  - ~~目前play版下架停更，最新版本停留在6.39.1，不兼容。~~
  - play版重新上架，兼容了兼容了兼容了。
- **自定义过滤多个关键字怎么写**
  - 用或|，建议学习[正则表达式](https://www.runoob.com/regexp/regexp-tutorial.html)
- **可以破解盐选会员吗？可以看会员文章吗？**
  - [点我](https://www.zhihu.com/xen/market/vip-privileges)解锁盐选会员。
- **知了主界面显示已激活，知乎设置里面不显示知了**
  - 见[已知Bug](#已知Bug)，尝试更新知乎
- **Android R下xx功能失效**
  - ~~坐等Android R的Xposed修复bug~~
  - 应该修复了，用最新版Xposed。
- **能加上xxx功能吗**
  - 你自己写一个发Pull Request吧，造福大家。
- **我发现了个bug**
  - 提issue，描述复现过程，有截图可以配上截图。如果是功能失效或崩溃问题可以附上Xposed log（清空log后复现一次）。
- **捐赠有什么用？会有新功能吗？**
  - 捐赠全凭自愿，属于对作者的鼓励，不会解锁新功能。（但我会很高兴的说