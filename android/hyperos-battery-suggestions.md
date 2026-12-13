# 关闭小米手机管家「发现 3 个可优化耗电项」通知

手机管家会提示「发现3个可优化耗电项，正在影响电池使用」。在实测的 K80 上，「省电与电池 → 更多电池功能」没有「省电优化提醒」开关，但后台仍然读取这个选项。可以通过手机管家自己的配置接口关闭它，无需禁用整个通知渠道。

**实测环境**　Redmi K80（miro），国行 OS2.0.15.0.VOMCNXM，手机管家 11.1.0-250911.0.1。其他版本的接口和行为可能不同。

## 1. 确认当前状态

在电脑终端运行以下命令，确保只连接了目标手机，且设备状态为 device。

~~~sh
adb devices
adb shell
~~~

以下命令均在手机 shell 内逐行执行。运行 su 后，在手机上允许此次 Root 请求。

~~~sh
su
id
~~~

确认输出包含 uid=0。定义两个仅在当前 shell 中有效的函数，方便读取和修改同一项配置。

~~~sh
read_suggestion() {
  content call --uri content://com.miui.securitycenter.remoteprovider --method callPreference --arg GET --extra type:i:1 --extra key:s:key_show_battery_power_save_suggest --extra default:b:true
}
set_suggestion() {
  content call --uri content://com.miui.securitycenter.remoteprovider --method callPreference --arg SET --extra type:i:1 --extra key:s:key_show_battery_power_save_suggest --extra value:b:"$1"
}
read_suggestion
dumpsys activity service com.miui.securitycenter/com.miui.powercenter.provider.PowerSaveService | grep 'Battery power save suggest notification switch enabled'
~~~

实测开启时，两行结果如下。

~~~text
Result: Bundle[{key_show_battery_power_save_suggest=true}]
Battery power save suggest notification switch enabled: true
~~~

GET 在键不存在时默认返回 true，因此应同时核对服务输出。两项都为 false 表示已经关闭。如果服务没有输出、状态不一致或报权限错误，先核对版本和权限，暂停写入。

## 2. 关闭并验证

在同一个 Root shell 中执行。

~~~sh
set_suggestion false
read_suggestion
dumpsys activity service com.miui.securitycenter/com.miui.powercenter.provider.PowerSaveService | grep 'Battery power save suggest notification switch enabled'
grep 'key_show_battery_power_save_suggest' /data/data/com.miui.securitycenter/shared_prefs/remote_provider_preferences.xml
~~~

SET 返回 Result: null 在实测版本上属于正常现象。以下三处均显示 false，即可确认配置接口、运行中的服务和持久化文件一致。

~~~text
Result: Bundle[{key_show_battery_power_save_suggest=false}]
Battery power save suggest notification switch enabled: false
<boolean name="key_show_battery_power_save_suggest" value="false" />
~~~

实测无需重启。已经发出的通知仍需手动划掉。此操作只修改一个偏好值，不禁用后台任务或其他电池通知渠道。

## 3. 恢复提醒

如果重新打开了终端，先按第 1 步进入 Root shell 并重新定义两个函数。

~~~sh
set_suggestion true
read_suggestion
dumpsys activity service com.miui.securitycenter/com.miui.powercenter.provider.PowerSaveService | grep 'Battery power save suggest notification switch enabled'
~~~

两处均为 true 表示已重新开启。恢复开关不会立即触发通知。完成后用 exit 退出 Root，再用 exit 退出手机 shell。

## 为什么会反复提醒？

实测版本的本地逻辑和系统任务记录显示：

- 手机管家的 ConnectivityChangeJobService2（任务 210100）按 24 小时周期调度，需要网络，执行时刻可变。没有要求充电、设备空闲或电量充足。
- 提醒开启时，后台扫描发现至少 3 个问题才进入这条通知的时间判断。数量指优化项，可能与前台检测结果不同，也不代表有 3 个应用正在异常耗电。
- 首次符合条件且没有时间记录时，只记录时间。正常系统时间下，距离记录时间至少 72 小时才允许发送，发送后更新时间。因此不保证每三天准时出现。
- 通知 ID 为 2131890107，渠道为 com.miui.powercenter.high。实测任务完成约 2 秒后出现通知。该版本的数量与间隔阈值来自本地代码，未发现云端直接下发这条通知的证据。云配置是否间接影响扫描项目尚未验证。

手机管家更新或清除数据后，可重新执行第 1 步检查状态。
