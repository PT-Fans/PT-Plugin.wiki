# 站点脚本样例

## 获取搜索结果脚本
该脚本会在搜索种子时执行，主要用于分析及获取下载链接；可用变量及方法说明：
* `result`: 表示已获取的搜索结果，有可能是XML、HTML或JSON，根据搜索页面返回的值决定；
* `site`: 当前站点地址；
* `system`: PT助手核心功能对象；
* `system.getSite`: 获取当前站点信息；
* `system.addSearchResult`: 将结果添加至显示列表，接受一个数组；

### 样例：
* NexusPHP，返回为XML类型数据
```js
var items = $(result).find('item');
var datas = [];
$.each(items, function(index, item) {
	item = $(item);
	var data = {
		title: item.find("title").text(),
		link: item.find("link").text(),
		downloadURL: item.find("enclosure").attr("url")+"&passkey="+system.getSite(site).passkey,
		size: formatSize(item.find("enclosure").attr("length")),
		date: (new Date(item.find("pubDate").text())).toLocaleString(),
		author: item.find("author").text(),
		source: site
	};
	datas.push(data);
});

system.addSearchResult(datas);
```

* TTG，返回为HTML数据
```js
var items = $(result).find('#torrent_table tr.hover_hr');
var datas = [];
$.each(items, function(index, item) {
	item = $(item);
	var id = item.attr("id");
	var url="https://"+site+"/rssdd.php?par="+(new Base64).encode("vvv"+id+"|||"+system.getSite(site).passkey+"zz");
	var data = {
		title: item.find(".name_left a").html(),
		link: "https://"+site+item.find(".name_left a").attr("href"),
		downloadURL: url,
		size: item.find("td:eq(6)").text().replace("\n"," "),
		date: item.find("td:eq(4)").html(),
		author: item.find("td:eq(9)").text(),
		source: site
	};
	datas.push(data);
});

system.addSearchResult(datas);
```