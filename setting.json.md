* `uin`<*string*>: `cookies`对应账号的QQ号。
* `donwload_path`<*string*>: 下载文件保存目录。
* `download_info`<*bool*>: 是否将歌曲信息保存到音乐文件中。
* `platform`<*string*>: 计算机的操作系统，可选值有`Darwin`(mac OS)、`Linux`、`Windows`和`Auto`,设置为`Auto`可以由python自动检查。
* `error_cha`<*string*>: 文件系统中文件名中的违规字符。一般设置为空，使用预设的违规字符。
* `cookies_str`<*string*>: *y.qq.com*的cookie，格式为`xxx=xxx; xxx=xxx;...`。

源文件:[setting.json](https://github.com/dedSecer/musec/blob/master/config/setting.json)
