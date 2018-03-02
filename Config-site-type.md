# 站点类型设置
## 什么是站点类型
站点类型主要用于将不同架构的PT站分类，目前国内PT站除个别以外，大部份均为 `NexusPHP` 架构，所以通常情况下，默认配置中的内容即可使用。

## 如何确定站点类型
通常会在网站的最下方显示，如：![Powered by NexusPHP](images/Powered-by-NexusPHP.png)

# 各字段填写说明
![站点类型设置](images/config-site-type.png)
## 名称
这个随意，好记即可；

## 搜索页面
用于搜索种子的页面地址，一般情况下为RSS页面，也可以是站内的搜索页面，可能需要 passkey；可在该地址中使用以下用关键字：
* `$rows$`: 在搜索参数中设置的每站返回数量；
* `$key$`: 当前搜索关键字；
* `$passkey$`: 当前站点已配置的 passkey；

## 返回类型
根据搜索页面返回的结果来确定，RSS一般为XML，其他通常为HTML；

## 获取搜索结果脚本
详见 [站点脚本样例](https://github.com/ronggang/PT-Plugin/wiki/Site-Script-Simple)

## 获取种子大小脚本
用于计算当前页的种子内容的大小；