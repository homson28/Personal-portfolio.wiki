## 原理

macOS 上 iPhone 备份固定保存在：

```
~/Library/Application Support/MobileSync/Backup/
```

Finder（或旧版 iTunes）不允许改路径，但 macOS 支持符号链接——把这个文件夹"指"到移动硬盘上，系统就会乖乖往移动硬盘里写。

## 操作步骤

**1. 准备移动硬盘**
- 建议格式化为 **APFS 或 Mac OS 扩展（HFS+）**。exFAT 也能用，但备份大文件时稳定性和权限支持不如苹果自家格式。
- 记下硬盘的卷标名（假设叫 `MyDisk`，显示在桌面上那个名字）。

**2. 备份并清空原目录**

##### 系统设置 → 隐私与安全性 → 完全磁盘访问权限 → 打开「终端」（Terminal）的开关（没有的话点 + 号添加），然后完全退出终端再重开（⌘Q，不是关窗口）。

打开「终端」（Terminal），执行：

##### 先看看原来有没有备份（有的话先拷到移动硬盘）
```bash
# 移动
mv ~/Library/Application\ Support/MobileSync/Backup /Volumes/LinDisk/iPhoneBackup
# 或 复制
cp -R -X ~/Library/Application\ Support/MobileSync/Backup /Volumes/LinDisk/iPhoneBackup/
```

如果 `Backup` 文件夹不存在，直接在移动硬盘上建一个：

```bash
mkdir -p /Volumes/LinDisk/iPhoneBackup
```

**3. 创建符号链接**

```bash
ln -s /Volumes/LinDisk/iPhoneBackup ~/Library/Application\ Support/MobileSync/Backup
```

**4. 验证**

```bash
ls -l ~/Library/Application\ Support/MobileSync/
```

看到 `Backup -> /Volumes/MyDisk/iPhoneBackup` 这样的箭头就说明成功了。

**5. 正常备份**
用数据线连接 iPhone，打开 Finder，选中设备点「立即备份」，数据就会写入移动硬盘。

## 注意事项

- **每次备份前确保移动硬盘已挂载**，否则 Finder 可能报错或写到链接失效的位置。
- 如果备份时报"权限不足"，去 系统设置 → 隐私与安全性 → 完全磁盘访问权限，把「Finder」加进去。
- 卷标名如果含空格，路径里要用 `\` 转义，例如 `/Volumes/My\ Disk/...`。
- 想恢复默认时，删掉软链接再重建文件夹即可：
  ```bash
  rm ~/Library/Application\ Support/MobileSync/Backup
  mkdir ~/Library/Application\ Support/MobileSync/Backup
  ```

## 恢复备份

** 因为符号链接一直存在，对系统来说备份位置"没变过"：

1. 插上移动硬盘，确认它在桌面/Finder 里挂载出来了
2. 数据线连 iPhone，打开 Finder 选中设备
3. 点「恢复备份」，选你要的那个备份版本，等它跑完即可

几个注意点：

- **恢复前确认软链接还在**：如果不确定，终端里跑一句 `ls -l ~/Library/Application\ Support/MobileSync/`，能看到 `Backup -> /Volumes/...` 的箭头就没问题
- 如果中途换过 Mac 或重装过系统，软链接会丢，按之前的方法重建一次就行
- 恢复时 iPhone 会重启多次，保持连接别拔线
- 如果备份设了密码，恢复时需要输入——密码忘了是无法恢复的