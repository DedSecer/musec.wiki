#### dl_album(mid, ct=0, path, platform, download_info, uin, cookies, errcha, sformat)
* `mid`<*string*>: QQ音乐专辑详细信息页面URL中的一串标识符，如*叶惠美*的详细信息页面为`https://y.qq.com/n/yqq/album/000MkMni19ClKG.html`,则`mid`为`000MkMni19ClKG`。
* `ct`<*int*>: 从第*ct*首歌下载（顺序依据QQ音乐中的排列），默认为0。
* `path`<*string*>: 下载文件保存目录。
* `platform`<*string*>: 计算机的操作系统，可选值有`Darwin`(mac OS)、`Linux`、`Windows`和`Auto`,设置为`Auto`可以由python自动检查。
* `download_info`<*bool*>: 是否将歌曲信息保存到音乐文件中。
* `uin`<*string*>: `cookies`对应账号的QQ号。
* `cookies_str`<*dict*>: *y.qq.com*的cookie。
* `error_cha`<*string*>: 文件系统中文件名中的违规字符。一般设置为空，使用预设的违规字符。
* `sformat`<*string*>: 下载音乐的格式，目前仅支持`m4a`。

源文件:[downloader.py](https://github.com/DedSecer/musec/blob/master/downloader.py#L26)