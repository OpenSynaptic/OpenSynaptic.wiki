# 🎯 OpenSynaptic 文档库

<div align="center">

**2-N-2 物联网协议栈** — 标准化 • 压缩 • 分发

[![Latest Release](https://img.shields.io/badge/版本-v1.1.0-blue?style=flat-square)](zh-releases-v1.1.0)
[![Documentation](https://img.shields.io/badge/文档-201%20页-brightgreen?style=flat-square)](zh-INDEX)
[![License](https://img.shields.io/badge/许可-MIT-green?style=flat-square)](https://github.com/opensynaptic/opensynaptic/blob/main/LICENSE)
[![Status](https://img.shields.io/badge/状态-活跃-success?style=flat-square)]()
[![Languages](https://img.shields.io/badge/语言-EN%20%7C%20中文-orange?style=flat-square)]()

[GitHub](https://github.com/opensynaptic/opensynaptic) • [Issues](https://github.com/opensynaptic/opensynaptic/issues) • [Discussions](https://github.com/opensynaptic/opensynaptic/discussions)

</div>

---

## 🌍 语言选择

<table width="100%">
  <tr>
    <td width="50%" align="center">
      <h3>🇬🇧 English</h3>
      <p><strong>英文完整文档</strong></p>
      <p>
        <a href="Home"><strong>→ 🇬🇧 English</strong></a><br/>
        <a href="Navigation-EN"><strong>→ Full Navigation</strong></a><br/>
        <a href="en-README">Installation</a> • 
        <a href="en-ARCHITECTURE">Architecture</a> • 
        <a href="en-QUICK_START">Quick Start</a>
      </p>
    </td>
    <td width="50%" align="center">
      <h3>🇨🇳 中文</h3>
      <p><strong>中文完整文档</strong></p>
      <p>
        <a href="Navigation-ZH"><strong>→ 完整导航</strong></a><br/>
        <a href="zh-README">安装指南</a> • 
        <a href="zh-ARCHITECTURE">架构</a> • 
        <a href="zh-QUICK_START">快速开始</a>
      </p>
    </td>
  </tr>
</table>
      <h3>🇬🇧 English</h3>
      <p><strong>英文完整文档</strong></p>
      <p>
        <a href="Home"><strong>← 返回首页</strong></a><br/>
        <a href="Navigation-EN">完整导航</a> • 
        <a href="en-README">安装</a> • 
        <a href="en-QUICK_START">快速开始</a>
      </p>
    </td>
    <td width="50%" align="center">
      <h3>🇨🇳 中文</h3>
      <p><strong>中文完整文档</strong></p>
      <p>
        <a href="Navigation-ZH"><strong>→ 完整导航</strong></a><br/>
        <a href="zh-README">安装指南</a> • 
        <a href="zh-ARCHITECTURE">架构</a> • 
        <a href="zh-QUICK_START">快速开始</a>
      </p>
    </td>
  </tr>
</table>

---

## 🎯 选择您的路径

<table width="100%">
  <tr>
    <td align="center" width="25%">
      <h3>👨‍💼</h3>
      <h4>新手入门</h4>
      <p>初次接触 OpenSynaptic？</p>
      <a href="zh-README" style="display: inline-block; padding: 8px 16px; background: #0366d6; color: white; text-decoration: none; border-radius: 4px; font-weight: bold;">开始使用 →</a>
    </td>
    <td align="center" width="25%">
      <h3>🔧</h3>
      <h4>运维人员</h4>
      <p>部署和管理</p>
      <a href="Navigation-ZH" style="display: inline-block; padding: 8px 16px; background: #28a745; color: white; text-decoration: none; border-radius: 4px; font-weight: bold;">配置 →</a>
    </td>
    <td align="center" width="25%">
      <h3>🔌</h3>
      <h4>开发者</h4>
      <p>构建插件</p>
      <a href="zh-plugins-PLUGIN_DEVELOPMENT_SPECIFICATION_2026" style="display: inline-block; padding: 8px 16px; background: #6f42c1; color: white; text-decoration: none; border-radius: 4px; font-weight: bold;">开发指南 →</a>
    </td>
    <td align="center" width="25%">
      <h3>📚</h3>
      <h4>架构师</h4>
      <p>理解系统</p>
      <a href="zh-ARCHITECTURE" style="display: inline-block; padding: 8px 16px; background: #fd7e14; color: white; text-decoration: none; border-radius: 4px; font-weight: bold;">学习 →</a>
    </td>
  </tr>
</table>

---

## 📦 什么是 OpenSynaptic？

<table width="100%">
  <tr>
    <th align="left" width="30%">方面</th>
    <th align="left" width="70%">描述</th>
  </tr>
  <tr>
    <td><strong>核心用途</strong></td>
    <td>2-N-2 物联网协议栈，用于标准化、压缩和分发传感器数据</td>
  </tr>
  <tr>
    <td><strong>管道</strong></td>
    <td><code>传感器 → 标准化 (UCUM) → 压缩 (Base62) → 融合 (FULL/DIFF) → 分发 (传输)</code></td>
  </tr>
  <tr>
    <td><strong>主要特性</strong></td>
    <td>多语言后端 (Python, Rust)、可插拔传输器 (UDP, MQTT, UART)、设备ID租赁、TUI + Web UI</td>
  </tr>
  <tr>
    <td><strong>可扩展性</strong></td>
    <td>支持 100 万+ 消息、12 种协议类型、200 个并发工作线程压力测试</td>
  </tr>
  <tr>
    <td><strong>应用场景</strong></td>
    <td>传感器网络、边缘计算、物联网网关、协议转接、异构设备管理</td>
  </tr>
</table>

---

## ⚡ 快速命令

```powershell
# 安装并运行
pip install -e .
os-node demo --open-browser

# 运行测试
py -3 -m pytest --cov=opensynaptic tests
python scripts/integration_test.py

# 插件开发
python -u src/main.py plugin-test --suite component
python -u src/main.py plugin-test --suite integration

# 系统信息
python -u src/main.py native-check
python -u src/main.py core --set rscore --persist
```

---

## 📋 文档亮点

<table width="100%">
  <tr>
    <th align="center">🏗️ 架构</th>
    <th align="center">🔌 API</th>
    <th align="center">⚙️ 配置</th>
    <th align="center">🎯 指南</th>
  </tr>
  <tr>
    <td>
      • [核心架构](zh-ARCHITECTURE)<br/>
      • [设计演变](zh-architecture-ARCHITECTURE_EVOLUTION_COMPARISON)<br/>
      • [FFI 分析](zh-architecture-ARCHITECTURE_FFI_ANALYSIS)<br/>
      • [API 规范](zh-API)
    </td>
    <td>
      • [核心 API](zh-CORE_API)<br/>
      • [Pycore/Rust](zh-PYCORE_RUST_API)<br/>
      • [Rscore API](zh-RSCORE_API)<br/>
      • [Display API](zh-guides-DISPLAY_API_GUIDE)
    </td>
    <td>
      • [配置架构](zh-CONFIG_SCHEMA)<br/>
      • [ID 租赁系统](zh-ID_LEASE_SYSTEM)<br/>
      • [功能开关](zh-features-FEATURE_TOGGLE_GUIDE)<br/>
      • [快速参考](zh-ID_LEASE_CONFIG_REFERENCE)
    </td>
    <td>
      • [TUI 指南](zh-guides-TUI_QUICK_REFERENCE)<br/>
      • [Web 命令](zh-guides-WEB_COMMANDS_REFERENCE)<br/>
      • [驱动参考](zh-guides-drivers-quick-reference)<br/>
      • [重启指南](zh-guides-RESTART_COMMAND_GUIDE)
    </td>
  </tr>
</table>

---

## 🔧 常见任务

<table width="100%">
  <tr>
    <th align="left">我想...</th>
    <th align="left">请查看...</th>
  </tr>
  <tr>
    <td>安装 OpenSynaptic</td>
    <td>[README](zh-README) → [快速开始](zh-QUICK_START)</td>
  </tr>
  <tr>
    <td>理解系统设计</td>
    <td>[架构](zh-ARCHITECTURE) → [核心 API](zh-CORE_API)</td>
  </tr>
  <tr>
    <td>配置我的部署</td>
    <td>[配置架构](zh-CONFIG_SCHEMA) → [ID 租赁](zh-ID_LEASE_SYSTEM)</td>
  </tr>
  <tr>
    <td>管理设备 ID</td>
    <td>[ID 租赁系统](zh-ID_LEASE_SYSTEM) → [ID 租赁配置](zh-ID_LEASE_CONFIG_REFERENCE)</td>
  </tr>
  <tr>
    <td>构建自定义插件</td>
    <td>[插件规范](zh-plugins-PLUGIN_DEVELOPMENT_SPECIFICATION_2026) → [启动工具包](zh-plugins-PLUGIN_STARTER_KIT_zh)</td>
  </tr>
  <tr>
    <td>使用终端界面</td>
    <td>[TUI 快速参考](zh-guides-TUI_QUICK_REFERENCE) → [Display API](zh-guides-DISPLAY_API_GUIDE)</td>
  </tr>
  <tr>
    <td>配置网络传输</td>
    <td>[传输插件](zh-TRANSPORTER_PLUGIN) → [端口转发](zh-features-PORT_FORWARDER_COMPLETE_GUIDE)</td>
  </tr>
  <tr>
    <td>性能优化</td>
    <td>[性能报告](en-reports-FINAL_PERFORMANCE_REPORT) → [性能手册](en-internal-PHASE1_PERF_PLAYBOOK)</td>
  </tr>
  <tr>
    <td>设置优雅重启</td>
    <td>[重启指南](zh-guides-RESTART_COMMAND_GUIDE)</td>
  </tr>
  <tr>
    <td>检查实现状态</td>
    <td>[实现完成](en-reports-IMPLEMENTATION_COMPLETE) → [更新日志](en-reports-CHANGELOG_2026M03_24)</td>
  </tr>
</table>

---

## 📊 文档库统计

<table width="100%">
  <tr>
    <th align="center">📍 指标</th>
    <th align="center">📈 数值</th>
  </tr>
  <tr>
    <td><strong>总页数</strong></td>
    <td>201</td>
  </tr>
  <tr>
    <td><strong>英文文档</strong></td>
    <td>110+</td>
  </tr>
  <tr>
    <td><strong>中文文档</strong></td>
    <td>91+</td>
  </tr>
  <tr>
    <td><strong>插件资源</strong></td>
    <td>8+</td>
  </tr>
  <tr>
    <td><strong>技术报告</strong></td>
    <td>12+</td>
  </tr>
  <tr>
    <td><strong>最后更新</strong></td>
    <td>2026-04-04</td>
  </tr>
</table>

---

## 🌳 知识库结构

```
OpenSynaptic 文档库根目录
├── 📍 首页 (本页)
├── 📍 Navigation-EN (完整英文索引)
├── 📍 Navigation-ZH (完整中文索引)
│
├── 📚 核心文档 (zh-README, zh-ARCHITECTURE, zh-API, 等)
├── 🏗️ 架构与设计 (zh-architecture-*)
├── 🔌 API 与绑定 (zh-CORE_API, zh-PYCORE_RUST_API, zh-RSCORE_API)
├── ⚙️ 配置 (zh-CONFIG_SCHEMA, zh-ID_LEASE_SYSTEM)
├── 🎯 功能 (zh-features-*)
├── 🔧 指南与教程 (zh-guides-*)
├── 🎨 插件开发 (zh-plugins-*)
├── 📦 版本发布 (zh-releases-*)
├── 📊 技术报告 (zh-reports-*, en-reports-*)
└── 📋 内部资源 (zh-internal-*)
```

---

## 🚀 3 步快速开始

| 步骤 | 操作 | 链接 |
|------|--------|------|
| **1️⃣ 安装** | 为您的平台安装 | [README](zh-README) |
| **2️⃣ 运行** | 启动演示并探索界面 | [快速开始](zh-QUICK_START) |
| **3️⃣ 学习** | 选择您的路径并深入学习 | 见上面的[路径选择](#-选择您的路径) |

---

## 🌐 导航与支持

### 完整文档索引
- **[English Navigation](Navigation-EN)** — 完整的英文文档导航指南
- **[中文导航](Navigation-ZH)** — 完整的中文文档导航

### 社区与支持
- 🐙 [GitHub 代码库](https://github.com/opensynaptic/opensynaptic) — 源代码和问题跟踪
- 💬 [讨论区](https://github.com/opensynaptic/opensynaptic/discussions) — 提出问题和分享想法
- 🐛 [问题跟踪器](https://github.com/opensynaptic/opensynaptic/issues) — 报告错误和请求功能

### 项目状态
- ✅ 最新版本：**v1.1.0**
- ✅ 许可证：**MIT**
- ✅ 语言：**英文 & 中文**
- ✅ 平台：**Windows、Linux、macOS**

---

<div align="center">

**用 ❤️ 为物联网社区开发**

[⬆ 回到顶部](#-opensynaptic-文档库)

</div>
