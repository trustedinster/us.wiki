GitHub页面URL缩短器这是一个最小的URL缩短器，可以完全托管在GitHub页面上。 它不需要维护任何服务器或数据库，可以完全免费托管在GitHub上！

要添加新的短链接，请添加标题为要缩短的链接的期刊（包括http（s）：//），并将其添加到https://github.com/nelsontky/gh-pages-url-shortener-db/issues。

新创建的短网址可通过nlsn.cf/{issue_number}访问

与许多URL缩短器不同，这个不需要数据库，使用GitHub问题形式的“数据库”，可以完全托管在GitHub页面上。

不需要磅号-短URL看起来很干净，如下所示：nlsn.cf/1而不是像这样：nlsn.cf/#1。

灯泡这是怎么工作的？ 感谢@kidGodzilla提供了非常简洁的解释https://github.com/nelsontky/gh-pages-url-shortener/issues/5#issuecomment-728040879。

404. html处理所有请求小型javascript片段通过JSON API获取GitHub问题的JSON表示，并以URL形式重定向到问题标题。 利润？ 太阳镜这太酷了！ 我怎么能用我自己的域名？！ 免责声明：这种方法创建一个网址缩短是黑客，并不意味着是可靠的。 请务必自担风险！

在克隆fork之前先派生repo。 为你的分支库设置GitHub页面。 在分叉的存储库中，点击设置选项卡并向下滚动到GitHub页面部分。 然后选择主分支源并单击“保存”按钮。 如何创建GitHub页面如果您使用自己的域名：为GitHub页面设置您的域名。 将CNAME文件中的URL更改为您的域。 如果您使用的是GitHub页面的默认域名，例如https：//.github.io//，请删除CNAME文件。 更改变量路径_段_至_跳过= 0;在404.html的顶部，变量路径_段_至_跳过= 1;。 这是因为GitHub域名在主机名之后有一个额外的路径段（repo名称）。 创建一个新的存储库作为数据库。 (Or你可以使用你的forked repo）更新变量GITHUB_ISSUES_LINK =“";随后相应地在404.html的顶部。 GITHUB_ISSUES_LINK的格式：https：//api.github.com/repos/ {所有者}/{repo}/问题/记住结尾的/！ 把你的修改推到你的分叉回购协议中，你的低成本和酷酷的URL缩短器就可以使用了！ fork_and_knife特色餐叉要在此展示您的餐叉，请编辑此部分并打开PR！

eexit.github.io/s - 创建了一个bash脚本，允许直接在命令行上缩短URL！ 看看他的脚本https://github.com/nelsontky/gh-pages-url-shortener/issues/49#issue-745134937。  gh-short-url -一个npm命令行工具，使用GitHub页面来转换短URL。