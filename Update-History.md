## Jackal Client Update History

by: @Wormwaker

Bilibili: https://space.bilibili.com/3494361276877525
Github: https://github.com/noexcept2005/JackalClient

CopyRight(C) 2025 - Wormwake Tech
All Rights Reserved

------------------------------------------------
v0.5a (DEVELOPING)
2024/11/30

1. 为 AntiPopups 模块添加配置：

	Others Judge Policy: 其他位置的判定政策。
	
		` Title: 只看标题是否含关键词。
		` Blacklist: 只看在不在黑名单。
		` Title or Blacklist: 上述其中一种就触发。
		
	删除：Use Additional Blacklist
	
2. 为 Close Enhance 添加配置：

	Method
	
		` EndSession: 发送终止会话消息
		` KillProcess: 直接终止进程
		
3. 为 KillMalware, KillEveryone 模块添加配置：

	Method: 方法。
	
		` Driver: 使用驱动。
		` Normal: 平常方法
		
4. 现在 Keystrokes 和 Keystrokes2 都可以调整颜色样式了（文本颜色和轮廓颜色）。
5. 发现 SetWindowDisplayAffinity 和 图腾动画不兼容。受影响的模块有：AntiCapture, BlackCapture。经过修改，这两个模块在启用的时候如果 AutoTotem 启用，则会启用失败。
6. 为启动器添加了图标。
7. 修改启动器的蓝奏云解析为动态解析。将会使用一个在线获取的直链解析接口列表，防止某一个失效。
8. 将 ProcessKill 的 Kill Name 改为 Kill Names (Sep with Semicolon)，意味着可以同时指定杀多个进程了，只要在 Kill PID 那里填0就可以了。
9. 将启动器里的所有含中文的 MessageBox 改为宽字符串格式，避免在非GBK系统上变成乱码。

------------------------------------------------
v0.4d
2024/11/28

1. 加载驱动前将会检查是否有管理员权限。如果没有则发出错误提示。
2. 为模块列表添加了信息额外显示，在HUD中添加了配置：

	Arraylist Info Gap: 列表信息空隙
	Arraylist Show Info: 列表显示信息
	Arraylist Info Color: 列表信息颜色
	
3. Music 模块新增对绝对路径的支持，以及对路径有效性的检查。
4. 颜色值现在支持填入十六进制色号了，例如 #000000
5. 启用了启动器的系统DPI缩放
6. 为 Config 选项卡添加：

	Network Check Website: 联网检查的网站URL，默认为百度。
	Network Module Force Online: 有些联网模块是否强制要求联网
	Elevate and Retry Admin Modules: 如果没有管理员权限时启用需要管理员权限的模块，是否自动提权后重试
		
		` Off: 禁用。
		` Standard: 标准提权。
		` UAC Bypass: 绕过提权。
		
	Client Executable Name Force Check: 客户端程序名称强制检查。如果名称不是 JackalClient.exe，就会立即退出。
	
	Work-in-progress Module: 是否允许启用未完成的模块。这个最好还是不要启用了，以免出事情。
		
		` Allow
		` Shift + Click
		` Deny
	
7. 修复 Livestream 模块中 Chatter Remote Execution (Riskful) 无效的问题。
8. 为 Livestream 添加配置：

	Title Color: 如果弹幕以标题形式显示，则标题的颜色预设。
	Title Font Size: 如果弹幕以标题形式显示，则标题的字号。
	
9. 现在 GUI 所有的圆角可以开关了：Round Corners

10. 现在开关菜单的快捷键可以自定义了：

	Menu Toggle Key 1: 默认为 RCtrl 
	Menu Toggle Key 2: 默认为 RShift
	
11. 修复了 Clipboard ESP 的编码错误问题。
12. 为 Clipboard ESP, Security ESP 添加自定义位置。
13. 新增模块： RubbishClean 清理系统垃圾：

	Async: 异步
	Auto Console: 是否自动启用控制台。
	
14. 为 NoPowerOptions 添加新的键值 NoClose
15. 添加模块： NoConsoleAltF4, 禁用旧版控制台的 Alt+F4 关闭。
16. 修复 ListHijacks 的 AutoConsole 无效的问题。
17. 为 MachineLock 锁机模块添加配置：

	Pause Keystrokes2: 暂停按键显示II的更新，以免密码泄露。
	Disable KeyLogger: 关闭键盘记录模块，以免密码泄露。
	
18. 为 GUI 选项添加：

	Remove Spaces in Module Names: 汉化未开启时，移除模块名称中的空格。
	Module Name Case Style: 模块名称大小写风格
	
		` Normal
		` Upper Case
		` Lower Case
		` Annoying Case: 大小写随机混着来
		
	Better Topmost: 更好的置顶，防止置顶出问题导致 HUD 在失去焦点后显示不出来
		
19. 由于 24H2 下 DisableHR 貌似会触发蓝屏，该模块现已被移除。
20. 为 MachineLock 锁机添加配置：

	Title Display: 展示标题
	Subtitle Display: 展示副标题
	Disable Logoff: 禁用注销
	
21. 将 Title 模块的 Title Font Size 字号移除，改为：

	Title Size:
	
		` Auto: 根据显示的字符串自动决定尺寸
		` Fixed: 固定尺寸
		
	Fixed Title Size: 固定尺寸的值
	Auto Title Size Scale: 自动模式的缩放比例。

22. 将 Title 模块的 Title Text 移除，改为：

	Title Text Mode: 文本模式。
	
		` Fixed: 固定文本。
		` Clipboard Text: 如果剪贴板格式为文本，则为这个文本。
		` List Random Element: 从列表随机选取。
		` List Loop: 列表循环播放。
		
	Fixed Title Text: 固定文本。
	Title Text List: 标题文本列表，你需要用英文分号分隔。
	List Current Index: 临时值，表示当前列表的索引。
	Check Topmost: 每次出现标题后再次给客户端窗口置顶并设置焦点。
	
23. 为 Shell 命令行模块添加配置：

	Exclusive Mode: 独占模式。打开后，HUD 和 GUI 会自动隐藏，直到命令行输入 break 或 exitshell 或 quitshell 命令。
	
	Theme: 主题。
	
		` Default: 默认
		` Cmd: 假冒命令提示符
		` PowerShell: 假冒 PowerShell
		` VS2022 Dev PowerShell: 假冒 VS 2022 开发者工具命令行
		` Metasploit: 假冒 Metasploit，包含炫酷的随机彩色字符画。
	
	
24. 为 Hidden 模块添加配置：

	Hide Console: 隐藏控制台。以前是一定会隐藏的。
	Disable Client Keybind When Hidden: 隐藏后，是否禁用客户端一切快捷键。这个配置原来是属于 Config 选项卡的，现在搬过来。
	
25. 添加客户端命令：

	exclusive: 切换命令行独占模式。
	admin: 启用管理员。
	system: 启用系统权限。
	ti/trustedinstaller: 启用ti权限。
	killshell/terminateshell: 强制退出命令行 (使用 TerminateThread)
	chat: 【有BUG，先不要用：无法正常获取环境变量】用 Dashscope AI 与AI对话。注意：没有上下文。
	
	现在可以识别一些基础的cmd命令，可以直接输入了。例如：tasklist, help
	
26. 由于 ListDrivers 模块会导致崩溃，现已加入正在维修的模块列表。
27. 修复了 Crosshair 的一个键名错误。
28. 修改 KillAV 模块为驱动模式，添加配置：

	Method: 方法。
	
		` Driver: 使用驱动。
		` Normal: 平常方法，当然是不可能可以的。
		
29. 添加模块：KillHuorong，使用驱动程序杀死火绒进程。
30. 修复模块 RootProgram 通知里的一个字符串类型错误。
31. 为 Ruler 模块添加配置：

	Line Color: 线条颜色
	Line Width: 线条宽度
	Info Font Size: 信息字号。
	
32. 添加模块： TitleChanger，根据规则自动修改前端窗口标题。

	Keep: 是否保持。如果关闭，开启一瞬间只操作一次就关闭。
	Check Cooldown: 检查冷却时间 (毫秒)
	
	Target: 目标窗口
	
		` Foreground: 前端窗口
		` PointAt: 鼠标指向的窗口
	
	Pattern: 修改后的样式。
	
		` Clear: 清空
		` Fixed: 固定
		` Random: 随机标题
		` Timestamp: 时间戳
		` Word Replace: 替换指定词汇
		
	Fixed Title: 固定的标题。
	Word Replace Old: 词语替换的旧词
	Word Replace New: 词语替换的新词
	
33. 为未完成模块添加了新的图标 wip.png。

------------------------------------------------
v0.4c
2024/11/22

1. 在 Config 选项卡加入：

	Network Check Cooldown (ms): 联网检查冷却时间（毫秒）。
	Network Online Status Change Notify: 网络在线状态变化时通知：“网络已连接”和“网络已断开”。
	
2. 为 Crosshair 准星模块添加：

	Crosshair Hollow Enabled: 鼠标周围是否不绘制准星线
	Crosshair Hollow Radius: 鼠标周围准星不绘制的半径
	
3. 改良模块列表HUD的动画。
4. 添加模块： Topmost， 置顶/取消置顶目标窗口。

	Target: 目标窗口。
		` Foreground: 前端窗口。
		` PointAt: 鼠标指向的窗口。
		
	Operation: 操作。
		` Auto: 如果不置顶就置顶，如果置顶就取消置顶。
		` Topmost
		` Untopmost
		
	Notify: 是否通知该窗口的标题和类名以供确认。
	
5. 在 GUI 选项卡添加：

	Tab Theme Color: 标签默认的主题颜色（默认是灰色）。请用分号分隔RGB，写成R;G;B的形式（或者R;G;B;A）。你可以在输入的时候按下 Ctrl + G 直接在弹出的面板中选择一种颜色。
	
	Module Text Color: 模块文本颜色
	Module Text Color (Unavailable): 不可用的模块的文本颜色
	Top Tab Text Color: 顶部选项卡文本颜色
	Module Hover Background Color: 鼠标悬停模块背景颜色
	
6. 稍微修改了一下不死图腾的触发动画视频。
7. 为 Gatekeeper 添加配置：

	Comm File Check Cooldown (ms): 通信文件检查冷却 (毫秒)
	
8. 修复 Anti Debug 报错的问题。
9. 修复 Anti360Ad 在系统权限下 %AppData% 路径错误的问题。
10. 修复部分模块 Auto Console 在启用 Console 的情况下不会弹出控制台的问题。
11. 为 AntiPopups 模块添加配置：

	Chain LegitMouseClick Internal Delay (ms): 链式关闭过程中，合法鼠标点击按下和松开之间的延迟时间（毫秒）。
	Chain Allow Move Window Out: 链式关闭过程中，是否允许把窗口直接移出屏幕。
	Chain LegitMouseClick Internal Delay (ms): 链合法鼠标点击内部延迟 (毫秒)
	Chain LegitMouseClick X Margin Min: 链合法鼠标点击横向偏移最小值
	Chain LegitMouseClick X Margin Max: 链合法鼠标点击横向偏移最大值
	Chain LegitMouseClick Y Margin Min: 链合法鼠标点击纵向偏移最小值
	Chain LegitMouseClick Y Margin Max: 链合法鼠标点击纵向偏移最大值
	
	
	将 BottomRight Judge Policy 的默认值改为 Size or Blacklist
	
12. 添加模块：Anti Webpage，发现浏览器网页标题中有奇怪的关键词后，进行操作。

	Async：是否异步检查。
	Check Cooldown: 检查的冷却时间（毫秒）
	Target Window：目标窗口
	
		` Foreground: 检查前端窗口
		` PointAt: 检查鼠标指向的窗口
		
	Only On Browser: 如果目标窗口不是浏览器，就不进行判定
	
	Operation: 操作。
		` Off
		` Close Page: 按下 Ctrl+W 关闭网页
		` Close Window: 关闭窗口
		
	Ctrl+W Internal Delay (ms): Ctrl+W 中W键按下和松开之间的间隔时间（毫秒）
	
	Title Keywords 1 Enabled: 标题关键词列表1是否启用
	Title Keywords 1: 标题关键词列表1
	Title Keywords 2 Enabled: 标题关键词列表2是否启用
	Title Keywords 2: 标题关键词列表2
	Title Keywords 3 Enabled: 标题关键词列表3是否启用
	Title Keywords 3: 标题关键词列表3
	Title Keywords Custom Enabled: 标题关键词列表自定义是否启用
	Title Keywords Custom: 标题关键词列表自定义
	
	Notify Mode: 通知模式
		` Notify
		` Chatter: 弹幕
		
	Chatter Color: 弹幕颜色
	

13. 对于配置中的颜色值（以分号分隔），现在你可以使用下面的预设了：

		black
		white
		red
		green
		blue
		yellow
		cyan
		magenta
		gray
		grey
		orange
		purple 
		brown
		pink
		lightgray
		lightgrey
		darkgray
		darkgrey
		gold
		silver
		violet
		navy
		teal
		maroon
		olive
		lime
		aqua

14. 为 Anti360Ad 模块添加配置：

	对下面三个广告进程的移除操作
	MultiTip.exe
	sesvcr.exe
	360SpeedldHealth.exe
	
	Kill 360 Ad Processes: 杀死 360 广告进程
	Remove 360 Suspended Ball: 移除 360 悬浮球（需要管理员权限的）
	
15. 添加模块：Kill360AdProc，就是上面的杀死 360 广告进程。你可以设置一个快捷键实现便捷操作。最好的方法是打开 Anti Popups，且启用对广告进程的自动击杀。

16. 添加使用驱动的模块： AntiProcCreate，启用后将因为打印机缺纸（即使你没有打印机，但是就是缺纸），阻止进程创建。
	添加了一个驱动程序：Kernel1.sys
	
17. 为使用驱动程序的模块添加了一个新的图标 driver.png
18. MouseTrails 和 NoAnimation 模块的异步打开后，无法关闭模块。所以改成下面的配置：

	Async When Enabling: 默认开启
	Async When Disabling: 默认关闭
	
19. Config 选项卡里添加：

	Force Driver Modules Admin: 强制那些要用驱动的模块需要管理员权限。按理说如果驱动已经加载成功，向驱动通信不需要管理员权限。但是驱动在启动客户端前就加载成功的机率很小。
	
	Check Client Privileges Status: 是否定期检查客户端的权限状态。按理说这是不需要开启的，因为进程权限从启动开始就是定好的。除了特殊情况。
	
	Check Client Privileges Cooldown (ms): 这个检查的冷却时间（毫秒）。
	Disallow Driver ProcessKill (Suggest)：杀进程不允许用驱动法 (推荐)。这意味着如果关闭该选项，则会在杀进程的时候把驱动法放在最后一步，后果自行承担。驱动法只能在有管理员权限的情况下使用，而且将自动加载驱动。
	
	为了防止误触模块，做了如下两个修改：
	(1) 修改 Block Unsafe Modules 为 Unsafe Modules:
	
	` Deny
	` Shift + Click: 按住 Shift 单击才能启用。
	` Allow
	
	(2) 修改 Block Driver Modules 为 Driver-Used Modules:
	
	` Deny
	` Shift + Click: 按住 Shift 单击才能启用。
	` Allow
	
20. 添加模块：Calc （计算器）
21. 添加模块：DiskMissing，可以制造磁盘消失的假象。

	Keep: 保持发送信号（推荐）。如果不保持发送，刷新一下磁盘就出来了。
	Signal Cooldown (ms): 发送信号的冷却时间（毫秒）
	Missing Drives: 丢失的驱动器。
		` System Drive: 系统盘。
		` All: 所有磁盘。
		` Custom: 自定义。
		
	Custom Missing Drives: 自定义的驱动器列表，你需要用分号分隔盘符字母。例如：C;D;E

22. 为模块 Volume 添加配置：

	Limit System Volume: 是否限制系统音量到下面的区间：
	System Volume Min
	System Volume Max
	
23. 添加使用驱动的模块：Elevator，使用驱动程序提升目标进程权限。
	使用了驱动 Kernel1.sys
	
	Process Name (Empty For Any)
	Process Id (Zero For Any)
	Max Process Count
	
24. 为 System 模块添加配置：

	System Privilege Check Method： 检查是否有系统权限时使用的手段。
	
		` Membership: 检查成员资格
		` Whoami: 调用 whoami.exe
		
25. 新增模块 Force Terminator：使用驱动程序强制终止目标进程。
	使用了驱动 Kernel1.sys
	
	Async: 是否异步
	Close Menu: 是否关闭 ClickGUI
	Process Name (Empty For Any)
	Process Id (Zero For Any)
	Max Process Count
	Confirm Before Termination: 是否在终止每个进程前弹窗确认，你可以选是、否和取消。
	
26. 为 KeyDisabler 添加一个新模式：Ctrl, Win, Alt
27. 为 MouseDisabler 添加配置：

	Allow Move: 是否允许移动。
	ALLOW NO KEYBIND: 是否允许不绑定按键（不要开启）。
	
28. 添加模块：MachineLock，用于锁机。请谨慎使用。

	Title
	Subtitle
	Background Color
	Title Color
	Subtitle Color
	Password Color
	Title Font Size
	Subtitle Font Size
	Password Font Size
	Mute: 开启静音
	Disable IMC: 禁用输入法
	Keep Active: 保持激活状态
	Force Topmost: 保持置顶
	Hide Taskbar: 隐藏任务栏
	
	Mouse Lock: 鼠标钩子设定
	
		` Off
		` Allow Move: 只允许移动
		` Disable All: 禁用鼠标
		
	Keyboard Lock (Ctrl, Win, Alt): 禁用键盘的 Ctrl, Win, Alt 【注意：防不了高权力键 Ctrl+Alt+Delete】
	Disable Client Other Control: 禁用客户端其他的控制（例如打开 GUI）
	Disable Client Other HUD: 禁用客户端其他的HUD
	
	Emergency Escape Method: 紧急退出方法
	
		` Off
		` Esc (Press 20 seconds): 长按 Esc 二十秒
		` Custom Hotkey (Notice Keyboard Lock): 自定义一个快捷键（请注意快捷键要避开键盘锁）
		
	Custom Escape Hotkey：自定义的快捷键
	
	Exit Condition：退出条件
	
		` Password：密码正确
		` Wait Duration：等待一段时间
		
	Password (Must Alpha or Num)：密码（只能包含字母和数字）
	
	Wait Duration (min)：如果是等待模式，则等待多少分钟
	AUTO ENABLE WHEN CLIENT LAUNCHED：启动客户端后，自动启用这个模块（比较危险，请谨慎考虑）
	
29. 为 不安全模块 和 联网模块 都添加了新的图标。
30. 把 搜索Search 搬到了顶部选项卡了。不过 Ctrl+F 快捷键仍然保留。
31. 添加模块：Kill360，杀死 360 相关进程。会用到驱动程序。
32. 添加模块：NoPowerOptions，隐藏开始菜单的电源选项。
33. 对于 CrackPassword 模块保存上一次已破解的密码，现在存储的是密文而不是明文，提高安全性。
34. 为以下模块添加关闭重定向功能：
	Regedit, Taskmgr, Perfmon, Cmd
35. 添加模块：Shell 命令行，可以在控制台输入命令。

	Input Prompt Color: 输入提示颜色。
	Input Prompt: 输入提示。
		>
		$>
		$
		>>>
		JC >
		Custom: 自定义
		
	Custom Input Prompt: 自定义输入提示。
	Input Color: 输入的命令的颜色。
	Chatter Color: /chatter 命令发出的弹幕的颜色。
	Title Color: /title 命令发出的标题的颜色。
	Title Font Size: /title 命令发出的标题的字号。
	Echo Command: 是否输出一遍输入的命令。
	Command Max Length: 命令最大长度。	
	
36. 增加了几种新的颜色预设。
37. 将 TimeDisplay 模块的配置 Half Hour Notify 改为 Half Hour Notification，且可以选择以下选项：

	` Off
	` Notify
	` Chatter
	` WinToast
	` Title
	
	添加选项： Half Hour Title Font Size，设置标题字号（如果上面这个选项选 Title）
			 Half Hour Title Color: 设置标题颜色预设（如果上面这个选项选 Title）
	
38. 添加模块：Title，实现标题显示功能。注意：命令 /title 发出的标题的颜色请在 Shell 模块中设置。

	Title Text
	Title Color
	Title Duration
	Title Font Size: 字号。
	Title Stay Time (0~1): 停留时间的一个系数。
	Title Base Opacity (0~1): 基础不透明度。
	Hide When Menu On: 打开菜单时是否不显示。
	
39. 修改了 GUI 选项和 HUD 选项的一些默认值。例如默认字体被改成了 HarmonyOS 的那个。
40. 删除 Privilege Requirement Icon，改为 Requirement Icon:
	` On
	` Off
41. 将上述需求图标的绘制放在文本绘制之前，避免遮挡文本
42. 修复打开菜单后部分 HUD 暂停更新的问题。
43. 修复部分网络模块 CURL 忘记关 VERBOSE 进而输出多余内容的问题。
44. 将 TimeDisplay 模块的 Rainbow 选项改为 Color，可以选颜色预设。
45. 为 Totem 不死图腾模块添加冷却时间：Cooldown (ms)，防止刷屏导致卡死。
46. 改良了对于 ComboBox 的配置读取逻辑：如果从文件读的 ComboBox 的选项列表和默认的不一样，那么应该采用默认的（表示默认值的列表更新了）。
47. 将联网检查改为异步。
48. 为 Console 控制台模块添加配置：
	
	Font Size: 字号。
	Font Name: 字体名称。有些字体效果不是很好，可以自行测试。目前列表："新宋体", "宋体", "黑体", "楷体", "等线",
						"Candara", "Consolas", "Lucida Console", "Segoe UI", "Tahoma"
	
49. 所有注册表API操作全部暂时关闭了重定向。这样能解决一些问题。
50. 为 TimeDisplay 添加配置：

	Online Time: 是否开启在线时间。在网络断开的时候，该选项会自动关闭。
	Online Time Update Cooldown (ms): 在线时间更新冷却（毫秒）。不需要很频繁。

------------------------------------------------
v0.4b
2024/11/13

1. 修复去除标点函数没有去除中文顿号的问题。
2. 修改了启动器的部分逻辑。
3. Keystrokes2 按键显示的方框大小和间隙可以调节了。

	Box Width
	Box Height
	Box Gap
	Font Size Rate: 字号比例
	Bigger Font Size Of Single Char Key: 让单字符键字号更大
	
4. 修复了 AntiDebug 反调试模块无法击杀部分窗口的问题，并支持异步模式了，以免很卡。
5. 为多数显示HUD的模块添加：Hide (HUD) When Menu On，菜单打开的时候是否隐藏HUD。以前是都隐藏的，现在可调。
6. 为需要管理员、系统、TrustedInstaller 权限的模块设计了新的图标。
7. 另设需要系统和 TrustedInstaller 权限的模块，将Config中的 Admin Modules Check Admin改为Check Module Privileges Before Turning On。
8. 修复了 Keystrokes 里 Shift 隐藏无效的问题。
9. 为 Typewriter 添加配置：HUD Font Size
10. 修复搜索界面 GUI Scale 缩放比例无效的问题。
11. 为 PrivacySpy 添加所有可疑文件路径的输出，以便用户知晓并重命名。
12. 现在 PrivacySpy 也会对文件夹名称进行检查统计了，如果你不想，就打开 Skip Folders 选项。
13. 现在 PrivacySpy 支持扫描时取消扫描。
14. 添加模块：PhoneArea，查询手机号归属地。

	Auto Console: 自动打开控制台。
	Phone Number (actually just need first 7 digits): 电话号码，实际上只需要前七位就可以了。
	Connect Timeout (s): 连接的超时时间（秒）。
	Notify: 是否以通知的形式告知。
	
15. 添加模块： BiliProfile，查询B站用户的一些信息。

	Async: 是否异步。
	Auto Console: 自动打开控制台。
	User ID: 用户UID字符串。
	Connect Timeout (s): 超时时间（秒）
	Show Like Videos: 显示点赞的视频
	Show Coin Videos: 显示投币的视频
	Show Top Video: 显示置顶视频
	Show Masterpieces: 显示成名作
	Show Space Notice: 显示空间公告
	Like Videos Max Shown: 点赞视频最多显示几个
	Coin Videos Max Shown: 投币视频最多显示几个
	Masterpieces Max Shown: 成名作最多显示几个
	
16. 在 HUD 选项卡中加入以下内容，可以开关特定栏目的模块是否在模块列表HUD上显示：

	Arraylist Show Combat: 列表展示竞技模块
	Arraylist Show Window: 列表展示窗口模块
	Arraylist Show Process: 列表展示进程模块
	Arraylist Show Registry: 列表展示注册表模块
	Arraylist Show Control: 列表展示控制模块
	Arraylist Show Web: 列表展示网络模块
	Arraylist Show Render: 列表展示渲染模块
	Arraylist Show Misc: 列表展示其他模块
	Arraylist Show Drivers: 列表展示驱动模块
	
17. 现在 模块列表HUD 添加了丝滑的动画。

	Arraylist Easing Speed (0~1): 缓动速率。这个值越大速度越快。
	Arraylist Removed Item Offset Y: 列表被移除项目纵轴位移。
	
18. 在 Config 选项卡中添加:

	Max FPS: 最大帧率
		` 30
		` 60
		` 90
		` 120
		` 240
		` Unlimited: 无限制
		
19. 在 HUD 选项卡中移除：

	Show Font Extra Chars
	
20. 为 IP Address, IP Horror 和 Weather 添加 Auto Console 选项。
21. 为 Mouse Trails 和 No Animation 模块添加异步模式，防止阻塞客户端。
22. 加入模块： Online Time，查询在线时间。

	Connect Timeout (s): 超时时间（秒）
	Source: 来源
		` Taobao
		` Meituan
		
23. 整修了配置中文本的输入。添加了更多的快捷键：

	Ctrl + E: 为字符串自动转义。
	Ctrl + U: 为字符串反转义。
	Ctrl + Q: 为字符串加一层引号/去一层引号。
	Ctrl + T: 弹出一个输入框，可以方便地输入。
	Ctrl + O: 选择一个文件取它的路径。
	Ctrl + Shift + O: 选择一个目录取它的路径。
	Ctrl + G: 选择一种颜色，返回"R;G;B"形式的字符串。
	
24. 为程序添加了图标资源，现在控制台都有图标了。
25. 现在模块列表HUD支持靠左了。

------------------------------------------------
v0.4a
2024/11/8
1. 在 HUD 选项卡添加配置：
		
	Chatter Line Gap: 弹幕行距
	Chatter Opacity (0~1): 弹幕不透明度（0~1）
	Notify Font Size: 通知字号
	Notify Height: 通知高度
	Notify Min Width: 通知最小宽度
	Notify Stay Time (0~1): 通知停留时间系数
	
	把模块那一系列的名称 Module 改为 Arraylist (列表)
		
2. 修复了 TaskbarIcon 无法记录是否关闭的问题。
3. 修复了模块列表 HUD 字右侧无法对齐的问题。
4. 在 Config 选项卡添加配置：

	Admin Modules Check Admin: 需要管理员的模块如果没有管理员，点击时就不会尝试启用/禁用
	
	Save Data More Frequently: 更频繁地保存配置和记录。打开后，每次会在切换模块开关的时候再次保存数据。
	
5. 新增两列模块：Control （键鼠等设备控制）， Web（网络相关）
   调整了一堆模块的位置
   
6. 修改 Speedhack变速齿轮 的进程筛选的默认值，防止一启用就全局注入了。
7. 为 JDGatekeeper.dll 添加了新的注销（一个）、关机（两个）和重启（一个）筛选。
8. Crash 蓝屏模块支持自定义错误码了：

	Custom Win32 Error Code: 自定义的Win32错误代码。例如5就是拒绝访问/访问违例。
	
9. 添加模块：IPAddress，可以查看本机IP地址相关信息。

	Method: 方法。
	
		` WinSocket: 手动解析输出。
		` Command: 使用 ipconfig 命令。
		
	External IP Address Source URL: 外网IP获取来源链接。不要动这个配置。
	Connect Timeout (s):连接的超时时间（秒）。
	Output Verbose Connection Info:是否输出冗长的连接信息。
	Query External IP:是否查询外网IP。
	Query External IP Position:是否查询外网IP的地理位置相关信息。
	Use HTTPS When Query Position: 查询地理位置时是否采用HTTPS
	Output Local IP Details: 输出内网IP地址详细信息。
		
10. 添加模块：Perfmon。打开资源监视器。

	Parameters: 参数。
	
11. 现在 Gatekeeper 模块弹出的选择是否的对话框默认落在否上。
12. 将弹幕与通知容器脱离，这意味着右下角通知和弹幕可以同时存在。
13. 完善 ProcessFreeze 模块。现在关闭改模块会解冻进程。
14. 添加模块：LiveStream，支持爬取B站直播间弹幕并显示出来：

	Room ID: 房间号。
	Max Allowed Chatter Delay (s): 爬取的弹幕的时间戳和当前时间的差值的最大允许值。如果超过这个值，就不会显示出来。单位是秒。
	Chatter Color：弹幕颜色。
	Chatter Display: 弹幕显示模式。
		` Off
		` Chatter Classical: 经典弹幕。
		` Notify: 改为通知。
		
	Chatter Taboo Filter: 屏蔽词系统。
		` Off
		` Block: 直接拦截带有屏蔽词的弹幕。
		` Filtered: 输出[Filtered]
		` Replace (Unsafe): 把屏蔽词用星号替换（不推荐）。
		
	Chatter Remote Execution (Riskful): 是否开启远程执行。注意，有风险。
		` Disabled: 禁用。
		` Wormwake
		
	Chatter Remote Execution Username Whitelist (Sep with Semicolon):
		允许使用弹幕远程执行的用户名清单。例如：bishi;EPCDIY
		
	Chatter Remote Execution Display: 是否显示远程执行弹幕。
	Chatter Remote Execution Notify: 是否在远程执行弹幕执行命令的时候通知相关信息。
		
15. 为 Uninstaller 模块对360的卸载添加了360极速版。会自动判断。
14. 修改 backup\dock 中文件的加解密方式为琵琶行算法。
15. 打开 ClickGUI 后，现在按下 Ctrl+S 可以立即保存配置和记录。
16. 在 GUI 选项卡里添加：

	Module Height: 模块高度。
	ClickGUI Global Scale: ClickGUI 全局缩放比例。
	
17. 删除 Mouse Disabler 的 End Key Quit 配置，改成如果不绑定按键就无法启用。
18. 在 Vape 模块中加入配置：Logo，可以选择外桂标志类型了。

	` Vape: 电子烟
	` LiquidBounce: 水影
	` Custom: 自定义图片
	
	Custom Logo Path: 自定义的标志的路径。
	
19. 修复托盘图标显示不出来的问题。
20. 写了一个客户端的启动器 Launcher.exe。

	(1) 每次打开后会自动检查更新，如果有可用更新将会从蓝奏云自动解析下载。
	(2) 如果 EXE 缺失，将会自动下载最新版。
	(3) 如果 EXE 缺失，下载时会让用户签署 EULA 协议。
	(4) 现在可以在客户端的 GUI 选项卡里配置启动器：
	
	Launcher UI Style 启动器 UI 风格：
	
		` Default
		` Vape:   vape v4 风格。
		
	Launcher Shaking: 启动器是否开启摇晃动画。
		
21. 添加 Mouse Teleport 模块，可以在特定场合下传送你的鼠标。

	Edge Teleport: 当鼠标落在屏幕边缘时，传送到另一侧。
	
22. 【没有成功，已经隐藏】添加模块：Wall Check，使用在线 API 检测特定网站是否被墙。

	Website: 域名。
	Connect Timeout (s): 超时时间，单位是秒。
	
23. 为 Crosshair 模块添加配置：

	Advance Mode Show HUD：是否显示 HUD。
	Advance Mode Hotkey: 开启该模块后，按下哪个键切换高级模式。默认是 LAlt + RAlt
	Advance Mode Allow No Focus: 高级模式是否允许没有焦点。默认窗口是需要有焦点的。
	Crosshair Line Width: 准星的十字线线宽。
	Crosshair Line Opacity (0~1): 准星线不透明度。
	Crosshair Line Wave Color: 准星线颜色是否开启闪烁。
	Crosshair Line Color: 准星线颜色。
	
		` White
		` Red
		` Green
		` Blue
		` Magenta
		` Colorful
		` Rainbow
		
	Coord Font Size: 坐标字号。
	HUD Font Size： HUD 字号。
	HUD Line Gap: HUD 行距。
	HUD Opacity (0~1): HUD 不透明度。
	
24. 现在 Crosshair 模块高级模式的坐标不会出屏幕了。
25. 添加一个顶部选项卡 About(关于)，这样才对嘛。
26. 添加模块 Gpedit, 用于启动组策略管理器。如果用户电脑上没有，会自动下载安装。
27. 添加几个实验性模块：Totem, AutoTotem, QQInspect, IPHorror,

	Totem: 播放不死图腾动画。 （为此修改了 loader.exe）
	AutoTotem: 在特定条件下自动播放不死图腾动画。
	QQInspect: 如果存在漏洞，窥探本地 QQ 信息。（目前还是失败的）
	IPHorror: 根据提供的IP地址生成一段问候的话语。
	
28. 在 GUI 选项卡里加入：

	Hacked Module Names: 模块名称会更像外桂。
	
29. 略修改了一下 GenshinImpact 模块，虽然我这里还是没测试成功。说什么已经有相同版本的 HoYoPlay，无法安装
30. 改善了一下 UAC Bypass ，并添加了新手段，可以更好的绕过。
31. 添加了新模块 PrivacySpy，对指定目录进行扫描，提取文件名中包含的人名、身份证号码和可能的手机号码并汇总输出。assets文件夹中多了PERSON_SUERNAMES.TXT存储姓氏，PERSON_EXCLUDE.TXT中存储非人名的排除项，可以自行修改。

	` Async: 是否异步扫描。
	` Auto Console: 如果没有开启控制台，则自动开启。
	` Custom Scan Directory: 自定义的扫描目录。
	` Skip Readonly Files: 跳过只读文件。
	` Skip Hidden Files: 跳过隐藏文件。
	` Skip System Files: 跳过系统属性文件。
	` IDCard Strict Validify: 是否开启身份证号码格式的严格验证。包括最后一位校验码都会自动验证。
	` IDCard Valid Year Min: 身份证号码年份最小值。
	` IDCard Valid Year Max: 身份证号码年份最大值。
	` Person Name Character Max Count: 人名最大字数。不能超过 10。最小字数是 2，不能改。
	` Filter File Extensions: 是否过滤文件扩展名。
	` Included File Extensions: 文件扩展名筛选器，只有这些扩展名的文件会被识别和统计。用逗号分隔，扩展名要带前面的点。例如：.txt;.doc;.ppt;.xls;.docx;.pptx;.xlsx;.wps;.zip;.rar;.7z;.gz;.c;.cpp;.java;.cs;.exe;.jpg;.png;.bmp

32. 由于发现计算机具有账户密码错误最大次数，试多了会锁定，对 CrackPassword 破解密码模块做出更改：

	Account Lockout Threshold Policy: 对于锁定阈值的政策。如果检测到阈值小于要尝试的次数，就会按这个值进行操作。
	
		` Ignore: 忽略阈值直接开始破解。账号被锁定了不要怪我。
		` Safe: 尝试设置阈值为无穷（MAXDWORD），如果失败则取消破解，成功则继续破解。同时会把锁定持续时间改为 1 分钟。
		` Query: 向用户弹窗确认。按是设置阈值后继续破解，按否直接破解，按取消则取消破解。
		
	Threshold Setting Confirmation MessageBox Timeout (ms): 上述 Query 模式的弹窗超时时间，单位是毫秒。
	
	Threshold Setting Default Option：弹窗的默认选项。
		` Yes
		` No
		` Cancel
		
33. 汉化模块列标题。
34. 汉化了恶意模块警告。

------------------------------------------------
v0.3c
2024/10/26

1. 在 GUI 选项卡添加配置：

	Module Name Alignment: 模块名称对齐方式：
	
		` Left
		` Right
		` Center
		
	Module Background Blackness (0~1): 未启用的模块的背景的黑暗程度，0到1之间。
		
2. Spotlight 模块现在只能通过双击左Ctrl触发。
3. 在配置中编辑一个值的时候，现在使用滚轮可以快捷调节数值。但是保证数值不会变成负的。
4. 在配置中编辑的时候，右侧将会标注默认值。GUI 选项卡里的 Display Module Option Default Value 控制本功能。ComboBox 也会标注默认的那一项为紫色文本。
5. 修复了配置项 Notify Opacity (0~1) 无效的问题。
6. 修复 ClipboardESP 文件路径显示的问题，现在还会标注额外信息。对于文件，会标注文件大小。
7. 为 Keystrokes2 添加了丝滑动画。添加配置项：

	Y Rate: 纵坐标占比。默认0.8
	Easing Speed (0~1): 丝滑动画的速率，必须在0~1之间。
	Key Display Max Count: 键显示的最大数量。
	Give Way to Mouse: 是否给鼠标让位子。鼠标靠近后会自动偏移。
	
8. 为 Keystrokes 也添加了 Give Way to Mouse 选项，鼠标经过后会自动偏移。
9. 添加模块: ClearPin ，将会清除 Windows HelloContainer， 以便清除 PIN。
10. 添加模块： Interceptor. 通过全局钩子注入DLL进行挂钩，可以拦截多个函数。目前有很大问题，仍在维护中，无法使用。

11. 在 HUD 选项卡添加：

	Sound When Hidden: 是否在隐藏到托盘时有通知时发出音效。如果关闭 Notification Sound，也不会发出音效。
	
	Notify AntiSpam: 通知反刷屏。开启后才能生效。
	
	Notify AntiSpam Min Similarity (0~1): 通知反刷屏最小相似度。每次新出现的通知如果和之前的某条的相似度大于等于该值，之前的那条就会被删除。
	
	Enable Some Tray Tips:开启一些托盘提示。
	
12. 在 Config 选项卡添加：

	Disable Keybind When Hidden: 是否在隐藏到托盘时禁用按键绑定。
	
	Freeze Client 被修改成 ComboBox，表明在何时冻结客户端更新。
	
		` Off
		` Always
		` When Hidden: 仅当隐藏到托盘时。
		
	Notify WinToast Attempt to Jump Queue: 在客户端通知风格为 WinToast 时，是否尝试插队（关闭正在显示的之前的通知）。我这里失败了。
		
13. 为崩溃日志输出添加了细节。额外在行内捕获 AppDraw 和 AppControl 的 C++ 异常。
14. 为 Speedhack 模块添加快捷键变速功能：

	Speed Up Keybind: 加速快捷键
	Speed Down Keybind: 减速快捷键。这两个快捷键仅在 Speedhack 启用时生效。
	Speed Change Step: 每次变速的速度差值
	
15. 为 JDSpeedhack.dll 变速模块添加了一个针对 Sleep 的 hook，以便变速延时。
16. 为 JDGatekeeper.dll 添加了几个事件：

	WE_Magnify,	启动放大镜
	WE_Narrator_WinEnter,   启动讲述人
	WE_Narrator_WinCtrlEnter,    启动讲述人
	WE_ProjectionMenu,     打开投影菜单
	WE_Accessibility,     打开辅助功能设置
	
同样，在 Gatekeeper 模块配置中也添加了相应的管理政策。

17. 为 Window Highlight 模块添加丝滑动画。添加配置：

	Easing: 是否缓动。
	Easing Speed (0~1): 缓动速率，默认0.2
	
18. 为 Window Tags 模块添加丝滑动画。添加配置：

	Easing: 是否缓动。
	Easing Speed (0~1): 缓动速率，默认0.2
	
19. 修复配置中因 Enabled 而交互区域错位的问题。
20. 为 CrackPassword 破解密码添加多线程模式，你需要在配置中打开 Multithread.
	注意：1) 由于运气因素的影响，多线程可能会比单线程慢，请注意。
	     2) 多线程模式不稳定，有极小概率崩溃。
21. 添加新的输出文件，位于config文件夹下的Records.json，将会记录一些客户端的数据，如果你删了可能会影响效果，但是目前不影响正常使用。

22. 为 Volume 模块添加配置：

	Volume Mode: 调节谁的音量。
		` System
		` Process: 当前前端窗口的进程
		
	System Volume HUD: 系统音量HUD
		` Off
		` Temp: 只在更改的时候显示
		` Always: 保持显示
		
	System Volume HUD Style: 系统音量HUD风格。
		` Bottom: 底端显示。
		` Bottom Big：底端有一个大的横条显示音量，然后中间有百分比
		` Giant：很大的百分比
		` Rainbow Giant：以及彩虹色的渐变显示。
		
	Process Volume HUD: 进程音量HUD
		` Off
		` Temp
		` Always
		
	Process Volume HUD Style: 进程音量HUD风格。
		` Bottom
		` Giant
		` Rainbow Giant
		
	Temp HUD Duration (ms): 临时显示HUD的持续时间（毫秒）
		
	Wheel System Volume Adjust：让滚轮也能调节系统音量：
	
		` Off
		` LAlt
		` RAlt
		` Mouse On Taskbar: 鼠标在任务栏上滚轮时调节音量。
		
	Wheel Process Volume Adjust：让滚轮也能调节进程音量：
	
		` Off
		` LAlt
		` RAlt
		` Mouse On Caption: 鼠标在标题栏上滚轮时调节音量。
	
	Wheel Volume Step: 每次滚轮的音量差值。
	
23. 略修改 RestartExplorer: 重启时添加参数：/loadsavedwindows
24. 添加新的通知样式：WinToast (系统通知)。将会以系统托盘通知的形式展现。但是由于 Windows 特性，这个有很大的缺点：多个通知只能通过排队来一个个展示，而不是后面的立即覆盖前面的。即使击杀进程也无效。

25. 添加新模块：List Hijacks。枚举所有的映像劫持。

	Async: 是否异步输出。
	
26. 添加新模块： Kill Hijacks。 清除所有的映像劫持。

	Async: 是否异步执行。
	
27. 为 CrackPassword 添加配置：Memorize Prev Password.

	如果开启，则会在破解成功的时候记录明文密码到文件 config\Records.json，下一次破解的第一个尝试就是这个密码。
	注意有被其他恶意程序直接获取的风险，开启后请自愿承担风险。
	
	关闭该选项后，下一次启动时如果检测到明文密码记录，会直接删除以确保安全。
	
28. 添加模块：RegMonitor，注册表监视。还没有做的很好。

	HKEY: 主键：
	` HKEY_LOCAL_MACHINE
	` HKEY_CURRENT_USER
	` HKEY_CLASSES_ROOT
	` HKEY_CURRENT_CONFIG
	` HKEY_USERS
	
	Path: 路径。
	Item Filter RegExp: 项筛选正则表达式。空表示不筛选。
	Key Filter RegExp: 键筛选正则表达式。空表示不筛选。
	Value Filter RegExp: 值筛选正则表达式。空表示不筛选。
	
29. Anti Popups 模块的 Ad Process Policy 广告进程政策的默认值改为 Warn & AutoKill（警告并自动击杀）
30. 修复 Screen 范围的其他 Shader 无法生效的问题。
31. 修复 ComboBox 内交互错位的问题。
32. 修复无法记录是否同意恶意模块协议的问题。

------------------------------------------------
v0.3b
2024/10/19

1. 为 Anti Popups 设置进程白名单，防止信任窗口被关或进程被杀。
2. 为客户端添加托盘。左键托盘打开主界面，右键托盘打开菜单。菜单里有更多选项。
3. 为 Modules Color, WindowMaster HUD Color, MouseWatcher HUD Color 添加新颜色样式：Colorful。根据字符串决定一种随机颜色。
4. 为 Crack Password 模块添加强口令的破解，新建了一份强口令的字典。在配置中添加：

	Use Strong Password Dictionary: 使用强口令字典。

5. 为 WindowMaster 的HUD添加汉化。
6. 为 Snap Tap 添加了自定义键对：

	Custom Keys: 是否开启自定义键对。
	Custom Key Pairs (e.g. Z&X;J&K): 自定义键对。各用分号分隔，对内用与间隔。可以填键名或键码。

7. 现在如果客户端窗口不是前端窗口，滚轮将不会有反应。
8. 为已启用的模块的背景颜色添加GUI选项：Enabled Module Color。颜色可选：

	Red
	Green
	Blue
	Aqua-Pink
	Green-Red
	Colorful
	Rainbow
	
9. 为未启用的模块的背景颜色添加GUI选项：Module Background Color。颜色可选：

	Transparent: 透明的意思是不再额外添加背景
	Red
	Green
	Blue
	Aqua-Pink
	Green-Red
	Colorful
	Rainbow
	
	
10. 为 HRESULT 类型的错误码添加了处理，可以显示原因了。
11. 为模块配置添加滚轮滚动，以免超出屏幕高度。 在 GUI 选项卡添加配置：

	Module Option Wheel Sensitivity：模块配置滚动灵敏度。
	
12. 将 GUI 选项卡中以 Notify 开头的配置全部搬到 HUD 选项卡中。
13. 修复了汉化开启后模块配置中的对齐错误。
14. 修复了 WindowMaster HUD 文本超出框右侧的问题。
15. 添加模块 NoSmartScreen，通过注册表禁用 SmartScreen。
16. 客户端初始化时导入动态函数的操作为防止一些用户崩溃，被拆解至使用前导入。相关模块为：Masquerade, NoFirewall, ACGButcher
17. 添加模块 Hidden， 用于隐藏客户端。你可以切换托盘中的 Visible 选项以显示或隐藏客户端。
18. 添加了 CrackPassword 破解密码时的HUD。
19. 修复 CrackPassword 中配置 Notify Password 无效的问题。

------------------------------------------------
v0.3a
2024/10/15

1. 修改 loader：

	· 添加 listmod 命令，用于枚举模块。
	· 添加颜色输出。
	· 现在卸载DLL不会检查路径了。

2. 添加对部分通知的汉化。
3. 现在 ListModules 模块如果枚举的是64位进程，则会调用loader进行枚举。
4. 添加模块 ToggleKey，开启后，按下指定键后将不会释放，直到第二次按下该键。配置有：

	Left Mouse Button
	Right Mouse Button
	A, W, S, D
	Alpha Keys
	Num Keys
	Left Modifier Keys: 左侧的Shift, Ctrl, Win, Alt 和粘滞键很像
	Arrow Keys
	A, W, S, D Opposite Stop: 按下方向键的反向键后，前一个方向键释放。
	Arrow Keys Opposite Stop: 按下方向键的反向键后，前一个方向键释放。
	Additional Custom Keys (Code Sep with Semicolon): 额外的自定义按键。你需要把键值数字用分号隔开。例如：32;64

5. 为模块 Shader 添加配置：

	Style: 选择着色器的风格。添加了很多着色器以供选择。
	Apply Area: 应用着色器的区域。
		` Client Only: 仅应用到客户端。
		` Screen: 应用到整个屏幕。需要消耗大量性能，而且需要自动定期打开和关闭 Anti Capture以便截图。目前仍在测试中，有崩溃风险。

6. 修复 MemeDisplay 参数错误时的崩溃问题。
7. 为通知添加了类型。现在可以选择弹幕类型了，目前只做了滚动弹幕。在 GUI 选项卡中加入：

	Notify Style

		` Metro: 默认类型
		` Chatter: 弹幕类型

	Notify Chatter Font Size: 弹幕字号。
	Notify Chatter Show Duration: 每条弹幕显示的时间（毫秒）。

8. 将 WindowMaster 的 Show Texts 配置改为 HUD:

	` Off
	` Follow: 跟随目标窗口，绘制在右下角。如果鼠标经过，则会绘制到屏幕右下角。
	` BottomRight: 固定在屏幕右下角。
	` BottomLeft: 固定在屏幕左下角。

添加配置：

	Easing: 是否开启丝滑动画。
	Easing Speed (0~1): 缓动速率，0~1之间。
	HUD Font Size: HUD 字号。
	HUD Line Gap: HUD 行距。
	HUD Background: HUD 文背景。

		` Off
		` Simple: 简易背景，仅在文本下方绘制黑色背景。
		` Fancy: 直接绘制一个整体的带边圆角矩形。

	HUD Color: HUD 颜色：

		` White
		` Green
		` Magenta
		` Aqua-Pink
		` Green-Red
		` Rainbow

9. 改良了配置文件数据对默认数据替换的规则，崩溃概率降低。

10. 添加模块 MouseWatcher，用于监视鼠标运动。

	Movement Check

		` Ignore: 忽略
		` Warn: 警告
		` Warn & Restore: 警告并拉回
		` Restore: 拉回

	Movement Check Mode

		` Simple: 仅通过加速度判断
		` Strict: 安装鼠标钩子进行严格判断。不能打开 AntiMouseHook 模块。

	HUD: 显示一些关于鼠标的信息。例如坐标，CPS，速度，加速度。

		` Off
		` Simple
		` Fancy

	HUD Color

		` White
		` Green
		` Magenta
		` Aqua-Pink
		` Green-Red
		` Rainbow

	HUD Font Size: HUD 字号
	HUD Line Gap: HUD 行距
	HUD X Rate: HUD 横坐标比例
	HUD Y Rate: HUD 纵坐标比例

	Sample Cooldown: 采样冷却
	Acceleration Threshold: 加速度阈值。 Simple 模式下，鼠标运动加速度超过这个值就会触发。

11. 为 GUI 选项卡添加 Notify Opacity (0~1) 选项，表示通知的不透明度。
12. 在客户端初始化时向日志添加更多的信息。
13. 关闭初始化自动备份，大大提高启动速度。

------------------------------------------------
v0.2d-post2
2024/10/13

1. 添加对部分通知的汉化。
2. 为 Clipboard Tweaks 模块添加 Taboo Super Filter 选项，用于屏蔽违禁词。（仍在测试）
3. 修复 HarmonyOS_SansSC_Medium.ttf 字体无法在汉化下使用的问题。
4. 现在更换字体后会立即更新，非常方便。
5. 检查 taskmgr, regedit, cmd 是否被禁用如果失败将不会输出错误信息了，以免刷屏。
6. 为 Console 模块添加配置：Disable Close，可以防止控制台按右上角叉被关闭。
7. 解决输入框输入有问题以及卡顿的问题。
8. 在 GUI 选项卡添加 Opacity (0~1) 配置，用于配置客户端窗口全局的不透明度。1.0就是完全不透明。不要改成0.0，否则后果自负。
9. WindowMaster 模块的HUD不再会超出左侧和顶部屏幕边缘。
10. 修复 loader 在注入时带空格路径解析失败的问题。
11. 添加 MotionBlur 模块，通过叠加截图帧模拟动态模糊。当然，目前还是重影的效果，不是真正的动态模糊。当你打开 Screen 模式时，将会消耗大量CPU，请注意。



------------------------------------------------
v0.2d-post1
2024/10/12

1. 修复 Volume 模块内的按键绑定错误的问题。

------------------------------------------------
v0.2d
2024/10/12

1. 修改 Key Disabler 的配置项为 Mode，意为禁用的按键:

	` Win
	` LCtrl, Win, LAlt
	` Locker (Press End to escape): 除了 End 键退出，其他键全部禁用

2. 为 Close Enhance 添加配置项：

Exclude Self: 排除客户端自身进程。

3. 修复每次启动会闪过一个控制台的BUG。
4. 添加若干个字体。你可以在 GUI 中的 Font 调节字体。注意，重启客户端生效。其中，只有Minecraft AE Pixel.ttf和Unifont.ttf支持中文，所以如果你开了汉化，就必须选择这两种之一。
5. 为模块配置添加汉化，字典文件存储在 assets/DICTIONARY.TXT 中。你可以自行修改或添加条目来让体验更加舒适。
6. 添加模块：SnapTap。在按下方向键（AWSD，箭头键，开关可以在配置中调）的反方向键后，会自动帮你释放前一个按键，达到急停并反向移动的效果。该功能已在多个FPS游戏中被禁用，请调查清楚后使用。注意：打开后按键将无法进行长按连续输入。
7. 添加模块：CrackPassword，用于暴力破解当前用户登录密码。使用一个字典。

	Async: 是否异步破解。
	Try Birthdays: 除了字典，还尝试六位生日密码。
	Notify Password: 是否通知密码。

8. 添加模块 Clipboard Tweaks，用于对剪贴板文本进行操作。

	Remove Markdown: 移除 Markdown 格式
	Remove Numbers
	Remove URL
	Remove URL Arguments
	Letter Changes: 对英文字母的改变：

		` Off
		` Upper Case: 大写
		` Lower Case: 小写
		` Annoying Case: 交替大小写
		` Fancy Letters: 花体

	Add Spaces: 字符之间添加空格。

	Punctuation Changes: 对符号的改变：

		` Off
		` Remove: 移除。
		` To English: 转成英文标点。
		` To Chinese: 转成中文标点。

9. 添加模块 Typewriter，用于自动帮你打字（甚至可以帮你发送）

	HUD
	Focus Window: 自动聚焦窗口

	Source: 要输入的内容的来源：

		` Clipboard: 剪贴板（必须是文本格式）
		` Fixed: 固定文本
		` File: 来自文件
		` AI Answer: 问人工智能

	Source Fixed: 固定文本内容
	Source File Path: 源文件路径
	Source AI Ask: 对人工智能的问题

	Timing Mode: 节奏模式：

		` Instant: 瞬间
		` Fixed: 固定节奏
		` Smart: 自动适配

	Timer: 变速。越大越快，默认为1.0
	Fixed Delay: 节奏为固定时的延时。
	Key Internal Gap: 按键按下和松开之间的间隙。

	Auto Send: 自动发送模式：

		` Off
		` Sentence: 碰到标点就发送
		` Sentence (Entire): 完整句子
		` Fixed Length: 固定长度后发送
		` Clock: 周期性发送

	Auto Send Key: 自动发送按键。

		` Enter
		` Ctrl + Enter

	Send Fixed Length: 发送达到的固定长度
	Send Period (ms): 周期性发送的周期（毫秒）

10. 为 ClickGUI 添加圆角。添加了光污染视觉，添加并修改部分动画。
11. 修复 File Monitor 扩展名过滤无效的bug.
12. 为变速齿轮 Speedhack 模块添加配置项：Anti Unload。打开此项后，将会开启DLL自保护功能，无法通过正常方式卸载。所以如果要卸载只能关闭进程。相应的修改了JDSpeedhack.dll
13. 添加查找模块的界面。打开菜单后按下 Ctrl+F 进入查找界面。输入关键词后会自动按英文名称筛选模块，同样的，左键切换右键配置。你可以用滚轮滚动界面。目前不支持在汉化模式下用中文拼音查找。
14. 为模块添加按键绑定。打开模块配置，找到最后一项 bind，点击，按下你需要的快捷键即可。按 Esc 解除绑定。尽量使用复杂的组合键，以免影响计算机的正常使用。已经为你设置了几个基础快捷键：


	RAlt + C: Console （控制台）
	RAlt + A: Admin （管理员）
	RAlt + P: Privileges （特权）
	RAlt + R: Restart （重启）
	RAlt + U: UACBypass
	RAlt + M: Anti MouseHook （鼠标被恶意程序锁了以后，按这个快捷键）
	RAlt + F: ForceTopmost （强制置顶）
	RAlt + Delete: Exit （退出）
	RCtrl + PrtScr: Screenshot （截屏）

注意，模块配置界面快捷键依旧生效，不要误触了。

15. 改良自定义异常筛选器报错的对话框：延长超时时间为十秒；错误码改为十六进制显示，并正常解析错误原因。
16. 现在配置或者搜索的输入支持Ctrl+V粘贴了（支持粘贴文本和文件路径）。按下Shift+Delete可以清空当前输入框。
17. 将 Volume 模块的三个按键改成自定义。
18. 将 GetProcessMitigationPolicy 函数的使用改成动态调用，然后在客户端初始化时导入。如果导入失败则发出警告而不是直接崩溃，一定程度上提高了对win8以下电脑的兼容。
19. 添加了一些对通知的汉化。
20. 开启 Simpilified Log （简化日志）后，日志中消息将不会记录时间戳。
21. Vape 模块被搬运至 Render 列， PPLESP 被塞进模块库。
22. 添加崩溃转储。崩溃后自动在crashlog下创建一个转储文件(.dmp)，把它发给作者后，作者就可以用它调试，找出崩溃来源。


------------------------------------------------
v0.2c
2024/10/6

1. Auto Clicker: 连点器功能。

	CPS: 每秒点击次数。
	Gap Random Deviation (%): 每个间隔时间的随机偏差最大百分比。
	Click Internal Gap: 每次点击按下和松开之间的间歇时间，毫秒
	Target Key: 目标键：

		` Left Button
		` Right Button
		` Middle Button
		` Custom：自定义键

	Custom Key Code: 自定义键的值。0~255之间。
	Keep Target Window Active: 保持在同一个窗口点击。会不停将目标窗口设为最前端。

	Hotkey: 快捷键：

		` Side Button 1
		` Side Button 2
		` Grave ~
		` Q
		` R
		` Z
		` X
		` C
		` V

	Trigger Mode: 连点触发方式：

		` Hotkey Toggle: 使用快捷键切换。
		` Hotkey Hold: 仅在快捷键按住时连点。

	Click Point Setting: 连点的位置设定。

		` Manual: 无限制。
		` Locked: 锁定在一开始的位置。
		` Shake: 抖动。
		` Shake Locked: 锁定+抖动。

	Click Method: 点击方式。

		` Simulation: 模拟按键。
		` Window Message: 窗口消息。

Stop When Menu On: 打开菜单时是否中止。

2. 修复了 NoCmd, NoPowerShell, NoTaskmgr, NoRegedit 无效的问题。
3. 添加 BridgeAssist 模块，可用于辅助搭路。参数如果不满意就自己调一下吧，本人也是调了一个小时。

	BPS: 每秒方块数。这个控制操作的频率
	Check Window: 是否检查当前窗口为 Minecraft 窗口。如果不是则不进行操作。
	Trigger Condition: 触发搭路的按键：
		` S
		` S & A
		` S & D（默认）

	Mode: 搭路模式

		` Simple: 周期按下 LShift 和 右键。
		` Sneak: LShift 按下的更久，较稳

	Sneak Reshift Gap: Sneak 模式下右键后多长时间再按 LShift 。这个值越小越稳，越大可能越快。
	Right Internal Gap: 右键按下和松开之间的间隙（毫秒）。
	Shift Internal Gap: Shift 按下和松开之间的间隙（毫秒）。
	Place Sound: 按右键时是否播放音效。

4. 添加 FileMonitor 模块，可用于监视一个目录的文件变化。

	Folder: 文件夹的路径。
	Console Output: 是否在控制台中输出。
	Log (Client): 是否在客户端日志中输出。
	Log (Seperate): 是否单独在output\FileMon\中单独搞一个日志输出。
	Notify: 是否弹出通知。
	Monitor Create: 监视文件创建。
	Monitor Delete: 监视文件删除。
	Monitor Modify: 监视文件修改。
	Monitor Rename: 监视文件重命名。
	Exclude Client Files: 排除客户端目录中的信息。
	Exclude Recent: 排除“最近使用的项目”文件夹。
	Exclude Prefetch: 排除系统Prefetch文件夹。
	Ext Blacklist: 排除的文件扩展名。多个扩展名以分号分隔。例如.db;.tmp;.pf
	Cooldown: 读取文件变化的冷却时间（毫秒）。

5. 修改了 AntiRickroll 模块。现在的配置项：

	Async: 是否异步检查并操作。
	Check Cooldown: 检查的冷却时间（毫秒）

	Mode: 模式。

		` Simple: 简单模式。只会检查前端窗口、鼠标指向的窗口的标题是否含有关键字。如果有，则依次进行以下操作：

		Ctrl+W -> Close -> Destroy -> EndSession

		-> KillProcess (如果Simple Allow Kill Process被启用)

		` Violence: 暴力模式。检查所有可见窗口标题是否含有关键字，以及检查所有进程命令行中是否包含关键字。如果进程检查出来，则进行击杀。

	Notify: 是否通知。
	Simple Allow Kill Process: 允许简单模式击杀窗口所属进程。

6. 为 GUI 配置中添加：

	Notify Right Margin: 通知提示离右侧的距离。
	Notify Bottom Margin: 通知提示离底端的距离。
	Notify Line Gap: 通知提示行距。

7. 在进程档案中添加微信相关进程。
8. 添加模块：PrivateWindow，可以将一些隐私窗口从捕获中去除。将会进行注入，所以如果失败，可以考虑提权。

	Async: 是否异步操作。
	Mode: 模式。

		` Black: 指定的窗口将会在捕获中变成黑色。
		` Invisible (>= Win10): 指定的窗口将会在捕获中隐身。

其他配置都是是否给指定应用启用该功能。

9. 为 WindowMaster 也添加了注入式调节窗口隐私性的功能。只需要按下 Alt+F1 即可切换。同时也提供了模式：

	Privacy Mode: 模式。

		` Black: 指定的窗口将会在捕获中变成黑色。
		` Invisible (>= Win10): 指定的窗口将会在捕获中隐身。

10. 添加模块 Volume ，用于辅助调节音量。

	Vol+
		` Off
		` Ctrl+Shift+Up
		` Ctrl+Alt+Plus

	Vol-
		` Off
		` Ctrl+Shift+Down
		` Ctrl+Alt+Minus

	Mute：与 Mute 模块不同的是，这个按键后立即静音，无法自动恢复到原来的音量。Mute 模块关闭后会自动帮你恢复原来的音量。
		` Off
		` Ctrl+Shift+M
		` Ctrl+Alt+0

	Notify Type：通知类型。

		` Off
		` Console Output
		` Notify

	Step (%)

11. 添加模块 Speedhack ，即变速器，通过注入DLL改变某一进程的速度。

	Process Name (Empty For Any): 进程名称筛选器。
	Process Id (Zero For Any): 进程ID筛选器。
	Speed: 速率。原始为1.0

注意：当你调节速率以后，请关闭本模块后重新开启，重新注入才能刷新

12. 调整了一下注入，现在支持32/64位自动识别，采用不同方式注入
13. 添加模块 Injector, 支持自定义模块注入。

	Operation: 注入还是取消注入。

		` InjectDll
		` UninjectDll

	Method: 注入方案。

		` CreateRemoteThread
		` NtCreateThreadEx：支持跨会话
		` QueueUserAPC: 不会立即加载 无法知晓是否（取消）注入成功

	Execution Policy: 执行政策。

		` Sync: 同步
		` Async: 异步
		` Async NoWait: 最快的异步，无法获取（取消）注入结果

	Process Architecture: 进程架构。
		` Both
		` x86
		` x64
	Exclude Self: 是否排除客户端自身进程。
	Process Name (Empty For Any): 进程名筛选。
	Process Id (Zero For Any): 进程ID筛选。
	Dll Path
	Max Process Count: 最大选中进程数量。

14. 添加模块 RemoteRun，通过注入在另一个进程中开线程运行命令。

	Command Line: 要执行的命令行。

	Execution Policy: 执行政策。

		` Sync: 同步
		` Async: 异步
		` Async NoWait: 最快的异步，无法获取（取消）注入结果

	Process Architecture: 进程架构。
		` Both
		` x86
		` x64
	Exclude Self: 是否排除客户端自身进程。
	Process Name (Empty For Any): 进程名筛选。
	Process Id (Zero For Any): 进程ID筛选。
	Max Process Count: 最大选中进程数量。

15. GUI 选项卡中添加两项：

	Chinese: 提供一些中文翻译。
	Show Module Description: 是否显示模块简介。

16. 为模块名称和模块简介提供中文翻译。只需要打开 GUI选项卡中的Chinese即可。
17. 添加了两种字体：crafters-delight.ttf（已成为默认字体）和 fs-roundcraft.ttf。
在 GUI 选项卡中添加 Font，可以选择字体。注意：如果你启用了 Chinese ，必须使用 Minecraft AE Pixel.ttf（只有这个支持中文），否则中文会变成乱码。


18. 修复了 Self Backup 错误更新备份列表的问题。
19. 为 Self Backup 和 Self Restore 添加配置项：Async （是否异步操作）.
20. 修复加载驱动模块时的路径错误。
21. 修复 PrivateWindow 关闭时的迭代器崩溃问题。
22. 修复 Aura 系列模块会对桌面窗口动手的问题。

------------------------------------------------
v0.2b
2024/9/30

1. UAC Bypass: 修复 Legit Mode 的粘贴问题
2. 修复 MemeDisplay.exe 的路径、文本bug
3. 修复 loader.exe 的字符串判断问题
4. Meme Trigger: 添加配置项 Hotkey，可以更改快捷键为:

	RCtrl + A~Z
	RShift + A~Z
	RCtrl + RShift + A~Z
	RCtrl/RShift + A~Z

5. 添加新模块 Anti Popups: 可以根据规则自动关闭符合条件的弹窗。

配置项
	Ad Process Policy: 广告进程政策。
		` Ignore 忽略
		` Warn 警告
		` AutoKill 自动击杀
		` Warn & AutoKill 警告并自动击杀

	BottomRight Judge Policy: 右下角弹窗判定规则。
		` Size: 尺寸小于一定值
		` Title: 标题中包含恼人的关键字
		` Size and Title: 上述两者同时满足
		` Size or Blacklist: 尺寸小于一定值或者属于黑名单
		` Title or Blacklist: 标题包含关键字或者属于黑名单
		` Size and Title or Blacklist: 尺寸小于一定值且标题包含关键字，或者属于黑名单

	Measures: 针对弹窗的措施。
		` Chain: 依次进行 Close -> Destroy -> EndSession -> KillProcess -> Hide -> LegitMouseClick。成功后中断。
		` Close: 发送关闭消息。
		` Destroy: 发送销毁消息。
		` EndSession: 发送结束会话消息。
		` KillProcess: 击杀进程。

	Chain Allow LegitMouseClick: 是否允许上述 Chain 中使用 LegitMouseClick 单击弹窗右上角。
	Check Cooldown: 检查弹窗的冷却时间（毫秒）。
	Exclude Maximized: 排除最大化窗口。
	Exclude MessageBox: 排除标准对话框。
	Exclude SystemProcess: 排除系统关键进程的窗口。
	Exclude WinToast: 排除 Windows Toast 通知窗口。如果关闭，窗口能成功击杀。但是，可能会导致反复弹出。
	Use Additional Blacklist: 使用额外的黑名单进行判断。

6. 添加新模块 Anti Browser: 阻止弹出浏览器或者网站。

	Async: 异步操作。

	Filter: 判定规则。
		` Any Browser: 任何浏览器进程。
		` OpenUrl Browser: 命令行中包含链接的浏览器进程。
		` OpenHttpUrl Browser: 命令行中包含HTTP链接的浏览器进程。
		` OpenUrl Process: 命令行中包含链接的进程。
		` OpenHttpUrl Process: 命令行中包含HTTP链接的进程。

	Measures: 措施。
		` Kill: 击杀进程
		` Warn: 仅发出警告。
		` SilentKill: 静默击杀进程。
		` KillParent: 击杀父进程。
		` KillFamily: 击杀这一对父子进程。

Check Cooldown: 检查的冷却时间（毫秒）。

7. 添加新模块 Vape: 在模块 HUD 上方绘制一个 VAPE 徽标。

Color: 颜色样式。

	` White: 白色
	` Rainbow: 单一彩虹
	` Rainbow++: 复杂彩虹（需要着色器）

8. 完善 dodge.exe。 细节略。
9. No Firewall: 添加配置项 Masquerade，是否伪装进程为 explorer.exe。默认开启

10. 添加新模块 ListServices: 枚举服务。

	Async: 是否异步。

	Auto Console: 如果控制台未开启，则自动开启控制台。

	Style: 输出样式。

		` Vanilla: 调用 sc query.
		` Vanilla (Only Win32): 仅查看 win32 服务。
		` Vanilla (Only Drivers): 仅查看驱动服务。
		` Vanilla Custom: 自定义sc命令。
		` Normal: 普通样式。
		` Simple: 仅枚举名称。

	Vanilla Enum Custom Command: 上述 Vanilla Custom 选项的自定义命令。默认为 sc query

11. Taskmgr: 将会临时关闭重定向，以便打开64位任务管理器。
12. Mrt: 将会临时关闭重定向。
13. 补充了一些进程的档案。
14. Night: 添加配置项 When, 指定何时应用黑色图层。

	Menu On
	Menu Off
	Always

15. OpenUrl: 现在放在 Misc 栏中。
16. 略调整模块显示顺序。
17. 略修正模块配置的各按钮交互区域。
18. 模块颜色现在变成ComboBox类型：Modules Color。可选选项如下：

	White
	Magenta
	Aqua-Pink
	Green-Red
	Rainbow
	Rainbow++ （需要着色器）

19. Privileges: 现在分开了不同权限下的特权列表，以免出现不需要的权限也要去获取导致失败的情况。现在显示获取特权成功数了。
20. AntiIntercept: 略更改关闭时的代码。
21. Window Master: 添加配置项 Target，用于指定对哪个窗口的锁定：

	Foreground: 前端窗口。
	PointAt: 鼠标指向的窗口。必须要注意的是，所按下的键还是对前端窗口的操作，请避免按下 Alt + F4 等按键。

22. 添加模块 Anti 360Ad: 击杀360相关广告进程，然后对其文件依次进行以下操作：

	Delete Success -> Occupy

	or

	Delete Failed -> Lock

23. 添加模块 List Trays: 枚举系统各个托盘的窗口句柄、标题和路径。可能仅在旧版本 Windows 有效。

	` Async: 异步枚举。
	` Auto Console: 自动开启控制台。

24. 添加模块 Close AV: 可以用 GUI 操作关闭某些杀软。还在制作中 (Work In Progress)。
25. 修复 Clipboard ESP 的崩溃问题。
26. 为 Chat Translate 添加配置项，以便调整翻译目标语言。现已支持中文、英文、中英、文言文、日语、法语、德语。
27. 为 Chat Restruct 添加配置项，以便调整样式。样式有：

	` AddSpace: 词汇内添加空格
	` Reverse: 反转
	` Shuffle: 打乱
	` ExpandSentence: 扩句
	` Abbreviate: 缩句
	` MachineTranslative: 机翻风格
	` Stammer: 口吃
	` Childlike: 孩子口吻
	` Spoken: 口语化
	` Emojis: 添加表情符号

28. 修复 Night 遮罩层不透明度有问题的 bug
29. 修复 Clipboard ESP 的还有几行未显示文本的错位问题。

30. 添加新的 UAC Bypass 方式：Sdclt Legit 和 Slui Legit.

31. 把 Config 中的 Esc Key Exit 配置项放到 GUI 配置中并修改为 Esc Key Action，具有以下选择：

	Off
	Close Menu
	Exit

32. 添加新模块：Uninstaller，可自动卸载某些软件。具有以下配置项：

	Victim: 设置要卸载什么软件，具有以下选择：

		` None （默认）需要你手动切换
		` 360
		` Huorong

Transparent Window: 将卸载程序窗口变得几乎透明。
Notify Steps: 提示当前步骤。如果关闭此项，将会尽量减少通知。

33. 添加新模块：Anti360VT，利用某软件的虚拟化占用关闭360核晶。
34. 现在如果用户启用具有恶意软件性质的模块，将会弹出一个警告界面，显示一些文本，包括一切风险由用户承担，用户确认后该模块才会开启。将会把你的选择记录在配置里，无需设置第二次。
35. 修复了 Always Admin 重启后的崩溃以及选项卡位置错误的问题。
36. 添加模块：Genshin Impact，帮助你自动下载米哈游启动器并安装原神，最后运行。
具有以下配置项：

	Enable Action: 选择该模块启用时的动作：
		` Fake: 假原神MEME
		` Start: 启动原神。如果没有安装则失败
		` Install & Start: 自动安装米哈游启动器，安装原神最后启动原神。

	Disable Action: 选择该模块禁用时的动作：
		` Close Window: 关闭原神窗口
		` Kill Process: 击杀原神进程
		` Close Window & Uninstall 关闭原神窗口，然后卸载原神及米哈游启动器
		` Kill Process & Uninstall 击杀原神进程，然后卸载原神及米哈游启动器

	Auto Boot: 是否设置原神开机自启。
	Boot Sound: 是否开启门酱专属原神启动音效。

注意：卸载还没有做呢。
------------------------------------------------

之前的更新没记录喵

------------------------------------------------
Project Start Date:
2024/8/10

Thanks for your support!