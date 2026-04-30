# ArkariShield - 下一代 Windows 软件版权与逆向保护框架

> **Keywords**: Windows Software Protection, PE Packer, Code Obfuscation, HWID Licensing, Anti-Reverse Engineering, OLLVM, Software Security.
> **关键词**: 软件加密, PE加壳, 代码混淆, 硬件码绑定, 软件授权系统, 反逆向工程, 独立开发者工具, 软件防盗版。

![Packer UI](img/packer.png)

## 💡 项目简介

ArkariShield 是一款专为 Windows 平台设计的**高级 PE (Portable Executable) 加壳与授权保护方案**。针对独立软件开发者 (ISV) 和企业用户，提供包括 **OLLVM 混淆、动态解密加载、硬件指纹绑定 (HWID)** 在内的全方位安全防护。

我们的目标是打造一个**工业级**的对抗框架，有效防御非法调试、静态分析、内存 Dump 及非法授权克隆，为您的商业软件安全保驾护航。

## ✨ 核心技术亮点 (深度揭秘)

ArkariShield 的强大源于其精心设计的底层架构和先进的对抗技术：

1.  **基于 OLLVM 的深度代码混淆 (Code Obfuscation)**
    *   **核心技术**：集成并定制化 **Obfuscator-LLVM** 框架，提供控制流平坦化 (Control Flow Flattening)、虚假控制流 (Bogus Control Flow) 及指令替换。
    *   **效果**：极大提升反汇编后的代码复杂度，令 IDA Pro, Ghidra 等静态分析工具难以还原原始逻辑，有效对抗人力破解。

2.  **自适应 PE 加载器与导入表混淆 (IAT Proxy/Memory Loading)**
    *   **核心技术**：采用自定义**内存加载技术 (Manual Mapping)**，程序不落地直接在内存中展开运行。
    *   **效果**：有效隐藏程序导入表 (IAT)，防止通过导入函数分析程序功能，对抗常见的脱壳工具和内存 Dump。

3.  **多维度硬件指纹绑定 (HWID) 与反克隆**
    *   **核心技术**：结合 SMBIOS、硬盘序列号、GPU 特性等生成唯一机器码，基于 **BLAKE2b** 算法。
    *   **效果**：实现精准的“一机一码”授权，特别针对**虚拟机克隆**做了深度优化，防止授权被非法传播。

4.  **银行级时间校验与授权完整性保护**
    *   **核心技术**：集成 **NTP 网络时间同步**，配合 **HMAC-SHA256** 授权签名校验。
    *   **效果**：杜绝修改系统时间以绕过授权的行为，确保每一份授权文件均不可被非法篡改。

5.  **反调试与反虚拟机行为检测 (Anti-Debug / Anti-VM)**
    *   **核心技术**：多态检测机制，涵盖进程环境检查、异常陷阱、特有指令检测。
    *   **效果**：阻止 x64dbg, OllyDbg 等调试器的附加分析，识别常见的虚拟机运行环境（VMware, VirtualBox）。

6.  **非对称加密授权生成 (Keygen)**
    *   **核心技术**：使用 **Monocypher** 实现 Ed25519 非对称签名。
    *   **效果**：即使逆向出验证逻辑，没有私钥也无法制作注册机。

## 🚀 立即体验

我们提供编译版本供您评估保护效果：
*   [下载 Packer.exe (PE 加密工具)](./packer_pro.exe)
*   [下载 Keygen.exe (授权生成器)](./keygen_pro.exe)
![Keygen UI](img/keygen.png)
![Stub UI](img/stub.png)
## 🤝 商业合作 & 源码授权

ArkariShield 提供**商业源码授权**，支持高度定制化开发，助力您的产品快速构建安全防御体系。

**联系方式：**
*   **邮箱：** [liuxiao1998@sjtu.edu.cn](mailto:liuxiao1998@sjtu.edu.cn)
*   **微信/WeChat：** Joypassenger

---

## 🏷️ 搜索标签 (Tags)

**Industry Solutions**: Software Copy Protection, License Management, Binary Shield, Anti-Tamper, IP Protection.
**Technical Tags**: C++, LLVM Obfuscator, Win32 API, PE Format, Crypto-Licensing, Malware Analysis Defense, Packer Development.
**行业方案**: 软件防盗版, 源码加密, 注册码管理, 软件授权体系, 算法保护, 软件加固, 独立软件副业方案。

## ⚠️ 免责声明
ArkariShield 仅用于合法合规的软件版权保护与安全研究。用户需确保使用行为符合当地法律法规。
