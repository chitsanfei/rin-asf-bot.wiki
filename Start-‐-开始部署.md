# 快速创建ASF RinBot

## 第1步：下载ASF
- 从 [ASF发布页面](https://github.com/JustArchiNET/ArchiSteamFarm/releases)下载适合插件版本的ASF，通常最新版本没有问题。
- 从 [RinBot发布界面](https://github.com/MashiroSA/rin-asf-bot/releases)下载最新版本的插件。

## 第2步：解压文件
- 将下载的ASF文件解压到您的服务器目录。（如果是linux通常是/ASF-linux-x64，如果是windows通常是/ASF-win-x64）

## 第3步：配置
- 导航至ASF的 `config` 目录。
- 为您的机器人创建一个JSON配置文件，例如 `Bot.json`。
- 为您的ASF创建一个`ASF.json`
- 导航至ASF的 `plugins` 目录。
- 将插件放置在里面。（插件的名字通常叫`ArchiSteamFarm.CustomPlugins.Rin.dll`）

## 第4步：编辑配置文件
- 用文本编辑器打开 `Bot.json`。
- 填写必要的字段：
```
{
  "CustomGamePlayedWhileIdle": "机器人工作中哦！",  // 机器人的状态
  "Enabled": true, // 机器人启用
  "Paused": true, // 机器人停止挂卡
  "SteamLogin": "", // 填写你需要用来做机器人的Steam账号
  "SteamMasterClanID": XXXXXXXXX, // 填写你需要服务的组的组ID，请参照文末的如何获取组的64位ID
  "SteamUserPermissions": {
    "XXXXXXXX": 3,  // 这里的XXX填写管理者的64位ID，请自行搜索如何获取用户的64位ID，色图记住权限必须给到2及以上，不能随意给，因为ASF有内置的一些功能能被调用。
    "XXXXXXXX": 2
  }
}
```
- 保存文件。
- 用文本编辑器打开 `ASF.json`。
- 填写必要的字段：
```json
    {
  "SteamMessagePrefix": "", // 留空机器人回复的前缀
  "UpdateChannel": 0 // 不更新
    }
```

## 第5步：启动ASF
### 对于Linux
- 运行 `./ArchiSteamFarm` 文件。
```
Screen -S ASF
./ArchiSteamFarm
```
### 对于Windows
- 直接运行ArchiSteamFarm.exe

## 第6步：机器人管理
- ASF将启动并在第一次询问账户凭据登录Steam，后续不需要再输入密码，除非凭据过期。
- 使用ASF控制台或通过Steam聊天来管理您的机器人。

# 另请参阅
[如何获取组64位ID](https://www.bing.com/search?q=%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96Steam%E7%BB%84I)