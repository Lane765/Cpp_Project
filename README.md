# CHC5028 Adventure Game

一个基于命令行的文字冒险游戏，使用 C++ 开发。

## 📖 项目简介

这是一个经典的文字冒险游戏（Text Adventure Game），玩家需要在多个房间中探索，收集武器和食物，与敌人战斗，最终击败所有敌人以赢得游戏。

## ✨ 功能特性

- 🗺️ **多房间探索系统** - 4个相互连通的房间供玩家探索
- ⚔️ **战斗系统** - 与不同类型的敌人战斗（小丑和Boss）
- 🎒 **物品管理** - 拾取、丢弃武器和食物
- 🍎 **食物系统** - 通过吃食物恢复体力（最大100）
- 💪 **武器系统** - 装备武器增加伤害值
- 💾 **存档系统** - 支持保存和加载游戏进度
- 📋 **背包系统** - 查看和管理你的物品

## 🎮 游戏规则

### 初始状态
- **体力（Strength）**: 100
- **伤害（Harm）**: 0
- **背包**: 空

### 游戏目标
- **胜利条件**: 击败所有房间中的所有敌人
- **失败条件**: 体力降至0

### 游戏机制
- 武器可以增加你的伤害值（多个武器伤害值累加）
- 吃食物可以恢复体力（最大值为100）
- 战斗时，你的伤害值越高，对敌人造成的伤害越大
- 敌人也会对你造成伤害，降低你的体力

## 🎯 游戏地图

游戏包含4个房间，布局如下：

```
    [Room 2] - [Room 4]
       |         |
    [Room 1] - [Room 3]
```

### 房间内容

- **Room 1**: 剑（sword, 伤害+5）、苹果（apple, 体力+5）、小丑（clown）
- **Room 2**: 斧头（axe, 伤害+7）、披萨（pizza, 体力+10）、香蕉（banana, 体力+5）、Boss、小丑1、小丑2
- **Room 3**: 长矛（spear, 伤害+10）、面包（bread, 体力+8）、小丑3
- **Room 4**: 派（pie, 体力+3）、蛋糕（cake, 体力+5）、鸡肉（chicken, 体力+10）、刀（knife, 伤害+5）

## 🕹️ 游戏命令

### 移动命令
- `north` 或 `n` - 向北移动
- `south` 或 `s` - 向南移动
- `east` 或 `e` - 向东移动
- `west` 或 `w` - 向西移动

### 物品命令
- `get <object>` - 拾取房间中的物品
  - 示例: `get sword`, `get apple`
- `drop <object>` - 从背包中丢弃物品
  - 示例: `drop sword`
- `inventory` - 查看背包中的所有物品

### 战斗与恢复
- `fight <enemy>` - 与敌人战斗
  - 示例: `fight clown`, `fight boss`
- `eat <food>` - 吃食物恢复体力
  - 示例: `eat apple`, `eat pizza`
  - 注意: 体力最大值为100

### 游戏管理
- `save <filename>` - 保存游戏进度
  - 示例: `save game1`
- `load <filename>` - 加载已保存的游戏
  - 示例: `load game1`
- `help` - 显示所有可用命令
- `quit` - 退出游戏

## 🛠️ 构建说明

### 前置要求

1. **CMake** (版本 3.29 或更高)
   - 下载地址: https://cmake.org/download/
   - 安装时选择 "Add CMake to system PATH"

2. **C++ 编译器**
   - **Visual Studio** (推荐): Visual Studio 2019 或更高版本，包含 C++ 开发工具
   - 或者 **MinGW-w64**: 下载并安装 MinGW-w64

### 快速构建

#### 方法 1: 使用批处理脚本（推荐）

双击运行 `build.bat` 文件，或命令行执行：
```cmd
build.bat
```

#### 方法 2: 使用 PowerShell 脚本

在 PowerShell 中执行：
```powershell
.\build.ps1
```

#### 方法 3: 手动构建

1. **创建构建目录并配置**:
```cmd
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
```

2. **编译项目**:
```cmd
cmake --build . --config Release
```

3. **打包项目** (可选):
```cmd
cmake --build . --target package --config Release
```

### 输出文件

- **可执行文件**: `build\Release\CHC5028_Coursework_start_codes.exe`
- **打包文件**: `build\CHC5028_Coursework-1.0.0-win64.zip`

## 🚀 运行游戏

构建完成后，直接运行可执行文件：

```cmd
build\Release\CHC5028_Coursework_start_codes.exe
```

或者解压 ZIP 包后运行其中的 exe 文件。

## 📁 项目结构

```
CHC5028-Coursework start codes/
├── main.cpp              # 主程序入口和游戏循环
├── Room.h/cpp            # 房间类实现
├── State.h/cpp           # 游戏状态管理
├── GameObject.h/cpp      # 游戏对象基类
├── Weapon.h/cpp          # 武器类
├── Food.h/cpp            # 食物类
├── EnemyObject.h/cpp     # 敌人基类
├── Boss.h/cpp            # Boss敌人
├── Clowns.h/cpp          # 小丑敌人
├── wordwrap.h/cpp        # 文本换行工具
├── strings.h             # 字符串常量
├── CMakeLists.txt        # CMake 构建配置
├── build.bat             # Windows 批处理构建脚本
├── build.ps1             # PowerShell 构建脚本
└── README.md             # 项目说明文档
```

## 💡 游戏技巧

1. **优先收集武器** - 武器可以增加你的伤害值，让你在战斗中更有优势
2. **合理使用食物** - 在战斗前确保体力充足，但注意不要浪费（体力最大100）
3. **先击败小敌人** - 先击败小丑，积累经验和武器，再挑战Boss
4. **及时保存** - 使用 `save` 命令保存进度，避免意外失败
5. **查看背包** - 经常使用 `inventory` 命令查看你的物品

## 🐛 故障排除

### CMake 未找到
- 确保 CMake 已安装并添加到系统 PATH
- 或在 Visual Studio 中使用 "Open Folder" 功能，Visual Studio 会自动配置 CMake

### 编译器未找到
- 安装 Visual Studio 并确保安装了 "Desktop development with C++" 工作负载
- 或安装 MinGW-w64 并添加到 PATH

### 构建错误
- 检查所有源文件是否存在
- 确保 CMake 版本 >= 3.29
- 查看 build 目录中的错误日志

## 📝 开发信息

- **语言**: C++14
- **构建系统**: CMake 3.29+
- **平台**: Windows (可移植到其他平台)

## 📄 许可证

本项目为课程项目。

## 🎓 课程信息

- **课程代码**: CHC5028
- **项目类型**: 文字冒险游戏

---

**祝您游戏愉快！Good luck on your adventure!** 🎮

