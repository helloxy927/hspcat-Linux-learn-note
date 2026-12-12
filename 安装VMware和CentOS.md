本机安装版本：vm17.6.3、CentOS

VMware workstation安装网址：https://github.com/201853910/VMwareWorkstation
CentOS安装网址：https://vault.centos.org/7.6.1810/isos/x86_64/
选择	CentOS-7-x86_64-DVD-1810.iso 版本

安装过程中遇到的问题：只有一个问题，如下。

VMware Workstation 报错：vmx86 驱动版本不匹配 / VMDB 错误 -14
（问题现象、原因、解决办法、答疑）

一、现象

启动虚拟机时先弹窗：
　与 vmx86 驱动程序的版本不匹配：预期为 417.0，实际为 416.0。
　驱动程序“vmx86.sys”的版本不正确。请尝试重新安装 VMware Workstation。
　未能初始化监视器设备。

点“确定”后又弹：
　传输 (VMDB) 错误 -14: Pipe connection has been broken。

二、一句话结论

主程序是 17.6.3，要求 vmx86 驱动为 417.0；但系统里实际存在并加载的 vmx86.sys 还是 17.5.x 的旧驱动（416.0）。
安装程序其实早就把新驱动放好了（SET1402.tmp），只等“下次真正启动”时替换，但这个替换一直没有执行。

三、当时检查到的证据（只读命令）

1. 已安装版本：VMware Workstation 17.6.3 build-24583834，装在 D:\devSoftware\VMware Workstation
2. vmware.exe、x64\vmware-vmx.exe 均为 17.6.3（2025-02-20）
3. vmnet.sys、vmnetadapter.sys、vmnetbridge.sys 均为 17.6.0.0（2025-02-20）
   —— 说明升级安装本身成功，只有 vmx86 这一个驱动没换掉
4. C:\Windows\System32\drivers\vmx86.sys
   版本 17.0.0.0 build-21101281，日期 2024-04-30 —— 旧驱动（416.0）
5. vmx86 服务状态：RUNNING，启动类型 AUTO_START，路径 \SystemRoot\system32\DRIVERS\vmx86.sys
6. C:\Windows\System32\drivers\SET1402.tmp
   版本 17.6.0.0 build-24037534，日期 2025-02-20，微软 WHQL 签名有效
   —— 这就是本该装进去的新驱动
7. 注册表 HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\PendingFileRenameOperations
   里挂着一条待办：SET1402.tmp → vmx86.sys（带 ! 表示覆盖已存在文件），一直没执行
8. HiberbootEnabled = 1，即快速启动是开着的
9. 修复并重启后复查：SET1402.tmp 已消失、待办项已清空、vmx86.sys 已变成 17.6.0.0 build-24037534

四、原因链（重点理解这一段）

1. VMware 由两部分组成：
   用户态程序（vmware.exe、vmware-vmx.exe 等）和内核驱动（vmx86.sys、vmnet*.sys 等）。
   两者必须同代配套。主程序启动时会读驱动的内部版本号做校验。
   报错里的 417.0 / 416.0 是驱动内部版本号，不是 17.x 这种产品版本号。

2. vmx86.sys 是内核驱动，一旦被加载，文件就被系统锁定，安装程序无法直接覆盖（会报共享冲突）。

3. 所以安装/升级程序的标准做法是：
   先把新驱动落成临时文件（这里叫 SET1402.tmp），
   再往注册表 PendingFileRenameOperations 写一条“下次启动时把 A 换成 B”的待办，
   由系统在下次启动、驱动加载之前完成替换。

4. 快速启动（HiberbootEnabled=1）改变了“关机”的含义：
   “关机”不是真关机，而是把内核会话休眠到 hiberfil.sys；
   下次按电源键是恢复这个休眠会话，不经过完整的启动初始化流程，
   所以 PendingFileRenameOperations 里的待办不会执行。
   只有“重启”始终是完整启动，才会执行待办。

5. 结果：新驱动在 SET1402.tmp 里躺了 20 多个月，vmx86.sys 一直是旧的 416.0。
   主程序拿 417 的期望值去校验，读到 416，直接拒绝 → “未能初始化监视器设备”。

6. vmware-vmx.exe（真正跑虚拟机的进程）启动失败，
   vmware.exe 与它之间的命名管道连不上 → “VMDB 错误 -14: Pipe connection has been broken”。
   所以 -14 是结果，不是独立故障，修好驱动它自然消失。

五、解决办法（方案 A，实测有效）

前提：以管理员身份打开 PowerShell；先关掉所有 VMware 窗口和虚拟机。
整个方案的核心就三步：停驱动 → 覆盖文件 → 完整重启。

步骤：

# 0. 清掉可能残留的 VMware 进程
Get-Process vmware,vmware-vmx,vmware-authd -ErrorAction SilentlyContinue | Stop-Process -Force

# 1. 停止 vmx86 驱动，解除文件占用（关键）
sc.exe stop vmx86
sc.exe query vmx86
# 确认 STATE 为 STOPPED

# 2. 用安装程序已经放好的新驱动覆盖旧驱动
Copy-Item 'C:\Windows\System32\drivers\SET1402.tmp' 'C:\Windows\System32\drivers\vmx86.sys' -Force

# 3. 校验版本
(Get-Item 'C:\Windows\System32\drivers\vmx86.sys').VersionInfo.ProductVersion
# 应输出 17.6.0.0 build-24037534

# 4. 启动驱动，然后必须用“重启”（不是关机再开机）
sc.exe start vmx86
shutdown /r /t 0

如果第 1 步 sc stop 提示无法停止或拒绝访问：
　先确认确实是管理员权限；仍有问题说明有句柄占用（VM 没关干净、安全软件等）。
　备选：改用安全模式替换，或用 bcdedit 设置 safeboot 后重启再复制，最后撤销设置。

六、答疑：不执行方案 A，只重启能好吗？

能。理论上，重启是完整启动，系统会执行那条待办替换，把 SET1402.tmp 换成 vmx86.sys，
问题应该自行消失。

本次证据也支持这一点：方案 A 执行完、重启之后，SET1402.tmp 被系统删除、
注册表待办项被清空，说明重启确实执行了替换（把同版本文件又覆盖了一遍，无副作用）。

那为什么之前一直没好？
最可能的原因是：这台机器平时只用“关机→再开机”或睡眠/休眠，没有真正“重启”过。
快速启动让“关机”变成休眠恢复，待办永远轮不到执行。

所以两种做法的区别是：
　只重启 —— 可能好，但取决于系统是否真的执行了待办，不可控；
　方案 A —— 手动把同一件事做掉，先停驱动解除锁定再覆盖，确定能成。

另外两个细节：
1. 为什么不直接复制、非要先 sc stop？
   驱动运行中文件被锁，直接 Copy-Item 会报“文件正在使用”，必须先卸载驱动。
2. 为什么复制完还要重启？
   驱动已经被加载的是旧二进制，只有重启才会从磁盘重新加载新驱动；
   同时这次重启也顺带消费掉了那条待办。

七、善后与预防

1. 关闭快速启动，避免下次升级重演：
   控制面板 → 电源选项 → 选择电源按钮的功能 → 取消“启用快速启动”
   或管理员执行：powercfg /h off（会同时关闭休眠）

2. 以后升级 VMware 的正确姿势：
   先关掉所有虚拟机和 VMware 窗口，安装完成后点“重启”，不要用“关机再开机”。

3. 以后遇到同类“版本不匹配”，按这个顺序查（只读）：
   (Get-Item C:\Windows\System32\drivers\vmx86.sys).VersionInfo
   sc.exe query vmx86
   Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager' -Name PendingFileRenameOperations
   再看 HiberbootEnabled 是否为 1

八、一句话总结

主程序和内核驱动必须版本配套；VMware 用“临时文件 + 下次启动替换”绕过驱动文件占用；
而快速启动让“关机”不再触发启动流程，待办永久挂起，于是新旧混装；
办法是停驱动、直接覆盖、再重启；-14 只是驱动起不来导致的连带报错。

需要我再补一版更短的“速查卡”（只留现象、原因一句话、三条命令），或者把这份笔记存成 .txt 文件给你吗？
